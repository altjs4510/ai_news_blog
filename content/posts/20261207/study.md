---
title: "stablyai/orca — 내 구독(Claude Code·Codex·Grok 등)으로 봇 여러 개를 데스크톱·모바일·원격 런타임에서 운영"
date: 2026-12-07
source_url: "https://github.com/stablyai/orca"
build:
  list: never
  render: always
---

<article class="ai-knowledge-article">

<header class="ai-post-hero">
  <p class="ai-eyebrow"><a class="ai-back" href="../">이번 호</a> · 2026-12-07 · 학습 브리프</p>
  <h2 class="ai-post-title">stablyai/orca — 내 구독(Claude Code·Codex·Grok 등)으로 봇 여러 개를 데스크톱·모바일·원격 런타임에서 운영</h2>
</header>

> 원문: [stablyai/orca — 내 구독(Claude Code·Codex·Grok 등)으로 봇 여러 개를 데스크톱·모바일·원격 런타임에서 운영](https://github.com/stablyai/orca)

## 📌 학습 정리

### 1. 한 줄로 말하면

Orca는 이미 쓰고 있는 AI 코딩 도우미(Claude Code, Codex 등)를 여러 개 한 화면에 모아 두는 작업 공간이에요. 슬랙이나 휴대폰으로 일을 맡겨 두면 알아서 진행하고, 사람 손이 필요할 때만 불러 줘요.

### 2. 왜 이게 만들어졌어요?

요즘 코딩을 대신해 주는 AI 도우미는 대부분 터미널에서 하나씩 띄워 쓰는 방식이에요. 처음에는 하나로 충분하지만, 버그 수정·리뷰 반영·의존성 업데이트처럼 일이 여러 갈래로 늘어나면 창을 여러 개 띄워야 해요. 그러다 보면 어느 도우미가 무슨 일을 하고 있는지, 누가 내 답을 기다리는지 놓치기 쉬워요. 노트북을 덮으면 작업이 멈추고, 자리를 비운 사이 도우미가 질문을 남겨도 알아채기 어렵다는 점도 불편했어요. Orca는 이렇게 흩어진 도우미들을 한곳에서 운영하고, 자리에 없을 때도 일이 계속 굴러가게 하려고 나온 도구로 보여요.

### 3. 비유로 풀면

이건 마치 프리랜서 여러 명과 일하는 팀장의 업무 보드 같은 거예요. 프리랜서(AI 도우미)는 각자 자기 회사 소속이고 계약(구독)도 따로 맺었지만, 팀장은 보드 하나에서 일을 나눠 주고 진행 상황을 보고, 결과물에 메모를 달아 돌려보내요.

조금 더 들어가면, 큰 일을 맡은 선임 한 명이 일을 쪼개서 후배들에게 각자 다른 책상을 주고 동시에 시키는 장면과도 비슷해요. 책상이 분리돼 있으니 서로의 작업을 건드리지 않아요.

그래서 결국 Orca는 AI를 새로 만드는 도구가 아니에요. 이미 가진 AI 도우미들에게 일을 나눠 주고 지켜보고 검토하는 "운영 보드" 역할을 해요.

### 4. 어떻게 작동하는지 (그림으로)

```mermaid
flowchart TD
    A[사람이 슬랙·리니어·깃허브·휴대폰에서 일을 맡김] --> B[Orca 봇이 요청을 받음]
    B --> C[내 구독으로 쓰는 AI 도우미가 실행됨<br/>예: Claude Code, Codex]
    C --> D{일이 큰가?}
    D -- 크면 --> E[대표 도우미가 일을 여러 조각으로 나눔]
    E --> F[작업자 도우미들이 각자 분리된 작업 공간에서 동시에 일함]
    F --> G[결과를 대표 도우미에게 모음]
    D -- 작으면 --> G
    G --> H[테스트를 거친 변경 제안이 올라옴]
    H --> I[사람이 Orca에서 바뀐 부분을 보고 메모를 남김]
    I -- 고칠 점이 있으면 --> C
    C -. 사람 판단이 필요할 때 .-> J[휴대폰으로 알림 → 채팅으로 답장]
    J -.-> C
```

사람은 익숙한 곳(슬랙, 이슈 관리 도구, 휴대폰)에서 일을 던지기만 하면 돼요. 그러면 내 계정으로 연결된 AI 도우미가 일을 하고, 큰 작업은 여러 작업자에게 나눠서 동시에 처리한 뒤 결과를 모아 와요. 마지막에 사람이 바뀐 내용을 검토하고 피드백을 보내면 도우미가 다시 고치는 흐름이에요. 작업은 노트북이 아니라 원격 서버나 클라우드 가상 머신에서도 돌릴 수 있어서, 노트북이 잠들어도 계속 진행된다고 원문은 설명해요.

### 5. 처음 보는 용어 풀이

- **명령줄로 돌아가는 AI 도우미 (CLI agent)** — 마우스 대신 글자로 명령을 주고받는 까만 창(터미널)에서 실행되는 AI 코딩 도우미예요. Orca는 "터미널에서 돌아가면 Orca에서도 돌아간다"고 할 만큼 이런 도우미를 폭넓게 지원한다고 해요.
- **여러 도우미 지휘하기 (orchestration)** — 큰 일을 한 도우미에게 맡기면, 그 도우미가 일을 쪼개 다른 도우미들에게 나눠 주고 결과를 모아 오는 방식이에요. 오케스트라 지휘자처럼 여러 연주자를 맞춰 움직이게 한다는 뜻이에요.
- **분리된 작업 사본 (worktree)** — 같은 코드 저장소를 작업마다 따로 펼쳐 둔 복사본 같은 거예요. 여러 도우미가 동시에 일해도 서로의 수정이 섞이지 않게 해 줘요.
- **변경 제안서 (pull request)** — "코드를 이렇게 바꾸고 싶어요" 하고 동료에게 검토를 요청하는 묶음이에요. Orca 봇은 일을 마치면 테스트를 거친 변경 제안서를 돌려준다고 해요.
- **바뀐 부분 비교 보기 (diff)** — 수정 전과 후를 나란히 놓고 어떤 줄이 달라졌는지 보여 주는 화면이에요. Orca에서는 바뀐 줄 바로 옆에 메모를 남겨 도우미에게 돌려보낼 수 있어요.
- **원격 접속 서버 (SSH host)** — 내 컴퓨터가 아닌 다른 컴퓨터에 안전하게 접속해 작업하는 방식이에요. 여기서 도우미를 돌리면 내 노트북을 꺼도 작업이 이어져요.
- **봇의 성격·기억 파일 (SOUL.md, MEMORY.md)** — 봇이 어떤 성격으로 일하고 무엇을 기억하는지 적어 둔 평범한 문서 파일이에요. 사람이 직접 열어 읽고 고칠 수 있다는 게 특징이에요.

### 6. 한 발 더 들어가고 싶다면

- [stablyai/orca GitHub 저장소](https://github.com/stablyai/orca) — 이걸 보면 지원하는 AI 도우미 전체 목록과 설치 방법(macOS·Windows·Linux, 모바일 앱)을 한눈에 볼 수 있어요. 기여 방법을 담은 CONTRIBUTING.md 안내도 여기 있어요.
- [orca.dev](https://orca.dev) — 이걸 보면 데스크톱 앱을 바로 내려받을 수 있어요. 원문에서는 기능이 거의 매일 추가돼서 README 목록보다 변경 기록(changelog)이 실제 기능 목록에 더 가깝다고 안내하고 있어요.

---

## 📖 원문 전체 번역 (정독용)

> 의역 최소화한 전체 번역입니다. 큰 흐름은 위 정리에서 잡고, 정확한 워딩이 필요할 땐 이 섹션에서 정독하세요.

# Orca

中文 · 日本語 · 한국어 · Español · Français · Português · Türkçe · Русский

**에이전트 IDE 안의 봇.**

오픈 소스. 모든 것을 직접 가져와 쓰세요. 내 Claude Code나 Codex, 내 로컬 또는 원격 머신, 내 도구를 그대로 씁니다. Slack이나 휴대폰에서 요청하세요. 봇이 사용자를 필요로 할 때는 탭 하나만 넘기면 됩니다.

[Orca 다운로드](https://orca.dev) · [봇 둘러보기 →](https://orca.dev)

## 기능

### Orca Bots
Slack, Linear, GitHub에서 봇에게 버그 수정을 요청하고, 테스트를 마친 pull request가 올라오면 돌아와 확인하세요. 봇은 사용자 자신의 Claude Code나 Codex에서 실행됩니다. 봇의 작업을 Orca에서 열어 검토하거나 직접 개입할 수 있습니다.

[개요](https://orca.dev) · [보안](https://orca.dev) · [문서 →](https://orca.dev)

### Chat 또는 Terminal
어떤 에이전트든 Chat UI로, 또는 원시 CLI 그대로 실행할 수 있으며, 컨텍스트를 잃지 않고 대화를 둘 사이에서 옮길 수 있습니다.

[문서 →](https://orca.dev)

### 에이전트 오케스트레이션
큰 작업을 에이전트 하나에게 넘기세요. 그 에이전트가 작업을 나누고, 각자의 워크스페이스에서 worker 에이전트를 시작하며, 그 결과를 다시 사용자에게 가져옵니다.

[문서 →](https://orca.dev)

### 어디서든 실행
Remote Orca Server와 페어링하거나, 임의의 SSH 호스트에서 작업하거나, worktree마다 전용 클라우드 VM을 줄 수 있습니다. 노트북이 잠자기 상태가 되어도 에이전트는 계속 실행됩니다.

[문서 →](https://orca.dev)

### 모바일 앱
Orca를 모바일 앱과 페어링하면 에이전트가 사용자를 필요로 할 때 알림을 받고, 채팅으로 답하고, 자리를 비운 동안에도 어느 머신에서든 작업을 계속 진행시킬 수 있습니다.

[iOS App Store](https://orca.dev) · [Google Play](https://orca.dev) · [Android APK 0.0.73](https://orca.dev) · [문서 →](https://orca.dev)

### AI 출력물 검토
diff를 검토하고, 변경된 정확한 줄에 메모를 남기고, 초점을 맞춘 피드백을 에이전트에게 돌려보낼 수 있습니다.

[문서 →](https://orca.dev)

### Git 연동
diff를 바탕으로 커밋 메시지와 pull request를 초안으로 작성하고, 실패한 체크나 PR 리뷰 코멘트를 에이전트에게 보내 고치게 할 수 있습니다.

[문서 →](https://orca.dev)

### 병렬 Worktree
작업을 격리된 환경으로 빠르게 나누어, 여러 에이전트가 서로 간섭하지 않고 나란히 작업할 수 있습니다.

[문서 →](https://orca.dev)

### Design Mode
Orca의 브라우저에서 아무 요소나 클릭하면 그 HTML, 스타일, 셀렉터가 복사되며, 이를 에이전트의 채팅에 붙여넣을 수 있습니다.

[문서 →](https://orca.dev)

### GitHub & Linear 네이티브 지원
GitHub와 Linear의 작업을 한곳에서 확인하고, 구현할 준비가 되면 각 작업마다 워크스페이스를 시작할 수 있습니다.

[문서 →](https://orca.dev)

### Orca CLI
Orca에서 할 수 있는 모든 일을 에이전트도 할 수 있습니다. worktree 생성, worker 시작, 브라우저와 데스크톱 앱 조작, 자동화 예약까지 모두 커맨드 라인에서 가능합니다.

[문서 →](https://orca.dev)

### 플러그인
커뮤니티가 만든 테마, 에디터, 언어, 패널을 클릭 한 번으로 설치할 수 있습니다.

[플러그인 둘러보기 →](https://orca.dev)

### 무엇이든 분할
에이전트, 터미널, 브라우저, diff를 작업에 맞게 구성한 분할 창에 나란히 배치할 수 있습니다.

[문서 →](https://orca.dev)

### 그 밖에 포함된 기능

- **Bot Schedules & Triggers**: 평일 9시마다, 또는 pull request가 열리거나 체크가 실패하거나 webhook이 발동할 때 봇을 실행합니다.
- **Bot Memory in Markdown**: 봇의 soul과 memory는 사용자가 읽고 편집할 수 있는 일반 Markdown 파일(`SOUL.md`, `MEMORY.md`)입니다.
- **Drag Files to Agents**: 탐색기의 파일이나 데스크톱의 이미지를 에이전트의 프롬프트로 바로 끌어다 놓을 수 있습니다.
- **Jump Anywhere**: 단축키 하나로 모든 레포와 호스트에 걸친 어느 워크스페이스나 탭으로든 이동합니다.
- **Rich Previews**: 이미지, PDF, Markdown을 이를 만든 에이전트 옆, 워크스페이스 안에서 바로 엽니다.
- **Mobile Emulator**: 에이전트 옆에서 iOS Simulator나 Android 에뮬레이터를 실행하고, 에이전트가 직접 탭하고 입력하며 자기 작업을 확인하게 할 수 있습니다.
- **Dictation**: 단축키를 누르고 말하세요. Orca가 말한 내용을 에이전트의 프롬프트나 터미널에 입력해 줍니다.
- **Usage & Accounts**: 에이전트 한도를 얼마나 썼고 언제 초기화되는지 확인하고, 로그아웃 없이 계정을 전환할 수 있습니다.
- **Automations**: 어느 레포에서든 실행되도록 프롬프트를 예약합니다. 야간 의존성 업데이트, 주간 트리아지, 불안정한(flaky) 테스트 점검 등이 가능합니다.
- **Computer Use**: CLI나 API가 없을 때, 에이전트가 데스크톱 앱과 외부 브라우저를 보고 직접 조작할 수 있습니다.
- **그리고 정말 많은 기능**: 매일 배포하기 때문에 이 목록은 늘 뒤처져 있습니다. 실제 기능 목록은 [changelog](https://orca.dev)입니다.

## 지원 에이전트

**모든 CLI 에이전트**와 함께 동작합니다. 터미널에서 실행되면 Orca에서도 실행됩니다.

Claude Code · Codex · Grok · Cursor · GitHub Copilot · Muse · DeepSeek Harness · ZCode · OpenCode · MiMo Code · Amp · OpenClaude · Antigravity · Pi · oh-my-pi · Hermes Agent · Devin · Goose · Auggie · Autohand Code · Charm · Cline · CodeBuddy · Codebuff · Freebuff · Command Code · Continue · Droid · Kilocode · Kimi · Kiro · Mistral Vibe · Qwen Code · Rovo Dev · + 모든 CLI 에이전트

## 설치

### 데스크톱 — macOS, Windows, Linux

[orca.dev](https://orca.dev)에서 다운로드하세요.

또는 빌드를 직접 받을 수 있습니다:

[macOS Apple Silicon](https://orca.dev) · [macOS Intel](https://orca.dev) · [Windows (.exe)](https://orca.dev) · [Linux AppImage](https://orca.dev) · [모든 빌드](https://orca.dev)

또는 패키지 매니저로 설치할 수 있습니다:

```bash
# macOS (Homebrew)
# 항상 전체 이름을 사용하세요. 단독 `orca`는 관련 없는 Plotly cask입니다.
brew install --cask stablyai/orca/orca

# 기존 설치 업그레이드
brew upgrade --cask stablyai/orca/orca

# 릴리스 후보(안정 cask와 충돌하므로 먼저 제거하세요)
brew install --cask stablyai/orca/orca@rc

# Arch Linux (AUR) — 소스에서 빌드하려면 stably-orca-git
yay -S stably-orca-bin
```

### 모바일 앱 — iOS, Android

데스크톱 앱과 페어링하여 휴대폰에서 에이전트를 모니터링하고 조종하세요.

- **iOS**: [App Store에서 다운로드](https://orca.dev)
- **Android**: [Google Play](https://orca.dev) · [APK 0.0.73 다운로드](https://orca.dev) · [설치 가이드](https://orca.dev)

## 커뮤니티 & 지원

- **Discord**: [Discord](https://orca.dev)에서 커뮤니티에 참여하세요.
- **Twitter / X**: 업데이트와 공지는 [@orca_build](https://x.com/orca_build)를 팔로우하세요.
- **WeChat**: QR 코드를 스캔해 Orca 커뮤니티 WeChat 그룹 22 또는 그룹 23에 참여하세요.
- **피드백 & 아이디어**: 빠르게 배포합니다. 빠진 기능이 있나요? [새 기능을 요청하세요](https://orca.dev).
- **개인정보**: Orca가 어떤 익명 사용 데이터를 수집하는지, 그리고 수집을 거부하는 방법은 [개인정보 및 텔레메트리 문서](https://orca.dev)를 참고하세요.
- **응원하기**: 이 레포에 [Star](https://github.com/stablyai/orca)를 눌러 매일의 배포를 따라가 보세요.

## 개발

기여하거나 로컬에서 실행하고 싶으신가요? [CONTRIBUTING.md](https://github.com/stablyai/orca/blob/main/CONTRIBUTING.md) 가이드를 참고하세요.

## 서명된 빌드

Windows 코드 서명은 [SignPath.io](https://signpath.io)가 후원/제공하며, 인증서는 [SignPath Foundation](https://signpath.org)이 발급했습니다.

## 라이선스

Orca는 [MIT License](https://github.com/stablyai/orca/blob/main/LICENSE) 하에 무료 오픈 소스입니다.

</article>
