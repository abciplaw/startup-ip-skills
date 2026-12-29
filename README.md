<p align="center">
  <a href="https://abcip.co.kr/?utm_source=github&utm_medium=readme&utm_campaign=startup_ip_skills"><img src="assets/abcip-logo.png" alt="ABC특허법률사무소 · ABC IP LAW" width="360"></a>
</p>

# Startup IP Skills

**스타트업·중소기업 개발팀이 자기 프로젝트에서 직접 돌리는 지식재산 AI 에이전트 스킬**

ABC특허법률사무소(ABC IP LAW)가 공개합니다. 개발팀이 이미 AI 에이전트(Claude Code, Codex, Gemini CLI, Antigravity)와 일하고 있다면, 변리사가 특허를 찾고 거르는 방식과 선행상표 검색 준비도 그 에이전트에게 맡길 수 있습니다. [English](#english)

## 특허 포트폴리오 발굴 (`v0.7.0` 고도화)

개발 중인 프로젝트(또는 코드 없는 **R&D 과제계획서·IR 자료·사업계획서** 폴더)에서 실행하면 에이전트가 코드·문서·수정 이력을 읽고 2단계로 대화를 나눈 뒤

1. **시장과 제품 고객에서 출발**해 사업을 기술 요소로 나누고, 코드·R&D 문서에서 **특허 후보**를 찾습니다. 코드 밖 별도 R&D·IR 자료 추가 접수와 문서 단독 모드도 지원합니다.
2. **비개발자·대표용 2단 대화(5-A → 5-B)**: 전문용어·특허 명칭체 대신 *쉬운 별명 + 어느 기능인지 + 전문용어 없는 풀이 + 특허/영업비밀 경계*를 먼저 이해시키고, 꼭 필요한 질문만 4~5개로 압축해 묻습니다.
3. **신뢰성 있는 특허성 예비 선별**: 성립성·신규성 위험·진보성·권리 실효성·영업비밀을 검토하며, `출원 권장`을 최상위 핵심(보통 1~2건)으로 엄격히 제한하고 모든 후보에 **심사관 예상 거절이유(1~2줄) + 변리사 보강 포인트**를 함께 제시합니다.
4. **상위개념 일반화·포트폴리오 설계·기술설명서**: 특정 도구에 묶인 구현 세부를 떼어 `필수 핵심(Core) / 효과 강화(Secondary) / 특정 구현·영업비밀(Product-specific)`로 정리하고, 원천·핵심 → 응용 → 신사업·해외 포트폴리오와 발명별 기술설명서를 씁니다.

Claude Code에서 아래 세 줄을 차례로 입력하세요.

```text
/plugin marketplace add abciplaw/startup-ip-skills
/plugin install abciplaw@startup-ip-skills
/abciplaw:patent-portfolio
```

### 가상 결과 미리보기 (`wetbench-monitor` 예시)

실제 실행 결과 전체는 [examples/patent-portfolio/가상예시_세정장비약액관리/](examples/patent-portfolio/%EA%B0%80%EC%83%81%EC%98%88%EC%8B%9C_%EC%84%B8%EC%A0%95%EC%9E%A5%EB%B9%84%EC%95%BD%EC%95%A1%EA%B4%80%EB%A6%AC/patent-portfolio/00_%ED%8F%AC%ED%8A%B8%ED%8F%B4%EB%A6%AC%EC%98%A4%EC%9A%94%EC%95%BD.md)에서 확인할 수 있습니다.

| # | 발명(가칭) | 예비 강도 | 판정 | 층 | 우선순위 |
|---|---|---|---|---|---|
| 01 | 로트 정보 기반 약액 유효 수명 추정과 보충·교체 결정 | 중~강 | **출원 권장** | 원천·핵심 | A |
| 02 | 파티클 급증 원인 후보 분리 | 중 | **보강 후 검토** | 응용 | B |
| 03 | 교체 작업 지시 자동 생성 | 약 | **출원 비권장** | - | - |

### 설치 없이 쓰기 · 다른 에이전트

- **무설치 단일 파일판**: 설치가 어렵거나 회사 정책상 플러그인을 쓸 수 없으면, [PROMPT.md](abciplaw/PROMPT.md)(특허 포트폴리오 발굴) 또는 [PROMPT-trademark-search.md](abciplaw/PROMPT-trademark-search.md)(선행상표 검색) 파일 하나를 에이전트나 채팅 앱에 읽혀도 결과가 같습니다.
- **Codex · Gemini CLI · Antigravity**: `abciplaw/skills/` 폴더를 각 에이전트 스킬 경로(예: `.agents/skills/`)에 복사해 사용합니다. 자세한 설치·실행 안내와 결과 파일 설명은 [abciplaw/README.md](abciplaw/README.md)에 있습니다.

## 선행상표 검색 (`v0.6.1` 키프리스 검색식 지원)

상표 출원을 준비하는 분(상표 비전문가)이 직접 쓰는 스킬입니다. 이름 자체의 식별력을 먼저 점검하고, **키프리스(KIPRIS) 상표명칭·유사군코드 칸에 그대로 붙여 넣을 수 있는 검색식**과 지정상품·유사군 계획을 안내한 뒤, **직접 검색해 가져오신 결과**를 상품 유사와 외관·칭호·관념 유사로 나눠 선행상표마다 위험을 쉬운 말로 정리합니다.

```text
/abciplaw:trademark-search
```

에이전트는 웹 검색을 하지 않고 검색 결과를 지어내지 않습니다. 판단은 예비 의견이며 등록 여부에 대한 판단이 아닙니다. 자세한 내용은 [abciplaw/README.md](abciplaw/README.md#선행상표-검색-스킬-trademark-pre-filing-search)에 있습니다.

## 보안 (Zero-Code · Zero-Network)

설치 전에 회사의 개발자나 보안 담당자가 직접 확인하실 수 있게 [보안 안내(SECURITY.md)](SECURITY.md)에 점검 방법을 정리했습니다.

- **실행되는 코드가 없습니다.** 플러그인(`abciplaw/`)은 글(Markdown)과 설정(JSON) 파일뿐이고 hooks, MCP 서버, 스크립트, 실행 파일이 없습니다. 권한 확인 창을 건너뛰는 설정도 없습니다.
- **추가 외부 통신 기능이 없습니다.** 웹 검색, 업로드, 메일 발송을 하지 말라고 지시하며 예외가 없습니다. 사무소에도 자동으로 보내지 않습니다 *(모델 제공자의 데이터 처리 정책은 사용 중인 에이전트 설정을 따릅니다)*.
- **5분이면 직접 확인할 수 있습니다.** 점검 명령을 SECURITY.md에 실었고, 같은 점검이 이 저장소의 모든 변경마다 GitHub Actions로 자동 실행됩니다.

## 꼭 알아 두실 것 (신규성 보호 & AI 한계)

- 결과는 스킬마다 정해진 폴더(`patent-portfolio/`, `trademark-search/`)에만 저장되고 git에 올라가지 않도록 설정됩니다. 사용자가 직접 보내기 전에는 어디로도 전달되지 않습니다.
- **결과물을 공개하지 마세요 (공개 Issues·PR 제한 이유).** 출원 전 발명이나 결과 파일을 공개 저장소, GitHub 이슈·PR, 블로그, AI 대화 공유 링크에 올리면 그 자체로 **공지(공개)**가 되어 특허 신규성을 잃을 수 있습니다(특히 유럽·중국 등 해외 출원에 치명적입니다). **이용자의 신규성 상실 사고를 원천 방지하기 위해 이 저장소의 공개 Issues·PR 작성은 제한하며, 모든 문의와 버그 제보는 비공개 메일로만 받습니다.**
- 판정과 제안은 선행기술 조사 없이 낸 **예비 의견**입니다. 선행기술 기반 진보성, 실효적 청구범위 설계, 국가별 공지예외·해외출원 시점, 이해충돌 여부는 반드시 변리사와 상담해 정하세요.

## 검토 의뢰 & AI 상담 커넥터

1. **비공개 이메일 1차 문의 (권장)**: 먼저 출원 여부·공개 일정·이해충돌 확인이 필요한 내용(요약서 13절 또는 상표 검토 요약)을 메일 제목에 `[GH-특허]` 또는 `[GH-상표]`를 붙여 보내 주세요. 검토 의뢰가 확정되면 선별하신 결과 폴더(`ABC의뢰_YYYYMMDD.zip`, '출원 비권장' 항목 포함)를 보내 주시면 변리사가 출원 범위와 순서를 제안드립니다.
   - 비공개 메일: `abcip@abcip.co.kr`
   - 홈페이지: [abcip.co.kr](https://abcip.co.kr/?utm_source=github&utm_medium=readme&utm_campaign=startup_ip_skills)
2. **원격 AI 커넥터로 바로 상담 접수 (선택·별도 대화)**: 로컬 스킬 자체는 보안을 위해 네트워크 기능을 일절 넣지 않았습니다. 별도의 Claude·ChatGPT·Codex 대화에서 바로 사무소 비용 원칙 확인이나 상담 문의를 남기시려면 **[ABC AI 커넥터 (`https://abcip.co.kr/mcp`)](https://abcip.co.kr/ai-connector?utm_source=github&utm_medium=readme&utm_campaign=startup_ip_skills)** 또는 [abcip.co.kr/llms.txt](https://abcip.co.kr/llms.txt)를 이용하실 수 있습니다.

## ABC IP LAW 오픈소스 IP 툴킷

| 저장소 / 서비스 | 대상 | 핵심 기능 |
|---|---|---|
| **[abciplaw/startup-ip-skills](https://github.com/abciplaw/startup-ip-skills)** *(현재 저장소)* | 스타트업·개발팀 | 코드 0·네트워크 0 특허 포트폴리오 발굴 + 선행상표 검색(키프리스 검색식) 스킬 |
| **[abciplaw/kipo-guides-mcp](https://github.com/abciplaw/kipo-guides-mcp)** | 변리사·IP팀·개발자 | 지식재산처(MOIP, 구 특허청 KIPO)·특허심판원 5대 영역 45종 공식 심사기준·로카르노·니스 로컬 MCP 서버 & CLI |
| **[abciplaw/korean-ip-skills](https://github.com/abciplaw/korean-ip-skills)** | IP 실무자·연구자 | 근거 검증(`source-verification`)·수정 범위 통제(`change-control`) 등 한국 IP 실무 워크플로 |
| **[abcip.co.kr AI 커넥터 (원격 MCP)](https://abcip.co.kr/ai-connector?utm_source=github&utm_medium=readme&utm_campaign=startup_ip_skills)** | Claude·ChatGPT·Codex 사용자 | 설치 없이 `https://abcip.co.kr/mcp` 연결로 사무소 정보 확인 및 변리사 상담 접수 |

---

## English

**Startup IP Skills** are open AI-agent skills that startup and SME development teams run on their own projects. They are published by **[ABC IP LAW](https://abcip.co.kr/en?utm_source=github&utm_medium=readme&utm_campaign=startup_ip_skills)**, a Korean patent and trademark firm.

The first skill, **Patent Portfolio Discovery** (`/abciplaw:patent-portfolio`, updated in `v0.7.0`), finds patent candidates from your codebase and/or separate R&D proposals and IR decks, explains them in plain language through a two-step founder dialogue (separating patentable core concepts from trade secrets), screens them with a calibrated filter that pairs candid examiner expected rejections with attorney strengthening points, plans a tiered portfolio, and writes a disclosure for each priority invention. Output is in Korean by default. The second skill, **Trademark Pre-filing Search** (`/abciplaw:trademark-search`), helps non-specialists preparing a Korean trademark application: it checks distinctiveness, prepares ready-to-paste KIPRIS search expressions the user runs themselves, and assesses the prior marks they bring back. See [abciplaw/README.en.md](abciplaw/README.en.md).

The plugin (`abciplaw/`) is text only, with no executable code and no additional network capability; see [SECURITY.md](SECURITY.md) for a five-minute check you can run before installing, or use [PROMPT.md](abciplaw/PROMPT.md) without installing anything.

```text
/plugin marketplace add abciplaw/startup-ip-skills
/plugin install abciplaw@startup-ip-skills
/abciplaw:patent-portfolio
```

**Confidentiality & Novelty Protection**: To prevent accidental public disclosure (loss of novelty) of unpublished inventions, public GitHub issues and PRs are restricted on this repository. Send all inquiries, bug reports, or consultation requests privately to `abcip@abcip.co.kr`, or use our separate remote AI connector (`https://abcip.co.kr/mcp`, guide at [abcip.co.kr/ai-connector](https://abcip.co.kr/ai-connector?utm_source=github&utm_medium=readme&utm_campaign=startup_ip_skills)).

## 라이선스 · License

[Apache License 2.0](LICENSE). 다시 배포할 때는 [LICENSE](LICENSE)와 [NOTICE](NOTICE)를 함께 실어야 합니다(제4조). 「ABC특허법률사무소」·「ABC IP LAW」·「abciplaw」 이름과 로고는 이 라이선스에 포함되지 않습니다(제6조). Redistributions must carry the NOTICE file (Section 4). The firm's names and logo are not licensed (Section 6).

<sub>이 저장소의 내용은 법률 자문이 아닙니다. Nothing in this repository is legal advice.</sub>
