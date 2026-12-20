---
title: StarRocks
description: StarRocks의 테이블 구조와 분산 JOIN 방식을 살펴보고, 실행 계획을 통해 BI 쿼리의 처리 과정을 확인합니다.
outline: 2
head:
  - - meta
    - name: keywords
      content: StarRocks, BI, OLAP, MPP, JOIN, EXPLAIN, Materialized View
comment: true
---

# StarRocks

BI에 사용할 분석용 DB로 StarRocks를 선택했습니다.

보고서에서 조회 기간을 바꾸면 같은 SQL에서 날짜 조건만 달라집니다. 그런데 하루 치 데이터를 조회할 때와 한 달 치 데이터를 조회할 때 StarRocks가 두 테이블을 조인하는 방식까지 달라질 수 있습니다.

## StarRocks의 구조

StarRocks는 데이터를 컬럼 단위로 저장하고 하나의 쿼리를 여러 노드에서 나눠 처리하는 오픈 소스 분석용 DB입니다.

BI 도구에서 SQL을 요청하면 프런트엔드(FE)가 테이블 구조와 통계를 확인하고 실행 계획을 세웁니다. 실제 데이터를 읽고 조인과 집계를 수행하는 노드는 데이터를 어디에 저장하느냐에 따라 달라집니다.

| 구분 | Shared-nothing | Shared-data |
| --- | --- | --- |
| 데이터 저장 | 백엔드(BE)의 로컬 디스크 | 객체 스토리지나 HDFS 같은 공용 저장소 |
| 쿼리 실행 | BE가 자신이 저장한 데이터를 읽어 연산 | 연산 노드(CN)가 공용 저장소나 로컬 캐시에서 데이터를 읽어 연산 |
| 노드를 추가할 때 | 새 BE에도 작업을 나눠 주려면 데이터 일부를 재배치 | 새 CN이 공용 저장소에 있는 데이터에 바로 접근 가능 |

Shared-data 구성에서는 조회 요청이 몰리는 시간에 연산 노드만 늘릴 수 있습니다. 다만 새로 추가한 CN은 로컬 캐시가 비어 있어 같은 쿼리라도 처음 실행할 때와 여러 번 실행한 뒤의 응답 시간이 다를 수 있습니다.

## 테이블을 어떻게 구성할까

두 테이블을 조인해 분류별 합계를 구한다고 가정해 보겠습니다.

`records`에는 집계할 원본을 저장하고, `group_mapping`에는 각 그룹이 어느 분류에 속하는지 저장합니다. 하나의 그룹은 한 시점에 하나의 분류에만 속합니다.

```sql
CREATE TABLE records (
    record_date DATE NOT NULL,
    group_id BIGINT NOT NULL,
    metric_value BIGINT NOT NULL
)
DUPLICATE KEY (record_date, group_id)
DISTRIBUTED BY HASH(group_id);

CREATE TABLE group_mapping (
    group_id BIGINT NOT NULL,
    category_id BIGINT NOT NULL
)
PRIMARY KEY (group_id)
DISTRIBUTED BY HASH(group_id);
```

두 테이블 모두 `group_id`를 기준으로 데이터를 나눠 저장하지만 같은 키가 다시 들어왔을 때 처리하는 방식이 다릅니다.

| 구분 | 같은 키로 두 번 입력하면 | 예제에서의 용도 |
| --- | --- | --- |
| Duplicate Key | 두 행을 모두 저장 | 같은 날짜에 같은 그룹의 값이 여러 번 들어와도 모두 집계 |
| Primary Key | 기존 행을 새 값으로 갱신 | 그룹별로 현재 분류를 하나만 유지 |

만약 `group_mapping`에도 Duplicate Key를 사용하고 같은 그룹을 두 번 입력하면 어떻게 될까요? 원본 한 행에 매핑 두 행이 연결됩니다. 두 행의 분류까지 같다면 해당 원본의 값이 합계에 두 번 더해집니다.

## 분류별 합계 구하기

```sql
INSERT INTO records VALUES
    ('2026-10-01', 1, 10),
    ('2026-10-01', 1, 20),
    ('2026-10-02', 2, 40);

INSERT INTO group_mapping VALUES
    (1, 100),
    (2, 200);
```

10월 데이터를 조회하고 그룹 번호로 두 테이블을 조인합니다. 그다음 분류별로 값을 더합니다.

```sql
SELECT
    m.category_id,
    SUM(r.metric_value) AS total_value
FROM records AS r
JOIN group_mapping AS m ON r.group_id = m.group_id
WHERE r.record_date >= '2026-10-01'
  AND r.record_date < '2026-11-01'
GROUP BY m.category_id
ORDER BY m.category_id;
```

| category_id | total_value |
| ---: | ---: |
| 100 | 30 |
| 200 | 40 |

여기서 `JOIN`에 쓰는 컬럼은 `group_id`이고 `GROUP BY`에 쓰는 컬럼은 `category_id`입니다. 같은 그룹의 데이터를 한 곳에 모아 두더라도 같은 분류에 속하는 여러 그룹은 서로 다른 노드에 있을 수 있습니다.

## JOIN할 때 어떤 데이터가 이동할까

위 예제처럼 매핑 테이블이 두 행뿐이라면 원본이 저장된 각 노드에 매핑 두 행을 보내는 편이 간단합니다. 각 노드는 원본을 다른 노드로 보내지 않고도 조인할 수 있습니다.

