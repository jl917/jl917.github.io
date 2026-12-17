# Skill

규칙 파일([Rule](./05-rule))이 **항상 로딩되는 프롬프트**라면, 스킬은 **필요할 때만 로딩되는 프롬프트**입니다. `description` 을 보고 모델이 스스로 "지금 이게 필요하다"고 판단해 그때 본문을 읽습니다.

덕분에 규칙 파일에 다 넣으면 터질 분량(특정 시나리오 전용 절차, 참고 문서, 실행 스크립트)을 컨텍스트를 낭비하지 않고 둘 수 있습니다.

## 구조

```text
my-awesome-skill/     # .claude/skills/ 아래에 둡니다
├── SKILL.md          # 스킬 정의 문서 (필수)
├── references/       # 참고 자료 및 템플릿
├── scripts/          # 실행 로직
└── assets/           # 이미지, 데이터 파일 등
```

`SKILL.md` 하나만 있어도 동작합니다. 나머지는 필요할 때 추가합니다.

## SKILL.md 템플릿

```md
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
---

# My Skill Name

[Add your instructions here that Claude will follow when this skill is active]

## Examples

- Example usage 1
- Example usage 2

## Guidelines

- Guideline 1
- Guideline 2
```

> ⚠️ `description` 이 곧 라우팅입니다. 모델은 스킬을 열어보기 전에 **`description` 만 보고** 쓸지 말지 정합니다. 여기가 부실하면 아무리 본문을 잘 써도 호출되지 않습니다. "무엇을 하는지" 뿐 아니라 **"언제 쓰는지"** 를 반드시 적으세요.

## 리소스 추가

단일 `SKILL.md` 에 담을 정보가 너무 많은 경우(예: 특정 시나리오에만 적용되는 섹션), 스킬 디렉터리 안에 파일을 추가해 내용을 나눌 수 있습니다. 예를 들어 보충·참조 정보를 담은 `REFERENCE.md` 를 두고 `SKILL.md` 에서 가리킵니다.

이렇게 하면 `SKILL.md` 는 짧게 유지되고, 모델은 정말 필요할 때만 참조 파일을 읽습니다.

## 실행 스크립트

절차를 글로 설명하는 대신 **스크립트로 주면** 모델이 매번 다시 구현하지 않아도 됩니다. 결과도 결정적입니다.

```js
#!/usr/bin/env node

// 필요: node 18+ (fetch 내장)
// 실행: node weather.js Seoul

const city = process.argv[2];

if (!city) {
  console.error("사용법: node weather.js <city>");
  process.exit(1);
}

async function getWeather(city) {
  try {
    const res = await fetch(`https://wttr.in/${city}?format=j1`);
    const data = await res.json();

    const current = data.current_condition[0];

    console.log(`📍 도시: ${city}`);
    console.log(`🌡️ 온도: ${current.temp_C}°C`);
    console.log(`💧 습도: ${current.humidity}%`);
    console.log(`🌥️ 날씨: ${current.weatherDesc[0].value}`);
  } catch (err) {
    console.error("에러 발생:", err.message);
  }
}

