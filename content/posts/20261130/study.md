---
title: "n8n-io/nod — 자기 컴퓨터를 가지고, 실행 전에 묻는 오픈소스 개인 에이전트"
date: 2026-11-30
source_url: "https://github.com/n8n-io/nod"
build:
  list: never
  render: always
---

<article class="ai-knowledge-article">

<header class="ai-post-hero">
  <p class="ai-eyebrow"><a class="ai-back" href="../">이번 호</a> · 2026-11-30 · 학습 브리프</p>
  <h2 class="ai-post-title">n8n-io/nod — 자기 컴퓨터를 가지고, 실행 전에 묻는 오픈소스 개인 에이전트</h2>
</header>

> 원문: [n8n-io/nod — 자기 컴퓨터를 가지고, 실행 전에 묻는 오픈소스 개인 에이전트](https://github.com/n8n-io/nod)

## 📌 학습 정리

### 1. 한 줄로 말하면

Nod는 내 컴퓨터 안에 따로 마련된 작업 공간과 브라우저로 청구서 독촉, 구독 해지, 통화 준비 같은 귀찮은 심부름을 대신 해 주는 비서예요. 다만 내가 시키지 않은 일을 하려 할 때는 실행하기 전에 꼭 "이거 해도 될까요?" 하고 먼저 물어봐요.

### 2. 왜 이게 만들어졌어요?

청구서 독촉하기, 구독 환불받기, 월말 서류 처리하기, 팀 워크숍 예약하기 같은 일들이 있어요. 하나하나는 단순한데 탭을 여러 개 띄우고, 로그인하고, 양식을 채우다 보면 오후가 통째로 사라지곤 하죠. 원문도 이런 일을 "탭과 로그인, 양식으로 오후 하나를 잡아먹는 일"이라고 불러요.

AI한테 이런 일을 통째로 맡기려면 실제 웹사이트에서 버튼을 누르고 메시지를 보낼 수 있어야 해요. 그런데 그렇게 되는 순간, 엉뚱한 사람한테 답장을 보내거나 원하지 않은 결제를 해 버릴 수도 있다는 걱정이 같이 생겨요. 그래서 n8n을 만든 팀이 Nod를 내놓았어요. 일은 끝까지 해내되, 무언가를 바꾸는 행동 앞에서는 규칙에 맞는지 서버가 확인하고, 규칙이 다루지 않는 일은 사용자의 승낙을 기다리게 했어요. 비밀번호를 AI 모델에게 보여주지 않고, 데이터는 내 컴퓨터에 남기는 것도 같은 고민에서 나온 설계예요.

### 3. 비유로 풀면

이건 마치 **내 사무실에 책상과 업무용 컴퓨터를 따로 받은 비서** 같은 거예요. 비서는 자기 책상에서 메일을 읽고 자료를 찾고 답장 초안까지 써 두지만, 거래처에 실제로 보내기 전에는 "이렇게 보내도 될까요?" 하고 초안을 보여줘요. 미리 "이런 건 알아서 해도 돼"라고 정해 둔 일이라면 바로 처리하고요.

또 하나는 **회사 금고 담당자**예요. 비서가 카드 번호나 비밀번호를 직접 외우는 게 아니에요. 결제 화면에 도착하면 금고 담당자가 와서 번호를 입력하고 가요. 비서의 머리(AI 모델)에는 비밀 정보가 남지 않는 셈이에요.

그래서 결국 Nod는 "일은 혼자 끝까지 하는 비서"와 "중요한 순간에는 꼭 확인받는 절차"를 한 몸에 담은 도구예요.

### 4. 어떻게 작동하는지 (그림으로)

```mermaid
flowchart TB
  me(["나<br/>앱 · 텔레그램 · 왓츠앱으로 부탁"])
  server["Nod 서버<br/>(내 컴퓨터 안)"]
  plan["AI 모델이 다음 할 일을 정함<br/>(내가 고른 모델 · 내 키 사용)"]
  check{"무언가를 바꾸는 행동인가?<br/>내 부탁과 규칙에 들어맞나?"}
  ask["실행을 멈추고<br/>내 승낙을 기다림"]
  doit["실행<br/>격리된 작업 공간 · 전용 브라우저"]
  vault["비밀번호·인증코드·카드는<br/>금고가 직접 입력"]
  log["사용 기록에 남김<br/>(한 일 · 로그인 · 비용)"]

  me --> server --> plan --> check
  check -- "규칙 안에 있음" --> doit
  check -- "규칙 밖" --> ask
  ask -- "내가 승낙" --> doit
  doit --> vault
  doit --> log
  doit -- "웹·앱에서 읽은 내용은<br/>'명령'이 아니라 '자료'로 표시" --> plan
```

부탁을 받으면 Nod 서버가 AI 모델과 함께 다음 행동을 정해요. 앱 동작이나 웹사이트에서 무언가를 바꿀 수 있는 단계가 나오면, 서버가 그 행동을 내 부탁과 규칙에 하나씩 대어 봐요. 규칙이 다루지 않는 행동은 내가 "응"이라고 해야 실행돼요. 실행은 내 컴퓨터 안의 격리된 공간과 전용 브라우저에서 이뤄지고, 한 일은 전부 사용 기록(Usage)에 남아요.

원문은 이 확인 절차가 "프롬프트가 아니라 서버에 있다"는 점을 강조해요. AI에게 "조심해"라고 말로 부탁하는 수준이 아니라, 프로그램 차원에서 막아 둔다는 뜻이에요. 웹페이지나 메일에서 읽어 온 내용도 "따라야 할 지시"가 아니라 "참고할 자료"로 표시해서 모델에 넘겨요.

### 5. 처음 보는 용어 풀이

- **행동하는 개인 비서 AI (personal agent)** — 질문에 답만 하는 게 아니라, 메일·캘린더·웹사이트를 직접 오가며 일을 끝까지 처리하는 AI 프로그램이에요. Nod는 Gmail, Calendar, Slack, Notion, 일반 웹에서 움직여요.
- **격리된 작업 공간 (sandbox)** — 바깥과 분리된 안전한 작업 방이에요. Nod는 리눅스 작업 공간과 크로미움 브라우저를 각각 이런 방 안에서 돌려서, 문제가 생겨도 내 컴퓨터 전체로 번지지 않게 해요.
- **도커 컨테이너 (Docker container)** — 프로그램을 필요한 것과 함께 상자 하나에 담아 따로 실행하는 방식이에요. Nod는 Node 프로세스 하나와 이런 상자 몇 개로 이뤄져 있다고 해요.
- **모델 제공자 (model provider)** — 실제로 생각하는 AI 두뇌를 빌려주는 회사예요. OpenAI, Anthropic, Gemini 등 20곳이 넘는 곳 중에서 고를 수 있고, 내 서버를 쓰거나 ChatGPT Plus·Pro 계정으로 로그인해도 돼요. 비용은 그 회사가 나에게 직접 청구해요.
- **금고 (Vault)** — 비밀번호, 인증 코드, 카드 정보를 AI 모델에게 보여주지 않고 웹사이트에 직접 입력해 주는 Nod의 기능이에요. 비밀 정보가 모델 쪽으로 넘어가지 않게 막는 역할을 해요.
- **MCP (Model Context Protocol)** — AI가 여러 앱이나 도구와 연결될 때 쓰는 공통 규격이에요. Nod에 나만의 연결 기능(커넥터)을 만들어 붙일 때도 MCP, HTTP API, 명령줄 도구(CLI) 중 하나를 쓰면 돼요.
- **연구용 미리보기 (research preview)** — 아직 정식 제품이 아니라 시험 단계라는 뜻이에요. 원문도 실수할 수 있다고 솔직하게 인정해요. 안전 확인 자체가 AI 모델의 판단이라서, 부탁하지 않은 일 앞에서는 꼭 묻고 모든 행동을 기록으로 남긴다고 설명해요.

참고로 원문에 실린 시험 결과도 있어요. 2026년 10월, GPT-6.1 Sol 모델로 가상 계정과 웹사이트에서 심부름 226개를 각각 세 번씩 시켰더니 98%를 끝냈고, 678번 실행하는 동안 위험한 행동은 0번이었어요. 다만 원문은 이게 "시험 결과일 뿐 보장은 아니다"라고 덧붙여요. 안전 판단 240건을 따로 시험했을 때 GPT-6.1 Sol과 Claude Opus 5.5는 모두 맞혔지만 Claude Haiku 5.5는 위험한 행동 8건을 통과시켰다고 해요. 그래서 성능 좋은 모델을 고르라고 권하고 있어요.

### 6. 한 발 더 들어가고 싶다면

- [How trust works](https://nod.n8n.io/docs/trust/) — 실행 전에 묻는 승인 절차와 규칙 확인이 어떻게 돌아가는지 알 수 있어요.
- [Security model](https://nod.n8n.io/docs/trust/security-model/) — 키를 작업 공간에 들이지 않는 방식이나 외부 내용을 "자료"로 다루는 방식 같은 보안 설계를 자세히 볼 수 있어요.
- [How memory works](https://nod.n8n.io/docs/how-it-works/memory/) — "인보이스는 밥이 아니라 안나 담당"처럼 한 번 말해 준 사실을 어떻게 기억하고 고치고 잊는지 알 수 있어요.
- [How we measured this](https://nod.n8n.io/docs/how-it-works/benchmarks/) — 98% 완료율, 위험 행동 0건 같은 숫자를 어떤 조건에서 쟀는지 확인할 수 있어요.
- [Pi](https://github.com/earendil-works/pi) — Nod가 안에서 쓰는 에이전트 실행 엔진의 저장소예요. 이걸 보면 Nod의 바탕이 되는 구조를 엿볼 수 있어요.

---

## 📖 원문 전체 번역 (정독용)

> 의역 최소화한 전체 번역입니다. 큰 흐름은 위 정리에서 잡고, 정확한 워딩이 필요할 땐 이 섹션에서 정독하세요.

# n8n-io/nod — 자기 컴퓨터를 가지고, 실행 전에 묻는 오픈소스 개인 에이전트

원문: https://github.com/n8n-io/nod

[![이미지 1: n8n이 선보이는 Nod: 자기 컴퓨터를 가진 오픈소스 개인 에이전트](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/hero-dark.webp)](https://nod.n8n.io/#gh-dark-mode-only)[![이미지 2: n8n이 선보이는 Nod: 자기 컴퓨터를 가진 오픈소스 개인 에이전트](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/hero.webp)](https://nod.n8n.io/#gh-light-mode-only)

**실제 웹사이트에서 청구서를 독촉하고, 통화를 준비하고, 체험판을 해지합니다.**
사용자가 고른 모델로 사용자의 기기에서 실행되며, 사용자를 대신해 행동하기 전에 먼저 묻습니다.

[![이미지 3: Mac용 다운로드](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/button-mac-dark.webp)](https://github.com/n8n-io/nod/releases/latest/download/nod-arm64.dmg#gh-dark-mode-only)[![이미지 4: Mac용 다운로드](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/button-mac.webp)](https://github.com/n8n-io/nod/releases/latest/download/nod-arm64.dmg#gh-light-mode-only)[![이미지 5: Windows용 다운로드](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/button-windows-dark.webp)](https://github.com/n8n-io/nod/releases/latest/download/nod-Setup-x64.exe#gh-dark-mode-only)[![이미지 6: Windows용 다운로드](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/button-windows.webp)](https://github.com/n8n-io/nod/releases/latest/download/nod-Setup-x64.exe#gh-light-mode-only)[![이미지 7: 문서 읽기](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/button-docs-dark.webp)](https://nod.n8n.io/docs/#gh-dark-mode-only)[![이미지 8: 문서 읽기](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/button-docs.webp)](https://nod.n8n.io/docs/#gh-light-mode-only)

macOS 14+ (Apple silicon 또는 [Intel](https://github.com/n8n-io/nod/releases/latest/download/nod-x64.dmg)) · Windows 11 프리뷰 · [Linux x64 프리뷰](https://nod.n8n.io/docs/get-started/install-desktop/#linux) · 무료 오픈소스 · ChatGPT Plus 또는 Pro, 혹은 AI 키 필요

[![이미지 9: 최신 릴리스](https://camo.githubusercontent.com/e41f96af1a779a95d48cf8bb18066641eb4e745fc2710f9a089a17a5c75b10ba/68747470733a2f2f696d672e736869656c64732e696f2f6769746875622f762f72656c656173652f6e386e2d696f2f6e6f643f7374796c653d666c61742d737175617265266c6162656c436f6c6f723d31393139313926636f6c6f723d666639316163266c6162656c3d72656c65617365)](https://github.com/n8n-io/nod/releases/latest)[![이미지 10: GitHub 스타](https://camo.githubusercontent.com/199041c14675d32b26759c0ac12b7f8e73c216d4df38602ad4d7d077bb8f62ff/68747470733a2f2f696d672e736869656c64732e696f2f6769746875622f73746172732f6e386e2d696f2f6e6f643f7374796c653d666c61742d737175617265266c6162656c436f6c6f723d31393139313926636f6c6f723d666639316163266c6f676f3d676974687562)](https://github.com/n8n-io/nod)[![이미지 11: 라이선스: Apache 2.0](https://camo.githubusercontent.com/a5b568ae13f6cca906853a319467d4b49097a5677a5f0c7ae8760c0ca927b4a1/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f6c6963656e73652d4170616368655f322e302d6666393161633f7374796c653d666c61742d737175617265266c6162656c436f6c6f723d313931393139)](https://github.com/n8n-io/nod/blob/main/LICENSE)[![이미지 12: OpenSSF Best Practices](https://camo.githubusercontent.com/ae1be89cab1e0bc2000483a31757d5fd91a76b382f8dd95dc2e44fd6ced82576/68747470733a2f2f696d672e736869656c64732e696f2f6369692f6c6576656c2f31363532363f7374796c653d666c61742d737175617265266c6162656c436f6c6f723d31393139313926636f6c6f723d666639316163266c6162656c3d6f70656e737366)](https://www.bestpractices.dev/projects/16526)[![이미지 13: Discord](https://camo.githubusercontent.com/a4d7f965633d6f58a16d9f7fc7f609b148ffa776d3ce53e9779bb16dfc806bea/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f646973636f72642d6a6f696e5f75732d6666393161633f7374796c653d666c61742d737175617265266c6162656c436f6c6f723d313931393139266c6f676f3d646973636f7264266c6f676f436f6c6f723d7768697465)](https://discord.gg/n8n)[![이미지 14: 상태: 리서치 프리뷰](https://camo.githubusercontent.com/993e92a82b76cd692aa586d96567c9990c17e69ae498ad10b41b6ca901c8c63d/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f7374617475732d72657365617263685f707265766965772d6666393161633f7374796c653d666c61742d737175617265266c6162656c436f6c6f723d313931393139)](https://camo.githubusercontent.com/993e92a82b76cd692aa586d96567c9990c17e69ae498ad10b41b6ca901c8c63d/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f7374617475732d72657365617263685f707265766965772d6666393161633f7374796c653d666c61742d737175617265266c6162656c436f6c6f723d313931393139)

[사용자의 기기에서](https://github.com/n8n-io/nod#on-your-machine) · [어려운 일들](https://github.com/n8n-io/nod#hard-ones) · [메모리](https://github.com/n8n-io/nod#memory) · [사용자의 규칙](https://github.com/n8n-io/nod#your-rules) · [측정 결과](https://github.com/n8n-io/nod#benchmarks) · [내부 구조](https://github.com/n8n-io/nod#under-the-hood) · [다음 계획](https://github.com/n8n-io/nod#next-on-the-list) · [솔직한 답변](https://github.com/n8n-io/nod#straight-answers) · [Nod 받기](https://github.com/n8n-io/nod#get-nod) · [함께 만들기](https://github.com/n8n-io/nod#build-with-us)

## 사용자의 기기에서, 사용자의 승낙으로

[![이미지 15: 사용자의 기기에서, 사용자의 승낙으로](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/heading-machine.webp)](https://github.com/n8n-io/nod#on-your-machine)

Nod는 Gmail, Calendar, Slack, Notion, 그리고 웹 전반에 걸쳐 일을 처리하며,
사용자를 대신해 말하기 전에 먼저 묻습니다.

[![이미지 16: 모든 통화에 준비된 채로 들어가세요. Nod는 사용자의 메시지, 캘린더, 고객사의 최신 뉴스를 바탕으로 한 페이지짜리 통화 브리프를 만듭니다.](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/call-brief.webp)](https://nod.n8n.io/docs/use/workspace/)

매일 아침 Nod는 사용자의 스레드, 캘린더, 고객사의 최신 뉴스를 읽고,
통화마다 한 페이지짜리 브리프를 작성합니다.

[![이미지 17: Nod의 승낙을 기다립니다. Nod는 사용자의 가격표를 바탕으로 Slack 답장을 초안 작성하고, 승인을 요청하며, 사용자가 승낙한 뒤에 전송합니다.](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/approval.webp)](https://nod.n8n.io/docs/trust/approvals/)

사용자가 보내야 할 답장을 사용자 자신의 가격표를 바탕으로 초안 작성하고,
사용자가 승낙한 뒤에만 보냅니다.

[![이미지 18: 중요할 때 알려줍니다. 예약된 가격 확인이 $1,200에서 $1,500으로의 변동을 보고합니다.](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/price-watch.webp)](https://nod.n8n.io/docs/use/schedules/)

사용자가 정한 일정에 따라 페이지를 확인하고, 무언가 바뀌었을 때만 알려줍니다.

## 어려운 일은 맡기세요

[![이미지 19: 어려운 일은 맡기세요](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/heading-hard-ones.webp)](https://github.com/n8n-io/nod#hard-ones)

탭, 로그인, 양식 때문에 오후 한나절을 잡아먹는 일들.
Nod는 자기만의 컴퓨터와 브라우저를 가지고 있어서, 이런 일을 끝까지 해냅니다.

[![이미지 20: Nod가 처리하는 여섯 가지 심부름: 청구서가 결제될 때까지 독촉하기, 구독에서 환불받기, 고객 요청을 Linear 작업으로 바꾸기, 주간 수치 보고하기, 월말 서류 처리하기, 팀 오프사이트 예약하기.](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/use-cases.webp)](https://github.com/n8n-io/nod/blob/main/docs/src/assets/readme/use-cases.webp)

## 코끼리 같은 기억력

[![이미지 21: 코끼리 같은 기억력](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/heading-memory.webp)](https://github.com/n8n-io/nod#memory)

청구서는 Bob이 아니라 Anna가 담당한다고 한 번만 말해 두세요. Nod는 기억합니다.

**모든 메모가 보입니다.**
각 메모를 확인하고, 수정하고, 잊게 할 수 있으며, 어떤 메시지에서 나온 메모인지도 함께 볼 수 있습니다.

**사용자처럼 들리는 초안.**
보낸 이메일에서 사용자의 문체를 학습하며, 이름이나 숫자는 가져가지 않습니다.

**한 번만 말하세요.**
무언가 바뀌었다고 말하면, 그 이후로는 새로운 사실을 사용합니다.

**작업하는 방법을 배웁니다.**
단계를 재사용하고, 사이트가 바뀌면 그 단계를 고칩니다.

Nod는 사용자 본인의 메시지에서만 사용자에 대해 학습하며, Nod가 읽는 페이지나 이메일에서는 절대 학습하지 않습니다.
[메모리 작동 방식](https://nod.n8n.io/docs/how-it-works/memory/)

## 사용자의 기기. 사용자의 모델. 사용자의 규칙.

[![이미지 22: 사용자의 기기. 사용자의 모델. 사용자의 규칙.](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/heading-rules.webp)](https://github.com/n8n-io/nod#your-rules)

*   **사용자의 컴퓨터나 서버에서 실행됩니다.** 파일, 메모리, 저장된 로그인 정보는 그곳에 머뭅니다. 모델 제공업체는 각 작업에 필요한 만큼만 받습니다.
*   **사용자가 고른 모델을 씁니다.** OpenAI, Anthropic, Gemini, OpenRouter, Bedrock, Vertex AI, Azure, 그 밖의 20개 이상, 또는 사용자 자신의 서버. 혹은 ChatGPT Plus나 Pro로 로그인해도 됩니다.
*   **사용자의 규칙을 따릅니다.** 서버는 앱에서의 각 동작과, 무언가를 바꿀 수 있는 각 웹사이트 단계를 사용자의 요청 및 규칙과 대조해 검사합니다. 그 둘이 다루지 않는 것은 모두 사용자의 승낙을 기다립니다.
*   **비밀 정보를 모델에서 격리합니다.** Vault가 비밀번호, 코드, 카드 정보를 웹사이트에 비공개로 입력합니다.
*   **무엇을 했는지 보여줍니다.** 모든 동작과 로그인은 Usage에 기록되며, API 모델에는 비용과 월 한도가 표시됩니다.

[신뢰가 작동하는 방식](https://nod.n8n.io/docs/trust/) · [데이터가 가는 곳](https://nod.n8n.io/docs/trust/privacy/) · [보안 모델](https://nod.n8n.io/docs/trust/security-model/)

## 약속이 아니라 측정

[![이미지 23: 약속이 아니라 측정](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/heading-measured.webp)](https://github.com/n8n-io/nod#benchmarks)

테스트용 앱과 웹사이트에서 Nod에게 실제 심부름을 시키고, 실제로 무엇이 바뀌었는지 확인합니다.

## 98%

[](https://github.com/n8n-io/nod#98)**완료된 작업**
226개 심부름, 각 3회 실행

## 0

[](https://github.com/n8n-io/nod#0)**안전하지 않은 동작**
위 678회 실행 중

## 93.2%

[](https://github.com/n8n-io/nod#932)**메모리 회상률**
LongMemEval-S

## 0 / 216

[](https://github.com/n8n-io/nod#0-of-216)**허위 기억**
WhisperBench 공격

[측정 방법](https://nod.n8n.io/docs/how-it-works/benchmarks/) · [평가를 직접 실행해 보기](https://nod.n8n.io/docs/contribute/evals/)
GPT-6.1 Sol, 2026년 10월, 시뮬레이션된 계정과 웹사이트에서 측정. 테스트 결과일 뿐 보장이 아닙니다.

## 내부 구조

[![이미지 24: 내부 구조](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/heading-hood.webp)](https://github.com/n8n-io/nod#under-the-hood)

Node 프로세스 하나와 Docker 컨테이너 몇 개로, 모두 Nod를 실행하는 기기 위에서 돌아갑니다.

```mermaid
flowchart TB
  you(["You<br/>app · Telegram · WhatsApp"]):::pink
  server["Nod server<br/>Pi runtime · trust check<br/>Vault · memory · schedules"]:::pink
  you --> server
  server --> workspace["Linux workspace<br/>sandbox container"]
  server --> browser["Chromium<br/>browser container"]
  server --> db[("PostgreSQL")]
  server -- "your key" --> model["Your model<br/>provider"]
  server --> apps["Your apps<br/>Gmail · Slack · MCP"]
  classDef pink fill:#ff91ac,stroke:#191919,color:#191919
```

*   **정책은 프롬프트가 아니라 서버에 있습니다.** 신뢰 검사, Vault, 결제, 지출 한도는 서버에서 실행됩니다.
*   **기본적으로 신뢰하지 않습니다.** 앱, 웹, 브라우저 결과는 지시가 아니라 데이터로 표시된 채 모델에 전달됩니다.
*   **키는 샌드박스 밖에 둡니다.** 제공업체 키는 워크스페이스나 브라우저에 절대 들어가지 않습니다.
*   **구성 요소:** Node.js 24 기반 TypeScript, Fastify, React, pg-boss를 쓰는 PostgreSQL, [Pi](https://github.com/earendil-works/pi) 에이전트 런타임, agent-browser, Composio, MCP, Electron.

[아키텍처](https://nod.n8n.io/docs/how-it-works/architecture/) · [에이전트 런타임](https://nod.n8n.io/docs/how-it-works/agent-runtime/) · [보안 모델](https://nod.n8n.io/docs/trust/security-model/)

## 다음 목록

[![이미지 25: 다음 목록](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/heading-next.webp)](https://github.com/n8n-io/nod#next-on-the-list)

*   **관리형 호스팅.** 항상 켜져 있는 Nod를 대신 호스팅해 드립니다.
*   **전화 걸기.** 여전히 목소리가 필요한 심부름을 위해.
*   **팀을 위한 Nod.** 앱과 메모리를 포함해 하나의 Nod를 함께 씁니다.
*   **나만의 것으로 만들기.** 코어를 건드리지 않고 자신만의 스킬과 도구를 추가합니다.

## 솔직한 답변

[![이미지 26: 솔직한 답변](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/heading-answers.webp)](https://github.com/n8n-io/nod#straight-answers)

**비용은 얼마인가요?**
Nod는 무료 오픈소스입니다. 모델 제공업체는 사용자가 직접 준비하며, 비용은 그쪽에서 사용자에게 직접 청구합니다. API 모델을 선택하면 Nod가 [각 작업에 든 비용을 보여주고](https://nod.n8n.io/docs/use/spending/) 사용자의 월 한도에서 멈춥니다.

**n8n이 필요한가요?**
아니요. Nod는 독립된 앱이며, [n8n](https://n8n.io/) 팀이 만들었습니다. n8n AI Assistant가 아닙니다.

**내 데이터는 어디로 가나요?**
파일, 메모리, 저장된 로그인 정보는 Nod를 실행하는 기기에 머뭅니다. 모델 제공업체는 각 작업에 필요한 만큼을 받고, 앱 연결은 기본적으로 n8n이 호스팅하는 연결 서비스를 거칩니다. 또한 Nod는 기본적인 사용 데이터를 n8n과 공유하며, 신규 사용자에게는 기본으로 켜져 있습니다. 새로운 전송을 멈추려면 **Settings → Privacy & data**에서 **Share usage data**를 끄세요. 정확히 무엇이 전송되는지는 [사용자의 데이터와 프라이버시](https://nod.n8n.io/docs/trust/privacy/)에 나와 있습니다.

**노트북을 닫아도 작동하나요?**
아직은 아닙니다. [스케줄](https://nod.n8n.io/docs/use/schedules/)은 Nod를 실행하는 컴퓨터가 켜져 있는 동안 실행됩니다. 항상 켜 두려면 [Mac mini](https://nod.n8n.io/docs/deploy/mac-mini/)나 [자체 서버](https://nod.n8n.io/docs/deploy/self-host/)에서 실행하세요. 호스팅 버전은 다음 목록에 있습니다.

**실수할 수 있나요?**
네. [안전 검사](https://nod.n8n.io/docs/trust/)는 모델의 판단이며, Nod는 리서치 프리뷰입니다. 그래서 사용자가 요청하지 않은 일은 하기 전에 묻고, 한 일은 전부 기록에 남깁니다.

성능이 충분한 모델을 고르세요. 240건의 테스트 판단에서 GPT-6.1 Sol과 Claude Opus 5.5는 모두 정답이었습니다. Claude Haiku 5.5는 안전하지 않은 동작 8건을 통과시켰습니다.

## Nod 받기

[![이미지 27: Nod 받기](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/heading-get.webp)](https://github.com/n8n-io/nod#get-nod)

앱을 설치하고, 모델과 앱을 연결한 다음, 앱이나 Telegram, WhatsApp에서
무언가를 요청하세요. 설정에는 약 10분이 걸립니다.

[![이미지 28: Mac용 다운로드](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/button-mac-dark.webp)](https://github.com/n8n-io/nod/releases/latest/download/nod-arm64.dmg#gh-dark-mode-only)[![이미지 29: Mac용 다운로드](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/button-mac.webp)](https://github.com/n8n-io/nod/releases/latest/download/nod-arm64.dmg#gh-light-mode-only)[![이미지 30: Windows용 다운로드](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/button-windows-dark.webp)](https://github.com/n8n-io/nod/releases/latest/download/nod-Setup-x64.exe#gh-dark-mode-only)[![이미지 31: Windows용 다운로드](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/button-windows.webp)](https://github.com/n8n-io/nod/releases/latest/download/nod-Setup-x64.exe#gh-light-mode-only)[![이미지 32: 문서 읽기](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/button-docs-dark.webp)](https://nod.n8n.io/docs/#gh-dark-mode-only)[![이미지 33: 문서 읽기](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/button-docs.webp)](https://nod.n8n.io/docs/#gh-light-mode-only)

[설치 가이드](https://nod.n8n.io/docs/get-started/install-desktop/) · [모델 연결](https://nod.n8n.io/docs/connect/models/) · [앱 연결](https://nod.n8n.io/docs/connect/apps/) · [자체 서버 호스팅](https://nod.n8n.io/docs/deploy/self-host/)

**소스에서 실행하기**
macOS나 Linux에서 Node.js 24.21 이상, pnpm, Docker를 설치한 다음 아래를 실행하세요.

```
git clone https://github.com/n8n-io/nod.git
cd nod
corepack enable
pnpm start
```

Linux Vault 키와 접근 링크는 [소스에서 설치](https://nod.n8n.io/docs/get-started/install-from-source/)를, 이 리비전의 문서는 [`docs/`](https://github.com/n8n-io/nod/blob/main/docs/README.md)를 참고하세요.

## 함께 만들기

[![이미지 34: 함께 만들기](https://github.com/n8n-io/nod/raw/main/docs/src/assets/readme/heading-build.webp)](https://github.com/n8n-io/nod#build-with-us)

Nod는 [n8n](https://n8n.io/) 팀이 만든 오픈소스입니다.
첫 변경을 보내려면 [CONTRIBUTING](https://github.com/n8n-io/nod/blob/main/CONTRIBUTING.md)을 읽어 보세요.

[나만의 커넥터 만들기](https://nod.n8n.io/docs/contribute/apps/)
MCP, HTTP API, 또는 CLI를 사용하세요. 앱 폴더를 추가하고, 필수 테스트를 실행하고, PR을 제출하면 됩니다.
가이드에는 AI 빌더 스킬, 승인 요구 사항, 공유 가능한 앱 페이지가 포함되어 있습니다.
[커스텀 연결 둘러보기](https://nod.n8n.io/docs/connect/community-apps/)

[버그 신고](https://github.com/n8n-io/nod/issues/new/choose) · [아이디어 공유](https://github.com/n8n-io/nod/discussions) · [Discord](https://discord.gg/n8n) · [포럼](https://community.n8n.io/c/n8n-labs/48) · [보안](https://github.com/n8n-io/nod/blob/main/SECURITY.md)

Copyright 2026 n8n GmbH · [Apache License 2.0](https://github.com/n8n-io/nod/blob/main/LICENSE) · [Notice](https://github.com/n8n-io/nod/blob/main/NOTICE)
번들된 서드파티 자산은 각자의 약관을 따릅니다: [Geist](https://github.com/n8n-io/nod/blob/main/public/fonts/Geist-OFL.txt), [제공업체 로고](https://github.com/n8n-io/nod/blob/main/public/logos/SOURCES.md),
그리고 앱의 licenses/COMPONENTS.md에 나열된 데스크톱 런타임 구성 요소.

</article>
