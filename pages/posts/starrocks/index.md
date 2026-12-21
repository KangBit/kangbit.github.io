---
title: StarRocks
description: StarRocks의 테이블 구조와 분산 JOIN 방식을 살펴보고, 실행 계획을 통해 쿼리 처리 과정을 확인합니다.
outline: 2
head:
  - - meta
    - name: keywords
      content: StarRocks, OLAP, MPP, JOIN, EXPLAIN, Materialized View
comment: true
---

# StarRocks

StarRocks는 데이터를 컬럼 단위로 저장하고 하나의 쿼리를 여러 노드에서 나눠 처리하는 오픈 소스 분석용 DB입니다.

## 컬럼 단위로 저장하는 이유

테이블에 컬럼이 30개 있고, 그중 날짜와 금액만 사용해 월별 합계를 구한다고 가정해 보겠습니다.

행 단위로 저장한 테이블을 전체 스캔하면 같은 행에 있는 다른 컬럼도 함께 읽게 됩니다. 컬럼 단위로 저장하면 날짜와 금액에 해당하는 데이터만 골라 읽을 수 있습니다. 조회하는 행이 많고 필요한 컬럼이 적을수록 읽어야 하는 데이터의 양에 차이가 납니다.

같은 컬럼에는 비슷한 값이 연속해서 나타나기도 합니다. 예를 들어 같은 날짜가 1만 번 연속으로 나오면 날짜와 반복 횟수만 저장하는 방식으로 압축할 수 있습니다.

## StarRocks의 구조

StarRocks는 각 노드에 데이터를 나눠 저장하는 Shared-nothing과 여러 노드가 공용 저장소를 사용하는 Shared-data 두 가지 구성을 지원합니다.

![Shared-nothing은 FE와 BE로, Shared-data는 FE와 CN, 공용 저장소로 구성됩니다.](/assets/images/starrocks/architecture.png)

