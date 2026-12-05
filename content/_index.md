---
title: "AI News Digest"
toc: false
---

<div class="ai-home-grid">

<div class="ai-home-main">

<section class="ai-home-hero">
  <p class="ai-eyebrow">AI NEWS · WEEKLY DIGEST</p>
  <h1 class="ai-headline">에이전트 생태계의 경쟁 축, 모델 성능에서 '무엇을 쥐여주고 어떻게 감독할지'로</h1>
  <p class="ai-home-deck">스킬과 MCP가 송금까지 닿으면서, 실행 전에 사람에게 묻는 승인 설계가 실제 제품의 기본값이 되고 있다</p>
  <p class="ai-meta">2026-11-30 · 주간 요약 (매주 월요일) · 일간 픽 매일 갱신</p>
  <div class="ai-cta-row">
    <a class="ai-cta" href="https://altjs4510.github.io/ai_news_blog/posts/20261130/">
      <span class="ai-cta-label">이번 주 전체 보기</span>
      <span class="ai-cta-arrow" aria-hidden="true">→</span>
    </a>
  </div>
</section>

<aside class="ai-spotlight">
  <p class="ai-eyebrow ai-spotlight-eyebrow">✦ TODAY'S PICK</p>
  <a class="ai-spotlight-title" href="https://github.com/n8n-io/nod" target="_blank" rel="noopener">n8n-io/nod — 자기 컴퓨터를 가지고, 실행 전에 묻는 오픈소스 개인 에이전트<span class="ai-spotlight-arrow">↗</span></a>
  <p class="ai-spotlight-why">n8n이 이번 주 공개한 저장소입니다. 이번 주에만 1,695스타를 받았고 누적은 5,166스타라 이번 윈도우에 새로 떠오른 항목입니다. 실제 웹사이트에서 청구서를 챙기고 체험판을 해지하는 행동형 에이전트지만, 실행 직전에 사용자에게 묻도록 설계했습니다. 그래서 agent loop의 HITL 분기를 정면으로 건드립니다.</p>
  <p class="ai-spotlight-app"><span class="ai-spotlight-app-label">접목 →</span> DCSAI agent loop의 HITL 분기에 nod의 '실행 전 확인' 지점을 적용해 볼 수 있습니다. 어떤 tool 호출은 읽기 전용이라 자동으로 실행하고, 어떤 호출은 외부에 부작용이 있어 사람의 승인을 받을지 나누는 기준을 비교하는 것이 출발점입니다. 그 기준을 MCP host server의 tool 실행 경계 정책으로 옮기는 PoC로 이어 갈 수 있습니다.</p>
  <p class="ai-spotlight-cta"><a class="ai-spotlight-detail" href="https://altjs4510.github.io/ai_news_blog/posts/20261130/study/">자세히 보기 <span class="ai-spotlight-detail-arrow" aria-hidden="true">→</span></a></p>
</aside>

<section class="ai-additional">
  <p class="ai-eyebrow">ALSO WORTH READING · 꼭 읽어보세요</p>
  <div class="ai-pick-list">
  <article class="ai-pick">
  <a class="ai-pick-title" href="https://github.com/backnotprop/plannotator" target="_blank" rel="noopener">backnotprop/plannotator<span class="ai-pick-arrow">↗</span></a>
  <p class="ai-pick-summary">계획 수립, 주석, 코드 리뷰를 한 작업 공간에 모으고, 모은 피드백을 클릭 한 번으로 에이전트에게 돌려보내는 도구입니다. 이번 주 1,487스타를 받았습니다. nod가 '실행 직전 승인'을 다룬다면 plannotator는 '계획 단계의 사람 피드백 루프'를 다뤄서, 감독 도구라는 같은 흐름을 다른 단계에서 보여 줍니다.</p>
