---
title: LangChain, LangGraph, LangSmith
description: 이름이 비슷한 LangChain, LangGraph, LangSmith가 각각 무엇이고 어떻게 다른지 신입 개발자 눈높이로 정리합니다.
outline: 2
head:
  - - meta
    - name: keywords
      content: LangChain, LangGraph, LangSmith, LLM, AI 에이전트, create_agent, StateGraph, 트레이싱
comment: true
---

# LangChain, LangGraph, LangSmith

## LangChain

LangChain은 대규모 언어 모델(LLM)에 도구를 연결해 AI 에이전트를 만드는 오픈 소스 프레임워크입니다.

여기서 도구는 에이전트가 사용할 수 있는 함수입니다. 예를 들어 모델이 답변에 필요한 정보를 조회하려고 도구 호출을 요청하면, LangChain이 해당 함수를 실행하고 결과를 모델에 전달합니다. 모델이 결과를 보고 다른 도구를 요청하면 이 과정을 반복합니다. 이를 에이전트 루프라고 합니다.

LangChain은 OpenAI, Anthropic, Google 등 여러 제공자의 모델을 공통된 방식으로 호출할 수 있도록 지원합니다.

### 코드로 보기

```python
from langchain.agents import create_agent


def get_weather(city: str) -> str:
    """주어진 도시의 날씨를 알려줍니다."""
    return f"{city}의 날씨는 맑습니다."


agent = create_agent(
    model="claude-sonnet-4-6",
    tools=[get_weather],
    system_prompt="너는 친절한 날씨 안내원이야.",
)

result = agent.invoke(
    {"messages": [{"role": "user", "content": "서울 날씨 어때?"}]}
)
print(result["messages"][-1].text)
```

1. `create_agent`에 모델과 시스템 프롬프트를 전달하고, 날씨를 알려주는 `get_weather`를 도구로 등록합니다.
2. `agent.invoke`로 질문하면 LangChain이 질문과 도구 설명을 모델에 전달합니다.
3. 모델이 도구 호출을 요청하면 LangChain이 `get_weather("서울")`을 실행합니다.
4. 모델이 함수의 반환값을 바탕으로 답변을 작성합니다.
5. `result["messages"][-1].text`로 최종 답변을 출력합니다.

`create_agent`로 생성한 에이전트는 기본적으로 어떤 도구를 어떤 순서로 호출할지 모델에 맡깁니다.

하지만 작업에 따라서는 개발자가 실행 순서를 미리 정하거나 중간 결과에 따라 다음 단계를 직접 지정해야 할 때도 있습니다.

이때 LangGraph를 활용할 수 있습니다.

## LangGraph

LangGraph는 에이전트의 작업 순서와 실행 조건을 그래프 형태로 정의하는 오픈 소스 프레임워크입니다.

### 세 가지 개념

- 상태(State): 그래프 전체가 공유하는 데이터입니다. 질문, 대화 내역, 중간 결과가 여기에 담깁니다.
- 노드(Node): 일을 하는 함수입니다. 상태를 받아서 바뀐 값을 돌려줍니다.
- 엣지(Edge): 노드와 노드를 잇는 선입니다. 다음에 어떤 노드를 실행할지 정합니다.

### 코드로 보기

문의 내용에 "환불"이 있으면 환불 담당으로, 없으면 일반 문의로 보내는 그래프입니다.

```python
from typing import Literal, TypedDict

from langgraph.graph import StateGraph, START, END


# 상태: 그래프 전체가 공유하는 데이터
class State(TypedDict):
    question: str
    answer: str


# 분기 함수: 다음에 실행할 노드 이름을 돌려줍니다
def classify(state: State) -> Literal["refund", "general"]:
    if "환불" in state["question"]:
        return "refund"
    return "general"


# 노드: 상태를 받아서 바뀐 값을 돌려줍니다
def refund(state: State):
    return {"answer": "환불 담당자에게 연결합니다."}


def general(state: State):
    return {"answer": "일반 문의로 접수했습니다."}


builder = StateGraph(State)
builder.add_node("refund", refund)
builder.add_node("general", general)

# 엣지: 시작 → (분기) → 환불 또는 일반 → 끝
builder.add_conditional_edges(START, classify, ["refund", "general"])
builder.add_edge("refund", END)
builder.add_edge("general", END)

graph = builder.compile()

result = graph.invoke({"question": "환불하고 싶어요"})
print(result["answer"])  # 환불 담당자에게 연결합니다.
```

