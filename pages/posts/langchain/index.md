---
title: LangChain, LangGraph, LangSmith 한 번에 정리하기
description: 이름이 비슷한 LangChain, LangGraph, LangSmith가 각각 무엇이고 어떻게 다른지 신입 개발자 눈높이로 정리합니다.
outline: 2
head:
  - - meta
    - name: keywords
      content: LangChain, LangGraph, LangSmith, LLM, AI 에이전트, create_agent, StateGraph, 트레이싱
comment: true
---

# LangChain, LangGraph, LangSmith 한 번에 정리하기

## 들어가며

AI 애플리케이션을 공부하다 보면 `Lang` 으로 시작하는 이름을 계속 만나게 됩니다.

이름이 비슷해서 헷갈리지만, 세 가지는 하는 일이 서로 다릅니다.

| 이름      | 한 줄 요약                                          | 형태                  |
| --------- | --------------------------------------------------- | --------------------- |
| LangChain | AI 에이전트를 빠르게 만드는 프레임워크              | 오픈소스 라이브러리   |
| LangGraph | 에이전트의 실행 흐름을 직접 설계하는 도구           | 오픈소스 라이브러리   |
| LangSmith | 에이전트가 무엇을 했는지 기록하고 평가하는 플랫폼   | 웹 서비스             |

셋 다 LangChain이라는 회사에서 만듭니다.

<br>

이 글의 코드는 Python 기준입니다.

세 가지 모두 JavaScript/TypeScript 버전도 제공합니다.

## 먼저 알아둘 용어

- LLM: GPT, Claude, Gemini 같은 대형 언어 모델입니다. 글을 입력하면 글로 답합니다.
- 프롬프트: LLM에게 보내는 입력입니다.
- 시스템 프롬프트: 대화 전체에 적용되는 지시문입니다. "너는 친절한 상담원이야" 처럼 역할이나 말투를 정해 둡니다.
- 토큰: LLM이 글을 세는 단위입니다. 단어보다 조금 잘게 쪼갠 조각이고, 요금은 주고받은 토큰 수로 계산됩니다.
- 도구(Tool): LLM이 호출할 수 있는 함수입니다. 날씨 조회, DB 검색, 메일 발송 같은 것들입니다.
- 에이전트(Agent): LLM이 스스로 판단해서 도구를 골라 쓰고, 그 결과를 보고 다음 행동을 정하는 프로그램입니다.

<br>

LLM은 혼자서는 글만 만들 수 있습니다.

오늘 날씨를 모르고, 우리 회사 DB도 볼 수 없습니다.

그래서 도구를 붙여 줍니다. 에이전트는 아래 과정을 반복합니다.

1. 사용자의 질문을 LLM에게 보냅니다.
2. LLM이 "이 도구를 이 값으로 호출해줘" 라고 답합니다.
3. 프로그램이 도구를 실행하고 결과를 다시 LLM에게 보냅니다.
4. LLM이 더 필요한 도구가 없다고 판단하면 최종 답변을 만듭니다.

이 반복 과정을 에이전트 루프라고 부릅니다.

## LangChain

### 왜 필요한가

LangChain 없이도 에이전트를 만들 수 있습니다.

다만 직접 만들면 손이 가는 부분이 많습니다.

- OpenAI, Anthropic, Google은 API 형식도, 각자 제공하는 공식 라이브러리(SDK)의 사용법도 다릅니다. 모델을 바꾸면 코드도 바꿔야 합니다.
- 함수를 LLM이 이해하는 도구 형식으로 바꿔서 전달해야 합니다.
- 위에서 본 에이전트 루프를 직접 구현해야 합니다.

LangChain은 이 부분을 대신 처리합니다.

모델, 도구, 프롬프트를 넘기면 에이전트를 만들어 줍니다.

### 코드로 보기

```bash
pip install -U langchain "langchain[anthropic]"
```

LLM을 호출하려면 API 키가 필요합니다.

API 키는 "이 요청은 내 계정에서 보낸 것" 이라고 증명하는 비밀번호 같은 값입니다.