출처 [StarRocks 공식 문서](https://docs.starrocks.io/docs/introduction/Architecture/)

### 프런트엔드(FE)

두 구성 모두 애플리케이션은 FE에 SQL을 보냅니다. 그림에서 각 FE에 표시된 두 기능은 다음과 같습니다.

- **Catalog Manager**는 테이블 구조와 파티션, 데이터 위치 등의 메타데이터를 관리합니다.
- **Coordinator**는 실행 계획에 따라 작업을 여러 노드에 분배하고 실행 과정을 조율합니다.

그림에는 FE가 세 대씩 있지만 노드 수가 고정된 것은 아닙니다. 여러 FE 중 메타데이터 변경은 리더(Leader)가 담당합니다. 리더에 장애가 발생하면 팔로워(Follower)들이 새 리더를 선출합니다. 이때 리더를 포함한 전체 투표권 보유 노드 중 과반수가 정상적으로 동작해야 합니다. 옵서버(Observer)는 메타데이터를 동기화하지만 선거에는 참여하지 않습니다.

### BE와 CN의 차이

FE가 세운 계획에 따라 쿼리를 실행하는 노드는 Shared-nothing에서는 백엔드(BE), Shared-data에서는 연산 노드(CN)입니다.

| 구분 | BE | CN |
| --- | --- | --- |
| 쿼리 실행 | 각자 저장한 데이터를 읽어 연산 | 공용 저장소나 로컬 캐시에서 데이터를 읽어 연산 |
| 원본 저장 위치 | 각 BE의 로컬 디스크 | S3, HDFS 등 공용 저장소 |
| 노드를 추가할 때 | 기존 데이터를 새 BE에도 분산하려면 일부를 재배치 | 원본을 옮기지 않고 새 CN에서 바로 접근 가능 |

CN도 로컬 디스크를 사용합니다. 그림의 `Cache Data`는 공용 저장소에서 읽은 데이터를 다시 사용할 수 있도록 저장한 복사본입니다. 새로 추가한 CN은 캐시가 비어 있어 처음에는 공용 저장소에서 데이터를 읽어야 합니다.

## 테이블 종류

같은 키로 데이터를 여러 번 입력했을 때 어떤 값을 남길지에 따라 테이블 유형을 선택합니다.

| 테이블 유형 | 같은 키로 새 행이 들어오면 |
| --- | --- |
| Duplicate Key | 기존 행과 새 행을 모두 저장합니다. |
| Aggregate | 컬럼별로 지정한 `SUM`, `MAX` 등의 함수로 값을 합칩니다. |
| Unique Key | 같은 키의 여러 버전 중 최신 값을 조회합니다. |
| Primary Key | 기본 키 인덱스로 기존 행을 찾아 삭제 표시하고 새 행을 저장합니다. |

Unique Key와 Primary Key는 같은 키로 새 값을 넣으면 조회 결과가 바뀐다는 점에서 비슷합니다. Unique Key는 조회할 때 여러 버전을 병합하는 작업이 필요할 수 있습니다. Primary Key는 데이터를 쓸 때 이전 행을 구분해 두는 대신 기본 키 인덱스를 관리하는 비용이 듭니다.

## 파티션과 버킷

하나의 테이블을 월별로 나누고, 각 월의 데이터를 다시 그룹 번호에 따라 나눠 보겠습니다.

```text
Table
├── 2026-10 (Partition)
│   ├── Bucket 0
│   └── Bucket 1
└── 2026-11 (Partition)
    ├── Bucket 0
    └── Bucket 1
```

파티션(Partition)은 테이블을 날짜나 특정 값에 따라 나눈 구역입니다. 월별 파티션을 나눈 날짜 컬럼에 10월 범위 조건을 걸면 11월 파티션은 건너뛸 수 있습니다.

버킷(Bucket)은 파티션 안에서 데이터를 다시 나눈 단위입니다. 그룹 번호를 해시 버킷팅 키로 지정하면 같은 파티션 안에서 그룹 번호가 같은 행은 같은 버킷에 들어갑니다. 각 버킷에 해당하는 데이터를 저장하고 관리하는 단위를 태블릿(Tablet)이라고 합니다.

위 구성은 파티션이 2개이고 파티션마다 버킷이 2개이므로 복제본을 제외하면 태블릿은 4개입니다. 특정 그룹에 데이터가 몰리면 한 버킷에 작업이 집중될 수 있어 분산 기준을 정할 때는 값의 분포도 살펴봐야 합니다.

정렬 키(Sort Key)는 각 태블릿 안에서 데이터를 정렬하는 기준입니다. 날짜순으로 정렬해 두면 10월 파티션 안에서도 특정 날짜를 조회할 때 관련 없는 구간을 건너뛸 수 있습니다.

## 테이블 만들기

두 테이블을 조인해 분류별 합계를 구한다고 가정해 보겠습니다.

`records`에는 집계할 원본을 저장하고, `group_mapping`에는 각 그룹이 어느 분류에 속하는지 저장합니다. 하나의 그룹은 한 시점에 하나의 분류에만 속합니다.

아래 예제는 데이터베이스를 이미 선택한 상태에서 BE 한 대로 실습하는 경우를 가정합니다. 별도의 월별 파티션은 만들지 않고 `group_id`로 버킷을 나눕니다. `replication_num`을 1로 설정하면 데이터 사본이 하나뿐이므로 운영 환경에서는 장애에 대비해 복제본 수를 별도로 정해야 합니다.

```sql
CREATE TABLE records (
    record_date DATE NOT NULL,
    group_id BIGINT NOT NULL,
    metric_value BIGINT NOT NULL
)
DUPLICATE KEY (record_date, group_id)
DISTRIBUTED BY HASH(group_id)
PROPERTIES ("replication_num" = "1");

CREATE TABLE group_mapping (
    group_id BIGINT NOT NULL,
    category_id BIGINT NOT NULL
)
PRIMARY KEY (group_id)
DISTRIBUTED BY HASH(group_id)
PROPERTIES ("replication_num" = "1");
```

두 테이블의 `DISTRIBUTED BY HASH(group_id)`는 버킷을 정하는 기준입니다. `records`에서 `DUPLICATE KEY (record_date, group_id)`는 날짜와 그룹 번호 순으로 정렬하되 중복 행을 허용한다는 뜻입니다. 반면 `group_mapping`의 `PRIMARY KEY (group_id)`는 그룹마다 현재 분류를 하나만 유지합니다.

만약 `group_mapping`에도 Duplicate Key를 사용하고 같은 그룹을 두 번 입력하면 어떻게 될까요? 원본 한 행에 매핑 두 행이 연결됩니다. 두 행의 분류까지 같다면 해당 원본의 값이 합계에 두 번 더해집니다.

## 데이터 적재

예제처럼 데이터가 적으면 SQL의 `INSERT`로 직접 입력할 수 있습니다. 외부에 있는 데이터를 가져올 때는 데이터가 어디에 있고 얼마나 자주 들어오는지에 따라 적재 방식을 선택합니다.

| 방식 | 사용 예 |
| --- | --- |
| Stream Load | 로컬 파일이나 애플리케이션의 데이터를 HTTP 요청으로 전송 |
| Broker Load | S3나 HDFS에 저장된 파일을 비동기 작업으로 일괄 적재 |
| Routine Load | Kafka에 들어오는 데이터를 지속적으로 읽어 적재 |
| Flink Connector | Flink CDC로 수집한 원본 DB의 변경 내역을 StarRocks에 반영 |

아래 데이터를 한 번씩 입력합니다. `records`는 중복을 허용하므로 같은 SQL을 다시 실행하면 합계도 늘어납니다.

```sql
INSERT INTO records VALUES
    ('2026-10-01', 1, 10),
    ('2026-10-01', 1, 20),
    ('2026-10-02', 2, 40);

INSERT INTO group_mapping VALUES
    (1, 100),
    (2, 200);
```

## 분류별 합계 구하기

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

앞의 실습에서는 BE가 한 대라 조인을 위해 여러 BE 사이에서 데이터를 주고받는 과정은 볼 수 없습니다. 이번에는 원본이 여러 BE에 나뉘어 있다고 가정해 보겠습니다.

매핑 테이블이 두 행뿐이라면 원본이 저장된 각 노드에 매핑 두 행을 보내는 편이 간단합니다. 각 노드는 원본을 다른 노드로 보내지 않고도 조인할 수 있습니다.

매핑 테이블이 커지면 모든 노드에 같은 데이터를 복사하는 비용도 커집니다. StarRocks의 비용 기반 옵티마이저(CBO)는 테이블 통계를 바탕으로 필터 적용 후 남을 데이터의 양을 추정하고 여러 조인 방식의 비용을 비교합니다.

| 조인 방식 | 노드 간에 이동하는 데이터 |
| --- | --- |
| Broadcast Join | 한쪽 데이터를 조인에 참여하는 각 노드에 복사 |
| Shuffle Join | 조인 키가 같은 행이 같은 노드에 모이도록 양쪽 데이터를 재분배 |
| Bucket Shuffle Join | 한쪽 테이블의 데이터 배치에 맞춰 다른 쪽만 재분배 |
| Colocate Join | 양쪽 데이터가 이미 같은 위치에 있어 조인을 위한 재분배가 필요 없음 |

두 테이블을 만들 때 모두 `DISTRIBUTED BY HASH(group_id)`를 지정했습니다. 그렇다면 Colocate Join이 적용될까요?

같은 컬럼을 기준으로 데이터를 나누더라도 각 테이블에서 같은 그룹을 담당하는 버킷이 서로 다른 노드에 배치될 수 있습니다. Colocate Join을 활용하려면 두 테이블의 버킷 키 타입과 순서, 버킷 수, 복제본 수를 맞춰 같은 Colocation Group에 넣어야 합니다. 이 예제에서는 그룹의 데이터 배치가 안정된 상태에서 버킷 키인 `group_id`로 동등 조인할 때 적용할 수 있습니다.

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

반대로 매핑 테이블이 크고 하루 치 원본이 작다면 하루 치 원본을 복사하는 계획도 가능합니다. 조회 기간을 한 달로 늘려 원본에서 읽는 행이 많아지면, 두 입력 중 어느 쪽을 복사해도 비용이 커져 Shuffle Join이 유리해질 수 있습니다.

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
PROPERTIES ("replication_num" = "1")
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