getWeather(city);
```

## 가이드라인

- [agentskills.io](https://agentskills.io/home)
- [Anthropic — Agent Skills best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)

## 스킬 저장소

- [anthropics/skills](https://github.com/anthropics/skills) — 공식
- [skillsmp.com](https://skillsmp.com/)
- [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)

## 추천 스킬

| 스킬 | 용도 |
|---|---|
| [anthropics/skills — frontend-design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) | 프론트엔드 디자인 |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 다이어그램 디자인 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 디자인 감각 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | UI/UX |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md/tree/main) | 디자인 문서 |
| [PleasePrompto/notebooklm-skill](https://github.com/PleasePrompto/notebooklm-skill) | NotebookLM |
| [obra/superpowers](https://github.com/obra/superpowers) | 범용 모음 |
| [othmanadi/planning-with-files](https://github.com/othmanadi/planning-with-files) | 파일 기반 계획 |
| [Fission-AI/openspec](https://github.com/Fission-AI/openspec) | 스펙 주도 개발 |
| [garrytan/gstack](https://github.com/garrytan/gstack/tree/main) | 스택 모음 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 에이전트 설정 |
| [yizhiyanhua-ai/fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) | 기술 그래프 |
| [rpamis/comet](https://github.com/rpamis/comet) | 범용 |
| [nutlope/hallmark](https://github.com/nutlope/hallmark) | 디자인 |
| [vercel-labs/agent-skills — composition-patterns](https://github.com/vercel-labs/agent-skills/tree/main/skills/composition-patterns) | React 합성 패턴 (boolean prop 남발 대신 compound component) |
| [vercel-labs/agent-skills — web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) | Vercel Web Interface Guidelines 기준 UI·접근성 감사 |
| [mattpocock/skills — improve-codebase-architecture](https://github.com/mattpocock/skills/tree/main/skills/engineering/improve-codebase-architecture) | 코드베이스 아키텍처 개선 (deep module 관점 리팩터링 RFC) |
| [mattpocock/skills — prototype](https://github.com/mattpocock/skills/tree/main/skills/engineering/prototype) | 설계 질문 검증용 일회성 프로토타입 |
| [mattpocock/skills — to-spec](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-spec) | 대화 내용을 스펙(PRD)으로 정리해 이슈 트래커에 발행 (구 `to-prd`) |
| [mattpocock/skills — to-tickets](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-tickets) | 스펙·계획을 tracer-bullet 티켓으로 분해 (구 `to-issues`) |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | 브라우저 자동화 (`browser-use skill install` 로 등록) |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 최소한의 코드만 작성하도록 강제 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | Word·Excel·PowerPoint 문서 읽기/편집 (Office 설치 불필요) |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | Skills For Designers and Engineers |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | knowledge base that brings planning, sorting and creating |
| [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | ADHD 관련 스킬 모음 |
| [julianoczkowski/product-manager](https://github.com/julianoczkowski/product-manager) | 프로덕트 매니지먼트 (아이디어→출시 단계별 18개 스킬, 단계마다 문서 산출) |
| [deanpeters/Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) | 프로덕트 매니지먼트 프레임워크 77종 (전략·발굴·로드맵·리서치) — 저작권 이슈 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | AI 코드 리뷰 (CLI 본체 + Claude Code·Codex·Cursor 플러그인) |
| [alibaba/skill-up](https://github.com/alibaba/skill-up) | 스킬을 평가·개선하는 스킬 (eval 생성 → 실패 진단 → 케이스 보강 반복) |
| [claude-dev-suite/claude-dev-suite](https://github.com/claude-dev-suite/claude-dev-suite) | 기술 스택별 전문 에이전트 67종 · MCP 서버 · 프레임워크 스킬 모음 |
| [lackeyjb/playwright-skill](https://github.com/lackeyjb/playwright-skill) | Playwright 기반 테스트 스킬 |
| [IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) | Unity 게임 개발 스킬 (MCP) |
| [guiguiyan930-source/game-ui-design-workflow](https://github.com/guiguiyan930-source/game-ui-design-workflow) | 게임 UI 디자인 워크플로우 |
| [Agents365-ai/drawio-skill](https://github.com/Agents365-ai/drawio-skill) | draw.io 다이어그램 생성·편집 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 에이전틱 스킬 모음 |
| [NomaDamas/k-skill](https://github.com/NomaDamas/k-skill) | 한국인을 위한 스킬 모음 (KTX·로또·당근·쿠팡·정부24·홈택스 등 국내 서비스 연동 125종) |
| [yfe404/web-scraper](https://github.com/yfe404/web-scraper) | 웹 스크래핑 |
| [justlovemaki/LumaRescue](https://github.com/justlovemaki/LumaRescue) | 사진 보정 (노출·색감·구도·선명도 개선) |
| [zenstory-ai/oh-story-claudecode](https://github.com/zenstory-ai/oh-story-claudecode) | 웹소설 집필 (시장 분석·초고 작성·AI 티 제거·표지 생성까지 13개 스킬) |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 과학 연구 스킬 모음 (생물·화학·의학·신약개발 등 170여 종 + 공공 과학 DB 연동) |
| [DaoYiSec/SecSkills](https://github.com/DaoYiSec/SecSkills) | 보안 스킬·MCP·에이전트 큐레이션 (모의해킹·취약점 스캔·코드 감사·CTF·리버싱 등 100여 종) |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Chrome DevTools를 에이전트에 연결 (브라우저 조작·디버깅·성능 분석, MCP) |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | Google Stitch MCP 서버와 함께 쓰는 UI 디자인 스킬 모음 |
| [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | 최신 웹 플랫폼 모범 사례를 에이전트에 제공 |
| [GuidanceStudio/uxui-audit-skill](https://github.com/GuidanceStudio/uxui-audit-skill) | 종합 UX/UI 검사 |
| [EliaAlberti/ux-audit-skill](https://github.com/EliaAlberti/ux-audit-skill) | 스크린샷 기반 UX 휴리스틱 검사 (심각도·근거 휴리스틱·주석 스크린샷 리포트) |
| [paulunemoon/ux-audit-skill](https://github.com/paulunemoon/ux-audit-skill) | 16개 영역 UX 검사 (항목마다 근거·심각도·신뢰도 표기) |
| [humbleteam/design-review](https://github.com/humbleteam/design-review) | Nielsen / WCAG 기반 디자인 리뷰 (점수 + Before/After/Why 개선안) |
| [shahab7e/ux-skill](https://github.com/shahab7e/ux-skill) | UX 전문가 지식 기반 리뷰 (사용성·접근성·폼·다크 패턴·AI 인터페이스) |
| [narenkatakam/ux-audit](https://github.com/narenkatakam/ux-audit) | UX 원칙 및 컴포넌트 검사 (원칙 12개·컴포넌트 체크리스트 7종) |
| [jalaalrd/full-stack-audit](https://github.com/jalaalrd/full-stack-audit) | 웹서비스 종합 진단 (보안·UX·컴플라이언스 등 90개 항목) |
| [bovinphang/frontend-craft](https://github.com/bovinphang/frontend-craft) | 프론트엔드 엔지니어링 워크플로우 (React·Vue·Next.js·Nuxt 컨벤션·디자인 구현·리뷰·테스트, 스킬 74종·에이전트 14종, Figma 등 디자인 툴 MCP 연동) |
| [ibelick/skills](https://github.com/ibelick/skills) | UI 품질 개선 스킬 모음 (baseline-ui·improve-ui·접근성·메타데이터·모션 성능 수정, DESIGN.md 생성, 디자인 취향 추출, 제품 스크린샷·영상 촬영 등 15종) |
| [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv) | 코딩 에이전트로 Android·Google TV 정리 (Wi-Fi로 광고·블로트웨어 제거, Apple TV 스타일 홈 화면) |


## 영상 관련 스킬

| 스킬 | 용도 |
|---|---|
| [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | 영상 역분석 — 샷 단위로 실사 촬영·AI 생성·코드 제작 여부를 판별하고 복제 방법을 VIDEO.md 형식으로 정리 |
| [remotion-dev/skills](https://github.com/remotion-dev/skills) | Remotion(React)으로 코드 기반 영상 생성 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 레퍼런스 영상을 브랜드 키트로 편집 가능한 모션 그래픽으로 변환, 유튜브·쇼츠·릴스·틱톡용 MP4 출력 (Motion.md 가이드 300여 종, 에이전트 22종 지원) |
| [eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills) | AI 숏드라마 제작 (캐릭터·대본·미술 설정·콘티까지 5단계 파이프라인) |
| [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) | Higgsfield AI 이미지·영상 생성 (브랜드 아이덴티티·제품 사진·상세페이지·유튜브 썸네일 등) |
| [dexhunter/seedance2-skill](https://github.com/dexhunter/seedance2-skill) | Seedance 2.0 영상 생성 프롬프트 작성 (광고·드라마·뮤직비디오·교육 템플릿) |

## 게임관련 스킬

기획부터 홍보까지 게임 제작 전 과정을 덮는 62개 스킬입니다. 같은 저장소의 스킬은 저장소 주소 하나로 묶었습니다.

| 저장소 | 스킬 수 | 용도 |
|---|---|---|
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 19 | 게임 개발 범용 (플랫폼·장르·AI·카메라·셰이더·타격감 등). `game-development` 가 하위 스킬로 안내하는 라우터 |
| [scenario-labs/skills](https://github.com/scenario-labs/skills) | 21 | Scenario MCP 기반 이미지·스프라이트·오디오·영상 생성 (`scenario-*`) |
| [openai/plugins — game-studio](https://github.com/openai/plugins/tree/main/plugins/game-studio) | 9 | 브라우저 게임 제작 (Phaser·Three.js·R3F, UI, 에셋 파이프라인, 자동 플레이테스트) |
| [openai/skills](https://github.com/openai/skills) | 2 | `imagegen` (이미지 생성), `playwright` (브라우저 자동화) |
| [anthropics/skills — frontend-design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) | 1 | 기본 템플릿처럼 보이지 않는 UI |
| [AngChow/gpt-image-2-style-library](https://github.com/AngChow/gpt-image-2-style-library) | 1 | 화풍 선택 + gpt-image-2 프롬프트 작성 |
| [composable-tu/weixin-miniprogram-dev-skill](https://github.com/composable-tu/weixin-miniprogram-dev-skill) | 8 | 위챗 개발자 도구 조작 (`miniprogram-dev-skill` + 하위 스킬 7종) |
| [샤오홍슈 小工具 문서](https://miniapp-sandbox.xiaohongshu.com/minitool/doc) | 1 | `minitool-zip-builder` — 샤오홍슈 공식 배포 스킬로 공개 저장소가 없어 공식 문서로 연결 |