이 예제는 Anthropic의 모델을 쓰므로 [Claude Console](https://platform.claude.com) 에서 가입한 뒤 키를 발급받습니다.

호출할 때마다 사용한 토큰만큼 요금이 나갑니다.

<br>

발급받은 키는 환경 변수로 설정합니다. 터미널에서 아래 명령을 실행하면 LangChain이 이 값을 읽어서 사용합니다.

```bash
# macOS, Linux
export ANTHROPIC_API_KEY="발급받은 키"
```

```powershell
# Windows PowerShell
$env:ANTHROPIC_API_KEY="발급받은 키"
```

키를 코드에 직접 적거나 Git에 올리면 다른 사람이 내 계정으로 호출할 수 있으니 주의합니다.

<br>

이제 아래 코드를 `agent.py` 로 저장하고 `python agent.py` 로 실행합니다.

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

- `get_weather` 는 평범한 Python 함수입니다. 함수 이름, 인자 타입, 그리고 함수 바로 아래 `"""` 로 감싸 적은 설명(docstring)을 LangChain이 읽어서 LLM에게 전달합니다. LLM은 이 설명을 보고 언제 이 도구를 쓸지 판단합니다.
- `create_agent` 에 모델, 도구, 시스템 프롬프트를 넘기면 에이전트가 만들어집니다.
- `invoke` 에는 대화 내역을 넘깁니다. `role` 은 누가 한 말인지, `content` 는 말한 내용입니다.

### 실행하면 일어나는 일

앞에서 본 에이전트 루프를 이 예제에 대입하면 이렇습니다.

1. "서울 날씨 어때?" 라는 질문과 `get_weather` 도구의 설명이 LLM에게 전달됩니다.
2. LLM은 날씨를 모르기 때문에 "`get_weather` 를 `city="서울"` 로 호출해줘" 라고 답합니다.
3. LangChain이 `get_weather("서울")` 을 실행하고, 결과인 "서울의 날씨는 맑습니다." 를 LLM에게 보냅니다.
4. LLM이 이 결과를 읽고 사용자에게 보여줄 답변을 작성합니다.

`result["messages"]` 에는 이 네 단계의 메시지가 순서대로 들어 있습니다.

그래서 마지막 메시지(`[-1]`)가 최종 답변입니다.

화면에는 서울 날씨가 맑다는 내용이 출력되고, 문장은 실행할 때마다 조금씩 다릅니다.

<br>

다른 회사의 모델로 바꾸고 싶으면 `model` 값만 바꾸면 됩니다.

`"openai:모델이름"` 처럼 `제공자:모델이름` 형식으로 적습니다.

### 한계

`create_agent` 가 만드는 에이전트 루프의 모양은 정해져 있습니다.

도구를 언제, 어떤 순서로 쓸지는 LLM이 정합니다.

예를 들어 "환불 도구를 실행하기 전에 반드시 사람의 승인을 받는다" 같은 규칙은 LLM의 판단에 맡길 수 없습니다.

이렇게 순서를 코드로 못 박아야 할 때 LangGraph를 씁니다.

## LangGraph

### 왜 필요한가

사람의 승인 말고도, 실제 서비스에는 에이전트 루프 하나로 처리하기 어려운 흐름이 있습니다.

- 질문 종류에 따라 서로 다른 처리로 보내야 합니다.
- 중간에 서버가 죽으면 멈춘 곳부터 다시 실행해야 합니다.

LangGraph는 이런 흐름을 그래프로 직접 그리게 해줍니다.

순서도를 코드로 옮긴다고 생각하면 됩니다.

### 세 가지 개념

- 상태(State): 그래프 전체가 공유하는 데이터입니다. 질문, 대화 내역, 중간 결과가 여기에 담깁니다.
- 노드(Node): 일을 하는 함수입니다. 상태를 받아서 바뀐 값을 돌려줍니다.
- 엣지(Edge): 노드와 노드를 잇는 선입니다. 다음에 어떤 노드를 실행할지 정합니다.

### 코드로 보기

문의 내용에 "환불"이 있으면 환불 담당으로, 없으면 일반 문의로 보내는 그래프입니다.

LLM 없이도 실행되는 예제라서 API 키가 필요 없습니다.

```bash
pip install -U langgraph
```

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

- `TypedDict` 는 "이 딕셔너리에는 이런 키가 있고 값은 이런 타입이다" 라고 적어 두는 Python 문법입니다. 여기서는 상태에 `question` 과 `answer` 가 있다고 알려줍니다.
- `Literal["refund", "general"]` 은 이 함수가 두 문자열 중 하나만 돌려준다는 뜻입니다.
- 노드는 바뀐 값만 돌려줍니다. `refund` 가 `answer` 만 돌려줘도 `question` 은 사라지지 않습니다. LangGraph가 돌려받은 값만 기존 상태에 덮어씁니다.
- `compile()` 은 노드와 엣지가 올바르게 연결됐는지 검사하고, 실행할 수 있는 그래프로 만듭니다. `invoke` 는 그다음에 호출할 수 있습니다.

<br>

흐름을 그림으로 그리면 이렇습니다.

```
            ┌─ "환불" 포함 ─→ refund ──┐
START ─ classify                       ├─→ END
            └─ 그 외 ───────→ general ─┘
```

실제 서비스에서는 `refund`, `general` 노드 안에서 LLM을 호출하거나 에이전트를 실행합니다.

LLM이 판단하는 단계와 코드로 정해둔 단계를 한 그래프 안에 섞을 수 있습니다.

### LangGraph가 제공하는 기능

- 체크포인트: 노드가 끝날 때마다 상태를 저장합니다. 실패하거나 멈춰도 그 지점부터 이어서 실행할 수 있습니다.
- 사람 개입(Human-in-the-loop): 실행을 멈추고 사람의 확인이나 수정을 받은 뒤 이어갑니다.
- 메모리: 대화 내역을 기억합니다. 한 대화 안에서의 기억과, 대화를 넘어서는 장기 기억을 구분합니다.
- 스트리밍: 답변이 다 만들어질 때까지 기다리지 않고, 만들어지는 대로 조금씩 내보냅니다. 채팅 화면에서 글자가 차례로 나타나는 방식입니다.

### LangChain과의 관계

LangChain의 `create_agent` 는 내부적으로 LangGraph 위에서 동작합니다.

LangChain은 자주 쓰는 에이전트 루프를 미리 그려둔 것이고, LangGraph는 그 그림을 직접 그리는 도구입니다.

공식 문서도 먼저 LangChain으로 시작하고, 상태와 흐름을 직접 제어해야 할 때 LangGraph를 쓰라고 안내합니다.

## LangSmith

### 왜 필요한가

일반 프로그램은 같은 입력에 같은 결과가 나옵니다.

에이전트는 그렇지 않습니다. 같은 질문에도 답이 달라지고, 어떤 도구를 몇 번 호출할지도 실행할 때마다 다릅니다.

그래서 답이 이상할 때 프롬프트가 문제였는지, 도구를 잘못 골랐는지, 도구가 엉뚱한 결과를 돌려줬는지 가려내기 어렵습니다.

`print` 로 단계마다 찍어 보는 데는 한계가 있습니다. LangSmith는 이 과정을 전부 기록해서 보여주는 서비스입니다.

### 하는 일

- 관측(Observability): 에이전트가 실행한 모든 단계를 기록합니다. 이 기록을 트레이스(trace)라고 합니다. 단계별 입력과 출력, 걸린 시간, 사용한 토큰을 화면에서 확인합니다.
- 평가(Evaluation): 질문과 기대 답변을 모아 데이터셋을 만들고, 프롬프트나 모델을 바꿨을 때 결과가 좋아졌는지 점수로 비교합니다. 일반 개발의 테스트 코드와 비슷한 역할입니다.
- 배포(Deployment): 만든 에이전트를 서버에 올려 운영합니다.

프론트엔드 개발에 비유하면, 트레이스는 브라우저 개발자 도구의 네트워크 탭과 비슷합니다.

요청이 어떤 순서로 나갔고 무엇이 돌아왔는지 한눈에 봅니다.

### 연결하기

[smith.langchain.com](https://smith.langchain.com) 에 가입하고 API 키를 발급받습니다.

LangChain이나 LangGraph를 쓰고 있다면 환경 변수 두 개만 설정하면 됩니다.

```bash
export LANGSMITH_TRACING=true
export LANGSMITH_API_KEY="발급받은 키"
```

코드는 바꾸지 않아도 됩니다.

이후 에이전트를 실행하면 LangSmith 화면에 트레이스가 쌓입니다.

<br>

LangSmith는 LangChain을 쓰지 않아도 사용할 수 있습니다.

OpenAI SDK, Anthropic SDK, Vercel AI SDK 같은 다른 도구로 만든 앱에도 연결됩니다.

LangChain과 LangGraph는 오픈소스지만 LangSmith는 회사가 운영하는 서비스이고, 사용량에 따라 요금이 생길 수 있습니다.

## 어떤 순서로 공부할까

1. LLM API를 직접 호출해 봅니다. OpenAI나 Anthropic SDK로 질문 하나를 보내고 답을 받아 봅니다. 프레임워크가 무엇을 대신해 주는지 알려면 먼저 직접 해봐야 합니다.
2. LangChain으로 도구가 있는 에이전트를 만듭니다. 위의 날씨 예제에서 시작해 도구를 하나씩 늘려 봅니다.
3. LangSmith를 연결합니다. 트레이스를 보면 에이전트 루프가 실제로 어떻게 도는지 이해하기 쉽습니다.
4. LangGraph로 흐름을 직접 그립니다. 분기, 사람 승인, 대화 기억이 필요해졌을 때 넘어갑니다.

<br>

검색으로 찾은 예전 글의 코드는 지금 버전에서 동작하지 않을 수 있습니다.

LangChain과 LangGraph는 1.0 버전에서 사용법이 많이 바뀌었습니다.

코드는 공식 문서를 기준으로 확인하세요.

---

- [LangChain 문서](https://docs.langchain.com/oss/python/langchain/overview)
- [LangChain 퀵스타트](https://docs.langchain.com/oss/python/langchain/quickstart)
- [LangGraph 문서](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph 퀵스타트](https://docs.langchain.com/oss/python/langgraph/quickstart)
- [LangSmith Observability 문서](https://docs.langchain.com/langsmith/observability)