1. `graph.invoke`에 "환불하고 싶어요"를 전달해 그래프를 실행합니다.
2. `classify`는 문의에 "환불"이 있으면 `refund`를, 없으면 `general`을 선택합니다.
3. 이 예제에서는 `refund` 노드가 "환불 담당자에게 연결합니다."를 `answer`에 저장합니다.
4. 그래프가 종료되면 `result["answer"]`로 답변을 출력합니다.

### LangGraph가 제공하는 기능

- 체크포인트: 그래프를 컴파일할 때 체크포인터를 설정하면 실행 단계별로 상태를 저장합니다. 작업이 중단되면 저장된 상태를 바탕으로 실행을 재개할 수 있습니다.
- 사람 개입(Human-in-the-loop): 실행을 멈추고 사람의 확인이나 수정을 받은 뒤 이어갑니다.
- 메모리: 대화 내역을 기억합니다. 한 대화 안에서의 기억과, 대화를 넘어서는 장기 기억을 구분합니다.
- 스트리밍: 답변이 다 만들어질 때까지 기다리지 않고, 만들어지는 대로 조금씩 내보냅니다. 채팅 화면에서 글자가 차례로 나타나는 방식입니다.

### LangChain과의 관계

LangChain의 `create_agent` 는 내부적으로 LangGraph 위에서 동작합니다.

LangChain은 모델과 도구를 연결해 에이전트를 쉽게 만들 수 있도록 돕습니다. LangGraph에서는 에이전트의 상태와 실행 흐름을 더 세밀하게 제어할 수 있습니다.

공식 문서도 먼저 LangChain으로 시작하고, 상태와 흐름을 직접 제어해야 할 때 LangGraph를 쓰라고 안내합니다.

## LangSmith

LangSmith는 LLM 애플리케이션의 실행 과정을 추적하고 결과를 평가하는 플랫폼입니다.

같은 질문을 해도 에이전트가 호출하는 도구나 최종 답변은 달라질 수 있습니다. 예상과 다른 답변이 나왔다면 LangSmith에서 모델이 어떤 도구를 선택했고, 그 도구가 어떤 값을 돌려줬는지 순서대로 확인할 수 있습니다.

### 하는 일

- 관측(Observability): 에이전트가 실행한 모든 단계를 기록합니다. 이 기록을 트레이스(trace)라고 합니다. 단계별 입력과 출력, 걸린 시간, 사용한 토큰을 화면에서 확인합니다.
- 평가(Evaluation): 질문과 기대 답변을 모아 데이터셋을 만들고, 프롬프트나 모델을 바꿨을 때 결과가 좋아졌는지 점수로 비교합니다. 일반 개발의 테스트 코드와 비슷한 역할입니다.
- 배포(Deployment): 만든 에이전트를 서버에 올려 운영합니다.

프론트엔드 개발에 비유하면, 트레이스는 브라우저 개발자 도구의 네트워크 탭과 비슷합니다.

요청이 어떤 순서로 나갔고 무엇이 돌아왔는지 한눈에 봅니다.

LangSmith는 LangChain을 쓰지 않아도 사용할 수 있습니다.

OpenAI SDK, Anthropic SDK, Vercel AI SDK 같은 다른 도구로 만든 앱에도 연결됩니다.

LangChain과 LangGraph는 오픈소스지만 LangSmith는 회사가 운영하는 서비스이고, 사용량에 따라 요금이 생길 수 있습니다.

---

- [LangChain 문서](https://docs.langchain.com/oss/python/langchain/overview)
- [LangChain 퀵스타트](https://docs.langchain.com/oss/python/langchain/quickstart)
- [LangGraph 문서](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph 퀵스타트](https://docs.langchain.com/oss/python/langgraph/quickstart)
- [LangSmith Observability 문서](https://docs.langchain.com/langsmith/observability)