매핑 테이블이 커지면 모든 노드에 같은 데이터를 복사하는 비용도 커집니다. StarRocks의 비용 기반 옵티마이저(CBO)는 테이블 통계를 바탕으로 필터 적용 후 남을 데이터의 양을 추정하고 여러 조인 방식의 비용을 비교합니다.

| 조인 방식 | 노드 간에 이동하는 데이터 |
| --- | --- |
| Broadcast Join | 한쪽 데이터를 조인에 참여하는 각 노드에 복사 |
| Shuffle Join | 조인 키가 같은 행이 같은 노드에 모이도록 양쪽 데이터를 재분배 |
| Bucket Shuffle Join | 한쪽 테이블의 데이터 배치에 맞춰 다른 쪽만 재분배 |
| Colocate Join | 양쪽 데이터가 이미 같은 위치에 있어 조인을 위한 재분배가 필요 없음 |

두 테이블을 만들 때 모두 `DISTRIBUTED BY HASH(group_id)`를 지정했습니다. 그렇다면 Colocate Join이 적용될까요?

같은 컬럼을 기준으로 데이터를 나누더라도 각 테이블에서 같은 그룹을 담당하는 버킷이 서로 다른 노드에 배치될 수 있습니다. Colocate Join을 활용하려면 두 테이블을 같은 Colocation Group에 넣고 버킷 수와 데이터 배치 등이 맞는지 확인해야 합니다.

또한 조인할 때 데이터 이동을 줄였더라도 분류별 합계를 구하려면 각 노드에서 계산한 부분 합계를 모으는 과정이 필요할 수 있습니다.

## 실행 계획 확인하기

앞에서 작성한 조회 쿼리의 `SELECT` 앞에 `EXPLAIN`을 붙이면 StarRocks가 어떤 순서로 데이터를 읽고 처리할지 확인할 수 있습니다.

| 실행 계획에서 볼 항목 | 확인할 내용 |
| --- | --- |
| SCAN | 원본을 읽는 단계에서 날짜 조건이 적용되는지 |
| HASH JOIN | 두 테이블을 어떤 키로 조인하고 어떤 방식으로 데이터를 분산하는지 |
| EXCHANGE | 어느 단계에서 노드 간에 데이터를 주고받는지 |
| AGGREGATE | 데이터를 보내기 전에 각 노드에서 먼저 집계하는지 |

조회 기간을 하루에서 한 달로 늘리면 `records`에서 읽을 행은 많아져도 `group_mapping`의 크기는 그대로입니다. 매핑 테이블이 충분히 작다면 두 쿼리 모두 Broadcast Join을 사용할 수 있습니다.

반대로 하루 치 원본이 매핑 테이블보다 훨씬 작다면 하루 치 원본을 복사하는 계획도 가능합니다. 기간을 늘리면서 양쪽 모두 커지면 데이터를 재분배하는 편이 유리해질 수 있습니다.

`EXPLAIN ANALYZE`는 쿼리를 실제로 실행합니다. 예상보다 느린 쿼리라면 날짜 조건을 적용하고 남은 행 수가 예상과 얼마나 다른지, 조인 전후로 전송한 데이터가 얼마나 되는지 확인해 볼 수 있습니다.

## 분류가 바뀌면 지난달 합계도 바뀔까

1번 그룹의 분류를 100에서 200으로 변경해 보겠습니다.

```sql
INSERT INTO group_mapping VALUES (1, 200);
```

같은 10월 조회 쿼리를 다시 실행하면 200번 분류의 합계만 70으로 나옵니다. 10월 원본은 한 건도 수정하지 않았지만 조회 시점의 매핑을 사용하기 때문입니다.

이런 보고서의 조회 속도를 높이기 위해 구체화 뷰(Materialized View)를 만든다면 어느 단계까지 미리 집계할지 결정해야 합니다.

| 미리 집계하는 단위 | 분류가 바뀌면 |
| --- | --- |
| 날짜와 분류 | 변경된 그룹이 포함된 과거 집계까지 다시 계산해야 현재 분류와 일치 |
| 날짜와 그룹 | 기존 그룹별 합계를 그대로 두고 조회할 때 최신 분류와 조인 가능 |

날짜와 그룹별로 미리 계산해 두는 쿼리는 다음과 같습니다.

```sql
CREATE MATERIALIZED VIEW daily_group_totals
DISTRIBUTED BY HASH(group_id)
REFRESH ASYNC EVERY (INTERVAL 10 MINUTE)
AS
SELECT
    record_date,
    group_id,
    SUM(metric_value) AS total_value
FROM records
GROUP BY record_date, group_id;
```

뷰 갱신이 끝나면 원본 대신 그룹별 합계를 매핑 테이블과 조인할 수 있습니다.

```sql
SELECT
    m.category_id,
    SUM(d.total_value) AS total_value
FROM daily_group_totals AS d
JOIN group_mapping AS m ON d.group_id = m.group_id
WHERE d.record_date >= '2026-10-01'
  AND d.record_date < '2026-11-01'
GROUP BY m.category_id
ORDER BY m.category_id;
```

분류를 바꾸면 다음 조회부터 새 분류로 합산됩니다. 반면 원본에 새로 추가한 값은 뷰가 갱신된 뒤에야 합계에 포함됩니다. 같은 보고서에서도 어떤 테이블을 수정했느냐에 따라 반영 시점이 다릅니다.

지난달 보고서를 당시 기준으로 보존해야 한다면 현재 분류만 남기는 예제의 테이블 구조로는 부족합니다. 원본에 당시 분류를 함께 저장하거나, 분류가 유효했던 기간을 기록해 원본 날짜에 맞는 분류를 찾아야 합니다.
