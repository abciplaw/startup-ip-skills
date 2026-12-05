<p align="center">
  <a href="https://abcip.co.kr"><img src="assets/abcip-logo.png" alt="ABC특허법률사무소 · ABC IP LAW" width="360"></a>
</p>

# Startup IP Skills

**스타트업·중소기업 개발팀이 자기 프로젝트에서 직접 돌리는 지식재산 AI 에이전트 스킬**

ABC특허법률사무소(ABC IP LAW)가 공개합니다. 개발팀이 이미 AI 에이전트(Claude Code, Codex, Gemini CLI)와 일하고 있다면, 변리사가 특허를 찾고 거르는 방식도 그 에이전트에게 맡길 수 있습니다. [English](#english)

## 특허 포트폴리오 발굴

개발 중인 프로젝트에서 실행하면 에이전트가 코드·문서·수정 이력을 읽고 몇 가지를 여쭌 뒤

1. 사업과 고객에서 출발해 제품을 기술 요소로 나누고, 코드에서 **특허 후보**를 찾습니다.
2. 성립성·신규성 위험·진보성·권리 실효성·영업비밀 여부로 **특허성을 예비 판정**합니다(출원 권장 / 보강 후 검토 / 출원 비권장).
3. 원천·핵심 → 응용 → 신사업·해외로 이어지는 **포트폴리오를 설계**하고 빈 곳을 짚습니다.
4. 출원할 만한 발명마다 발명신고서를 대신할 **기술 설명서**를 씁니다.

Claude Code에서 아래 세 줄을 차례로 입력하세요.

```text
/plugin marketplace add abciplaw/startup-ip-skills
/plugin install abciplaw@startup-ip-skills
/abciplaw:patent-portfolio
```

설치가 어렵거나 회사 정책상 플러그인을 쓸 수 없으면, 설치 없이 [PROMPT.md](abciplaw/PROMPT.md) 파일 하나를 에이전트에게 읽혀도 결과가 같습니다. Codex, Gemini CLI, 그 밖의 에이전트에서 쓰는 방법과 결과 파일 설명은 [abciplaw/README.md](abciplaw/README.md)에 있습니다. 가상의 프로젝트로 만든 결과 예시는 [examples/patent-portfolio/](examples/patent-portfolio/)에 있습니다.

## 선행상표 검색

상표 출원을 준비하는 분(상표 비전문가)이 직접 쓰는 스킬입니다. 이름 자체가 등록이 어려운지 먼저 보고, 키프리스에서 무엇을 어떻게 검색할지(지정상품, 유사군코드, 발음·철자를 바꾼 검색어) 안내한 뒤, **직접 검색해 가져오신 결과**를 상품 유사와 외관·칭호·관념 유사로 나눠 선행상표마다 위험을 쉬운 말로 정리합니다. 개발 프로젝트가 없어도 되고, 채팅 앱에 [PROMPT-trademark-search.md](abciplaw/PROMPT-trademark-search.md)를 올려 써도 됩니다.

```text
/abciplaw:trademark-search
```

에이전트는 웹 검색을 하지 않고 검색 결과를 지어내지 않습니다. 판단은 예비 의견이며 등록 여부에 대한 판단이 아닙니다. 자세한 내용은 [abciplaw/README.md](abciplaw/README.md#선행상표-검색-스킬-trademark-pre-filing-search)에 있습니다.

## 상표 지정상품 추천

지정상품 명칭을 잘못 적어 받는 불필요한 의견제출통지와 추가 비용을 줄이는 스킬입니다. 사업 설명이나 회사소개서를 주시면 상품류를 고르고, 류마다 **지식재산처 고시명칭 10개**를 유사군코드와 함께 골라 출원서에 그대로 옮겨 쓸 수 있는 추천표를 만듭니다. 고른 명칭은 고시상품명칭 13판(2026) 데이터와 한 글자씩 대조합니다. 추천표의 유사군코드는 위의 선행상표 검색으로 바로 이어집니다.

정확한 대조를 위해 파이썬 스크립트 하나(표준 라이브러리, 통신·파일 쓰기 없음)를 실행하므로 **별도 저장소 [abciplaw/trademark-goods](https://github.com/abciplaw/trademark-goods)**에 두었습니다. 설치 방법, 결과 예시, 보안 점검은 그 저장소에 있습니다. 이 마켓플레이스를 추가하셨다면 아래처럼 설치할 수도 있습니다.

```text
/plugin install abciplaw-goods@startup-ip-skills
/abciplaw-goods:trademark-goods
```

## 보안

설치 전에 회사의 개발자나 보안 담당자가 직접 확인하실 수 있게 [보안 안내(SECURITY.md)](SECURITY.md)에 점검 방법을 정리했습니다.

- **실행되는 코드가 없습니다.** `abciplaw` 플러그인은 글(Markdown)과 설정(JSON) 파일뿐이고 hooks, MCP 서버, 스크립트, 실행 파일이 없습니다. 권한 확인 창을 건너뛰는 설정도 없습니다. 목록에 함께 있는 `abciplaw-goods`(지정상품 추천)는 별도 저장소에 있고 스크립트 하나를 실행하므로, 그 저장소의 보안 안내를 따로 보세요. 설치하지 않으면 아무것도 받지 않습니다.
- **밖으로 보내지 않습니다.** 웹 검색, 업로드, 메일 발송을 하지 말라고 지시하며 예외가 없습니다. 사무소에도 자동으로 보내지 않습니다.
- **5분이면 직접 확인할 수 있습니다.** 점검 명령을 SECURITY.md에 실었고, 같은 점검이 이 저장소의 모든 변경마다 자동으로 실행됩니다.

## 꼭 알아 두실 것

- 결과는 스킬마다 정해진 폴더(`patent-portfolio/`, `trademark-search/`)에만 저장되고 git에 올라가지 않도록 설정됩니다. 사용자가 직접 보내기 전에는 어디로도 전달되지 않습니다.
- **결과물을 공개하지 마세요.** 공개 저장소, 이 저장소의 이슈, 블로그, AI 대화 공유 링크에 올리면 그 자체로 공개가 되어 특허를 받기 어려워질 수 있습니다.
- 판정과 제안은 선행기술 조사 없이 낸 **예비 의견**입니다. 출원 여부, 국가, 일정, 예산은 변리사와 상담해 정하세요.

## 검토 의뢰

결과 폴더를 압축해 보내 주시면 변리사가 검토해 출원 범위와 순서를 제안드립니다. '출원 비권장'으로 나온 항목도 함께 보내 주세요.

- 메일 abcip@abcip.co.kr
- 홈페이지 https://abcip.co.kr

## English

**Startup IP Skills** are open AI-agent skills that startup and SME development teams run on their own projects. They are published by ABC IP LAW, a Korean patent and trademark firm.

The first skill, **Patent Portfolio Discovery** (`/abciplaw:patent-portfolio`), finds patent candidates in your codebase and business context, screens them for patentability, plans a portfolio, and writes a disclosure for each invention worth filing. Output is in Korean by default. The second skill, **Trademark Pre-filing Search** (`/abciplaw:trademark-search`), helps non-specialists preparing a Korean trademark application: it checks distinctiveness, plans a KIPRIS search the user runs themselves, and assesses the prior marks they bring back. See [abciplaw/README.en.md](abciplaw/README.en.md). A third skill, **Trademark Goods Advisor** (`/abciplaw-goods:trademark-goods`), lives in its own repository, [abciplaw/trademark-goods](https://github.com/abciplaw/trademark-goods), because it runs a small Python script; it is listed in this marketplace as `abciplaw-goods`. The `abciplaw` plugin is text only, with no executable code, and never sends anything; see [SECURITY.md](SECURITY.md) for a five-minute check you can run before installing, or use [PROMPT.md](abciplaw/PROMPT.md) without installing anything.

```text
/plugin marketplace add abciplaw/startup-ip-skills
/plugin install abciplaw@startup-ip-skills
/abciplaw:patent-portfolio
```

## 라이선스 · License

[Apache License 2.0](LICENSE). 다시 배포할 때는 [LICENSE](LICENSE)와 [NOTICE](NOTICE)를 함께 실어야 합니다(제4조). 「ABC특허법률사무소」·「ABC IP LAW」·「abciplaw」 이름과 로고는 이 라이선스에 포함되지 않습니다(제6조). Redistributions must carry the NOTICE file (Section 4). The firm's names and logo are not licensed (Section 6).

<sub>이 저장소의 내용은 법률 자문이 아닙니다. Nothing in this repository is legal advice.</sub>