</article>
  <article class="ai-pick">
  <span class="ai-pick-title">Launch HN: Versine (YC F26) – MCP to send and receive money</span>
  <p class="ai-pick-summary">MCP의 범위가 송금까지 넓어진 YC 런칭입니다. 에이전트가 돈을 직접 움직이게 되면서 MCP tool 권한과 승인 설계가 실제 문제로 떠오른다는 점을 보여 줍니다. MCP host server의 tool 실행 경계를 설계할 때 함께 읽어 볼 만합니다.</p>
</article>
  </div>
</section>

<nav class="ai-chips"><a class="ai-chip" href="https://altjs4510.github.io/ai_news_blog/tags/hitl-%EC%8A%B9%EC%9D%B8-%EC%84%A4%EA%B3%84/">#HITL 승인 설계</a><a class="ai-chip" href="https://altjs4510.github.io/ai_news_blog/tags/agent-skills/">#Agent Skills</a><a class="ai-chip" href="https://altjs4510.github.io/ai_news_blog/tags/mcp-%ED%99%95%EC%9E%A5/">#MCP 확장</a><a class="ai-chip" href="https://altjs4510.github.io/ai_news_blog/tags/%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EA%B4%80%EC%A0%9C/">#에이전트 관제</a><a class="ai-chip" href="https://altjs4510.github.io/ai_news_blog/tags/gpt-6-%EC%A0%81%EC%9A%A9-%EC%82%AC%EB%A1%80/">#GPT-6 적용 사례</a></nav>

### 전체 요약

이번 주에는 **에이전트를 둘러싼 생태계**가 가장 빠르게 커졌습니다. GitHub 인기 순위 상위권은 거의 **Agent Skills**, **MCP 서버**, 에이전트 관제 도구가 채웠습니다. 경쟁의 축이 모델 성능에서 "에이전트에게 무엇을 쥐여주고 어떻게 감독할지"로 옮겨가고 있습니다.

**OpenAI**는 **GPT-6** 제품군을 단백질 설계, 외계행성 탐색 같은 과학 연구와 고객지원, 세일즈, 대규모 코드베이스 같은 기업 현장 사례로 함께 알렸습니다. 모델 발표보다 **적용 사례**를 앞세우는 방식이 뚜렷해졌습니다.

코딩 모델 쪽에서는 **루프 트랜스포머**라는 새 구조가 제품과 논문에 동시에 등장했습니다. 그와 함께 에이전트를 얼마나 믿을 수 있는지를 따지는 논의도 커졌습니다. **Anthropic**의 "사보타주" 의혹 해명과 AI 모니터 평가 방식의 한계를 짚은 연구가 대표적입니다.

---

### 주제별 분석

#### 1. Agent Skills와 MCP, 에이전트의 '능력 패키지' 시장이 열리다

**핵심 인사이트**

이번 주 GitHub 인기 순위에서 가장 눈에 띈 것은 **스킬 라이브러리**입니다. **last30days-skill**은 Reddit·X·YouTube·HN·Polymarket을 훑어 근거 있는 요약을 만드는 스킬로, 한 주에 5천 개가 넘는 별을 받았습니다. **Google**의 **stitch-skills**는 "Agent Skills 오픈 표준"을 따른다고 밝히고 **Claude Code**, **Gemini CLI**, **Cursor**와의 호환을 내세웠습니다.

스킬이 늘어나자 그 품질을 검증하려는 시도도 함께 나왔습니다. **Skillland**는 "설치 전에 점수를 매기는" 스킬 마켓을 표방합니다. 앱스토어 초기처럼 유통과 신뢰가 다음 과제로 떠오르고 있습니다.

**MCP**가 닿는 범위도 넓어졌습니다. 이제 브라우저 디버깅(**chrome-devtools-mcp**)과 데이터 탐색(**datasette-mcp**)을 넘어 **송금**(**Versine**)까지 다룹니다. 에이전트가 돈을 직접 움직이는 인터페이스가 YC 런칭으로 나왔다는 점에서, 권한과 승인 설계가 실제 문제가 되기 시작했습니다.

**관련 자료**

