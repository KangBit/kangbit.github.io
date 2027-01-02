---
title: 소개
# titleTemplate:
# description:
# outline: deep
prev: false
next: false
---

<!--
0. 호기심이 생겨서 나를 만나보고 싶은 마음이 들게 해야 한다
→ 모든 항목을 작성할 때는 인터뷰 기회를 얻는 데 도움이 되는가를 고민한다

1.내가 누구인지, 지금 어떤 상태인지 보여준다.
→ 나의 과거와 현재를 보여주는 메시지를 구성한다.

2.갈망하는 목표와 이루려는 이유가 무엇인지 알려준다.
→ 나의 목표와 그것을 이루려는 이유가 무엇인지 알려준다.

3.극복해야 할 장애물이 눈 앞에 있지만, 이뤄낼 수 있을 거라는 믿음을 준다.
→ 내가 앞으로 다가올 문제도 잘 해결해줄 수 있는 존재라는 걸 보여준다.

4. 중요한 내용이 적절하게 강조되어 있고 가독성이 좋아서 적당히 눈에 띄면서도 빠르게 훑어보기 좋게 작성되어야 한다.
-->

<script setup>
import dayjs from 'dayjs';

const firstJobFrom = [dayjs('2019-06-26'), dayjs('2022-03-26')];
const secondJobFrom = [dayjs('2022-08-16'), dayjs()];

const firstJobDays = firstJobFrom[1].diff(firstJobFrom[0], 'days');
const secondJobDays = secondJobFrom[1].diff(secondJobFrom[0], 'days');
const totalJobDays = firstJobDays + secondJobDays;

const firstJob = {
  month: Math.floor(firstJobDays / 30),
  day: firstJobDays % 30,
}
const secondJob = {
  month: Math.floor(secondJobDays / 30),
  day: secondJobDays % 30,
}
const totalJob = {
  year: Math.floor(totalJobDays / 365),
  month: Math.floor(totalJobDays % 365 / 30),
  day: totalJobDays % 30,
}

console.log(`총 경력 : ${totalJob.year}년 ${totalJob.month}개월 ${totalJob.day}일`);
console.log(`2019-06-26 ~ 2022-03-26 : ${firstJob.month}개월 ${firstJob.day}일`);
console.log(`2022-08-16 ~ ${dayjs().format('YYYY-MM-DD')} : ${secondJob.month}개월 ${secondJob.day}일`);

console.log(`========================================`);
console.log(`군 복무 : 2012-04-10 ~ 2014-01-09`);


console.log(`========================================`);
console.log(`정보처리기사 자격증 취득 : 2016-07-15 (한국산업인력공단)`);

console.log(`========================================`);
console.log(`대학 재학 : 2011-02 ~ 2017-07`);
console.log(`고등학교 재학 : 2008-03 ~ 2011-02`);
</script>

## 소개

안녕하세요. 개발자 강빛찬입니다.

컴퓨터공학을 전공했으며, 7년의 경력을 보유하고 있습니다.

하이브리드 앱과 웹 서비스의 네이티브, 프론트, 백엔드 개발 경험이 있습니다.

지금은 웹 풀스택 개발과 AI 전환을 담당하고 있습니다.

여러 환경에서 개발한 경험을 바탕으로 각 개발 영역의 기술적 제약과 구현 방식,

서로 다른 관점에서 발생하는 이견을 좁혀 원활하게 개발을 진행할 수 있도록 조율해 왔습니다.

## 경력

초기에는 풀스택 개발자로서 

하이브리드 앱의 웹뷰, 네이티브 기능, 백엔드 API를 함께 설계하고 구현했습니다.

센서 데이터를 수집하고 시각화하는 모니터링 시스템과

전세계 팬덤 네트워크를 위한 소셜 네트워킹 플랫폼을 개발했습니다.

이 과정에서 웹뷰와 네이티브 앱, 백엔드 사이에서 발생하는 문제의 원인을 찾아 해결하는 방법을 익혔습니다.


<br>

프론트엔드 개발에 집중하던 기간에도

기획·디자인·백엔드·네이티브 개발자와 함께 요구사항과 구현 방식을 조율했습니다.

골퍼 대상 모바일 서비스와 골프장 운영 솔루션을 개발하며

기획과 설계 단계부터 화면 구조, API 스펙, WebView 연동 방식에 의견을 제시했습니다.

이러한 노력과 성과를 바탕으로 팀 내 프론트엔드 업무를 리드하는 역할을 맡기도 했습니다.

<br>

현재는 사내 AI 도입과 업무 혁신을 위한 AX(AI Transformation) 업무를 담당하고 있습니다. 

AI 활용 환경 구축 및 사내 업무 자동화 개발을 풀스택으로 수행하고 있습니다.


## 사람에게서 배우는 것을 좋아합니다

공자는 세 사람 중에 한 명의 스승이 있다고 했지만, 나아가 세 사람 모두가 스승이라고 생각합니다.

좋은 모습에서만 보고 배울 수 있는 것이 아니라 나쁜 모습도 반면교사 삼아 배울 수 있기 때문입니다.

이렇게 '배울 점 없는 사람은 없다' 라는 마음으로 끊임없이 배우려고 노력했고,

사람을 통해 배우는 것을 좋아하게 되었습니다.

<!-- ## 무제

주어진 자원에 맞는 기술, 해결책을 적절히 선택하는 것.

필요할 때에는 복잡하고 어려운 코드를 작성할 수 있지만

그렇지 않을 때는 단순하고 쉬운 코드를 선택하는 것을 중요하게 생각하게 되었습니다.

적절한 선택을 하기 위한 안목을 키우기 위해 계속해서 배우고자 합니다.

이렇게 쌓은 지식과 경험을 나누고, 동료들과 함께 성장하며 시너지를 내기 위해 노력하고자 합니다. -->
