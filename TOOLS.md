# AI · 도구 사전

클로드를 가운데 두고, 클로드가 직접 못 하는 일을 메워 주는 AI·도구를 모은 사전임. 도구마다 **무료·유료와 이용 조건(개인·상업)**, **등급별 요금과 권한**, **클로드로는 못 하는 것**, **라이선스**를 적음. 조사·갱신 규칙은 [`CLAUDE.md`](CLAUDE.md) 에 있음.

## 목차
- [바뀐 것](CHANGELOG.md)
- [읽는 법](#읽는-법)
- [관계도](#관계도) — [클로드와 어떻게 잇나](#클로드와-어떻게-잇나) · [빈자리를 누가 메우나](#클로드의-빈자리를-누가-메우나) · [조합 예: 마케팅팀](#조합-예-클로드--5개--마케팅팀)
- [한눈에 보기](#한눈에-보기)
- [도구](#도구)
  - 기준선: [Claude](#claude)
  - 범용: [ChatGPT](#chatgpt) · [Gemini](#gemini) · [Grok](#grok)
  - 조사: [Perplexity](#perplexity) · [NotebookLM](#notebooklm-2026-07-16-부터-gemini-notebook)
  - 수집: [Firecrawl](#firecrawl)
  - 제작: [Higgsfield](#higgsfield)
  - 게시: [Blotato](#blotato)
  - 기록: [Notion](#notion) · [Obsidian](#obsidian)
  - 판정: [Jev](#jev)

각 항목 제목 아래의 단추로 목차 · 한눈에 보기 · 앞뒤 도구로 넘어감. GitHub 파일 화면의 `Outline` 단추로 모든 제목을 펼쳐 볼 수도 있음.

## 읽는 법
[<kbd>↑ 목차</kbd>](#목차)

- **`확인 못 함 — <이유>`** 는 빈칸을 추측으로 메우지 않았다는 표시임. 요금이 비어 있으면 결제 전에 공식 가격표를 직접 볼 것
- **출처 등급**: `공식`(가격표·약관·도움말) · `자사 홍보`(회사 블로그·랜딩의 성능 주장) · `제3자`(리뷰·기사). `(원문 열어 봄)` 은 그 페이지를 직접 열어 값을 대조했다는 뜻이고, `(검색 요약)` 은 원문이 막혀 검색 결과 요약으로만 봤다는 뜻임. 2026-09-29 재조사 뒤에도 남은 `검색 요약` 은 대개 openai.com·perplexity.ai 처럼 봇 차단(403)으로 원문이 안 열리는 곳임
- 통화는 표시된 그대로(대개 USD)이고 환산하지 않음. 가격은 세금 별도임
- **확인한 날짜**는 값이 바뀐 날이 아니라 맞는지 본 날임. 90일이 넘은 항목은 요금부터 의심할 것

## 관계도
[<kbd>↑ 목차</kbd>](#목차)


### 클로드와 어떻게 잇나
굵은 주황 선은 claude.ai 커넥터 디렉터리의 공식 커넥터, 회색 실선은 도구 회사가 낸 공식 MCP·플러그인(대개 "사용자 지정 커넥터"로 URL 을 넣음), 점선은 커뮤니티 부품이나 파일 직접 편집임. 칸 색은 세 관계도 모두 역할을 뜻함 — 파랑 범용 · 보라 조사 · 청록 수집 · 분홍 제작 · 노랑 게시 · 초록 기록 · 갈색 판정.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "15px", "primaryTextColor": "#1F2328", "textColor": "#1F2328", "lineColor": "#8C959F", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F6F8FA", "clusterBorder": "#D0D7DE", "titleColor": "#57606A"}, "flowchart": {"curve": "basis", "nodeSpacing": 28, "rankSpacing": 70}}}%%
flowchart LR
    C(("Claude"))

    subgraph 범용
        GPT["ChatGPT"]
        GEM["Gemini"]
        GRK["Grok"]
    end
    subgraph 조사
        PPX["Perplexity"]
        NLM["NotebookLM<br/>(Gemini Notebook)"]
    end
    subgraph 수집
        FC["Firecrawl"]
    end
    subgraph 제작
        HF["Higgsfield"]
    end
    subgraph 게시
        BL["Blotato"]
    end
    subgraph 기록
        NO["Notion"]
        OB["Obsidian"]
    end
    subgraph 판정
        JEV["Jev"]
    end

    C ==>|"공식 커넥터 · OAuth"| FC
    C ==>|"공식 커넥터 · OAuth"| NO
    C -->|"공식 MCP · API 과금"| PPX
    C -->|"공식 MCP · 유료 등급만"| HF
    C -->|"공식 MCP · 유료 등급만"| BL
    C -->|"공식 Claude Code 플러그인"| GPT
    C -->|"공식 Claude Code 플러그인(스킬) · API 키"| JEV
    C -->|"공식 CLI · 커뮤니티 MCP · API 키"| GEM
    C -->|"공식 Claude Code 플러그인 · 커뮤니티 MCP · API 키"| GRK
    C -.->|"커뮤니티 MCP · 쿠키"| NLM
    C -.->|"커뮤니티 플러그인 MCP · 공식 CLI · 파일"| OB

    classDef claude fill:#FBE3D6,stroke:#D9774A,stroke-width:2px,color:#5A2A12
    classDef general fill:#DDE8FB,stroke:#4C7BD9,color:#1B2E57
    classDef research fill:#EAE2FB,stroke:#8664D6,color:#2E1F57
    classDef collect fill:#D6F1EA,stroke:#2E9E86,color:#0F3D33
    classDef create fill:#FBE0EC,stroke:#D6508A,color:#571B35
    classDef publish fill:#FCEFD2,stroke:#D29A2E,color:#573F0F
    classDef record fill:#E2F2D9,stroke:#5AA44A,color:#1F3D17
    classDef judge fill:#EFE3D6,stroke:#9A6B3F,color:#3D2A17
    class C claude
    class GPT,GEM,GRK general
    class PPX,NLM research
    class FC collect
    class HF create
    class BL publish
    class NO,OB record
    class JEV judge
    linkStyle 0,1 stroke:#D9774A,stroke-width:3px
    linkStyle 2,3,4,5,6,7 stroke:#6E7781,stroke-width:1.5px
    linkStyle 8,9,10 stroke:#8C959F,stroke-width:1.5px
```

### 클로드의 빈자리를 누가 메우나
왼쪽은 `Claude` 항목의 기준선에서 뽑은 "클로드가 직접 못 하는 것"이고, 오른쪽은 그걸 하는 도구임. 실시간 웹 검색은 클로드도 하므로 여기 없음. X 게시물 실시간 검색은 검색 엔진에 잡힌 페이지가 아니라 X 쪽 데이터를 직접 뒤지는 것이라 따로 둠.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "15px", "primaryTextColor": "#1F2328", "textColor": "#1F2328", "lineColor": "#8C959F", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F6F8FA", "clusterBorder": "#D0D7DE", "titleColor": "#57606A"}, "flowchart": {"curve": "basis", "nodeSpacing": 28, "rankSpacing": 70}}}%%
flowchart LR
    subgraph 클로드가 직접 못 하는 것
        IMG["이미지 생성·편집"]
        VID["영상 생성"]
        AUD["팟캐스트형 음성 개요"]
        CRAWL["사이트 통째로 크롤·구조화 추출"]
        SNS["SNS 게시·예약"]
        EVT["이벤트로 스스로 도는 에이전트"]
        LOCAL["로컬 노트 그래프·링크 자동 갱신"]
        MULTI["여러 회사 모델 동시 비교"]
        XS["X 게시물 실시간 검색"]
    end

    IMG --> GPT["ChatGPT"]
    IMG --> GEM["Gemini"]
    IMG --> GRK["Grok"]
    IMG --> HF["Higgsfield"]
    IMG --> BL["Blotato"]
    VID --> GEM
    VID --> GRK
    VID --> HF
    VID --> BL
    AUD --> NLM["NotebookLM"]
    CRAWL --> FC["Firecrawl"]
    SNS --> BL
    EVT --> NO["Notion"]
    LOCAL --> OB["Obsidian"]
    MULTI --> PPX["Perplexity"]
    XS --> GRK

    classDef gap fill:#FFFFFF,stroke:#8C959F,stroke-dasharray:4 3,color:#24292F
    classDef general fill:#DDE8FB,stroke:#4C7BD9,color:#1B2E57
    classDef research fill:#EAE2FB,stroke:#8664D6,color:#2E1F57
    classDef collect fill:#D6F1EA,stroke:#2E9E86,color:#0F3D33
    classDef create fill:#FBE0EC,stroke:#D6508A,color:#571B35
    classDef publish fill:#FCEFD2,stroke:#D29A2E,color:#573F0F
    classDef record fill:#E2F2D9,stroke:#5AA44A,color:#1F3D17
    class IMG,VID,AUD,CRAWL,SNS,EVT,LOCAL,MULTI,XS gap
    class GPT,GEM,GRK general
    class PPX,NLM research
    class FC collect
    class HF create
    class BL publish
    class NO,OB record
```

### 조합 예: 클로드 + 5개 = 마케팅팀
유튜브 영상([x-iEypjYD3w](https://www.youtube.com/watch?v=x-iEypjYD3w))이 보여 준 구성임. 영상 본문은 조사 환경에서 열지 못했고, 영상 속 도식의 캡처로만 확인함 — 각 단계에서 무엇을 주고받는지는 도식에 적힌 역할 이름까지만 옮김.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "15px", "primaryTextColor": "#1F2328", "textColor": "#1F2328", "lineColor": "#8C959F", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F6F8FA", "clusterBorder": "#D0D7DE", "titleColor": "#57606A"}, "flowchart": {"curve": "basis", "nodeSpacing": 28, "rankSpacing": 70}}}%%
flowchart LR
    C(("Claude<br/>지휘"))
    P["01 조사<br/>Perplexity"]
    F["02 수집<br/>Firecrawl"]
    H["03 제작<br/>Higgsfield"]
    B["04 게시<br/>Blotato"]
    N["05 기록<br/>Notion"]

    P --> F --> H --> B --> N
    C -.-> P
    C -.-> F
    C -.-> H
    C -.-> B
    C -.-> N

    classDef claude fill:#FBE3D6,stroke:#D9774A,stroke-width:2px,color:#5A2A12
    classDef research fill:#EAE2FB,stroke:#8664D6,color:#2E1F57
    classDef collect fill:#D6F1EA,stroke:#2E9E86,color:#0F3D33
    classDef create fill:#FBE0EC,stroke:#D6508A,color:#571B35
    classDef publish fill:#FCEFD2,stroke:#D29A2E,color:#573F0F
    classDef record fill:#E2F2D9,stroke:#5AA44A,color:#1F3D17
    class C claude
    class P research
    class F collect
    class H create
    class B publish
    class N record
    linkStyle 0,1,2,3 stroke:#57606A,stroke-width:2.5px
    linkStyle 4,5,6,7,8 stroke:#D9774A,stroke-width:1.5px
```

- 다섯 개를 다 붙이면 **돈이 드는 자리가 셋**임: Higgsfield·Blotato 는 유료 등급이어야 MCP 가 열리고, Perplexity MCP 는 구독이 아니라 API 사용량으로 과금됨. Firecrawl 은 무료 등급(월 1,000 크레딧)으로도 붙지만 클라우드 약관이 명시적 허락 없는 상업 이용을 막으므로 마케팅에 쓰면 아래 항목을 볼 것. Notion 커넥터는 모든 등급에서 붙되 연결 앱까지 찾는 AI 검색·회의록 조회는 Business 이상에서만 됨
- 가장 싸게 다 붙이는 값(월 결제 기준): Higgsfield Starter $19 + Blotato Solo $29 + Perplexity API 사용량 + 클로드 요금제. Higgsfield 는 보는 기기·지역·실험에 따라 요금 세트가 달라 휴대폰 화면에서는 Basic $5 가 뜨기도 함 — 한국에서 어느 세트가 보이는지는 확인 못 함이라 아래 항목을 볼 것

## 한눈에 보기
[<kbd>↑ 목차</kbd>](#목차)

| 도구 | 역할 | 무료·유료 | 유료 요금 (월) | 클로드와 잇는 법 | 라이선스 | 확인한 날짜 |
|---|---|---|---|---|---|---|
| [Claude](#claude) | 범용 · 기준선 | 부분 무료 · 개인·업무 모두 무료 등급 가능 · 생성물 상업 이용 가능 | Pro $20 (연 결제 $17)<br>Max $100<br>Ultra $200<br>Team Standard $25/좌석 (연 결제 $20)<br>Team Premium $125/좌석 (연 결제 $100)<br>Enterprise $20/좌석 + 사용량 과금 (연 결제만, 최소 20석) | 해당 없음 | 독점 | 2026-12-10 |
| [ChatGPT](#chatgpt) | 범용 | 부분 무료 · 개인 무료 · 업무 이용은 EU판 약관이 부록으로 받아들이고, ROW판(한국)은 부록 없이 막는 문구도 없음 · 생성물 상업 이용 가능(음성 출력 제외) | Go $8<br>Plus $20<br>Pro $100 · $200 · $500<br>Business Standard $25/좌석 (연 결제 $20)<br>Business Premium $125/좌석 (연 결제 $100)<br>Enterprise·Edu 견적 | 공식 Claude Code 플러그인 | 독점 (Codex CLI·플러그인 Apache-2.0) | 2026-12-12 |
| [Gemini](#gemini) | 범용 | 부분 무료 · 개인 무료 · 무료 등급 업무 이용을 약관이 막지 않음 · 생성물 상업 이용 가능(Google 이 소유권 주장 안 함) | AI Plus $4.99<br>AI Pro $19.99 (연 결제 $199.99/년)<br>AI Ultra 5x $99.99<br>AI Ultra 20x $199.99 | 공식 CLI(Gemini API CLI) · 커뮤니티 MCP · API 키 | 독점 (Gemini CLI·Gemini API CLI Apache-2.0) | 2026-12-08 |
| [Grok](#grok) | 범용 | 부분 무료 · 개인·업무 모두 무료 등급 가능(소비자 약관이 업무 이용을 막지 않음, 기업 이용은 기업 약관을 가리킴) · 생성물 소유는 사용자에게 남지만 "Created with Grok" 출처 표기 요구 · 학습 안 함 약정은 팀(Teams)·Enterprise 쪽 | Plus $8 (연 결제 $80/년)<br>Premium $30 (연 결제 $300/년)<br>Super $100 (연 결제 $1,000/년)<br>Ultra $200 (연 결제 $2,000/년)<br>Teams Premium $30/좌석<br>Teams Super $100/좌석<br>Teams Ultra $200/좌석<br>Enterprise 견적<br>(옛 SuperGrok Lite $10 · SuperGrok $30 · Plus $100 · Heavy $300 · Business $30/사용자는 기존 구독자만) | 공식 Claude Code 플러그인(Grok Build CLI 로그인) · 커뮤니티 MCP · API 키 (공식 Docs MCP 는 문서 검색만) | 독점 (SDK·Grok Build CLI·플러그인 Apache-2.0 · Grok-1 가중치 Apache-2.0) | 2026-12-12 |
| [Perplexity](#perplexity) | 조사 | 부분 무료 · **개인 무료 + 상업 유료** — Free·Pro·Max 이미지는 비상업 전용(공식 도움말), 약관 5.1 도 등급 구분 없이 비상업 전용(2026-01-23판, 2027-01-01 새 판에서는 비상업 문구 빠짐), 업무는 Enterprise | Education Pro $10<br>Pro $20 (연 결제 $200/년)<br>Max $200 (연 결제 $2,000/년, 웹에서만)<br>Enterprise Pro $40/석 (연 결제 $400/석/년)<br>Enterprise Max $325/석 (연 결제 $3,250/석/년)<br>API 는 종량제 | 공식 MCP · 공식 CLI · API 과금 (공식 커넥터는 Computer 로 대시보드 넘기기만) | 독점 (MCP 서버 MIT · CLI 표기 없음) | 2026-12-13 |
| [NotebookLM](#notebooklm-2026-07-16-부터-gemini-notebook) | 조사 | 부분 무료 · 개인 무료 · 업무 이용을 막는 약관 조항 없음 · 생성물 소유권 주장 안 함(상업 이용 명시 문구는 없음, 한국은 이미지·영상 워터마크 강제) | Google AI Plus $4.99 · 2 TB 판 $9.99<br>Google AI Pro $19.99 (연 결제 $199.99/년)<br>Google AI Ultra 5× $99.99<br>Google AI Ultra 20× $199.99<br>Gemini Notebook Enterprise $9/라이선스 (최소 15개)<br>Workspace 는 그 요금에 포함 | 커뮤니티 MCP · 쿠키 | 독점 (커뮤니티 MCP MIT) | 2026-12-09 |
| [Firecrawl](#firecrawl) | 수집 | 부분 무료 + 자체 호스팅 무료 · 자체 호스팅은 AGPL-3.0 조건으로 상업 이용 가능 · 클라우드 약관은 등급 구분 없이 "명시적 허락 없는 상업 이용" 금지 · 출력 권리 조항 없음 | Hobby $19 (연 결제 $16)<br>Standard $99 (연 결제 $83)<br>Growth $399 (연 결제 $333)<br>Scale $749 (연 결제 $599)<br>Enterprise 협의 | 공식 커넥터 + 공식 MCP | 본체 AGPL-3.0 · 클라우드 독점 · MCP 서버 MIT | 2026-12-11 |
| [Higgsfield](#higgsfield) | 제작 | 부분 무료 · Free 는 하루·월 크레딧 0(기능별 무료 생성만) · 가격표는 **Free 상업 이용 불포함**, 약관·도움말은 출력의 상업 이용을 제한 안 함(어긋남) · Free 는 워터마크 | Starter $19<br>Plus $59 (연 결제 $30)<br>Ultra $129 (연 결제 $45)<br>Team $79/좌석 (연 결제 $45)<br>Scale $215/좌석 (연 결제 $80)<br>Enterprise 영업 문의<br>위는 데스크톱·T1 지역 기준, 휴대폰 화면은 Basic $5 · Plus $49 | 공식 MCP (Claude Code 는 CLI) · 유료 등급만 | 독점 (CLI·스킬 MIT) | 2026-12-08 |
| [Blotato](#blotato) | 게시 | 체험만 무료(7일) · 업무 이용은 유료 등급 · 생성물 권리 확인 못 함 | Solo $29<br>Team $97<br>Agency $197<br>월 결제만 (연 결제 없어짐) | 공식 MCP · OAuth/API 키 · 유료 등급만 | 독점 (ContentSkills MIT) | 2026-12-09 |
| [Notion](#notion) | 기록 | 부분 무료 · 개인 무료 · 업무는 조직용 약관(MSA), Free 업무 이용을 막는 조항 없음 | Plus $12/멤버 (연 결제 $10)<br>Business $24/멤버 (연 결제 $20)<br>Enterprise 문의 | 공식 커넥터 · OAuth | 독점 (로컬 MCP 서버 MIT) | 2026-12-10 |
| [Obsidian](#obsidian) | 기록 | 부분 무료 · 앱은 개인·업무 모두 무료(2025-02-20 부터) · Sync·Publish 만 유료 | 앱은 무료<br>Sync Standard $5 (연 결제 $4)<br>Sync Plus $10 (연 결제 $8)<br>Publish $10/사이트 (연 결제 $8)<br>Commercial license $50/사용자/년 (선택)<br>Catalyst 일회 $25 · $50 · $100 (선택 후원) | 커뮤니티 플러그인 MCP · 공식 CLI · 공식 스킬 · 파일 | 독점 소프트웨어 (플러그인 MIT) | 2026-12-11 |
| [Jev](#jev) | 판정 | 유료 · 무료 등급 없음(새 가입자 $5 크레딧은 2026-09-27 멈춤 — 창업자 X 게시물, 금액은 제3자) · 개인·업무 모두 같은 약관(MCA)으로 가능, 단독 재판매·증류 금지 · 출력 권리는 고객에게 양도 | 종량제 — 입력 100만 토큰당 $0.042, 출력 무료 (월 요금 없음)<br>맞춤·엔터프라이즈 협의 | 공식 Claude Code 플러그인(스킬) · 커뮤니티 MCP · API 키 | 독점 (SDK·스킬 MIT, 커뮤니티 MCP MIT) | 2026-12-13 |

## 도구
[<kbd>↑ 목차</kbd>](#목차)


### Claude
[<kbd>↑ 목차</kbd>](#목차) [<kbd>☰ 한눈에 보기</kbd>](#한눈에-보기) [<kbd>ChatGPT →</kbd>](#chatgpt)

- **역할**: 범용
- **한 줄**: Anthropic 의 대화형 AI. 웹·데스크톱·모바일 앱(claude.ai), 터미널·IDE 코딩 에이전트(Claude Code), 작업 위임(Cowork)을 한 구독으로 씀. 2026-09-16 부터 Pro·Max 에서 Cowork 가 따로 고르는 모드가 아니라 모든 대화 안으로 합쳐지는 중임
- **클로드와 잇는 법**: 해당 없음 — 기준선 항목임. 밖의 도구는 클로드 쪽에서 커넥터(원격 MCP, OAuth)와 Claude Code 의 MCP 서버·플러그인으로 붙임
- **확인한 날짜**: 2026-12-10

#### 무료·유료와 이용 조건

| 구분 | 조건 |
|---|---|
| 분류 | 부분 무료 |
| 개인 이용 | Free 로 가능함 |
| 상업·업무 이용 | 무료 등급으로도 가능함. 소비자 약관(2025-10-08 발효)에 업무 이용을 막는 조항이 없고, 소비자 약관 서문이 "For clarity, this does not include Claude.ai or Claude Pro use for individuals or entities" 라고 적어 개인·법인의 claude.ai 이용을 소비자 약관 쪽에 둠. 상업 약관(2025-06-17 발효) 서문도 "Our consumer offerings (e.g., Claude.ai) are governed by our Consumer Terms" 라고 씀. "personal, non-commercial" 문장은 **평가(evaluation) 목적 이용**에만 걸림. 조직 계약·관리가 필요하면 Team·Enterprise(상업 약관)로 감. 회사 메일로 가입하면 계정이 그 조직의 Enterprise 계정에 묶여 관리자가 보고 관리할 수 있음(약관 Business Domains 조항) |
| 생성물의 상업적 이용 | 가능함. 약관 원문: "Subject to your compliance with our Terms, we assign to you all of our right, title, and interest—if any—in Outputs." 등급으로 나누는 문구 없음. 단, 금지 조항이 서비스로 경쟁 제품을 만들거나 AI 모델을 학습시키거나 서비스를 재판매하는 것을 막음("To develop any products or services that compete with our Services, including to develop or train any artificial intelligence or machine learning algorithms or models or resell the Services") |

- 특이점: 소비자 약관과 상업 약관(Team·Enterprise·API·Education·Government)이 따로 있음. 2025-08-28 공지로 Free·Pro·Max(지금은 Ultra 포함) 대화(그 계정으로 쓰는 Claude Code 포함)를 학습에 쓸지 사용자가 고르게 됐고, 가격표 비교표는 Free·Pro·Max·Ultra 의 모델 학습을 "Opt-out" 으로 적음. 학습을 허용하면 보존 기간이 5년임(허용 안 하면 30일). 상업 약관 쪽 요금제에는 적용 안 됨
- 이 절의 출처: [Consumer Terms of Service](https://www.anthropic.com/legal/consumer-terms) — 공식 (원문 열어 봄) · [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms) — 공식 (원문 열어 봄) · [Updates to Consumer Terms and Privacy Policy](https://www.anthropic.com/news/updates-to-our-consumer-terms) — 공식 (원문 열어 봄)

#### 요금과 등급별 권한
| 등급 | 월 요금 | 연 결제 시 | 할 수 있는 것 · 한도 |
|---|---|---|---|
| Free | $0 | – | 웹·데스크톱·모바일 채팅, 웹 검색, 파일 생성, 코드 실행, 대화 간 메모리, 커넥터(커스텀 커넥터는 1개까지), Artifacts, Claude Design·Slides·Docs(Claude Design 은 2026-12-01 부터 Claude 안의 아티팩트 종류가 됨 — 따로 있던 claude.ai/design 은 2026-12-14 에 닫힘), Projects 5개까지. 모델은 Sonnet·Haiku 만(Opus·Fable 없음, Sonnet 4.6 은 2026-12-08 에 Free·Pro·Max·Ultra 의 모델 선택기에서 빠짐). Research 없음. 사용량 한도는 5시간마다와 주마다 걸림(가격표 카드 "Limited usage every 5 hours and every week", 웹 검색 도움말은 "usage limits that reset every five hours" 만 적음, 가격표 FAQ 는 "paid plans add weekly limits on top" 이라 주간 한도를 유료 등급 것으로 적음 — 공식끼리 갈림). 음성 모드(베타) 됨. 월간 돌아보기(Monthly recap — Settings 의 Reflect, 2026-11-24 베타 끝, 메모리를 켜야 보이고 클라우드의 Claude Code 세션·Cowork 작업도 담음, Team·Enterprise 에는 없음, Pro 이상은 목표를 적으면 예약 점검을 걸어 줌). 아티팩트를 앱으로 설치(베타, 2026-11-24 — 모든 등급, Claude for Mac·Windows 6.28899.0 이상, 허락하면 프로그램 실행·파일 읽기·알림·메뉴 막대 항목까지 됨, Anthropic 은 설치 전에 앱을 검토 안 함, Team 은 기본 켜짐이나 컴퓨터 전체 접근은 관리자가 켜야 하고 Enterprise 는 Owner 가 켜야 함). Apple Watch 앱(2026-12-01, 모든 등급 — Enterprise 는 owner 가 켜야 하고 HIPAA 조직은 안 됨). **Claude Code 는 포함 안 됨** |
| Pro | $20 | $17/월 ($200 선결제) | Free 전부 + 5시간 세션당 Free 의 5배 이상 사용량(가격표 FAQ: "at least 5x more usage per 5-hour session than Free"), 작업 위임·예약, Claude Science(2026-12-02 부터 따로 있던 앱에서 Claude 안의 플러그인으로 옮기는 중 — Pro·Max·Ultra 먼저, 옛 앱은 2026-12-16 까지), Research, Claude Data(옛 Claude Dashboards — 2026-11-16 확인 때 이름이 바뀌어 있었음. 데이터 웨어하우스·연결 앱에 SQL 을 짜서 대시보드·데이터 스토리·내레이션 짧은 영상·편지 꼴 보고서를 만듦, certified queries·live sharing 만 베타), Claude Sheets(베타 — Claude 안의 스프레드시트, .xlsx·CSV 내보내기), Claude Whiteboards(베타 — 같이 쓰는 보드, PNG 내보내기, Lucid·Miro·Zoho Vani 로 보냄), Projects, Opus 포함 더 많은 모델(Fable 은 사용량 크레딧으로만), Claude in Chrome·Microsoft 365·Outlook, Claude for Google Workspace(베타, 2026-10-06 — Google Docs·Sheets·Slides 안의 곁 창에서 Claude 를 씀, 가격표 비교표 Free "No"·유료 등급 "Yes"), Claude Duet(연구 미리보기, 2026-10-21 — 먼저 말을 걸고 연결한 앱을 지켜보며 일을 처리하는 에이전트 앱, iOS·Android·claude.ai, 대기 명단으로 미국 Pro·Max·Ultra 부터, 같은 사용량 한도를 씀), Personal Finance(베타, 2026-11-05 — 은행·카드·대출·투자 계좌를 연결해 잔액·지출을 한 쪽에서 보고 물음, 미국만), Computer use(Claude Desktop 의 Cowork·Claude Code 에서 화면을 보고 허락한 앱을 클릭·입력으로 다룸, macOS·Windows, 2026-03 연구 미리보기로 시작 — 도움말 "available for Pro, Max, and Ultra plans"), **Claude Code 포함**. 5시간 세션 한도 + 모든 모델에 걸리는 주간 한도. API(Console) 사용은 포함 안 됨 |
| Max | $100 | 없음 (월 결제만) | Pro 전부 + 5시간마다·주마다 Pro 의 5배 사용량("5x Pro usage every 5 hours and every week"), 더 높은 출력 한도, 새 기능 먼저, 혼잡 시간 우선 접근, Fable 은 주간 한도의 50% 까지. Claude Code 포함. **월 API 크레딧 $100**(Console 조직에 연결해 받음, 대화형 Claude Code 에는 안 씀, 2026-10-07 부터) |
| Ultra | $200 | 없음 (월 결제만) | Max 전부 + 주간 사용량 Pro 의 10배, **5시간 한도 없음**(검증된 계정만 — 계정·결제 이력으로 자동 검증, 검증 전에는 임시 5시간 한도가 걸림, 전화번호 인증과는 별개). Fable 은 주간 한도의 50% 까지. 월 API 크레딧 $200. 옛 Max 20x(Pro 의 20배)가 이름을 바꾼 것이고 기존 구독자는 같은 값으로 자동 이전됨(Ultra 도움말 "The Max 20x plan is now called the Ultra plan", 2026-10-29 확인과 2026-11-04 확인 사이에 바뀜) |
| Team Standard 좌석 | $25/좌석 | $20/좌석/월 | 2–150명. Pro 보다 많은 사용량, Claude Code·Cowork, Claude Design·Slides·Docs, Claude Science, Claude Data · Sheets(베타, Team 은 기본 켜짐) · Whiteboards(베타), Claude Meetings(베타, 2026-11-12 — Google Meet 통화에 Claude 를 보이는 참가자로 넣어 메모·답변·아티팩트를 만듦, 녹음은 안 남기고 받아쓰기·요약·화면 설명만 저장, Team 은 기본 켜짐·Enterprise 는 Owner 가 켬, ZDR·HIPAA-ready·CMEK 조직은 안 됨, 연결 도구를 안 쓰는 메모·답변은 요금제에 포함되고 회의 중 만든 문서·보드는 2027-02-10 까지 무료), Computer use(베타, 2026-11-20 부터 조직마다 차례로 — 기본 꺼짐·Owner 가 켬, 새 Claude 경험(Chat and Cowork unified)에서만, Claude Desktop 이나 Desktop 이 열린 컴퓨터로 웹·모바일에서, Claude Code 와 따로 고른 "Cowork" 작업에서는 안 됨, ZDR·CMEK 조직은 못 켬, Enterprise 는 역할로 나눔), 조직 전체 검색, 중앙 결제·관리, SSO, 기본값으로 학습에 안 씀. Claude Motion(베타, Team 은 기본 켜짐 — 글·차트를 코드로 움직이는 애니메이션, MP4 내보내기)·@Claude(Claude Tag — Slack 스레드에서 불러 씀, 2026-12-08 공개 베타 끝·정식 출시, Owner 가 설정함, Microsoft Teams 판은 대기 명단). 혼잡 시간 우선 접근 됨(비교표 Team "Yes"). 월 API 크레딧 Standard 좌석당 $20 · Premium 좌석당 $100 을 한 잔고로 모아 월 $500 까지. 웹 검색·커넥터는 Owner 가 조직 단위로 켜야 함. 새 Projects(베타, 2026-11-30 — Team·Enterprise, 관련 일을 스레드로 나눠 동시에 돌림). 모바일 앱 접근을 Owner 가 막을 수 있음(2026-12-02 — 제한 없음·관리 안 되는 앱 차단·모바일 전부 차단). Explore(베타, 2026-12-09 — Team·Enterprise, 웹·데스크톱. 동료가 회사에 공유한 아티팩트를 찾아 그대로 쓰거나 "Make your own" 으로 고칠 수 있는 사본을 만듦, Team 은 기본 켜짐·Enterprise 는 Owner 가 켬, 로그인 없이 보는 공개 Explore 도 있으나 EU·UK 는 안 됨) |
| Team Premium 좌석 | $125/좌석 | $100/좌석/월 | Standard 좌석의 5배 사용량, Fable 은 주간 한도의 50% 까지(비교표 "50% of weekly limits on premium seats"). Standard 좌석은 Fable 이 플랜 사용량에 안 들어가고 처음부터 사용량 크레딧(종량)으로만 씀(Fable 도움말 "standard seats on Team plans … run on pay-as-you-go usage credits"). 50% 는 주간 한도 안의 몫이라 한도가 늘지는 않음. 나머지는 Standard 와 같음. 좌석 종류를 섞어 살 수 있음 |
| Enterprise | $20/좌석/월 + 사용량 과금 | 연 결제만 | 가격표 문구: "US$20/seat/month + tax, billed annually, 20 seat minimum. Usage cost scales with model and task." 셀프 가입과 영업 상담 두 길이 있고 청구서·외상 결제(Invoicing / net terms)는 영업 상담 쪽만 됨. 사용량은 API 요금으로 매김. Team 전부 + 사용자·조직 지출 한도, 역할 기반 권한, SCIM, 감사 로그, Compliance API, 데이터 보존 설정, 네트워크 접근 제어·IP 허용 목록, HIPAA 대응, Claude Security(베타), 보안 센터·inference hooks·중앙 관리 등(2026-11-05, 일부 베타 — 중앙 관리는 2026-12-08, 보안 센터는 2026-12-09 에 정식 출시. 중앙 관리는 회사당 IdP 여럿을 받고 등록은 되돌릴 수 없음, 보안 센터는 HIPAA-ready 조직에서 기본 꺼짐. inference hooks 의 업로드 파일 검사(2026-12-04)·IP 허용 목록 Admin API(2026-12-09)는 베타). 프로젝트에 비용 코드 태그를 달아 지출을 나눠 봄(베타, 2026-11-06 릴리스 노트). Claude Data 는 2026-11-20 부터 기본 켜짐. Fable 은 API 표준 요금으로 매김 |

- 가격표는 세금 별도라고 적고("Prices shown don't include applicable tax"), Pro 도움말은 지역마다 표시 가격에 세금이 들어가기도 하고 결제 때 붙기도 한다고 씀. 웹 구독 기준이고 모바일 앱 결제가는 다를 수 있다고 Max 도움말에 적혀 있음
- 가격표가 개인 등급을 Free · Pro · Max $100 · Ultra $200 넷으로 나란히 적고, Max·Ultra 도움말도 같은 값과 "available as a monthly subscription only" 를 적음. Max → Ultra 로 올리면 남은 기간을 일할 계산함(월 API 크레딧을 이미 받았으면 차액분을 바로 받음). Google Play 구독은 올릴 때 새 등급 값을 다 내고 남은 값은 기간으로 바뀜
- 한도 재설정(limit reset)은 Anthropic 이 대상 요금제에 가끔 나눠 주는 것임("Limit resets are given occasionally to eligible plans"). 쓰면 5시간 한도나 주간 한도가 바로 가득 참(검증된 Ultra 는 5시간 한도가 없어 주간만). Settings > Usage 의 "Reset for free" 로 쓰고(터미널·IDE 의 Claude Code 에는 단추 없음), 되돌릴 수 없고, 쓰기 전에 내리거나 해지하면 사라짐. 지금 나눠 주는 것은 Fable 5.2 출시 혜택(2026-11-09)임 — Max·Ultra·Team Premium 좌석(옛 좌석제 Enterprise 의 프리미엄 좌석 포함)은 유료 기간에 따라 Fable 재설정 1–3개(6개월 미만 1 · 6–12개월 2 · 12개월 넘음 3, 2027-03-08 만료). Pro·Team Standard 좌석의 몫(한 주 동안 Fable 을 주간 한도의 50% 까지 플랜 안에서 쓰고 Fable 재설정 1개)은 2026-11-16 23:59 PT 에 끝났고, 남은 재설정도 그때 만료됨 — 지금은 다시 사용량 크레딧으로만 씀. 2026-11-09 10:00 PT 전에 유료 결제가 있던 계정만 받고, Free·셀프 가입 Enterprise·사용량 과금 Enterprise 는 대상 아니고, HIPAA-ready Enterprise 는 Fable 재설정을 못 씀(출시 혜택 FAQ)
- 월 API 크레딧 도움말: "Free, Pro, and Enterprise plans aren't eligible." Console 조직을 연결한 owner 하나가 받아 감. 새 구독자는 7일 지나야 받고, 비영리·과학자 할인 Team 도 같은 액수를 받음
- 유료 등급은 한도를 넘으면 사용량 크레딧을 켜서 API 표준 요금으로 이어 쓸 수 있음. Anthropic 은 주간·월간 상한 같은 다른 제한을 재량으로 걸 수 있다고 적음
- 어긋나는 값: 혼잡 시간 우선 접근을 가격표 비교표는 Pro "No"·Max "Yes" 로 적고, Pro 도움말은 Pro 혜택에 "Priority access to Claude during high-traffic periods" 를 넣음. 가격표가 등급을 나란히 비교한 표라 그쪽을 기준으로 적었음
- Claude Design·Slides·Docs 는 가격표 비교표도 이제 Free "Yes" 로 적어 릴리스 노트(2026-09-16)와 맞음. 아티팩트 도움말: "The Docs, Slides, and Design templates are available on all plans and are on by default." Enterprise 는 "they turn on by default on October 15, 2026". 단 Cowork 통합 도움말은 아직 "On paid plans" 라고 씀 (2026-10-11 확인)

#### 기준선 — 클로드가 직접 못 하는 것
- **이미지 생성·편집 못 함.** 도움말 원문: "Claude doesn't generate photos or illustrations the way image-generation tools do." 대신 HTML·SVG 로 도표·차트·인터랙티브 시각물을 대화 안에 만들고(웹·데스크톱 베타), 올린 이미지를 읽고 분석함
- **사실적인 영상 생성 못 함.** Claude Motion 도움말 원문: "Claude Motion doesn't use a video generation model, so it doesn't create realistic footage or people." 대신 Team·Enterprise 에서 글·차트를 코드로 움직이는 애니메이션을 만들어 MP4 로 내보냄
- **음악(오디오) 생성은 확인 못 함 — 기능이 있다는 공식 근거를 못 찾음.** 가격표 기능 비교표와 릴리스 노트 전체(2025-08-01–2026-12-02)에 음악·오디오 생성 항목이 없음. "없다"고 적은 공식 문서를 찾은 것은 아니라서 부재를 근거로 한 추정임 (2026-12-10, 가격표·changelog(2026-12-01–12-09)에 music·audio·song 0건. 2026-11-10 도움말 검색 "music" 은 아래 디렉터리 정책 1건뿐)
- **커넥터 디렉터리도 이미지·영상·오디오 생성 도구를 안 받음.** Software Directory Policy 4.B: "Software that uses AI models to generate images, video, or audio content" 는 디렉터리에 안 받고, 영상 생성 모델·음성·TTS·음악 모델·디자인용이 아닌 이미지 생성 모델을 예로 듦. 슬라이드·도표·차트·UI 시안·로고처럼 디자인 보조로만 그리는 이미지 도구는 예외이고, Anthropic 이 서면으로 따로 허락하면 들어올 수 있음. 정책 범위가 "into our Directories" 라서 사용자가 직접 붙이는 커스텀 커넥터·Claude Code MCP 까지 막는다고 읽히지는 않음(정책 문구를 읽은 해석, 따로 확인한 문서는 없음)
- **실시간 웹 검색은 됨 — "실시간 검색을 못 한다"는 말은 지금 틀림.** 웹 검색은 Free 포함 모든 등급에서 됨(Team·Enterprise 는 Owner 가 켜야 함, 새 Claude 경험에서는 스위치 없이 필요할 때 검색함). 웹 검색을 켜면 사용자가 준 URL 의 본문을 직접 가져오는 web fetch 도 됨. Free 에서 긴 글을 통째로 가져오면 사용량 한도를 많이 먹는다고 도움말이 경고함
- **외부 게시·발송은 조건부로 됨 — 스스로는 못 하고 커넥터가 있어야 함.** Google Workspace 커넥터(모든 등급)로 Gmail 발송·답장·전달(기본은 사용자 승인 필요, Team·Enterprise 는 Owner 가 멤버에게 묻지 않고 실행하게 둘지 정함. Auto 모드에서는 자동 점검이 위험하다고 막지 않으면 묻지 않고 실행됨 — 도움말 "The check can miss risky actions"), Calendar 일정 생성·수정·삭제, Drive 업로드·공유가 됨. Microsoft 365 커넥터는 2026-07-07 에 쓰기 도구가 붙음(메일 발송, 일정, OneDrive·SharePoint 파일 생성·수정). 2026-12-09 부터 커넥터를 11-09 전에 붙인 Team·Enterprise 조직에서 기본 꺼져 있던 쓰기 도구가 "Always ask" 로 차례로 켜짐 — 관리자가 막은 것은 그대로고, Always allow 로 둔 도구는 묻지 않고 실행될 수 있음. 커넥터로 파일 보내기·받기(베타, 2026-11-24 부터 차례로 — Pro·Max·Ultra, Team·Enterprise 는 Owner 가 켬, Free 는 나중. 직접 붙인 커스텀 커넥터·MCP 서버는 안 됨. 받기는 파일당 500MB·한 번에 10개, 보내기는 채팅·웹 Claude Code 에서 한 번에 10개·합계 500MB, 로컬 Claude Code 에서 파일당 500MB·한 번에 8개. 시크릿 채팅·예약 작업·Remote Control 세션은 안 됨). Google Docs·Sheets·Slides 커넥터(베타, 2026-10-06)로 Google 파일을 만들고 고침. SNS 게시처럼 커넥터가 없는 곳에는 직접 못 올림
- **Claude Code 는 Free 에서 못 씀** — Pro 이상 또는 Console 의 API 크레딧이 필요함
- **Free·Pro·Enterprise 구독으로는 API 를 쓰지 못함** — Pro 도움말: "The Pro plan does not include API usage through the Claude Console." Max·Ultra·Team 은 월 API 크레딧이 붙음(2026-10-07 부터, 요금 표)

#### 라이선스
- 독점 서비스임. Claude Code 저장소(`anthropics/claude-code`)의 LICENSE.md 도 오픈소스가 아니고 "© Anthropic PBC. All rights reserved. Use is subject to Anthropic's Commercial Terms of Service." 임

#### 출처
- [Plans & Pricing | Claude](https://claude.com/pricing) — 공식 (원문 열어 봄)
- [What is the Max plan? | Claude Help Center](https://support.claude.com/en/articles/11049741-what-is-the-max-plan) — 공식 (원문 열어 봄)
- [What is the Ultra plan? | Claude Help Center](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan) — 공식 (원문 열어 봄)
- [What is the Pro plan? | Claude Help Center](https://support.claude.com/en/articles/8325606-what-is-the-pro-plan) — 공식 (원문 열어 봄)
- [Use Claude Code with your Pro, Max, or Ultra plan | Claude Help Center](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan) — 공식 (원문 열어 봄)
- [Enabling and using web search | Claude Help Center](https://support.claude.com/en/articles/10684626-enabling-and-using-web-search) — 공식 (원문 열어 봄)
- [Can Claude produce images? | Claude Help Center](https://support.claude.com/en/articles/9002504-can-claude-produce-images) — 공식 (원문 열어 봄)
- [Use voice mode | Claude Help Center](https://support.claude.com/en/articles/11101966-use-voice-mode) — 공식 (원문 열어 봄)
- [Use Google Workspace connectors | Claude Help Center](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors) — 공식 (원문 열어 봄)
- [What are artifacts and how do I use them? | Claude Help Center](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) — 공식 (원문 열어 봄)
- [Get started with Claude Data](https://support.claude.com/en/articles/17454700-get-started-with-claude-data) · [Get started with Claude Sheets](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets) · [Get started with Claude Whiteboards](https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards) · [Use Claude Meetings](https://support.claude.com/en/articles/18325154-use-claude-meetings) · [Get started with Claude Motion](https://support.claude.com/en/articles/17454997-get-started-with-claude-motion) — 공식 (원문 열어 봄)
- [See your monthly recap](https://support.claude.com/en/articles/15672559-see-your-monthly-recap) · [Install an artifact as an app](https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app) · [Send files to connected apps and save files from them](https://support.claude.com/en/articles/18534325-send-files-to-connected-apps-and-save-files-from-them) — 공식 (원문 열어 봄)
- [Introducing Claude Duet](https://claude.com/resources/articles/claude-duet) — 공식 (원문 열어 봄)
- [Let Claude use your computer in Cowork](https://support.claude.com/en/articles/14128542-let-claude-use-your-computer-in-cowork) · [Set up computer use for Team and Enterprise plans](https://support.claude.com/en/articles/18483812-set-up-computer-use-for-team-and-enterprise-plans) · [Get started with Claude Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) — 공식 (원문 열어 봄)
- [Claude Fable models on your plan](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan) — 공식 (원문 열어 봄)
- [Claude Tag](https://claude.com/product/tag) — 공식 (원문 열어 봄)
- [Monthly API credits for Max, Ultra, and Team plans](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans) — 공식 (원문 열어 봄)
- [Changelog | Claude](https://claude.com/changelog) — 공식 (원문 열어 봄 · 옛 도움말 릴리스 노트 주소가 2026-12-04 에 이리로 넘어감)
- [Explore is now in beta](https://claude.com/changelog/explore-is-now-in-beta) · [Claude Tag in Slack is now generally available](https://claude.com/changelog/claude-tag-in-slack-is-generally-available) · [Security Center is now generally available](https://claude.com/changelog/security-center-is-generally-available) · [Centralized management is now generally available](https://claude.com/changelog/centralized-management-is-generally-available) · [Microsoft 365 connector write tools turning on by default](https://claude.com/changelog/microsoft-365-write-tools-turning-on) — 공식 (원문 열어 봄)
- [Claude for Google Workspace](https://claude.com/claude-for-google-workspace) · [Claude now works in Google Docs, Sheets, and Slides](https://claude.com/resources/articles/claude-now-works-in-google-docs-sheets-and-slides) — 공식 (원문 열어 봄)
- [What is a limit reset?](https://support.claude.com/en/articles/17007452-what-is-a-limit-reset) · [Claude Fable 5.2 launch offers](https://support.claude.com/en/articles/17506494-claude-fable-5-2-launch-offers) — 공식 (원문 열어 봄)
- [Anthropic Software Directory Policy](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy) — 공식 (원문 열어 봄)
- [anthropics/claude-code LICENSE.md](https://github.com/anthropics/claude-code/blob/main/LICENSE.md) — 공식 (원문 열어 봄)

### ChatGPT
[<kbd>↑ 목차</kbd>](#목차) [<kbd>☰ 한눈에 보기</kbd>](#한눈에-보기) [<kbd>← Claude</kbd>](#claude) [<kbd>Gemini →</kbd>](#gemini)

- **역할**: 범용
- **한 줄**: OpenAI 의 대화형 AI. 채팅·이미지 생성(ChatGPT Images)·음성·딥 리서치·에이전트 모드·코딩 에이전트(Codex)를 한 구독으로 씀
- **클로드와 잇는 법**: 공식 Claude Code 플러그인 `openai/codex-plugin-cc` (설치: `/plugin marketplace add openai/codex-plugin-cc` → `/plugin install codex@openai-codex` → `/codex:setup`). `/codex:review`·`/codex:rescue` 등으로 Codex 에게 리뷰·작업을 넘김. 인증은 로컬 Codex CLI 로그인을 그대로 씀 — ChatGPT 계정(Free 포함) 또는 OpenAI API 키. 쓴 양은 Codex 사용 한도에서 빠짐. Codex CLI 를 MCP 서버로 띄우던 `codex mcp-server` 는 지금 `openai/codex` 소스에 없음(2026-10-13·2026-12-06 main 에서 다시 확인, 남은 것은 외부 MCP 서버를 관리하는 `codex mcp` 뿐). 공식 changelog 가 2026-08-24 폐기 예고 뒤 **2026-09-05 에 `codex mcp-server` 와 따로 돌던 `codex-mcp-server` 바이너리를 없앴다**고 적고, 연동은 실험 단계인 `codex app-server` 로 하라고 함(원문 열어 봄). 없앤 판은 Codex CLI 0.154.0(2026-09-09)임 — 공식 changelog 의 그 판 항목 "The deprecated `codex mcp-server` entry point is no longer available"(원문 열어 봄, 2026-10-25). 그걸 쓰는 옛 글·커뮤니티 설정은 지금 안 돎. claude.ai 공식 커넥터 디렉터리(claude.com/marketplace/connectors-plugins)에는 OpenAI·ChatGPT 커넥터가 없음 — 로그인 안 한 공개 목록 기준(2026-10-13 에 938개를 봄, 2026-11-24·2026-11-30 에 다시 봐도 OpenAI 가 만든 항목 없음). API 키(`OPENAI_API_KEY`)로 모델을 부르는 커뮤니티 MCP 서버는 여럿 있음
- **확인한 날짜**: 2026-12-12

#### 무료·유료와 이용 조건

| 구분 | 조건 |
|---|---|
| 분류 | 부분 무료 |
| 개인 이용 | Free 로 가능함 |
| 상업·업무 이용 | 개인용 Terms of Use 와 기업용 Services Agreement(API·Business·Enterprise)가 나뉨. EU판 개인용 약관(2026-01-16판)은 "including personal, non-commercial use of our Services by consumers" 라고 적고, 끝에 **"Business use of the Services addendum"** 을 두어 "If you use our Services for commercial or business use, the following terms apply" 로 업무 이용을 받아들임(책임 한도·면책·준거법만 달라짐). 등급으로 가르는 문구는 없음 — 원문 열어 봄. 한국에 걸리는 ROW판(row-terms-of-use, Effective 2026-01-01)에는 **이 부록이 없음**. 첫머리가 "services for individuals" 라고만 하고 비상업 한정 문구도 없으며, "If you are a business or organization, to the extent permitted by law, you will indemnify and hold harmless us" 처럼 조직 이용을 전제한 조항을 둠. 기업용(Enterprise·API)은 "Business Terms" 를 가리킴 — 원문 열어 봄(2026-10-05) |
| 생성물의 상업적 이용 | 가능함. 개인용 약관(EU판·ROW판 같은 문장) "you (a) retain your ownership rights in Input and (b) own the Output. We hereby assign to you all our right, title, and interest, if any, in and to Output." — 원문 열어 봄, 등급 구분 없음. Business·Enterprise 는 Services Agreement 4.1 "Customer … owns all Output" — 원문 열어 봄. 예외로 **음성 출력은 비상업 용도로만**: Service Terms(2026-11-13판, 아래 인용 문장 그대로 — 11-13 판 14절 Dots 의 결제 조항이 ChatGPT Wallet 약관을 가리킴. 11-10 판과 문장 대조는 못 했고, 음성 문장은 그대로) "ChatGPT Voice Output is for non-commercial use only and may not be distributed or repackaged as a standalone audio recording … Any rights in Output assigned to you do not include ChatGPT Voice Output." — 원문 열어 봄 |

- 특이점: 개인용 요금제는 끄지 않으면 대화가 학습에 쓰임 — 약관 "If you do not want us to use your Content to train our models, you have the option to opt out by updating your account settings". Business·Enterprise·API 는 Services Agreement 4.2 "will not use Customer Content to develop or improve the Services, unless Customer explicitly agrees" (둘 다 원문 열어 봄)
- EU판 약관은 Open Terms Archive 가 공식 페이지에서 받아 둔 사본(2026-10-04 기준 최신)으로, ROW판은 openai.com 이 막혀 r.jina.ai 리더가 받아 준 원문으로 읽었음(2026-10-05)
- 이 절의 출처: [Europe Terms of Use + Service Terms (Open Terms Archive 사본)](https://github.com/OpenTermsArchive/genai-versions/blob/main/ChatGPT/Terms%20of%20Service.md) — 공식(원문 열어 봄) · [OpenAI Services Agreement (Open Terms Archive 사본)](https://github.com/OpenTermsArchive/genai-versions/blob/main/ChatGPT/Commercial%20Terms.md) — 공식(원문 열어 봄) · [Terms of Use (ROW)](https://openai.com/policies/row-terms-of-use/) — 공식(원문 열어 봄, 2026-11-24 은 직접 열림)

#### 요금과 등급별 권한
| 등급 | 월 요금 | 연 결제 시 | 할 수 있는 것 · 한도 |
|---|---|---|---|
| Free | $0 | – | 일상 텍스트 채팅 무제한(GPT-5.6 Luna, 남용 방지 단서), Think 도 GPT-5.6 Luna. 이미지 생성(ChatGPT Images — 2026-11-04 에 Images 2.6 모델이 나왔으나 등급별 배포는 공지에 없어 Free 가 2.6 인지 확인 못 함 — 릴리스 노트 11-04 항목·가격표 모두 등급 언급 없음 (2026-12-06))·파일 업로드·음성·데이터 분석·딥 리서치는 따로 좁은 한도, 문맥 창 27K. 예약 작업·Sites 없음. 광고는 Free·Go 에만 붙고 2026-02-09 미국에서 시험을 시작해 일부 지역으로 넓히는 중(원문 열어 봄). 광고가 도는 지역의 Free 는 **Ads-Free** 로 바꿀 수 있음 — 광고가 없는 대신 메시지 한도가 낮아지고 이미지 생성·딥 리서치 같은 도구가 빠짐(광고 도움말, 원문 열어 봄). Library 저장 공간 512 MB(Free FAQ "Use Library with 512 MB of storage", 원문 열어 봄, 2026-12-06). 음성은 GPT-Live-1.1 Quip 을 제한적으로, 24시간 단위로 셈(원문 열어 봄). Codex 는 GPT-6 Luna 로 짧은 코딩 작업만(데스크톱 앱, 순차 배포 — 원문 열어 봄), GPT-5.6 Terra 도 Work·Codex 데스크톱에서 제한적으로 씀(원문 열어 봄 — Codex 에서는 2026-12-02 에 대부분 사용자의 모델 선택에서 빠짐, learn changelog). Work·Codex 안의 이미지 생성은 Free 에 없음(가격 FAQ "Image generation isn't available on the Free plan", Codex·Work 를 두고 한 문장이라 채팅 쪽 한도와는 따로임 — 원문 열어 봄, 2026-10-31). 정확한 횟수 한도는 공식 문서에 숫자가 없음 — 도움말은 한도에 닿으면 앱이 알린다고만 함 (2026-10-05) |
| Go | $8 (USD 결제, 일부 국가만 현지 통화 — 원문 열어 봄) | 없음 — 월 결제만(도움말 "we do not support annual billing … for ChatGPT Go, Plus, or Pro", 원문 열어 봄) | Free 대비 메시지·파일 업로드·이미지 생성 10배(검색 요약 — 공식 도움말은 배수 없이 "higher limits" 라고만 함, 확인 못 함 (2026-12-06)). 음성은 GPT-Live-1.1 Quip 3시간(원문 열어 봄). 문맥 창 54K(추론 256K — 가격표 비교표, 원문 열어 봄, 2026-11-06), 예약 작업·영상 음성 통화 됨. 채팅·Think 는 GPT-5.6 Luna, GPT-5.6 Sol·옛 모델(4o 등) 없음. 광고가 붙을 수 있음 — 가격표 "This plan may include ads"·광고 도움말에 이어 Go 도움말도 "Ads are being tested with eligible ChatGPT Go users in select regions" 로 바뀌어 공식끼리 맞음(2026-10-25 에는 Go 도움말이 "We may start testing ads in ChatGPT Go in the future" 였음, 셋 다 원문 열어 봄, 2026-11-12). ChatGPT 가 되는 모든 나라에서 가입됨(원문 열어 봄), 2025 년 인도에서 시작했다는 것은 제3자. Codex 는 GPT-6 Luna 로 가벼운 작업(원문 열어 봄) |
| Plus | $20 (iOS 미국 앱스토어 구입 목록은 $19.99 — 원문 열어 봄, 2026-10-31) | 없음 — 월 결제만(원문 열어 봄) | 광고 없음. 채팅은 GPT-6(GPT-6 Sol 이 Instant·Medium·High 를 맡음, 순차 배포 중)이 Latest 를 대신하고(2026-11-23 부터는 채팅용으로 다듬은 GPT-6.2 — GPT-6.2 Sol 의 한 판 — 가 순차로 들어와 모델 메뉴에 GPT-6.2 가 보이면 Latest 를 맡음, 릴리스 노트·모델 도움말, 원문 열어 봄, 2026-11-24) GPT-5.6 Sol 은 직접 고를 때만 씀(Extra High·Pro 없음), GPT-6 Astra·GPT-6.1 Sol·GPT-6.2 Astra·GPT-6.2 Sol(2026-11-17 추가)·GPT-6.3 Astra(2026-12-11 추가) 은 Work·Codex 에서. Thinking 이미지 생성, 확장된 메모리·딥 리서치, Projects·예약 작업·Sites, 문맥 창 54K(추론 256K)(원문 열어 봄). 가격표는 "custom GPTs" 를 적지만 Free FAQ 는 "New GPT creation and publishing are not available on personal ChatGPT accounts, including Free, Go, Plus, and Pro" 라고 함 — 둘 다 원문 열어 봄, 서로 어긋남. ChatGPT Space(대화형 페이지·발표 자료, Library 를 대신함)가 2026-11-20 부터 18세 이상 Plus 에 순차 배포됨 — 릴리스 노트, 원문 열어 봄. 가격표 비교표는 아직 Plus 를 No 로 적어 공식끼리 갈림 (2026-12-06 에도 같음). Dot(상시 도는 에이전트)이 2026-12-02 부터 지원 지역의 18세 이상 Plus 에 순차 배포됨 — 릴리스 노트·Plus 도움말 "Access is rolling out gradually to Plus users aged 18 and older in supported regions"·가격표 비교표 Plus "Dots: Yes" 가 맞음(셋 다 원문 열어 봄, 2026-12-06). 가격표는 Plus·Pro 에 "Dots include extended usage for a limited time" 을 붙임. custom GPT 는 2026-12-11 10:00(태평양 시각)에 모든 요금제에서 은퇴했고 플러그인으로 옮겨야 함 — 그 뒤 화면에서 옮기는 것은 유예받은 고객만, Enterprise 관리자는 Admin 플러그인으로 2027-02-28 까지 옮김(FedRAMP·유예 승인을 받은 Enterprise 는 2027-02-28 은퇴, custom action 은 안 옮겨짐 — 은퇴 FAQ, 원문 열어 봄, 2026-12-12. custom action 문장은 2026-11-24 대조). 가격표 Plus·Pro 칸과 Go 도움말은 2026-12-12 에도 custom GPTs 를 적음. 에이전트 모드 월 40회, 음성 GPT-Live-1.1 3시간(원문 열어 봄). Codex 는 웹·CLI·IDE·iOS, 자동 코드 리뷰·Slack 연동, GPT-6.3 Astra(2026-12-11 추가, 순차 배포)·GPT-6.2 Astra·GPT-6.2 Sol(2026-11-17 추가)·GPT-6.1 Sol·GPT-6.1 Terra(2026-10-26 추가)·GPT-6 Sol·Luna, 한도를 넘으면 ChatGPT 크레딧을 사서 이어 씀(원문 열어 봄) |
| Pro $100 | $100 | 없음 — 월 결제만(Pro 도움말 "Pro is billed monthly. Annual billing … not available", 원문 열어 봄) | Pro 는 $100·$200·$500 세 단계(원문 열어 봄 — "Plans at $100, $200, or $500 USD per month"). 2026-10-29 부터 Pro $100·$500 의 Work·Codex 한도가 전의 2배이고, 채팅의 GPT-6 Pro 주간 한도와 Plus 한도는 그대로임(Pro 도움말·릴리스 노트, 원문 열어 봄, r.jina.ai 경유, 2026-11-12). Pro 는 Codex 5시간 한도가 없음(원문 열어 봄 — "Pro plans currently have no five-hour limit", 주간 한도는 붙을 수 있음). 단계별 사용량 배수(옛 5x·20x)는 가격 페이지에서 빠졌고, 도움말은 $200 이 $100 보다 많고 $500 이 가장 많다고만 함. 채팅에서 GPT-6 Pro(GPT-6 Astra 기반)·GPT-5.6 Sol Pro·Extra High, Dot(상시 도는 에이전트 — 2026-12-02 부터 Plus 에도 순차 배포, 같은 날 EEA·영국·스위스의 Pro 에도 열림, 2026-12-08 부터 Pro·Business 의 Dot 은 자기 이메일 주소로 일을 받고 답함 — Enterprise 는 미리 보기 동안 꺼져 있고 관리자가 켬, 릴리스 노트 원문 열어 봄), 문맥 창 128K(추론 400K)(원문 열어 봄). GPT-6 Pro 는 무제한이 아니고 Pro $100 은 GPT-6 Pro·GPT-5.6 Sol Pro 가 주간 한도 하나를 나눠 씀(원문 열어 봄). 음성 GPT-Live-1.1 15시간, 에이전트 모드 월 400회(Pro 전체, 원문 열어 봄). 월 API 크레딧 $100(아래 `월 API 크레딧`, 원문 열어 봄, 2026-11-06) |
| Pro $200 | $200 (원문 열어 봄) | 없음 — 월 결제만(원문 열어 봄) | $100 보다 사용량이 많음(원문 열어 봄). 2026-09-10 께 멈췄던 신규 가입이 다시 열렸고(멈췄던 시점은 제3자), **2026-10-29 에 9-29 메일로 알린 사용량 축소가 취소됨** — 낮은 Work·Codex 한도를 받던 구독자는 2배가 되어 높은 쪽과 같아졌고 새 가입자도 그 한도를 받음. 채팅의 GPT-6 Pro 주간 한도도 낮은 쪽이 높은 쪽에 맞춰짐(Pro 도움말 "The reduction announced in our September 29 email is canceled"·릴리스 노트, 원문 열어 봄, r.jina.ai 경유, 2026-11-12). GPT-6 Pro 주간 한도에 닿으면 GPT-5.6 Thinking Medium 으로 자동으로 넘어감. 음성 GPT-Live-1.1 무제한(남용 방지 단서)(둘 다 원문 열어 봄). 월 API 크레딧 $200(원문 열어 봄, 2026-11-06). **2026-11-17 부터 Codex 에서 GPT-6.2 Sol 을 Ultrafast 로 씀** — 포함 한도를 Standard 의 6배로 쓰고, 산 크레딧은 2027-02-28 까지 판촉가 3배. GPT-6.2 Astra·GPT-6 Astra·GPT-6.1 Sol 의 Ultrafast 는 여전히 안 됨(Work·Codex 도움말, 원문 열어 봄, r.jina.ai 경유 · learn changelog, 원문 열어 봄, 2026-11-18). Pro 도움말 표도 Pro 200 을 "GPT-6.2 Sol in Codex only" 로 적어 공식끼리 맞음(원문 열어 봄, 2026-11-24) |
| Pro $500 | $500 (원문 열어 봄) | 없음 — 월 결제만(원문 열어 봄) | Pro 중 유일하게 GPT-6 Astra Ultrafast 와 GPT-6.1 Sol Ultrafast 를 씀(원문 열어 봄 — "includes GPT-6 Astra Ultrafast and GPT-6.1 Sol Ultrafast", 6.1 Sol Ultrafast 는 2026-10-08 추가, Enterprise·Edu 일부도 씀). 사용량이 가장 큼, 2026-10-29 부터 Work·Codex 한도가 전의 2배(Pro 도움말, 원문 열어 봄). Astra Ultrafast 는 기본 한도를 Standard 의 8배로, Fast 는 2.5배로 씀(원문 열어 봄). 한도를 다 쓴 뒤 크레딧으로 쓰는 Ultrafast 는 Standard 크레딧 단가의 6배임(원문 열어 봄). 2026-11-17 부터 GPT-6.2 Astra·GPT-6.2 Sol 도 Ultrafast 로 씀 — 포함 한도를 Standard 의 6배로 쓰고, 산 크레딧은 2027-02-28 까지 3배 · 2027-03-01 부터 6배, 토큰 속도는 Standard 의 최대 4.5배(가격 페이지·Speed 문서, 원문 열어 봄, 2026-11-18). Pro $100 은 크레딧을 사도 Ultrafast 가 안 열리고, Pro $200 은 GPT-6.2 Sol 만 열림(Work·Codex 도움말, 원문 열어 봄, r.jina.ai 경유, 2026-11-18). 음성 한도는 확인 못 함 — 음성 도움말 표에 Pro $500 줄이 없음 (2026-12-12). 월 API 크레딧 $500(원문 열어 봄, 2026-11-06). 2026-09-29 출시는 제3자 |
| Business Standard 좌석 | $25/좌석 | $20/좌석/월 | $20 은 연 결제가(learn 가격 페이지 "*2+ users, billed annually. $25 per user per month when billed monthly.", 원문 열어 봄). 최소 좌석은 공식끼리 갈림 — Business 개요 도움말 "You can start a new ChatGPT Business workspace with 1 paid Standard or Premium seat"·가격표 FAQ "Each Business workspace supports 1–200 seats" 는 1좌석, learn 가격 페이지 각주는 아직 2+ (셋 다 원문 열어 봄, 2026-12-06). SAML SSO·MFA·관리 기능, 업무 데이터는 기본으로 학습에 안 씀(원문 열어 봄). Codex 한도는 Plus 와 같은 5시간당 어림표이고 주간 한도가 더 붙을 수 있음(원문 열어 봄). 음성 GPT-Live-1.1 3시간, 넘으면 분당 1.25크레딧. 에이전트 모드 월 40회(원문 열어 봄). 채팅의 Pro 모델(GPT-6 Pro·GPT-5.6 Sol Pro 합산) 월 15회(Business 모델·한도 도움말, 원문 열어 봄, r.jina.ai 경유, 2026-11-12). 월 API 크레딧 유료 Standard 좌석당 $20(워크스페이스 합산 월 $500 상한, 원문 열어 봄, 2026-11-06). 2026-11-23–12-07 에 새로 만든 Business 워크스페이스는 Standard·Premium 좌석의 Work·Codex 주간 포함 사용량이 2026-12-31 까지 2배임 — Standard 의 5시간 한도는 그대로, 기존·재활성 워크스페이스는 해당 없음(Business 모델·한도 도움말 "created from November 23 through December 7, 2026"·가격표 배너 "Sign up for ChatGPT Business by Dec 7", 원문 열어 봄, 2026-12-06 — 11-30 까지였던 기간이 늘어남). fast mode 는 도움말에도 들어옴 — "Through December 31, 2026, Fast mode on supported models in Work and Codex uses your included allowance or workspace credits at the same rate as Standard speed. This temporary rate applies to ChatGPT Business Standard and Premium seats." 도움말 문장은 새 워크스페이스로 한정하지 않고, 가격표 배너는 Dec 7 까지 가입과 묶어 적음(둘 다 원문 열어 봄, 2026-12-06) |
| Business Premium 좌석 | $125/좌석 | $100/좌석/월 | 2026-08-25 부터 일반 제공(공식 공지). Standard 의 5배 사용량(2026-08-25 공지 기준 — 2026-10-29 릴리스 노트 제목이 Premium 의 Work·Codex 사용량도 늘렸다고 하나 본문에 배수가 없어 새 배수는 확인 못 함 (2026-11-12)), 5시간 한도 없음, 주간 재설정. 채팅의 Pro 모델(GPT-6 Pro·GPT-5.6 Sol Pro 합산) 주 50회(Business 모델·한도 도움말, 원문 열어 봄, r.jina.ai 경유, 2026-11-12). Standard·Premium 을 한 워크스페이스에 섞어 배정하고 바꿀 수 있고, 좌석 수 조건은 Standard 행대로(1좌석부터라는 도움말과 2+ 각주가 갈림). Business 에서 Dot(상시 에이전트)은 Premium 만 쓴다는 것은 출시 공지(릴리스 노트 "eligible Pro and Business Premium users")의 문장임. Dots 소개 페이지는 지금 "Available for Plus, Pro, Business, and Enterprise plans" 로 좌석 종류를 안 가름(원문 열어 봄, r.jina.ai 경유, 2026-12-06) — Standard 좌석도 되는지는 확인 못 함 (2026-12-06). Enterprise 는 관리자가 켜야 씀(원문 열어 봄, 2026-10-25). 음성 GPT-Live-1.1 15시간, 넘으면 분당 1.25크레딧(원문 열어 봄). 월 API 크레딧 유료 Premium 좌석당 $100(Standard 와 합쳐 워크스페이스 월 $500 상한, 원문 열어 봄, 2026-11-06). 가격표(chatgpt.com/pricing) Business 탭에 Standard seat·Premium seat 칸이 같이 있으나 금액은 스크립트로 채워져 받은 원문에 숫자가 없음 — Premium 금액은 Business 개요 도움말 표("Monthly plan: $125 per user per month"·"Annual plan: $100 per user per month, billed annually")에서 본 값임 (원문 열어 봄, 2026-11-24) |
| Enterprise / Edu | 견적 ("Contact sales" — 원문 열어 봄) | 연 결제 있음(가격표 FAQ "annual plans for Business and Enterprise", 원문 열어 봄). 크레딧제·토큰제 가격도 있음 | 맞춤 가격, SCIM·EKM·RBAC·감사 로그·데이터 보존·거주지 통제, 우선 처리(원문 열어 봄). flexible pricing 이면 고정 한도 없이 크레딧만큼 쓰고, 아니면 대부분 기능이 Plus 와 같은 좌석당 한도(원문 열어 봄) |

- Codex 5시간당 로컬 메시지 어림(공식 가격 페이지, Plus 와 Business Standard 가 같음): GPT-6.3 Astra 18–150 · GPT-6.2 Astra 6–50 · GPT-6.2 Sol 17–180 · GPT-6 Astra 5–45 · GPT-6.1 Sol 15–160 · GPT-6.1 Terra 35–285 · GPT-6 Sol 15–150 · GPT-6 Luna 350–3,000. Pro 는 5시간 한도가 없음(주간 한도는 붙을 수 있음). 고정 한도가 아니라 작업 크기에 따라 달라진다는 단서가 붙음. ChatGPT Work 는 Codex 와 같은 요금·크레딧·한도를 나눠 씀. 이미지 생성은 한도를 평균 3–5배 빨리 씀. 데스크톱 음성(ChatGPT Voice in Desktop)은 Codex 사용 예산에서 분당 $0.05 를 쓰고, 크레딧으로 내는 Business·Edu·Enterprise 와 크레딧을 더 산 Plus·Pro 는 분당 1.25크레딧 (원문 열어 봄, 2026-10-31). GPT-6.3 Astra 는 Enterprise·Edu(flexible pricing 아님)에서 한도가 다르다는 단서가 붙음 (원문 열어 봄, 2026-12-12)
- 크레딧 값: iOS 미국 앱스토어 구입 목록에 100 Credits $4.00 · 125 Credits $5.00 · 500 Credits $20.00 · 2500 Credits $90.00 이 있음(앞 셋은 크레딧당 $0.04, 2500 은 $0.036, 원문 열어 봄, 2026-12-06). 2026-10-31 에 보였던 1000 Credits $40.00 은 2026-12-06 목록(상위 10개만 보임)에 안 보임. 웹 결제가는 공식 가격표에서 금액을 못 봄 — 가격 FAQ 는 "Credit purchase prices and applicable discounts depend on your plan or agreement" 라고만 함. Business Premium 출시 공지는 프로모션 크레딧을 "$100 worth of workspace credits (2,500 credits)" 로 적어 Business 워크스페이스 크레딧도 크레딧당 $0.04 로 셈(원문 열어 봄, r.jina.ai 경유, 2026-11-12). 같은 목록에 "ChatGPT Plus $200.00" 항목도 있으나 무엇인지(연 결제인지 옛 Pro 이름인지) 설명이 없어 판정 못 함 (원문 열어 봄, 2026-12-06 에도 있음)
- Sites 호스팅: 2027-01-31 까지 무료이고, 2027-02-01 부터 Plus·Pro·Business 가 월 허용량을 넘긴 호스팅 사용량에 요금을 매길 예정임. 2027-01-01 부터 앱에 사용량이 보임 (learn 가격 FAQ, 원문 열어 봄, 2026-12-12)
- 월 API 크레딧: Pro·Business 구독에 OpenAI API 크레딧이 매달 붙음 — Pro $100·$200·$500 등급은 각각 $100·$200·$500, Business 는 유료 Standard 좌석당 $20 · Premium 좌석당 $100 을 워크스페이스에 합쳐 월 $500 까지. Free·Go·Plus 는 없음. 구독 소유자가 7일 넘은 유료 구독을 자기가 소유한 API 조직에 한 번 이어야 받고(같은 이메일, 무료 체험·무상 구독 제외), 첫 지급은 일할, 남은 것은 결제 주기 끝에 사라짐. 연 결제 Business 는 한 해 몫을 한 번에 받음. API 키로 쓰는 Codex 에는 못 쓰고 ChatGPT·Codex 사용 한도도 안 늘어남. 금액·지속 여부는 바뀔 수 있다는 단서가 붙음 (developers.openai.com 안내 · chatgpt.com/pricing 비교표, 둘 다 원문 열어 봄, 2026-11-06). 2026-10-28 에 생김(도움말 릴리스 노트 "API credits for eligible ChatGPT Pro and Business plans", 원문 열어 봄, r.jina.ai 경유 — learn changelog 에는 항목이 없음)
- 다른 앱에서 요금제 쓰기(Sign in with ChatGPT): Go·Plus·Pro·Business 는 참여하는 상업 앱·사이트에서 API 키 없이 요금제의 Work·Codex 한도(개인 요금제는 허락하면 크레딧도)로 AI 요청을 처리하게 할 수 있음. Free 는 로그인만 됨. Go·Plus·Pro 는 Settings > Usage 에서 앱마다 주간 한도를 둠. 대화·메모리는 넘어가지 않음 (도움말, 원문 열어 봄, r.jina.ai 경유, 2026-11-12). 언제 생겼는지는 확인 못 함
- 음성 모델: Advanced·Standard voice 는 2026-12-11 에 은퇴했고 음성은 Live(GPT-Live)가 기본임. 설정에서 옛 음성을 고를 수 없음. 영상·화면 공유(iOS·Android)는 아직 Advanced voice 가 맡음 (2026-11-10 공지 · 2026-12-11 릴리스 노트·음성 FAQ, 원문 열어 봄, 2026-12-12)
- 등급별 모델: Codex 쪽만 원문으로 확인했음 — Free·Go 는 GPT-6 Luna, Plus 이상은 GPT-6 Sol·Luna 에 어림표상 GPT-6 Astra·GPT-6.1 Sol(2026-09-29 추가)·GPT-6.1 Terra(2026-10-26 추가, Work·Codex 만이고 Chat 에는 없음, Free·Go 는 못 씀 — changelog·learn 가격 페이지, 원문 열어 봄. chatgpt.com 가격표 비교표는 Free·Go 도 "Yes" 로 적어 공식끼리 갈림 (2026-12-12))도 씀. GPT-5.6 Sol·Terra·Luna 는 learn 가격·모델 페이지에서는 크레딧 단가표에만 남지만, GPT-6 도움말 표는 Work 에서 Plus·Pro·Business·Enterprise 가 GPT-5.6 Sol·Terra·Luna 를, Codex 에서 Free·Go 가 GPT-5.6 Terra 를 쓴다고 적고 가격표 비교표도 Free·Go 의 GPT-5.6 Terra 를 "Limited access in Work and Codex on desktop" 으로 적음(둘 다 원문 열어 봄, 2026-11-30). learn changelog 는 2026-12-02 에 Codex 가 GPT-5.6 Sol·GPT-5.6 Terra 를 대부분 사용자의 모델 선택에서 뺐고, 2026-12-23 부터 그 모델의 기존 스레드는 다음 메시지 때 GPT-5.6 Sol → GPT-6.2 Sol · GPT-5.6 Terra → GPT-6.1 Terra 로 자동으로 바뀐다고 적음 — 도움말 표와 가격표는 2026-12-06 에도 고치지 않아 공식끼리 갈림(셋 다 원문 열어 봄). Astra Ultrafast·GPT-6.1 Sol Ultrafast 는 Pro $500 과 일부 Enterprise·Edu 만. GPT-6.2 Astra·GPT-6.2 Sol 은 2026-11-17 에 Plus·Pro·Business·Enterprise·Edu 의 Work·Codex 에 들어왔고(Enterprise·Edu 는 관리자가 켜야 씀) 그 날 채팅(Chat)에는 안 들어옴. 2026-11-23 에 채팅용 GPT-6.2(GPT-6.2 Sol 의 한 판)가 Plus·Pro·Business·Enterprise 채팅에 따로 순차 배포됨 — Instant–Extra High 를 맡고, Pro 단계는 GPT-6 Pro 그대로라 GPT-6.2 Pro 는 없음, Work·Codex 모델은 안 바뀜(릴리스 노트·모델 도움말, 원문 열어 봄, 2026-11-24). Business 모델 도움말은 아직 "Regular Chat keeps its existing model choices" 라고 적음. Codex CLI 로 GPT-6.2 를 쓰려면 0.166.0 이상(도움말, 원문 열어 봄). GPT-6.3 Astra 는 2026-12-11 에 Plus·Pro·Business·Enterprise·Edu 의 Work·Codex 에 순차로 들어왔고 채팅(Chat)에서는 못 고름 — 크레딧 단가는 GPT-6.2 Astra 와 같은 200·10·1,000크레딧인데 포함 사용량은 같은 요금제에서 GPT-6.2 Astra 의 약 3배(Plus·Pro·Business), Fast 는 포함·크레딧 모두 2배, Ultrafast 는 없음. Codex CLI 는 0.177.1 이상. 올린 영상·오디오를 읽는 Video·Audio Understanding 도 GPT-6.3 Astra 로 Plus·Pro·Business·Enterprise 의 Work·Codex 에 들어옴(오디오는 초당 입력 20토큰, 영상은 뽑은 프레임을 이미지 입력으로 셈) (릴리스 노트·모델 도움말·learn 가격·Speed 문서, 원문 열어 봄, 2026-12-12). 크레딧 단가는 100만 토큰당 입력·캐시·출력 GPT-6.2 Astra 200·10·1,000크레딧, GPT-6.2 Sol 50·2.5·250크레딧(가격 페이지·changelog, 원문 열어 봄 · 모델 도움말, 원문 열어 봄, r.jina.ai 경유, 2026-11-18). GPT-6.1 Sol 은 Work·Codex 에만 있고 채팅(Chat)에는 없음(공식 learn). GPT-6 는 채팅에 Plus·Pro·Business·Enterprise 부터 순차로 들어오는 중 — 모델 메뉴에서 Latest 를 대신하고 GPT-6 Sol 이 Instant–Extra High, GPT-6 Pro(GPT-6 Astra)가 Pro 를 맡음(도움말, 원문 열어 봄, r.jina.ai 경유, 직접 열리는 공식 경로로는 겹쳐 보지 못함 (2026-10-13)). GPT-5.5 는 2026-10-14 에 **ChatGPT 로그인으로 쓰는 Codex 에서만** 은퇴했고, API 와 API 키로 쓰는 Codex 는 영향이 없음. 대신 GPT-6.1 Sol 을 쓰라고 함(공식 Models 문서·changelog, 원문 열어 봄, 2026-10-25). 채팅 쪽은 Free·Go 가 GPT-5.6 Luna(Think 포함, Free FAQ·Go 도움말 기준 — 모델 도움말은 2026-12-12 에 "Free and Go use GPT-6 Luna by default in Chat" 로 바뀌었고 가격표 Free 칸도 "Unlimited text chats with GPT-6"·GPT-6 Luna 라고 적어 공식끼리 갈림, 모두 원문 열어 봄), Plus 이상은 위 GPT-6 배포 전까지 GPT-5.6 Sol, Pro·Business·Enterprise 는 GPT-5.6 Sol Pro·Extra High 도 씀. GPT-6 Pro(GPT-6 Astra 기반)는 도움말 문장상 Pro $100·$200·Business·Enterprise(Pro $500 은 그 문장에 없음). 가격표 비교표는 Plus 에 GPT-6.1 Sol·GPT-6 Astra·Sol·Luna 를 Yes 로 적음 (원문 열어 봄, 2026-10-05)
- Pro 등급은 제3자 글 중 "$200 하나"로 적은 2025 기준 글이 섞여 있음. 공식 가격 페이지가 $100·$200·$500 세 단계라서 그쪽을 따름

**영상(Sora)**: 지금은 **어느 등급에서도 영상 생성이 안 됨.** Sora 앱·웹이 2026-04-26 에 닫혔고(도움말 "The Sora web and app experiences were discontinued on April 26, 2026", 원문 열어 봄, r.jina.ai 경유), Videos API 와 `sora-2`·`sora-2-pro` 모델도 **2026-09-24 에 API 에서 제거됨**(2026-03-24 공지, 원문 열어 봄). ChatGPT 안의 영상 생성 버튼도 같이 빠졌다는 것은 제3자 글에서만 봤음. 예전 한도(Plus 480p 월 50개 등)는 Sora 1 시절 공식 글 기준이라 지금은 맞지 않음

#### 클로드로는 못 하는 것
- **이미지 생성·편집**: ChatGPT Images 로 대화 안에서 이미지를 만들고 고침(2026-11-04 부터 Images 2.6 모델 — 편집할 때 세부를 더 잘 지키고, 반복 GIF 만들기와 저장한 참조 이미지 재사용이 더해짐, 릴리스 노트 원문 열어 봄, r.jina.ai 경유). Free 에서도 됨(좁은 한도). 클로드는 이미지를 만들지 못하고 SVG·HTML 도표만 그림. 2026-12-10 부터 미국에서는 만든 이미지로 굿즈를 주문해 Fourthwall 이 찍어 보내 줌(릴리스 노트, 원문 열어 봄)
- 음성 대화·웹 검색·딥 리서치·에이전트·코딩 에이전트는 클로드에도 해당 기능이 있어서 이 칸에서 뺐음. 등급별 한도는 서로 다름
- 영상 생성은 2026-04-26 이후 ChatGPT 에서도 안 되므로 차이가 아님
- 그 밖에 ChatGPT 에만 있는 기능은 확인 못 함 — 공식 기능 비교표(chatgpt.com/pricing, r.jina.ai 경유로 원문 열어 봄)에 Dot(상시 에이전트)·Sites(웹사이트 게시)·Health·Finances·영상 음성 통화·Shopping 이 있으나, 클로드 기준선에 대응 항목이 없어 차이인지 판정 못 함 (2026-10-25, 비교표에 ChatGPT Space(Pro 만)도 더해짐 — 2026-11-20 부터 18세 이상 Plus 에도 순차 배포, 비교표는 아직 Plus 를 No 로 적음 (2026-11-24)). 2026-11-13 에 Dot 이 대신 결제하는 ChatGPT Wallet 이 생김 — 미국 18세 이상 Pro 에 순차 배포, 2026-12-02 부터 Dot 이 있는 미국 Plus 도 씀("Eligible Plus and Pro users in the US can use ChatGPT Wallet as soon as they have a dot", 릴리스 노트 원문 열어 봄), 결제 전 지문·Face ID 로 승인(릴리스 노트, 원문 열어 봄, r.jina.ai 경유). 이것도 기준선에 대응 항목이 없어 판정 못 함. 2026-12-08 부터 Pro·Business 의 Dot 이 자기 이메일 주소로 일을 받고, 2026-12-11 부터 GPT-6.3 Astra 가 Work·Codex 에서 올린 영상·오디오를 읽음(Plus·Pro·Business·Enterprise) — 둘 다 기준선에 대응 항목이 없어 판정 못 함 (릴리스 노트, 원문 열어 봄, 2026-12-12)

#### 라이선스
- ChatGPT 는 독점 서비스임
- Codex CLI(`openai/codex`)와 Claude Code 플러그인(`openai/codex-plugin-cc`)은 둘 다 Apache-2.0 오픈소스임

#### 출처
openai.com·chatgpt.com·help.openai.com 은 직접 받으면 Cloudflare 봇 확인(HTTP 403, `cf-mitigated: challenge`)으로 막힘. 2026-10-05·2026-10-25 에는 r.jina.ai 리더 경유로 이 세 곳의 원문을 열었음(아래 `r.jina.ai 경유`). chatgpt.com/pricing 은 경유로도 금액이 본문에 안 나와서(스크립트로 그림) 금액은 직접 열리는 learn.chatgpt.com 가격 페이지와 도움말로 맞췄음(2026-10-25). 그 밖에 원문을 연 것은 learn.chatgpt.com(가격·모델·changelog, 2026-10-05 확인) · developers.openai.com(API 폐기 안내), 약관의 Open Terms Archive 사본, GitHub 저장소임. 아래 `공식(검색 요약)` 은 공식 페이지지만 원문을 읽지 못했다는 뜻임. 2026-10-31 확인은 리더 경유 없이 직접 열리는 곳(learn.chatgpt.com · developers.openai.com · 앱스토어 · Open Terms Archive 사본 · GitHub)만 썼으므로, 도움말·chatgpt.com 에서 온 값은 그 날 다시 보지 못하고 그대로 둠. 2026-11-06 에는 chatgpt.com 의 pricing·plans/pro·features/dots 가 직접 열렸음(HTTP 200, 리더 경유 없음). help.openai.com·openai.com 은 그 날도 403 이라 도움말·ROW 약관에서 온 값은 다시 보지 못하고 그대로 둠. 2026-11-12 에는 learn.chatgpt.com·chatgpt.com/pricing·developers.openai.com 이 직접 열렸고(HTTP 200), help.openai.com·openai.com 은 403 이라 r.jina.ai 경유로 도움말·릴리스 노트·ROW 약관·Premium 공지를 다시 열었음. 2026-11-18 에도 같았고(learn.chatgpt.com·chatgpt.com/pricing·developers.openai.com 200, help.openai.com·openai.com 403 → r.jina.ai 경유), chatgpt.com/pricing 은 헤드리스 브라우저로는 403 이라 금액을 그림으로도 못 봄. 2026-11-24 에는 help.openai.com·openai.com 도 직접 열렸음(HTTP 200, 리더 경유 없음) — 그 날 다시 본 도움말·릴리스 노트·ROW 약관은 경유 없이 읽음. 2026-11-30 에도 네 곳(help.openai.com·openai.com·chatgpt.com/pricing·learn.chatgpt.com)이 모두 직접 열렸음(HTTP 200). GitHub API 는 세션 권한 밖이라 저장소 파일은 raw.githubusercontent.com 으로 받았음(LICENSE 둘 다 Apache-2.0, main 의 CLI 소스에 `mcp-server` 하위 명령 없음).
- [Pricing | ChatGPT Learn](https://learn.chatgpt.com/docs/pricing) — 공식(원문 열어 봄, 옛 주소 developers.openai.com/codex/pricing 에서 308 로 옮겨짐)
- [ChatGPT on the App Store (미국)](https://apps.apple.com/us/app/chatgpt/id6448311069) — 공식(앱 내 구입 목록, 원문 열어 봄, 2026-10-31)
- [Models](https://learn.chatgpt.com/docs/models) · [Changelog](https://learn.chatgpt.com/docs/changelog) | ChatGPT Learn — 공식(원문 열어 봄)
- [Fast and Ultrafast modes | ChatGPT Learn](https://learn.chatgpt.com/docs/agent-configuration/speed) — 공식(원문 열어 봄, 2026-11-18)
- [ChatGPT Work and Codex | OpenAI Help Center](https://help.openai.com/en/articles/20001275) — 공식(원문 열어 봄, 2026-11-24 은 직접 열림)
- [Deprecations | OpenAI API](https://developers.openai.com/api/docs/deprecations) — 공식(원문 열어 봄)
- [Europe Terms of Use + Service Terms (Open Terms Archive 사본)](https://github.com/OpenTermsArchive/genai-versions/blob/main/ChatGPT/Terms%20of%20Service.md) — 공식(원문 열어 봄)
- [OpenAI Services Agreement (Open Terms Archive 사본)](https://github.com/OpenTermsArchive/genai-versions/blob/main/ChatGPT/Commercial%20Terms.md) — 공식(원문 열어 봄)
- [Pricing | ChatGPT](https://chatgpt.com/pricing/) — 공식(원문 열어 봄, 2026-11-06 은 직접 열림 — 금액은 스크립트로 채워져 본문에 안 나옴)
- [API credits for ChatGPT subscribers | OpenAI API](https://developers.openai.com/api/docs/guides/chatgpt-api-credits) — 공식(원문 열어 봄, 2026-11-06)
- [What is ChatGPT Go? | OpenAI Help Center](https://help.openai.com/en/articles/11989085-what-is-chatgpt-go) — 공식(원문 열어 봄, r.jina.ai 경유)
- [Introducing ChatGPT Go, now available worldwide | OpenAI](https://openai.com/index/introducing-chatgpt-go/) — 자사 홍보(검색 요약)
- [About ChatGPT Pro tiers | OpenAI Help Center](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers) — 공식(원문 열어 봄, r.jina.ai 경유)
- [ChatGPT Plan | Plus](https://chatgpt.com/plans/plus/) · [Pro](https://chatgpt.com/plans/pro/) — 공식(원문 열어 봄, r.jina.ai 경유 — 금액은 본문에 안 나옴, 2026-10-25)
- [What is ChatGPT Plus? | OpenAI Help Center](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus) — 공식(원문 열어 봄, r.jina.ai 경유 — "$20/month (billed monthly)")
- [Dots | ChatGPT](https://chatgpt.com/features/dots/) — 공식(원문 열어 봄, r.jina.ai 경유)
- [ChatGPT Free Tier FAQ | OpenAI Help Center](https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq) — 공식(원문 열어 봄, r.jina.ai 경유)
- [Ads in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/20001047-ads-in-chatgpt) — 공식(원문 열어 봄, r.jina.ai 경유)
- [Premium seats are coming to ChatGPT Business | OpenAI](https://openai.com/index/premium-seats-chatgpt-business/) — 공식(원문 열어 봄, r.jina.ai 경유)
- [ChatGPT Business - Overview | OpenAI Help Center](https://help.openai.com/en/articles/8792828-chatgpt-business-overview) — 공식(원문 열어 봄, r.jina.ai 경유)
- [Choosing a model in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/20001354-choosing-a-model-in-chatgpt) — 공식(원문 열어 봄, 2026-12-12 — 옛 주소 …-gpt-6-and-other-models-in-chatgpt 에서 301 로 옮겨짐, 그 전에는 11909943)
- [Sora 2 is here | OpenAI](https://openai.com/index/sora-2/) — 자사 홍보(검색 요약, 2025 글)
- [Sora is here | OpenAI](https://openai.com/index/sora-is-here/) — 자사 홍보(검색 요약, 2024 글 — Plus 월 50개 한도의 출처라 지금은 무효)
- [OpenAI sets two-stage Sora shutdown… | The Decoder](https://the-decoder.com/openai-sets-two-stage-sora-shutdown-with-app-closing-april-2026-and-api-following-in-september/) — 제3자(검색 요약)
- [Why Sora Disappeared from ChatGPT | GlobalGPT](https://www.glbgpt.com/hub/why-sora-disappeared-from-chatgpt/) — 제3자(검색 요약)
- [OpenAI has paused its $200 ChatGPT sign-ups | Fortune](https://fortune.com/2026/09/11/openai-astra-chatgpt-pro-pause/) — 제3자(검색 요약)
- [ChatGPT Plans Compared (Sept 2026) | The AI Career Lab](https://theaicareerlab.com/blog/chatgpt-pricing-plans-explained) — 제3자(검색 요약)
- [Voice Mode FAQ | OpenAI Help Center](https://help.openai.com/en/articles/8400625-voice-mode-faq) — 공식(원문 열어 봄, r.jina.ai 경유)
- [ChatGPT agent | OpenAI Help Center](https://help.openai.com/en/articles/11752874-chatgpt-agent) — 공식(원문 열어 봄, r.jina.ai 경유)
- [ChatGPT release notes | OpenAI Help Center](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) — 공식(원문 열어 봄, 2026-11-24 은 직접 열림)
- [Custom GPT retirement and migration FAQ | OpenAI Help Center](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq) — 공식(원문 열어 봄, 2026-11-24)
- [ChatGPT Business models and limits | OpenAI Help Center](https://help.openai.com/en/articles/12003714) — 공식(원문 열어 봄, r.jina.ai 경유, 2026-11-12)
- [Using your ChatGPT plan in other apps and sites | OpenAI Help Center](https://help.openai.com/en/articles/20001542) — 공식(원문 열어 봄, r.jina.ai 경유, 2026-11-12)
- [Retiring Advanced and Standard Voice in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/20001638) — 공식(원문 열어 봄, r.jina.ai 경유, 2026-11-12)
- [What to know about the Sora discontinuation | OpenAI Help Center](https://help.openai.com/en/articles/20001152) — 공식(원문 열어 봄, r.jina.ai 경유)
- [Connectors & plugins | Claude](https://claude.com/marketplace/connectors-plugins) — 공식(공개 목록에 OpenAI 커넥터 없음, 2026-10-13)
- [openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc) — 공식
- [openai/codex](https://github.com/openai/codex) — 공식(main 소스를 받아 `mcp-server` 가 없음을 확인)
- [trailofbits/skills issue #301 — codex mcp-server removed in 0.154.0](https://github.com/trailofbits/skills/issues/301) — 제3자(Codex 릴리스 노트 인용)

### Gemini
[<kbd>↑ 목차</kbd>](#목차) [<kbd>☰ 한눈에 보기</kbd>](#한눈에-보기) [<kbd>← ChatGPT</kbd>](#chatgpt) [<kbd>Grok →</kbd>](#grok)

- **역할**: 범용
- **한 줄**: Google 의 대화형 AI. Gemini 앱과 Gmail·Docs·Sheets 안의 Gemini, 이미지(Nano Banana)·영상(Gemini Omni·Veo·Flow)·음악(Lyria) 생성, 딥 리서치, 상시 에이전트(Tasks in Gemini, 옛 Gemini Spark)를 Google AI 요금제(Google One)로 묶어 팜
- **클로드와 잇는 법**: **공식 Gemini API CLI**(`gemini-api`, 저장소 `google-gemini/gemini-api-cli`)로 Claude Code 에서 Gemini 모델을 부를 수 있음 — 공식 문서가 "built for AI agents with shell access" 이고 Claude Code 를 지원 대상으로 적음. 설치 스크립트로 깔고 `GEMINI_API_KEY` API 키로 인증하며, 이미지·미디어 생성, 파일 분석, 관리형 에이전트(딥 리서치) 호출을 셸 명령으로 하고 생성한 미디어는 파일로 쓴 뒤 경로를 돌려줌(원문 열어 봄, 2026-11-08). CLI 문서에는 무료·유료 키 문구가 없지만, API 가격 문서상 Gemini 4 Hydrogen·3.8 Flash 는 무료 등급 키로도 되고 Gemini 4 Carbon·Argon·Neon 은 무료 등급이 없어 유료 키가 있어야 함(무료 등급 입출력은 개선에 쓰임, 원문 열어 봄, 2026-12-08). 모델을 부르는 공식 MCP 서버·커넥터는 확인 못 함. 공식으로 있는 다른 것은 **Gemini API Docs MCP** (`https://gemini-api-docs-mcp.dev`, 원격 HTTP, `npx add-mcp "https://gemini-api-docs-mcp.dev"` 로 붙이고, Claude Code 는 `claude mcp add --transport http geminiDocs https://gemini-api-docs-mcp.dev` 로 붙인다고 공식 문서가 적음)와 공식 Gemini API 스킬(`google-gemini/gemini-skills`, 둘을 묶은 Gemini API Plugin 은 Antigravity 용)인데 **둘 다 Gemini 문서·SDK 사용법을 알려 주는 것뿐이고 Gemini 모델을 부르지는 않음**. 공식 문서는 이 MCP 를 "public MCP server" 라고만 하고 인증 절차는 적지 않음(원문 열어 봄). MCP 로 모델을 부르려면 커뮤니티 MCP 서버(`GEMINI_API_KEY` API 키 인증)나 커뮤니티 Claude Code 플러그인(`gemini-plugin-cc` 류, Google 과 무관하다고 스스로 밝힘)을 씀. 주의: Gemini CLI 는 **2026-06-18 에 AI Pro·Ultra 구독과 무료 Code Assist 개인용 요청을 끊었고**, 그 뒤로는 **유료** Gemini API 키나 Code Assist Standard·Enterprise 라이선스로만 돎. 구독자는 Antigravity CLI(Google 계정 로그인)로 옮겨 감 — Gemini CLI 를 감싼 옛 플러그인은 유료 API 키가 있어야 돎(원문 열어 봄). AI Pro 계정의 Antigravity CLI(`agy` 1.4.0)를 Claude Code 에서 헤드리스(`agy -p … --output-format json`)로 불러 보니 아래가 됨: 작업 폴더의 mp4 영상·wav 녹음을 경로만 주고 넘기면 초 단위 내용과 문장을 정답대로 냄, 이미지 생성(1024² jpg 한 장에 44–68초, 물으면 "Imagen 3" 라고 하나 기록·메타데이터엔 모델 이름이 없음), 5만 4천 자 파일 읽기. 한 번에 Antigravity 의 Gemini 4 Argon 주간 한도를 0.2–0.8% 씩, 짧은 물음 둘까지 여섯 번에 1.2% 씀. 영상·음악 생성 도구는 없음 (직접 돌려 봄, 2026-10-17). 참고로 클로드의 Google Workspace 커넥터(Gmail·Calendar·Drive, OAuth)는 Google 앱에 붙는 것이지 Gemini 에 붙는 것이 아님
- **확인한 날짜**: 2026-12-08

#### 무료·유료와 이용 조건

| 구분 | 조건 |
|---|---|
| 분류 | 부분 무료 |
| 개인 이용 | 무료 등급으로 가능함 |
| 상업·업무 이용 | 개인 계정도 됨. Gemini 앱에는 Google 서비스 약관(2026-07-30 시행)과 생성형 AI 금지 정책만 적용되고, 약관은 업무 이용자(business user)를 따로 정의해 배상 책임 조항을 더할 뿐 업무 이용을 막지 않음. 조직 명의로 쓰려면 조직의 권한 있는 대리인이 약관에 동의해야 함 (원문 열어 봄). 회사 계정은 Workspace·Gemini Enterprise 로 따로 감 |
| 생성물의 상업적 이용 | 가능함. Google 서비스 약관 본문에 "Google won't claim ownership over that content" 가 있음 — 첫 조사 때 근거로 삼은 생성형 AI 추가 약관은 **2024-05-22 부터 적용 안 되고** 그 내용이 본 약관으로 옮겨 갔음. 금지되는 것은 생성물로 AI 모델을 만드는 것, 생성물을 사람이 만든 것처럼 속이는 것 (원문 열어 봄). 보이지 않는 워터마크 SynthID 는 Google AI 생성물에 들어가고, Gemini 앱은 SynthID 와 Content Credentials 로 생성물 여부를 검증해 줌 (원문 열어 봄). 이미지의 **보이는 워터마크**가 무료·Pro 에만 붙는다는 것은 제3자 서술뿐이고 공식 도움말에는 등급 구분이 없음 — 확인 못 함 (2026-12-08, 이미지 도움말에 보이는 워터마크 문구 없음 — 검증 도움말은 12-02 에 봄). AI Pro 에 딸린 Google Flow Music Plus 혜택은 "Commercial use rights" 를 따로 적어 둠 (공식 도움말) |

- 특이점: 소비자 등급은 대화 일부를 사람이 검토하고 모델 개선에 씀. Keep Activity 를 끄거나 임시 채팅을 쓰면 앞으로의 대화는 검토에 안 쓰임. 검토된 대화는 활동을 지워도 최대 3년 보관, 기본 자동 삭제는 18개월 (원문 열어 봄). Gemini API 는 결제 계정이 붙은 Cloud 프로젝트로 부를 때만 유료 서비스라 프롬프트·응답을 개선에 안 쓰고, 무료 할당량·AI Studio 는 개선에 쓰고 사람이 읽을 수 있음(EEA·스위스·영국은 무료도 유료 규칙). API 약관은 "업무·전문 목적 개발자용, 소비자용 아님" 이라고 함 (원문 열어 봄, 2026-03-23 시행). Antigravity(CLI 포함)는 추가 약관이 따로 있어, 대화(Interactions)를 개선에 쓰고 "Google employees and contractors may access, view, review and use Interactions" 라고 적음. 유료·무료 구분은 없고 Gemini Enterprise·Workspace 로 쓰면 관리자 약관을 따름. 끄는 길은 "설정에서 바꾸라" 뿐임. 대화 기록은 antigravity-support@google.com 에 메일로 지워 달라고 할 수 있고, Remote Agents 기능의 데이터는 설정에서 언제든 지울 수 있다고 적음 (원문 열어 봄, r.jina.ai 경유, 2026-12-02, 시행일 표기 없음)
- 이 절의 출처: [Google Terms of Service](https://policies.google.com/terms?hl=en) — 공식(원문 열어 봄) · [Generative AI Additional Terms of Service](https://policies.google.com/terms/generative-ai?hl=en) — 공식(원문 열어 봄, 2024-05-22 부터 적용 안 됨) · [Gemini API Additional Terms of Service](https://ai.google.dev/gemini-api/terms) — 공식(원문 열어 봄) · [Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961?hl=en) — 공식(원문 열어 봄) · [Verify AI-generated images, videos, and audio](https://support.google.com/gemini/answer/16722517?hl=en) — 공식(원문 열어 봄) · [Gemini Watermark Policy by tier](https://www.removegeminiwatermarkai.com/blogs/gemini-watermark-policy-free-pro-ultra-api) — 제3자(원문 열어 봄, 워터마크 제거 도구 업체 글이고 Ultra 를 $34.99 로 적는 등 요금이 틀려 믿기 어려움)

#### 요금과 등급별 권한
| 등급 | 월 요금 | 연 결제 시 | 할 수 있는 것 · 한도 |
|---|---|---|---|
| 무료 | $0 | – | 연산량 기준 한도가 5시간마다 차오르고 주간 상한이 있음(2026-05-17 부터). 모델은 직접 못 고르고 자동 선택(Auto)만 됨 — 물음마다 Gemini 4 Hydrogen(2026-11-12 부터)과 빠르고 가벼운 모델 중 하나로 보냄. Neon·Carbon 은 무료 칸에 없음 (모델 도움말 원문, 2026-11-20). Tasks in Gemini 가 2026-11-17 부터 미국·인도·캐나다·호주·일본·한국에서는 구독 없이 됨(Hydrogen 으로 돎, 18세 이상·개인 계정 — 릴리스 노트. tasks 도움말은 2026-12-08 에 나라별 무료 구분 없이 적음). 컨텍스트 32k 토큰. 딥 리서치 되지만 붐비면 무료 사용자가 먼저 막힐 수 있음. 이미지는 Nano Banana 2(Flash-Lite 로 그리면 Nano Banana 2 Lite, 내려받기 1K), Gemini 앱 안 영상 생성은 안 됨. Flow 는 구독과 상관없이 하루 50크레딧(gemini.google 비교표는 무료 칸을 "100/mo + 50/day" 로 적어 Flow 크레딧 도움말의 "하루 50크레딧뿐"과 갈림, 2026-12-08), Nano Banana Pro 제한 접근, 붐비는 시간(UTC 14–17시)엔 영상 생성이 막힐 수 있음. 저장공간 15GB |
| AI Plus | $4.99 (2026-06-08 인하, 다음 갱신부터) — 전에는 $7.99 | 확인 못 함 — 공식 가격표(gemini.google·one.google.com)에 연 결제가가 없음 (2026-12-08) | 무료의 2배 한도, 컨텍스트 128k 토큰, Gemini 4 Hydrogen 선택(모델 도움말·가격표 두 곳이 같음 — 모델 도움말에 있던 Pro 모델은 빠짐, 2026-11-20), 영상 생성(Gemini Omni)·Daily Brief(미국)·예약 작업, Chrome 자동 탐색(auto browse, 미국·인도), Tasks in Gemini 상향 한도(가격표 두 곳), Mac 앱의 Computer use(2026-11-19 부터, 미국·영어·18세 이상, Pro·Ultra 도), Nano Banana Pro 로 다시 그리기, 이미지 내려받기 2K(무료는 1K), Gmail 교정 등 Gmail·Vids 안의 Gemini, Flow 월 200크레딧 추가, Google Colab 컴퓨트 단위 월 50(Google One 비교표), Google Flow Music 월 3,000크레딧(Google One 비교표 — Pro 의 상업적 이용권 같은 등급 혜택이 같이 붙는지는 확인 못 함, 2026-11-08), 400GB 저장공간(전 200GB, 가족 5명 공유 — Google One 비교표만 "400 GB or 2 TB" 로 적고 어떤 경우 2TB 인지는 설명 없음, 2026-11-08). 한도를 넘을 때 AI 크레딧을 살 수 있는지는 공식 원문이 갈림 — Flow 크레딧 도움말은 "Plus, Pro, Ultra 가 살 수 있음(일본 제외)", Gemini 한도 도움말·AI Pro 혜택 도움말은 Pro·Ultra 만 적음 (2026-11-26) |
| AI Pro | $19.99 | $199.99/년 (Google One 가격표 계산기) | 무료의 4배 한도, 컨텍스트 100만 토큰, Gemini 4 Neon(2026-11-18 부터, 앱·Antigravity·AI Studio — 모델 도움말·가격표 두 곳에서 Argon·3.1 Pro 가 빠지고 Neon 이 들어옴)·Gemini 4 Hydrogen(Antigravity 에서도)·AI Mode 의 Gemini 4 Carbon(AI Pro 혜택 도움말 목록, 일부 국가)·딥 리서치 확장, **Gmail·Docs·Sheets 안의 Gemini**, Tasks in Gemini(옛 Gemini Spark), Gemini Notebook(옛 NotebookLM) 상향 한도, Veo 3.1 Lite 제한 체험, Flow 월 1,000크레딧 추가, Google Flow Music(flowmusic.app) Plus 등급 혜택 — 월 10,000크레딧(약 2,000곡, AI 크레딧과 별개)·매일 충전·동시 생성 12개·상업적 이용권, Antigravity 입문 한도와 Antigravity·AI Studio 의 Gemini 4 Neon 확장 접근(Antigravity 에서는 Claude Sonnet 같은 Vertex Model Garden 모델도 상향 한도, 18세 이상·영어), Google Colab 컴퓨트 단위 월 200, Google Labs 실험 Dreambeans(영어), Gemini in Chrome 의 자동 탐색(auto browse, 미국·인도, 18세 이상), Android Studio 의 Gemini, Google Earth 의 Gemini 상향 한도·Google TV Create Hub·Playground(게임 만들기, 셋 다 미국), Google 검색에서 AI 가 동네 업체에 전화해 가격·예약 가능 여부를 확인해 줌(미국·영어, AI Pro 혜택 도움말), Google Cloud 크레딧 월 $10, 저장공간 5TB(가입 요금제에 따라 10TB), YouTube Premium Lite 포함(일부 국가, 체험 중엔 안 켜지고 가족 공유 안 됨). Workspace 안 Google Pics(포스터·SNS 이미지)도 됨. Google Health Premium(기기 필요, 일부 국가)·Google Home Premium Standard 포함, Jules 상향 한도 |
| AI Ultra (5x) | $99.99 | 없음 — 월 결제만 됨 (Google One 가격표) | 2026-05 I/O 신설. AI Pro 의 5배 Gemini·Antigravity 한도, Gemini 4 Neon 상향 접근(Antigravity·AI Studio 에서도 — Pro 보다 한도가 높음), **Gemini 4 Carbon**(Ultra 전용, 2026-11-10 부터 Gemini 앱·AI Mode·Antigravity·AI Studio — 출시 글·모델 도움말·가격표 두 곳이 같음. Ultra 의 모델 목록은 Hydrogen·Neon·Carbon 임(2026-11-20 모델 도움말). 옛 Deep Think 도움말 주소는 이제 "About Gemini models" 가 되어 Deep Think 문구가 없음), Chrome 자동 탐색 상향 한도, Flow 월 10,000크레딧 추가, Flow Music 월 30,000크레딧, Colab 컴퓨트 단위 월 1,000, 20TB 저장공간, YouTube Premium Family(100여 개국, 가족 관리자가 사야 같은 가구에 나눔), Google Cloud 크레딧 월 $40. Google Home Premium Advanced·Google Health Premium 포함, Gemini Agent(미국·영어) |
| AI Ultra (20x) | $199.99 (2026-05-19 I/O 에 $249.99 에서 인하) | 없음 — 월 결제만 됨 (Google One 가격표) | AI Pro 의 20배 한도, Gemini 4 Neon·Carbon 최고 접근(Antigravity 포함), Chrome 자동 탐색 상향 한도, 신기능 먼저, Antigravity 에이전트 최고 한도, Veo 3.1 최고 접근, Project Genie(I/O 블로그와 Google One 가격표 각주는 20x 전용, gemini.google 각주는 "Ultra 전용"이라고만 함), Flow 월 25,000크레딧 추가, Flow Music 월 30,000크레딧, Colab 컴퓨트 단위 월 2,000, 30TB 저장공간, Google Cloud 크레딧 월 $100. Google Home Premium Advanced·Google Health Premium 포함, Gemini Agent(미국·영어) |

- 이 표의 값은 따로 적지 않은 것은 모두 공식 가격표·도움말 원문으로 확인함. 연 결제가는 Pro 만 있음($199.99), Ultra 는 월 결제만 됨, Plus 는 확인 못 함 — gemini.google 가격표는 월 요금만 싣고, one.google.com 은 가격이 스크립트로 그려져 헤드리스 브라우저로 그려 확인함(2026-10-01). 2026-11-08 재확인에서 one.google.com 절약 계산기의 정적 문구 "Monthly ($19.99) Annual ($199.99)"·"Ultra plans are billed monthly only" 로 다시 봄(원문 열어 봄)
- 유료 등급은 한도에 닿아도 Flash-Lite 로 대화를 이어 감 (한도 도움말)
- **Gemini API 단가(USD, 1M 토큰당 입력 · 출력, 유료 등급)**: Gemini 4 Carbon $4.00 · $20.00 · Gemini 4 Argon $4.00 · $20.00 · Gemini 4 Neon $3.00 · $15.00 · Gemini 4 Hydrogen $1.50 · $7.50 · Gemini 3.8 Flash $0.75 · $3.75(2026-12-31 까지, 2027-01-01 부터 $1.50 · $7.50). Carbon·Argon·Neon 은 무료 등급 없음, Hydrogen·3.8 Flash 는 무료 등급 있음(그 입출력은 개선에 쓰임). Google 검색 그라운딩은 월 5,000건 무료 뒤 $14/1,000건 (API 가격 문서 원문 열어 봄, 2026-12-08 — 12-02 에 r.jina.ai 경유로 본 값과 같음)
- **학생 할인**: 미국 대학생은 AI Pro 1년, 140여 개국은 AI Plus 를 무료로 받음(2026-12-31 까지 신청, 끝나면 정가로 자동 갱신 — 릴리스 노트 2026-08-19). Google One 가격표는 AI Pro + YouTube Premium 학생 묶음 $8.99/월($35.98 상당)을 걸고, 학생 혜택은 SheerID 인증·최대 4년·학교 계정 불가라고 각주에 적음 (2026-12-02)
- **Tasks in Gemini(옛 이름 Gemini Spark, 2026-10 에 이름 바뀜)는 2026-11-17 부터 미국·인도·캐나다·호주·일본·한국에서 구독 없이 되고, 그 밖의 나라는 AI Pro·Ultra 만임. 18세 이상, 개인 계정만** (릴리스 노트 2026-11-17 — tasks 도움말에서는 이 구분이 빠짐, 2026-12-08). Google One 비교표는 한도를 Plus More · Pro Expanded · Ultra Higher·Highest 로 적음. tasks 도움말이 켜야 한다고 적는 것은 이제 History 하나이고(전에는 Personal Intelligence·Keep Activity), 모바일 앱·Mac 앱·웹에서만 됨(Google One 의 AI Pro 혜택 도움말도 같음, 2026-11-26). 모델은 무료·Plus 가 Hydrogen, Pro 가 Neon 까지, Ultra 가 Carbon 까지 고름(모델 도움말). 2026-10-13 부터 채팅 창에서 chat↔tasks 토글로 맡김. 국가는 tasks 도움말과 Google One 의 AI Pro 혜택 도움말 둘 다 이제 "Gemini 앱이 되는 곳 전부, EEA·나이지리아·스위스·영국 제외" 라고만 하고, 여섯 나라 무료·그 밖은 Pro·Ultra 라는 구분은 두 도움말에서 빠짐 — 그 구분은 릴리스 노트(2026-11-17)에만 남음. gemini.google 비교표는 무료 칸도 "Limited" 로 적고 각주는 "나라마다 다름" (2026-12-08. 11-26 에는 두 도움말 모두 여섯 나라 무료를 적었음, 11-20 에는 Google One 쪽이 "미국만·영어만"). 첫 조사의 "Ultra 전용·미국 베타"는 I/O 당시(2026-05) 계획이었음
- **Workspace(회사 계정)**: Workspace 가격표는 Gemini 앱을 모든 Business 요금제에 넣어 둠(Starter 는 기본 접근, Standard 부터 확장 접근). 다만 Google One FAQ 는 아직 "Workspace 고객은 Gemini 애드온을 산다" 고 적어 공식 두 곳이 갈림. 요금제 금액은 Business Starter $7 · Standard $14 · Plus $22(사용자당 월, 1년 약정 화면 기준)이고, 새 고객 도입가는 2026-12-08 에는 안 보임 — 정가 $7 · $14 · $22 와 "1년 약정 시 16% 절약"·"14일 무료 체험"만 있고, 할인 머리 띠와 "첫 20명·12개월" 각주도 없음(11-26 에는 $3.50 · $7 · $11 로 50%, 11-20 에는 20%, 11-02 에는 50%). r.jina.ai 경유로만 봄 — 직접 받은 원문은 금액이 스크립트로 그려져 숫자가 없어 못 겹쳐 봄. Enterprise 는 문의. 월 단위 약정 없는 요금은 확인 못 함 — 가격표가 "1년 약정 시 16% 절약" 이라고만 하고 r.jina.ai 경유 본문에는 연 약정가만 나옴, 리더의 접속 지역도 모름 (2026-12-08). 회사용 Gemini 앱인 **Gemini Enterprise** 는 Standard·Plus 판 $30/좌석/월부터(좌석 무제한)이고 회사 데이터로 학습하지 않음. gemini.google 가격표의 소기업 칸은 이제 Business 판 대신 "Gemini with Google Workspace" $14/좌석/월부터(300좌석까지)를 보임 — Business 판($21)은 FAQ 에 이름만 남았고 금액은 확인 못 함 — gemini.google 에 금액 없음, cloud.google.com/gemini-enterprise 에도 없음 (2026-11-26)
- **2026 가을 업데이트(2026-09-09)**: 음성으로 초안 쓰기(Gmail·Keep 은 Plus 부터, Docs 는 Pro 부터), Sheets canvas(스프레드시트를 작은 앱으로, Pro·Ultra), Spark(지금 이름 Tasks in Gemini)가 Chrome·Google Photos 와 연결됨(Pro·Ultra, 미국)
- **스킬이 Gems 를 대체함(2026-09-30 공지)**: 저장한 지시문을 `/이름` 으로 부르는 스킬이 모든 등급(18세 이상)에 들어옴. 개인 계정 Gems 는 2026-11 부터 지원이 끝나고 스킬로 자동 이전됨(Workspace 는 2027-03, 교육용 2027-06). 같은 때 실험 앱 Opal 도 닫음

#### 클로드로는 못 하는 것
- **이미지 생성·편집**: Nano Banana 2·Nano Banana Pro 로 대화 안에서 이미지를 만들고 고침(무료 포함, Pro 모델로 다시 그리기는 Plus 부터). 얼굴·목소리를 녹화해 만든 아바타를 이미지에 넣고 남과 나눌 수 있음(이미지 도움말, 등급 구분 문구 없음). Workspace 의 Google Pics 로 포스터·SNS 이미지 디자인(AI Pro 이상). 클로드는 이미지를 만들지 못함
- **영상 생성**: Gemini Omni(AI Plus 이상), Veo 3.1 Lite(AI Pro 제한 체험)·Veo 3.1(Ultra — 다만 Flow 크레딧 도움말은 Veo 3.1 Fast·Quality·Omni Flash 1.1 을 2026-12-05 에 퇴역시키고 Omni Flash 1.2·Veo 3.1 Lite 로 옮기라고 함, Veo Extend 는 2026-11-05 에 퇴역해 영상 늘이기는 Plus 이상의 Omni Flash 1.2 로만 됨. Gemini 앱 안의 Veo 3.1 도 빠지는지는 확인 못 함 — 도움말이 Flow 만 말함, 2026-12-02), Flow 영상 제작 도구(gemini.google 소개 칸 기준. Google One 비교표의 영상 생성 모델 칸은 Pro·Ultra 모두 Omni Flash 로만 적어 공식 두 곳이 갈림). 클로드는 영상을 만들지 못함
- **음악 생성**: Lyria 3.5 로 반주·보컬·가사가 든 곡을 만듦(무료 포함, 등급별 한도 차이). AI Pro 이상은 따로 된 음악 제작 도구 Google Flow Music(flowmusic.app)으로 곡·뮤직비디오를 만들고 다듬음. 클로드는 소리를 만들지 못함
- **Gmail·Docs·Sheets 화면 안에 내장된 AI**: 문서·메일을 쓰는 그 자리에서 교정·초안·음성 입력. 클로드는 Google 앱 안에 들어가지 않고 커넥터로 밖에서 읽고 씀(Gmail 발송·Drive 업로드 등)
- 딥 리서치·음성·장시간 에이전트는 클로드에도 비슷한 기능(Research·음성 모드·Cowork 예약 작업)이 있어 이 칸에서 뺐음

#### 라이선스
- Gemini 앱과 Google AI 요금제는 독점 서비스임
- Gemini CLI(`google-gemini/gemini-cli`)는 Apache-2.0 이지만 위에 적은 대로 구독 계정 로그인은 2026-06-18 에 끊겼음. 공식 Gemini API 스킬(`google-gemini/gemini-skills`)도 Apache-2.0 임
- 공식 Gemini API CLI(`google-gemini/gemini-api-cli`)는 Apache-2.0 임(LICENSE 원문 열어 봄)
- Antigravity CLI 는 오픈소스 라이선스가 없음 — 배포 저장소(`google-antigravity/antigravity-cli`)에 LICENSE 파일이 없고, README 가 Google 서비스 약관과 Antigravity 추가 약관을 따른다고 함

#### 출처
2026-12-02 재확인에서 가격표(gemini.google·Google One 직접)·약관·한도·모델·tasks·AI Pro 혜택·Flow 크레딧 도움말·릴리스 노트(2026-11-19 뒤 새 항목 없음)·이미지·검증 도움말·Gemini API CLI 문서·API 가격 문서·Workspace 가격표·Antigravity 약관·라이선스 원문(gemini-cli·gemini-skills·gemini-api-cli 셋 다 Apache-2.0)을 다시 열어 대조함. 월 요금·연 결제가·모델·한도·Workspace 도입가(50%)는 같았음. 항목에 없던 Gemini API 단가·학생 할인·Flow 의 Veo 3.1 Fast·Quality 퇴역 예정(2026-12-05)·Antigravity 기록 삭제 길을 새로 넣음. API 가격 문서로 "유료 키가 있어야 하나" 칸을 채움. Plus 연 결제가는 이번에도 원문에 없음.
- [Everything new in our Google AI subscriptions, fresh from I/O 2026](https://blog.google/products-and-platforms/products/google-one/google-ai-subscriptions/) — 공식(원문 열어 봄, 2026-05-19)
- [Get more done with the latest Google AI plan updates (fall 2026)](https://blog.google/products-and-platforms/products/google-one/fall-2026-ai-plan-updates/) — 자사 홍보(원문 열어 봄, 2026-09-09)
- [Gemini 4 Argon is now available in the Gemini app](https://blog.google/innovation-and-ai/products/gemini-app/gemini-4-argon-availability/) — 공식(원문 열어 봄, 2026-10-13)
- [Introducing Gemini 4 Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/) — 공식(원문 열어 봄, 2026-10-13, 성능 주장은 자사 홍보)
- [Automate tasks with skills in Gemini](https://blog.google/products-and-platforms/products/gemini/automate-tasks-with-skills/) — 공식(원문 열어 봄, 2026-09-30)
- [Google AI Plus is now available … including the U.S.](https://blog.google/products-and-platforms/products/google-one/google-ai-plus-availability/) — 공식(원문 열어 봄, 2026-01-27, $7.99·200GB 시절 글)
- [Google AI Pro & Ultra | gemini.google](https://gemini.google/subscriptions/) — 공식(원문 열어 봄)
- [Google AI plans | Google One](https://one.google.com/about/google-ai-plans/) — 공식(원문 열어 봄, 가격은 스크립트로 그려져 헤드리스 렌더링으로 확인)
- [Gemini Apps limits & feature availability](https://support.google.com/gemini/answer/16275805?hl=en) — 공식(원문 열어 봄, 옛 제목 Gemini Apps limits & upgrades for Google AI subscribers)
- [About Gemini models](https://support.google.com/gemini/answer/16345172?hl=en) — 공식(원문 열어 봄, 2026-11-20, 옛 제목 Use Deep Think in Gemini Apps)
- [Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) — 공식(원문 열어 봄, 2026-11-18, 성능 주장은 자사 홍보)
- [Gemini Apps release notes](https://gemini.google/release-notes/) — 공식(원문 열어 봄, 2026-11-17·11-19 항목)
- [Gemini 4 Carbon is now available](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/) — 공식(원문 열어 봄, 2026-11-10)
- [Introducing Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/) — 공식(원문 열어 봄, 2026-11-12, 성능 주장은 자사 홍보)
- [Generate & edit images with Gemini Apps](https://support.google.com/gemini/answer/14286560?hl=en) — 공식(원문 열어 봄)
- [Manage your Google Flow credits](https://support.google.com/flow/answer/16526234?hl=en) — 공식(원문 열어 봄)
- [Gemini Developer API pricing](https://ai.google.dev/gemini-api/docs/pricing) — 공식(원문 열어 봄, 2026-12-08)
- [Use Google AI Pro benefits - Google One Help](https://support.google.com/googleone/answer/14534406?hl=en) — 공식(원문 열어 봄)
- [Manage your tasks & workflows in Gemini Apps](https://support.google.com/gemini/answer/17094507?hl=en) — 공식(원문 열어 봄, 옛 제목 Use Gemini Spark…)
- [Gemini Spark](https://gemini.google/overview/agent/spark/) — 자사 홍보(원문 열어 봄)
- [An important update: Transitioning Gemini CLI to Antigravity CLI](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) — 공식(원문 열어 봄, 2026-05-19)
- [Set up your coding assistant with Gemini MCP and Skills](https://ai.google.dev/gemini-api/docs/coding-agents) — 공식(원문 열어 봄)
- [Gemini API CLI](https://aistudio.google.com/docs/cli) — 공식(원문 열어 봄, r.jina.ai 경유, 2026-11-26 — ai.google.dev 주소에서 옮겨짐)
- [google-gemini/gemini-api-cli](https://github.com/google-gemini/gemini-api-cli) — 공식(LICENSE 원문 열어 봄)
- [Compare Flexible Pricing Plan Options | Google Workspace](https://workspace.google.com/pricing) — 공식(원문 열어 봄, 금액은 r.jina.ai 경유로 받음 — 리더의 접속 지역 미상)
- [Google AI Plus gets price drop to $4.99 | 9to5Google](https://9to5google.com/2026/06/08/google-ai-plus-price-drop/) — 제3자(원문 열어 봄, 2026-06-08)
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) — 공식
- [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) — 공식
- [google-antigravity/antigravity-cli](https://github.com/google-antigravity/antigravity-cli) — 공식(README 원문 열어 봄)
- [Google Antigravity Terms of Service](https://antigravity.google/terms) — 공식(원문 열어 봄)

### Grok
[<kbd>↑ 목차</kbd>](#목차) [<kbd>☰ 한눈에 보기</kbd>](#한눈에-보기) [<kbd>← Gemini</kbd>](#gemini) [<kbd>Perplexity →</kbd>](#perplexity)

- **역할**: 범용
- **한 줄**: SpaceXAI(옛 xAI)의 대화형 AI. grok.com·iOS·Android 앱과 X 앱 안에서 쓰고, X 게시물 실시간 검색, 이미지·소리 붙은 영상 생성(Grok Imagine), 음성, 코딩 에이전트(Grok Build), 클라우드 컴퓨터 위 상시 에이전트(Grok Bot)를 한 구독으로 묶어 팜. 2026-10 부터 새 고객은 Grok·Grok Build(2026-11-30 Cursor 에서 이름을 바꿈)·X 를 한 구독으로 묶은 **The X Subscription**(Plus·Premium·Super·Ultra·Teams)으로 시작하고, 옛 SuperGrok 요금제는 바꾸지 않은 기존 구독자에게만 이어짐. 2026-06 부터 유료 등급은 제품 구분 없는 주간 공용 사용량 풀을 씀. 이 사전에서 쓸모가 갈리는 지점은 **X 게시물 실시간 검색**임
- **클로드와 잇는 법**: 공식 커넥터는 없음 — Claude 커넥터 디렉터리 주소(`claude.com/connectors/grok`·`xai`·`x-ai`·`spacexai`)가 모두 404 로 끝남(같은 방식으로 연 `firecrawl` 은 200, 2026-10-05 확인 — 주소는 `claude.com/marketplace/connectors/…` 로 넘어감). 공식 MCP 는 **Docs MCP**(`https://docs.x.ai/api/mcp`, 원격 HTTP, 인증 없음)뿐이고 xAI 문서 검색용이라 Grok 모델을 부르지 않음. **공식 Claude Code 플러그인** `xai-org/grok-build-plugin-cc`(Apache-2.0, 2026-07 공개)가 있음 — `/plugin marketplace add xai-org/grok-build-plugin-cc` 로 넣으면 Claude Code 안에서 Grok Build CLI 에 코드 리뷰(`/grok-build:review`)·설계 비판(`critique`)·작업 위임(`delegate`)을 맡기고 지금 대화를 Grok 세션으로 넘김(`import`). `grok` CLI 를 깔고 로그인해 둬야 하고(브라우저 로그인, 없으면 API 키), 구독 풀로 나가는지 API 단가로 나가는지는 확인 못 함 — 플러그인 README 와 docs.x.ai 의 Grok Build 개요·인증 문서가 인증(브라우저 로그인·디바이스 코드·`XAI_API_KEY`)만 적고 과금은 안 적음, 개요는 세션 안 `/usage` 가 "credit usage" 를 보여 준다고만 함 (2026-11-30). 모델·X 검색·Imagine 을 부르려면 **커뮤니티 MCP 서버**(`merterbak/Grok-MCP`·`libraz/grok-mcp` 등, 전부 MIT, `XAI_API_KEY` API 키 인증, API 단가로 과금)를 씀. X 검색만 필요하면 `guzus/grok-mcp` 같은 X 검색 전용 서버도 있음. 반대 방향으로 Grok Build TUI 에는 Claude Code 의 권한·환경 변수·MCP 서버·훅을 한 번에 가져오는 `/import-claude` 와 Claude Code 세션을 이어받는 `/resume-claude` 가 있음(2026-11-30 공지, 원문 열어 봄)
- **확인한 날짜**: 2026-12-12

#### 무료·유료와 이용 조건

| 구분 | 조건 |
|---|---|
| 분류 | 부분 무료 |
| 개인 이용 | Free 로 가능함. 가격표의 Free 칸(2026-12-06 다시 봄): "$0/month", "Limited Chat requests", "Limited Grok Build agent requests". 소비자 약관 최소 나이는 13세(13–17세는 보호자 동의) — 원문 열어 봄 |
| 상업·업무 이용 | 소비자 약관(2026-10-27 갱신판 — 2026-10-12판과의 실질 차이는 계약 법인명이 SpaceX Super Intelligence LLC 로 바뀐 것뿐, 10-12판은 2026-09-11판에 번들 구독 절을 새로 넣었음)에 업무·영리 이용을 막거나 "personal, non-commercial" 로 좁히는 문장은 없음. 다만 서문이 "Our Enterprise Terms of Service govern the use of our Services for developers and businesses, including SpaceXAI APIs and PromptIDE." 라고 써서 기업·개발자 이용은 기업 약관(2026-10-27 갱신판 — 2026-08-14 판 다음, 2026-12-12 원문 열어 봄) 쪽에 둠. 회사 메일로 가입하면 "your account may be linked to that organization’s Grok Enterprise subscription" 이고 관리자가 계정을 보고 관리할 수 있음(Business Domains 조항). 조직 명의로 쓰면 그 조직을 대신해 동의할 권한이 있어야 함 — 원문 열어 봄. 조직 계약·관리 기능이 필요하면 Teams(좌석당 $30–$200, 2026-10 부터 옛 Business 자리)·Enterprise(견적)로 감. Cursor Teams 계약(Anysphere MSA)에 붙는 **X Subscription Grok Addendum**(2026-10-27 갱신)이 팀이 쓰는 Grok 에 MSA 의 학습 안 함 약정("no-training commitment in Section 3(c) of the MSA")을 적용함. 단서가 붙음 — ZDR API 를 쓰지 않으면 비식별·집계 데이터는 SpaceXSI 가 "for any lawful purpose" 로 만들어 씀, 학습을 거부하거나 ZDR 을 골라도 사용자가 피드백을 보내거나 자동 안전 검토에 걸린 데이터는 안전·모더레이션 개선에 씀 — 원문 열어 봄, r.jina.ai 경유 (2026-11-06) |
| 생성물의 상업적 이용 | **X Subscription 유료 등급(Plus–Ultra)**: X-Subscription 약관이 생성물을 **명시적으로 양도**함("you own the Output. SpaceXSI hereby assigns to you …"), 출처 표기 요구는 같음(아래 번들 구독, 2026-10-25 원문 열어 봄, r.jina.ai 경유). **소비자 등급(Free·옛 SuperGrok 계열)**: 소유권은 사용자에게 남지만 명시적 양도 문구는 없음. 원문: "To the extent permitted by applicable law, and as between you and SpaceXAI, you retain your ownership rights to the User Content." (User Content = Input + Output). 같은 절이 "When using Output or SpaceXAI’s name, logos, trademarks, or other brand elements, you are required to obtain our permission and attribute your generation of the Output to the Service, as detailed in our Brand Guidelines." 라고 해서 **출처 표기를 요구함** — 브랜드 가이드(2025-02-14)는 생성물을 싣는 곳에 "Written with Grok" 또는 "Created with Grok" 를 눈에 띄게 적으라고 함. AI 생성 표시도 사용자가 붙이거나 SpaceXAI 가 붙일 수 있음("AI-Generated Disclosures"). 등급으로 가르는 문구는 없음. **Enterprise·옛 Business(기업 약관)**: "Customer … owns all right, title, and interest in the Output in perpetuity and … SpaceXAI hereby assigns to Customer all of its right, title, and interest in such Output" — 명시적 양도가 있음. **공통 금지(AUP, 2026-08-14 시행)**: "Using the Service or any Output to develop (or assist anyone in developing) machine learning models or any products or services that compete with SpaceXAI", "Scraping, harvesting or reselling any Input or Output", 워터마크·출처 메타데이터 제거 금지. Imagine 이미지·영상에는 지울 수 없는 Grok 워터마크가 붙음(FAQ: "There is no setting to remove the watermark") — 전부 원문 열어 봄 |

- 특이점: 소비자 약관은 입력물에 대해 SpaceXAI 에 "irrevocable, perpetual, transferable, sublicensable, royalty-free, and worldwide right" 를 주게 하고, 용도에 제품 개선·"other business purposes" 를 넣음. 로그인 상태에서는 학습 사용 여부를 고를 수 있음("you can select whether or not you want us to use your User Content to improve our products and services and train our models"). **로그인하지 않고 쓰면 학습에 쓰는 권리를 통째로 줌**("you grant us full rights to use any data you provide … for product development and model training purposes"). 옛 가격표 비교표의 "No training" 은 Business·Enterprise 에만 체크돼 있었음. 2026-10-25 새 비교표에는 그 줄이 없고 "Team-wide privacy settings" 가 Teams·Enterprise 에만 체크돼 있음 — 원문 열어 봄
- 특이점: **X 안의 Grok(Grok on X)은 이 약관이 아니라 X 서비스 약관을 따름** — 원문: "Use of Grok on the X platform is not governed by these Terms. To access Grok on X, you must agree to the X Terms of Service." X 약관(x.com/en/tos)은 "You retain your rights to any Content … you submit, input, create, generate, post, or display on or through the Services." 라고 해서 생성물 권리를 사용자에게 남기고, 입력·프롬프트·출력의 책임도 사용자에게 둠. 게시한 콘텐츠에는 X 에 "broad, royalty-free license" 를 줌 — 원문 열어 봄. 맨 위 시행일 "October 9, 2026" 판이 지금 시행 중이고 위 문구가 그대로 있음(2026-10-31 다시 열어 봄)
- 특이점: 운영사 이름이 약관·가격표·문서 모두 **SpaceXAI LLC**(네바다 법인, 텍사스 오스틴)로 바뀌어 있음. API 주소는 그대로 api.x.ai 임. 문서 docs.x.ai 는 docs.grok.com 으로, 약관 x.ai/legal 은 spacexsi.com/legal 로 넘어감(2026-12-12 — spacexsi.com 쪽은 봇 차단 없이 직접 열림). 언제 바뀌었는지는 확인 못 함 — 공식 공지를 찾지 않았음 (2026-10-05). 2026-10-12 약관판부터는 약칭이 **"SpaceXSI"** 로 바뀌어 이 항목의 약관 인용 속 "SpaceXAI" 가 원문에서 "SpaceXSI" 로 적힘(기업 약관 "SpaceXAI LLC (“SpaceXSI”)", 원문 열어 봄, r.jina.ai 경유, 2026-10-13). **2026-10-27 약관판부터 계약 법인명도 SpaceX Super Intelligence LLC 로 바뀜** — 소비자 약관·X-Subscription 약관(둘 다 10-27 갱신)과 기업 약관이 "SpaceX Super Intelligence LLC (“SpaceXSI”)" 로 적고, 네바다 법인·오스틴 주소는 그대로. 가격표 아래도 "© 2026 SpaceX Super Intelligence LLC" — 원문 열어 봄, r.jina.ai 경유 (2026-10-31)
- **번들 구독(2026-10 신설)**: 소비자 약관에 "New Bundled Subscription Plans" 절이 생기고, Bundled Subscription Terms(2026-10-07)·X-Subscription Consumer Terms(2026-10-12)가 따로 있음. 판매·결제·환불은 **X Subscription Corp.** 가 맡고, 묶음 대상은 "Grok, Grokipedia, Grok Bot, Cursor, and other services", Cursor Top-Up 은 Anysphere 가 팜. 유료 구매는 18세 이상, "All payments for Paid Services are final and not refundable"(법이 요구할 때 제외). X-Subscription 약관은 Grok 소비자 약관과 달리 생성물 **명시적 양도**가 있음("SpaceXSI hereby assigns to you all of its right, title, and interest, if any, in and to Output"), 출처 표기 요구는 같음 — 둘 다 원문 열어 봄, r.jina.ai 경유. 번들 이름은 **The X Subscription**, 금액·구성은 위 요금 표(2026-10-25 x.ai 가격표·grok.com 구독 화면·도움말 `docs.x.ai/x-subscription/overview` 가 열림). 옮기지 않은 기존 SuperGrok 구독자는 "Your current plan, price, and features continue" 라 옛 구독이 이어짐 — 원문 열어 봄, r.jina.ai 경유. 소비자 약관의 번들 약관 링크가 `bundled-subscription-terms` 로 바뀜
- 이 절의 출처: [Terms of Service - Consumer](https://x.ai/legal/terms-of-service) — 공식(원문 열어 봄, r.jina.ai 경유, 2026-10-27 갱신) · [Bundled Subscription Terms](https://x.ai/legal/bundled-subscription-terms) · [X-Subscription Consumer Terms](https://x.ai/legal/x-subscription-terms-of-service)(2026-10-27 갱신, 2026-12-06 다시 열어 봄 — 갱신 없음) · [X Subscription Grok Addendum](https://x.ai/legal/x-subscription-grok-addendum) — 공식(원문 열어 봄, r.jina.ai 경유, 2026-10-27 갱신, 2026-11-06 다시 열어 봄) · [Terms of Service - Enterprise](https://x.ai/legal/terms-of-service-enterprise) — 공식(원문 열어 봄, 2026-10-27 갱신, 2026-12-12 spacexsi.com 으로 직접 열어 봄) · [Acceptable Use Policy](https://x.ai/legal/acceptable-use-policy) — 공식(원문 열어 봄, 2026-08-14 시행) · [Brand Guidelines](https://x.ai/legal/brand-guidelines) — 공식(원문 열어 봄, 2025-02-14) · [FAQ - Grok Website / Apps](https://docs.x.ai/grok/faq) — 공식(원문 열어 봄)

#### 요금과 등급별 권한
| 등급 | 월 요금 | 연 결제 시 | 할 수 있는 것 · 한도 |
|---|---|---|---|
| Free | $0 | – | 비교표(2026-12-12): 사용량 "Limited", Chat·이미지 생성·Grok Build Agent 가 **"Limited"**. 영상 생성·Grok API 접근·클라우드 에이전트·Grok Bot 은 없음. 카드: "Limited Chat requests", "Limited Grok Build agent requests", X 는 글쓰기·답글·팔로우만. Chat·Voice 무료 한도는 유료 주간 풀과 따로 차고 따로 재설정됨(FAQ). 정확한 횟수는 확인 못 함 — 공식 문서가 숫자를 적지 않음 (2026-12-12) |
| Plus | $8 (x.ai 가격표·grok.com 구독 화면·도움말 Pricing) | $80/년 (구독 화면 연 결제 토글·도움말 Pricing, 카드 표기 $7/월) | **The X Subscription 첫 등급(2026-10 신설)**. 카드: "Shared AI usage pool across all products", "Grok Chat, Voice, Imagine, and Build", "Grok API", "Cursor"(grok.com 구독 화면 — 2026-12-06 에도 Cursor 표기). 가격표 카드는 "Grok Chat", "Grok Build", "Grok API access". 비교표 사용량 "Basic", 영상 생성·클라우드 에이전트·Origin·Bugbot·Grok Bot 없음, X 광고 없는 스크롤은 "Some surfaces". X 혜택: 체크마크·광고 줄임·크리에이터 도구·Advanced Analytics(도움말 "a checkmark, creator tools, and fewer ads on X") |
| Premium | $30 (2026-12-06·2026-12-12 구독 화면에 행사 표시 없음 — 2026-11-30 에는 블랙프라이데이 "Pay for 1 month, get 1 free" 표시가 있었고 끝남, 2026-11-18 까지는 첫 달 50% 할인 $15 표시) | $300/년 (카드 표기 $25/월) | Plus 전부 + 사용량 **Plus 의 4배**, "Grok Bot", "Latest Grok models", "Faster Chat responses", "Make stunning AI images & videos", 이미지·영상 생성, X 쪽 카드 문구 "Fewer ads on most surfaces"·"Preferred @handle"·"Higher reply boost"(가격표, 2026-12-06 — 구독 화면은 아직 "Ad-free scrolling on most surfaces"), Grok Build(옛 Cursor) 클라우드 에이전트·자동화·Origin 코드 호스팅·Bugbot 코드 리뷰, Grok Build 의 타사 모델은 API 정가로 따로 냄("Third-party models in Grok Build are billed separately"). X 혜택은 **X Premium+ 혜택 전부**(도움말 "Premium, Super, and Ultra: full X Premium+ benefits") |
| Super | $100 (2026-11-24–2026-12-12 할인 표시 없음 — 블랙프라이데이 행사는 Premium 에만, 2026-11-18 까지 첫 달 $50 표시) | $1,000/년 (카드 표기 $84/월) | Premium 전부 + 사용량 **Plus 의 15배**, "Priority model access at peak times", "Faster responses & generations"(grok.com 구독 화면 카드 — 2026-11-24 부터 "Create 1080p videos" 줄이 빠짐). 가격표 카드는 "Higher usage limits", "Early access to new features", "Faster responses at peak times" 로 적음 — 2026-11-12 카드의 "Create 1080p, 15s videos" 줄이 빠짐(2026-12-06). 비교표 "Priority access at peak times" 는 Super·Ultra 에 체크 |
| Ultra | $200 (2026-11-24–2026-12-12 할인 표시 없음, 2026-11-18 까지 첫 달 $100 표시) | $2,000/년 (카드 표기 $167/월) | Super 전부 + 사용량 **Plus 의 50배**, "Most powerful Chat models", "Earliest access to all products & models", "Fastest responses & generations"(grok.com 구독 화면 카드. 가격표 카드는 "Highest usage limits", "Earliest access to new features", "Priority access at peak times", "A team of experts for the hardest questions"). 비교표의 "Earliest access to all products & models" 는 **개인 등급 중 Ultra 에만** 체크, Teams 는 "By seat tier", Enterprise 체크 — grok.com/pricing 비교표를 헤드리스로 펼쳐 읽음 (2026-12-06). Priority support 는 비교표에서 Enterprise 에만 체크(Teams 는 없음) |
| Teams | 좌석당 Premium $30 · Super $100 · Ultra $200 /월 (도움말 Pricing "Premium at **$30 per seat**, Super at **$100 per seat**, and Ultra at **$200 per seat**", 가격표 표기는 "$30+/user/month") | 확인 못 함 — 가격표 Teams 탭(grok.com/pricing 을 헤드리스로 그려 읽음)·도움말 Pricing 모두 "$30+/seat/month"·좌석 월 금액만 적고 팀 연 결제가를 안 적음 (2026-12-12) | 좌석마다 Premium·Super·Ultra 를 고르고 좌석 사용량은 같은 개인 등급과 같음, **Plus 는 팀에 없음**("Plus isn't available for teams", 도움말 Pricing). 좌석마다 주간 풀이 따로 있고 좌석끼리 풀을 나누지 않으며, 선불 잔액만 팀이 같이 씀(도움말 Usage limits). 초대할 때 Free 좌석도 고를 수 있음(도움말 team-plans). 비교표: 사용량 "Individual limits"(2026-12-06), 통합 결제·사용량 분석·팀 단위 개인정보 설정·맞춤 Chat 보존 기간·SAML/OIDC SSO·좌석 종류 섞기, 팀 마켓플레이스(규칙·스킬·플러그인)·공용 자격 증명을 쓰는 팀 봇. 좌석마다 X 혜택이 붙음. 팀은 Grok Build(옛 Cursor)의 타사 모델 요청에 **Grok Build Token Rate 100만 토큰당 $0.25** 를 API 정가 위에 더 냄 — 자기 API 키로 쓴 사용량에도 붙고, Grok·Composer 같은 포함 모델과 Cost mode, 캐시 읽기 단가가 모든 구간에서 $0.10 미만인 타사 모델은 면제, 개인 등급은 안 냄("Teams and Enterprise accounts on The X Subscription pay a Grok Build Token Rate of $0.25 per million tokens on eligible third-party model requests", 도움말 Grok Build token rate, 2026-12-06) |
| Enterprise | 견적 ("Contact Sales") | 견적 | 비교표: 사용량 "Pooled usage", Teams 전부 + 청구서/PO 결제·SCIM·세밀한 지출 통제·그룹 설정과 지출 한도·Grok Build 자동 실행·브라우저·네트워크 통제·저장소·모델·MCP 접근 통제·감사 로그와 서비스 계정·Grok Bot 접근·네트워크·감사 통제, **Priority support**. Grok Build Token Rate 도 냄(도움말, 2026-12-06). 가격표 아래: 맞춤 한도, 전용 인프라, SSO·SCIM, 전담 지원, 데이터 저장 위치 선택("Data residency"), 물량 할인("Volume pricing"). 청구서·송금 결제는 Enterprise 만(가격표 FAQ). 기업 약관의 기본 계약 기간은 1년 자동 갱신 |
| (옛) SuperGrok Lite · SuperGrok · SuperGrok Plus · SuperGrok Heavy · Business | $10 · $30 · $100 · $300 · $30/사용자 | $100 · $300 · $1,000 · $3,000 · $300 (/년) | **새로 가입할 수 없는 옛 요금제**(웹 기준). 2026-10-25 에 x.ai 가격표와 grok.com 구독 화면이 X Subscription 다섯 등급만 보여 주고, Business 페이지에서도 금액이 빠짐. 도움말: "New customers … start on The X Subscription", 기존 구독은 "Your current plan, price, and features continue unless you change or cancel". 다만 미국 App Store 앱 내 구입 목록에는 SuperGrok Lite $10.00 · SuperGrok $30.00·$300.00 · Plus $100.00 · Heavy $300.00 이 아직 올라 있음(2026-12-12) — 앱에서 새로 살 수 있는지는 확인 못 함, 로그인해 사 봐야 갈림 (2026-12-12). 옛 등급 기능(2026-10-13 확인): Lite 는 영상·Expert, SuperGrok 은 Grok Bot·720p 30초 영상, Plus 는 1080p·피크 우선, Heavy 는 Priority support·X Premium+ 포함, Business 는 기업 약관·No training |

- **주간 사용량 풀(2026-06 도입)**: 유료 등급은 Chat·Imagine·Voice·Build·API 를 따로 세지 않고 **한 주 단위 공용 풀**에서 씀. 원문: "Instead of separate daily limits for each product (like Chat, Imagine, Voice, or Build), you get one shared weekly usage pool". 풀이 차면 유료 기능이 멈추고 Free 의 Chat·Voice 한도만 남음. **Extra Usage Credits** 로 이어 쓸 수 있음 — 웹에서만 사고 최소 $5, 1년 뒤 만료, 정가라 포함 사용량보다 비쌈, Auto Top Up 가능(FAQ 원문 열어 봄). 가격표 FAQ(2026-11-06): "Every tier includes one pool of AI usage shared across Grok: Chat, Image & Video, Voice, Build, and Bot.", 매주 다시 참 — Cursor 가 Grok Build 로 이름을 바꾸면서 FAQ 에서 Cursor 가 빠짐(2026-12-06. 도움말 Usage limits 도 2026-12-12 에는 "across supported Grok and Grok Build surfaces" 로 바꿈). 등급별 풀 크기는 확인 못 함 — 가격표·FAQ·도움말 Pricing·Usage limits 모두 숫자 없이 Plus 대비 배수만 적음 (2026-12-12). **월 추가 사용량 상한(spending cap)**: 개인·셀프서브 팀이 한 달에 쓸 수 있는 유료 추가 사용량의 상한을 걸 수 있고(팀은 관리자가 고정액 또는 좌석당 금액으로 하나), 잔액이 남아도 상한에 닿으면 멈춤("Adding more money does not raise the monthly extra-usage cap"). 지출 알림은 사용을 멈추지 않음 — 도움말 Spending caps 원문 열어 봄 (2026-11-18). 가격표 FAQ 는 Premium 을 AI 를 처음 쓰는 사람, Super 를 에이전트를 매일 쓰는 사람, Ultra 를 파워 유저, Plus 를 AI 를 조금 쓰는 소셜 크리에이터에게 권함("What is the right plan for me?", 2026-11-12)
- **등급 이름(2026-10-25)**: x.ai 가격표의 머리는 "One subscription. Access to everything." 이고 탭이 Individual · Teams · API 임. 비교표 열은 Free · Plus · Premium · Super · Ultra · Teams · Enterprise 이고, 2026-12-06 에는 Grok · Grok Build · Grok Bot · 추가 혜택 · X 묶음으로 가름(X Money 이자 6.00%·캐시백 3% 줄까지 있음 — Free 는 둘 다, Plus 는 이자만 "with Direct Deposit" 조건, 2026-12-12, 옛 Cursor 묶음이 Grok Build 묶음이 됨). x.ai/pricing 은 grok.com/pricing 으로 넘어감. grok.com 구독 화면(`grok.com/supergrok`, 옛 Business 주소 `grok.com/plans/business` 도 같은 화면으로 감)은 Plus·Premium·Super·Ultra 넷과 월·연 토글만 보여 주고 Business 탭이 없어졌음 — 헤드리스 브라우저로 그린 본문을 읽었음(미국 IP). 지역마다 금액이 다른지는 확인 못 함. 가격표 아래 문구: 세금 별도("Prices shown do not include applicable taxes or fees (e.g. VAT)"), "Prices subject to change". 2026-12-06 가격표는 Cursor 를 한 번도 안 적고 Premium–Ultra 카드 아래에 "Third-party models in Grok Build are billed separately" 를 적음. grok.com 구독 화면 아래는 아직 "3rd party models in Cursor are not included"
- **The X Subscription(2026-10 신설)**: Grok·Cursor(2026-11-30 부터 Grok Build)·X 를 한 구독으로 묶고 Grok 과 Cursor 가 같은 주간 포함 사용량 풀을 씀. 판매자는 **X Subscription Corp.**(번들 약관). 기존 SuperGrok·Cursor·X Premium 구독자는 옮기는 것이 선택이고, 옮기면 고른 옛 구독이 결제 때 취소되며 남은 기간만큼 자동 일할 환불됨 — 옮긴 뒤 되돌릴 수 없음("The switch is permanent"). App Store 로 산 Cursor 는 직접 취소해야 함. App Store 로 산 Grok·Grok Bot·X Premium 은 SpaceXSI 가 취소하고 Apple 에 남은 기간 환불을 요청함(환불 결정은 Apple), Google Play 로 산 것은 전환 뒤 Google Play 에서 직접 취소해야 함(도움말 Grok Bot·X Premium·Google Play subscriptions, 2026-11-18). Enterprise 는 Cursor Enterprise 고객 일부만 옮길 수 있음 — 도움말 원문 열어 봄, r.jina.ai 경유. 가격표 FAQ: "Subscriptions are only sold directly through X Subscription Corp. We do not authorize any resellers or third-party sellers." — 다른 곳에서 산 구독은 정지될 수 있다고 함(2026-11-12, 원문 열어 봄, r.jina.ai 경유). 웹 결제 수단은 카드·Apple Pay·Google Pay·Link·Alipay(나라마다 다름)이고, 기존 Cursor·SuperGrok·X Premium 구독자의 전환은 웹에서만 됨("Switching in the mobile apps isn't available yet", 도움말 Payment methods, 2026-11-12)
- **추천 체험(2026-11 약관)**: Premium·Super·Ultra 개인 구독자(미국 거주·웹 카드 결제·결제 7일 뒤)가 추천 링크를 주면, 유료 이력이 12개월 없는 새 사용자(한국 포함 16개 나라, 18세 이상)가 **Premium 2주 무료 체험**을 받음 — 카드가 필요하고 안 끊으면 자동 결제됨. 추천한 쪽은 친구가 유료로 바뀔 때마다 사용량 리셋 1회(최대 10회, 6개월 유효). Plus·팀·앱 결제는 빠짐 — docs `x-subscription/referral-program` 원문 열어 봄 · Referral Program Terms(2026-11-04) 원문 열어 봄, r.jina.ai 경유 (2026-12-12)
- **세금·앱 결제**: 약관 "We will charge tax or other applicable fees when required". 미국 App Store 의 앱 내 구입은 2026-11-30 에도 SuperGrok Lite $10.00 · SuperGrok $30.00 · SuperGrok $300.00(이름이 같아 기간은 안 적힘, 연 결제로 보임) · SuperGrok Plus $100.00 · SuperGrok Heavy $300.00 으로 옛 요금제 그대로이고, X Subscription 등급(Plus·Premium·Super·Ultra)은 목록에 없음. 같은 쪽에 걸려 있던 앱 이벤트 "The X Subscription"(2026-10-20 – 2026-11-20)은 기간이 끝나 2026-11-24–2026-12-12 원본 HTML 에 "X Subscription" 문구가 0건임 — 앱 안에서 새로 살 수 있는지는 확인 못 함, 로그인해 사 봐야 갈림 (2026-12-12). Extra Usage Credits 도 $5·$20·$50·$100 으로 앱 내 구입에 올라 있음(FAQ 는 웹에서 산다고만 적음) — 원본 HTML 열어 봄. 환불은 웹·Google Play 결제는 xAI, App Store 결제는 Apple 이 처리함(FAQ)
- **X Premium 경로**: X 앱 안의 Grok 은 X 구독(Premium·Premium+)으로 한도가 늘고, **X 약관**을 따름(소비자 약관 8절). X 계정을 grok.com 계정에 연결하면 "xAI will be able to retrieve your X subscription status and grant relevant benefits"(FAQ 원문). X Premium 환불은 X 가 처리함. 미국 웹가는 Basic $3/월 · $32/년, **Premium $8/월 · $84/년**, **Premium+ $40/월 · $395/년**이고 Premium+ 는 "SuperGrok access, Grok Bot" 을 포함함(help.x.com, 원문 열어 봄, r.jina.ai 경유 — 다른 공식 경로와는 못 겹쳐 봄, 2026-10-13). 2026-10-25·2026-11-06·2026-11-18·2026-11-24·2026-12-12 의 help.x.com X Premium 쪽은 "starting at $3/month or $32/year" 만 적고 등급별 금액은 다른 쪽으로 넘겨서 Premium·Premium+ 금액은 다시 못 봄. 옛 SuperGrok Heavy 에는 X Premium+ 가 딸려 왔음. X Subscription 에서는 Plus 가 체크마크·광고 줄임 정도, **Premium 이상이 X Premium+ 혜택 전부**이고, X Premium+ 를 쓰던 사람은 Premium 이상을 골라야 그 혜택이 남음(docs `x-subscription/x-premium` 원문 열어 봄, r.jina.ai 경유). 개인 X 계정만 연결됨. **X 의 Premium Business 계정과 그 affiliate 계정은 X Subscription Premium 을 추가 요금 없이 받음**("can claim The X Subscription on the Premium plan at no extra charge", Premium Hub 에서 신청 — 같은 도움말 2026-11-03 갱신판, 원문 열어 봄, 2026-11-06)
- **Grok Bot 은 Cursor 요금제로도 씀**: "On a legacy Cursor plan, Grok Bot is included with every paid individual plan and with Cursor Teams, and you can link an individual SuperGrok, SuperGrok Plus, SuperGrok Heavy, or X Premium+ subscription." — **X Premium+ 도 연결됨**, "SuperGrok Lite and Grok Enterprise cannot link". X Subscription 에서는 Premium·Super·Ultra(개인·팀 좌석)에 들고 "Plus and Free don't include it"(Grok Bot FAQ 원문 열어 봄, r.jina.ai 경유, 2026-11-24). 둘 다 있으면 사용량이 더 많은 쪽을 씀
- 가격표 비교표와 grok.com 원본의 설정값이 어긋나는 곳(2026-10-05 기준 — 2026-10-25 새 비교표는 Free 의 Grok Build 를 "Limited" 로 적음): 옛 비교표는 Grok Build 를 Free 포함 모든 등급에 체크했는데, grok.com 원본 HTML 의 설정값에 `grok_build_access_gate_web … "SuperGrok Heavy subscription required"` 가 있음. 웹판 Build 만 Heavy 로 막은 것인지는 확인 못 함 — 로그인해 봐야 갈림, 설정값은 그대로임 (2026-10-05). 가격표 쪽을 적었음

**API 단가 (USD, 1M 토큰당, 공식 가격 문서 원문 열어 봄)** — 프롬프트가 200k 토큰을 넘으면 그 요청 전체가 높은 단가로 매겨짐

| 모델 | 컨텍스트 | 입력 | 캐시 입력 | 출력 |
|---|---|---|---|---|
| grok-4.7 (2026-09 출시, 최신 권장) | 500k | $2.00 (200k 이상 $4.00) | $0.50 ($1.00) | $6.00 ($12.00) |
| grok-4.6 | 500k | $2.00 ($4.00) | $0.50 ($1.00) | $6.00 ($12.00) |
| grok-4.5 | 500k | $2.00 ($4.00) | $0.30 ($0.60) | $6.00 ($12.00) |
| grok-4.3 | 1M | $1.25 ($2.50) | $0.20 ($0.40) | $2.50 ($5.00) |
| grok-4.20-0309-reasoning · non-reasoning · multi-agent | 1M | $1.25 ($2.50) | $0.20 ($0.40) | $2.50 ($5.00) |

- grok-build-0.1 은 2026-11-19 에 단종돼 API 에서 더는 안 나오고(릴리스 노트), 2026-11-30 가격 문서에서도 빠짐(옛 단가 입력 $1.00 · 캐시 $0.20 · 출력 $2.00, 컨텍스트 500k)
- 이미지(출력, 해상도·품질별): grok-imagine-image $0.02/장(1K·2K) · grok-imagine-image-2.0 $0.04–$0.08/장(Low 1K $0.04 · 1.5K $0.05 · 2K $0.06, Medium 1K $0.06 · 1.5K $0.07 · 2K $0.08 — 2026-11-30 가격 문서). grok-imagine-image-quality 는 2026-11-02 에 은퇴해 가격 표에서 빠졌고, 그 이름(과 grok-imagine-image-pro)으로 온 요청은 grok-imagine-image-2.0 의 low 품질로 더 싸게 처리됨(릴리스 노트 2026-11-02). 입력 이미지는 $0.002–$0.01/장. 영상(초당, 해상도별): grok-imagine-video 480p $0.05 · 720p $0.07 · grok-imagine-video-1.5-lite 480p $0.02 · 720p $0.03 · 1080p $0.14 · grok-imagine-video-1.5 480p $0.08 · 720p $0.14 · 1080p $0.25. 지난 확인의 한 값은 각 모델 최저 칸과 같음 — 값이 바뀐 것인지 표가 세분된 것인지는 확인 못 함, 릴리스 노트에 공지 없음 (2026-10-13). 파일 저장 $0.025/GiB/일 · Collection 저장 $0.10/GiB/일 · 다운로드 $0.20/GiB. 음성: Speech to Speech $0.08/분($4.80/시간) + 텍스트 입력 $0.004(2026-10-14 나온 grok-voice-3.0 도 같은 값, `grok-voice-latest` 가 3.0 을 가리키고 2.0 은 Deprecated — 릴리스 노트), Speech to Text $0.10/시간(REST)·$0.20/시간(스트리밍), Text to Speech $15.00/1M자
- 서버 도구 호출: Web Search $5/1k 호출, **X Search $5/1k 게시물 · $10/1k 프로필**(호출이 아니라 가져온 항목 수로 매김), Code Execution $5/1k, 첨부 검색 $5/1k, Collections Search $2.50/1k, 원격 MCP 도구는 호출료 없이 토큰만
- 할인·할증: Batch API 20% 할인(grok-4.7·4.6·4.5·4.3·4.20 계열 — 2026-10-25 가격 문서, 2026-10-13 에는 4.5 이상이 할인 없음이었음. 이미지·영상은 배치여도 정가), Priority Processing 2배, 미국 리전 엔드포인트(`us.api.x.ai`) 1.1배 — 지금은 grok-4.7·grok-4.6 만 됨(grok-4.7 이 $2.20 / $0.55 / $6.60, 200k 이상 $4.40 / $1.10 / $13.20, 2026-11-12 가격 문서). Grok 4.7 Fast 는 공개 API 에 없고 Cursor·Grok Build 에서만 씀 — 표준 단가의 2배(200k 미만 입력 $4.00 · 캐시 $1.00 · 출력 $12.00), 긴 컨텍스트는 1.5배($6.00 · $1.50 · $18.00). Grok Build 무료 등급에는 없음. 이용 지침 위반 요청은 생성 전 차단돼도 건당 $0.05
- API 크레딧은 환불 안 됨(FAQ). 가입 시 무료 API 크레딧이 있는지는 확인 못 함 — 공식 문서에서 문구를 못 찾음, docs 목록(`docs.x.ai/llms.txt`)에도 그런 문서가 없음 (2026-11-30)

#### 클로드로는 못 하는 것
- **X(옛 트위터) 게시물을 1차 데이터로 실시간 검색**: 클로드의 웹 검색은 검색 엔진에 잡힌 웹 페이지를 보는 것이고, Grok 은 X 게시물·프로필·스레드를 X 쪽 데이터로 직접 뒤짐. 공식 원문: "The X Search tool enables Grok to perform keyword search, semantic search, user search, and thread fetch on X". 특정 계정만 보거나 빼기(`allowed_x_handles`·`excluded_x_handles`, 각각 최대 20개), 날짜 범위(`from_date`·`to_date`), 게시물 안 이미지·**영상 분석**(`enable_video_understanding`)을 켤 수 있음. 앱의 등급별 X·웹 검색 한도는 2026-10-25 새 비교표에 줄이 없어 확인 못 함(옛 비교표는 Free 를 "Limited" 로 적었음), API 에서는 가져온 게시물 1k 개당 $5 임
- **X 앱 안에서 부르는 AI(Grok on X)**: X 게시물 흐름 안에서 바로 Grok 을 부름. X 약관을 따르는 별도 서비스임(소비자 약관 8절). 클로드는 X 안에 들어가 있지 않음
- **이미지 생성·편집(Grok Imagine)**: 대화 안에서 글·참고 사진으로 이미지를 만들고 고침, 한 요청에 최대 10장, 여러 장 참고 편집(최대 5장). Free 는 이미지 생성이 "Limited" 임(2026-10-25 비교표). 랜딩 문구는 "Up to 2K resolution" — 자사 홍보. 클로드는 이미지를 만들지 못하고 SVG·HTML 도표만 그림
- **영상 생성(Grok Imagine)**: 글→영상, 이미지→영상, 참고→영상, 영상 편집·연장. API 는 최대 15초(참고→영상은 grok-imagine-video 에서 10초, 편집한 영상은 원본 길이로 8.7초 상한), 앱은 옛 SuperGrok 구독 화면에 "HD 720p, 30-second video" 로 적혔음(새 구독 화면은 길이·해상도를 안 적고 — 2026-11-24 에는 Super 카드의 "Create 1080p videos" 도 빠짐 — 2026-11-24 까지 가격표 카드가 Super 를 "Create 1080p, 15s videos" 로 적었으나 2026-12-06 가격표 카드에서 그 줄이 빠짐), **기본으로 소리(오디오 트랙)가 붙음**("Generated videos include an audio track by default"), 프리셋 목소리를 넣을 수 있음. 앱에서는 Premium 부터(2026-12-06 가격표 비교표). 1080p 를 어느 등급부터 주는지는 확인 못 함 — 2026-12-12 가격표·구독 화면 모두 해상도를 안 적음(2026-10-25 에는 Super 부터, 옛 요금제는 Lite 부터·1080p 는 SuperGrok Plus 부터). 클로드는 영상을 만들지 못함
- **음성 파일 생성·목소리 복제(API)**: Text to Speech 로 웃음·속삭임 같은 태그가 든 음성을 MP3 등으로 뽑고, 120초 이하 참고 음성으로 **맞춤 목소리(Custom Voices)** 를 만들어 TTS·실시간 음성에 씀. 전화(SIP) 연결 음성 에이전트도 문서에 있음. 클로드는 음성 모드로 대화는 하지만 오디오 파일을 만들지는 못함(기준선에서도 소리 생성은 확인 못 함)
- **Companions**: 캐릭터와 음성으로 대화하는 기능, **iOS 앱에만** 있다고 FAQ 가 적었었음("Companions are available on the iOS app only"). 지금도 있는지·iOS 한정인지는 확인 못 함 — 2026-11-03 갱신 FAQ 에서 그 문항이 빠졌고 docs·App Store 설명에도 Companions 문구가 없음(x.ai/grok 도 2026-11-24 에 다시 봄). grok.com 원본 HTML 설정값의 `companion_mobile_app_link` 는 iOS 링크 하나만 가짐 — 간접 증거라 단정 못 함. 2026-11-24 에도 FAQ·x.ai/grok·미국 App Store 원본 HTML 에 Companions 문구가 0건, 2026-11-30·2026-12-06·2026-12-12 에도 FAQ·App Store 원본 HTML·docs 목록(`docs.grok.com/llms.txt`) 0건 (2026-12-12)
- 음성 대화·웹 검색·딥 리서치류·파일 분석·코딩 에이전트(Grok Build)·상시 에이전트(Grok Bot)·커넥터는 클로드에도 해당 기능(음성 모드·웹 검색·Research·Claude Code·Cowork·커넥터)이 있어 이 칸에서 뺐음. 여러 에이전트가 한 답을 나눠 푸는 Multi-agent·Heavy 모드도 클로드의 Research 와 겹쳐 뺐음 — 성능 차이는 자사 홍보만 있음

#### 라이선스
**서비스 자체**
- Grok(grok.com·앱·Grok on X)·API·Grok Bot 은 독점 서비스임. 소비자 약관: "We and our affiliates own all rights, title, and interest in and to the Service." AUP 가 모델·시스템의 복제·재판매·증류·역공학을 막음

**클로드에 붙일 때 쓰는 부품**
- **공식 Docs MCP 서버** (`https://docs.x.ai/api/mcp`, Streamable HTTP, 인증 없음): SpaceXAI 가 호스팅하는 서비스라 코드 라이선스가 없음. **xAI 문서를 찾아 주는 것뿐이고 Grok 모델을 부르지 않음**(docs 원문: "gives AI assistants and agents direct access to the SpaceXAI documentation")
- **공식 SDK**: `xai-sdk`(Python) Apache-2.0 — PyPI 메타데이터와 GitHub `xai-org/xai-sdk-python` 의 LICENSE 원문 둘 다 확인. TypeScript 판 `@xai-official/sdk`(GitHub `xai-org/xai-sdk-ts`, 0.2.14, 2026-12-10 게시)도 Apache-2.0 — npm 메타데이터와 LICENSE 원문 확인 (2026-12-12, Python 판은 1.21.0). Vercel AI SDK 의 `@ai-sdk/xai` 도 Apache-2.0(npm 메타데이터, Vercel 제작이라 xAI 공식 아님). API 는 OpenAI 호환이라 OpenAI SDK 로도 부름
- **Grok Build CLI** (`grok`, npm `@xai-official/grok` 1.0.106, 2026-12-06 게시): **소스가 공개된 Apache-2.0 오픈소스임** — GitHub `xai-org/grok-build`(2026-07-14 생성)가 "the Rust source for the `grok` CLI/TUI and its agent runtime" 을 싣고, "synced periodically from the SpaceXAI monorepo" 라 개발은 사내에서 하고 주기적으로 옮겨 옴. README "First-party code in this repository is licensed under the Apache License, Version 2.0", 서드파티·벤더 코드는 원래 라이선스이고 LICENSE 파일도 있음 — 원문 열어 봄 (2026-11-12). npm 설치 래퍼는 `"license": "Apache-2.0"` 이지만 패키지 안에 LICENSE 파일과 repository 필드가 없고, 실행 파일은 플랫폼별 하위 패키지(`@xai-official/grok-linux-x64` 등)로 따로 받음
- **공식 Claude Code 플러그인** (`xai-org/grok-build-plugin-cc`, 0.2.1, 2026-07-10 생성): Apache-2.0 — README·LICENSE 원문 열어 봄. 마켓 정의의 owner·author 가 "xAI". 플러그인 코드는 Node 표준 라이브러리만 쓰고 실제 일은 위 Grok Build CLI 가 함. docs.x.ai 에는 소개 문서가 없음 (2026-11-12)
- **커뮤니티 MCP 서버**(xAI 와 무관, `XAI_API_KEY` API 키 인증): LICENSE 원문을 직접 연 넷은 모두 **MIT** — `merterbak/Grok-MCP`, `libraz/grok-mcp`, `guzus/grok-mcp`(X 검색 전용), `wynandw87/claude-code-grok-mcp`. 이 서버들은 xAI API 키로 부르므로 콘솔의 API 단가로 과금됨. 한편 FAQ 는 SuperGrok 주간 풀의 사용처에 "API" 를 넣고 있어("A percentage breakdown by product (API, Build, Chat, Imagine, Voice)") 구독 풀로 API 를 쓰는 길이 있는 듯 보였음. **X Subscription 가격표 FAQ 는 이를 부정함** — "Paid plans include Grok API access. API usage is billed separately at standard model rates and doesn’t draw from your plan’s usage pool."(2026-11-06, 원문 열어 봄, r.jina.ai 경유). 유료 등급의 "Grok API access" 는 접근권이고 사용량은 API 단가로 따로 냄. 그 FAQ 문구는 옛 SuperGrok 풀 설명이라 가격표 쪽을 적음

**오픈 웨이트 모델**
- **Grok-1** (314B 파라미터, 전문가 8개 MoE — README 원문. 공개 시기는 README 에 없음. Hugging Face 저장소는 2024-03-17 에 만들어짐(HF API)): 코드와 가중치 모두 **Apache-2.0**. README 원문: "The code and associated Grok-1 weights in this release are licensed under the Apache 2.0 license."(원문 열어 봄)
- **Grok-2**(xAI 는 Grok 2.5 라고 부름, 2025-08-24 Hugging Face 공개 — 공개일은 기사(검색 요약)만 있고, Hugging Face 저장소는 2025-08-22 에 만들어짐(HF API)): **오픈소스 라이선스가 아니라 자체 커뮤니티 라이선스**. 지금 소비자 약관은 이것을 "SpaceXAI Community License Agreement (https://huggingface.co/xai-org/grok-2/blob/main/LICENSE)" 로 부름(원문 열어 봄). LICENSE 원문 제목은 "xAI Community License Agreement", "Last Updated: November 4, 2025" 임. 비상업·연구 이용을 허락하고, **상업적 이용은 xAI AUP 의 가드레일을 지키는 조건으로 허락함**("For commercial use solely if you and your affiliates abide by all of the guardrails provided in xAI's Acceptable Use Policy"). 가중치·파생물·출력물로 기반·대형 언어·범용 AI 모델을 학습·개선하지 못함(xAI 자료의 미세조정은 예외). 배포하면 라이선스 사본과 고지문을 넣고 "Powered by xAI" 를 눈에 띄게 적어야 함. 출력물에는 제한을 안 둠. 예전 검색 요약의 "연 매출 $1M 넘는 회사는 따로 계약" 조항은 지금 원문에 없음 — 원문 열어 봄
- **Grok 3 오픈 웨이트**: 아직 없음 — Hugging Face 의 xai-org 계정 모델 목록(API)이 grok-1·grok-2 둘뿐임(2026-12-12 다시 확인). 2025-08 에 "약 6개월 뒤" 공개하겠다 했고 2026-02-10 기사가 공개를 다시 확인했다고 함(검색 요약)

#### 출처
x.ai 는 Cloudflare 봇 차단(403)이 걸려 있어 헤드리스 브라우저로 원문을 열었음. grok.com/plans 는 브라우저에서도 빈 화면이라 원본 HTML 의 설정값만 봤음. help.x.com·cursor.com 과 제3자 글은 조사 환경에서 열리지 않아 검색 요약으로만 봤음(2026-10-05 에는 x.com 약관·apps.apple.com·huggingface.co 가 열려 원문을 봤고, help.x.com 은 여전히 봇 차단) — 그래서 제3자 글 날짜를 하나도 확인하지 못했음.
- [Cursor is now Grok Build](https://grok.com/news/cursor-is-now-grok-build) — 공식 (원문 열어 봄, 2026-12-06. 2026-11-30 공지)
- [SpaceXSI - Pricing](https://x.ai/pricing) — 공식 (2026-12-06 에 grok.com/pricing 으로 넘어가 원본 HTML 을 직접 받고 비교표 38줄·팀 54줄을 헤드리스로 펼쳐 읽음. 그 전은 원문 열어 봄, r.jina.ai 경유, 2026-11-30. 비교표 체크는 2026-10-25 에 r.jina.ai 의 전체 페이지 스크린숏으로 읽음. 금액은 grok.com 구독 화면·도움말 Pricing 과 겹쳐 봄)
- [Pricing (The X Subscription)](https://docs.x.ai/x-subscription/pricing) · [Usage limits](https://docs.x.ai/x-subscription/usage-limits) — 공식 (원문 열어 봄, 2026-12-12 docs.grok.com 의 .md 판을 직접 열어 봄. 개인 등급 월·연 금액과 팀 좌석 금액) · [Grok Build Token Rate](https://docs.grok.com/x-subscription/cursor-token-rate) — 공식(원문 열어 봄, 2026-12-06, 옛 이름 Cursor Token Rate) · [Spending caps](https://docs.x.ai/x-subscription/spending-caps) · [Grok Bot on The X Subscription](https://docs.x.ai/x-subscription/grok-bot) · [Google Play subscriptions](https://docs.x.ai/x-subscription/google-play) — 공식 (원문 열어 봄, r.jina.ai 경유, 2026-11-24)
- [SpaceXSI for Business](https://x.ai/grok/business) — 공식 (원문 열어 봄, r.jina.ai 경유. 2026-10-25 에는 금액이 없음)
- [What is The X Subscription?](https://docs.x.ai/x-subscription/overview) · [X Premium customers](https://docs.x.ai/x-subscription/x-premium) · [Team plans](https://docs.x.ai/x-subscription/team-plans) · [Invoices & Refunds](https://docs.x.ai/x-subscription/invoices-and-refunds) — 공식 (원문 열어 봄, r.jina.ai 경유, 2026-10-25 · 앞의 셋은 2026-10-31 다시 열어 봄)
- [Grok](https://x.ai/grok) — 자사 홍보 (원문 열어 봄)
- [Terms of Service - Consumer](https://x.ai/legal/terms-of-service) — 공식 (원문 열어 봄, r.jina.ai 경유, 2026-10-27 갱신, 2026-12-06 다시 열어 봄 — 갱신 없음)
- [Terms of Service - Enterprise](https://x.ai/legal/terms-of-service-enterprise) — 공식 (원문 열어 봄, 2026-10-27 갱신, 2026-12-12 spacexsi.com 으로 직접 열어 봄)
- [Acceptable Use Policy](https://x.ai/legal/acceptable-use-policy) — 공식 (원문 열어 봄, 2026-08-14 시행)
- [Brand Guidelines](https://x.ai/legal/brand-guidelines) — 공식 (원문 열어 봄, 2025-02-14)
- [Welcome to Grok](https://docs.x.ai/grok/overview) — 공식 (원문 열어 봄)
- [FAQ - Grok Website / Apps](https://docs.x.ai/grok/faq) — 공식 (원문 열어 봄, 2026-11-30 r.jina.ai 경유로 다시 열어 봄)
- [License & User Management](https://docs.x.ai/grok/management) — 공식 (원문 열어 봄)
- [Grok Bot](https://docs.x.ai/grok-bot/overview) · [Grok Bot FAQ](https://docs.x.ai/grok-bot/faq) — 공식 (원문 열어 봄, r.jina.ai 경유, FAQ 는 2026-11-30 다시 열어 봄)
- [Pricing | xAI Docs](https://docs.x.ai/developers/pricing) — 공식 (원문 열어 봄, 2026-12-12 docs.grok.com 으로 직접 다시 열어 봄)
- [Models | xAI Docs](https://docs.x.ai/developers/models) — 공식 (원문 열어 봄)
- [Release Notes | xAI Docs](https://docs.x.ai/developers/release-notes) — 공식 (원문 열어 봄, 2026-12-12 docs.grok.com 의 .md 판을 직접 열어 봄. grok-build-0.1 단종 11-19 뒤 새 항목 없음)
- [Grok Build Get Started](https://docs.x.ai/build/overview) · [Grok Build Enterprise](https://docs.x.ai/build/enterprise) — 공식 (원문 열어 봄, 2026-11-30. 인증 방법만 적고 과금은 안 적음)
- [Grok 4.7 | xAI Docs](https://docs.x.ai/developers/grok-4-7) — 공식 (원문 열어 봄)
- [X Search | xAI Docs](https://docs.x.ai/developers/tools/x-search) — 공식 (원문 열어 봄)
- [Imagine](https://docs.x.ai/developers/model-capabilities/imagine) · [Video Generation](https://docs.x.ai/developers/model-capabilities/video/generation) — 공식 (원문 열어 봄)
- [Voice | xAI Docs](https://docs.x.ai/developers/model-capabilities/audio/voice) — 공식 (원문 열어 봄)
- [Docs MCP Server](https://docs.x.ai/developers/docs-mcp) — 공식 (원문 열어 봄)
- [grok.com/plans 원본 HTML](https://grok.com/plans) — 공식 (원문 열어 봄, 요금은 스크립트로 그려져 없음. 설정값만 봄)
- [SuperGrok 구독 화면](https://grok.com/supergrok) — 공식 (헤드리스 스크린숏 — 헤드리스 브라우저로 그린 본문에서 X Subscription 네 등급의 월·연 금액을 읽음, 미국 IP, 2026-11-06 · 2026-11-12 · 2026-11-18 에 Plus·Premium·Super 첫 달 금액 다시 봄. 2026-11-24 에는 넓은 창으로 월·연 토글 둘 다 그려 읽음 — 첫 달 할인 표시 없음. 2026-11-30 에 같은 방법으로 다시 그려 읽음 — Premium 월 결제에 블랙프라이데이 행사 표시)
- [Grok App | App Store](https://apps.apple.com/us/app/grok/id6670324846) — 공식 (원본 HTML 의 앱 내 구입 목록 열어 봄, 미국 스토어, 2026-12-12)
- [X Terms of Service](https://x.com/en/tos) — 공식 (원문 열어 봄, 2026-10-09 시행, 2026-10-31 다시 열어 봄)
- [xai-org/grok-1 README·LICENSE](https://github.com/xai-org/grok-1) — 공식 (원문 열어 봄)
- [xai-org/xai-sdk-python LICENSE](https://github.com/xai-org/xai-sdk-python) — 공식 (원문 열어 봄)
- [xai-sdk | PyPI](https://pypi.org/project/xai-sdk/) — 공식 (원문 열어 봄)
- [@xai-official/grok | npm](https://www.npmjs.com/package/@xai-official/grok) — 공식 (패키지를 받아 package.json 열어 봄)
- [xai-org/grok-build README·LICENSE](https://github.com/xai-org/grok-build) — 공식 (원문 열어 봄, 2026-11-12)
- [xai-org/grok-build-plugin-cc README·LICENSE](https://github.com/xai-org/grok-build-plugin-cc) — 공식 (원문 열어 봄, 2026-11-18. Claude Code 플러그인)
- [xai-org/xai-sdk-ts LICENSE · package.json](https://github.com/xai-org/xai-sdk-ts) — 공식 (원문 열어 봄, 2026-11-12)
- [Which payment methods can I use?](https://docs.x.ai/x-subscription/payment-methods) — 공식 (원문 열어 봄, 2026-11-12)
- [@ai-sdk/xai | npm](https://www.npmjs.com/package/@ai-sdk/xai) — 제3자 (레지스트리 메타데이터 열어 봄)
- [merterbak/Grok-MCP](https://github.com/merterbak/Grok-MCP) · [libraz/grok-mcp](https://github.com/libraz/grok-mcp) · [guzus/grok-mcp](https://github.com/guzus/grok-mcp) · [wynandw87/claude-code-grok-mcp](https://github.com/wynandw87/claude-code-grok-mcp) — 제3자 (LICENSE 원문 열어 봄)
- [xai-org/grok-2 LICENSE · Hugging Face](https://huggingface.co/xai-org/grok-2/blob/main/LICENSE) — 공식 (원문 열어 봄, 2025-11-04 갱신) · [xai-org 모델 목록](https://huggingface.co/xai-org) — 공식 (HF API 로 열어 봄)
- [Premium on X: "SuperGrok Heavy now includes X Premium+ …"](https://x.com/premium/status/2077820074015293774) — 공식 (검색 요약, 원문 차단)
- [Grok on X: "SuperGrok Lite is xAI's new $10/month entry tier …"](https://x.com/grok/status/2036955441565979113) — 공식 (검색 요약, 원문 차단)
- [xAI added a $100/month "SuperGrok Plus" tier | Enterprise DNA](https://enterprisedna.co/resources/ai-pulse/ai-pulse-2026-08-02-xai-added-a-100-month-supergrok-plus-tier/) — 제3자 (검색 요약, 주소의 날짜 2026-08-02)
- [SuperGrok price in 2026 | Techraisal](https://www.techraisal.com/blog/supergrok-price-in-2026/) — 제3자 (검색 요약, 원문 차단·날짜 확인 못 함)
- [Grok Pricing 2026: Plans, SuperGrok $10 to $300, API Costs | AI Toolbox](https://www.ai-toolbox.co/grok-models/grok-pricing-plans-api-2026) — 제3자 (검색 요약, 날짜 확인 못 함)
- [SuperGrok in 2026: $30 plan, SuperGrok Plus $100 … | DataStudios](https://www.datastudios.org/post/grok-supergrok-paid-features-grok-4-5-access-higher-weekly-limits-multi-agent-reasoning-media-g) — 제3자 (검색 요약, 날짜 확인 못 함)
- [Grok Pricing 2026: SuperGrok, X Premium+ & API Costs Explained | DIYAI](https://diyai.io/ai-tools/text-generation/grok-pricing/) — 제3자 (검색 요약, 날짜 확인 못 함, X Premium·Premium+ 금액 출처)
- [SuperGrok Pricing: The Heavy Price x.ai's Pricing Page Leaves Out](https://justinmckelvey.com/blog/supergrok-pricing) — 제3자 (검색 요약, 가격표에 Heavy 금액이 없다는 관찰과 맞음)
- [Elon Musk says xAI has open sourced Grok 2.5 | TechCrunch](https://techcrunch.com/2025/08/24/elon-musk-says-xai-has-open-sourced-grok-2-5/) — 제3자 (검색 요약, 2025-08-24)
- [Musk Confirms: XAI To Open-source Grok 3 | Dataconomy](https://dataconomy.com/2026/02/10/musk-confirms-xai-to-open-source-grok-3/) — 제3자 (검색 요약, 2026-02-10)

### Perplexity
[<kbd>↑ 목차</kbd>](#목차) [<kbd>☰ 한눈에 보기</kbd>](#한눈에-보기) [<kbd>← Grok</kbd>](#grok) [<kbd>NotebookLM →</kbd>](#notebooklm-2026-07-16-부터-gemini-notebook)

- **역할**: 조사
- **한 줄**: 질문마다 웹을 검색해 출처 번호가 달린 답을 내는 검색형 AI 서비스. 웹·앱·Comet 브라우저로 쓰고, 개발자용으로 Agent API·Search API·Embeddings API·Orchestrator API·Decisions API·Monitor API·Context API 를 팜(Sonar Chat Completions 는 2026-09-27 지원 종료)
- **클로드와 잇는 법**: 공식 MCP 서버 — 원격 `https://api.perplexity.ai/mcp`(Streamable HTTP) 또는 로컬 npm `@perplexity-ai/mcp-server`(v1.5.0, 저장소 `perplexityai/modelcontextprotocol`). 인증은 API 키(`Authorization: Bearer` 헤더 또는 `PERPLEXITY_API_KEY`) 또는 원격 서버의 OAuth 로그인(OAuth 2.1 + PKCE). claude.ai 에는 공식 디렉터리 커넥터가 아니라 "사용자 지정 커넥터"로 URL 을 넣어 붙임(공식 MCP 문서, 원문 열어 봄. `claude.com/connectors/perplexity` 는 2026-12-13 에도 404). Anthropic API 에서는 Messages API 의 MCP 커넥터(`mcp_servers` 에 원격 주소, `authorization_token` 에 Perplexity API 키)로 붙이고, 도구 호출은 Perplexity API 키로 과금됨(공식 MCP 문서, 원문 열어 봄, 2026-12-13). **Claude 공식 디렉터리에는 Perplexity 가 낸 "Perplexity Computer" 커넥터가 따로 있음** — 2026-10 추가, Anthropic verified, 서버 `https://www.perplexity.ai/rest/computer/mcp/claude`, 로그인 필요. 하는 일은 Claude 대시보드를 Share > Export > Send to 로 Computer 에 넘겨 새 스레드로 다시 짓게 하고, 그 스레드의 상태·메시지·만든 파일·다운로드 링크를 Claude 에서 읽는 것뿐임(도구 `import-claude-dashboard-from-url`·`read_thread`·`list_thread_assets`·`create_asset_download`). Perplexity 계정 크레딧으로 과금됨(claude.com 커넥터 페이지, 원문 열어 봄, 2026-12-13. 디렉터리 목록 1,295개 중 Perplexity 가 낸 것은 이것 하나). 별도로 Perplexity Computer 용 MCP 서버도 있음(OAuth, 계정 크레딧 차감). 공식 CLI `pplx` 도 있음 — Search API 를 불러 웹 검색 결과·페이지 발췌를 JSON 으로 돌려주고, API 키(`PERPLEXITY_API_KEY` 또는 `pplx auth login`)로 인증함. 코딩 에이전트에 붙이는 공식 스킬 `pplx-cli` 를 같이 냄(macOS arm64·Linux x86_64·arm64 만, 공식 문서·스킬 원문 열어 봄). Claude Code 에는 같은 저장소를 플러그인으로도 깔 수 있음 — `/plugin marketplace add perplexityai/modelcontextprotocol` 뒤 `/plugin install perplexity`(README, 원문 열어 봄). 공식 MCP 문서는 같은 일을 `claude plugin marketplace add perplexityai/modelcontextprotocol` 뒤 `claude plugin install perplexity@perplexity-mcp-server` 로 적음(원문 열어 봄). npm 최신은 1.5.0(2026-11-25 게시, 1.4.0 은 npm 에 안 올라옴)이고 저장소 main 의 `package.json` 도 1.5.0 임. 저장소에는 태그가 없음(npm 레지스트리·git ls-remote, 2026-12-01. 2026-12-13 에도 npm 최신 1.5.0·`package.json` 1.5.0·태그 없음). 같은 저장소에 Agent Plugins 1.0 선언도 있어, 그 형식을 받는 클라이언트는 로컬 stdio 서버를 플러그인으로 깖(공식 MCP 문서, 원문 열어 봄, 2026-12-07)
- **확인한 날짜**: 2026-12-13

#### 무료·유료와 이용 조건

| 구분 | 조건 |
|---|---|
| 분류 | 부분 무료 |
| 개인 이용 | Free 로 가능함 |
| 상업·업무 이용 | **개인 무료 + 상업 유료(Enterprise) 구조**임. 공식 도움말이 Free·개인 Pro·Max 로 만든 이미지를 "personal, non-commercial use only" 로 묶고 Enterprise Pro·Max 만 상업 이용을 허용함(원문 열어 봄). 소비자 약관(2026-01-23판)은 5.1 "We hereby permit you to use the Services for your personal, non-commercial use only" 로 등급 구분 없이 비상업 전용임(원문 열어 봄, r.jina.ai 경유). 같은 조항이 Open Terms Archive 사본 2024-06-04판에도 있으므로 **2026-01-23 개정에서 생긴 조항이 아님** — 그렇게 적은 제3자·SNS 서술과 어긋남. **2027-01-01 부터 효력이 나는 새 판이 올라옴** — 약관 주소가 이제 새 판(Effective: January 1, 2027)을 싣고 지금 판은 "current Terms" 링크로 옮김. 새 판 5.1 은 "use the Services for purposes that comply with these Terms and our Acceptable Use Policy" 로 비상업 문구가 빠지고, 머리에 회사를 대신해 쓰면 "you" 에 그 회사가 포함된다는 문장이 있음(원문 열어 봄, r.jina.ai 경유, 2026-11-25). 2026-12-31 까지는 비상업 조항이 있는 2026-01-23판이 효력 있음. 도움말의 이미지 비상업 규정은 그대로임. Enterprise 는 별도 약관(2026-08-03판)을 따름 |
| 생성물의 상업적 이용 | 이미지: Free·개인 Pro·Max 는 비상업 전용, Enterprise Pro·Enterprise Max 는 상업 이용 가능(공식 도움말, 원문 열어 봄). 글 답변: 소비자 약관(2026-01-23판)에는 Output 소유권을 사용자에게 넘기는 문구가 없고, 쓰는 것 자체가 5.1 의 비상업 조건에 묶임(원문 열어 봄, r.jina.ai 경유). API 는 "Customer … owns all Output. Perplexity asserts no ownership rights in any Output"(API 약관 2026-01-23판 2.3.1, 원문 열어 봄, r.jina.ai 경유). Enterprise 도 1.3.1 "Customer … owns all Output" 으로 Output 을 고객에게 넘기고, 8.2 에서 Output 의 지식재산 침해 청구를 Perplexity 가 면책함(Enterprise 약관 2026-08-03판, 원문 열어 봄, r.jina.ai 경유) |

- 특이점: 자동화·봇·스크래퍼 금지(5.2 (d)·(i))와 공개 시 출처 표기(1.1.2 "without clearly citing the Services")는 현행 2026-01-23판에 있고(원문 열어 봄, r.jina.ai 경유), 2024-06-04판 사본에도 이미 있음(원문 열어 봄). 제3자 글은 2026 개정에서 생겼다고 적음. 2027-01-01 새 판에는 자동화·봇·스크래퍼 금지가 5.2 (d)·(l) 로 남고, 출처 표기 문구("without clearly citing")는 안 보임. 대리 작업(메시지 보내기·구매·예약 등)을 다루는 1.3 Agentic Actions 가 새로 생김(원문 열어 봄, r.jina.ai 경유, 2026-11-25). 소비자 약관은 "These Terms do not govern use of the Company's APIs … or Perplexity Pro for Enterprise" 라고 스스로 적으므로, API 로 과금되는 MCP 서버는 API 약관을, Enterprise 는 Enterprise 약관을 따름(원문 열어 봄). 체험·프로모션 구독은 모두 신용·체크카드를 등록해야 쓸 수 있음. 체험 중에는 과금 안 하고, 해지 안 하면 정가로 자동 갱신됨. 기존 프로모션 사용자는 알림 뒤 7일 안에 카드를 안 넣으면 무료로 내려감(요금제 비교 도움말, 원문 열어 봄, r.jina.ai 경유)
- 이 절의 출처: [Generating images with Perplexity — 도움말](https://www.perplexity.ai/help-center/en/articles/10354781-generating-images-with-perplexity) — 공식 (원문 열어 봄, r.jina.ai 경유) · [Terms of Service 2024-06-04판 (Open Terms Archive 사본)](https://github.com/OpenTermsArchive/genai-versions/blob/main/Perplexity/Terms%20of%20Service.md) — 공식 (원문 열어 봄) · [API Terms of Service 2026-01-23판](https://perplexity.ai/hub/legal/perplexity-api-terms-of-service) — 공식 (원문 열어 봄, r.jina.ai 경유) · [API Terms 2025-05-23판 (Open Terms Archive 사본)](https://github.com/OpenTermsArchive/genai-versions/blob/main/Perplexity/Developer%20Terms.md) — 공식 (원문 열어 봄) · [Terms of Service 2026-01-23판](https://www.perplexity.ai/hub/legal/terms-of-service-prior-2026-01-23) — 공식 (원문 열어 봄, r.jina.ai 경유) · [Terms of Service 2027-01-01 효력판](https://www.perplexity.ai/hub/legal/terms-of-service) — 공식 (원문 열어 봄, r.jina.ai 경유. Open Terms Archive 사본은 2026-12-01 에도 아직 옛 비상업 문구라 다른 경로로 겹쳐 보지 못함) · [Enterprise Terms 2026-08-03판](https://www.perplexity.ai/hub/legal/enterprise-terms-of-service) — 공식 (원문 열어 봄, r.jina.ai 경유) · [Perplexity Just Nuked Alot of Goodwill — Jaglion Press, 2026-02-19](https://jaglionpress.com/2026/02/19/perplexity-just-nuked-alot-of-goodwill/) — 제3자(검색 요약) · [Perplexity Automation Ban — Geeky Gadgets](https://www.geeky-gadgets.com/perplexity-bot-scraper-ban/) — 제3자(검색 요약)

#### 요금과 등급별 권한
소비자 요금제 (`perplexity.ai/pricing` 은 이제 404 임(헤드리스, 2026-11-13). `perplexity.ai/pro`·`/max` 를 경유로 열면 연 결제 월 환산가 Pro $17·Max $167·Enterprise Max $271/석 이 보이고, Max·Enterprise Max 는 아래 연 결제가와 맞음(Pro $17 은 $200/12 를 반올림한 값으로 보임 — 추정). Jina 가 `www.perplexity.ai` 를 도메인째 막아 `www` 없는 주소로 열었음. 값은 공식 도움말과 미국 App Store 인앱 목록으로 확인함 — 도움말은 지난 확인(2026-10-26) 뒤 `intercom.help/perplexity-ai` 에서 `perplexity.ai/help-center` 로 옮겨 옛 주소는 404 이고, 새 주소는 403 이라 r.jina.ai 경유로 글의 `.md` 판을 열었음. 2026-12-13 에는 Jina 가 `www` 를 다시 막고 `www` 없는 주소도 Cloudflare 확인 화면에 걸려, 헤드리스 크롬으로 `.md` 판을 열었음 — 도움말 값은 2026-12-07 과 같음. 같은 날 `/pro` 를 헤드리스로 열면 Pro $17·Max $167(연 결제 월 환산)과 한시 보너스 Computer 크레딧 +$40·+$350 이 보이고, 보너스는 크레딧 도움말의 4,000·35,000 크레딧(100 크레딧 = $1)과 맞음)

| 등급 | 월 요금 | 연 결제 시 | 할 수 있는 것 · 한도 |
|---|---|---|---|
| Free | $0 | — | 기본 검색 사실상 무제한, Pro Search 하루 3회, Research 월 1회, 파일 업로드 기본(제한), 고급 모델 직접 고르기 없음. 요금제 비교 글은 이미지 생성도 없다고 적지만 이미지 생성 글은 "limited image generations" 를 준다고 적어 공식 글끼리 갈림. 일부 무료 계정에는 Computer 를 써 보는 1회성 무료 턴이 있음 — 메시지 하나가 한 턴이고 다시 채워지지 않음(도움말, 원문 열어 봄, r.jina.ai 경유). Comet 브라우저 무료(공식 Comet 페이지 FAQ, 헤드리스, 2026-12-13) |
| Education Pro | $10 | 확인 못 함 — 도움말이 "a lower per-month equivalent when billed yearly" 로 연 결제가 있다고만 적고 금액은 안 적음, 공식 가격표 주소는 404 (2026-12-13) | SheerID 로 학생·교직원 인증. Pro 전부 + Learn Mode·Perplexity Academic. 월·연 결제 중 고름. 교육 할인은 perplexity.ai 웹 결제에만 붙고 PayPal·App Store·Google Play 결제에는 안 붙음(Education Pro 도움말, 원문 열어 봄, r.jina.ai 경유). 요금은 요금제 비교 글의 "$10/mo with verification from SheerID"(도움말, 원문 열어 봄, r.jina.ai 경유). Pro Search 는 Pro 와 같은 주간 한도임 — 지난 확인 때 Education Pro 글에 있던 "unlimited Pro Searches" 가 빠지고 "Pro Searches" 로 적혀 비교 표와 맞음(도움말, 헤드리스로 `.md` 판 열어 봄, 2026-12-13). 그 전에 있던 "Pro 의 50% 할인" 문구도 빠진 채임 |
| Pro | $20 | $200/년 | Pro Search 는 주간 한도, Research·파일·앱 만들기는 월간 한도 — 정확한 숫자는 확인 못 함 — 도움말 비교 표가 "average use" 라고만 적음 (2026-12-13). Search 에서 고르는 모델은 GPT-6.2 Sol·Gemini 4 Neon·Claude Sonnet 5.5·Kimi K3·GLM 5.3·Grok 4.7·Nemotron 3.5 Super VL(도움말 모델 표 2026-11-19 기준. 사용량 많은 주에는 고급 모델이 제한될 수 있음), 이미지·영상 생성(영상은 제한), 파일 업로드, 프로젝트당 파일 50개. Perplexity Computer 씀. Portable Computer — NVIDIA DGX Spark 나 VRAM 24GB 이상 RTX GPU 를 단 Windows·Linux PC 에서 Computer 의 모델·에이전트를 기기 안에서 돌림. 로컬 모델이 처리한 일은 크레딧을 안 쓰고, 웹·고급 추론이 필요한 단계만 허락을 받아 클라우드로 보냄. 기기의 로컬 MCP 서버도 씀(개인·Enterprise 의 Pro·Max, 따로 내는 구독 없음, 도움말, 원문 열어 봄, r.jina.ai 경유). 로컬 모델은 PPLX 27B·Qwen 27B 중 하나를 돌리고(Nemotron 은 곧), Enterprise 는 조직 관리자가 로컬 추론을 켜야 씀(기본 꺼짐, Portable Computer 도움말, 원문 열어 봄, r.jina.ai 경유, 2026-12-01). 로컬 모델은 Apple silicon Mac(통합 메모리 32GB 이상, macOS 15 이상)·AMD Ryzen AI Max(Windows) 에서도 돌고, Mac 은 Local·Hybrid 모드를 고름(Personal Computer 도움말, 원문 열어 봄, r.jina.ai 경유, 2026-11-25). Mac 의 Local 모드는 36GB 를 권하고, Hybrid 모드에서 Gemma 4 E4B 를 쓰면 16GB 로도 됨(Personal Computer 도움말, 헤드리스로 `.md` 판 열어 봄, 2026-12-13) — 월 크레딧 할당은 없고, 돈을 낸 Pro 에는 매주 다시 채워지는 Computer 사용량이 포함됨(지난 확인 때의 차례로 적용 중 문구는 빠지고 "available on paid Consumer Pro plans" 로 적힘, 크레딧이 없으면 Light effort 만, 이월 안 됨, 프로모션·무료 Pro 는 제외, 2026-12-01). 가입 때 1회 보너스 4,000 크레딧(약 30일 뒤 만료), 그 뒤는 구매(100 크레딧 = $1), 자동 충전은 잔액 500 에서 걸림. 산 크레딧은 1년 동안 Computer 를 안 쓰면 만료되고, Pro 에도 월 크레딧 지출 한도가 있고 올릴 수 없음(금액은 안 적힘)(도움말, 원문 열어 봄, r.jina.ai 경유). 2026-03-13 에 Computer 를 Pro 에도 엶(공식 changelog 제목). Computer 를 쓰면 Brain(세션·커넥터·파일에서 배운 것을 프로젝트·사람·문서의 연결 그래프로 정리해 Computer 기억에 쓰는 장치)도 씀 — 지난 확인 때는 Brain 글·Max 글이 Max·Enterprise Max 라 적어 요금제 비교 글과 갈렸으나, 지금 Brain 글에는 등급 제한 문구가 없고 Max 글이 "everything in the Pro plan, including Brain in Computer" 로 적어 공식 글끼리 맞음(도움말, 원문 열어 봄, r.jina.ai 경유, 2026-12-07). 요금은 App Store 인앱 목록 $20.00·$200.00 으로 확인. 같은 목록에 크레딧 묶음 500 $5·1,000 $10·2,500 $25·5,000 $50 이 있음(100 크레딧 = $1 과 맞음, 2026-12-13). 2026-11-25 에 보이던 10,000 $100 은 2026-12-07·12-13 목록에 안 보임 — 목록이 10개까지만 보여 줘서 밀린 것인지 없어진 것인지는 모름 |
| Max | $200 | $2,000/년 (웹에서만) | 연 결제는 웹에서 새로 구독할 때만 고름 — Pro 에서 Max 로 올리면 월 결제로만 됨(Max 도움말, 원문 열어 봄, r.jina.ai 경유). Pro 전부 + Max 에서만 고르는 모델(GPT-6.2 Astra·Gemini 4 Carbon·Claude Opus 5.5·Claude Fable 5.2, 도움말 모델 표 2026-11-19 기준), Portable Computer, 파일·앱 만들기 한도 확장, Model Council, Comet Max Assistant(브라우저 에이전트 주간 한도 최고), Brain 의 Skill improvement(Brain 이 최근 세션을 보고 스킬을 알아서 만들고 고침, 미국 Max 만, 기본 켜짐), teammates(연구 미리보기 — 진행 중인 일을 맡아 할 일을 짜고 끝까지 이어 가는 AI 에이전트. Teammate 마다 자기 데스크톱 컴퓨터·브라우저가 있어 커넥터 없는 사이트도 다루고 사용자가 넘겨받아 조종할 수 있음(teammates 도움말, 헤드리스로 `.md` 판 열어 봄, 2026-12-13). 개인 등급은 Max 만, Max 월 크레딧을 씀. Enterprise 는 아래 Enterprise Pro 줄), 신기능 선공개, 우선 지원(teammates·Brain 도움말, 원문 열어 봄, r.jina.ai 경유, 2026-12-07). 환불은 EU·영국·튀르키예 14일, 한국·브라질 7일 안에 해지하면 월·연 결제 모두 받고, 그 밖은 월 결제 24시간·연 결제 72시간 안에 요청함. 그 뒤의 해지·내리기는 결제 주기 끝에 적용됨(Max 도움말, 원문 열어 봄, r.jina.ai 경유, 2026-12-07). Computer 크레딧 월 10,000 + 1회 보너스 35,000(30일 뒤 만료), 자동 충전은 잔액 2,500 에서 걸림. Pro 의 주간 포함 사용량은 Max 에 없음. 크레딧 지출 한도 기본 $200, 최대 $5,000 까지 조정(도움말, 원문 열어 봄, r.jina.ai 경유 — "The default is $200, and you can set it anywhere up to $5,000") |
| Enterprise Pro | $40/석 | $400/석/년 | Pro 전부 + Pro Search 주 400회, Research 월 50회, 파일·앱 만들기 월 50회, Comet Assistant 월 80회, 세션 파일 업로드 주 100개, 좌석 관리·관리자 청구, 공유 프로젝트·파일 커넥터로 사내 지식 검색, Trust center, 데이터를 학습에 안 씀, Computer 월 500 크레딧 + 1회 보너스 8,000(약 30일 뒤 만료). teammates(연구 미리보기)는 Enterprise Pro·Enterprise Max 모두에 열리고 조직 관리자가 누구에게 열지 정함 — 지난 확인 때는 Max·Enterprise Max 만이라 적혀 있었음(teammates 도움말, 원문 열어 봄, r.jina.ai 경유, 2026-12-07). 조직 파일 저장소(Organization File Repository)는 2026-10-01 에 없어짐. API 사용량은 포함 안 됨. 250석 이상 할인은 문의. 자격 있는 교육기관·비영리·정부는 Enterprise Pro·Enterprise Max 좌석 25% 할인 — 신청 양식을 내고 할인 코드를 받음(도움말 요금제 비교 FAQ·Enterprise 요금 FAQ, 원문 열어 봄, r.jina.ai 경유) |
| Enterprise Max | $325/석 | $3,250/석/년 | Enterprise Pro 전부 + Pro Search 주 4,000회, Research 월 500회, 파일·앱 만들기 월 500회, Comet Assistant 월 800회, 세션 파일 업로드 주 1,000개, 영상 월 15개(8초·16:9·소리 포함), 개인 파일 10,000개·Space 당 5,000개, Model Council, SCIM·감사 로그·보존 기간 설정·Insights(조직에 Enterprise Max 가 한 명만 있어도 조직 전체에 열림), Computer 월 15,000 크레딧 + 1회 보너스 40,000(약 30일 뒤 만료) |

부가 상품
- **Comet 브라우저**: 무료. `perplexity.ai/comet` 의 FAQ "Is Comet a free AI browser?" 가 "Yes. Comet is a free AI browser from Perplexity … at no cost" 라 답하고 Mac·Windows·iOS·Android 에 있다고 적음(공식, 헤드리스, 2026-12-13 — 지난 확인 때는 r.jina.ai 경유 Markdown 에 답이 접혀 안 보였음). 2025-07 에 Max 전용($200/월)으로 나왔다가 2025-10-02 무료 전환(TechCrunch). "2026-03-18 에 유료벽을 내렸다"는 글도 있음 — 날짜가 기사와 안 맞아 TechCrunch 쪽이 더 믿을 만함. Comet Assistant 는 Search 모드면 크레딧을 안 쓰고 Work 모드면 Computer 를 돌려 크레딧을 씀(크레딧 도움말, 원문 열어 봄, r.jina.ai 경유)
- **Comet Plus**: $5/월, 언론사 기사 묶음, Pro·Max 에 포함(제3자). 확인 못 함 — 공식 도움말 색인(`help-center/_llms`, 영어 230개·Comet 54개)에 Plus 글이 없고, `perplexity.ai/comet/plus` 는 2026-11-01 에 404. 도움말 색인 `help-center/llms.txt` 에도 Plus 글 없고 `perplexity.ai/comet/plus` 는 2026-11-25 에도 404, 2026-12-01 에는 직접 403·r.jina.ai 경유 404, 2026-12-07 에도 r.jina.ai 경유 404, 2026-12-13 에는 헤드리스로 404
- **Pro 구독자 API 크레딧 월 $5**: 확인 못 함 (2026-12-13) — 공식 도움말 어디에도 없음. Pro 혜택 목록에 없고, API 결제 글은 구독 없이 API 를 쓸 수 있다고만 적고, 요금제 비교는 API 칸에 "No complimentary API credits" 라고 적음. 구독과 무관하게 일부 새 API 계정에 붙는 1회 $10 가입 크레딧은 아래 API 절에 적음. 없어진 쪽으로 보이지만(추정) 없앴다는 공지는 못 찾음

API (docs.perplexity.ai 원문 열어 봄)
- **Sonar Chat Completions 는 2026-09-27 지원 종료.** 동기·스트리밍 요청은 계속 되지만 Agent API 요청으로 바꿔 처리됨(모델별로 차례로 적용), 비동기 Sonar 요청은 중단돼 background mode 로 옮겨야 함. 가격표에서 Sonar 표가 빠졌음(문서 안 요금 계산기 데이터에만 옛 단가가 남아 있음). 대응 프리셋: Sonar·Sonar Pro → `fast`, Sonar Reasoning Pro → `low`, Sonar Deep Research → `high`

| 상품 | 입력 / 출력 (1M 토큰) | 요청·호출 요금 | 비고 |
|---|---|---|---|
| Agent API 모델 | 제공사 공개 단가 그대로(OpenAI·Anthropic·Google·xAI·Z.AI·DeepSeek·Moonshot AI·NVIDIA). 자사 `perplexity/sonar` 는 $0.25 / $2.50, Perplexity 가 띄운 `perplexity/deepseek-v4-pro-0813` 은 $1.32 / $3.96 | — | 모델별 단가는 Agent API Models 문서에 있음. 그 문서에 `flex`·`priority` 를 적은 모델(OpenAI 쪽 등)은 서비스 등급으로 토큰 단가가 `flex` 0.5배 · `priority` 2배가 되고, 도구 요금은 안 바뀜(가격표) |
| Agent API 도구 | — | `web_search` $0.0025/회(Fast Search $0.001) · `image_search` $0.0025/성공 호출 · `fetch_url` $0.0005 · `people_search`·`finance_search` $0.005 · `sandbox` $0.03/시작한 20분 블록 · sandbox 안 SDK 웹 검색 $0.001/회 · `browser` 호출당 요금 없음(컨테이너 시간을 `sandbox` 단가로 냄) | 도구 요금은 모델 토큰과 따로. sandbox 의 20분 블록은 과금 단위일 뿐 실행 시간 상한이 아님. `browser` 는 2026-12 에 나옴 — 모델이 페이지를 열고 읽고 클릭·입력·스크린숏·파일 내려받기를 하고, 도는 동안 보는 페이지 링크를 받을 수 있음(API changelog, 원문 열어 봄, 2026-12-13) |
| Agent API effort(옛 이름 프리셋) | effort 단계가 고른 모델의 단가 | 쓴 도구만큼 | 2026-10 에 매개변수 `preset` 이 `effort` 로 이름만 바뀜 — 모델·도구·한도·요금은 그대로고 `preset` 도 deprecated 별칭으로 받음(API changelog). 지금 `fast`·`low`·`medium` 은 `openai/gpt-6-luna`($0.10 / $0.50, 272k 이하. `fast` 는 priority 처리라 2배인 $0.20 / $1.00 로 과금됨 — Effort 문서·가격표·API changelog), `high` 는 `openai/gpt-6.1-terra`(`high@2026-10-28.0` 부터, 그 전은 `openai/gpt-6-sol` $2 / $10. 새 모델 단가는 Agent API Models 문서의 표에 아직 줄이 없음. 같은 문서의 요금 계산기 데이터에만 $1 / $5 · 272k 넘으면 $2 / $7.5 로 있음 (2026-12-01, 2026-12-13 에도 표에 줄 없음)), `xhigh` 는 `openai/gpt-6.2-sol`($2 / $10 · 272k 넘으면 $4 / $15, 대체 모델 없음. `xhigh@2026-11-18.0` 전은 `anthropic/claude-opus-5-5` $4 / $20 에 대체 `openai/gpt-6.1-sol` 이었고 `xhigh@2026-11-11.0` 으로 고정하면 그대로 씀 — API changelog·Effort 문서·Models 문서). 넓은 조사용 단계는 2026-11 에 `ultra-preview` 에서 정식 `ultra`(`ultra@2026-11-05.0`)로 바뀜 — `anthropic/claude-opus-5-5` 로 돌고 고정 설정이 없어 이름으로 부르거나 돌려받은 판을 고정하며, 오래 걸려 background mode 로도 돌림(API changelog·Effort 문서). **2026-12 에 `high`·`xhigh`·`ultra` 가 Code Mode 판(`@2026-12-01.0`)으로 바뀜** — 모델이 JavaScript 프로그램을 써서 도구를 프로그램 안에서 부름. 모델·추론 단계는 그대로. `high` 는 `sandbox` 를 새로 포함해 컨테이너를 띄우면 sandbox 요금이 더 붙고, 실행당 도구 호출 40회 한도가 없어짐(40 단계 한도는 그대로). Code Mode 에서는 `web_search` 에 `snapshot_as_of` 를 주면 400 임. 옛 동작은 `high@2026-11-11.0`·`xhigh@2026-11-18.0` 으로 고정하면 씀(API changelog·Effort 문서, 원문 열어 봄, 2026-12-07). 이름으로 부르면 단계 갱신을 따라 바뀜. 2026-10 부터 `low`·`medium`·`high`·`xhigh` 도 `fast` 처럼 Fast Search 를 써서 단계 안의 `web_search` 가 $0.001/회임(API changelog, `xhigh` 는 뒤 정정으로 더해짐). 문서 예시로 `low` 대표 실행 1회 $0.0055 |
| Search API | 토큰 요금 없음 | $5/1,000건 (Fast Search $1/1,000건) | 성공한 `POST /search` 1건 = 쿼리 최대 5개. 잘못된 요청·속도 제한·업스트림 실패는 과금 안 함 |
| Embeddings API | `pplx-embed-v1` 0.6b $0.004 · 4b $0.03, `pplx-embed-context-v1` 0.6b $0.008 · 4b $0.05, `pplx-embed-v2-context` 0.6b 글 $0.02 · 이미지 $0.40, 9b 글 $0.12 · 이미지 $0.42 | — | v2 는 2026-11 에 나옴 — 검색어·청크로 나눈 문서·이미지(base64 페이지 스캔·스크린숏)를 한 모델로 임베딩하고 `input_type` 이 필수임(가격표·API changelog) |
| Monitor API | 토큰 요금 없음 | 성공한 Search run 1회 $0.001, Page run 은 셈한 가져온 URL 1개 $0.001 ($1/1,000). 실패·건너뛴 run 은 과금 안 함. Agent 형 monitor 는 따로 요금 없이 Agent API 사용량으로 과금 | 검색어나 아는 페이지(1–10개)를 일정에 따라 다시 보고 새 결과·바뀐 글만 저장해 API·웹훅으로 줌(가격표·Monitor 문서). API changelog 에는 항목이 없어 언제 나왔는지 모름 |
| Context API | `criteria` 없으면 토큰 요금 없음. `criteria` 로 채점하면 페이지 글·질문을 Decisions API 입력 토큰으로 더 과금 | $1/1,000 URL ($0.001, 상태 `ok`·`not_modified` 만 과금) | 이미 아는 URL 에서 Markdown·HTML·링크·하이라이트·메타데이터를 가져옴(가격표·문서 색인). 2026-11 에 나옴(API changelog) |
| Orchestrator API | 모델별 토큰 단가(캐시 읽기는 할인 단가, 추론 토큰은 출력 단가, 일부 모델은 캐시 쓰기도 과금). 지원하는 OpenAI 모델은 서비스 등급으로 `flex` 0.5배 · `priority` 2배 | 요청 요금 없음. `429` 로 거절된 요청은 과금 안 함 | Perplexity 가 띄운 오픈 웨이트 모델을 OpenAI Chat Completions·Responses·Anthropic Messages 형식으로 부름. 2026-12 에 Google 모델은 Gemini `generateContent` 형식으로도 부를 수 있게 됨(글만, 상태 없음). 2026-12 에 `amazon/ergo-1.0`($1 / $3)·`google/gemini-4-carbon`($4 / $20, usage tier 1 이상)·`openai/gpt-6.3-astra`($8 / $40 · 272k 넘으면 $16 / $60, Agent API 에도, tier 1 이상, `flex` 는 400)가 더해졌고, `perplexity/deepseek-v4.1-flash`·`perplexity/glm-5.3-flash` 는 2026-12-15 까지 $0 임. `openai/gpt-5`·`gpt-5-mini`·`gpt-5-nano` 는 2026-12-11 OpenAI 종료로 목록에서 빠짐(가격표·API changelog, 원문 열어 봄, 2026-12-13). 지난 확인 때 이름은 Router API 였음(문서 경로도 `/docs/orchestrator/` 로 옮겨 옛 `/docs/router/` 는 308 로 넘어감, 2026-12-13) |
| Decisions API | `pplx-decider-v1.3`(27B)·`pplx-decider-v1.2` 입력 $0.02 · `pplx-decider-flash-v1.3`(4B)·`pplx-decider-flash-v1.2` 입력 $0.01, 출력 무료 | 2026-11 에 v1.3 두 모델이 v1.2 와 같은 값으로 나옴. `pplx-decider-latest`·`pplx-decider-flash-latest` 는 v1.3 을 가리키고 v1.2 도 계속 쓸 수 있음. 새 질문 유형 `locate` 는 문자열에서 설명에 맞는 구간을 글자 위치·점수와 함께 돌려줌(v1.3 만, web grounding 과 같이 못 씀)(가격표·API changelog). 요청 요금 없음. `mode: "web_grounding"` 이면 질문마다 Fast Search $0.001/회(요청당 최대 100회 = $0.10)와 URL 가져오기 $0.0005/성공이 더해짐(가격표·API changelog, 2026-11-25) | 예/아니오·객관식·점수 질문에 보정된 확률로 답함. 2026-11 에 web grounding 이 생겨 답하기 전에 웹 검색 결과·주어진 페이지 본문을 근거로 붙일 수 있음(가격표·API changelog). 둘 다 글·이미지를 받음. 옛 이름 `pplx-decider-v1.1-27b`·`pplx-decider-v1-27b` 로 부르면 `pplx-decider-v1.2` 로 가고 $0.02 로 과금됨 |

MCP 서버가 무엇으로 과금되는지
- **API 키로 붙이면 API 사용량으로 과금됨.** v1.5.0 의 다섯 도구 중 `perplexity_search` 는 Search API, 새로 생긴 `perplexity_context` 는 Context API(`POST /v1/context`, 원격 서버에도 있음), `perplexity_ask`·`perplexity_reason`·`perplexity_research` 는 Agent API 의 `fast`·`medium`·`high` effort 단계를 부름(공식 MCP 문서·README·npm 1.5.0 패키지·API changelog, 원문 열어 봄, 2026-12-01. 대응은 2026-12-13 에도 같음). 즉 MCP 비용은 위 Search API·Context API·Agent API 요금임. `high` 가 2026-12 에 `sandbox` 를 포함하게 되어 `perplexity_research` 가 컨테이너를 띄우면 sandbox 요금($0.03/시작한 20분 블록)도 붙음(API changelog, 원문 열어 봄)
- **OAuth 로 붙여도 구독이 아니라 API 조직으로 과금됨.** 첫 연결 때 브라우저에서 Perplexity 계정으로 로그인하고 "청구할 API 조직"을 고름. 결제 가능한 API 조직의 관리자여야 하고, 없으면 콘솔에서 만들라는 링크가 뜸. 이 연결은 API 호출만 하고 키 생성·잔액 보기는 못 함. 조직의 속도 제한이 걸림(공식 MCP 문서, 원문 열어 봄). Pro/Max 구독 한도에서 빠지는 것이 아님
- API 크레딧은 콘솔에서 선불로 사고, 잔액이 $2 아래로 내려가면 채우는 자동 충전을 켤 수 있음. 산 크레딧은 만료되지 않음. 잘못 많이 샀으면 산 날부터 14일 안에, 안 쓴 크레딧만 환불됨(API 결제 도움말, 헤드리스로 `.md` 판 열어 봄, 2026-12-13). 일부 새 계정에는 1회 $10 가입 크레딧이 붙고 60일 뒤 남은 것이 사라짐. 가입 크레딧만으로는 Agent API·Orchestrator API·batch 생성이 안 열리고 API 크레딧을 사 넣어야 함(API changelog 2026-11, 원문 열어 봄). Enterprise Pro·Max 에도 API 사용량은 포함 안 됨(도움말, 원문 열어 봄, r.jina.ai 경유)
- 예외: **Perplexity Computer MCP 서버**는 OAuth 2.0 으로 Perplexity 계정에 붙고 계정의 크레딧 잔액에서 차감됨. 잔액이 모자라면 `insufficient_credits` 를 돌려줌(공식 문서, 원문 열어 봄). 2026-11 에 남은 Computer 사용량을 크레딧 없이 읽는 `usage_get` 도구와, 기록·메모리에 안 남고 24시간 뒤 사라지는 incognito 대화가 생김(API changelog, 원문 열어 봄)

#### 클로드로는 못 하는 것
- **Comet 브라우저의 에이전트 조작**: 사용자의 실제 브라우저(로그인된 탭) 안에서 페이지를 읽고 클릭·입력·쇼핑 등을 대신 함. 클로드 앱의 웹 검색은 서버에서 페이지를 가져올 뿐 사용자의 로그인 세션을 쓰지 않음 (Claude in Chrome 확장은 별도 제품이라 여기서는 비교 안 함)
- **Model Council**: 한 질문을 최상위 모델 여럿에 동시에 돌리고, 합성 모델이 어디서 일치하고 어디서 갈리는지 보여 주는 한 답으로 합침. 웹·iOS 앱(26.16.0 이상)에서는 Max·Enterprise Max 만 쓰고 월 질의 한도가 있음. Computer 안에서는 스킬로 모든 유료 등급이 쓰고 크레딧을 씀(공식 도움말, 원문 열어 봄, r.jina.ai 경유. 모델 안내 글은 아직 "on web" 만 적음). 클로드는 자기 모델만 씀
- **Perplexity Computer**: 웹·파일·커넥터를 오가며 여러 단계 작업을 이어 가는 에이전트. 400개 넘는 외부 서비스에 OAuth 로 붙고 크레딧으로 과금됨(공식 문서). 공식 Enterprise 페이지는 "20 advanced models" 를 부린다고 적음(자사 홍보, 원문 열어 봄, r.jina.ai 경유). 19개라는 제3자 설명과 숫자가 다름
- **Portable Computer·로컬 모델**: Computer 의 모델·에이전트를 사용자의 NVIDIA GPU 기기에서 돌려, 파일·작업이 기기 밖으로 안 나가고 예약 작업도 크레딧 없이 돌림(Pro·Max, 공식 도움말, 원문 열어 봄, r.jina.ai 경유). Apple silicon Mac(통합 메모리 32GB 이상)·AMD Ryzen AI Max(Windows) 에서도 로컬 모델을 돌리고, Mac 의 Local 모드는 작업 전체를 기기 안에서 끝냄(Pro·Max·Enterprise, Personal Computer 도움말, 원문 열어 봄, r.jina.ai 경유). 클로드는 모델을 사용자 기기에서 돌리지 않음
- **검색 전용 색인과 요청 단위 필터**: Search API 가 순위 매긴 결과를 건당 $0.005(Fast Search $0.001)로 돌려주고 `search_recency_filter`·`search_after_date_filter`·`search_before_date_filter`·`search_domain_filter`·`search_language_filter` 로 기간·도메인·언어를 걸 수 있음(공식 문서). 2026-11 부터 Search API·Context API 에 `snapshot_as_of` (Time Machine)를 주면 최대 365일 전 시점에 Perplexity 가 저장해 둔 페이지 사본으로 답함 — usage tier 0–5 는 API 마다 합쳐 50회까지(API changelog, 원문 열어 봄). MCP 로 붙이면 클로드가 이 색인을 쓰게 되는 것이지, 클로드 자체 검색에는 이런 도메인·기간 필터 인자가 사용자에게 노출되지 않음
- **Spaces·Discover·금융·인물 검색**: 파일을 모아 둔 공간 위에서 검색하는 Spaces, 뉴스 피드 Discover, Agent API 의 `people_search`·`finance_search` 도구(각 $0.005/회, 공식 가격표)

#### 라이선스
- 서비스(검색·앱·Comet·API)는 독점 SaaS
- MCP 서버 `perplexityai/modelcontextprotocol` / npm `@perplexity-ai/mcp-server` 는 MIT (npm 레지스트리 `license` 필드와 저장소 LICENSE 원문으로 확인)
- CLI `pplx`(`perplexityai/perplexity-cli`)는 라이선스 표기가 없음 — 저장소에 LICENSE 파일이 없고 README 에도 언급이 없으며, 빌드된 바이너리로만 배포함. 표기가 없으면 모든 권리 보유로 읽어야 함 (2026-12-01, main 의 `LICENSE` 가 404 이고 README 에 라이선스 언급 없음. 2026-11-19 git clone 으로 본 main 파일 목록은 `.github`·`README.md`·`dist`·`install.sh` 뿐)
- 에이전트 스킬 `pplx-cli` 가 든 `perplexityai/api-platform-developers` 저장소는 Apache-2.0 (LICENSE 원문 열어 봄)

#### 출처
- [What is Portable Computer](https://www.perplexity.ai/help-center/en/articles/20260915-what-is-portable-computer) — 공식 (원문 열어 봄, r.jina.ai 경유)
- [perplexityai/modelcontextprotocol README](https://github.com/perplexityai/modelcontextprotocol) — 공식 (원문 열어 봄)
- [npm @perplexity-ai/mcp-server](https://www.npmjs.com/package/@perplexity-ai/mcp-server) — 공식 (레지스트리 API 와 패키지 파일로 버전·라이선스·도구 확인, v1.5.0 은 2026-11-25 게시)
- [Perplexity API MCP Server 문서](https://docs.perplexity.ai/docs/getting-started/integrations/mcp-server) — 공식 (원문 열어 봄)
- [Perplexity Computer MCP Server 문서](https://docs.perplexity.ai/docs/getting-started/integrations/computer-mcp-server) — 공식 (원문 열어 봄)
- [Pricing — Perplexity API 문서](https://docs.perplexity.ai/docs/getting-started/pricing) — 공식 (원문 열어 봄)
- [Migrate from Sonar — Perplexity API 문서](https://docs.perplexity.ai/docs/sonar/models/sonar) — 공식 (원문 열어 봄)
- [Perplexity Computer 커넥터 — Claude 디렉터리](https://claude.com/connectors/perplexity-computer) — 공식 (원문 열어 봄, 2026-12-13)
- [Orchestrator API Quickstart](https://docs.perplexity.ai/docs/orchestrator/quickstart) · [API Changelog](https://docs.perplexity.ai/docs/resources/changelog) — 공식 (원문 열어 봄)
- [Monitor API Overview](https://docs.perplexity.ai/docs/monitors/overview) · [Context API quickstart](https://docs.perplexity.ai/docs/context/quickstart) · [Contextualized Embeddings](https://docs.perplexity.ai/docs/embeddings/contextualized-embeddings) — 공식 (원문 열어 봄)
- [Perplexity CLI 문서](https://docs.perplexity.ai/docs/cli/overview) · [perplexityai/perplexity-cli](https://github.com/perplexityai/perplexity-cli) · [pplx-cli 스킬](https://github.com/perplexityai/api-platform-developers/blob/main/skills/pplx-cli/SKILL.md) — 공식 (원문 열어 봄)
- [Agent API Models](https://docs.perplexity.ai/docs/agent-api/models) · [Effort](https://docs.perplexity.ai/docs/agent-api/effort) · [Search Filters](https://docs.perplexity.ai/docs/search/filters) · [FAQ](https://docs.perplexity.ai/docs/resources/faq) — 공식 (원문 열어 봄)
- [How credits work on Perplexity — 도움말](https://www.perplexity.ai/help-center/en/articles/13838041-how-credits-work-on-perplexity) — 공식 (원문 열어 봄, r.jina.ai 경유)
- [Which Perplexity subscription plan is right for you? — 도움말](https://www.perplexity.ai/help-center/en/articles/11187416-which-perplexity-subscription-plan-is-right-for-you) — 공식 (원문 열어 봄, r.jina.ai 경유)
- [What is Perplexity Pro? — 도움말](https://www.perplexity.ai/help-center/en/articles/10352901-what-is-perplexity-pro) · [Perplexity Max — 도움말](https://www.perplexity.ai/help-center/en/articles/11680686-perplexity-max) · [What is Education Pro? — 도움말](https://www.perplexity.ai/help-center/en/articles/12590157-what-is-education-pro) — 공식 (원문 열어 봄, r.jina.ai 경유)
- [What advanced AI models are included in my subscription? — 도움말](https://www.perplexity.ai/help-center/en/articles/10354919-what-advanced-ai-models-are-included-in-my-subscription) — 공식 (원문 열어 봄, r.jina.ai 경유, 2026-11-19 기준 모델 표 — 2026-12-01 에도 같은 표)
- [What is Personal Computer? — 도움말](https://www.perplexity.ai/help-center/en/articles/14659663-what-is-personal-computer) · [Perplexity teammates — 도움말](https://www.perplexity.ai/help-center/en/articles/2026102601-perplexity-teammates) · [What is Brain? — 도움말](https://www.perplexity.ai/help-center/en/articles/19700001-what-is-brain) — 공식 (원문 열어 봄, r.jina.ai 경유)
- [Enterprise Pricing and Billing FAQ — 도움말](https://www.perplexity.ai/help-center/en/articles/10352986-enterprise-pricing-and-billing-frequently-asked-questions) — 공식 (원문 열어 봄, r.jina.ai 경유)
- [API Payment and billing — 도움말](https://www.perplexity.ai/help-center/en/articles/10354847-api-payment-and-billing) — 공식 (원문 열어 봄, r.jina.ai 경유)
- [What is Model Council? — 도움말](https://www.perplexity.ai/help-center/en/articles/13641704-what-is-model-council) · [What is Computer? — 도움말](https://www.perplexity.ai/help-center/en/articles/13837784-what-is-computer) — 공식 (원문 열어 봄, r.jina.ai 경유)
- [Samsung Galaxy: Perplexity Pro 12 months free — 도움말](https://intercom.help/perplexity-ai/en/articles/11825615-samsung-galaxy-perplexity-pro-12-months-free-for-u-s-galaxy-owners) — 공식 (원문 열어 봄, Pro 연 요금 대조용)
- [Comet — Perplexity](https://www.perplexity.ai/comet) — 공식 (헤드리스, 2026-12-13, FAQ 의 무료 답)
- [Perplexity — 미국 App Store](https://apps.apple.com/us/app/perplexity-ai-agent-search/id1668000334) — 공식 (원문 열어 봄, 인앱 구매 목록. 월·연 구분 표시는 없음)
- [What we shipped — March 13, 2026 (Computer for Pro subscribers)](https://www.perplexity.ai/changelog/what-we-shipped---march-13-2026) — 공식 (제목만 봄, 본문은 Cloudflare 403)
- [Perplexity launches a $200 monthly subscription plan — TechCrunch, 2025-07-02](https://techcrunch.com/2025/07/02/perplexity-launches-a-200-monthly-subscription-plan/) — 제3자 (2025년 글)
- [Perplexity's Comet AI browser now free — TechCrunch, 2025-10-02](https://techcrunch.com/2025/10/02/perplexitys-comet-ai-browser-now-free-max-users-get-new-background-assistant/) — 제3자 (2025년 글)
- [Perplexity Pricing in 2026 — Finout](https://www.finout.io/blog/perplexity-pricing-in-2026) — 제3자
- [Perplexity pricing in 2026 — eesel AI](https://www.eesel.ai/blog/perplexity-pricing) — 제3자
- [Perplexity Pricing 2026: Pro, Max, Comet & Sonar API — Suprmind](https://suprmind.ai/hub/perplexity/pricing/) — 제3자
- [Perplexity Enterprise Pro and Max Price (2026) — GlobalGPT](https://www.glbgpt.com/hub/perplexity-enterprise-pro-and-max-price-plans-costs-and-value-2026-guide/) — 제3자
- [Perplexity Comet pricing in 2026 — eesel AI](https://www.eesel.ai/blog/perplexity-comet-pricing) — 제3자

### NotebookLM (2026-07-16 부터 Gemini Notebook)
[<kbd>↑ 목차</kbd>](#목차) [<kbd>☰ 한눈에 보기</kbd>](#한눈에-보기) [<kbd>← Perplexity</kbd>](#perplexity) [<kbd>Firecrawl →</kbd>](#firecrawl)

- **역할**: 조사
- **한 줄**: 사용자가 넣은 자료(PDF·웹페이지·유튜브·구글 문서 등)만 근거로 답하고, 그 자료로 오디오·비디오 개요·마인드맵·슬라이드·퀴즈 등을 만들어 주는 구글의 노트북형 AI 서비스
- **이름**: 2026-07-16 Google 공식 블로그 "NotebookLM is now Gemini Notebook" 으로 이름이 바뀜. 같은 단독 제품이고 공유 노트북·링크는 자동 리디렉트됨(Workspace Updates). 개인 계정·Workspace 모두 해당. 도움말 주소도 `support.google.com/gemininotebook` 으로, 앱 주소도 `notebook.google.com` 으로 옮겨졌고(옛 `notebooklm.google.com` 은 301 로 넘어감, 2026-12-09), 기업판도 "Gemini Notebook Enterprise" 로 바뀌었으나 API 엔드포인트는 그대로임(Google Cloud 문서). 이름 변경과 함께 노트북마다 코드를 쓰고 돌리는 "secure cloud computer" 가 붙기 시작함 — 개명 당일에는 AI Ultra 와 Workspace 의 AI Ultra Access·AI Expanded Access 에만 있고, Pro 웹은 몇 주 안에 풀린다고 적음 (원문 열어 봄)
- **클로드와 잇는 법**: 공식 커넥터 없음(`claude.com/connectors/notebooklm`·`/gemini-notebook` 둘 다 `claude.com/marketplace/connectors/…` 로 넘어간 뒤 404), 공식 MCP 서버 없음(`google/mcp` 저장소의 "Official NotebookLM MCP Server" 요청 이슈 #19 가 2026-12-09 에도 열려 있음(r.jina.ai 경유), Google Cloud 공식 MCP 지원 목록(2026-12-03 갱신)에도 없음 — 목록의 `notebook` 엔드포인트는 Gemini Enterprise Agent Platform 의 툴셋으로, 같은 참조 문서의 노트북 런타임·실행 작업(`notebookRuntimes`·`notebookExecutionJobs`) API 쪽이고 Gemini Notebook 과는 다른 것임. 같은 목록의 Agent Search MCP(`discoveryengine.googleapis.com/mcp`)는 Gemini Notebook Enterprise API 와 호스트가 같지만 도구가 `search`·`conversational_search`·`list_engines` 셋뿐이라 노트북을 다루지 않음. 2026-11-24 GA 된 Google Workspace MCP 서버도 설정 가이드(2026-12-01 갱신)가 Claude 에 커스텀 커넥터로 붙이는 법까지 적지만, 지원 제품이 Gmail·Drive·Docs·Sheets·Slides·Calendar·Chat·Tasks·People API(정식으로 옮겨짐)와 Developer Preview(Classroom·Universal Search)뿐이라 Gemini Notebook 은 없음). 반대 방향으로 Gemini Notebook 채팅이 다른 앱을 불러 쓰는 "Connected apps"(웹만, 설정에서 앱마다 켜고 노트북마다 끔)가 도움말에 있으나, 붙일 수 있는 앱 목록은 로그인한 설정 화면에만 있어 클로드가 들어 있는지는 확인 못 함 — 공개 도움말에 앱 목록 없음 (2026-12-09). 커뮤니티 MCP 가 여럿 있음 — `PleasePrompto/notebooklm-mcp`(npm `notebooklm-mcp`, MIT): Patchright 로 실제 Chrome 을 띄워 구글 계정에 한 번 로그인하고 쿠키를 로컬 Chrome 프로필에 저장함. `jacob-bd/gemini-notebook-mcp-cli`(옛 이름 `notebooklm-mcp-cli`, 옛 주소는 넘어감. PyPI 는 여전히 `notebooklm-mcp-cli`, MIT, `nlm login`, MCP 서버 이름은 `gemini-notebook-mcp` 로 바뀜, Claude Desktop 용 `.mcpb` 확장도 냄): 브라우저 쿠키를 뽑아 **문서화 안 된 내부 API** 를 부름 — README 가 "언제든 바뀔 수 있고 Google 약관에 맞지 않을 수 있으니 개인·실험용으로만"이라고 적음. 인증은 둘 다 구글 계정 쿠키이고 API 키·OAuth 가 아님. 공식 프로그램 접근은 Google Cloud 의 **Gemini Notebook Enterprise API**(`discoveryengine.googleapis.com` v1alpha, `notebooks.create`·`audioOverviews.create` 등, Google Cloud 인증)뿐임 (원문 열어 봄)
- **확인한 날짜**: 2026-12-09

#### 무료·유료와 이용 조건

| 구분 | 조건 |
|---|---|
| 분류 | 부분 무료 — 무료 등급에 기한 없음. 상위 한도는 Google AI 구독이나 Workspace 에 묶여 팔리고 단독 판매 없음(기업용 Gemini Notebook Enterprise 만 라이선스로 따로 팜) |
| 개인 이용 | 무료로 가능함 (Google 계정만 있으면 가입, 동의 연령 이상) |
| 상업·업무 이용 | 개인 계정은 Google 서비스 약관(2026-07-30 시행)을 따르고, 이 약관에 업무 이용을 막는 조항은 없음 — 조직을 대신해 쓰려면 조직의 권한 있는 대표가 약관에 동의해야 한다는 조건과, 사업자 이용자에게만 붙는 면책(indemnify) 조항이 있음. 자격 있는 업무 계정은 Google Cloud(Workspace) 약관, 학교 계정은 Workspace for Education 약관, Google Cloud 로 쓰면 GCP/SecOps 약관을 따름 (원문 열어 봄) |
| 생성물의 상업적 이용 | Gemini Notebook 도움말과 Google 서비스 약관 모두 "Google 은 생성한 원작 콘텐츠의 소유권을 주장하지 않음"이라고 적음. 상업적 이용을 따로 허락하거나 금지하는 문구는 없음. 약관이 금지하는 것: 생성물로 ML 모델 개발, AI 생성물을 사람이 만든 것처럼 속이기. 올린 소스의 저작권 책임은 이용자에게 있음 (원문 열어 봄) |

- 워터마크: Veo·Omni·Nano Banana 로 만든 출력에는 보이지 않는 SynthID 가 늘 들어가고, 이미지·영상에는 보이는 워터마크가 붙음. Pro·Ultra 는 끌 수 있으나 **한국**·인도·베트남 거주자는 등급과 상관없이 자동으로 붙음 (원문 열어 봄)
- 특이점: 개인 계정의 내용은 기초 모델 학습에 직접 쓰이지 않지만, 👍/👎 피드백을 주면 그 대화(프롬프트·소스·출력, 노트북에 딸린 Gemini 채팅 포함)가 계정과 끊긴 채 사람 검토로 가고 최대 3년 보존됨. Workspace·Education·Google Cloud 계정은 사람 검토·학습 없음 (원문 열어 봄)
- 옛 "생성형 AI 추가 약관"은 2024-05-22 부터 일반 Google 서비스 약관에 흡수돼 더는 적용되지 않음 (원문 열어 봄)
- 이 절의 출처: [Privacy and Terms of Use in Gemini Notebook](https://support.google.com/gemininotebook/answer/17004255?hl=en) · [Google 서비스 약관](https://policies.google.com/terms?hl=en-US) · [Upgrade Gemini Notebook](https://support.google.com/gemininotebook/answer/16213268?hl=en) — 공식 (원문 열어 봄)

#### 요금과 등급별 권한
NotebookLM 은 따로 파는 요금제가 없고 Google AI 구독(Google One)에 딸려 옴. 요금은 미국 공식 가격표(gemini.google·one.google.com), 한도는 도움말 "Learn about Gemini Notebook's plans"(옛 제목 "Upgrade Gemini Notebook") 표 기준 (원문 열어 봄).

| 등급 | 월 요금 | 연 결제 시 | 할 수 있는 것 · 한도 |
|---|---|---|---|
| 무료 (Standard) | $0 | — | 노트북 100개, 노트북당 소스 50개(노트를 소스로 쓰는 것은 따로 500개). 소스 하나당 500,000 단어 또는 업로드 200MB(쪽수 제한 없음). 오디오·비디오 개요·Deep Research·슬라이드 등 Studio 기능은 무료에도 한도를 두고 있음 |
| Google AI Plus | $4.99 (400GB. 그 전 $7.99·200GB 는 Google 블로그 2026-01-27. 2026-06-08 인하라는 날짜만 기사) · 2 TB 판 $9.99 (Google One 요금제 쪽, 원문 열어 봄, r.jina.ai 경유) | 연 결제 플랜은 있음(Google One 도움말). 금액은 확인 못 함 — gemini.google 가격표는 월 요금만 싣고, Google One 결제 도움말은 "월·연 중 고를 수 있음"만 적고, Google One 요금제 쪽은 Monthly/Annual 토글과 "Save up to 16%"만 본문에 있음 (2026-12-09) | 노트북 200개, 노트북당 소스 100개(노트 소스 500개). "Google AI Plus 2 TB plan" 이 따로 있음 — 400GB 판 혜택 전부에 Meet·Calendar 프리미엄 기능 등을 더 얹음(Google One 도움말). 미국 Google One 요금제 쪽은 400GB 판 없이 이 2 TB 판을 $9.99 로 실음 |
| Google AI Pro | $19.99 (5TB) | $199.99/년 (Google One 가격표의 절약 계산기 "Annual ($199.99)", 2026-12-09 원문 HTML 에서 봄) | 노트북 500개, 노트북당 소스 300개(노트 소스 500개). 보이는 워터마크를 끌 수 있음(한국 제외) |
| Google AI Ultra (5×) | $99.99 (20TB. I/O 2026 신설) | 없음 — "Ultra plans are billed monthly only" (Google One 가격표의 절약 계산기, 2026-12-09 원문 HTML 에서 봄) | 노트북 500개, 노트북당 소스 500개(노트 소스 600개) (도움말의 "Ultra (20 TB Plan)" 칸) |
| Google AI Ultra (20×) | $199.99 (30TB. I/O 2026 에 $250 에서 인하) | 없음 — "Ultra 는 월 결제만" | 노트북 500개, 노트북당 소스 600개(노트 소스 600개) (도움말의 "Ultra (30 TB Plan)" 칸) |
| Gemini Notebook Enterprise | $9/라이선스 (최소 15개) | 1년 구독 가능, 금액은 확인 못 함 — 제품 페이지는 월 요금만 적고 Gemini Enterprise 가격 페이지(`cloud.google.com/gemini-enterprise/pricing`)는 여전히 본문이 404 (2026-12-09) | Google Cloud 콘솔로 구입, 구독당 15–5,000 라이선스. Google Cloud 문서(라이선스, 2026-12-03 갱신)는 머리에 "Gemini Notebook Enterprise is renamed to Gemini Notebook for business" 라고 적고 이 이름을 씀. 제품 페이지·요금제 도움말은 아직 "Gemini Notebook for enterprise" 로 적음 (2026-12-09). 무료 체험은 제품 페이지 "30일", 라이선스 문서 "14일 · 5,000 라이선스"로 공식끼리 어긋남. 산출물 한도는 도움말 "5배 이상", 제품 페이지 "오디오 개요·노트북·노트북당 소스 5배"(둘 다 무엇 대비인지 안 적음), VPC-SC·IAM, 사람 검토·학습 없음. 공식 API 는 이 판에만 있음. 도움말은 Gemini Enterprise Standard·Plus·Frontline 에도 들어 있다고 적고, gemini.google 의 Business 탭 소기업 칸은 Gemini Enterprise Business 대신 "Gemini with Google Workspace"(Workspace 묶음, $14/석/월부터, 최대 300석)로 바뀌었고 거기에 Gemini Notebook 이 들어 있다고 적음 (2026-12-09, 같은 쪽 FAQ 에는 Gemini Enterprise Business 이름이 남아 있음). 같은 탭은 Gemini Enterprise Standard/Plus($30/석/월부터, 영업 문의, 석 수 제한 없음)에 "Gemini Notebook for enterprise 의 기업 규정 준수 기능"이 들어 있다고 적음 |
| Workspace 포함분 | Workspace 요금에 포함, 따로 없음 | — | 업무·학교 계정 도움말 표가 Standard · Standard · More · Higher · Expanded · Highest 여섯 칸으로 가름. 맨 앞 칸(기업 보안 없는 표준)은 Business Base·Essentials Starter·Workspace Individual·G Suite·Cloud Identity·Chrome Enterprise·Android Enterprise 로, 핵심 서비스가 아니라 추가 서비스로 쓰는 판임. Business Starter·Enterprise Essentials(Plus)·Frontline(Starter/Standard/Plus)·Nonprofits·Education Fundamentals/Standard 는 핵심 서비스로 표준 한도, Education Plus·Teaching and Learning 애드온은 한 단계 위(More), Business Standard/Plus·Enterprise Standard/Plus·옛 Gemini for Business/Enterprise(더는 안 팖)·Google AI Pro for Education 은 그 위(Higher), AI Expanded Access 가 그다음(Expanded), AI Ultra Access 가 맨 위(Highest). 모두 사람 검토·학습 없음. 이 도움말 표는 개인 계정과 달리 아직 하루 고정 한도로 적음 — Standard·More·Higher·Expanded·Highest 순으로 노트북 100·200·500·500·500, 노트북당 소스 50·100·300·400·600, 채팅 50·200·500·1K·5K/일, 오디오 개요 3·6·20·40·200/일, 비디오 개요 같은 수(시네마틱 Higher 2·Expanded 4·Highest 20/일), 보고서·플래시카드·퀴즈·마인드맵 10·20·100·200·1K/일, Deep Research 월 10·일 3·20·30·200. 데이터 표·인포그래픽·슬라이드는 숫자 없이 Limited 부터 Highest 까지 단계로만 적고, 슬라이드 길이 조절은 Highest 만 (원문 열어 봄) |

사용량 한도 (2026-09-02 부터 바뀜)
- **2026-09-02 이전**: 하루 고정 한도(24시간마다 초기화). 무료·Plus·Pro·Ultra 5×·Ultra 20× 순으로 채팅 50·200·500·2.5K·5K, 오디오 개요 3·6·20·100·200, 비디오 개요도 같은 수(시네마틱은 Pro 2·Ultra 10·20), 보고서·플래시카드·퀴즈·마인드맵 10·20·100·500·1K, Deep Research 무료 월 10·Plus 3·Pro 20·Ultra 75·200. 지난 숫자임 — 2026-12-09 의 개인 요금제 도움말 한도 표에도 노트북 수·소스 수 두 줄만 있고 이 일일 숫자는 없음 (원문 열어 봄)
- **2026-09-02 이후**: 개인 계정(웹·모바일)은 계산량 기준 한도로 바뀜. 질문 난이도·모델·기능·대화 길이·소스 수에 따라 깎이고, **5시간마다 차오르되 주간 상한**이 있음. 한도에 닿으면 비디오 개요·슬라이드 등을 "나중에 생성"으로 미뤄 둘 수 있음(웹만) (원문 열어 봄)
- 등급별 배수는 도움말에 있음: 무료 standard · Plus 2배 · Pro 4배 · Ultra 는 **Pro 의** 5배 또는 20배(구독에 따라). 새 체계에서 오디오·비디오 개요(시네마틱 포함)를 몇 개 만들 수 있는지는 확인 못 함 — 한도·오디오·비디오 도움말 어디에도 숫자가 없고, Google One 비교표도 More · Expanded · Higher · Highest 로만 적음 (2026-12-09). 개수 대신 Studio 생성 화면 아래에 예상 사용량을 막대로 보여 줌(도움말, 원문 열어 봄)
- 도움말 요금제 표의 나머지 줄: 고급 공유(Advanced Sharing)는 유료 등급만, 맞춤 채팅(Custom Chat)·분석(Analytics)은 무료 포함 모두. Gemini 모델 접근은 무료·Plus "Access" · Pro "Higher" · Ultra 둘 "Highest". 새 기능 먼저 쓰기는 무료 Standard · Plus Early · Pro·Ultra Priority (원문 열어 봄)
- 소스를 처음 넣을 때 자동으로 한 번 만들어지는 보고서·플래시카드·인포그래픽·슬라이드·오디오·비디오 개요는 한도에 안 듦 (도움말, 원문 열어 봄)

#### 클로드로는 못 하는 것
- **오디오 개요**: 넣은 자료를 두 진행자가 대화하는 팟캐스트 형식 음성으로 만들고(형식은 Deep Dive 기본 · 한 사람이 2분 안에 요점만 말하는 Brief · 두 진행자가 글을 평가하는 Critique · 찬반 토론 Debate 넷, 80개 넘는 언어, 길이 조절 중 Longer 는 영어만), 중간에 끼어들어 질문하는 대화형 모드가 있음(영어만, 새로 만든 개요에서만, 공유 링크로 받은 사람은 못 씀). 클로드는 음성 파일을 만들지 않음
- **비디오 개요**: 자료로 내레이션이 붙은 영상을 만들어 줌. 형식은 Cinematic · Explainer · Short(약 60초) 셋이고, 시네마틱은 18세 이상·영어만 됨. 채팅이나 Studio 에서 "제작 노트(producer notes)"를 먼저 받아 고친 뒤 최종 렌더링하는 공동 제작(슬라이드는 "개요 노트(outline notes)")은 모든 등급에서 됨 — Workspace Updates(2026-10-21)가 모든 Workspace·Workspace Individual·개인 계정에 2026-10-16 부터 최대 15일에 걸쳐 푼다고 적고, 비디오·슬라이드 도움말에서도 "Google AI Ultra 가입자만" 문구가 빠짐 (원문 열어 봄, 2026-11-21). 나중에 생성으로 미루면 이 검토 단계 없이 만들어짐. 슬라이드는 PDF·PPTX 로 내려받고 18세 이상만 됨(도움말). 클로드는 영상을 만들지 않음
- **만화 만들기**: 2026-12-08 부터 Studio 패널의 "Comic" 으로 노트·아이디어를 Nano Banana 3 그림의 만화로 만들어 줌. 그림체·언어·형식·길이를 고르고 "Revise" 로 고침, 웹·안드로이드·iOS 에서 됨. 등급·지역 조건은 글에 안 적힘 (Google 블로그, 원문 열어 봄). 클로드는 그림을 만들지 않음
- **노트북 단위 공유와 동기화**: 노트북을 링크로 남과 공유하고, Gemini 앱의 노트북과 양방향 동기화함. Google 검색 AI 모드에도 노트북이 저절로 뜸 — 영어만, EEA 제외, AI 모드 채팅은 다른 앱과 동기화 안 되고 AI 모드에서는 Studio 산출물을 못 만듦(도움말, 원문 열어 봄. 풀린 날짜는 안 적힘). 구글 문서·슬라이드 소스를 넣으면 원본과 다시 맞출 수 있음. Gemini 앱 채팅에서도 `@Gemini Notebook` 으로 노트북을 만들고 소스·노트를 넣고 노트북 내용으로 답을 받음 — Gemini 앱의 Connected App, 2026-10-23 부터 모든 Workspace·개인 계정, EEA 는 기본 꺼짐 (Workspace Updates, 원문 열어 봄)
- **유튜브 영상을 소스로 바로 넣기**: 링크만 주면 그 영상의 자막 텍스트를 가져와 근거로 답함. 자막(자동 생성 포함)이 있는 공개 영상만 되고, 올라온 지 72시간이 안 됐거나 자막이 없으면 실패할 수 있음(도움말). 클로드는 유튜브 링크의 영상 내용을 직접 읽지 못함
- **Play 북 전자책·교과서를 소스로 넣기**: Google Play 에서 산 전자책(대상 도서, 글만)과, 2026-10-29 부터 미국·인도 제공처(OpenStax · Open Textbook Library · S Chand Publishing 등)의 교과서 수백 권을 "Add sources → Textbooks" 에서 무료로 넣어 인용 달린 답을 받음 (블로그·소스 도움말, 원문 열어 봄). 클로드는 산 전자책 서재에 붙지 못함
- **노트북당 최대 300–600개 소스를 한꺼번에 근거로 삼기**: 소스 하나 500,000 단어까지. 클로드 프로젝트는 컨텍스트 창에 들어가는 만큼(넘으면 검색 방식) 다룸
- 참고: 마인드맵·퀴즈·플래시카드·보고서는 클로드도 글이나 아티팩트로 만들 수 있으므로 "못 하는 것"이 아니라 "버튼 하나로 되는 것" 차이임. 2026-11-24 부터 플래시카드가 소스의 그림을 자동으로 넣고, 복습 때 스톱워치를 켤 수 있고, 모바일 앱에서 복습 알림을 예약할 수 있게 됨 — 모든 Workspace·Workspace Individual·개인 계정 (Workspace Updates, 원문 열어 봄). 이 중 폰으로 오는 복습 알림은 클로드에 없음. 2026-11-16 부터 채팅에서 "make me a site" 로 소스를 인터랙티브 사이트(설명 페이지·대시보드·할 일 추적)로 만들어 새 탭으로 열거나 공유할 수 있게 됐으나(웹, 18세 이상, Workspace 포함, 모바일은 곧 — Google 블로그, 원문 열어 봄), 클로드의 아티팩트로도 되는 일이라 여기에 안 넣음

#### 라이선스
- 서비스는 Google 의 독점 SaaS
- 공식 오픈소스 부분 없음. 커뮤니티 MCP `PleasePrompto/notebooklm-mcp`·`jacob-bd/gemini-notebook-mcp-cli`(옛 `notebooklm-mcp-cli`) 는 MIT(LICENSE 원문 확인, 2026-12-09). 이들은 내부 API·브라우저 자동화를 씀 — Google 서비스 약관은 "robots.txt 등 기계가 읽는 지시를 어기는 자동 접근"과 리버스 엔지니어링을 금지하지만, 이 두 도구가 그에 걸리는지는 확인 못 함 — 약관이 개별 도구를 다루지 않아 법적 판단이 필요함 (2026-12-09)

#### 출처
- [NotebookLM is now Gemini Notebook — Google 블로그, 2026-07-16](https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/) — 공식 (원문 열어 봄)
- [Google Workspace Updates: NotebookLM is now Gemini Notebook (2026-07)](https://workspaceupdates.googleblog.com/2026/07/notebooklm-now-gemini-notebook.html) — 공식 (원문 열어 봄)
- [We're introducing flexible usage limits for Gemini Notebook — Google 블로그, 2026-08-28](https://blog.google/innovation-and-ai/products/gemini-notebook/new-flexible-usage-limits/) — 공식 (원문 열어 봄)
- [Use Gemini Notebook in AI Mode — 도움말](https://support.google.com/gemininotebook/answer/17513891?hl=en) — 공식 (원문 열어 봄)
- [Manage your Gemini Notebook usage limits — 도움말](https://support.google.com/gemininotebook/answer/17670842?hl=en) — 공식 (원문 열어 봄)
- [Learn about Gemini Notebook's plans (옛 제목 Upgrade Gemini Notebook) — 도움말](https://support.google.com/gemininotebook/answer/16213268?hl=en) — 공식 (원문 열어 봄)
- [Audio Overviews — 도움말](https://support.google.com/gemininotebook/answer/16212820?hl=en) · [Video Overviews — 도움말](https://support.google.com/gemininotebook/answer/16454555?hl=en) · [소스 넣기 — 도움말](https://support.google.com/gemininotebook/answer/16215270?hl=en) — 공식 (원문 열어 봄)
- [Google AI Plus 혜택 — Google One 도움말](https://support.google.com/googleone/answer/16882689?hl=en) · [Google AI Plus 결제 — Google One 도움말](https://support.google.com/googleone/answer/16548195?hl=en) — 공식 (원문 열어 봄)
- [Google AI Plus is now available everywhere — Google 블로그, 2026-01-27](https://blog.google/products-and-platforms/products/google-one/google-ai-plus-availability/) — 공식 (원문 열어 봄. 인하 전 $7.99·200GB 의 출처)
- [Use Gemini Notebook with a work or school Google account — 도움말](https://support.google.com/gemininotebook/answer/16337734?hl=en) — 공식 (원문 열어 봄)
- [Frequently asked questions — Gemini Notebook 도움말](https://support.google.com/gemininotebook/answer/16269187?hl=en) — 공식 (원문 열어 봄)
- [Privacy and Terms of Use in Gemini Notebook — 도움말](https://support.google.com/gemininotebook/answer/17004255?hl=en) — 공식 (원문 열어 봄)
- [Google 서비스 약관 (2026-07-30 시행)](https://policies.google.com/terms?hl=en-US) — 공식 (원문 열어 봄)
- [Generative AI Additional Terms of Service (2024-05-22 부터 적용 안 됨)](https://policies.google.com/terms/generative-ai?hl=en-US) — 공식 (원문 열어 봄)
- [Google One plans & pricing (미국)](https://one.google.com/about/plans?hl=en&gl=US) — 공식(원문 열어 봄, r.jina.ai 경유. AI Plus 2 TB $9.99 의 출처. 직접 받은 HTML 은 구조화 데이터의 2 TB 칸 $9.99 와 금액만 겹치고, 헤드리스로는 카드가 안 그려짐)
- [Google AI Plans — Gemini 가격표 (미국)](https://gemini.google/us/subscriptions/?hl=en) — 공식 (원문 열어 봄)
- [Google AI plans — Google One](https://one.google.com/about/google-ai-plans/?hl=en&gl=US) — 공식(헤드리스 렌더링. 비교표 값 일부는 스크립트로 그려져 HTML 에 없음)
- [Everything new in our Google AI subscriptions, fresh from I/O 2026 — Google 블로그, 2026-05-19](https://blog.google/products-and-platforms/products/google-one/google-ai-subscriptions/) — 공식 (원문 열어 봄)
- [Gemini Notebook for enterprise — Google Cloud](https://cloud.google.com/gemini-enterprise/gemini-notebook) — 공식 (원문 열어 봄)
- [Get licenses for Gemini Notebook for business (옛 이름 Gemini Notebook Enterprise) — Google Cloud 문서](https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs/set-up-licensing) — 공식 (원문 열어 봄)
- [Create and manage notebooks (API) — Gemini Notebook Enterprise](https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs/api-notebooks) — 공식 (원문 열어 봄)
- [How to shape your slides and videos with Gemini Notebook — Google 블로그, 2026-10-19](https://blog.google/innovation-and-ai/products/gemini-notebook/co-create-slides-videos/) — 공식 (원문 열어 봄. 공동 제작을 모든 사용자에게 푼다는 출처)
- [Gain more creative control over Slide Decks and Video Overviews — Google Workspace Updates, 2026-10-21](https://workspaceupdates.googleblog.com/2026/10/gain-more-creative-control-over-slide-Decks-and-Video-Overviews-in-Gemini-Notebook.html) — 공식 (원문 열어 봄. 공동 제작 대상·배포 일정)
- [Take actions on your notebooks from Gemini Notebook directly in the Gemini app — Google Workspace Updates, 2026-10-23](https://workspaceupdates.googleblog.com/2026/10/take-actions-on-your-notebooks-from-Gemini-Notebook-directly-in-the-Gemini-app.html) — 공식 (원문 열어 봄)
- [New study enhancements for Flashcards in Gemini Notebook — Google Workspace Updates, 2026-11-24](https://workspaceupdates.googleblog.com/2026/11/new-study-enhancements-for-flashcards-in-Gemini-Notebook.html) — 공식 (원문 열어 봄)
- [Gemini Notebook makes hundreds of textbooks available — Google 블로그, 2026-10-29](https://blog.google/innovation-and-ai/products/gemini-notebook/new-access-textbooks/) — 공식 (원문 열어 봄)
- [Transform notes, research, and sources into interactive sites with Gemini Notebook — Google 블로그, 2026-11-16](https://blog.google/innovation-and-ai/products/gemini-notebook/interactive-sites/) — 공식 (원문 열어 봄)
- [Create comics with Gemini Notebook — Google 블로그, 2026-12-08](https://blog.google/innovation-and-ai/products/gemini-notebook/comic/) — 공식 (원문 열어 봄)
- [Generate Slide Decks — 도움말](https://support.google.com/gemininotebook/answer/16757456?hl=en) — 공식 (원문 열어 봄)
- [Supported products — Google Cloud MCP (2026-12-03 갱신)](https://docs.cloud.google.com/mcp/supported-products) — 공식 (원문 열어 봄. Gemini Notebook 서버 없음) · [Agent Search MCP reference](https://docs.cloud.google.com/generative-ai-app-builder/docs/reference/mcp) — 공식 (원문 열어 봄. `discoveryengine` MCP 도구는 검색 셋뿐) · [Gemini Enterprise Agent Platform MCP reference](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/mcp) — 공식 (원문 열어 봄. `notebook` 툴셋의 정체)
- [Use & manage connected apps in Gemini Notebook — 도움말](https://support.google.com/gemininotebook/answer/18784282?hl=en) — 공식 (원문 열어 봄)
- [MCP servers, CLI, standardized usage tiers now available — Google Workspace Updates, 2026-11-24](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html) · [Configure the Google Workspace MCP servers — Google Workspace 개발자 가이드 (2026-12-01 갱신)](https://developers.google.com/workspace/guides/configure-mcp-servers) — 공식 (원문 열어 봄. 지원 제품에 Gemini Notebook 없음)
- [Official NotebookLM MCP Server · Issue #19 · google/mcp](https://github.com/google/mcp/issues/19) — 제3자 (요청 이슈. 2026-12-09 에 Open, 2026-02-02 에 열림 — github.com 이 막혀 r.jina.ai 경유로 봄)
- [PleasePrompto/notebooklm-mcp](https://github.com/PleasePrompto/notebooklm-mcp) — 제3자 (README 는 r.jina.ai 경유, LICENSE 원문 봄)
- [jacob-bd/gemini-notebook-mcp-cli](https://github.com/jacob-bd/gemini-notebook-mcp-cli) — 제3자 (README 는 r.jina.ai 경유, LICENSE 원문 봄. 옛 주소 `jacob-bd/notebooklm-mcp-cli` 는 여기로 넘어감)
- [Google AI Plus gets price drop to $4.99 — 9to5Google, 2026-06-08](https://9to5google.com/2026/06/08/google-ai-plus-price-drop/) — 제3자 (원문 열어 봄. 인하 날짜의 출처)

### Firecrawl
[<kbd>↑ 목차</kbd>](#목차) [<kbd>☰ 한눈에 보기</kbd>](#한눈에-보기) [<kbd>← NotebookLM</kbd>](#notebooklm-2026-07-16-부터-gemini-notebook) [<kbd>Higgsfield →</kbd>](#higgsfield)

- **역할**: 수집
- **한 줄**: 웹페이지·사이트 전체를 긁어 LLM 이 읽기 좋은 마크다운이나 스키마에 맞춘 JSON 으로 돌려주는 웹 데이터 API. 검색·크롤·사이트맵·브라우저 조작·변경 감시까지 한 API 로 함
- **클로드와 잇는 법**: 두 갈래 다 공식임
  - **claude.ai 공식 커넥터** — Anthropic 디렉터리 등재(페이지에 "Anthropic verified", 2026-07 추가). 로그인(OAuth)으로 붙이고 팀을 골라 승인함. 도구는 13개로 고정: `firecrawl_search`·`firecrawl_developer_search`·`firecrawl_gov_search`·`firecrawl_research_*` 4개(논문 검색·읽기·인용 추적)·`firecrawl_find_tools`·`firecrawl_scrape`(이 둘이 Alexandria 카탈로그를 찾고 실행함)·`firecrawl_search_feedback`·`firecrawl_agent`·`firecrawl_agent_status`·`firecrawl_agent_activity`(2026-11-17 확인 — 2026-11-05 에는 agent 3개 없이 10개). 검색 전용 엔드포인트 `https://mcp.firecrawl.dev/v2/mcp-search` 가 이 목록을 받치는데, README 는 이 엔드포인트를 12개(`firecrawl_search_feedback`·agent 3개는 없고 보강 도구 `people_company_search`·`people_company_enrich` 와 채용 공고 도구 `jobs_search` 는 있음 — 2026-11-11 에는 11개)라 적어 커넥터 페이지와 어긋남. `firecrawl_agent_activity` 는 README 에 아예 안 나옴 (원문 열어 봄, 2026-11-17). 커넥터 설명문은 브라우저 조작·여러 페이지 크롤·변경 감시·크레딧 확인도 한다고 적지만 도구 목록에는 크롤·맵 도구가 없음
  - **공식 MCP 서버** `firecrawl/firecrawl-mcp-server`(npm `firecrawl-mcp` v3.43.1, 2026-12-10 게시). 원격 `https://mcp.firecrawl.dev/v2/mcp` — 키 없이도 `scrape`·`search`·`parse` 3개는 속도 제한을 걸고 무료로 됨. 전체 도구(기본 34개 — README "lists 34 tools when the full profile registers with default settings", 2026-11-11 에는 29개. "Enrich Tools" 절의 `people_company_search`·`people_company_enrich` 는 Apollo·FullEnrich·People Data Labs·Data Legion 으로 인물·회사를 찾고 보강함. "Jobs Tool" 절의 `jobs_search` 는 채용 공고를 찾고 아직 열려 있는지 알려 줌(호출당 `max_credits` 기본 200). 엔드포인트 피드백 도구 `firecrawl_feedback` 도 목록에 있음. Alexandria 는 이 묶음에서 `alexandria_library_search`(카탈로그를 파일 시스템처럼 셸 명령으로 훑고 계약을 읽음)·`alexandria_library_read`(한 번에 능력 10개까지 실행)로 부르고, `firecrawl_find_tools` 는 목록에서 빠졌지만 옛 호출에는 답함 — 커넥터의 고정 목록은 옛 도구 그대로. v3.43.1 에서 상점 상품 검색·상점별 판매가 비교 도구 `shopping_search`(호출당 5 크레딧, 검색 전용 엔드포인트에는 없음)가 더해졌는데 README 의 "34 tools" 숫자는 그대로임 (README 원문 열어 봄, 2026-12-11))는 `https://mcp.firecrawl.dev/v2/mcp-oauth` 로 OAuth 로그인(`fco_…` 액세스 토큰)하거나 `Authorization: Bearer <FIRECRAWL_API_KEY>` 헤더로 붙임. 로컬은 `env FIRECRAWL_API_KEY=… npx -y firecrawl-mcp`, 자체 호스팅 본체를 쓰면 `FIRECRAWL_API_URL` 을 주고 키는 생략 가능
  - Claude Code 에서 `claude mcp add --web firecrawl https://mcp.firecrawl.dev/v2/mcp-search` 로 claude.ai 계정에 커넥터로 붙이면 채팅·데스크톱·Claude Code 가 로그인 하나로 같이 씀. claude.ai 유료 등급 로그인이 필요하고 Team·Enterprise 는 Owner 승인이 필요할 수 있음 (MCP README, 원문 열어 봄, 2026-12-11)
  - Claude Code 용 공식 플러그인 `firecrawl/firecrawl-claude-plugin` 도 있음. 2026-02-13 발표, `claude plugin install firecrawl@claude-plugins-official` 로 깔고 `/firecrawl:setup` 에서 API 키를 넣음. 명령은 `/firecrawl:scrape`·`crawl`·`search`·`map`·`agent` (자사 홍보 블로그, 원문 열어 봄)
  - 로컬판 Firecrawl Local(2026-11-18)은 `firecrawl-local init` 으로 Claude Code·Claude Desktop 에 MCP 서버로 붙음 — 아래 `클로드로는 못 하는 것`
- **확인한 날짜**: 2026-12-11

#### 무료·유료와 이용 조건

| 구분 | 조건 |
|---|---|
| 분류 | 부분 무료 + 자체 호스팅 무료 |
| 개인 이용 | 클라우드 Free(매달 1,000 크레딧, 카드 불필요) 또는 자체 호스팅으로 가능함. API 키 없이도 Scrape·Search·Interact 와 논문·개발자·정부 검색은 IP 당 하루 요청 수·크레딧 상한 안에서 무료로 됨 (공식, 원문 열어 봄) |
| 상업·업무 이용 | 자체 호스팅은 AGPL-3.0 이라 상업 이용이 되지만, **고쳐서 네트워크 서비스로 내놓으면 수정본 소스를 공개할 의무**가 있음 (공식, LICENSE 원문 확인). 클라우드 약관(2026-10-07 개정)은 등급을 가르지 않고 금지 행위에 "Firecrawl 이 명시적으로 허락한 경우 말고는 상업 목적 이용"을 둠 — 무엇이 명시적 허락인지는 약관에 정의가 없음. 무료 등급만 따로 막는 조항은 없음. 가격표상 DPA(데이터 처리 계약)는 Standard 이상만 표준 DPA 에 서명해 줌(Free·Hobby 는 없음). 같은 pricing.md 의 설명 문단은 "we countersign one on a paid plan" 이라 적어 유료인 Hobby 를 두고 원문끼리 어긋남 (공식, 원문 열어 봄, 2026-11-11) |
| 생성물의 상업적 이용 | 약관에 긁어 온 출력의 권리를 정한 조항은 없음. "사용자가 올린 콘텐츠는 사용자 것"이라고만 하고, 제3자 콘텐츠의 정확성·적법성은 보증하지 않으며 법 준수와 제3자 청구 배상은 사용자 몫으로 둠 (공식, 원문 열어 봄). 출력은 긁어 온 웹 데이터라 권리는 원 사이트의 저작권·약관에 달림 |

- 특이점: 클라우드판이 오픈소스판보다 기능이 많음. 자체 호스팅 기본 구성에는 봇 우회 엔진(Fire-engine)이 없어 따로 띄워야 하고, 스크린숏·페이지 조작도 Fire-engine 이 있어야 됨. Agent·Browser·Interact·피드백과 product·menu·audio·video 형식은 클라우드를 쓰라고 하고, Alexandria 는 자체 호스팅에 없음 (자체 호스팅 가이드·README, 공식, 원문 열어 봄)
- 약관은 환불이 없다고 적음 — 해지하면 그 결제 주기 끝까지 쓰고 끝남. 예외로 Firecrawl 이 서비스를 더는 제공할 수 없게 되면 안 쓴 몫을 일할 환불한다고 둠 (약관 6.e, 원문 열어 봄)
- Alexandria 제공자 데이터는 제공자별 약관([Third-Party Data Terms](https://www.firecrawl.dev/terms/third-party-data), 일반 조항 v2.1.0 · 시행일 표기 2026-09-21)을 따름. 일부 제공자는 권한 있는 사용자가 따로 받아들여야 열리고, 제공자 약관이 바뀌면 그 뒤 요청부터 적용됨 (공식, 원문 열어 봄)
- 이 절의 출처: [firecrawl/firecrawl LICENSE · README](https://github.com/firecrawl/firecrawl) — 공식 (원문 확인) · [Terms of Service — Firecrawl](https://www.firecrawl.dev/terms-of-service) — 공식 (원문 열어 봄) · [Pricing — Firecrawl](https://www.firecrawl.dev/pricing) — 공식 (원문 열어 봄) · [Rate Limits — Firecrawl Docs](https://docs.firecrawl.dev/rate-limits) — 공식 (원문 열어 봄)

#### 요금과 등급별 권한
가격표 원문(시행일 2026-09-04, USD)과 billing·rate-limits 문서 원문으로 확인함. 연 결제 할인은 Hobby·Standard·Growth 16.7%, Scale 20%.

| 등급 | 월 요금 | 연 결제 시 | 할 수 있는 것 · 한도 |
|---|---|---|---|
| Free | $0 | — | **매달 1,000 크레딧**(카드 불필요, 안 넘어감). 동시 브라우저 2. 분당 요청 /scrape·/map·/search 10, /crawl·/agent·/interact 2. 종량 충전 없음 — 다 쓰면 다음 달까지 HTTP 402. 지원은 커뮤니티 |
| Hobby | $19 | $16/월 ($190/년) | 5,000 크레딧/월. 동시 브라우저 5. 분당 100 / 20 |
| Standard | $99 | $83/월 ($990/년) | 100,000 크레딧/월. 동시 브라우저 25. 분당 500 / 100 |
| Growth | $399 | $333/월 ($3,990/년) | 500,000 크레딧/월. 동시 브라우저 50. 분당 5,000 / 1,000. Slack 지원 |
| Scale | $749 | $599/월 ($7,190/년) | 1,000,000 크레딧/월. 동시 브라우저 100. 분당 10,000 / 2,000. 안 쓴 크레딧 1개월 이월. 청구서 결제 가능 |
| Enterprise | 협의 | 협의 | 크레딧·동시 실행 맞춤, 전담 지원·SLA, 대량 할인, 데이터 무보존(ZDR), SSO·SCIM, API 키별 형식·엔드포인트·IP 제한, 고정 송신 IP |

- 분당 요청의 앞 숫자는 /scrape·/map·/search, 뒤 숫자는 /crawl·/agent (batch scrape 는 crawl 한도, extract 는 agent 한도를 같이 씀). 한도는 팀 단위라 키가 여럿이어도 같이 셈
- /interact(브라우저 세션 시작)는 따로 셈: 분당 Free 2 · Hobby 20 · Standard 100 · Growth 1,000 · Scale 1,500 — Scale 만 crawl 한도(2,000)보다 낮음. 대기열에 둘 수 있는 작업은 Free–Standard 50,000 · Growth 100,000 · Scale 200,000+ (가격표·rate-limits 문서, 원문 열어 봄)
- 크레딧 이월: 가격표는 "Scale 1개월 · Enterprise 맞춤"이라 하고, billing 문서는 "**연 결제** Scale 1개월 · 연 결제 Enterprise 2개월"이라 함. 월 결제 Scale 도 이월되는지는 두 원문이 다르게 읽힘
- 종량 충전(pay-as-you-go)은 유료 등급만. $5 단위로 Hobby 1,000 · Standard 2,000 · Growth 2,500 · Scale 5,000 크레딧. 월 상한을 정할 수 있고 0 이면 꺼짐. 산 크레딧은 해지하면 사라짐
- 종량 충전을 켜 두면 잔액 0 에서 바로 끊지 않고 결제가 정산되는 동안 여유분만큼 더 씀: Hobby 1,500 · Standard 30,000 · Growth 150,000 · Scale 600,000. 남는 크레딧이 아니라 완충임 (billing 문서, 원문 열어 봄)
- 업그레이드는 그날 새 등급 전액을 청구하고(일할 계산 없음) 결제 주기가 다시 시작됨. 쓰던 등급의 남은 크레딧은 넘어옴. 다운그레이드는 다음 갱신일에 적용되고 남은 기간은 돌려주지 않음 (billing 문서, 원문 열어 봄)
- API 키마다 하루·주·월 크레딧 지출 상한을 걸 수 있음(등급 언급 없음). 종량 충전의 월 상한은 $5 단위로 낮출 수 있고, 손으로 산 크레딧은 이 상한에 안 들어감 (billing 문서, 원문 열어 봄)
- billing 문서는 "Scrape, crawl, map, search, extract, batch scrape, interact and monitor all work on the free plan" 이라 적음 — 핵심 엔드포인트를 막는 등급은 없고 한도만 다름. 위협 차단·SIEM 로그·ZDR 검색은 등급이 아니라 팀 단위로 켬 (원문 열어 봄)
- PII 가리기는 모든 등급에서 됨(옵션당 +4 크레딧). 한 조직에 팀 여럿은 Growth 이상에서 지원팀에 요청 (가격표, 원문 열어 봄)
- AWS Marketplace·Google Cloud Marketplace 로도 살 수 있음(비공개 오퍼, 2026-10-19 Google Cloud 출시). 가격은 영업 협의 (가격표 FAQ·changelog, 원문 열어 봄)
- **Firecrawl for Startups**(2026-11-30): 연 결제 등급만(기존 고객 포함) 그 등급 월 크레딧의 2배를 1년 동안 줌(예: Standard 100k → 200k). 더 받는 크레딧은 월 $2.5k · 연 $30k 어치까지. 조건은 투자 $10M 미만 · 50명 미만 · 설립 5년 미만이고, YC 회사는 따로 있는 YC 딜을 받음. Slack Connect 채널도 열어 줌. 가격표에는 안 나옴 (startups 페이지·changelog, 원문 열어 봄)

크레딧 단가 (공식 가격표·billing 문서, 원문 열어 봄 — 모든 등급 같음)
- Scrape·Crawl: 페이지당 1. Monitor: 페이지·검사당 1, 판정(judge)을 켜면 바뀐 페이지마다 +1. 결정적 추출(deterministic-extraction) 엔진을 쓰면 그 대신 페이지·검사당 7 고정 — 가격표(HTML·pricing.md 요약 문단)에만 있고 billing·monitoring 문서에는 없음 (원문 열어 봄, 2026-12-11)
- Map: 호출당 1 — billing 문서·가격표 HTML·pricing.md 요약 문단이 모두 "per call" (원문 열어 봄, 2026-12-11)
- Search: 결과 10개당 2 (11개면 4). MCP 의 `firecrawl_search_feedback` 으로 쓴 결과를 알려 주면 1 크레딧을 돌려줌. 돌려받는 양은 팀당 UTC 하루 기본 100 크레딧까지(`dailyRefundCap`) (MCP README, 원문 열어 봄). Alexandria 결과에 `firecrawl_feedback`(endpoint `alexandria`)으로 피드백을 주면 평가와 상관없이 1 크레딧을 돌려줌 — 마지막 Alexandria 호출 뒤 20분 안에만 받고, UTC 하루 사이트당 10 · 팀당 100 크레딧까지임 (Alexandria 문서, 원문 열어 봄)
- 추가 옵션은 겹쳐 붙음: JSON 형식 +4, question·highlights·audio·video 형식 +4, PII 가리기 +4, 프롬프트 주입 검사 +4, 데이터 무보존(ZDR) +1, PDF 페이지당 +1. 예: JSON + ZDR = 6, JSON + PII = 9
- Enhanced(스텔스) 프록시: 추가 0 — 기본 요청과 같은 1. 2025-05-08 부터 5 였다가 2026-08-17 부터 다시 1 이 됨 (changelog)
- Browser·Interact: 브라우저 1분당 2(코드로만 조작) 또는 7(프롬프트로 조작), 최소 1분. 데이터 무보존(ZDR) 세션은 1분당 +2(코드만 4 · 프롬프트 9) (billing 문서, 원문 열어 봄)
- Agent(미리보기): 하루 5회 무료, 그 뒤 작업량에 따라 크레딧("dynamic"). `maxCredits` 로 상한을 걸 수 있음 — 안 주면 2,500 이고, 무료 요청은 2,500 을 넘지 못함(MCP README, 원문 열어 봄). 정확한 단가는 원문에도 없음 — 가격표는 "agent tokens 에 따른 dynamic" 이라고만 적음. 모든 실행이 spark-2 로 가고, 옛 Spark-1 단가 문구는 문서에서 빠짐 (2026-12-11)
- Parse(파일 올려 읽기): PDF 페이지당 1, `parsers: []` 로 파싱 없이 받으면 1 고정 (parse 문서, 원문 열어 봄). 2026-12-03 changelog 는 "MCP 파일 모드는 파일 통째로 1 크레딧 — 평균 PDF(42페이지)보다 42배 쌈"이라 적지만 parse·billing 문서와 가격표에는 이 단가가 없어 원문끼리 어긋남 (원문 열어 봄, 2026-12-05)
- Research Index 논문 엔드포인트(`search_papers`·`read_paper` 등)와 단백질 조회(`/search/research/proteins`): 무료
- 두 무료 색인(Research·Gov)도 팀당 색인마다 하루 호출 한도가 있음: Free·Hobby·Standard 1,000 · Growth 2,000 · Scale·Enterprise 무제한, UTC 00:00 초기화. 분당은 모든 등급에서 `/search/gov` 300 · 논문 엔드포인트 100. 키 없이 부르면 IP 당 Free 한도를 받음 (rate-limits 문서, 원문 열어 봄)
- Government & Legal Index 검색(`/search/gov`): 무료, 크레딧 안 빠짐. 키 없이도 되고 키를 넣으면 속도 한도가 올라감 (Gov 문서, 원문 열어 봄)
- Alexandria(데이터 제공자 카탈로그): 도구 찾기·계약 읽기는 무료, 실행은 도구마다 붙은 가격만큼 크레딧이 빠짐 — 고정 단가표는 없음. 로그인(인증)이 있어야 되고, 제공자에 따라 조직 관리자가 그쪽 약관을 먼저 받아들여야 함. 등급 제한은 문서에 없음 (Alexandria 문서·changelog, 원문 열어 봄)
- x.com·twitter.com 글·프로필: xAI 검색 도구를 거쳐 요청당 5 (기본 1 대신). JSON 을 붙이면 9 (billing 문서, 원문 열어 봄)
- LinkedIn 인물·회사 페이지: 제공자가 차례로 답하고(설정이 없으면 Data Legion → FullEnrich → EnrichLayer → HarvestAPI) 그 값을 냄(기본 1 대신) — 인물·회사 각각 Data Legion 기본 5·10 / 프리미엄 40·40 · FullEnrich 10·10 · Apollo 11·11. 어느 제공자에도 기록이 없으면 0. 다른 소셜 주소도 제공자가 답함: LinkedIn 글 2(대체 제공자면 최대 4) · Instagram 프로필 8(최대 50) · Instagram 글·릴스 10 · TikTok 영상 10–30(대본이 오면 +20). JSON +4 는 그대로 붙고 ZDR·PII 가리기는 못 씀 (billing 문서, 원문 열어 봄)
- 대상 사이트가 403·404 를 내도 문서를 돌려받으면 1 크레딧이 빠짐. 문서가 안 오면 0 — 다만 위협 차단 검사(URL 당 2)·프롬프트 주입 검사(돈 뒤면 5)·lockdown 캐시 미스(1)는 문서가 없어도 빠짐. lockdown 이 캐시에서 답하면 페이지당 +4 (billing 문서, 원문 열어 봄)

Extract 별도 과금 여부
- **2025-11-14(v2.6.0) 부터 Extract 도 같은 크레딧에서 빠짐**, 1 크레딧 = 15 토큰 (공식 Token Usage 문서·changelog, 원문 열어 봄). 그 전의 별도 토큰 구독(Starter $89/월 등)을 적은 2026년 글은 옛 요금임

MCP·커넥터가 무엇으로 과금되는지
- API 키든 OAuth 든 Firecrawl 계정(OAuth 는 승인 때 고른 팀)의 크레딧에서 빠짐. 키 없는 원격 MCP 엔드포인트는 Search·Scrape·Parse 3개만 열고 IP 당 하루 요청 수·크레딧 상한으로 막음 (rate-limits 문서, 원문 열어 봄). 커넥터의 논문 도구가 쓰는 Research Index 는 무료. claude.ai 커넥터 페이지는 가격을 안 적음
- 2026-11-12 "Firecrawl MCP v3" 발표 글은 "every plan includes free MCP usage that refreshes daily"·속도 한도 최대 60배·사용량 4배라 적지만, 하루 무료량과 무엇에 견준 배수인지는 없음. 같은 날 가격표·billing·rate-limits 문서에는 이 무료 MCP 사용량이 안 나옴 — 자사 홍보 주장으로만 둠 (changelog·블로그, 원문 열어 봄, 2026-11-17)

#### 클로드로는 못 하는 것
- **사이트 통째로 크롤**: 시작 URL 하나로 하위 페이지 수백–수천 개를 비동기 작업으로 긁어 마크다운으로 모아 줌. 클로드의 웹 가져오기는 한 번에 URL 하나씩이고 대화 컨텍스트에 쌓임
- **Map**: 사이트의 URL 목록을 한 번에 뽑음
- **스키마 기반 구조화 추출(JSON 형식·Extract)**: 여러 페이지에서 정해 둔 JSON 스키마대로 값을 뽑아 API 응답으로 돌려줌 — 결과가 파이프라인에 바로 들어감
- **봇 차단 우회용 프록시**: Enhanced/스텔스 프록시와 회전 프록시로 막힌 사이트를 긁음(자사 홍보 문구 "We handle the hard stuff: Rotating proxies… JS-blocked content")
- **Browser·Interact**: 원격 브라우저 세션에서 클릭·입력·스크롤 뒤의 페이지를 가져옴. Playwright 코드로도 조작 가능
- **Monitor**: 페이지 변경을 주기적으로 감시함
- **자체 호스팅**: 본체가 오픈소스라 자기 서버에 띄워 크레딧 없이 돌릴 수 있음(클라우드 전용 기능은 빠짐)
- **Firecrawl Local — 자기 PC 에서 긁기**: 2026-11-18 공개. Rust 로 다시 짠 단일 바이너리(`cargo install firecrawl-local`)로 scrape·crawl·map·batch scrape 를 DB·큐·컨테이너 없이 로컬에서 돌림. JS 페이지는 PC 에 깔린 Chrome 으로 그리고 PDF·Office 도 로컬에서 읽음. `firecrawl-local init` 이 Claude Code·Claude Desktop·Cursor·Codex 등에 MCP 서버로 붙이고, `serve` 는 localhost:3002 에서 v2 API 를 냄. 검색·Alexandria·로컬에서 안 열린 페이지는 Firecrawl Cloud 로 넘기며 `FIRECRAWL_CLOUD` 를 `search`(검색만 클라우드)나 `off` 로 줄이거나 끌 수 있음. JSON 추출·Interact·Agent·Monitor 는 로컬에 없음. "자체 호스팅보다 37배 빠르고 메모리 230배 적음"은 자사 홍보 수치임 (changelog·본체 README·Firecrawl Local 문서, 원문 열어 봄)
- **UltraSearch — 검색 결과에 데이터 조각**: 2026-11-17 공개. 검색 결과에 인물 250M+(직함)·회사 75M+(투자)·주식 150K+(실시간 시세) 데이터 조각을 붙여 줌. 단가·등급은 changelog·문서에 없음. 규모 수치는 자사 표기임 (changelog, 원문 열어 봄)
- **논문·코드 저장소 전용 색인**: 커넥터가 논문을 의미 검색하고 인용을 따라가며, 연구 저장소의 이슈·PR·README 를 검색함. "SimpleQA 94.7%"는 자사 홍보 수치임. 단백질 하나를 대면 UniProtKB/Swiss-Prot 큐레이터 기록(위치·기능·질병·상호작용 등)을 근거 종류·인용 논문과 같이 돌려주는 조회도 있음(Research 문서, 원문 열어 봄 — 데이터는 CC BY 4.0)
- **Universal Scrape — 웹·문서·제공자 데이터를 한 엔드포인트로**: 2026-10-08 부터 `/scrape` 하나로 웹페이지·PDF·이미지·Word·스프레드시트·프레젠테이션을 읽고, Alexandria 제공자 데이터도 같은 엔드포인트로 부름(제공자 데이터는 도구마다 붙은 가격만큼 크레딧이 빠짐) (changelog, 원문 열어 봄)
- **Alexandria — 데이터 제공자 550곳 넘게 한 계정으로**: 2026-09-22 발표. 제공자 수는 2026-10-08 changelog 가 "more than 200 providers" 라 적음 — 본체 README·가격표에 있던 "550+ data providers" 문구는 2026-12-05 원문에서 빠짐. 도구 수는 changelog 가 11-12 "3000+", 11-19 "3,300+" 라 적음(자사 표기). SEC EDGAR·Yahoo Finance·FRED·CoinGecko 같은 제공자의 정형 데이터를 에이전트가 찾아(입력·응답 계약·가격을 먼저 읽고) 불러옴. 2026-10-01 부터 Apollo·FullEnrich·Data Legion 으로 인물 검색·업무 이메일·회사 정보 보강도 되고, 2026-10-06 부터 판타지 스포츠 데이터(순위·예측·통계·배당·뉴스)도 있음. 2026-10-13 부터 마케팅 묶음(Similarweb 트래픽·검색 추세·소셜·팟캐스트·Wayback Machine), 2026-10-15 부터 Firecrawl 이 직접 만든 투자 라운드 데이터 Fireround(매시간 갱신·투자자 8,000곳 넘게)도 있음. 2026-10-20 에 회사·인물 기록 2억 7천만 건 넘는 People Data 를 다시 내놓음. 제공자마다 키를 따로 받지 않고 Firecrawl 크레딧으로 냄. 클로드는 이런 유료 데이터 API 에 스스로 붙지 못함. "내장 웹 도구보다 답 품질 21% 높음"은 자사 홍보 수치임
- **정부·법령 색인**: 2026-10-22 공개. 미국 연방·주·지방 정부 사이트 3천만 페이지(법령·규정·조례·판결문·기관 안내)를 검색하는 무료 색인. API `/search/gov`·MCP `firecrawl_gov_search`·CLI `firecrawl gov` 로 부르고, Alexandria 의 `firecrawl-gov-index` 로 부르면 그 페이지가 인용한 법·판례와 관할·법원·날짜 필터가 붙음. 크레딧 안 빠짐 (changelog·Gov 문서, 원문 열어 봄)
- **Directory — 채용용 인물 데이터**: 2026-10-28 공개. Alexandria 안의 직업 프로필 모음으로, 직무·회사·지역·키워드로 후보를 찾고 경력·업무 연락처를 받음. 규모는 changelog 가 "250M+", 발표 글이 "240M+" 라 공식끼리 갈림. 검색은 크레딧이 안 빠지고 상세 정보·연락처를 받을 때 빠진다고 발표 글(자사 홍보)이 적음 (changelog, 원문 열어 봄)
- **Cybersecurity Data — 의존성 취약점 대조**: 2026-10-29 공개. Alexandria 에서 코드 의존성을 취약점 400,000+ 건과 대조하고 NVD·CISA·GitHub 권고를 찾음. 원천은 NVD·CVE Program·CISA KEV·GitHub Advisory Database·Red Hat Security Data·OSV.dev (changelog, 원문 열어 봄)
- **선거 기록 — 미국 선거 결과·선거 자금·투표 기록**: 2026-11-03 공개. Alexandria 에서 하원·상원 470개 선거의 결과(주별 집계를 따라 갱신)·선거 자금·현직 의원 투표 기록을 무료로 부름 (changelog, 원문 열어 봄)
- **headless Clay — 클로드 안에서 인물·회사 보강**: 2026-11-02 공개. Claude·ChatGPT 에서 인물 250M+·회사 26M+ 를 검색하고 업무 이메일·직무·회사 데이터를 받음. "매달 1,000 크레딧으로 무료 시작"이 Free 등급 크레딧과 같은 것인지는 원문에 없음. "Clay 보다 88% 쌈"은 Standard 연 결제와 Clay Launch 를 견준 자사 홍보 수치임 (changelog, 원문 열어 봄)

- **11월 새 데이터 묶음**: 2026-11-05 생명과학 논문 4,100만 편 넘게(약물·질병·유전자 물음에 ChatGPT·Claude 에서 무료로 답함), 2026-11-06 Alexandria 의 SEC 공시(상장사 8,000곳 넘게 — 10-K·8-K·내부자 거래·13F), 2026-11-10 ChatGPT·Claude 용 구직 도구(이력서를 채용 공고 700만 건 넘게에 맞추고 인물 2억 5천만 명 넘게에서 연락할 임원을 찾음), 2026-11-11 AI/ML 논문 색인(논문 300만 편 넘게, 올라온 당일 논문도 찾아 전문을 읽음), 2026-11-13 Alexandria 회사 데이터 7,500만 곳 넘게(인원·매출·투자·기술 스택, 도구 3,000개 넘게와 제공자 폭포식 대체), 2026-11-20 Alexandria 팟캐스트 400만 편 넘게(매주 15만 편 넘게 추가, 방송 당일 반영, 타임스탬프 붙은 인용), 2026-11-23 ChatGPT·Claude 용 채용 도구(회사 2,600만 곳 넘게의 후보 2억 5천만 명 넘게를 찾고 각자 올린 글로 연락 문안을 씀), 2026-11-24 실시간 항공편 추적(하루 10만 편 넘게, 공항 3,900곳 넘게의 지연·결항·지상 대기·보안 검색 줄), 2026-11-25 블랙 프라이데이 할인 검색(쿠폰 코드 300만 개 넘게 — 지금 쓸 수 있는 것 4만 개 넘게, 상점 3만 곳 넘게, 할인 사이트 9곳의 광고·특가. Firecrawl 계정 연결 필요). 규모 수치는 changelog 의 자사 표기임 (changelog, 원문 열어 봄)
- **12월 새 기능**: 2026-12-01 ChatGPT·Claude 용 Growth Teardown 스킬(데이터 도구 3,300개 넘게로 회사의 출시·광고·스폰서·성장 급등을 거꾸로 짚음), 2026-12-02 Firecrawl Local 에 Rust 로 다시 짠 crawl("자체 호스팅보다 20배 빠름 · 최대 메모리 9분의 1"), 2026-12-03 Rust 파일 파서(PDF·Word·Excel·발표 자료를 5ms 안에 읽음, "오픈소스 파서보다 100배 빠름"), 2026-12-07 Alexandria 의 OSHA 기록(고용주 290만 곳 넘게의 점검 500만 건 넘게·위반과 벌금 1,300만 건 넘게), 2026-12-08 지역 업체 검색(업체 2억 곳 넘게의 전화·영업시간·평점과 최근 리뷰 추세·길 찾기), 2026-12-09 Firecrawl Local 의 키 없는 검색(changelog 는 "1,000 free credits/mo" 라 적지만 Local 문서는 "keyless search is rate limited" 라고만 적어 원문끼리 어긋남), 2026-12-10 구직 도구 갱신(채용 공고 750만 건 넘게, 지역·기술별 급여 비교 추가). 배수는 changelog 의 자사 수치임 (changelog, 원문 열어 봄)

#### 라이선스
- 본체 `firecrawl/firecrawl`: **AGPL-3.0**(LICENSE 원문 확인). README 는 "주로 AGPL-3.0 이고 SDK 와 일부 UI 구성요소는 MIT"라고 적음. 클라우드판(firecrawl.dev)은 오픈소스판에 없는 기능이 더 있는 독점 SaaS
- 로컬판 `firecrawl-local`(같은 저장소 `apps/local`): **AGPL-3.0**(Cargo.toml `license` 필드로 확인)
- 공식 MCP 서버 `firecrawl/firecrawl-mcp-server` / npm `firecrawl-mcp`: **MIT**(LICENSE 원문과 npm 레지스트리 `license` 필드로 확인. 저작권자 표기는 `vrknetha`)
- 둘은 라이선스가 다름 — MCP 서버를 가져다 써도 AGPL 의무가 따라오지 않음. 본체를 고쳐 네트워크 서비스로 내놓을 때만 AGPL 의 소스 공개 의무가 걸림

#### 출처
- [Firecrawl connector — Claude 디렉터리](https://claude.com/marketplace/connectors/firecrawl) — 공식 (원문 열어 봄)
- [Firecrawl 플러그인 — Claude 디렉터리](https://claude.com/plugins/firecrawl) — 공식 (페이지 존재만 확인)
- [firecrawl/firecrawl-mcp-server README](https://github.com/firecrawl/firecrawl-mcp-server) — 공식 (원문 열어 봄)
- [npm firecrawl-mcp](https://www.npmjs.com/package/firecrawl-mcp) — 공식 (레지스트리 API 로 버전·라이선스 확인)
- [firecrawl/firecrawl README · LICENSE](https://github.com/firecrawl/firecrawl) — 공식 (원문 열어 봄)
- [Pricing — Firecrawl](https://www.firecrawl.dev/pricing) — 공식 (원문 열어 봄 — 시행일 2026-09-04, `pricing.md` 판도 대조)
- [Billing — Firecrawl Docs](https://docs.firecrawl.dev/billing) — 공식 (원문 열어 봄)
- [Token Usage — Firecrawl Docs](https://docs.firecrawl.dev/api-reference/endpoint/token-usage) — 공식 (원문 열어 봄)
- [Rate Limits — Firecrawl Docs](https://docs.firecrawl.dev/rate-limits) — 공식 (원문 열어 봄)
- [Agent — Firecrawl Docs](https://docs.firecrawl.dev/features/agent) — 공식 (원문 열어 봄)
- [Terms of Service — Firecrawl](https://www.firecrawl.dev/terms-of-service) — 공식 (원문 열어 봄, 2026-10-07 개정판)
- [Changelog — Firecrawl](https://www.firecrawl.dev/changelog) — 공식 (원문 열어 봄, 2026-12-10 항목까지)
- [Firecrawl for Startups](https://www.firecrawl.dev/startups) — 공식 (원문 열어 봄, 2026-12-05)
- [Parse — Firecrawl Docs](https://docs.firecrawl.dev/features/parse) — 공식 (원문 열어 봄, 2026-12-05)
- [Self-hosting — Firecrawl Docs](https://docs.firecrawl.dev/contributing/self-host) — 공식 (원문 열어 봄)
- [Research Index — Firecrawl Docs](https://docs.firecrawl.dev/features/research) — 공식 (원문 열어 봄)
- [Introducing Firecrawl MCP v3 — Firecrawl 블로그](https://www.firecrawl.dev/blog/firecrawl-mcp-v3) — 자사 홍보 (원문 열어 봄)
- [Firecrawl Local — Firecrawl Docs](https://docs.firecrawl.dev/quickstarts/firecrawl-local) — 공식 (원문 열어 봄)
- [firecrawl/firecrawl apps/local Cargo.toml](https://github.com/firecrawl/firecrawl/blob/main/apps/local/Cargo.toml) — 공식 (원문 열어 봄)
- [Alexandria — Firecrawl Docs](https://docs.firecrawl.dev/features/alexandria) — 공식 (원문 열어 봄)
- [Government & Legal Index — Firecrawl Docs](https://docs.firecrawl.dev/features/gov) — 공식 (원문 열어 봄)
- [Monitoring — Firecrawl Docs](https://docs.firecrawl.dev/features/monitoring) — 공식 (원문 열어 봄)
- [Firecrawl is Now an Official Claude Plugin — Firecrawl 블로그](https://www.firecrawl.dev/blog/firecrawl-official-claude-plugin) — 자사 홍보 (원문 열어 봄)
- [Firecrawl launches official Claude connector — AlternativeTo, 2026-08](https://alternativeto.net/news/2026/8/firecrawl-launches-official-claude-connector-for-advanced-web-search/) — 제3자
- [Firecrawl Pricing Explained (2026): the Hidden Extract Bill — fastCRW](https://fastcrw.com/blog/firecrawl-pricing-explained) — 제3자 (경쟁사 글, 옛 Extract 요금)

### Higgsfield
[<kbd>↑ 목차</kbd>](#목차) [<kbd>☰ 한눈에 보기</kbd>](#한눈에-보기) [<kbd>← Firecrawl</kbd>](#firecrawl) [<kbd>Blotato →</kbd>](#blotato)

- **역할**: 제작
- **한 줄**: Kling·Veo·Sora·Seedance·Nano Banana 등 여러 회사의 영상·이미지 생성 모델을 크레딧 하나로 묶어 쓰게 하는 모음형 생성 플랫폼임. 자체 모델(Soul 등)과 캐릭터 학습 기능도 있음
- **클로드와 잇는 법**: 공식 MCP 서버 `https://mcp.higgsfield.ai/mcp` — claude.ai·데스크톱에서 설정 › 커넥터 › 사용자 지정 커넥터로 URL 을 넣고 Higgsfield 계정으로 OAuth 승인함(API 키 불필요). Claude Code 는 MCP 주소 대신 에이전트가 **Higgsfield CLI**(`npm i -g @higgsfield/cli` → `higgsfield auth login`)와 스킬(`npx skills add higgsfield-ai/skills`)을 깔아 붙는 방식으로 안내됨(공식 도움말, 원문 열어 봄). **활성 유료 구독이 있어야 함**(공식 도움말, 원문 열어 봄). 신규 사용자는 카드 인증으로 MCP 3일 체험(MCP 전용 100크레딧)을 받을 수 있고, 해지하지 않으면 월 결제 Plus 로 갱신됨(공식 변경 기록 2026-08-22, 원문 열어 봄). 커넥터 디렉터리 등록 여부는 확인 못 함 — 도움말은 사용자 지정 커넥터로만 안내함. 별도 개발자 제품인 Higgsfield API(2026-09-16 출시, 모델별 건당 과금, 구독 크레딧과 별개)는 MCP 와 다름(공식 변경 기록·도움말). 2026-11-17 부터 Team·Scale·Enterprise 는 Supercomputer 의 Claude API 사용료를 자기 Claude Platform 조직으로 Anthropic 이 직접 청구하게 연결할 수 있음(베타, 이미지·영상 생성은 그대로 Higgsfield 크레딧, 공식 변경 기록). 2026-10-08 에 Claude 용 스킬 Katana 가 나옴 — 참조 사진(최대 5장)과 프리셋으로 편집 영상을 만들고 MCP 로 Higgsfield 모델을 부름(공식 변경 기록, 원문 열어 봄). 약관(2026-10-23 판) 11.12·11.13조: MCP 로 붙인 에이전트가 한 일은 모두 이용자 책임이고, Claude 같은 제3자 MCP 클라이언트는 그쪽 약관을 따로 따라야 하며 Higgsfield 는 그 클라이언트의 보안·데이터 처리를 책임지지 않음(원문 열어 봄)
- **확인한 날짜**: 2026-12-08

#### 무료·유료와 이용 조건

| 구분 | 조건 |
|---|---|
| 분류 | 부분 무료 — 다만 **무료 등급에는 하루·월 크레딧이 없음**(공식 도움말 "What does the free plan include?", 2026-11-11 새 글, 원문 열어 봄). 생성은 크레딧이나 기능별 무료 생성으로만 되고, 크레딧 팩은 활성 구독이 있어야 사므로 무료 등급에서는 못 삼. 가격표 비교표도 Free 크레딧 **0**, 머리는 "Limited use"(헤드리스 스크린숏). 체험은 계정마다 따로 제안되고 모든 계정에 있지는 않음(같은 도움말). 숫자가 있는 무료 생성: AI Influencer 는 2026-10-03 부터 모든 이용자에게 무료 생성 5회(공식 변경 기록, 원문 열어 봄) |
| 개인 이용 | Free 로 제한적으로 가능함 — "Limited use", 일부 모델만, 모든 생성물에 워터마크 (가격표·도움말, 원문 열어 봄) |
| 상업·업무 이용 | **문서끼리 어긋남.** 가격표 비교표는 Commercial use 를 Free "Not included" · Starter·Plus·Ultra "Included"로 표시함. 반면 약관 4.4조와 도움말은 출력의 상업적 이용을 요금제와 묶지 않음 (모두 공식, 원문 열어 봄) |
| 생성물의 상업적 이용 | 약관 4.4조: 입력·출력의 소유권을 주장하지 않고 출력의 상업적 이용을 제한하지 않음. 도움말 "Who owns my generations": 모든 이용자에 적용되고 따로 사는 상업 라이선스는 없음. 다만 **무료 계정 생성물에는 보이는 워터마크**가 붙을 수 있고(도움말 표현 "can appear") 유료는 안 붙음(도움말). 유료여도 AI 생성물임을 알리는 보이지 않는 표지·메타데이터는 넣을 수 있다고 적음(도움말). 가격표는 Free 를 상업 이용 불포함으로 표시하므로 **상업용이면 유료 등급으로 쓰는 쪽이 안전함** — 약관이 법적 효력이 있는 쪽이나 가격표와 어긋남이 남아 있음 |

- 특이점: 해지·계정 삭제 뒤에도 이미 뽑아 내려받은 출력의 권리는 남고 고객에게 넘기거나 재허락할 수 있음. 출력은 이용자마다 유일하지 않을 수 있음. 이용자의 입력·출력은 Higgsfield 모델 학습에 쓰임(Enterprise 계약만 제외). **출력으로 다른 AI 모델을 학습·미세조정·증류하는 것은 금지**(약관 5.1(iii)·5.2(iv)). 제3자 IP 청구에 대한 면책은 Enterprise 만 (약관·도움말, 원문 열어 봄)
- 약관은 2026-10-23 개정판임(앞 판 2026-07-26). 앞 판과 무엇이 달라졌는지는 확인 못 함 — 보관본(web.archive.org 2026-10-18)이 이 조사 환경에서 안 열림 (2026-10-27). 이 절이 인용한 4.4조·5.1(iii)·5.2(iv)·8절 문구는 새 판에도 그대로임. 바뀐 약관은 올린 때부터 효력이 있고 따로 알리지 않음(19.6조)
- 이 절의 출처: [Terms of Use Agreement](https://higgsfield.ai/terms-of-use-agreement) — 공식(원문 열어 봄) · [What does the Higgsfield free plan include?](https://higgsfield.ai/creator-hub/help-center/plans/what-does-the-free-plan-include) — 공식(원문 열어 봄) · [Who Owns Your Higgsfield Generations](https://higgsfield.ai/creator-hub/help-center/account/who-owns-my-generations-and-can-i-use-them-commercially) — 공식(원문 열어 봄) · [Why Is There a Watermark on Higgsfield](https://higgsfield.ai/creator-hub/help-center/credits/watermark-and-how-to-remove) — 공식(원문 열어 봄) · [Pricing plans — Higgsfield](https://higgsfield.ai/pricing) — 공식(원문 열어 봄, 비교표)

#### 요금과 등급별 권한
> 주의: **가격표는 보는 사람마다 다른 요금 세트를 보여 줌.** 가격표 페이지는 스크립트로 그려지고, 서버가 준 `hf-tier` 쿠키(T1·T2·T3)·기기(데스크톱/휴대폰)·A/B 실험에 따라 요금 세트를 골라 API 에서 받아 옴(페이지 스크립트와 API 원문을 열어 봄). 아래 값은 이 조사 컨테이너(API 가 국가를 US 로 보고 서버가 `hf-tier=T1` 을 줌)에서 헤드리스 브라우저로 그려 본 것임. 한국에서 어느 세트가 보이는지는 확인 못 함 — 국가별 등급 배정표가 공개돼 있지 않고, 쿠키를 바꿔도 서버가 다시 덮어씀.
> 등급 이름: 데스크톱 기본 화면과 약관(2026-10-23 판 1.6조, "Starter, Plus, and Ultra")·MCP 체험 전환 등급(Plus)이 모두 **Starter/Plus/Ultra** 를 씀. **Basic/Pro/Max** 는 휴대폰 화면과 A/B 실험 쪽 세트에 남아 있음 — 제3자 글이 "8월에 Basic/Pro/Max 로 바뀌었다"고 적은 것은 이 세트를 본 것으로 보임(추정).

**데스크톱 가격표 (T1 · 2026-12-08 그려 봄, 헤드리스 스크린숏 · 요금 API ps_a3 · 마크다운 가격표 pricing.md 2026-12-07 판)** — "Happy Wan" 행사가 걸려 있고, 연 결제 칸과 월 결제 첫 결제가는 그 할인가임(요금 API 가 정가에서 깎은 값으로 둠, 아래 행사 줄)

| 등급 | 월 요금 | 연 결제 시 | 할 수 있는 것 · 한도 |
|---|---|---|---|
| Free | $0 | — | 크레딧 0(하루·월 모두 — 도움말, 비교표 "Limited use"), 일부 모델만, 워터마크, 가격표상 상업 이용 불포함, 비교표상 영상 동시 작업 1개. MCP 불가 |
| Starter | $19 | $19/월 (월 결제와 차이 없음, 행사 할인 없음) | 월 270크레딧. 영상 2·이미지 4개 동시 생성, 일부 모델·기능만(Seedance 는 2.0 Fast·2.0 Mini). Supercomputer 이용은 카드·pricing.md 에 그 줄이 없어 확인 못 함 (2026-12-08). 7일 Unlimited 모델 없음 — 365일 Unlimited 는 Seedream 5.0 Lite·Flux.2 Pro(1K) 둘뿐. 카드의 무료 생성은 Soul V2·Cinema 300회와 Genjutsu 720p 연 결제 3회 · 월 결제 1회(웹에서만, 2026-11-26 — 11-20 에는 Genjutsu ✗) — 11-08 카드에 있던 Genjutsu Lite 1080p 5회 · AI Influencer 10회 · Mangaka 1회는 2026-11-14 부터 카드·요금 API 에 없음 |
| Plus | $59 | $30/월 ($360/년 — 요금 API 가 정가 $708 에서 −50% 로 둠, 2026-12-08) | 월 1,200크레딧. 모든 모델·기능, 신기능 조기 이용, Unlimited 마켓플레이스. **월 결제와 연 결제의 카드가 다름** — 연 결제는 유료 동시 생성 제한 없음("Unlimited paid parallel generations")·Nano Banana Pro·Seedream 5.0 Pro·GPT Image 2.6(각 2K) 7일 Unlimited·Genjutsu 720p 무료 생성 3회·Soul V2·Cinema 5,000회, 월 결제는 영상 6·이미지 8개 동시 생성·Seedream 5.0 Pro·GPT Image 2.6(각 2K) 7일 Unlimited(Nano Banana Pro 는 Unlimited 표시 없음)·Genjutsu 2회·Soul V2·Cinema 3,000회(2026-11-20 행사 카드 — 11-14 의 Seedance 2.5 14일 · 이미지 모델 60일 Unlimited 는 빠짐). 둘 다 Nano Banana·Kling Image 4.0(2K)·Seedream 4.5·Seedream 5.0 Lite·Flux.2 Pro(2K) 365일 Unlimited(웹에서만, 2026-12-07 pricing.md — 12-02 의 Kling O1 Image 자리). 11-08 카드의 Genjutsu Lite 5회·AI Influencer 30회·Mangaka 2회는 2026-11-14 카드·요금 API 에 없음 |
| Ultra | $129 (월 결제 첫 결제 $99 뒤 $129, 2026-12-08) | $45/월 ($540/년 — 요금 API 가 정가 $1,548 에서 −65% 로 둠, 2026-12-08) | 월 3,000크레딧(6,000 $250 · 9,000 $375 선택지 — 월 결제는 첫 결제 $175 · $259 뒤 정가로 갱신, 연 결제 월 $80 ($960/년) · $115 ($1,380/년), 2026-12-08. pricing.md 는 이 둘의 연 결제 정가를 월 $258 · $387 로 적어 월 결제 정가와 다름). 유료 동시 생성 제한 없음 + 크레딧당 단가 가장 낮음. 카드에 Nano Banana Pro·Seedream 5.0 Pro·GPT Image 2.6(각 2K) 7일 Unlimited, 월·연 결제 같음(2026-11-20 행사 카드 — 11-14 의 Seedance 2.5 14일 · 이미지 모델 60일 Unlimited 는 빠짐). 2026-11-20 가격표 각주에 있던 연 결제 Ultra 게임 기프트 카드는 2026-11-26 가격표에 없음. 365일 Unlimited 는 Plus 와 같은 다섯 모델(Seedream 4.5 의 4K 표시는 확인 못 함 — 요금 API 에 해상도 값이 없음, 2026-11-20). Genjutsu 720p 무료 생성 연 결제 3회 · 월 결제 2회, Soul V2·Cinema 연 결제 10,000회 · 월 결제 5,000회(웹에서만) |
| Team (좌석제) | $79/좌석 (월 결제 $60 — 요금 API 가 −24% 를 갱신 뒤에도 둠, 2026-12-08) | $45/좌석/월 ($539.98/년, 2026-12-08) | 좌석당 1,000크레딧이 공용 잔액으로 합쳐짐, 2–9명, 공유 작업 공간, 표준 대기열. 카드에 Nano Banana Pro·Seedream 5.0 Pro 7일 Unlimited(Kling 3.0 없음)와 구매일부터 Unlimited Seedance 2.0(15초·720p, 사업자 인증 필요) — 연 결제 14일 · 월 결제 7일. 띠 머리는 "30일"이라고 크게 적지만 띠 본문은 Team 을 14일·7일로 가름. 동시 생성 이미지·영상 16·16(도움말). 3번째 좌석부터 좌석당 보너스 400크레딧(30일 뒤 만료, 요금 API 값만 봄) |
| Scale (좌석제) | $215/좌석 (월 결제 $119.99 — 요금 API 가 −45% 를 갱신 뒤에도 둠, 2026-12-08) | $80/좌석/월 ($960.02/년, 2026-12-08) | 좌석당 2,500크레딧 공용, 5–15명, 우선 대기열, SSO, 멤버별 사용 한도. 2026-09-03 부터 새 구독에 7일 Unlimited 모델(Nano Banana Pro — 연 결제 4K · 월 결제 2K — ·Seedream 5.0 Pro, 연 결제는 Kling 3.0 도). 카드에 구매일부터 Unlimited Seedance 2.5(25초·720p, 사업자 인증 필요) — 연 결제 30일 · 월 결제 7일. 동시 생성 이미지·영상 32·32(도움말) — pricing.md(2026-12-07 판)는 영상 20·이미지 24 로 적어 공식 두 곳이 어긋남. 6번째 좌석부터 좌석당 보너스 1,250크레딧(30일, 요금 API 값만 봄). 가격표 카드는 첫 달에 안 쓴 크레딧이 이월된다고 적음(Team 은 X) — 도움말은 Enterprise 만 이월된다고만 해 공식 두 곳이 어긋남 |
| Enterprise | 영업 문의 | 영업 문의 | 좌석·크레딧 맞춤, 물량 크레딧 이월(도움말은 이월을 Enterprise 만이라 함, 위 Scale 참고), 전용 용량(SLA), 입력·출력을 학습에 안 씀, IP 면책 |

- 행사(2026-12-08 가격표): **"Happy Wan" 행사** — 머리 띠가 "NEW HAPPY WAN WITH UP TO 70% OFF & SEEDANCE 2.5 100% CASHBACK" 이고, 개인 등급 카드마다 "Access to New Happy Wan model" 이 들어감(무슨 모델인지는 확인 못 함 — 변경 기록에 공지 없음 (2026-12-08)). Plus 카드는 Seedance 2.5 크레딧 80% 환급, Ultra 카드는 100% 환급을 내세움(환급 조건은 확인 못 함 — 카드에 조건 문구가 없음 (2026-12-08)). 할인은 연 결제 Plus −50% · Ultra 3K −65%·6K −68%·9K −70% · Team −43% · Scale −63%(요금 API `forever`, 갱신가도 할인가)와 월 결제 Ultra 3K·6K·9K 첫 결제 −23%·−30%·−31%(요금 API `once`) · Team −24% · Scale −45%(요금 API `forever`)임. Starter 와 Plus 월 결제는 할인 없음. 카운트다운은 2026-12-07 21:47 UTC 무렵 2시간 10분 남았다고 표시해 2026-12-08 0시 UTC(09시 KST) 무렵 끝나는 것으로 보임(추정 — 요금 API 의 `special_offer` 는 null). 변경 기록 2026-11-11 공지(Limited-time plan discounts)는 할인이 연 결제 첫 해 · 월 결제 첫 달에만 붙는다고 적어 요금 API 의 `forever` 와 공식 두 곳이 어긋남. 앞 조사(2026-12-02) 연 결제 값은 Plus $45 · Ultra $90 · Team $65 · Scale $150.01, 행사 전(2026-11-08)은 Plus $47 · Ultra $99 · Team $65 · Scale $150 이었음. 표의 월 요금 칸에는 정가를 적음
- 가격에 부가세·지역 세금은 빠져 있고 결제 때 붙음(가격표)

**휴대폰 화면·실험 세트 (2026-12-08 휴대폰 화면으로 그려 봄, 헤드리스 브라우저 · 요금 API max_v2)** — 휴대폰으로 열면 T1 이어도 다른 세트가 뜸. 2026-12-08 휴대폰 화면은 **Basic · Plus · Ultra** 를 보였고, 12-02 에 보이던 Pro 와 요금 API 에만 있던 Max 는 화면과 요금 API max_v1·max_v2·max_v3 어디에도 없음

| 등급 | 월 요금 | 연 결제 시 | 할 수 있는 것 · 한도 |
|---|---|---|---|
| Basic | $5 | $5/월 | 월 70크레딧. 영상 2·이미지 2개 동시 생성, Unlimited 모델 없음 |
| Plus | $49 | $25/월 ($300/년 — 요금 API 가 정가 $588 에서 −50% 로 둠, 2026-12-08) | 월 1,000크레딧. 카드는 데스크톱 Plus 처럼 7일 Unlimited 3개(각 2K)·유료 동시 생성 제한 없음·Genjutsu 720p 연 결제 3회·Soul V2·Cinema 5,000회 (2026-12-08 휴대폰 화면) |
| Ultra | $129 | $45/월 — 데스크톱 Ultra 와 같음(6K·9K 도 같음, 요금 API max_v2, 2026-12-08) | 월 3,000크레딧 (2026-12-08 휴대폰 화면) |
| Pro | $29 | $23/월 ($276/년) | 2026-12-02 값 — 2026-12-08 휴대폰 화면·요금 API 어느 세트에도 없음. 그때 월 600크레딧 |
| Max | $79 | $59/월 ($708/년) | 2026-12-02 요금 API max_v2 값 — 2026-12-08 요금 API 어느 세트에도 없음. 그때 월 1,800크레딧 |
| 일회성 | $3 (한 번) | — | 40크레딧 + Soul 2.0 2일 Unlimited (2026-11-20 휴대폰 화면 값 — 2026-12-02 휴대폰 화면에 없음) |

- A/B 실험 세트(요금 API `max_v1`·`max_v3`)는 Basic 이 **$9 / 120크레딧**임. `max_v1` 은 Basic 뒤에 위 Plus·Ultra 가 붙고, `max_v3` 는 Basic·Starter $15/200(월 결제만)과 Plus·Ultra(연 결제만)를 둠(2026-12-08). 12-02 까지 있던 Pro·Max 는 두 세트에서도 빠짐. 앞 조사의 "Basic $9" 는 이 세트 값임. 이 컨테이너가 받은 화면에는 안 나옴
- T2 지역 세트(요금 API `default`)는 Starter $15/200 · Plus $49/1,000(연 결제 $25/월) · Ultra $129/3,000(연 결제 $45/월, 6K·9K 는 T1 과 같음) 임(2026-12-08). 어느 나라가 T2 인지는 확인 못 함
- 공식 도움말: 등급마다 **쓸 수 있는 모델 · 월 크레딧 · 동시 생성 수**가 다름. 구독 크레딧은 이월되지 않고 갱신 때 사라짐(연 결제는 30일마다 채워짐). 자동 갱신되고 언제든 해지할 수 있으며 해지해도 그 기간 끝까지 씀
- 크레딧 팩: 고정 100·200·500·1,000·2,000·4,000 또는 5,000–25,000(1,000 단위). **값은 결제 화면에만 표시돼 확인 못 함 (2026-12-08, 도움말이 "shown at checkout" 이라고만 함).** 해지 뒤 남은 팩 크레딧은 Free 등급이 쓸 수 있는 모델에 쓸 수 있고, 구독 크레딧을 먼저 쓴 뒤 만료가 가까운 것부터 빠짐. 활성 구독이 있어야 사고, 90일 유효, 해지해도 남음, 쓰지 않았으면 7일 안에 환불, 수수료 최대 6%(공식 도움말)
- 크레딧 종류: 구독 크레딧(갱신 때 사라짐) 말고 크레딧 팩 · 자동 충전(Auto-Refill) · 프로모 · Boost Credits(동시 생성을 늘리는 Concurrency Boost 팩에 딸림)가 있고, 프로모 말고는 90일 유효함(공식 도움말). Auto-Refill·Concurrency Boost 의 값은 확인 못 함 — 도움말에 금액이 없음 (2026-11-08)
- "Unlimited 모델"(특정 모델을 기간 동안 크레딧 차감 없이 쓰는 혜택)은 중간 이상 등급에 붙고 등급 카드에 모델과 기간이 적힘. **웹(higgsfield.ai)에서 손으로 만들 때만 적용되고 MCP·CLI·Canvas·Supercomputer 로 만든 것은 항상 정가로 크레딧이 빠짐**(가격표·공식 도움말, 원문 열어 봄). Unlimited 생성은 표준 대기열, 크레딧 생성은 우선 대기열. Unlimited 는 사람이 손으로 쓰는 것 전용이라 자동화 도구·스크립트·계정 공유·재판매를 금지하고, 이상 사용이면 느려지거나 일시 정지될 수 있음. 365일 Unlimited 는 기간을 한 번 받는 혜택이지만 구독이 끊기거나 그 혜택이 없는 등급으로 내리면 기간이 남아도 멈춤(공식 도움말). 2026년 7월의 "Unlimited MCP" 는 신규 사용자 24시간 체험으로 7월 31일에 끝난 행사였음(자사 블로그)

**크레딧당 생성량 대표 예시** (가격표 비교표, 원문 열어 봄 — 실제 값은 생성 버튼에 표시됨)

| 모델 | 크레딧 | 비고 |
|---|---|---|
| Nano Banana Pro (이미지) | 1장 2 / 4K 4 | Nano Banana 2 도 2 |
| Seedance 2.5 (영상) | 5초 720p 35 · 1080p 80 | 2026-11-14 비교표 |
| Seedance 2.0 (영상) | 5초 720p 약 22 · 1080p 약 60 · 4K 약 110 | 2.0 Fast 720p 5초 약 12 |
| Wan 3.0 (영상) | 5초 480p 3.75 · 720p 7.5 · 1080p 15 | Wan 3.0 Prime 6.25 · 13.75 · 27.5. 2026-11-26 비교표 |
| Kling 4.0 (영상) | 5초 720p 12.5 · 1080p 18.75 | Kling 4.0 Flash 720p 7.5. 2026-11-26 비교표 — 2026-10-21 출시 할인(변경 기록)이 끝난 것으로 보임(추정) |
| Kling 3.0 (영상) | 5초 720p 약 7 · 1080p 약 8 · 4K 약 30 | 가격표 추천 도구는 약 14크레딧을 영상 1개로 계산함 |
| Sora 2 (영상) | 4초 720p 약 10 | Sora 2 Pro 4초 720p 약 30 · 1080p 약 50. 2026-11-14 비교표에도 Sora 줄이 없어 다시 확인 못 함 |
| Veo 3.1 (영상) | 4초 720p·1080p 약 40 | Veo 3.1 Fast 4초 약 16 |

- 제3자 추정: 한 번에 쓸 만한 결과가 안 나와 3–5번 다시 뽑는 것을 치면 Kling 3.0 쓸 만한 영상 1개 $0.82–$1.38, Veo 3.1·Sora 2 Pro 1개 $3–$8 — 옛 요금 기준이라 지금 값과 다를 수 있음

#### 클로드로는 못 하는 것
- 영상 생성 자체. 클로드는 영상을 만들지 못함 — Higgsfield 는 Veo·Kling·Sora·Seedance 등으로 텍스트·이미지에서 영상을 만듦(가격표에 4K 단가가 있음)
- 사진 수준 이미지 생성(Nano Banana·Soul 등). 클로드는 이미지를 그려 내지 않고 SVG·코드로 그리는 것까지만 됨
- 캐릭터(인물) 학습으로 여러 컷에 같은 인물을 유지하는 것
- 음성·오디오 생성(공식 도움말: MCP 로 Higgsfield Audio 를 부를 수 있음)
- 책 한 권 단위의 만화·웹툰 생성(Mangaka, 2026-11-02 — 최대 30화를 PDF·CBZ 로 내보냄)과 AI 아바타가 진행하는 세로 쇼츠(Shorts Studio, 2026-11-03 — MCP 로 클로드 안에서 부를 수 있다고 적음)(공식 변경 기록)
- 클라우드 GPU 대여(Higgsfield GPU Harness, 2026-11-13) — 클로드·ChatGPT·Supercomputer 대화에서 에이전트가 GPU·CPU·RAM 을 고른 클라우드 컴퓨터를 빌려 환경을 깔고 Blender 렌더·게임 제작이나 Hugging Face·Civitai LoRA 작업을 돌림. 멈추면 작업 공간이 저장됨. 켜져 있는 시간만큼 과금하고 기본 10분 쉬면 멈춤(공식 변경 기록). 시간당 값은 확인 못 함 — 공지에 금액이 없음 (2026-11-26)
- 대본을 짧은 시리즈로 만드는 것(Short Drama Studio, 2026-11-16) — 대본(PDF·DOCX·FDX·TXT·MD, 10MB)을 화로 나누고 인물·장소를 만들어 같은 인물로 480p–1080p 화를 생성함. 데스크톱 미리보기이고 클로드에서는 Higgsfield MCP 로 부름(공식 변경 기록)
- 내가 찍은 영상의 한 구간만 골라 인물·각도·장소·카메라 움직임·조명을 바꾸는 영상 편집(Editing Room, 2026-11-20 — 편집이 차례로 쌓이고 원본과 나란히 비교함)(공식 변경 기록)
- 평면도에서 가구를 놓은 3D 배치와 방마다 내레이션이 붙은 투어 영상을 만드는 것(Property Studio, 2026-11-19 — 부동산·인테리어용, 목소리는 라이브러리·짧은 샘플로 만든 내 목소리·녹음 중 고름)(공식 변경 기록)
- 이 기능들은 MCP·CLI 로 붙이면 클로드 대화 안에서 부를 수 있지만, 생성은 Higgsfield 서버가 하고 크레딧이 빠짐

#### 라이선스
- 독점 SaaS 서비스임
- 클로드에 붙이는 부품: 원격 MCP 서버는 Higgsfield 가 운영하는 호스팅 서비스이고 소스 공개 여부는 확인 못 함 — GitHub 조직 목록이 이 조사 환경에서 안 열림 — api.github.com·github.com 403 (2026-12-08). Claude Code 용 **Higgsfield CLI(`@higgsfield/cli`)는 MIT**(npm 1.2.2), **스킬 저장소 `higgsfield-ai/skills` 도 MIT**(원문 열어 봄)
- 생성물 권리: 약관 4.4조가 입력·출력의 소유권을 주장하지 않고 출력의 상업적 이용을 제한하지 않음(원문 열어 봄). 가격표 비교표는 Free 를 "Commercial use: Not included"로 표시해 어긋남. 유료 등급은 상업 이용 포함·워터마크 없음으로 가격표·도움말이 일치함
- 생성에 쓰는 개별 모델: 약관 8절이 제3자 모델을 쓰면 **그 제공사의 이용 정책도 지켜야 하고 더 엄격한 쪽이 이긴다**고 적음(원문 열어 봄)

#### 출처
- [Pricing plans — Higgsfield](https://higgsfield.ai/pricing) — 공식 (원문 열어 봄 — 스크립트로 그려져 헤드리스 브라우저로 데스크톱·휴대폰 화면을 그려 봄)
- [Higgsfield 요금 API](https://fnf-api-gw.higgsfield.ai/fnf/subscriptions/v2/plans) — 공식 (원문 열어 봄 — 가격표가 부르는 API, `plan_set_key` 별 세트)
- [Higgsfield pricing (Markdown)](https://higgsfield.ai/pricing.md) — 공식 (원문 열어 봄 — 가격표가 AI 에이전트용으로 링크한 마크다운 판, 미국 고객 기준, 2026-12-07 판)
- [What does the Higgsfield free plan include?](https://higgsfield.ai/creator-hub/help-center/plans/what-does-the-free-plan-include) — 공식 (원문 열어 봄, 2026-11-11 새 글)
- [How Do Higgsfield Plans Work?](https://higgsfield.ai/creator-hub/help-center/plans/how-do-higgsfield-plans-work) — 공식 (원문 열어 봄, 값은 가격표로 넘김)
- [What team and business plans does Higgsfield offer?](https://higgsfield.ai/creator-hub/help-center/business/team-and-business-higgsfield) — 공식 (원문 열어 봄)
- [How Do Higgsfield Credits Work](https://higgsfield.ai/creator-hub/help-center/credits/how-credits-work) — 공식 (원문 열어 봄)
- [How Do Credit Packs Work](https://higgsfield.ai/creator-hub/help-center/credits/how-credit-packs-work) — 공식 (원문 열어 봄)
- [What Is Higgsfield MCP and How It Differs](https://higgsfield.ai/creator-hub/help-center/integrations/what-is-higgsfield-mcp) — 공식 (원문 열어 봄)
- [How to Connect Higgsfield to Claude or ChatGPT](https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent) — 공식 (원문 열어 봄)
- [What are Unlimited models and which plans include them?](https://higgsfield.ai/creator-hub/help-center/credits/what-are-unlimited-models-and-which-plans-include-them) — 공식 (원문 열어 봄)
- [Who Owns Your Higgsfield Generations](https://higgsfield.ai/creator-hub/help-center/account/who-owns-my-generations-and-can-i-use-them-commercially) — 공식 (원문 열어 봄)
- [Why Is There a Watermark on Higgsfield](https://higgsfield.ai/creator-hub/help-center/credits/watermark-and-how-to-remove) — 공식 (원문 열어 봄)
- [Terms of Use Agreement](https://higgsfield.ai/terms-of-use-agreement) — 공식 (원문 열어 봄, 2026-10-23 개정판)
- [Changelog — Higgsfield](https://higgsfield.ai/creator-hub/changelog) — 공식 (원문 열어 봄, MCP 3일 체험·Scale 개편·Higgsfield API 출시·AI Influencer 무료 5회·Katana·Wan 3.0 행사·Mangaka·Shorts Studio·GPT Image 2.6·11.11 할인·Higgsfield GPU·Short Drama Studio·Editing Room·Property Studio·Claude 연결 결제·할인 공지)
- [@higgsfield/cli — npm](https://www.npmjs.com/package/@higgsfield/cli) — 공식 (레지스트리 원문 열어 봄, MIT)
- [higgsfield-ai/skills LICENSE](https://raw.githubusercontent.com/higgsfield-ai/skills/main/LICENSE) — 공식 (원문 열어 봄, MIT)
- [Higgsfield MCP](https://higgsfield.ai/mcp) — 자사 홍보
- [Meet Higgsfield Unlimited MCP](https://higgsfield.ai/blog/unlimited-mcp) — 자사 홍보 (원문 열어 봄, 2026-07-28, 7월 31일까지 행사)
- [Higgsfield AI Pricing in 2026: Plans, Credits, and What Changed | VdoBloom](https://vdobloom.com/blog/higgsfield-pricing/) — 제3자 (검색 요약, Basic/Pro/Max·개편 이력 — 지금은 휴대폰·실험 세트에만 해당)
- [Higgsfield Pricing 2026 | PromptsRush](https://promptsrush.com/blog/higgsfield-pricing) — 제3자 (검색 요약, 재생성 횟수를 친 영상 1개 단가 추정)

### Blotato
[<kbd>↑ 목차</kbd>](#목차) [<kbd>☰ 한눈에 보기</kbd>](#한눈에-보기) [<kbd>← Higgsfield</kbd>](#higgsfield) [<kbd>Notion →</kbd>](#notion)

- **역할**: 게시
- **한 줄**: 글·이미지·영상을 AI 로 만들고 12개 플랫폼(SNS 9곳 + Slack·Discord 채널 + Google Business Profile)에 예약·게시하는 소셜 미디어 자동화 도구임. API·MCP 로 AI 에이전트가 직접 게시하게 하는 쪽을 앞세움
- **클로드와 잇는 법**: 공식 MCP 서버 `https://mcp.blotato.com/mcp`(원격 호스팅, Streamable HTTP, 로컬 프로세스 없음) — claude.ai·Claude 데스크톱·Cowork 는 "사용자 지정 커넥터 추가"로 URL 을 넣고 **OAuth** 로 인증(브라우저에 Blotato 로그인 상태여야 함). Claude Code 는 연결 설정 도움말이 `claude mcp add --transport http blotato https://mcp.blotato.com/mcp` 뒤 `/mcp` 에서 브라우저 OAuth 를 먼저 안내하고, **API 키**를 `blotato-api-key` 헤더로 넣는 방법을 대안으로 둠. 같은 탭이 Claude Code 에 "Setup blotato from blotato.com/claude" 라고 보내 Claude Code 가 직접 설정하게 하는 길도 맨 앞에 둠 (2026-11-27). API keys 도움말은 아직 "Claude.ai·데스크톱·Cowork 만 OAuth, Claude Code 등은 API 키"라고 적고, 연결 설정 도움말의 문제 해결 절은 Claude Code 도 OAuth 클라이언트로 묶어 도움말끼리 어긋남. MCP FAQ 는 인증 절에서 "OAuth·API 키 둘 다 되고 클라이언트마다 다름"이라 적으면서, 호스팅·클라우드 에이전트 절에서는 "OAuth 는 Claude.ai·데스크톱·Cowork 만"이라 적어 같은 페이지 안에서도 어긋남. Claude Team·Enterprise 에서는 워크스페이스 관리자만 사용자 지정 커넥터를 넣을 수 있음(MCP FAQ). Codex 는 CLI 의 OAuth 와 API 키(TOML) 두 길을 안내하고, Cursor·VS Code 는 API 키 헤더, 그 밖의 원격 클라이언트는 "되면 OAuth, 아니면 API 키 헤더"(키는 Settings › API 에서 복사, 끝의 `=` 까지 포함, 계정당 키 하나)(공식 도움말, 원문 열어 봄). **클로드 커넥터 디렉터리에도 올라 있음** — `claude.ai/directory/blotato` 에 등재 페이지가 있고(공식, 원문 열어 봄, r.jina.ai 경유 — 직접 열면 봇 차단 403), MCP 랜딩도 Claude 데스크톱에서 디렉터리로 추가하거나 사용자 지정 커넥터로 URL 을 넣으라고 적음(자사 홍보). 연결 설정 도움말은 아직 사용자 지정 커넥터 길만 안내함 (2026-11-27). 자사 블로그는 이름·URL 이 미리 채워진 claude.ai 사용자 지정 커넥터 추가 링크(`claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Blotato&connectorUrl=…`)도 줌(자사 블로그 2026-10-16 갱신판, 원문 열어 봄). **유료 구독이 있어야 API·MCP 를 쓸 수 있음** — 무료 체험 중에는 API 가 막히고, API 키를 만드는 순간 체험이 끝나고 Starter 유료 구독이 시작됨(공식 도움말, 원문 열어 봄). 호출 한도는 REST 라우트별 분당 한도이고 MCP 도구도 같은 라우트를 씀 — 게시 생성 30회/분, 게시 목록·상태 조회 60회/분, URL 로 미디어 올리기 30회/분 등(공식 도움말, 원문 열어 봄). **MCP 로도 템플릿 기반 시각물(이미지·인포그래픽·캐러셀·슬라이드쇼·영상)을 만들 수 있음** — Tools 도움말의 Videos and Images 절에 템플릿 목록·생성·상태 조회 도구 3개(`blotato_list_design_templates`·`blotato_create_design`·`blotato_get_design_status`)가 생겼고, MCP FAQ 는 AI 도구가 템플릿을 골라 만들고 렌더를 기다려 게시한다고 적음. 입력은 템플릿 ID·입력값·프롬프트뿐이라 모델(flux·veo 등)을 고르는 칸은 없음(MCP FAQ·Tools 도움말, 2026-10-28)
- **확인한 날짜**: 2026-12-09

#### 무료·유료와 이용 조건

| 구분 | 조건 |
|---|---|
| 분류 | 체험만 무료 — 7일 체험 뒤 유료, 무료 등급 없음 |
| 개인 이용 | 체험 7일만 무료임 |
| 상업·업무 이용 | 유료 등급에서 됨. 약관(2026-05-18 개정)에 상업 이용을 막거나 등급별로 나누는 조항이 없고, 2조가 회사·단체 명의로 약관을 받아들이는 경우를 전제함. 가격표도 Agency 를 "여러 브랜드를 운영하는 에이전시·팀용"으로 둠 (공식, 원문 열어 봄) |
| 생성물의 상업적 이용 | 확인 못 함 — 약관 원문을 열었으나 AI 생성물의 권리를 정한 조항이 없음. 8.1조가 "User Content 는 이용자 소유, Blotato 에 전 세계·영구·취소 불가·재허락 가능한 이용권 부여"만 정함. 도움말 전체(llms-full.txt 세 쪽 — 본 쪽과 `/1`·`/2`, `/3` 은 404)를 commercial·copyright·ownership 으로 찾아도 생성물의 상업 이용·저작권 문구가 없음(TikTok 음악 저작권 안내뿐). FAQs 도움말은 생성에 외부 AI 제공사를 쓴다고만 적고 그쪽 조건이 생성물에 걸리는지는 안 적음. 약관은 여전히 2026-05-18 판이고, 도움말 전체를 다시 찾아도 생성물 권리 문구가 없음 (2026-12-09) |

- 이 절의 출처: [Terms of Service](https://www.blotato.com/terms-of-service) — 공식 (원문 열어 봄, 2026-05-18 개정판) · [Blotato Pricing](https://www.blotato.com/pricing) — 공식 (원문 열어 봄)

#### 요금과 등급별 권한
> 공식 가격표·자사 요금 카드 pricing.md(2026-11-24 기준)·Billing & Credits 도움말 원문을 열어 맞춰 봄. 새 요금(pricing.md 가 2026-11-24 기준으로 적음, 2026-11-21 확인 때는 옛 요금이었음)으로 등급 이름이 Starter → **Solo**, Creator → **Team** 으로 바뀌고 Agency 가 $499 → $197 로 내려감. 셋의 월 요금·크레딧·포함 계정 수·예약 범위가 모두 같음. 기존 구독도 모두 새 요금으로 옮겨지는 중이고, 안 옮긴 구독은 설정 › Billing 에 Legacy 표시가 붙음.

| 등급 | 월 요금 | 연 결제 시 | 할 수 있는 것 · 한도 |
|---|---|---|---|
| 무료 체험 | $0 (7일) | — | 모든 등급에 7일 체험. API·MCP 를 뺀 모든 기능. 고른 등급과 상관없이 체험 한도가 따로 있음 — 연결 계정 5개, 게시 통틀어 5개, 예약 대기 5개(7일 앞까지), DM 자동화 계정 1개·활성 연락처 250, 브랜드 1개, AI 크레딧 300. 카드가 있어야 시작함 — 체험이 끝나면 고른 요금제로 카드 청구, 그 전에 해지하면 청구 안 됨. 설정 › Billing 에서 유료를 일찍 시작하면 한도가 풀림(공식 도움말·가격표 FAQ). Team·Agency 의 고객 초대 링크도 유료 구독이 시작돼야 열림(Billing & Credits 도움말, 2026-12-03) |
| Solo (옛 Starter) | $29 | 없음 — 월 결제만 | 연결 계정 5개(넘으면 계정당 월 $5), DM 자동화 계정 2개(넘으면 계정당 월 $9), 활성 연락처(DM·댓글 답장) 월 3,000(넘으면 1명당 $0.02), AI 크레딧 월 1,250, AI 글쓰기 무제한, ElevenLabs 음성, 예약 대기 게시 200개, 예약 9개월 앞까지, 업로드 파일 400 MB, TikTok 월 900게시까지·24시간에 서로 다른 TikTok 계정 3개까지, n8n·Make 공식 노드, API·MCP 포함 |
| Team (옛 Creator) | $97 | 없음 — 월 결제만 | 연결 계정 50개(넘으면 월 $3), DM 자동화 계정 2개(넘으면 월 $9), 활성 연락처 월 10,000(넘으면 1명당 $0.01), AI 크레딧 월 7,500, 예약 대기 게시 1,000개, 예약 14개월 앞까지, 업로드 파일 1 GB, 빠른 영상 처리, 고객이 자기 계정을 연결하는 초대 링크, 바이럴 게시물 DB 무제한, TikTok 3계정 제한 없음 |
| Agency | $197 | 없음 — 월 결제만 | 연결 계정 100개(넘으면 월 $2), DM 자동화 계정 2개(넘으면 월 $9), 활성 연락처 월 25,000(넘으면 1명당 $0.0035), AI 크레딧 월 15,000, 예약 대기 게시 10,000개, 예약 16개월 앞까지, 업로드 파일 1 GB, 전용 영상 처리, 전용 지원 채널, 초대 링크. 맞춤 계약은 앱 채팅으로 |

- **추가 계정·연락처는 따로 청구**: 포함 수를 넘는 연결 계정은 계정 칸(slot)을 사서 늘리고, 칸은 계정을 안 붙여도 청구되며 늘리면 바로 일할 계산으로 청구됨. DM 자동화가 하나라도 켜진 계정이 DM 칸 하나를 씀. 활성 연락처는 결제 기간에 Blotato 로 DM·댓글 답장을 보낸 상대 수(계정마다 따로 셈)이고, 넘어도 자동화는 안 멈추고 기간이 끝난 뒤 1명당 단가로 청구됨(공식 도움말·pricing.md, 2026-11-27)
- **옛 요금 구독(Legacy)**: 새 요금이 나오기 전에 시작한 구독은 새 요금으로 옮겨지는 중이고, 안 옮긴 동안은 연결 계정 Solo 20 · Team 40 · Agency 100 과 활성 연락처 월 1,000 · 6,000 · 15,000 이 넘을 수 없는 상한이며 추가 청구가 없음. 나머지 한도는 새 표를 따름. 설정 › Billing 에서 바로 옮길 수 있고, 해지 뒤 다시 구독하면 새 요금이 됨(공식 도움말, 2026-11-27)
- **연 결제 없어짐**: 세 등급 모두 월 결제만 함 — 가격표 FAQ "Do you offer annual pricing? No", 도움말 "Is there a yearly plan? No. Plans are billed monthly". 예전 연 결제 구독은 새 요금으로 옮길 때 월 결제로 바뀌고, 쓰지 않은 기간은 Stripe 가 다음 청구서에서 깎아 줌(공식 도움말·pricing.md, 2026-11-27)
- **예약·게시 한도**: 예약 범위는 Solo 9개월 · Team 14개월 · Agency 16개월 앞까지로 Billing & Credits 도움말 표와 pricing.md(2026-11-24 기준)가 맞음 — 지난번의 두 출처 어긋남은 풀림. 게시 수 자체의 월 한도는 가격표에 없고 "게시당 요금 없음"만 적힘. Blotato 가 SNS 보다 엄격한 자체 상한을 둠 — 모두 24시간 기준으로 Instagram 계정당 50개, Facebook 페이지당 25개, LinkedIn 프로필·회사 페이지당 50개, TikTok 계정당 25개(모든 등급), YouTube 채널당 Solo 10개 · Team·Agency 25개, Pinterest 는 연결할 때 월 조회수로 정해져 1,000 이하 10개 · 10,000 이하 20개 · 그 위 50개, Google Business Profile 위치당 25개(모든 등급)(Social accounts 도움말). 서로 다른 TikTok 계정 3개 제한은 Solo 에만 있고 Team·Agency 에는 없음. 같은 도움말이 가격표의 "TikTok 월 900게시"는 월 허용량이 아니라 홍보 숫자라고 적음. Solo 의 TikTok 대상 한도 오류 문구는 아직 옛 이름 Starter·Creator 와 "계정당 10개"를 써서 게시 검사기(25개)와 어긋난다고 도움말이 스스로 밝히고, 검사기 쪽을 기준으로 둠. Slack·Discord 는 채널당 24시간 100개(모든 등급)(2026-11-27)
- **AI 크레딧**: 이미지·영상 생성에만 쓰임. 게시·예약, API 호출, AI 음성(ElevenLabs), 글을 게시물로 바꾸기, Viral AI Coach 에는 안 빠짐(모든 등급, 공식 도움말·pricing.md). 크레딧은 매달 이월됨(환불하면 이월 안 됨). 해지하면 결제 기간 끝까지 쓰고 그때 사라지며, 환불·즉시 해지면 바로 사라짐. 해지는 콘텐츠 삭제가 아니라 다시 구독하면 영상·게시·설정이 돌아옴(공식 도움말 — 지난번 같은 페이지 안의 어긋남은 풀림). 추가 크레딧은 1,000개 $6.00. 실패한 생성에는 안 빠짐
- **모델별 차감**(공식 도움말): 이미지 1장 flux schnell 1 · flux dev 10 · luma photon 10 · nano-banana 15 · flux 1.1 pro 15 · recraft v3 15 · seedream v4.5 15 · flux 1.1 pro ultra 20 · gpt-image-1/2 25 · nano-banana-2 30 · ideogram v2 30 · nano-banana-pro 50. 영상 클립 framepack 55 · runway gen3 85 · luma dream machine·minimax 170 · kling v1.5/1.6 210 · veo3/fast 400 · veo2 835 · veo3 1,250, gemini omni flash 1.1(글→영상·이미지→영상)은 초당 35(720p)·50(1080p). 가장 싼 설정의 30초 영상이 7크레딧이라 Solo 로 178개라는 예시가 있음
- **자기 API 키**: 예전에 Creator·Agency 가 자기 Replicate 키로 AI 이미지를 무제한 만들던 칸은 없어짐 — Settings › API 에 Replicate 키 칸이 더는 없다고 도움말이 적음. ElevenLabs 자기 키는 커스텀 음성용으로 남아 있음(공식 도움말)
- **환불**: 약관 4.1조는 "약관·법이 정한 경우 말고는 환불 없음"인데, 가격표 FAQ 는 "제대로 안 되면 14일 안에 메일하면 바로잡아 줌"이라 적어 공식끼리 어긋남. Billing & Credits 도움말은 환불 요청 길을 따로 적음 — 앱 지원 채팅에서 Billing › I want a refund 를 고르고 계정 메일·결제일을 주면 Stripe 로 처리하고, 승인되면 원래 결제 수단으로 5–10 영업일 안에 돌아옴. 기한·환불 조건은 안 적음(공식 도움말)
- **행사**: 지금 걸린 행사 없음 — Current Promo 도움말이 "There is no active promotion right now" 라 적고, 가격표·AI Info·MCP 랜딩 맨 위 띠의 `3BOOKS` 도 내려감. 가격표 FAQ 는 행사가 있을 때만 코드가 있으니 Current Promo 도움말을 보라고 함. 지난 행사 `3BOOKS`(첫 달 50% 할인 + 보너스 AI 크레딧 5,000, 첫 유료 구독을 하는 새 고객만)는 2026-11-30 에 끝났고, 그 전에 썼는데 할인·크레딧이 빠졌으면 앱 지원 채팅으로 확인을 청하라고 함. 2MILLION 은 2026-05-01, BIRTHDAY2026 은 2026-09-01 에 끝남. 학생·교육 할인은 없고, 지원 채팅에서 할인 코드를 만들어 주지도 않음(Current Promo 도움말, 2026-12-09). **등록된 비영리·자선 단체는 Solo 에 비영리 요금을 받을 수 있음** — 단체 자체 도메인 메일(Gmail 같은 무료 메일은 안 됨)로 앱 지원 채팅에 청하면 지원팀이 확인하고 코드를 보내 줌. 할인 폭은 안 적음(Billing & Credits·Current Promo 도움말, 2026-12-03). 가입 행사 보너스 크레딧은 체험이 끝나고 첫 결제가 된 뒤 들어옴(Billing & Credits 도움말). 무료 Claude Skills 7개 묶음은 결제와 상관없이 받을 수 있음(Current Promo 도움말). Billing & Credits 도움말의 "$1 offer" 는 Solo 에만 걸리고 Billing Portal 에서 Solo 를 골라야 $1 로 뜬다고 적지만, 누구에게 언제 주는지는 안 적음
- **지원 플랫폼 12곳**: Instagram · TikTok · LinkedIn · Facebook · X(Twitter) · Threads · Bluesky · Pinterest · YouTube · Slack · Discord · **Google Business Profile**. pricing.md(2026-11-24 기준, "이 목록이 전부")·MCP 랜딩·Social accounts 도움말·MCP Tools 도움말이 12곳으로 적고, AI Info(2026-11-28 확인이라 적음)도 이제 12곳임. 가격표·AI Info·MCP 랜딩 맨 아래의 사이트 꼬리말도 "One API and MCP server, 12 platforms" 로 바뀌어 "11 platforms" 문구가 공식 페이지에서 사라짐 (2026-12-09). Google Business Profile 은 위치마다 업데이트·이벤트·쿠폰 게시를 올리고(위치 소유자·관리자 권한 필요), 위치 하나가 계정 1개로 셈(구글 계정은 안 셈). MCP `blotato_create_post` 의 `platform` 값에 `googlebusiness` 가 있고 `locationId`·`event`·`offer`·`callToAction` 입력을 받음(2026-11-27). 분석은 LinkedIn·Slack·Discord·Google Business Profile 을 뺀 8곳, 댓글·DM 은 Instagram·Facebook 만(pricing.md·MCP 랜딩). **Slack** 은 채널에만 게시(워크스페이스에는 안 됨), 글 3,000자, JPEG·PNG·GIF 이미지 10장(장당 20 MB), 영상 안 됨. **Discord** 는 Blotato 봇을 서버에 넣고(서버 관리 권한 필요) 고른 텍스트·공지·포럼 채널에 게시함 — 글 2,000자, 이미지·영상 합쳐 10개(파일 크기는 서버 설정, 기본 20 MB), 스레드·포럼 글 지원, 음성·스테이지 채널과 태그가 필수인 포럼은 안 됨. 둘 다 연결한 채널 하나가 계정 1개로 셈(워크스페이스·서버는 안 셈)이고, 채널당 24시간 100개(모든 등급). MCP `blotato_create_post` 의 `platform` 값에 `slack`·`discord` 가 있음(Social accounts·Slack·Discord 도움말, 2026-11-21)
- MCP 도구는 35개임(Tools 도움말 — 계정·크레딧·게시·분석·댓글·DM·DM 자동화·콘텐츠 추출·시각물 생성·캘린더·업로드 URL). MCP 랜딩은 "2026-11-28 확인 때 36개"라 적어 Tools 도움말(35개, 도구 이름도 35개)과 어긋남(자사 홍보, 2026-12-03). pricing.md·AI Info 는 이제 도구 수를 안 적고 Tools 도움말을 가리킴. 시각물 도구 이름은 `blotato_list_design_templates`·`blotato_create_design`·`blotato_get_design_status` (2026-11-27)

#### 클로드로는 못 하는 것
- SNS 계정에 실제로 게시·예약하는 것. 클로드는 글을 써 줄 수만 있고 Instagram·TikTok 등에 올리지 못함 — Blotato 가 SNS 9곳의 공식 게시 API 를 대신 들고 있음. Slack·Discord 채널과 Google Business Profile 위치에도 올림(모두 12곳)
- 여러 계정(포함 5·50·100개, 넘으면 계정당 월 요금을 더 내고 늘림)을 한곳에 연결해 두고 예약 일정(9·14·16개월 앞까지)으로 돌리는 것. 클로드에는 예약 게시 큐가 없음
- Instagram·Facebook 댓글과 DM 에 답하고, 트리거로 DM 을 자동 발송하는 것(DM 자동화). 등급별 활성 연락처 한도 안에서 돔
- AI 이미지·영상 생성(flux·recraft·ideogram·luma·gpt-image·nano-banana·seedream 이미지, framepack·kling·luma·runway·minimax·veo2·veo3·gemini omni flash 1.1 영상 — 공식 차감표 기준)과 ElevenLabs 음성을 붙인 얼굴 없는 영상(대본·보이스오버·자막) 만들기
- 영상·글을 받아 플랫폼마다 형식에 맞게 다시 가공(리퍼포징)하는 것
- 게시·예약·댓글·DM 은 MCP 로 붙이면 클로드 대화 안에서 부를 수 있지만 실제 게시는 Blotato 가 함. 템플릿 기반 이미지·영상 생성도 MCP 로 부를 수 있으나, MCP 도구 입력에 모델을 고르는 칸은 없음(Tools 도움말·MCP FAQ, 2026-10-28)

#### 라이선스
- 독점 SaaS 서비스임. 자체 서버에서 돌릴 라이선스는 없음(자사 AI Info, 원문 열어 봄)
- 이용 약관(2026-05-18 개정, 원문 열어 봄): 사용자 콘텐츠의 소유권은 사용자에게 남지만, 올린 순간 Blotato 에 전 세계·비독점·무상·영구·취소 불가·완전 재허락 가능한 이용 허락을 주는 구조임. 서비스 운영 목적 한정("in connection with the Service")으로 적혀 있음. 분쟁은 개별 중재(30일 안에 거부 가능), 준거법은 미국 유타주
- AI 생성물의 상업적 이용 권리를 등급별로 다르게 두는지는 확인 못 함 — 약관 원문에 AI 생성물 조항 자체가 없음. 생성에 쓰는 외부 모델(Kling·Runway·Veo 등) 제공사 약관이 따로 걸리는지도 확인 못 함 — Blotato 약관 7조는 SNS·YouTube API 약관만 다루고, FAQs 도움말은 데이터 쪽만 적음(아래) (2026-12-09)
- **올린 콘텐츠로 AI 를 학습하지 않음**(FAQs 도움말): 올린 이미지·영상·글로 AI 모델을 학습·미세조정하지 않음. 이미지·영상 생성에는 외부 AI 제공사(OpenAI·Anthropic·Flux·Kling 등)를 쓰고, 그 제공사들은 자체 데이터 처리 정책을 따름. 프롬프트와 Brand Kit 설정은 제공사로 보내지만 올린 미디어 파일은 안 보냄 (2026-11-21)
- 공식 MCP 서버의 소스 저장소·라이선스는 확인 못 함 — 공식 문서에 저장소 링크가 없고 원격 호스팅만 안내함. 도움말 전체가 가리키는 GitHub 저장소는 `blotato-skills`·`n8n-nodes-blotato`·도움말 저장소에 이제 `blotato/contentskills`(아래)가 더해졌고, 그중 MCP 서버 소스는 없음 (2026-12-09). 조직 페이지의 공개 저장소 목록은 2026-11-21 에 `blotato-skills`·`n8n-nodes-blotato` 뿐이었고, 2026-12-09 에도 확인 못 함 — github.com 과 api.github.com 의 조직·사용자 저장소 목록이 모두 403 임
- **ContentSkills 는 MIT 오픈소스임**: 도움말 "Using ContentSkills with Blotato" 가 `github.com/blotato/contentskills` 를 가리키고, LICENSE 원문이 MIT(Copyright (c) 2026 Blotato)임. 짧은 세로 영상을 만드는 편집 웹 앱·영상 파이프라인과 글쓰기·예약 스킬(brand-brief·post-writer·post-grader·post-scheduler 등)을 담고, 내 컴퓨터에서 돌며 Claude Code·Codex·Cursor 등에 설치함(README). 예약은 따로 붙인 Blotato MCP 연결을 쓰고, 안 붙이면 글만 건넴. 편집기만은 포크해 자기 브랜드로 호스팅·판매(화이트라벨)할 수 있고, 저작권·허락 고지를 남겨야 하며 딸린 에셋·의존성은 각자 라이선스를 따름(공식 도움말·README·LICENSE 원문 열어 봄, 2026-12-09)

#### 출처
- [Blotato Pricing: Plans, Credits & Free Trial](https://www.blotato.com/pricing) — 공식 (원문 열어 봄)
- [pricing.md — 자사가 기계 판독용으로 낸 요금 카드(2026-11-24 기준)](https://www.blotato.com/pricing.md) · [help.blotato.com/llms-full.txt — 도움말 전체 1/3쪽](https://help.blotato.com/llms-full.txt) · [2/3쪽](https://help.blotato.com/llms-full.txt/1) · [3/3쪽](https://help.blotato.com/llms-full.txt/2) — 공식 (원문 열어 봄)
- [MCP Tools | Blotato Help](https://help.blotato.com/start-with-an-ai-agent/mcp/tools) — 공식 (원문 열어 봄)
- [Billing & Credits | Blotato Help](https://help.blotato.com/settings/billing-and-credits) — 공식 (원문 열어 봄)
- [AI Video Credits | Blotato Help](https://help.blotato.com/web-app-features/videos/ai-video-credits) — 공식 (원문 열어 봄)
- [Current Promo | Blotato Help](https://help.blotato.com/settings/current-promo) — 공식 (원문 열어 봄)
- [Connect your client (MCP) | Blotato Help](https://help.blotato.com/start-with-an-ai-agent/mcp/setup) — 공식 (원문 열어 봄)
- [MCP FAQs | Blotato Help](https://help.blotato.com/start-with-an-ai-agent/mcp/faqs) — 공식 (원문 열어 봄)
- [API keys | Blotato Help](https://help.blotato.com/settings/api-keys) — 공식 (원문 열어 봄)
- [Rate limits | Blotato Help](https://help.blotato.com/api-and-mcp-concepts/rate-limits) — 공식 (원문 열어 봄)
- [Social accounts | Blotato Help](https://help.blotato.com/settings/social-accounts) — 공식 (원문 열어 봄)
- [Slack API and MCP | Blotato Help](https://help.blotato.com/platform-publishing/platforms/slack) · [Slack | Blotato Help](https://help.blotato.com/social-accounts-and-platform-faqs/slack) — 공식 (원문 열어 봄)
- [FAQs | Blotato Help](https://help.blotato.com/support/faqs) — 공식 (원문 열어 봄)
- [Using ContentSkills with Blotato | Blotato Help](https://help.blotato.com/claude-skills/claude-skills/contentskills) · [blotato/contentskills LICENSE](https://github.com/blotato/contentskills/blob/main/LICENSE) · [README](https://github.com/blotato/contentskills/blob/main/README.md) — 공식 (원문 열어 봄, 저장소 파일은 raw.githubusercontent.com 로)
- [Terms of Service - Blotato](https://www.blotato.com/terms-of-service) — 공식 (원문 열어 봄)
- [Social Media MCP Server | Blotato](https://www.blotato.com/mcp) — 자사 홍보 (원문 열어 봄)
- [AI Info: Blotato Facts for AI Assistants](https://www.blotato.com/ai-info) — 자사 홍보 (원문 열어 봄)
- [How to Post to Social Media with Claude - Blotato](https://www.blotato.com/blog/post-to-social-media-with-claude) — 자사 홍보 (원문 열어 봄)

### Notion
[<kbd>↑ 목차</kbd>](#목차) [<kbd>☰ 한눈에 보기</kbd>](#한눈에-보기) [<kbd>← Blotato</kbd>](#blotato) [<kbd>Obsidian →</kbd>](#obsidian)

- **역할**: 기록
- **한 줄**: 문서·위키·데이터베이스·프로젝트 관리를 한 워크스페이스에 담는 협업 SaaS. Business 등급부터 Notion AI(Notion Agent, Notion Notetaker — 2026-12-01 에 AI Meeting Notes 에서 이름이 바뀜, Enterprise Search)와 트리거로 스스로 도는 Custom Agents 가 붙음
- **클로드와 잇는 법**: **공식 커넥터** — claude.ai 커넥터 디렉터리의 Notion(Notion 이 직접 냄, "Anthropic verified", 2025-11 등록). 실체는 Notion 이 호스팅하는 **공식 원격 MCP 서버** `https://mcp.notion.com/mcp`. 인증은 **OAuth**(브라우저에서 Notion 로그인, 사용자의 기존 Notion 권한을 그대로 따름). Business·Enterprise 는 워크스페이스 소유자가 개발자 포털에서 만든 **MCP 토큰**을 bearer 토큰으로 보내 브라우저 로그인 없이도 붙고, SAML SSO 를 쓰는 Enterprise 는 회사 ID 공급자가 동의 화면 없이 허락하는 enterprise-managed 인증도 됨. 게스트는 못 붙음(멤버만). Notion 공식 연결 문서는 이 주소를 기본으로 안내하고, 옛 SSE 주소 `https://mcp.notion.com/sse` 는 **2027-02-23 에 닫는다**고 공지했고("Notion will retire the legacy HTTP with Server-Sent Events (SSE) endpoint … on February 23, 2027"), SSE 만 되는 클라이언트는 Streamable HTTP 를 받는 판으로 올리라고 함(개발자 변경 기록 2026-11-11). 커넥터 도구는 모든 등급에 노출되지만 연결 앱까지 찾는 AI 검색·회의록 조회·여러 데이터 소스에 걸친 SQL 무제한·일부 검색 필터는 **Business·Enterprise(Notion AI 포함)** 에서만 되고, 그 밖 등급은 키워드 검색으로 물러서고, 여러 데이터 소스 SQL 은 안 돌며, 단일 데이터 소스 SQL 은 워크스페이스 사람·연결된 앱 전체가 같이 쓰는 시간당 허용량에 묶임(Notion 개발자 문서 원문). 2026-12-04 에 여러 데이터 소스 전용 도구 `notion-query-multiple-data-sources` 를 폐기하고 목록에서 뺐음 — `notion-query-data-sources` 의 SQL 모드에 데이터 소스 URL 을 여럿 넘기면 같은 조인·합계가 되고, 옛 이름 호출은 당분간 SQL 모드로 넘어감(개발자 변경 기록 2026-12-04). 따로 자체 호스팅용 공식 로컬 서버 `@notionhq/notion-mcp-server`(v2.6.1 · 2026-10-29, MIT)가 있으나 Notion 이 README 와 개발자 문서 양쪽에 "더 이상 적극 유지하지 않음, 원격 MCP 를 쓰라"고 적음 — 이쪽은 Notion 통합 토큰(`NOTION_TOKEN`)과 페이지마다 연결 추가가 필요함. 반대 방향으로 Notion 3.6(2026-07-01)의 **External Agents** 로 Claude 를 Notion 안의 에이전트로 부를 수 있음 — Claude·Cursor 가 첫 둘이고, **Claude agents in Notion** 은 베타·Business·Enterprise 전용, Notion credits 로 과금, 자기 Anthropic 계정은 못 씀, Enterprise·HIPAA 워크스페이스는 기본 꺼짐(Notion 릴리스 노트·도움말 원문)
- **확인한 날짜**: 2026-12-10

#### 무료·유료와 이용 조건

| 구분 | 조건 |
|---|---|
| 분류 | 부분 무료 |
| 개인 이용 | Free 로 가능함 |
| 상업·업무 이용 | 개인용 약관(Personal Use Terms)은 개인 이용에만 걸리고, **조직·회사를 대신해 쓰거나 Plus·Business·Enterprise 구독이면 Master Subscription Agreement(MSA)** 만 걸림. MSA 에 Free 등급을 업무에 못 쓴다는 문장은 없음 — 업무에 Free 를 써도 약관 위반은 아님. 다만 가격표는 Free 를 "개인용"으로 소개하고, Free 워크스페이스는 혼자면 5,000 · 멤버가 둘 이상이면 1,000 블록에서 막힘. MSA 는 2026-08-17 개정본 |
| 생성물의 상업적 이용 | Notion AI 의 입력·출력은 고객의 Customer Data 이고(Notion AI 보충 약관), Customer Data 의 소유권은 고객에게 있음(MSA 3.1). 개인 약관도 출력을 User Content 에 넣고 소유권을 주장하지 않음. 출력이 유일하지 않아 다른 사람과 같거나 비슷할 수 있다는 단서가 붙음. 같은 보충 약관(2026-07-27 개정 — 본문의 "Last updated: July 27, 2026" 으로 확인)이 Notion AI 와 출력의 쓰임을 막는 조항을 둠 — Notion 과 경쟁하는 기반 모델 개발, 출력을 사람이 다 쓴 것처럼 속이기, 스팸·선거 운동물 만들기("to develop foundation models or other large scale models that compete with Notion or Notion AI; (ii) to mislead any person that Output from the Services was solely human generated; (iii) to generate spam or content for dissemination in electoral campaigns"). Notion 은 고객 데이터로 AI 모델을 학습하지 않는다고 적음("Notion does not use your Customer Data … to train"). 등급으로 나누는 문구는 없음. Notion AI 전체는 Business 이상에만 있음 |

- 이 절의 출처: [Personal Use Terms of Service](https://www.notion.so/Personal-Use-Terms-of-Service-00e4e5d0f2b9411cbee6493f15779500) — 공식(원문 열어 봄) · [Master Subscription Agreement](https://www.notion.so/Master-Subscription-Agreement-4e1c5dd3e3de45dfa4a8ed60f1a43da0) — 공식(원문 열어 봄) · [Notion AI and Notion Credit Supplementary Terms](https://www.notion.so/fa9034c8b5a04818a6baf3eac2adddbb) — 공식(원문 열어 봄 · 2026-11-22 은 헤드리스 브라우저). 2026-11-10 에는 셋 다 notion.notion.site 판을 다시 봄 — r.jina.ai 는 앞 7–8 KB 에서 잘려, MSA·AI 보충 약관은 공개 페이지 데이터(`api/v3/loadPageChunk`)로 전문을 받음. 2026-11-22 에는 헤드리스 브라우저로 notion.notion.site 판을 열어 AI 보충 약관은 끝까지 봄("Last updated: July 27, 2026", 위 금지 조항·학습 안 함·출력이 유일하지 않다는 문구 그대로) — 공식(헤드리스 브라우저). 2026-11-28 에는 세 장 다 공개 페이지 데이터(`api/v3/loadPageChunk`)로 전문을 받음 — MSA "effective August 17, 2026", MSA 3.1 "Customer retains all right, title, interest and ownership of the Customer Data", 개인 약관 갈래 조항("These Terms apply to personal use of the Services only. If you are accessing or using the Service on behalf of an organization … exclusively governed by … Master Subscription Agreement"), AI 보충 약관 "Last updated: July 27, 2026" 그대로임 — 공식(원문 열어 봄). 개인 약관 발효일은 "effective as of April 5, 2024"(새 사용자) · "May 4, 2024"(기존 사용자)이고, 본문 맨 끝(연락처 아래)에 "Last updated: September 29, 2025" 가 있음 — 2026-12-04 에 공개 페이지 데이터로 전문을 받아 확인함(페이지 마지막 편집 2025-09-29 UTC 와 맞음). 같은 날 MSA "effective August 17, 2026" · AI 보충 약관 "Last updated: July 27, 2026" 도 그대로임 — 공식(원문 열어 봄)

#### 요금과 등급별 권한
| 등급 | 월 요금 | 연 결제 시 | 할 수 있는 것 · 한도 |
|---|---|---|---|
| Free | $0 | — | 혼자 쓰는 워크스페이스는 5,000 블록, 멤버가 둘 이상이면 1,000 블록까지(지워도 안 줄고, 넘으면 3일 유예 뒤 새 블록 못 만듦, API·MCP 로 넣은 블록도 셈 — 도움말 "Every Free workspace has a block limit"). 워크스페이스 전체 파일 저장 512 MB(넘으면 다음 날 점검 때 새 업로드가 멈춤). 파일당 업로드 5 MB. 페이지 기록 7일. 외부 게스트 10명. 차트 1개. **Notion AI 는 제한된 체험(Limited Trial)만** |
| Plus | $12 / 멤버 | $10 / 멤버 / 월 (연 $120) | 블록 무제한, 파일당 약 5 GB, 워크스페이스 파일 저장 256 GB + 멤버당 5 GB, 페이지 기록 30일, 게스트 무제한, 차트 무제한, 기본 연결(Slack·Google Drive). **Notion AI 는 Free 와 같은 제한된 체험** |
| Business | $24 / 멤버 | $20 / 멤버 / 월 (연 $240) | **Notion AI 포함** — Notion Agent, Notion Notetaker(옛 AI Meeting Notes), Enterprise Search(연결 앱 검색, 베타), Research mode. 멤버마다 매달 AI 크레딧이 붙음 — Standard 1,500(Notion 이 모델을 고르는 Auto 작업: Notion Agent·글쓰기·번역·AI 블록. Notion Notetaker 와 Database Autofill 은 지금은 크레딧을 안 깎음 — 도움말 "Database Autofill and Notion Notetaker do not currently reduce credit balance, but may in the future as functionality evolves.", 같은 도움말 표에 한 시간 회의 약 10 Standard 크레딧 어림이 남아 있음, 전에 적었던 2026-12-01 시작일은 2026-11-28 도움말 셋 어디에도 없음) · Select 500(모델을 직접 고른 작업·자기용 Custom Agents). 둘은 따로 세고 결제 주기 시작에 초기화되며("reset monthly, at the start of your billing cycle") 남은 것은 이월 안 됨. 다 쓰면 그 기능이 다음 달까지 멈추고, 관리자가 허락하면 워크스페이스 Notion credits 로 이어 씀(새 워크스페이스 2026-10-19 · 기존 워크스페이스 2026-11-02 부터, 등급·계약에 따라 양이 다를 수 있음). 페이지 기록 90일. 워크스페이스 파일 저장 512 GB + 멤버당 10 GB. 비공개 팀스페이스, SAML SSO, 도메인 확인, 행 단위 데이터베이스 권한(데이터베이스 전체를 열지 않고 담당자로 지정된 행만 보게 함), 최신 페이지에 검증 배지, 프리미엄 연결(GitHub·Asana 등). **Custom Agents** 는 기본으로 만든 사람의 Select 크레딧을 쓰고, 관리자가 워크스페이스 Notion credits 로 예산을 줄 수 있음. Notion credits 는 Business·Enterprise 의 애드온 — 월 결제 1,000 크레딧당 $10(매달 초기화), 연 결제 1,000 크레딧당 $13(갱신 때 만료), 쓰지 않은 것은 이월 안 됨. 제품 안에서 살 때는 등급의 결제 주기를 따라 월 결제 등급은 월 credits 만, 연 결제 등급은 연 credits 만 살 수 있고("Users on monthly plans can buy monthly credits. Users on annual plans can buy annual credits."), 영업팀과 계약한 곳은 월·연·온디맨드를 다 살 수 있음(온디맨드 단가 공개 안 됨, 약관상 분기 후불·지정 등급만, 차감은 월 → 연 → 온디맨드 순). Standard·Select 크레딧은 약관이 말하는 "Notion Credits" 가 아니고 Notion Credit Limit 에도 안 셈(도움말 원문). 관리자가 사고, 비싼 모델·Workers 도 이것을 씀. Custom Agents 의 MCP 연결은 Business·Enterprise 만. Notion MCP 토큰(소유자가 만듦, 브라우저 로그인 없이 연결). API·MCP 요청 한도는 연결당 분당 600(다른 등급 180) |
| Enterprise | 문의 | 문의 | Business 전부 + 페이지 기록 무제한(가격표 비교표는 Enterprise 칸을 "Custom" 으로 적음, 2026-11-16), Notion AI 를 쓸 때 LLM 공급자 쪽 데이터 무보존(ZDR — 다른 등급은 30일 보존), SCIM 사용자 관리, 감사 로그, 외부 공유·게스트를 막는 고급 보안 통제, DLP·SIEM 연결, 도메인 관리, Notion MCP 로 붙일 수 있는 AI 앱을 관리자가 허용 목록으로 제한, 관리자가 한 번 걸면 멤버마다 승인할 필요 없는 enterprise-managed 연결(회사 ID 공급자 — Okta 등 — 나 Claude 의 팀 확인으로, SAML SSO 필요) |

- **Notion AI 가 어디에 들어 있는지**: 따로 사는 애드온이 아니라 **Business·Enterprise 에 포함**되고, Free·Plus 는 "제한된 수의 무료 AI 응답"만 받음 (공식 도움말·가격표 원문). 등급에 든 Standard·Select 크레딧을 넘는 사용, 비싼 모델, 워크스페이스 예산으로 도는 Custom Agents 만 등급 요금과 별도로 Notion credits 를 씀. Notion MCP·API 의 일상적인 읽기·쓰기는 크레딧을 안 씀(속도 제한만 걸림). Notion AI 의 이미지 생성·편집은 베타 동안 크레딧과 따로 사용자마다 24시간 10회 · 30일 30회로 묶이고, 창이 굴러가며 풀림 (공식 도움말 원문). Apple App Store·Google Play 로 결제한 구독은 Notion credits 를 못 사서, Standard·Select 가 떨어지면 다음 결제 주기까지 멈춤 — 사려면 앱스토어 구독을 취소해 만료시킨 뒤 notion.com 결제로 옮겨야 함 (공식 도움말 원문)
- **가격표의 MCP 칸**: 비교표의 `Advanced MCP tools` 줄이 Business·Enterprise 에만 표시됨 — "cross database analysis, calendar scheduling, meeting notes and Enterprise Search" 와 더 높은 요청 한도. 그런데 개발자 문서는 캘린더 도구를 "available on all Notion plans in user-authorized MCP connections, but not workspace-owned connections" 라고 적어, 일정 잡기의 등급을 둘이 다르게 말함 — 도구 동작은 개발자 문서가 더 자세함. 같은 비교표의 `Skills library`(팀과 나누는 에이전트용 지시문)는 네 등급 다 표시됨 (가격표·개발자 문서 원문, 2026-12-10)
- **월 결제가와 연 결제가**: 가격표 화면의 기본 토글이 연 결제라 $10 · $20 이 먼저 보임. 월 결제 $12 · $24 는 가격표 HTML 에 든 요금 데이터(`plus_monthly_usd_202407` · `business_monthly_usd_202505`)로 확인함. Enterprise 는 화면에 "Custom pricing" 만 나옴 — HTML 데이터에 Enterprise 값도 들어 있으나 공개 가격이 아니라 채택 안 함
- **2025–2026 사이 바뀐 점**:
  - 2025-05-13 Notion 2.51 에서 "Business·Enterprise 에 Notion AI 포함"으로 요금제를 바꿈(그때 문구는 "무제한", 지금 도움말은 사용량 허용치를 둠). 같은 때 별도 AI 애드온(멤버당 월 $8, 연 결제 기준) 신규 판매를 멈추고 Business 가 $15 → $20(연 결제)으로 올랐다는 것은 제3자 값임 — 확인 못 함: 릴리스 노트에 그 문장이 없고, 가격표 HTML 에는 옛 AI 애드온 상품(월 $10 · 연 $96)과 지금 Business 단가(`business_*_202505`)만 있어 옛 단가가 안 나옴, 옛 가격표 사본을 볼 웹 아카이브는 사본(2025-05-04 · 2025-06-03)이 있다고 답하지만 사본 본문은 연결이 끊기거나 이 실행의 권한 판정에 막혀 못 받음 (2026-11-16)
  - 2026-02-24 Notion 3.3 에서 Custom Agents 정식 출시, 2026-05-03 까지 무료 체험, 2026-05-04 부터 Business·Enterprise 의 애드온인 Notion credits 로 과금 (공식 릴리스 노트 원문)
  - 2026-07-01 Notion 3.6 에서 External Agents(Claude·Cursor), AI Meeting Notes 화자 구분·오디오 파일 업로드, Custom Agents 의 MCP 연결 5개 추가(Mercury·Mixpanel·Miro·Box·ClickHouse), Notion CLI 의 Windows 설치 발표. "Notion MCP 사용량이 한 달에 10배" 는 자사 홍보 (공식 릴리스 노트 원문)
  - 2026-07-24 Workers 베타 — Business·Enterprise 에서 베타 동안 무료 체험("Workers are free to try during the beta on Business and Enterprise plans"), 전에 가격표에 있던 "Requires Notion credits" 문구는 2026-11-28 가격표에 없음. 2026-07-31 AI Meeting Notes 가 Custom Agents 의 트리거가 됨 (공식 릴리스 노트·가격표 원문)
  - 2026-09-15 Notion 3.7 에서 팀 스킬을 SKILL.md 파일로 Claude Code·Codex·Cursor 등에 내려받게 됨("Notion writes the skill as a SKILL.md file", MCP 도구 `notion-download-skill`). 같은 때 Notion Agent 의 사용자 지정 MCP 연결(베타, Business·Enterprise)과 Agent SDK 공개 베타 (공식 릴리스 노트 원문)
  - 2026-10-13 Notion 3.8 에서 관리자가 MCP 로 붙은 AI 도구를 누가 붙였는지·마지막 사용 시각을 보고 사람별로 끊는 MCP 제어, Notion Agent·Custom Agents 의 MCP 연결 150개 넘게, Skills API, 데이터베이스 열 권한, ChatGPT Plus·Pro 구독으로 Notion AI 사용 발표 (공식 릴리스 노트 원문)
  - 2026-10-19 새 크레딧 체계(Standard·Select·Notion credits), 모델 라우터 Auto 개편("Opus 5.5 와 비슷한 결과를 평균 약 90% 낮은 비용으로" 는 자사 홍보), ChatGPT Plus·Pro·Go 를 개인 Notion Agent 에 연결, BYOK(Enterprise 비공개 알파), Notion MCP 의 메모리 동기화 발표 (공식 릴리스 노트·도움말 원문). 가격표의 Custom Agents 문구 "Free to try, then $10 per 1,000 monthly Notion credits" 는 2026-11-28 가격표에서 없어졌고, Select 크레딧 설명에 "plus Custom Agents you own and Routines (coming soon)" 이 붙음. 크레딧 도움말은 여전히 "Notion uses free credits first, followed by monthly credits and then annual credits." 라고만 적고 free credits 가 무엇인지는 안 적음 (2026-11-28)
  - 2026-12-01 AI Meeting Notes 를 **Notion Notetaker** 로 새로 냄 — 어느 화상회의 도구든 받아 적고 요약·할 일을 내며 캘린더로 자동 시작, Zoom·Google Meet 은 화자 구분, 소유자가 저장 위치·동의 안내·전사본 보존 기본값을 정함. 가격표 Business 칸에 같은 이름으로 들어가고 등급·가격 변화는 없음 (공식 릴리스 노트·가격표 원문)
- **Notion AI 에이전트 기능**: 개인용 **Notion Agent** 는 사용자가 부를 때만 움직이고 그 사용자가 볼 수 있는 것 전체에 접근함. **Custom Agents** 는 일정·Slack 메시지·메일·캘린더 이벤트·데이터베이스 변경 같은 트리거로 스스로 돌고, 허락한 범위만 보고, 팀과 공유됨. Slack·Notion Mail·Notion Calendar 와 MCP 연결(Linear·Figma·HubSpot 등)에 붙음. 워크스페이스 예산으로 도는 에이전트는 한 잔고를 같이 쓰고 모자라면 자동으로 멈춤. 자기용 에이전트는 만든 사람의 Select 크레딧이 떨어질 때까지 돌고 그 뒤 같은 규칙을 따름. 요금제를 Free·Plus 로 내리면 기존 Custom Agents 는 꺼지되 지워지지 않음 (공식 릴리스 노트·도움말 원문)

#### 클로드로는 못 하는 것
- Notion 안에서 이벤트를 받아 스스로 도는 Custom Agents — 데이터베이스 항목이 바뀌거나 Slack·메일·캘린더 이벤트가 오면 깨어나 일하는 것. Notion MCP 에 Custom Agent 세션을 시작·메시지·중지하는 도구가 있어 Claude 가 이미 만든 에이전트를 부를 수는 있지만, 트리거를 받아 깨어나는 것은 Notion 쪽 기능이고 MCP 에 Notion 이벤트를 구독하는 도구는 없음
- Notion Notetaker(2026-12-01 전 이름 AI Meeting Notes) — Notion 이 회의를 받아 적고 화자를 나눠 요약하는 기능. MCP 의 회의록 조회 도구(Business 이상 + Notion AI)로 **이미 만들어진 회의록을 읽을 수는** 있고, 2026-11-16 부터 빈 전체 페이지 회의록을 만들거나(`notion-create-meeting-note` — 캘린더 일정을 주면 그 일정의 기존 회의록을 돌려주거나 새로 만듦, 넣은 글은 Notes 탭에 들어감) 회의록을 일정에 묶거나(`notion-link-meeting-note-to-calendar-event`) 보통 데이터베이스를 회의 데이터베이스로 바꿀(`notion-convert-to-meetings-database`) 수도 있음. 하지만 Claude 커넥터로 회의를 녹음·받아 적지는 못함
- Notion 개발자 문서의 MCP 도구 목록(2026-12-10 기준 범주별 도구 참고 문서 마크다운판의 지금 쓰는 고유 `notion-*` 도구 이름 70개 — 2026-12-04 에 `notion-query-multiple-data-sources` 가 빠지고, 사이드바 목록 도구 넷(`notion-list-recent-pages`·`notion-list-favorite-pages`·`notion-list-shared-pages`·`notion-list-private-pages`)이 `notion-list-pages` 하나로 합쳐짐(옛 이름은 도구 목록을 캐시한 클라이언트에서 아직 불림, 합친 날짜는 변경 기록에 없음). 2026-11-16 에 회의록 도구 셋이 더해짐. 도구 FAQ 의 전체 도구 표는 그 셋이 빠진 67개. 2026-10-29 에 바뀐 내역 보기, 2026-11-03 에 과거 버전 되돌리기가 더해짐)에 **공유·권한 설정, Notion Sites 게시가 없음** — 이것들은 Notion 앱에서 해야 함. 과거 시점의 페이지·데이터베이스를 읽는 것(`notion-view-version`), 두 시점 사이에 무엇을 누가 바꿨는지 보는 것(`notion-get-version-changes`), 페이지·데이터베이스를 과거 시점으로 되돌리는 것(`notion-restore-version` — 그 뒤의 남의 편집·댓글까지 지우므로 첫 호출은 무엇이 되돌려지는지만 보여 주고 `user_confirmed: true` 로 다시 불러야 실행됨, 하위 페이지는 따로)은 MCP 로 됨 — 셋 다 등급의 기록 보존 기간까지만. 사람이 Notion 에서 받아들이거나 거절하는 제안 편집(Business·Enterprise)도 MCP 로 됨. 페이지·데이터베이스를 휴지통으로 옮기고 되살리는 것, Notion Calendar 일정 만들기·고치기는 이제 MCP 로 됨. 파일 업로드(파일당 20 MiB)와 데이터베이스 뷰 만들기·고치기(표·보드·타임라인·캘린더·차트 등 10종)는 MCP 로 됨. claude.com 커넥터 페이지(2026-12-10 에 `claude.com/marketplace/connectors/notion` 으로 옮겨짐)는 도구 69개를 그대로 보여 줌 — 페이지 HTML 의 도구 목록을 도구 FAQ 표(67개)와 맞춰 보니 표에 없는 옛 이름 일곱(사이드바 목록 넷·`notion-query-multiple-data-sources`·`notion-delete-data`·`notion-complete-mcp-setup`)이 있고 `notion-ai-search`·`notion-get-version-changes`·`notion-restore-version`·`notion-list-pages`·`notion-delete-databases` 다섯이 없음(67 − 5 + 7). 그래서 커넥터 페이지 목록에는 바뀐 내역 보기·되돌리기·회의록 도구 셋·목록 합치기·질의 도구 폐기가 아직 안 들어감. `notion-delete-data` 가 `notion-delete-databases` 의 옛 이름인지는 확인 못 함. 실제로 붙였을 때 어느 목록이 뜨는지는 확인 못 함 — 연결해 보지 않음 (2026-12-10)
- 여러 사람이 같은 페이지를 실시간으로 같이 편집하는 화면, 알림·멘션 흐름은 Notion 앱의 것임

#### 라이선스
- **독점 SaaS** 임 (Notion Labs, Inc.). 이용 조건은 Notion 약관을 따름
- 로컬 공식 MCP 서버 `@notionhq/notion-mcp-server` 만 MIT(© 2025 Notion Labs, Inc. — 저장소 LICENSE 원문으로 확인). 원격 MCP(`mcp.notion.com`)는 호스팅 서비스라 코드 라이선스 해당 없음

#### 출처
- [Notion connector — Claude](https://claude.com/marketplace/connectors/notion) — 공식 (원문 열어 봄: 도구 목록, 등록일, URL. 옛 주소 `claude.com/connectors/notion` 은 이리로 넘어감)
- [makenotion/notion-mcp-server README · LICENSE · package.json](https://github.com/makenotion/notion-mcp-server) — 공식 (원문 열어 봄)
- [Notion Pricing Plans](https://www.notion.com/pricing) — 공식 (원문 열어 봄: 등급별 한도, 연 결제가, HTML 요금 데이터의 월 결제가)
- [Notion credits & pricing for Custom Agents — Notion Help](https://www.notion.com/help/buy-and-track-notion-credits-for-custom-agents) — 공식 (원문 열어 봄)
- [Manage your AI credits](https://www.notion.com/help/manage-your-ai-credits) · [Standard, Select, and Notion credits eligible features](https://www.notion.com/help/standard-select-and-notion-credits-eligible-features) · [What are Notion credits?](https://www.notion.com/help/what-are-notion-credits) — 공식 (원문 열어 봄: Standard 1,500 · Select 500, 연 결제 credits $13, MCP·API 는 크레딧 안 씀)
- [MCP connections for Notion Custom Agents — Notion Help](https://www.notion.com/help/mcp-connections-for-custom-agents) — 공식 (원문 열어 봄: Business·Enterprise 만)
- [What is Notion AI? FAQs](https://www.notion.com/help/notion-ai-faqs) — 공식 (원문 열어 봄: Business·Enterprise 포함, 사용량 허용치, Free·Plus 제한된 무료 응답, 이미지 생성 베타 한도)
- [Images, files & media — Notion Help](https://www.notion.com/help/images-files-and-media) · [Understanding block usage](https://www.notion.com/help/understanding-block-usage) · [File storage limits in Notion](https://www.notion.com/help/file-storage-limits-in-notion) — 공식 (원문 열어 봄: Free 5 MB, 유료 5 GB, 혼자 5,000 · 둘 이상 1,000 블록, 워크스페이스 저장 512 MB · 256 GB · 512 GB)
- [Connect AI tools with Notion MCP — Notion Help](https://www.notion.com/help/notion-mcp) · [Notion MCP — Notion Docs](https://developers.notion.com/guides/mcp/overview) · [Connect to Notion MCP](https://developers.notion.com/guides/mcp/get-started-with-mcp) · [Supported tools](https://developers.notion.com/guides/mcp/mcp-supported-tools)(범주별 도구 문서 7장으로 나뉨) · [Work together in Notion — 도구 참고](https://developers.notion.com/guides/mcp/tools-comments-reference) · [Hosting Notion MCP locally](https://developers.notion.com/guides/mcp/hosting-open-source-mcp) — 공식 (원문 열어 봄)
- [Changelog — Notion Docs](https://developers.notion.com/page/changelog) — 공식 (원문 열어 봄: 2026-10-20 connector-search, 2026-10-27 제안 편집·과거 버전 보기, 2026-10-29 바뀐 내역 보기, 2026-11-03 과거 버전 되돌리기, 2026-11-16 회의록 도구 셋, 2026-12-04 여러 데이터 소스 질의 도구 폐기)
- [Use Claude agents in Notion — Notion Help](https://www.notion.com/help/use-claude-agents-in-notion) — 공식 (원문 열어 봄)
- [Manage databases and views — 도구 참고](https://developers.notion.com/guides/mcp/tools-databases-reference) · [Manage your time — 도구 참고](https://developers.notion.com/guides/mcp/tools-calendars-reference) — 공식 (원문 열어 봄: SQL 등급별 한도, 캘린더 도구는 모든 등급의 사용자 인증 연결)
- [Notion MCP tool FAQs](https://developers.notion.com/guides/mcp/tools-faqs) · [Request limits](https://developers.notion.com/reference/request-limits) · [Notion MCP rate limits](https://developers.notion.com/guides/mcp/rate-limits) — 공식 (원문 열어 봄: 전체 도구 표 71행, 연결당 분당 600 · 180. MCP 토큰·enterprise-managed 인증은 Connect to Notion MCP 의 FAQ)
- [May 13, 2025 – Notion 2.51](https://www.notion.com/releases/2025-05-13) · [February 24, 2026 – Notion 3.3: Custom Agents](https://www.notion.com/releases/2026-02-24) · [July 1, 2026 – Notion 3.6: External Agents](https://www.notion.com/releases/2026-07-01) · [July 24, 2026 – Workers](https://www.notion.com/releases/2026-07-24) · [July 31, 2026 – AI Meeting Notes can now trigger Custom Agents](https://www.notion.com/releases/2026-07-31) · [September 15, 2026 – Notion 3.7](https://www.notion.com/releases/2026-09-15) · [October 13, 2026 – Notion 3.8](https://www.notion.com/releases/2026-10-13) · [October 19, 2026 – AI credits](https://www.notion.com/releases/2026-10-19) · [December 1, 2026 – Introducing: Notion Notetaker](https://www.notion.com/releases/2026-12-01) — 공식 (원문 열어 봄. 고객 인용·"사용량 10배" 같은 수치는 자사 홍보)
- [What Happened to the Notion AI Add-On? — usecarly](https://www.usecarly.com/blog/notion-ai-pricing-change/) · [Notion AI Pricing 2026 — felloai](https://felloai.com/notion-ai-pricing/) — 제3자 (검색 요약: 2025-05-13 애드온 판매 중단, 기존 가입자 유지, Business $15 → $20)

### Obsidian
[<kbd>↑ 목차</kbd>](#목차) [<kbd>☰ 한눈에 보기</kbd>](#한눈에-보기) [<kbd>← Notion</kbd>](#notion) [<kbd>Jev →</kbd>](#jev)

- **역할**: 기록
- **한 줄**: 내 컴퓨터 폴더(볼트)에 든 마크다운 파일을 링크·그래프·플러그인으로 엮어 쓰는 로컬 우선 노트 앱. 동기화(Sync)와 웹 게시(Publish)는 유료 부가 서비스임
- **클로드와 잇는 법**: 공식 커넥터 없음(`claude.com/connectors/obsidian` 이 `claude.com/marketplace/connectors/obsidian` 으로 넘어가 404 — 원문 열어 봄, 2026-12-11), Obsidian 이 내는 MCP 서버 없음(공식 도움말에 MCP 언급 없음). 2026-11-25 부터 Obsidian 도움말이 스킬 묶음을 "Obsidian Connectors" 라 부르지만 MCP 커넥터가 아니라 아래 4번의 스킬 플러그인임 — 경로는 넷임 (공식 도구를 CLI·Headless 로 나눠 아래 `클로드와 잇는 경로` 표에 다섯 줄로 적음)
  1. 커뮤니티 플러그인 **Local REST API with MCP**(coddingtonbear, MIT, v5.6.0 · 앱 1.15.1 이상, 데스크톱 전용 — 5.6.0(2026-11-26)에서 `..` 경로를 거부하는 보안 수정) — 플러그인이 MCP 서버를 내장함. `https://127.0.0.1:27124/mcp/`(자체 발급 인증서) 또는 `http://127.0.0.1:27123/mcp/`(설정에서 켜야 함). 인증은 플러그인 설정의 API 키를 `Authorization: Bearer` 헤더로 보냄. 별도 파이썬 서버 `mcp-obsidian`(MarkusPfundstein, MIT, `uvx mcp-obsidian`, 환경 변수 `OBSIDIAN_API_KEY`)도 같은 플러그인에 붙음
  2. 공식 **Obsidian CLI**(`obsidian`, 앱 1.12 설치본 이상 · 1.12.7+ 권장) — 인증 없음, 대신 데스크톱 앱이 떠 있어야 함. 공식 **Obsidian Headless**(`npm install -g obsidian-headless`, 명령 `ob`, 오픈 베타, Node.js 22+) — Obsidian 계정 로그인(`ob login`, 2FA 지원)과 Sync/Publish 구독이 필요함
  3. Claude Code 가 볼트 폴더의 `.md` 파일을 직접 읽고 고침 — 인증 없음(파일 시스템 권한만)
  4. 공식 **Obsidian Skills**(`obsidianmd/obsidian-skills`, MIT, 플러그인 1.2.3) — MCP 서버가 아니라 에이전트에게 Obsidian 마크다운·Bases·Canvas 형식과 CLI·Headless 쓰는 법을 가르치는 Agent Skills 묶음임. 2026-11-25 부터 **Claude 공식 플러그인 디렉터리**에 올라 claude.ai 에서 Obsidian 을 찾아 더함(옛 ZIP 손 업로드 절차는 도움말에서 지워짐). Claude Code 는 `claude plugin marketplace add obsidianmd/obsidian-skills` 뒤 `claude plugin install obsidian@obsidian-skills` 로 깖. 인증 없음. ChatGPT(Codex·Dots 에서도 됨)·Cursor·Grok Bot·Hermes Agent 에도 공식 플러그인으로, Kiro 에는 `kiro-cli powers install obsidian` 으로 올라 있고, Antigravity·Muse·GitHub Copilot·OpenCode 는 저장소 주소로 깖(Muse 는 Meta 클라우드에서 돌아 obsidian-cli 스킬이 안 됨) (공식 도움말 `Connectors`, 2026-11-26 수정). Claude 쪽 목록 페이지는 로그인 뒤에만 열려 필요한 Claude 요금제는 확인 못 함 — `claude.ai` 가 로그인 없이 403 (2026-12-11)
- **확인한 날짜**: 2026-12-11

#### 무료·유료와 이용 조건

| 구분 | 조건 |
|---|---|
| 분류 | 부분 무료 — 앱 본체는 모든 기능·용도가 무료이고 Sync·Publish 만 유료 부가 서비스임. 앱만 쓰면 `무료` 와 같음 |
| 개인 이용 | 무료로 가능함 |
| 상업·업무 이용 | 무료로 가능함. **2025-02-20 부터 Commercial license 가 선택 사항**이 됨. 그 전에는 직원 2명 이상 회사에서 업무용으로 쓰면 Commercial license($50/사용자/년) 구입이 필수였음 — **옛 글의 "업무용은 유료"는 지금 틀림**. 지금 도움말: 직원 수만큼 사야 하느냐는 물음에 "No. Obsidian is 100% free to use". 약관(2025-02-20 개정)도 영리 조직·정부의 상업 이용을 무료로 허용함. 단 약관 제한 조항에 "다른 사람에게 서비스를 제공하는 데 소프트웨어를 쓰지 않음"이 있음 |
| 생성물의 상업적 이용 | 해당 없음 — 생성 기능이 없음. 노트의 소유권은 사용자에게 있고 Obsidian 은 권리를 주장하지 않는다고 License overview 에 적혀 있음 |

- 이 절의 출처: [Commercial license — Obsidian Help 원문](https://github.com/obsidianmd/obsidian-help/blob/master/en/Teams/Commercial%20license.md) — 공식 (원문 열어 봄) · [Obsidian is now free for work](https://obsidian.md/blog/free-for-work/) — 자사 홍보(원문 열어 봄) · [License overview](https://obsidian.md/license) · [Terms of service](https://obsidian.md/terms) — 공식 (원문 열어 봄)

#### 요금과 등급별 권한
| 등급 | 월 요금 | 연 결제 시 | 할 수 있는 것 · 한도 |
|---|---|---|---|
| 앱 (개인·업무) | $0 | — | 개인·업무·비영리 모두 무료. 계정 없이 설치해 씀. 2025-02-20 부터 업무용 Commercial license 가 선택 사항이 됨 (공식 도움말) |
| Commercial license (선택) | 월 결제 없음 | $50 / 사용자 / 년 | 앱 기능 차이 없음(공식 도움말: "does not provide any functional benefits"). 좌석 단위, 기기 수 무관. 25석 이상이면 Enterprise 페이지에 후원 조직으로 실림. Sync·Publish·Catalyst 는 포함 안 됨. 환불 불가 (가격표 원문) |
| Catalyst (개인 후원, 선택) | 일회 결제 | $25 / $50 / $100 (Insider / Supporter / VIP) | 조기 접근 버전, 내부 채널, 배지. 기능 차이는 조기 접근뿐 (공식 도움말) |
| Sync Standard | $5 | $4 / 월 | 볼트 1개, 총 1 GB, 파일당 5 MB, 버전 기록 1개월, 기기 무제한, 공유 볼트 됨, 종단간 암호화 |
| Sync Plus | $10 | $8 / 월 | 볼트 10개, 10 GB (계정 대시보드에서 100 GB 까지 증설, 100 GB 는 연 결제 시 월 $16), 파일당 200 MB, 버전 기록 12개월, 기기 무제한 |
| Publish | $10 / 사이트 | $8 / 사이트 / 월 | 사이트당 4 GB, 파일당 50 MB. `publish.obsidian.md/<이름>` 또는 커스텀 도메인. 코드블록으로 그리는 커뮤니티 플러그인(Dataview 등)은 게시본에서 안 그려짐. 검색은 기본 수준 |

- Sync·Publish 는 교육·비영리 40% 할인이 있음. Sync·Publish 는 7일 안 전액 환불, Catalyst·Commercial 과 선물용 Obsidian Credit 은 환불 불가 (가격표 FAQ 원문)
- 달러 가격과 Sync 용량 표는 전부 원문 열어 봄 — Sync 가격·용량은 [Sync 페이지](https://obsidian.md/sync), Publish·Commercial 은 [가격표](https://obsidian.md/pricing)·[Publish 페이지](https://obsidian.md/publish), 100 GB 연 결제 월 $16 은 2024-03-20 Standard 요금제 공지
- 일부 제3자 글의 "2026년에 Sync 가 한 요금제로 합쳐졌다"는 틀림 — Sync 페이지 원문에 Standard·Plus 두 등급이 그대로 있음. `/pricing` 요약 카드에는 Sync 가 $4/$5 한 칸으로만 보여 그것을 잘못 읽은 것으로 보임(추정)
- Sync Plus 100 GB 증설의 월 결제가, 10–100 GB 사이 단계별 가격은 확인 못 함 — Sync 페이지·가격표·도움말 원문에 "100 GB 까지 올릴 수 있음"만 있고 값은 계정 대시보드 안에서만 보임(추정). 2026-11-17 에도 도움말·Sync 페이지·가격표 원문에 금액 없고, `obsidian.md/account/sync` 는 로그인 전에는 금액을 안 보임 (2026-12-11)
- 2026-10-08 도움말에 Sync regions 가 생김 — 원격 볼트를 다른 지역 서버로 옮길 수 있고 Headless 는 `--region` 옵션으로 고름. 선물용 Obsidian Credit 은 계정이 있는 한 만료되지 않는다고 같은 날 도움말에 더해짐 (공식, 원문 열어 봄)

#### 클로드와 잇는 경로
| 경로 | 되는 것 | 안 되는 것 · 조건 |
|---|---|---|
| Local REST API with MCP 플러그인 (+ 내장 MCP 또는 mcp-obsidian) | 노트 읽기·만들기·고치기·지우기(바이너리 포함), 제목·블록 참조·프런트매터 키 단위로 부분 패치, 전문 검색과 JsonLogic 메타데이터 질의, 태그 목록, 지금 열린 노트 읽기·쓰기, 명령 팔레트 명령 실행, 노트를 앱에서 열기, 볼트 이벤트 구독(SSE). Claude Code 는 `claude mcp add --transport http` 로 바로 붙음 | **Obsidian 데스크톱 앱이 떠 있어야 함**(플러그인이 앱 안에서 돔, `isDesktopOnly: true` 라 모바일 불가). 로컬 루프백이라 claude.ai 웹·모바일 앱에서는 그대로 못 씀. Claude Desktop 은 원격 HTTP MCP 를 직접 못 붙여 `mcp-remote` 다리가 필요함(플러그인 README). 커뮤니티 플러그인이라 Obsidian 이 보증하지 않음 |
| 공식 Obsidian CLI | 앱에서 하는 거의 모든 것 — 노트 만들기·읽기·검색, 데일리 노트, 작업·태그·속성, Bases 질의(`base:query`), 링크·백링크, 이동·이름 바꾸기 때 **내부 링크 자동 갱신**(볼트 설정이 켜져 있으면), 노트·데일리 노트의 정해진 제목 절 아래에 덧붙이기(`append`·`prepend` 의 `heading=`), 파일 기록 비교, Sync·Publish 명령, 플러그인 재로드·스크린샷·`eval` 같은 개발자 명령. 공식 문서가 "agentic coding tools" 를 쓰는 쪽으로 직접 언급함. 1.16 조기 접근판(Catalyst, 2026-12-02)부터 `base:views` 가 `file=`·`path=` 를 받고 `content=` 에 `raw` 가 생기며 이름·경로·속성 검색이 빨라짐 — 공개판은 아직 1.15.x (공식 changelog, 2026-12-11) | **앱이 떠 있어야 함**(안 떠 있으면 첫 명령이 앱을 띄움). Claude Code 처럼 셸을 쓰는 클라이언트에서만 부름 — claude.ai 앱에서는 못 씀. MCP 서버가 아니라 셸 명령임 |
| 공식 Obsidian Skills | 스킬 7개 — obsidian-markdown(위키링크·임베드·콜아웃·속성), obsidian-bases, json-canvas, obsidian-cli, obsidian-headless, defuddle(웹 페이지 → 마크다운), knap(JSON·CSV → 마크다운 템플릿). 형식 스킬은 파일만 읽고 쓰면 되므로 앱 없이 됨 | 스킬은 설명서라 그 자체로 기능을 더하지 않음. obsidian-cli 스킬은 데스크톱 앱이 떠 있어야 함. claude.ai 앱은 Claude 공식 플러그인 디렉터리에서 더함(2026-11-25 부터). 필요한 Claude 요금제는 확인 못 함 — 목록 페이지가 로그인 뒤에만 열림 (2026-12-11) |
| 공식 Obsidian Headless (`ob`) | 데스크톱 앱 없이 서버·CI 에서 Sync 로 볼트를 받고 올림(일회·연속, pull-only·mirror 모드, 종단간 암호화 유지), Publish 로 게시(`ob publish`, dry-run 가능). 공식 문서가 "에이전트에게 컴퓨터 전체가 아니라 볼트만 주는 용도"를 이유로 듦 | 오픈 베타. **Sync 또는 Publish 유료 구독이 있어야 함**. 같은 기기에서 앱 Sync 와 같이 쓰면 충돌 날 수 있다고 공식 문서가 경고함. 노트 편집 기능은 없음 — 받은 파일을 Claude Code 가 고치고 다시 sync 하는 식으로 조합함 |
| Claude Code 가 볼트 파일 직접 편집 | 볼트는 그냥 폴더의 마크다운이라 앱 없이 읽기·쓰기·검색·일괄 수정이 다 됨. 추가 설치·인증 없음 | 이름 바꾸기·이동 시 다른 노트의 `[[링크]]` 가 **자동으로 안 고쳐짐**(자동 갱신은 앱이 하는 일 — 공식 도움말). Bases·Dataview 같은 질의 결과, 그래프, 백링크 색인은 앱이 계산하는 것이라 파일만 봐서는 안 나옴. `.obsidian/` 설정을 잘못 건드리면 앱 설정이 깨질 수 있음(추정) |

#### 클로드로는 못 하는 것
- 그래프 뷰, Canvas, 라이브 프리뷰 편집 화면처럼 앱이 그려 주는 화면 — Claude 는 파일 내용만 다룸
- 이름을 바꿀 때 볼트 전체의 내부 링크를 자동으로 고치는 것 — 파일 직접 편집으로는 안 되고, CLI 나 REST API 플러그인으로 앱을 거쳐야 됨
- Bases·Dataview 질의 결과 계산, 커뮤니티 플러그인(수천 개)이 앱 안에서 하는 일 — 앱이 떠 있어야 하고, Claude 는 CLI·플러그인 명령 실행으로만 간접적으로 부름
  - 2026-11-05 도움말에 Bases 수식의 lookups·rollups 가 생김 — 링크한 노트의 속성 하나를 가져오거나 여러 노트의 값을 합계·개수·목록으로 모음(`file.backlinks` 로 거꾸로 링크한 노트도 됨). 링크된 노트만 고치면 Base 를 다시 열 때까지 값이 안 바뀔 수 있다고 적음 (공식 도움말 `Bases/Formulas.md`, 원문 열어 봄)
- 기기 간 종단간 암호화 동기화와 12개월 버전 기록(Sync), 웹 사이트 호스팅(Publish) — Obsidian 서버 쪽 서비스라 Claude 가 대신하지 못하고, Headless 로 부를 때도 구독이 필요함
- 모바일(iOS·Android)에서 오프라인으로 볼트를 편집하는 것 — REST API 플러그인은 데스크톱 전용이라 모바일 볼트에는 Claude 가 못 붙음

#### 라이선스
- 앱은 **독점 소프트웨어**임 — 무료지만 오픈소스가 아님. 약관 원문: 소프트웨어는 "licensed and not sold", 회사가 권리를 모두 가짐, 역설계·수정·파생물 금지(비상업 서드파티 플러그인 개발 목적은 예외). 2025-02-20 부터 업무용도 무료이고 Commercial license 는 후원용 선택 사항임 (공식 도움말·License overview 원문)
- Sync·Publish 는 독점 유료 서비스임
- 경로별 부품: 공식 Obsidian Skills MIT(© 2026 Steph Ango) — 저장소 LICENSE 원문으로 확인함. Local REST API 플러그인 MIT(© 2023 Adam Coddington), mcp-obsidian MIT(© 2024 Markus Pfundstein) — 두 저장소의 LICENSE 원문으로 확인. Obsidian CLI 는 앱에 든 공식 도구라 앱 약관을 따름. Obsidian Headless 는 **독점** — npm `obsidian-headless`(0.0.14) 의 `license` 가 `UNLICENSED` 이고 패키지 안에 LICENSE 파일이 없음 (npm 레지스트리 원문). 공개 GitHub 저장소 `obsidianmd/obsidian-headless` 가 있으나 묶어 줄인 `cli.js`·README·CHANGELOG·package.json 과 플랫폼별 네이티브 바이너리(`btime/`)만 있고 LICENSE 파일이 없으며 package.json 의 `license` 도 `UNLICENSED` 라 오픈소스가 아님 (저장소 원문, 2026-10-30 열어 봄)

#### 출처
- [Commercial license — Obsidian Help (원문: obsidianmd/obsidian-help, en/Teams/Commercial license.md)](https://github.com/obsidianmd/obsidian-help/blob/master/en/Teams/Commercial%20license.md) — 공식
- [Plans and storage limits — Obsidian Help (원문: en/Obsidian Sync/Plans and storage limits.md)](https://github.com/obsidianmd/obsidian-help/blob/master/en/Obsidian%20Sync/Plans%20and%20storage%20limits.md) — 공식 (표 내용 최종 변경 2025-02-24)
- [Publish limitations · Media files — Obsidian Help (원문)](https://github.com/obsidianmd/obsidian-help/blob/master/en/Obsidian%20Publish/Publish%20limitations.md) — 공식
- [Catalyst license · Education and non-profit discount — Obsidian Help (원문)](https://github.com/obsidianmd/obsidian-help/blob/master/en/Licenses%20and%20payment/Catalyst%20license.md) — 공식
- [Obsidian CLI — Obsidian Help (원문, 2026-11-02 수정 — `heading=` 파라미터)](https://github.com/obsidianmd/obsidian-help/blob/master/en/Extending%20Obsidian/Obsidian%20CLI.md) — 공식 (원문 열어 봄)
- [Formulas — Obsidian Help (원문: en/Bases/Formulas.md, 2026-11-05 수정)](https://github.com/obsidianmd/obsidian-help/blob/master/en/Bases/Formulas.md) — 공식 (원문 열어 봄)
- [Obsidian Connectors — Obsidian Help (원문: en/Extending Obsidian/Connectors.md, 2026-11-19 작성 · 2026-11-25 Skills 에서 이름 바뀜 · Claude 디렉터리 링크 더해짐 · 2026-11-26 마지막 수정)](https://github.com/obsidianmd/obsidian-help/blob/master/en/Extending%20Obsidian/Connectors.md) — 공식 (원문 열어 봄)
- [obsidianmd/obsidian-skills README · LICENSE · marketplace.json](https://github.com/obsidianmd/obsidian-skills) — 공식 (원문 열어 봄 — MIT, 플러그인 1.2.3)
- [Obsidian Headless · Headless Sync · Headless Publish — Obsidian Help (원문, 2026-03 작성)](https://github.com/obsidianmd/obsidian-help/blob/master/en/Extending%20Obsidian/Obsidian%20Headless.md) — 공식
- [Pricing — Obsidian](https://obsidian.md/pricing) — 공식 (원문 열어 봄 — Sync $4/$5 · Publish $8/$10 · Catalyst $25 부터 · Commercial $50, 환불·할인 FAQ)
- [Sync — Obsidian](https://obsidian.md/sync) — 공식 (원문 열어 봄 — Standard $4/$5 · Plus $8/$10, 등급별 볼트·용량·파일 크기·버전 기록)
- [Publish — Obsidian](https://obsidian.md/publish) — 공식 (원문 열어 봄 — $8/$10 사이트당, 4 GB)
- [Obsidian is now free for work — Obsidian Blog](https://obsidian.md/blog/free-for-work/) — 공식 (회사 공지, 원문 열어 봄, 2025-02-20)
- [Obsidian Sync now starts at $4 per month with the new Standard plan — Obsidian Blog](https://obsidian.md/blog/standard-plan/) — 공식 (회사 공지, 원문 열어 봄, 2024-03-20 — 100 GB 연 결제 월 $16)
- [License overview — Obsidian](https://obsidian.md/license) — 공식 (원문 열어 봄, 2025-02-20 개정)
- [Terms of service — Obsidian](https://obsidian.md/terms) — 공식 (원문 열어 봄, 2025-02-20 개정)
- [obsidian-headless — npm 레지스트리](https://registry.npmjs.org/obsidian-headless) — 공식 (원문 열어 봄 — 0.0.14, `UNLICENSED`, Node.js 22+)
- [obsidianmd/obsidian-headless](https://github.com/obsidianmd/obsidian-headless) — 공식 (원문 열어 봄 — 배포본 `cli.js`·README·CHANGELOG 만, LICENSE 없음)
- [coddingtonbear/obsidian-local-rest-api README · manifest.json · LICENSE](https://github.com/coddingtonbear/obsidian-local-rest-api) — 제3자 (커뮤니티 플러그인 원문)
- [MarkusPfundstein/mcp-obsidian README · LICENSE](https://github.com/MarkusPfundstein/mcp-obsidian) — 제3자 (커뮤니티 원문)
- [Changelog — Obsidian](https://obsidian.md/changelog) — 공식 (원문 열어 봄, 2026-12-09 1.16.1 까지)

### Jev
[<kbd>↑ 목차</kbd>](#목차) [<kbd>☰ 한눈에 보기</kbd>](#한눈에-보기) [<kbd>← Obsidian</kbd>](#obsidian)

- **역할**: 판정
- **한 줄**: TypeSafe AI, Inc.(샌프란시스코)의 첫 모델로, 글을 쓰지 않고 판정만 하는 API 임. 글·JSON 상태와 질문(선택지 고르기·등급 매기기·참일 확률)을 보내면 형이 정해진 답과 선택지별 확률·confidence 를 돌려주고, 질문 여러 개를 한 요청에서 병렬로 평가함. 분류·라우팅·가드레일처럼 코드 안에서 대량으로 도는 판정용이며 대화·글쓰기·코드 작성은 못 함. 2026-09-15 발표. Scala 쪽 Typesafe(현 Lightbend)와는 다른 회사임
- **클로드와 잇는 법**: 공식 커넥터·공식 MCP 는 없음(Claude 디렉터리 주소 404, 공식 문서에 MCP 언급 없음). **공식 Claude Code 플러그인(에이전트 스킬)** 이 있음 — `claude plugin marketplace add typesafe-ai/skills` 뒤 `claude plugin install typesafe@typesafe-ai`. 이 플러그인은 API 를 부르지 않고 클로드에게 Jev 로 코드를 짜는 법을 가르치는 스킬임 — 실제 호출은 클로드가 짠 코드가 **API 키**(`Authorization: Bearer $TYPESAFE_API_KEY`, `console.typesafe.ai/keys` 에서 발급)로 함. 대화 중에 클로드가 직접 부르려면 **커뮤니티 MCP**(npm `jev-mcp`·`@jkudish/jev-mcp`, GitHub `typesafe-mcp` 등, 모두 MIT, `TYPESAFE_API_KEY` 환경 변수)를 씀. OAuth 는 없음
- **확인한 날짜**: 2026-12-13

#### 무료·유료와 이용 조건

| 구분 | 조건 |
|---|---|
| 분류 | 유료 — 2026-09-30 새 가입자 기준. 크레딧을 사서 입력 토큰만큼 빠지는 선불 종량제이고 무료 등급은 없음. 2026-09-20 전체 가입을 열 때 새 계정에 $5 크레딧을 줬다가(그때는 체험만 무료) 2026-09-27 새 가입자 몫을 "잠시" 멈췄음 — 멈춘 것은 창업자 X 게시물 원문으로 봤고, $5 라는 금액은 제3자 기사에만 있음(아래) |
| 개인 이용 | 됨 — 무료는 아님. MCA(Master Customer Agreement, 2026-09-23 개정) 머리가 개인 명의 가입을 전제함: "YOU: (A) AGREE TO THE AGREEMENT ON BEHALF OF YOURSELF AS AN INDIVIDUAL, UNLESS YOU ARE USING THE SERVICES ON BEHALF OF AN ORGANIZATION…". 분쟁 조항도 "if Customer is an individual … consumer disputes" 와 "if Customer is a business" 를 나눠 둠 (공식, 원문 열어 봄) |
| 상업·업무 이용 | 됨 — 등급 구분 없이 같은 약관임. MCA 2.2조가 API 를 자기 앱에 넣어 **최종 사용자에게 서비스하는 것**을 허락함: "the right to include the API into one or more software applications developed and operated by Customer for the benefit of Customer's end users". 막는 것은 2.3조 — API 를 단독 서비스로 되팔기("make the Services available as a standalone service"), 출력으로 모델 증류·모방 학습·경쟁 제품 개발("to perform model distillation, train a model to imitate the output of the Services, or develop … a similar or competing product"), 역공학, 사용량 한도 초과. 웹 콘솔은 고객의 직원·계약자만 쓸 수 있음(2.4조) (공식, 원문 열어 봄) |
| 생성물의 상업적 이용 | 됨 — MCA 4.2조: "TypeSafe does not claim ownership of Input and TypeSafe disclaims ownership of Output. TypeSafe hereby assigns to Customer all of its right, title, and interest, if any, in Output." 다만 Jev 의 출력은 글·이미지가 아니라 **선택지·점수·확률 같은 판정 값**이라 저작물 권리가 문제 될 일이 적음. 9.3조는 출력이 틀릴 수 있고 다른 사용자도 같은 출력을 받을 수 있다고 적음 (공식, 원문 열어 봄) |

- **무료 크레딧 변천(창업자 게시물 하나 말고는 제3자)**: 2026-09-15 발표 때는 대기열(waitlist)·조기 접근(early access)이었음(발표 글·홈페이지 "Try … Jev, in early access", 공식). 2026-09-20 `console.typesafe.ai` 가입을 모두에게 열고 $5 크레딧(회사 추산 약 1억 2천만 토큰)을 줌 → 2026-09-22 수요 때문에 새 가입 중단, 기존 계정은 계속 됨 (Firecrawl 블로그 2026-09-23 갱신본, 원문 열어 봄 — 제3자). 2026-09-27(미국 시각) 창업자 Diogo Almeida 가 X 에 "ANYONE CAN SIGN UP" 과 함께 "we had to temporarily disable the free credits (just for new users)… a few bad actors were making it a bad time for everyone" 라고 올림 (창업자 X 게시물, X oEmbed 로 원문 열어 봄). 2026-09-28 aifront-page.com 기사가 이것을 "$5 in credit (120 million tokens)" 중단으로 전함 (제3자, r.jina.ai 경유로 원문 열어 봄). 회사 문서·약관·홈페이지에서 $5 라는 숫자와 크레딧 재개 소식은 못 찾음(2026-12-13 홈페이지·가격표(`typesafe.ai/pricing`, 셀프서브는 "Pay as you go" 만 적고 무료 등급·크레딧 언급 없음)·블로그 목록("Exa Decisions, powered by Jev"·2026-10-09 투자 유치 글 "TypeSafe A raises Series AI"·2026-11-03 "Don’t Call It a Decision Model" 에도 크레딧 언급 없음)·문서 전문(llms-full.txt)에서 크레딧·결제 언급을 다시 찾음 — 예제 코드의 `credit`·`billing` 말고는 없음) — **확인 못 함 — 콘솔(console.typesafe.ai)은 직접 열면 403 이고, r.jina.ai 경유로도 이제 Cloudflare 봇 검사 화면("Performing security verification", 403)만 나옴 — 2026-12-07 까지는 경유로 로그인 화면까지는 열렸음. 결제·크레딧 화면은 로그인해야 하므로 어느 쪽이든 못 봄. 지원 포털(support.typesafe.ai)도 로그인해야 열림 (2026-12-13)**
- **약관 쪽 근거**: MCA 8.2조가 크레딧을 두 가지로 둠 — 산 크레딧(Purchased Credits)과 회사 재량으로 주는 프로모션 크레딧(Promotional Credits, "TypeSafe may, but has no obligation to, issue Promotional Credits"). 프로모션 크레딧을 더 받으려고 계정을 여럿 만드는 것을 금지함. 그러니 무료 크레딧은 약관상 보장된 등급이 아니라 회사가 줄 수도 안 줄 수도 있는 것임 (공식, 원문 열어 봄)
- **크레딧 조건**(MCA 8.2(a), 공식): 산 크레딧은 계약 기간 끝이나 **산 날부터 12개월** 중 먼저 오는 날 소멸함. 환불·양도 안 됨("not redeemable, refundable, transferable"). 잔액이 0 이 되면 자동 충전을 켠 경우 고른 금액만큼 채우고, 안 켰으면 요청을 거절할 수 있음. 해지해도 안 쓴 선불금은 돌려주지 않음(10.3조). 요금은 세금 별도(8.4조)
- **데이터**: MCA 4.1조 — 고객 데이터를 모델 가중치 학습에 "prior consent" 없이 넣지 않음. 개인정보처리방침(2025-11-19 개정)은 조건 없이 "We will not train or fine tune any artificial intelligence or machine learning models on your prompts or other Input" 이라고 적음 — 약관은 동의하면 학습할 여지를 두고 방침은 안 둠, 두 문서가 어긋남. 다만 로그·통계 같은 Telemetry 는 제한 없이 씀(4.3조). 공식 문서 Models 는 "Jev is not trained on customer requests or responses." 라고 조건 없이 적어 방침 쪽과 같음. ZDR(데이터 무보존)은 엔터프라이즈 고객만 영업 문의로 (공식 문서 Legal·Models, 원문 열어 봄). 공식 문서 Legal 은 데이터 보존을 다루는 문서로 Data Processing Addendum(2026-04-24 개정)을 첫 줄에 걺 (공식, 원문 열어 봄)
- **지역**: 사이트 이용 약관(Terms of Use, 2026-09-19)은 "The Site is intended for visitors located within the United States" 라고 적음. 이것은 **웹사이트** 약관이고, 제품(API·콘솔)은 MCA 가 정함("If you enter into a separate agreement … the terms of that separate agreement will govern"). MCA 에는 거주 국가 제한 없이 미국 수출 통제·금수국 조항(16.12조)만 있음 — 한국에서 쓰는 것을 막는 문구는 없음. 준거법은 MCA 캘리포니아주, 개별 중재(JAMS). 데이터 처리 지역은 엔터프라이즈 페이지 FAQ 가 "All data is currently processed in the US." 라고 적음 (공식, 원문 열어 봄, 2026-12-13)
- **공개 표기**: MCA 16.4조 — TypeSafe 가 고객 이름·로고를 고객 목록·홍보물에 쓸 수 있음(서면 요청하면 멈춤)
- 이 절의 출처: [Master Customer Agreement](https://typesafe.ai/legal/mca) — 공식 (원문 열어 봄, 2026-09-23 개정판) · [Terms of Use](https://typesafe.ai/legal/terms) — 공식 (원문 열어 봄, 2026-09-19 개정판) · [Acceptable Use Policy](https://typesafe.ai/legal/acceptable-use-policy) — 공식 (원문 열어 봄, 2026-09-23 개정판) · [Legal — TypeSafe docs](https://docs.typesafe.ai/legal) — 공식 (원문 열어 봄) · [What Is Jev? — Firecrawl 블로그](https://www.firecrawl.dev/blog/what-is-jev) — 제3자 (원문 열어 봄, 2026-09-23 갱신) · [TypeSafe AI Reopens Jev Sign-Ups, Suspends Free $5 Credit — aifront-page.com](https://aifront-page.com/typesafe-ai-reopens-jev-sign-ups-free-credit-suspended/) — 제3자 (r.jina.ai 경유로 원문 열어 봄, 2026-09-28 게시)

#### 요금과 등급별 권한
구독 등급이 없는 **API 종량제**임. 공식 가격표 [Pricing](https://typesafe.ai/pricing) 이 새로 생겼음(2026-12-01 까지는 308 로 문서 Models 로 넘어갔고, 2026-12-07 에는 200 으로 따로 된 페이지가 열림). 가격표는 등급을 둘로 나눔 — `Jev.API`(Self-serve, "Pay as you go", "Available now")와 `Jev.Custom`("For teams and high volume", "Custom Plan"). 단가는 가격표와 공식 문서 [Models](https://docs.typesafe.ai/models) 표가 같음(둘 다 원문 열어 봄, USD).

| 등급 | 월 요금 | 연 결제 시 | 할 수 있는 것 · 한도 |
|---|---|---|---|
| 셀프서브(가격표 `Jev.API` Pay as you go — 콘솔에서 크레딧 선불 구매) | 없음 — 쓴 만큼 | 없음 | 가격표가 적는 것: "Text and image input, same price per token", "Any number of questions per request", "No training on your inputs or outputs". 모델 `jev-1.14.0`(2026-10-14 출시, 별칭 `jev-latest`·`jev-preview` 가 지금 둘 다 이것을 가리킴)과 `jev-1.13.0`, 단가 같음. 호출 한도는 조직마다 정해지고 콘솔에서 봄(초당 토큰 · 초당 요청), 넘으면 `429` — 문서에 고정 숫자는 이제 없음. 요청당 64k 토큰(`state` + 모든 질문), `state` + 질문 하나 32k. `TypeSafe-Danger-Zone-Long-Context: true` 헤더를 달면 둘 다 262k(단가 같음, 느리고 덜 정확하다고 문서가 적음). 입력은 텍스트(문자열·JSON 객체·텍스트 배열)와 **이미지**(PNG·JPEG, 변마다 280–1568px, 파일당 16 MiB, 요청 32 MiB, `TypeSafe-Danger-Zone-Images: true` 헤더, 1.13·1.14 둘 다) — 오디오·영상 안 받음. 이미지와 새 질문 형 Box(1.14 만)는 회사가 "Dreamer-ready" 라 부르는 실험 기능이라 형식·한도가 판마다 바뀔 수 있음. 최소 충전 금액은 **확인 못 함 — 콘솔(`console.typesafe.ai`)은 직접 열면 403, r.jina.ai 경유로도 Cloudflare 봇 검사 화면만 나와 결제 화면을 못 봄, 공식 문서 전문·약관·가격표에 금액 없음 (2026-12-13)** |
| 맞춤·엔터프라이즈(가격표 `Jev.Custom`) | 협의 | 협의 | 가격표 원문: "Everything in Pay as you go, plus: Higher rate limits / Zero data retention / BAA for HIPAA workloads / Single Sign-On (SSO)". 더 높은 호출 한도("Higher limits are available on custom and enterprise plans" — 문서 Models), ZDR(데이터 무보존), SSO. **BAA(HIPAA)는 공식끼리 갈림** — 가격표는 Custom 에 넣었으나 엔터프라이즈 페이지 FAQ 는 "No. We don't currently support HIPAA compliance or sign business associate agreements (BAAs)." 라고 적음(둘 다 2026-12-13 원문 열어 봄). 엔터프라이즈 페이지 FAQ 는 그 밖에 SOC 2 Type II 보고서(`trust.typesafe.ai` 에서 요청), 데이터는 지금 모두 미국에서 처리, 자체 VPC·온프레미스 안 됨을 적음. 문의 경로: 한도 올리기는 지원 포털(`support.typesafe.ai`, 로그인해야 열림)의 rate limit increase request 양식(문서 Models·가격표 FAQ), ZDR 은 문서 Legal 이 support request 양식으로, 엔터프라이즈 페이지 FAQ 가 `sales@typesafe.ai` 로 안내함. 금액은 공개 안 됨 |

단가 (공식 가격표·공식 문서 Models, 원문 열어 봄)
- **입력 토큰 100만 개당 $0.042 (10억 개당 $42). 출력 토큰은 무료** — 원문: "You pay per input token. Output tokens are free." 가격표 FAQ 도 "No. Output tokens are free. You pay for input tokens only." · 질문을 더하면 "Only the tokens of the extra questions" 라고 적음. 발표 글도 "Output tokens: FREE (too cheap to meter)" 라고 씀. `jev-1.14.0` 과 `jev-1.13.0` 단가가 같음
- 이미지는 입력 토큰으로 세어 같은 단가로 받음, 따로 받는 요금 없음 — 원문 "Each image counts as input tokens, billed at the same per-token input price as text. There is no separate charge for images." (공식 문서 Images, 원문 열어 봄). 긴 컨텍스트 헤더를 단 요청도 단가 같음(공식 문서 Models)
- 응답의 `usage` 에 `input_tokens`·`output_tokens` 가 찍힘. 한 요청 안의 질문은 같은 `state` 를 한 번만 읽으므로 질문을 한 요청에 몰면 쌈 — 공식 쿡북이 "13개 질문을 한 번에 보내면 12.2배 싸고 10.0배 빠르고 답은 같음"이라고 적음(공식 문서지만 자사 측정)
- 크레딧 소모 속도는 "account settings, including the model used" 에 따라 다를 수 있다고 MCA 8.2조가 적음. 지금 모델은 둘(1.14·1.13)이고 단가가 같음. 발표 글은 `jev-1.13.0` 을 없애기 60일 전에 알리겠다고 적음(자사 홍보, 2026-10-14 블로그)
- 가격 지속성: 발표 글이 "We can't prove it isn't subsidized; we'll need the long-term to prove the sustainability of our pricing (which we expect to go down, not up)" 라고 적음 — 보조금 가격일 가능성을 회사가 부정하지 않음 (공식 블로그, 원문 열어 봄). 홈페이지 FAQ "Are these prices temporary or subsidized?" 의 답은 "We can serve Jev profitably at our current prices. Our goal is to make intelligence more affordable over time as we improve the technology." 임 — 발표 글의 "보조금이 아님을 증명할 수 없음"보다 한 걸음 나아가 지금 값으로 이익이 난다고 말함 (자사 홍보, `framerusercontent.com` 모듈로 원문 열어 봄 — 2026-12-13 가격표 FAQ 에도 같은 문답이 있음)
- 호출 한도는 고정이 아님: 원문 "Rate limits are set per organization. Your organization's current limits are in the developer console." — 2026-10-14 에 있던 숫자(초당 10만 토큰 · 80요청)는 문서에서 빠짐 (공식 문서 Models, 원문 열어 봄, 2026-10-26). 이미지가 든 요청도 같은 한도를 씀
- 무료 크레딧: 등급이 아니라 프로모션임 — 위 `무료·유료와 이용 조건` 절 참고. 2026-09-20 가입자에게 준 $5 는 회사 추산 약 1억 2천만 토큰(제3자 글이 인용한 회사 추산 — Firecrawl 블로그 2026-09-23 원문 "with $5 in credit, which it estimates at roughly 120 million tokens", 원문 열어 봄). 단가로 되짚으면 $5 ÷ $0.042 × 100만 ≈ 1억 1,900만 토큰이라 맞아떨어짐
- 산 크레딧은 12개월 뒤 소멸, 환불 안 됨, 자동 충전은 선택 (MCA 8.2(a), 공식)

다른 경로의 단가
- **OpenRouter**: 지금 공개 모델 목록(API)에 TypeSafe 모델은 `typesafe/jev-router`(Jev Router, 2026-09-25 등록) 하나뿐이고, 고정 단가 없이 요청마다 "best model and reasoning effort" 를 고르는 라우터라고 적힘 — Jev 판정 API 를 그대로 내주는 것이 아님. `typesafe/jev-latest` 는 목록에 없음(endpoints API 404). 설명 원문은 "It runs on Jev, TypeSafe's first System One model" 이라 적지만, 라우터가 판정 API 와 어떤 관계인지는 TypeSafe 문서에 언급이 없어 확인 못 함 (OpenRouter 모델 API 로 원문 열어 봄, 2026-12-13 — 그대로)
- **Vercel AI Gateway**: `typesafe-ai/jev`(입력 텍스트, ZDR "some") · `typesafe-ai/jev-1.13.0` · `typesafe-ai/jev-1.14.0`(둘 다 입력 텍스트·이미지, ZDR "all") 셋이 올라와 있고 모두 입력 100만 토큰당 $0.042 · 출력 $0, 컨텍스트 32k, 학습 안 함 "all" — 공식 단가와 같음 (Vercel 게이트웨이 모델 API 로 원문 열어 봄 — 2026-12-13 단가 그대로(세 모델 모두 입력 토큰당 $0.000000042 · 출력 $0), 컨텍스트 32k · 1.13·1.14 의 `vision` 태그도 그대로. ZDR·학습 표기는 2026-11-19 값이고, 그 뒤 모델 API 응답에는 그 필드가 없어 다시 못 봄). 2026-09-16 부터 대기열 없이 부를 수 있었다는 것은 Firecrawl 블로그(2026-09-23, 제3자)
- Vercel 경로는 TypeSafe 가입이 필요 없다고 제3자 글이 적음. TypeSafe 공식 문서에는 이 경로들 언급이 없음
- **Exa Decisions**: 검색 API Exa 가 2026-12 에 낸 기능으로, Exa 검색 요청에 `decisions` 질문을 100개까지 붙이면 Jev 가 검색 결과를 읽고 형이 정해진 답과 확률을 돌려줌. 요금은 따로 없음 — 원문 "Decisions are free: a request is billed at its search type's usual price." (Exa 공식 블로그, 원문 열어 봄, 2026-12-07). TypeSafe 블로그 목록에도 "Exa Decisions, powered by Jev" 로 걸려 있음(공식). Exa 검색 단가는 이 사전에서 따로 확인 안 함

#### 클로드로는 못 하는 것
Jev 는 클로드 같은 대화·글쓰기 모델이 **아님**. 공식 문서 원문: "It does not generate text, write code, or hold a conversation." 클로드가 하는 일(글·코드 작성, 대화, 도구 호출, 웹 검색)을 대신하지 못하고, 클로드가 **짜는 프로그램 안에서** 판정 한 칸을 맡는 부품임. 그래서 이 칸은 "클로드 대화창에서 못 하는 것"이 아니라 "클로드로 같은 판정을 돌릴 때와 무엇이 다른지"로 적음.

- **글이 아니라 형이 정해진 값을 돌려줌 — 형 오류가 구조적으로 없음.** 질문마다 답의 모양을 미리 정함: Choice(정해 둔 선택지 중 하나, 최대 255개), Score(정해 둔 등급 척도 위의 값), Noul(참일 확률 0–1). 응답은 `choice`·`score`·`noul` 값이고 파싱할 글이 없음. 클로드는 대화 안에서 분류·점수를 **글로** 답하고, 그 답을 프로그램이 쓰려면 글을 해석하고 검증해야 함. "형 오류가 수학적으로 불가능"은 발표 글 주장이고(자사 홍보), 출력 모양이 스키마로 묶인다는 것 자체는 API 문서로 확인됨(공식)
- **선택지마다 확률과 confidence 를 같이 줌.** Choice·Score 는 선택지·등급별 `probabilities` 와 그 분포가 얼마나 한쪽으로 몰렸는지로 계산한 `confidence`(0–1)를 함께 돌려줌. 이 값으로 "자신 있으면 자동 처리, 아니면 사람·큰 모델로 넘김"을 코드에서 가름(공식 문서 Confidence·Patterns). 클로드는 확률을 물으면 글로 짐작해 말할 뿐 선택지별 분포를 값으로 내놓지 않음 — "보정된(calibrated) 확률이라 믿을 만하다"는 부분은 회사가 RLCD 라는 자체 학습법으로 만들었다는 **자사 홍보** 주장이고, 문서도 "Calibration is measured across groups of predictions; it does not guarantee that an individual answer is correct" 라고 선을 그음
- **질문 여러 개를 한 요청에서 병렬로 평가함.** 같은 `state` 에 질문 수십 개를 한 번에 보내면 각 질문을 서로 안 보게 따로 평가해 한 응답으로 돌려줌 — "Adding questions barely changes the response time" (공식 문서). 클로드는 한 대화에서 여러 질문을 한 번에 답해도 앞 답이 뒤 답에 섞임
- **속도와 값.** 응답 70–500ms, LLM 보다 40–200배 빠르다는 것과 홈페이지의 "193.6x Faster, 444.6x Cheaper", "238x Lower input price than Claude Fable 5.1", "Zero Hallucinations" 는 **자사 홍보**임(회사 워크플로 평가 기준이고, 발표 글이 "these are on the higher end of real world gains"·"some bias could exist" 라고 스스로 단서를 붙임). 단가 자체(입력 100만 토큰당 $0.042, 출력 무료)는 공식 문서 값임. 클로드 구독은 이런 대량 판정을 API 로 돌리는 용도가 아님 — Pro 에는 API 사용이 포함 안 됨(기준선 항목)
- **대량·실시간 판정용**: 분류·라우팅·등급 매기기·가드레일(LLM 입출력 검사)·RAG 문단 거르기·인용 검증·중복 판정 같은 "코드 속 if 문 한 줄" 을 초당 수십 번 돌리는 자리(공식 쿡북 목록). 발표 글의 둠(Doom) 데모는 초당 10회 호출에 시간당 약 $7 이라고 함(자사 홍보)
- **이미지 안에서 위치를 상자로 돌려줌(실험).** 새 질문 형 Box 는 "the coffee mug in `photo`" 같은 지시에 대상을 감싸는 상자의 네 변을 이미지 폭·높이의 비율과 `confidence` 로 돌려줌 — `jev-1.14.0` 만, `TypeSafe-Danger-Zone-Images` 헤더 필요(공식 문서 Box, 원문 열어 봄). 클로드도 이미지를 보지만 위치를 형이 정해진 좌표 값으로 내놓지 않고 글로 답함. 회사가 "Dreamer-ready" 라 부르며 운영용으로 보증하지 않는 기능임

반대로 Jev 가 못 하는 것 (공식 문서 Model jaggedness·Models·Images, 원문 열어 봄) — 클로드 대신 쓸 수 없는 이유
- 글 생성·요약·답장·코드 작성·설명 못 함("If you really need to generate text... there are other models for that")
- 오디오·영상 입력 안 됨. 이미지는 2026-10-14 부터 실험 헤더로 받지만 PNG·JPEG 정지 화상만이고 회사가 운영용으로 보증하지 않음("aren't yet up to our standards to call ready for production")
- 세기(counting)·숫자 계산·날짜 비교·여러 단계 추론에 약함 — 문서가 "코드에서 하라"고 권함
- `state` 가 길고 상관없는 내용이 많으면 정확도가 떨어짐("Jev suffers from context rot"). 요청당 64k 토큰(실험 헤더로 262k)
- 언어 지원: 2026-10-26 Models 문서에 있던 "영어가 주 학습 언어이고 한국어 등 CJK 는 'handled but not equally well'" 문구가 2026-11-13 문서(Models·문서 전문 llms-full.txt)에서 빠졌음. 지금 남은 것은 모델 변경기록의 1.14 줄 "Better multilingual support"(공식 문서 Model changelog)와, 가장 크게 나아진 곳이 다국어라는 1.14 발표 글(자사 홍보)뿐임 — 한국어 정확도를 숫자로 적은 공식 자료는 없음
- 코딩 에이전트의 두뇌로 못 씀: "Jev is **not** a drop-in replacement for the LLM behind Claude Code…"

#### 라이선스
서비스 자체
- **독점 SaaS(호스팅 API)임.** 모델 가중치·서버는 공개되지 않고, MCA 2.3조가 역공학·소스 추출·파생물·증류를 금지함. 약관 11조: "TypeSafe and its licensors retain all intellectual property rights … in and to the Services". 자체 호스팅할 길은 없음 — 엔터프라이즈 페이지 FAQ 도 자체 VPC·온프레미스를 묻는 말에 "No. Jev is currently available only through our hosted API." 라고 답함 (공식, 원문 열어 봄, 2026-12-13)
- 문서에 모델을 고객 데이터로 미세조정하지 않고 모든 계정이 같은 가중치를 쓴다고 적힘("the same weights serve every account", 공식 문서 Models)

클로드에 붙일 때 쓰는 부품 (공식 = `typesafe-ai` GitHub 조직)
- **Claude Code 플러그인·에이전트 스킬** `typesafe-ai/skills` (플러그인 이름 `typesafe`, 마켓플레이스 `typesafe-ai`, plugin.json v0.6.2): **MIT** — LICENSE 원문 "MIT License / Copyright (c) 2026 TypeSafe AI" 와 `.claude-plugin/plugin.json` 의 `"license": "MIT"` 로 확인 (raw.githubusercontent.com 으로 원문 열어 봄). 이 스킬은 API 를 부르는 도구가 아니라 코딩 에이전트에게 Jev API 쓰는 법을 가르치는 문서 묶음임
- **Python SDK** `typesafe-sdk`(PyPI v0.7.6, 2026-11-25 게시, 저장소 `typesafe-ai/typesafe-sdk-python`): **MIT** — PyPI `license_expression: MIT`. 단, 저장소 LICENSE 원문의 저작권 줄이 "Copyright (c) [year] [fullname]" 로 **틀 문구가 그대로 남아 있음**(원문 열어 봄). 라이선스 종류는 MIT 로 분명하나 저작권자 표기가 비어 있는 셈임
- **JavaScript SDK** `@typesafe-ai/sdk`(npm v0.7.0, 2026-10-14 게시, 저장소 `typesafe-ai/typesafe-sdk-js`): **MIT** — npm `license` 필드와 LICENSE 원문 "Copyright (c) 2026 TypeSafe" 로 확인
- **공식 MCP 서버는 없음** — 공식 문서 목차(llms.txt 전체)와 에이전트 스킬 문서에 MCP 언급이 없음. Claude 디렉터리에도 없음 — `claude.com/connectors/typesafe`·`/connectors/jev`·`/plugins/typesafe` 가 모두 404 로 끝남(같은 방식으로 연 `/connectors/firecrawl` 은 200 이라 주소 규칙은 맞음, 2026-10-26 확인). 플러그인은 디렉터리가 아니라 `typesafe-ai/skills` 자체 마켓플레이스로 깖

커뮤니티·제3자 부품 (공식 아님)
- **커뮤니티 MCP 서버**: 발표 뒤 며칠 사이 여럿 나옴. 라이선스는 본 것 모두 **MIT** — npm `jev-mcp`(rashedInt32, v0.5.1, 2026-09-17 생성) · `@jkudish/jev-mcp`(v0.15.0, 2026-09-17 생성) · `typesafe-jev-mcp`(anasbekheit, v0.1.2, 2026-09-20)는 npm 레지스트리 `license` 필드로, GitHub `parksjr/typesafe-mcp` · `racecraft-lab/typesafe-mcp`(포크) · `codaaiteam/jev-mcp` · `BYK/jev-mcp` 는 LICENSE 원문 첫 줄로 확인. 모두 사용자의 `TYPESAFE_API_KEY` 를 환경 변수로 받는 방식임 — 포크(`racecraft-lab`)를 뺀 여섯 저장소·패키지의 README 원문에 그 변수 이름이 있음(2026-10-14)
- **Vercel AI SDK 제공자** `@ai-sdk/typesafe-ai`(npm v3.0.51 — 2026-12-12 게시, 2026-09-16 생성, `vercel/ai` 저장소): **Apache-2.0** (npm 레지스트리로 확인). Vercel AI Gateway 로 부를 때 씀

#### 출처
- [Pricing — TypeSafe AI](https://typesafe.ai/pricing) — 공식 (원문 열어 봄, 2026-12-13 — 등급 둘·단가·Custom 에 든 것, FAQ 답은 `framerusercontent.com` 모듈로 열어 봄)
- [Enterprise — TypeSafe AI](https://typesafe.ai/enterprise) — 공식 (원문 열어 봄, 2026-12-13 — FAQ 답(BAA·ZDR·처리 지역·VPC·SOC 2)은 `framerusercontent.com` 모듈로 열어 봄)
- [Exa Decisions — Exa 블로그, 2026-12](https://exa.ai/blog/exa-decisions) — 공식(Exa 쪽) (원문 열어 봄 — 질문 100개·추가 요금 없음)
- [TypeSafe AI 홈페이지](https://typesafe.ai/) — 자사 홍보 (원문 열어 봄 — FAQ 답은 `framerusercontent.com` 모듈로 열어 봄)
- [Introducing System One Models & Jev — TypeSafe 블로그, 2026-09-15](https://typesafe.ai/blog/introducing-system-one-models-and-jev) — 자사 홍보 (원문 열어 봄)
- [Master Customer Agreement](https://typesafe.ai/legal/mca) — 공식 (원문 열어 봄, 2026-09-23 개정판)
- [Terms of Use](https://typesafe.ai/legal/terms) — 공식 (원문 열어 봄, 2026-09-19 개정판, 웹사이트 전용)
- [Acceptable Use Policy](https://typesafe.ai/legal/acceptable-use-policy) — 공식 (원문 열어 봄, 2026-09-23 개정판)
- [Privacy Policy](https://typesafe.ai/legal/privacy-policy) — 공식 (원문 열어 봄, 2025-11-19 개정판 — 학습 비사용 문구만 대조)
- [Data Processing Addendum](https://typesafe.ai/legal/data-processing) — 공식 (원문 열어 봄, 2026-04-24 개정판)
- [Introduction — TypeSafe docs](https://docs.typesafe.ai/introduction) — 공식 (원문 열어 봄)
- [Quick start — TypeSafe docs](https://docs.typesafe.ai/introduction/quickstart) — 공식 (원문 열어 봄)
- [Jev: For the builders AND dreamers — TypeSafe 블로그, 2026-10-14](https://typesafe.ai/blog/jev-1-14) — 자사 홍보 (원문 열어 봄 — 1.14 출시·이미지·Box·긴 컨텍스트)
- [Models — TypeSafe docs](https://docs.typesafe.ai/models) — 공식 (원문 열어 봄 — 단가·호출 한도·컨텍스트·별칭, 2026-12-13 · 언어 지원 문구는 2026-11-13 부터 없음)
- [Images — TypeSafe docs](https://docs.typesafe.ai/images) — 공식 (원문 열어 봄 — 이미지 한도·과금)
- [Box — TypeSafe docs](https://docs.typesafe.ai/primitives/box) — 공식 (원문 열어 봄)
- [API reference — TypeSafe docs](https://docs.typesafe.ai/api) — 공식 (원문 열어 봄)
- [Jev with coding agents — TypeSafe docs](https://docs.typesafe.ai/introduction/coding-agents) — 공식 (원문 열어 봄)
- [System One — TypeSafe docs](https://docs.typesafe.ai/concepts/system-one) — 공식 (원문 열어 봄)
- [Choice — TypeSafe docs](https://docs.typesafe.ai/primitives/choice) — 공식 (원문 열어 봄 — 선택지 255개)
- [Confidence — TypeSafe docs](https://docs.typesafe.ai/confidence) — 공식 (원문 열어 봄)
- [Model jaggedness — TypeSafe docs](https://docs.typesafe.ai/model-jaggedness) — 공식 (원문 열어 봄 — 옛 주소 `model-jaggedness/jev-1.13` 은 2026-11-07 에 이리로 넘어감)
- [Model changelog — TypeSafe docs](https://docs.typesafe.ai/changelog) — 공식 (원문 열어 봄 — 1.14 "Better multilingual support")
- [Agent skill — TypeSafe docs](https://docs.typesafe.ai/agent-skill) — 공식 (원문 열어 봄)
- [Legal — TypeSafe docs](https://docs.typesafe.ai/legal) — 공식 (원문 열어 봄)
- [llms.txt — TypeSafe docs 목차](https://docs.typesafe.ai/llms.txt) — 공식 (원문 열어 봄)
- [typesafe-ai/skills LICENSE · plugin.json · marketplace.json](https://github.com/typesafe-ai/skills) — 공식 (raw.githubusercontent.com 으로 원문 열어 봄 — github.com 페이지는 막힘)
- [typesafe-ai/typesafe-sdk-python LICENSE](https://github.com/typesafe-ai/typesafe-sdk-python) — 공식 (raw 로 원문 열어 봄)
- [typesafe-ai/typesafe-sdk-js LICENSE](https://github.com/typesafe-ai/typesafe-sdk-js) — 공식 (raw 로 원문 열어 봄)
- [PyPI typesafe-sdk](https://pypi.org/project/typesafe-sdk/) — 공식 (레지스트리 JSON 으로 버전·라이선스 확인)
- [npm @typesafe-ai/sdk](https://www.npmjs.com/package/@typesafe-ai/sdk) — 공식 (레지스트리로 버전·라이선스 확인)
- [npm @ai-sdk/typesafe-ai](https://www.npmjs.com/package/@ai-sdk/typesafe-ai) — 제3자 (Vercel, 레지스트리로 라이선스 확인)
- [npm jev-mcp](https://www.npmjs.com/package/jev-mcp) · [@jkudish/jev-mcp](https://www.npmjs.com/package/@jkudish/jev-mcp) · [typesafe-jev-mcp](https://www.npmjs.com/package/typesafe-jev-mcp) — 제3자 (레지스트리로 라이선스 확인)
- [parksjr/typesafe-mcp](https://github.com/parksjr/typesafe-mcp) · [racecraft-lab/typesafe-mcp](https://github.com/racecraft-lab/typesafe-mcp) · [codaaiteam/jev-mcp](https://github.com/codaaiteam/jev-mcp) · [BYK/jev-mcp](https://github.com/BYK/jev-mcp) — 제3자 (raw 로 LICENSE 첫 줄 확인)
- [What Is Jev? Inside TypeSafe's Decision-Only AI Model — Firecrawl 블로그, 2026-09-23 갱신](https://www.firecrawl.dev/blog/what-is-jev) — 제3자 (원문 열어 봄 — 가입·$5 크레딧·Vercel·OpenRouter 경로)
- [TypeSafe AI Reopens Jev Sign-Ups, Suspends Free $5 Credit — aifront-page.com](https://aifront-page.com/typesafe-ai-reopens-jev-sign-ups-free-credit-suspended/) — 제3자 (r.jina.ai 경유로 원문 열어 봄, 2026-09-28 게시)
- [Diogo Almeida(TypeSafe 창업자) X 게시물, 2026-09-27](https://x.com/CompleteSkeptic/status/2104338649999626397) — 공식에 준함 (창업자 본인 계정, X oEmbed 로 원문 열어 봄 — 새 가입자 무료 크레딧 잠시 멈춤)
- [Is Jev Free? — layer3labs.io](https://www.layer3labs.io/guides/is-jev-free) — 제3자 (검색 요약)
- [Jev Latest — OpenRouter](https://openrouter.ai/~typesafe/jev-latest) — 제3자 (검색 요약, 도메인 막힘)