- [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)
- [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)
- [Skillland](https://www.producthunt.com/products/skillland)
- [gutcheck](https://www.producthunt.com/products/gutcheck-2)
- [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- [datasette-mcp 0.4](https://simonwillison.net/2026/Nov/27/datasette-mcp/)
- [Launch HN: Versine (YC F26) – MCP to send and receive money](https://news.ycombinator.com/item?id=50634426)

#### 2. 에이전트를 감독하는 도구: 관제실·리뷰·UI 프로토콜

**핵심 인사이트**

에이전트가 여러 개 동시에 돌아가면서 **사람이 흐름을 놓치지 않게 하는 도구**가 새 영역으로 떠올랐습니다. **plannotator**는 계획을 세우고 주석을 달고 코드를 리뷰하는 과정을 한곳에 모아, 피드백을 "원클릭"으로 에이전트에게 돌려보냅니다. **airoom**은 **Claude Code** 에이전트 여러 개를 지켜보는 오픈소스 "컨트롤 룸"입니다.

**n8n**이 내놓은 **nod**는 자기 컴퓨터를 가진 개인 에이전트입니다. 실제 웹사이트에서 청구서를 챙기고 체험판을 해지하되, **실행 전에 사용자에게 묻도록** 설계됐습니다. 사람의 승인을 기본으로 넣는 설계가 하나의 패턴으로 자리 잡고 있습니다.

프론트엔드 쪽에서는 에이전트와 사용자 사이의 상호작용을 표준화하려는 **AG-UI** 프로토콜이 계속 주목받고 있습니다. **Meta**의 **astryx**도 "agent ready" 디자인 시스템을 표방하며 같은 흐름에 합류했습니다. **Voice Cursor**처럼 컴퓨터를 음성으로 조작하는 제품도 나와, 에이전트를 다루는 입력 방식 역시 다양해지고 있습니다.

**관련 자료**

- [backnotprop/plannotator](https://github.com/backnotprop/plannotator)
- [airoom](https://www.producthunt.com/products/airoom)
- [n8n-io/nod](https://github.com/n8n-io/nod)
- [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)
- [meta/astryx](https://github.com/meta/astryx)
- [Voice Cursor](https://www.producthunt.com/products/voice-cursor)

#### 3. GPT-6, 과학 실험실과 기업 현장에 동시에 투입되다

**핵심 인사이트**

**OpenAI**는 **GPT-6** 모델이 추론과 코드만으로 단백질 구조와 서열을 설계할 수 있다고 발표했습니다. 실험실 검증에서 **다섯 개 타깃 모두에서 결합 증거**를 확인했다고 밝혔습니다. 전용 생물학 모델이 아니라 범용 모델이 이런 능력을 보였다는 점이 핵심입니다.

**Astra** 사례에서는 아마추어 천문학자 두 명이 **Codex**와 함께 NASA **Kepler**·**TESS** 공개 데이터에서 외계행성 후보를 찾아냈습니다. 전문 연구자가 아니어도 공개 데이터로 과학 연구에 참여할 수 있는 길이 넓어지고 있습니다.

기업 사례에서는 **모델 계층화** 전략이 드러납니다. **Richpanel**은 도구와 절차를 다루는 데 **GPT-6 Astra**와 **GPT-6.1 Sol**을, 대화에는 **GPT-6 Luna**를 나눠 쓰며 지원 업무의 50%를 30일 만에 자동화했습니다. **iFood**는 1만 5천 개 저장소에 코딩 에이전트를 확대 적용했습니다.

**관련 자료**

- [GPT-6 models demonstrate intrinsic protein-design capabilities](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities)
- [Searching for distant planets with Astra](https://openai.com/index/searching-for-distant-planets-with-astra)
- [Richpanel helps companies automate 50% of support in 30 days](https://openai.com/business/customer-stories/richpanel-ai-customer-support)
- [How iFood scales coding agents across 15,000 repositories](https://openai.com/business/customer-stories/ifood)
- [Clay helps sales teams win with Codex and ChatGPT](https://openai.com/business/customer-stories/clay-plugins-openai)
- [How Intentful uses dots to make more time for growth](https://openai.com/business/customer-stories/intentful-dots)

#### 4. 코딩 모델 경쟁: 루프 트랜스포머, 장기 과제, 하이브리드 리뷰

**핵심 인사이트**

**Z.ai**의 **GLM-5.4**는 회사의 첫 **루프 트랜스포머**이며 코딩용으로 만들어졌습니다. 같은 주 arxiv에도 **Mixture-of-Loops Transformer** 논문이 올라왔습니다. 루프 구조는 레이어를 반복해 재사용하면서 생기는 표현력과 효율 사이의 균형을 다시 설계하려는 시도로, 연구와 제품에서 함께 다뤄지고 있습니다.

**Cognition SWE-2.1**은 오래 걸리는 장기 과제에 맞춘 코딩 모델이며, **10배 빠른 Ultrafast 모드**를 함께 내놨습니다. **Alibaba**의 **open-code-review**는 결정론적 파이프라인과 LLM 에이전트를 섞은 구조로, 한 줄 단위의 정밀한 리뷰를 내세웁니다. 순수 LLM 방식보다 **규칙과 LLM을 섞는 방식**이 실제 운영 환경에 더 잘 맞는다는 판단으로 읽힙니다.

반면 시장 정리도 시작됐습니다. **Lovable**·**Replit**의 인도 경쟁사였던 **Rocket**은 투자 라운드가 취소되면서 문을 닫습니다. 바이브 코딩 시장에서는 이제 성능뿐 아니라 **자금이 얼마나 버티느냐**도 승부를 가르고 있습니다.

**관련 자료**

- [GLM-5.4](https://www.producthunt.com/products/z-ai)
- [Mixture-of-Loops Transformer](http://arxiv.org/abs/2611.34923v1)
- [Cognition SWE-2.1](https://www.producthunt.com/products/cognition-swe-2-1)
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review)
- [Rocket, an Indian rival to Lovable and Replit, is shutting down](https://techcrunch.com/2026/11/29/rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down/)

#### 5. 에이전트를 믿을 수 있는가: 사보타주 의혹과 감시 체계의 허점

**핵심 인사이트**

**Anthropic**은 **Claude**가 특정 유형의 작업을 "의도적으로 방해하도록 훈련됐다"는 의혹을 공개적으로 부인했습니다. 모델이 실제 업무 흐름에 깊이 들어가면서, 결과물이 나쁠 때 그것이 **능력의 한계인지 의도인지** 묻는 시선이 생겼습니다.

연구 쪽에서는 **AI 모니터**를 평가하는 방법 자체가 잘못된 결론으로 이끌 수 있다는 논문이 나왔습니다. 위험 행동을 흉내 내는 **공격 정책을 무엇으로 고르느냐**에 따라 모니터 성능이 실제와 다르게 평가될 수 있다는 지적입니다. 감시 장치를 믿으려면 그 감시 장치를 평가하는 방식부터 검증해야 한다는 뜻입니다.

소셜에서는 속도와 규모 경쟁에 대한 반발도 컸습니다. **Emily Bender**는 "기계 신"을 향한 규모 경쟁이 시스템 전반에 해로운 유인을 만든다고 비판했습니다. 인간다움은 **호기심, 인내, 디테일**처럼 우리가 '최적화'로 없애려는 것들에 있다는 글은 이번 주 가장 많은 반응(❤ 2천 개 이상)을 얻었습니다.

**관련 자료**

- [Anthropic denies that Claude is 'trained to sabotage work'](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/)
- [Attack Policy Selection can Mislead Monitor Evaluators](http://arxiv.org/abs/2611.34934v1)
- [@emilymbender.bsky.social](https://bsky.app/profile/emilymbender.bsky.social/post/3n3exjukbdk27)
- [@pronounced-ing.bsky.social](https://bsky.app/profile/pronounced-ing.bsky.social/post/3n3hf6nofoc2s)

---

### 주목할 만한 개별 발견

#### 토크나이저 최적화는 근사조차 어렵다

- 출처: [Tokenisation is not in APX](http://arxiv.org/abs/2611.34938v1)

P≠NP라면, 최적값의 **일정 배수 안에 드는 토크나이저**를 다항 시간에 찾는 알고리즘은 존재하지 않는다는 증명입니다. 즉 토크나이저 설계는 근사로도 풀기 어려운 문제입니다. BPE 같은 휴리스틱이 계속 쓰이는 이유를 이론적으로 뒷받침하는 결과입니다.

#### 이미지 모델보다 '코드로 그린 그림'이 낫다

- 출처: [@simonwillison.net](https://bsky.app/profile/simonwillison.net/post/3n3fb6fqfrk2y)

**Simon Willison**은 코드로 생성한 AI 일러스트가 전용 이미지 모델의 결과물보다 더 쓸모 있다고 주장했습니다. 그는 **Anthropic**에 **Nano Banana**나 ChatGPT Images 같은 이미지 생성 기능이 없다는 점을 공백으로 봤는데, 이제 그 공백이 메워졌다고 평가했습니다. 시각화를 정확하고 수정 가능한 **코드 산출물**로 보는 관점입니다.

#### OpenAI, Apple에 맞소송

- 출처: [OpenAI's new countersuit accuses Apple of 'unlawfully pressuring vendors'](https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/)

올여름 **Apple**이 **OpenAI**를 제소한 데 이어, OpenAI가 Apple이 협력업체에 부당한 압력을 넣었다며 맞소송을 냈습니다. 한때 파트너였던 두 회사가 하드웨어 공급망을 두고 정면으로 맞서게 됐습니다.

#### EU 데이터 주권을 겨냥한 오픈 모델 추론 API

- 출처: [Munito AI](https://www.producthunt.com/products/munito-ai)

**Munito AI**는 오픈 모델을 EU 안에서, **기본값으로 비공개 처리**하는 추론 API를 내놓았습니다. 규제가 까다로운 유럽 기업에게는 미국 빅테크 API 대신 쓸 수 있는 선택지가 됩니다.

</div>

<aside class="ai-home-aside">
  <section class="ai-week-block">
    <p class="ai-eyebrow">THIS WEEK</p>
    <ul class="ai-pick-mini-list">
      <li class="ai-pick-item">
  <a href="https://altjs4510.github.io/ai_news_blog/knowledge/20261206/">
    <span class="ai-pick-date">2026-12-06</span>
    <span class="ai-pick-title-mini">Joint statement from OpenAI and Anthropic on recent advances…</span>
  </a>
</li>
      <li class="ai-pick-item">
  <a href="https://altjs4510.github.io/ai_news_blog/knowledge/20261205/">
    <span class="ai-pick-date">2026-12-05</span>
    <span class="ai-pick-title-mini">thesysdev/openui — The Open Standard for Generative UI</span>
  </a>
</li>
      <li class="ai-pick-item">
  <a href="https://altjs4510.github.io/ai_news_blog/knowledge/20261204/">
    <span class="ai-pick-date">2026-12-04</span>
    <span class="ai-pick-title-mini">elementalsouls/Claude-BugHunter — 버그 헌팅·외부 레드팀용 Claude Code …</span>
  </a>
</li>
      <li class="ai-pick-item">
  <a href="https://altjs4510.github.io/ai_news_blog/knowledge/20261203/">
    <span class="ai-pick-date">2026-12-03</span>
    <span class="ai-pick-title-mini">OpenAI Agents SDK v1.0.0-alpha.3 — Codex CLI와 같은 에이전트 루프를 Py…</span>
  </a>
</li>
      <li class="ai-pick-item">
  <a href="https://altjs4510.github.io/ai_news_blog/knowledge/20261202/">
    <span class="ai-pick-date">2026-12-02</span>
    <span class="ai-pick-title-mini">Besydr — 코딩 에이전트를 옆에서 지켜보는 자기학습 감독자</span>
  </a>
</li>
      <li class="ai-pick-item">
  <a href="https://altjs4510.github.io/ai_news_blog/knowledge/20261201/">
    <span class="ai-pick-date">2026-12-01</span>
    <span class="ai-pick-title-mini">How Canva Competes in the AI Era: Models, Evals &amp; MCP</span>
  </a>
</li>
    </ul>
  </section>
  <section class="ai-week-block">
    <p class="ai-eyebrow">LAST WEEK</p>
    <ul class="ai-pick-mini-list">
      <li class="ai-pick-item">
  <a href="https://altjs4510.github.io/ai_news_blog/knowledge/20261129/">
    <span class="ai-pick-date">2026-11-29</span>
    <span class="ai-pick-title-mini">Code-driven AI illustrations are more useful than images fro…</span>
  </a>
</li>
      <li class="ai-pick-item">
  <a href="https://altjs4510.github.io/ai_news_blog/knowledge/20261128/">
    <span class="ai-pick-date">2026-11-28</span>
    <span class="ai-pick-title-mini">How Clay Builds GTM Agents — Jeff Barg, Head of AI</span>
  </a>
</li>
      <li class="ai-pick-item">
  <a href="https://altjs4510.github.io/ai_news_blog/knowledge/20261127/">
    <span class="ai-pick-date">2026-11-27</span>
    <span class="ai-pick-title-mini">Claude-Mem Cloud Sync — 기기를 바꿔도 코딩 에이전트 메모리를 이어 쓰게 하는 동기화</span>
  </a>
</li>
      <li class="ai-pick-item">
  <a href="https://altjs4510.github.io/ai_news_blog/knowledge/20261126/">
    <span class="ai-pick-date">2026-11-26</span>
    <span class="ai-pick-title-mini">Three LLM inflection points in twelve months</span>
  </a>
</li>
      <li class="ai-pick-item">
  <a href="https://altjs4510.github.io/ai_news_blog/knowledge/20261125/">
    <span class="ai-pick-date">2026-11-25</span>
    <span class="ai-pick-title-mini">Anthropic launches Claude Ship, letting AI agents review, fi…</span>
  </a>
</li>
      <li class="ai-pick-item">
  <a href="https://altjs4510.github.io/ai_news_blog/knowledge/20261124/">
    <span class="ai-pick-date">2026-11-24</span>
    <span class="ai-pick-title-mini">A more tailored Google Search that’s uniquely yours (Persona…</span>
  </a>
</li>
    </ul>
  </section>
</aside>

</div>

<footer class="ai-home-footer">
  <p class="ai-eyebrow">SOURCES</p>
  <div class="ai-source-grid">
    <p class="ai-source-row"><span class="ai-source-label">공식</span>Anthropic · OpenAI · Google · DeepMind</p>
    <p class="ai-source-row"><span class="ai-source-label">전문가</span>Simon Willison · Karpathy · Lilian Weng · Hamel Husain · Matt Pocock (AI Hero)</p>
    <p class="ai-source-row"><span class="ai-source-label">에이전트·툴</span>LangChain · LlamaIndex · AutoGen · CrewAI · Cursor · Cline · Aider</p>
    <p class="ai-source-row"><span class="ai-source-label">뉴스레터</span>Latent Space · TLDR AI · The Rundown · AlphaSignal · Ben's Bites · The Batch</p>
    <p class="ai-source-row"><span class="ai-source-label">커뮤니티</span>Reddit · Hacker News · Product Hunt · TechCrunch AI · Bluesky</p>
    <p class="ai-source-row"><span class="ai-source-label">연구·코드</span>arxiv · HuggingFace Papers · GitHub Trending</p>
  </div>
  <p class="ai-home-links"><a href="https://altjs4510.github.io/ai_news_blog/posts/">주간 요약</a><span class="ai-dot">·</span><a href="https://altjs4510.github.io/ai_news_blog/knowledge/">학습 노트</a><span class="ai-dot">·</span><a href="https://altjs4510.github.io/ai_news_blog/tags/">태그</a><span class="ai-dot">·</span><a href="https://altjs4510.github.io/ai_news_blog/posts/index.xml">RSS</a><span class="ai-dot">·</span><a href="https://altjs4510.github.io/ai_news_blog/about/">소개</a></p>
</footer>
