# 🔬 Feynman (Companion-Inc/feynman): 터미널에서 논문 검색·검증·리뷰·재현·초안까지 — Pi 위에 얹은 오픈소스 AI 연구 에이전트의 10개 워크플로, 4개 서브에이전트, 출처·철회 검증 파이프라인

- **Repository**: [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) · 문서 [feynman.is/docs](https://feynman.is/docs) · 저장소 규약 [AGENTS.md](https://github.com/Companion-Inc/feynman/blob/main/AGENTS.md) · 릴리스 노트 [RELEASES.md](https://github.com/Companion-Inc/feynman/blob/main/RELEASES.md) · 평가 하네스 [evals/README.md](https://github.com/Companion-Inc/feynman/blob/main/evals/README.md) · 워크플로 프롬프트 [prompts/](https://github.com/Companion-Inc/feynman/tree/main/prompts) · 스킬 [skills/](https://github.com/Companion-Inc/feynman/tree/main/skills)
- **Stars**: ⭐ 10,930 (forks 1,154, watchers 35, open issues 7, created **2026-03-19 18:53 UTC**, last push **2026-12-28 14:48 UTC**, 기본 브랜치 `main`, 누적 커밋 **888개**, 기여자 **18명**, 최신 정식 릴리스 **`v0.5.92`**(2026-12-28 14:48 UTC), 직전 `v0.5.91`(12-26)·`v0.5.90`(12-24)·`v0.5.89`(12-22)·`v0.5.88`(12-21), GitHub 언어 **TypeScript**, **MIT**(`LICENSE`, 1,072 B), 저장소 크기 28,583 KB, topics `ai-agent`·`arxiv`·`cli`·`literature-review`·`pi-coding-agent`·`research`, 최신 커밋 `3e3d6e5`("Restore Shift+Enter newlines via stock Pi keybindings and release 0.5.92 (#422)"), 홈페이지 [feynman.is](https://feynman.is)); 2026-12-29 11:52–12:05 KST `gh api`·얕은 클론 실측. 같은 날 07:50 KST 조회 값은 10,907 별·포크 1,150이었고, TypeScript daily **+238**(13위)이었다.
- **Category**: `Skills` / Research Agent CLI · Workflow Prompt Pack · Verifier & Reviewer Subagents · Provenance & Citation Audit · Deterministic Eval Harness
- **Project**: Companion Inc의 오픈소스 **AI 연구 에이전트**("The open source AI research agent."). [Pi](https://github.com/earendil-works/pi-coding-agent)(v1.12.0) 런타임 위에 얹혀, 한 줄 명령(`feynman "what do we know about scaling laws"`)으로 **논문·문헌 조사, 비판 리뷰, 논문 주장 대 코드 감사, 재현 계획, 학습 레시피, 출처 비교, 초안 작성, 벤치마크 기반 실험 루프, 요약**을 돈다. 10개 워크플로 명령(`/deepresearch`·`/lit`·`/review`·`/audit`·`/replicate`·`/recipe`·`/compare`·`/draft`·`/autoresearch`·`/summarize` + `/log`)이 있고, 결과는 `outputs/`(초안은 `papers/`)에 남는다. 4개의 번들 연구 서브에이전트(`researcher`·`verifier`·`reviewer`·`writer`)와 16개 스킬이 함께 배포된다. 검색원은 alphaXiv 계열 도구, 8개 과학 데이터베이스(arXiv·bioRxiv·Crossref·Europe PMC·medRxiv·OpenAlex·PubMed·Semantic Scholar), 웹, Hugging Face, 로컬 PDF·문서다. README와 SYSTEM 프롬프트의 제1 원칙은 "**Evidence over fluency**"다.
- **License / Runtime**: **MIT**. Node.js **`>=22.22.0`**(`package.json` `engines`, `.nvmrc` 24.21.0), npm `@companion-ai/feynman`(bin `feynman`). Pi와 형제 패키지 `@earendil-works/pi-*` 1.12.0(peer: pi-agent-core·pi-ai·pi-coding-agent·pi-tui), `pi-subagents` 0.91.0, `pi-web-access` 0.49.0, `pi-docparser` 4.0.0, `pi-btw` 0.11.1, `@companion-ai/alpha-hub` 0.1.7, `posthog-node`, `undici`, `fast-xml-parser` 5.12.1. 설치 스크립트(macOS/Linux `curl … | bash`, Windows `irm … | iex`) 또는 npm 전역 설치. 텔레메트리는 **PostHog 기본 켜짐**, `FEYNMAN_TELEMETRY=off` 또는 `DO_NOT_TRACK=1`로 끈다.
- **Key Themes**: 워크플로 10개(+`/log`), 서브에이전트 4개(`researcher`·`verifier`·`reviewer`·`writer`), 스킬 16개, 확장 research-tools 도구 **10개** + `pi-web-access` 3개(`web_search`·`fetch_content`·`get_search_content`), 과학 DB **8원**, 파일 기반 아티팩트 계약(`outputs/.plans/<slug>.md`→`.drafts/`→`outputs/<slug>.md`→`<slug>.provenance.md`), **verifier**의 인용 부착·URL 실재 확인·DOI 이중 대조·**철회/정정 표시 확인**, **reviewer**의 FATAL/MAJOR/MINOR 게이트, RLM 요약 3계층(창 6,000자·겹침 500자·문턱 8,000/60,000자), `/autoresearch` 유계 실험 루프(기본 20회), `/replicate` 환경 선택 게이트, 12문항 결정론 평가(LLM 심사자 없음), 정직한 상태 표기(`verified`·`unverified`·`blocked`·`inferred`)

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

"AI로 논문을 읽고 쓴다"는 도구는 많지만, 연구자가 실제로 불신하는 이유는 모델이 모른다는 것이 아니라 **모르는 것을 아는 척한다**는 것이다. Feynman의 SYSTEM 프롬프트와 워크플로 프롬프트는 다음 병목을 직접 겨냥한다.

1. **환각 출처·수치·벤치마크.** RESEARCHER의 "Integrity commandments"는 여섯 가지다: 출처를 절대 지어내지 않고(검색이 0건이면 존재하지 않는다), 확인하지 않은 프로젝트를 주장하지 않고, 읽지 않은 세부를 외삽하지 않고, "**URL or it didn't happen**", 요약 전에 읽고, 상태를 정직히 표시한다. VERIFIER는 초안의 모든 사실 주장을 연구 파일의 출처에 앵커링하고 URL을 `fetch_content`로 확인하며, 출처를 찾을 수 없는 주장은 **지우거나 TODO로 바꾼다**.
2. **대화형 답변에는 감사 흔적이 없다.** Feynman은 모든 워크플로에 **필수 아티팩트 목록**을 두고(계획서, 초안, 인용본, 최종본, provenance 사이드카), 단계가 도달하기 전에 자리표시자 파일을 만들지 못하게 하며, 실패해도 채팅만 남기지 않고 `blocked`·`partial` 아티팩트와 provenance를 쓰게 한다.
3. **긴 문서에서 컨텍스트가 부패한다.** `/summarize`는 문서를 프롬프트에 주입하지 않고 디스크의 외부 변수로 두고, 6,000자 창·500자 겹침으로 **문맥 압력이 문서 크기가 아니라 창 크기에 비례**하도록 읽는다(RLM 패턴). 60,000자 초과는 청크 + 병렬 researcher 서브에이전트의 3계층이다.
4. **다단계 조사의 맥락 압력.** 4개 서브에이전트는 **파일 기반 핸드오프**를 한다 — 자식은 결과를 파일에 쓰고 부모에는 한 줄 참조만 돌려준다. 그래서 병렬 수집(`subagent_workflow`, 동시성 상한 4)이 부모 컨텍스트를 불리지 않는다.
5. **검증 없는 "실험 자동화".** `/autoresearch`는 최적화 대상·지표·방향·벤치마크 명령·변경 범위·환경·최대 반복을 먼저 확정하고 계획을 승인받은 뒤에만 루프를 돈다. `/replicate`는 환경(Local·venv·Docker·Modal·RunPod·계획만)을 **명시적으로 고르기 전에는 실행하지 않는다**.
6. **프롬프트를 고쳐도 좋아졌는지 모른다.** `evals/`는 12개 질문에 대해 `/lit` 또는 `/deepresearch`를 돌려 arXiv·Crossref·doi.org에 대한 **결정론적 검사**(LLM 심사자 없음)로 `done`·`cites`·`valid`·`title`·`recall`을 채점한다. 프롬프트·도구·확장·Pi 버전을 바꾸면 같은 모델·문항으로 전후 실행을 남기고 결과 파일을 함께 커밋하라고 규정한다.
7. **"확인했다"는 말의 남용.** SYSTEM 프롬프트는 `verified`·`confirmed`·`checked`·`reproduced`를 **실제로 확인하고 증거를 가리킬 수 있을 때만** 쓰며, 검증을 못 하면 `Verification: BLOCKED`로 표시하게 한다. VERIFIER는 "Refuse fake certainty"를 명령으로 받는다.

| 병목 | 기제 | 파일 |
| :--- | :--- | :--- |
| 환각 출처·수치 | 연구자 6계명, "URL or it didn't happen" | `.feynman/agents/researcher.md` |
| 인용·URL 미검증 | 인라인 인용 부착, URL 실재 확인, DOI 이중 대조·철회 확인 | `.feynman/agents/verifier.md` |
| 감사 흔적 부재 | plan→draft→cited→final→provenance 아티팩트 계약 | `prompts/deepresearch.md`, `AGENTS.md` |
| 컨텍스트 부패 | RLM 3계층 요약(창 6,000자) | `prompts/summarize.md` |
| 맥락 압력 | 서브에이전트 4종 + 파일 핸드오프 + `subagent_workflow` | `.feynman/agents/`, `.feynman/SYSTEM.md` |
| 프롬프트 회귀 | 12문항 결정론 eval | `evals/run.mjs`, `evals/questions.jsonl` |
| 조사 논리 구멍 | reviewer FATAL/MAJOR/MINOR 검증 패스 | `prompts/deepresearch.md`, `.feynman/agents/reviewer.md` |

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 279파일, src 3,245줄, research-tools 확장 3,332줄, 스킬 16·프롬프트 11·서브에이전트 4

| 영역 | 규모(실측) | 내용 |
| :--- | ---: | :--- |
| `src/` | 29파일 **3,245줄** TS | CLI(`cli.ts`, `index.ts`), Pi 런처(`pi/launch.ts`·`runtime.ts`·`settings.ts`·`packages.ts`·`web-access.ts`), 모델 카탈로그·프로바이더, 설정(`setup/`), 텔레메트리(`telemetry/posthog.ts`), 경로(`config/paths.ts`), 시스템(`self-update.ts`·`node-version.ts`) |
| `extensions/research-tools*` | 27파일 **3,332줄** | Pi 확장: 도구 **10개** 등록 + 과학 DB 8원 연동, 요청 페이서, PubMed/Europe PMC JATS 파서, Hugging Face, 관측(`telemetry.ts`), 시작 알림(`launch-notice.ts`) |
| `skills/` | **16개** `SKILL.md` | alpha-research, autoresearch, deep-research, docker, eli5, literature-review, ml-training-recipe, paper-code-audit, paper-writing, pdf-explore, preview, replication, research-review, session-log, session-search, source-comparison |
| `prompts/` | **11개** md | audit, autoresearch, compare, deepresearch, draft, lit, log, recipe, replicate, review, summarize (모두 `topLevelCli: true`) |
| `.feynman/` | 7파일 | `SYSTEM.md`(42줄), `settings.json`, 테마, `agents/researcher.md`(99줄)·`verifier.md`(66줄)·`reviewer.md`(91줄)·`writer.md`(55줄) |
| `tests/` | **62개** 테스트 파일 | `node --test` + tsx, `test(` 호출 **403개**(문자열 카운트), 격리 tmpdir |
| `evals/` | 12문항 + 결과 6쌍 | `questions.jsonl`, `run.mjs`, `results/*.jsonl`·`*.md`(2026-09-23·24 실행 6회) |
| `package.json` | 버전 0.5.92 | `feynmanReleaseBudget`: 타르볼 ≤2 MiB·언팩 ≤8 MiB·파일 ≤1,000 |
| `website/` | 56파일 | Astro 문서 사이트 |
| `RELEASES.md` | 196,815 B | v0.5.x 전체 공개 릴리스 이력 |

### B. Pi 호스트 경계와 도구 표면

Feynman은 Pi를 감싼다. Pi가 런타임(모델 제공자·자격증명·세션 영속·확장 로딩·파일 도구)을 소유하고, Feynman은 `package.json`의 `pi` 블록으로 확장(`./extensions/research-tools.ts`), 프롬프트(`./prompts`), 스킬(`./skills`), 테마, 서브에이전트(`./.feynman/agents`)를 등록한다. AGENTS.md는 "**Feynman wraps Pi**"라며 Pi 패키지 버전·문서·런타임 소스를 먼저 읽고, Pi 확장을 새로 만들기 전에 기존 확장을 찾으라고 규정한다.

| 표면 | 도구 | 하는 일 |
| :--- | :--- | :--- |
| alphaXiv(`alpha.ts`) | `alpha_search`·`alpha_get_paper`·`alpha_ask_paper`·`alpha_read_code`·`alpha_annotate_paper`·`alpha_list_annotations` | 논문 검색·섹션 읽기(하위 소제목·감싼 문단·펜스 보존, v0.5.84)·논문에 질문·코드 읽기·주석 |
| 과학 DB | `feynman_science_database_search` | 8원: `arxiv`·`biorxiv`·`crossref`·`europepmc`·`medrxiv`·`openalex`·`pubmed`·`semanticscholar`. 인용 정렬·날짜 정렬·시맨틱 질의·DOI 직접 조회(`/works/{doi}`) |
| Hugging Face | `hf_dataset_info`·`hf_repo_files`·`hf_repo_read_file` | 데이터셋 카드·스플릿·기능·접근 상태, 저장소 파일 목록·작은 텍스트 읽기 |
| pi-web-access | `web_search`·`fetch_content`·`get_search_content` | 웹 검색(다중 쿼리·도메인 필터·최신성 필터), 페이지 본문 수집, 로컬 PDF 읽기(v0.5.86) |
| MCP | `feynman mcp add` | Zotero 같은 사용자 도구를 MCP 서버로 연결 |

**소스 라우팅 규칙**(researcher.md): 일반 ML·CS 논문은 Semantic Scholar(인용 정렬) → alphaXiv, 생의학은 PubMed → Europe PMC(오픈액세스 전문 섹션), 인용 그래프는 OpenAlex의 `openalex_citations:`·`openalex_references:`, 키워드가 놓치는 개념·최신 연구는 OpenAlex `semantic:` 질의, 웹·문서·저장소는 `web_search` → `fetch_content`, 알려진 ID는 arXiv·Crossref 직접 조회. 질문마다 **2–4개 바꿔 쓴 질의**를 돌려 합치라고 적는다. 요청 페이서가 Crossref(유료 풀 400 ms·비유료 1,200 ms)·Semantic Scholar·arXiv·PubMed를 조절하고, API 키가 있으면 Semantic Scholar 429를 최대 6회(상한 15초) 재시도, arXiv는 2회(`Retry-After` 준수) 후 OpenAlex로 폴백, Hugging Face는 25초 타임아웃·429 1회 재시도, PubMed/Europe PMC는 JATS 인라인 텍스트를 순서 그대로 보존한다.

### C. 워크플로 10종 — 명령, 필수 아티팩트, 서브에이전트, 게이트

| 명령 | 하는 일 | 필수 아티팩트(예) | 서브에이전트 | 특수 게이트 |
| :--- | :--- | :--- | :--- | :--- |
| `/deepresearch <topic>` | 병렬 연구원 + 인용 검증의 계획형 조사 | plan·draft·**cited**·final·provenance | researcher(0–6), verifier, reviewer | 규모 결정(직접 검색 vs 2·3–4·4–6 연구원), verifier 후 reviewer 순서 고정 |
| `/lit <topic or lab>` | 합의·이견·열린 질문의 문헌 리뷰; 연구실·PI면 출판 코퍼스 리뷰 | plan·research-*·final·provenance | researcher, verifier, reviewer | 연구실이면 `notes/<slug>-publications.md` 먼저 |
| `/review <paper or draft>` | 심각도별 비판 + 수정 계획 | `-review-plan.md`·`-review-evidence.md`·`-review.md` | researcher, reviewer(선택) | 요약·강점·치명·주요·경미·재현성·추천 |
| `/audit <paper>` | 논문 주장 vs 공개 코드 | plan·`<slug>-audit.md` | researcher, verifier | 방법·기본값·지표·데이터 처리 대조 |
| `/replicate <paper>` | 재현 계획, 환경 선택 후 실행 | 계획·스크립트·원출력 | researcher | **환경 선택 전 실행 금지** |
| `/recipe <task>` | 순위 매긴 ML 학습 레시피 | `-recipe.md`·provenance | researcher | 데이터 가용성·스키마 미확인이면 `unverified` |
| `/compare <topic>` | 출처 비교 행렬 | plan·`-comparison.md` | researcher, verifier | 동의·불일치·불확실 구분 |
| `/draft <topic>` | 연구 결과로 논문형 초안 | plan·`papers/<slug>.md` | writer, verifier | 결과·수치·표는 추적 가능해야 |
| `/autoresearch <idea>` | 벤치마크 기반 유계 실험 루프 | `autoresearch.md`·`.jsonl`·`.sh` | — | 지표·방향·명령·범위·환경·승인, 기본 20회 |
| `/summarize <source>` | RLM 패턴 요약 | `outputs/.notes/<slug>-raw.txt`·`<slug>-summary.md` | researcher(Tier 3) | Tier 1/2/3 분기 |
| `/log` | 세션 로그 | `notes/` | — | 완료 작업·발견·열린 질문·다음 단계 |

`/deepresearch`의 7단계가 Feynman의 표준형이다. **Plan**(즉시 `outputs/.plans/<slug>.md`에 질문·필요 증거·규모 결정·과제 원장·검증 로그·결정 로그) → **Scale**(단일 사실·"what is X"는 직접 검색; 2–3개 비교는 researcher 2개, 넓은 조사 3–4개, 다도메인 4–6개) → **Gather**(직접 모드면 최소 3개 질의, 검색어를 `-research-direct.md`에 기록; 서브에이전트면 질문별 브리프와 `-workflow.js`를 써서 `subagent_workflow`로 실행) → **Draft**(합성은 리드가 직접; 발명 금지) → **Cite**(직접 모드면 리드가, 서브에이전트 모드면 **verifier 필수**) → **Review**(직접 모드면 리드가 `-verification.md`, 서브에이전트 모드면 **reviewer**; verifier와 reviewer를 같은 병렬 호출에 넣지 않는다) → **Deliver**(초안을 `papers/` 또는 `outputs/`로 복사하고 provenance 사이드카 작성).

절차의 합성은 함수 합성으로 쓸 수 있다.

$$
\mathrm{Deliver}(q) = \mathrm{Record} \circ \mathrm{Review} \circ \mathrm{Verify} \circ \mathrm{Draft} \circ \mathrm{Gather} \circ \mathrm{Plan}(q)
$$

### D. 파일 기반 아티팩트 계약 — 완전성 불변식과 slug

모든 워크플로는 주제에서 짧은 **slug**(소문자·하이픈·군더더기 없는 ≤5단어)를 뽑아 한 실행의 모든 파일 이름 접두사로 쓴다. 계획 `outputs/.plans/<slug>.md`, 중간 연구 `<slug>-research-web.md` 등, 초안 `outputs/.drafts/<slug>-draft.md`, 인용본 `<slug>-cited.md`, 검증 `<slug>-verification.md`, 최종 `outputs/<slug>.md` 또는 `papers/<slug>.md`, provenance `<slug>.provenance.md`. 일반 이름(`research.md`·`draft.md`·`brief.md`·`summary.md`)은 금지되어 동시 실행이 충돌하지 않는다.

`/deepresearch`는 실행이 끝날 때 다음 파일들이 **디스크에 존재**해야 한다.

$$
\mathcal{A}(q) = \lbrace \mathrm{plan},\quad \mathrm{draft},\quad \mathrm{cited},\quad \mathrm{final},\quad \mathrm{provenance} \rbrace \subseteq \mathrm{Files}(\mathrm{run}(q))
$$

단계 전에는 자리표시자 파일을 만들지 않고, 능력이 실패해도 채팅만으로 끝내지 않으며 감소 모드(degraded)로 진행해 `blocked`·`partial` 최종본과 provenance를 쓴다. 검증을 끝내지 못하면 provenance에 `Verification: BLOCKED`를 적는다. 장기·재개 가능한 작업은 `outputs/.plans/`의 계획을 **외부화된 작업 기억**으로, 워크스페이스 루트의 `CHANGELOG.md`를 시간순 실험 노트로 쓴다(단발 작업에는 만들지 않는다).

### E. Verifier — 인용 앵커링, URL·DOI·철회 확인, 결과 provenance 감사

verifier의 여섯 번째 명령은 "Refuse fake certainty"다. 초안 $D$, 출처 집합 $S$, 사실 주장 $c$의 집합에 대해 요구되는 조건은 다음과 같다.

$$
\forall c \in \mathrm{Claims}(D)\quad \exists s \in S : \mathrm{supports}(s, c) \land \mathrm{cite}(c) \neq \varnothing
$$

고아 인용(본문의 `[N]`이 Sources에 없음)과 고아 출처(Sources의 항목이 본문에서 한 번도 인용되지 않음)는 모두 금지된다.

$$
O_{\mathrm{body}} = \lbrace n : [n] \in D,\quad n \notin S \rbrace = \varnothing, \qquad O_{\mathrm{src}} = \lbrace s \in S : s \notin \mathrm{cites}(D) \rbrace = \varnothing
$$

**URL 실재 확인**: 각 출처 URL을 `fetch_content`로 열어 실제로 주장 내용이 있는지 본다. 404면 다른 URL(보관·미러·갱신 링크)을 찾고, 없으면 그 출처와 그에만 의존한 주장을 지운다. 관련 없는 곳으로 리다이렉트되면 죽은 링크로 취급한다.

**DOI·arXiv 이중 대조**: 인용된 각 논문은 두 색인(`feynman_science_database_search`의 `arxiv` 또는 `crossref`, 그리고 `openalex` 또는 `semanticscholar`)에서 제목·연도·제1저자가 일치하는지 확인한다. 불일치는 조용히 유지하지 않고 출력에 표시한다(한 논문이 다른 제목의 프리프린트 기록과 학회 기록을 가질 수 있으므로 어느 기록과 일치했는지 적는다).

**철회·정정 확인**(v0.5.90): DOI가 있는 모든 인용 논문에 대해 Crossref의 `isRetracted`·`updatedBy`, OpenAlex의 `isRetracted`를 조회한다. 철회·철수·제거된 논문은 주장의 근거로 쓰지 않고 다른 출처를 찾거나 주장을 지우고 제거 사실을 보고한다. 정정·정오표·우려 표명은 유지하되 표시하고 공지를 링크한다. 조회가 실패하면 실패한 색인을 밝히고 "**retraction status not checked**"라고 쓴다 — "없다"고 보고하지 않는다.

**결과 provenance 감사**: 저장 전에 숫자·백분율, 벤치마크 이름·표, 그림·이미지 참조, 개선·우월 주장, 데이터셋 크기·실험 설정, 차트·시각화를 훑어 각각이 출처 URL·연구 노트·원 아티팩트 경로·스크립트 경로로 매핑되는지 확인한다. 매핑 안 되면 지우거나 TODO로 바꾼다. `illustrative`·`simulated`·`representative`·`example` 캡션은 사용자가 명시적으로 요청하지 않은 한 충분치 않다고 보고 시각화를 제거하고 빠진 실험을 표시한다. 지원 없는 수치·차트·표는 지운다.

### F. Reviewer와 검증 게이트

reviewer의 작업은 동료 심사가 아니라 **검증 패스**다: 지원 없는 주장, 논리적 공백, 단일 출처에 기댄 핵심 주장, 과장된 확신을 찾는다. `/deepresearch`는 reviewer의 결과를 **FATAL / MAJOR / MINOR**로 분류하고,

$$
\mathrm{Deliver}(D) \text{ requires } \mathrm{FATAL}(\mathrm{Review}(D)) = \varnothing
$$

로 요구한다. FATAL이 있으면 고친 뒤 **한 번 더** review 패스를 돌리고, MAJOR는 Open Questions에 적고, MINOR는 수용한다. 수정이 1–3개의 단순 교정이면 작은 지역 `edit`, 섹션·표 재작성 등 3개 이상의 실질 수정이면 인용본을 읽고 `-revised.md`를 새로 쓴다(최종 후보는 `-revised.md`가 있으면 그것, 없으면 `-cited.md`).

리드는 계획·위임·합성·전달을 맡고, 분해가 의미 있을 때만 서브에이전트를 띄운다. 하위 과제를 조용히 건너뛸 수 없고 건너뛰거나 합친 과제는 계획 아티팩트에 기록해야 한다. 합성 뒤 중요한 주장에는 **적대적 검증 패스 최소 1회**를 요구한다.

### G. RLM 요약 — 창 크기에 비례하는 컨텍스트

`/summarize`는 "표준 요약은 문서 전체를 주입하며 약 15k 토큰을 넘으면 앞부분이 무너진다(context rot)"고 전제하고, 문서를 `outputs/.notes/<slug>-raw.txt`로 디스크에 내려둔 채 경계가 정해진 창만 읽는다. 기본 문턱은 다음과 같다.

$$
w = 6000,\quad o = 500,\quad T_1 = 8000,\quad T_2 = 60000
$$

(창 $w$자, 겹침 $o$자, Tier 1 문턱 $T_1$자, Tier 2 문턱 $T_2$자.) 문서 길이 $C$자의 창 수는

$$
N(C) = \left\lceil \frac{C - o}{w - o} \right\rceil
$$

로 유도된다(겹침 500자·창 6000자면 한 창이 새로 5,500자를 덮는다).

| 길이 | Tier | 전략 |
| :--- | :---: | :--- |
| $C < T_1$ (8,000자) | 1 | 직접 읽기 — 전체를 컨텍스트에 주입(짧은 입력에는 안전, 창 읽기는 마찰만 준다) |
| $T_1 \le C \le T_2$ | 2 | RLM-lite — 창 단위 bash 추출, 점진 노트를 디스크에 |
| $C > T_2$ (60,000자) | 3 | Full RLM — bash 청크 + 병렬 researcher 서브에이전트 |

선행 가드: GitHub 저장소 URL이면 raw README를 가져오고(HTML 페이지는 요약 대상 문서가 아니다), 원격 URL은 `fetch_content`가 아니라 `curl -sL -o`로 디스크에 쓴다(반환값이 컨텍스트로 들어가면 외부 변수 원칙이 깨진다). 가져온 파일이 50바이트 미만이면 중단, 1KB 초과인데 읽을 수 있는 텍스트가 100자 미만이면 바이너리로 보고 중단, 같은 이름의 출력이 있으면 덮어쓸지 묻는다. 설정값은 한 번 `[summarize] config window=… overlap=… tier1=… tier2=…`로 기록한다.

### H. `/autoresearch`와 `/replicate` — 유계 실험과 환경 게이트

**`/autoresearch`**: 기존 `autoresearch.md`·`autoresearch.jsonl`이 있으면 재개/새로 시작을 묻고 `CHANGELOG.md`의 최근 항목을 읽는다. 없으면 ① 최적화 대상 ② 벤치마크 명령 ③ 지표 이름·단위·방향 ④ 변경 가능 파일 범위 ⑤ 최대 반복(기본 **20**)을 받고, 실행 환경(Local·새 git 브랜치·venv/conda·Docker·Modal·RunPod)을 묻고, 계획 전체를 승인받는다. 시작하면 `autoresearch.md`·`autoresearch.jsonl`·`autoresearch.sh`를 만들고 기준선을 돌린 뒤, 매 반복에서 편집 → 벤치마크 → 결과·증거·결정 기록 → 기준선과 비교 → **유지·되돌리기·실패 가설 기록**을 한다. 보고할 때는 가장 좋았던 설정만이 아니라 **try한 모든 설정(유지·되돌림·실패)의 지표**를 함께 적고 시드 간 변동을 밝힌다.

$$
\text{keep } x'_{t} \text{ if } m(x'_{t}) \succ m^{\mathrm{best}}; \quad \text{otherwise revert and log the failed hypothesis}
$$

**`/replicate`**: researcher로 구현 세부를 뽑고(ML이면 레시피 패스), 계획을 쓰고, **실행 전에 사용자에게 환경을 묻는다** — Local, 격리 venv/conda, Docker, Modal(`modal` CLI가 있을 때만), RunPod(`runpodctl`+`RUNPOD_API_KEY`가 있을 때만), 계획만. "Do not install packages, run training, or execute experiments without confirming the execution environment first." 실험 결과는 계획한 검사가 실제로 통과했을 때만 replicated라 부른다. Docker 샌드박스 스킬은 `allowed-tools: Bash(docker:*)`로 실행 권한을 컨테이너 안으로 좁힌다.

### I. 평가 하네스 — 12문항, LLM 심사자 없는 결정론 채점

`evals/questions.jsonl`의 질문은 **12개**다: `q01`–`q06`은 Feynman의 논문 발견 검색 벤치마크 6질의(test-time compute·speculative decoding·sparse autoencoders·CRISPR base editing·mixture of experts·RAG), `q07`–`q09`는 LitQA2(`futurehouse/lab-bench`, CC-BY-SA-4.0)의 그대로의 문항, `q10`–`q12`는 ML·생물학 밖의 손저술 주제(계량경제·일기예보·우주론)다. 각 문항에는 기대 핵심 논문(`key_papers`)이 붙어 있고, 채점은 다음 열이다.

| 열 | 정의 |
| :--- | :--- |
| `done` | 최종 `outputs/<slug>.md`와 `outputs/<slug>.provenance.md`가 존재 |
| `cites` | 최종 출력의 서로 다른 arXiv ID와 DOI 수 |
| `valid` | 해석된 식별자 비율(arXiv API `id_list`, Crossref, 비-Crossref DOI는 doi.org handle API 폴백). 네트워크로 조회 실패한 것은 분모에서 제외 |
| `title` | 해석된 제목이 ID가 붙은 같은 줄에 단어 토큰으로 **≥60%** 나타나거나(저자-연도 인용은 제1저자 성), 그 비율 |
| `recall` | 질문의 기대 핵심 논문이 식별자 또는 정규화 제목으로 최종 출력에 나타난 비율 |
| `wall`·`tokens`·`cost` | 격리된 홈·임시 디렉터리의 모든 Pi 세션 파일(부모+서브에이전트, 중복 제거) 합계 |

정식화하면, 네트워크 조회가 성공한 식별자 집합 $I_{\mathrm{ok}}$에 대해

$$
\mathrm{valid} = \frac{\lvert \lbrace i \in I_{\mathrm{ok}} : \mathrm{resolves}(i) \rbrace \rvert}{\lvert I_{\mathrm{ok}} \rvert}, \qquad \mathrm{recall}(q) = \frac{\lvert K(q) \cap \mathrm{Found}(D) \rvert}{\lvert K(q) \rvert}
$$

이다. 규칙은 "**같은 모델·같은 문항 id로 전후 실행을 돌리고 두 결과 파일을 변경과 함께 커밋**"이며, 한 번의 실행은 잡음이 크니 실패 목록을 읽으라고 적는다. 각 문항은 새 임시 워크스페이스와 자체 `FEYNMAN_HOME`에서 돌아 실제 `~/.feynman`을 건드리지 않으며, 모델 제공자는 `models.json`으로 주입한다(키는 환경변수에서 읽고 디스크에 쓰지 않는다). 결과는 `evals/results/<날짜>-<워크플로>-<모델>.jsonl`과 `.md` 요약으로 남고, `--rescore`로 재실행 없이 재채점할 수 있다. 이 디렉터리는 npm 패키지(`package.json` `files`)에 포함되지 않는다.

### J. 텔레메트리, 공급망, 릴리스 규약

- **텔레메트리(PostHog, 기본 켜짐)**: 명령·워크플로·도구·모델·토큰 수·오류(메시지와 스택 트레이스, 홈 폴더는 `~`로 치환)를 보낸다. 프롬프트·모델 출력·논문 내용·도구 인자는 **보내지 않는다**. `FEYNMAN_TELEMETRY=off` 또는 `DO_NOT_TRACK=1`로 끈다.
- **릴리스 규약**: GitHub 릴리스 노트는 `RELEASES.md`의 해당 `## vX.Y.Z` 절에서 생성된다. `package.json`의 `feynmanReleaseBudget`(타르볼 ≤2,097,152 B, 언팩 ≤8,388,608 B, 파일 ≤1,000)으로 패키지 비대를 막고, `tests/release-provenance-reconciliation.test.ts`와 npm provenance 픽스처, `scripts/check-architecture.mjs`, `scripts/check-pi-rpc.mjs`(CLI를 RPC 모드로 부팅해 실제 로드 경로 확인), `health:verify`가 릴리스 전 점검을 맡는다.
- **보안 정리 릴리스**: v0.5.91(Pi 1.12.0·`semver` ReDoS GHSA-rfgr-cjwv-66j6 해소), v0.5.90(Crossref `updatedBy`·`updateTo`·`isRetracted` 노출, DOI 직접 조회로 전환, `hono`·`postcss-selector-parser`·`domutils`), v0.5.89(Pi 1.11.0·`undici`), v0.5.88(`pi-subagents` 0.91.0 — 단일 `subagent` 도구가 9개 핵심 도구로 분해), v0.5.79(중복 5,300줄 제거), v0.5.78(Pi 1.8.0, `cross-spawn`·`minimatch` 정리).
- **문서 동등성**: 사용자에게 보이는 변경은 `README.md`·`RELEASES.md`·`metadata/commands.mjs`·`website/`를 같은 변경에 맞춘다. `CHANGELOG.md`와 계획 파일은 내부 트래커일 뿐이다.

### K. 귀납적 편향(Inductive Bias)과 설계 철학

- **증거가 유창함을 이긴다.** "Evidence over fluency. Prefer papers, official documentation, datasets, code, and direct experimental results over commentary." 관찰과 추론을 분리하고 불확실성을 명시한다.
- **작은 조사가 먼저다.** "Prefer the smallest investigation or experiment that can reduce uncertainty." `what is X` 설명을 다중 에이전트 설문으로 부풀리지 못하게 못 박는다.
- **거절·중단 대신 정직한 상태.** 도구·경로·파싱이 실패해도 `blocked`·`unverified` 표시와 함께 아티팩트를 쓴다. "Never smooth over missing checks."
- **파일이 작업 기억이다.** 계획·검증 로그·CHANGELOG·중간 노트는 디스크에 두고, 자식은 파일에 쓰고 부모에 참조만 돌려준다.
- **기능은 싸워서 살아남는다.** AGENTS.md의 Feature scope는 핵심 연구 일(발견·읽기·서열화·검증·재현·합성)에 직접 기여할 때만 기능을 추가하고, 인접 제품 영역(펀딩·제안서·영업·행정·일반 글쓰기·프로젝트 관리)은 사용자가 특정 연구 실행의 지원으로 명시하지 않은 한 거절한다.
- **동일 산출물 하나.** 워크플로당 정규 Markdown 아티팩트 하나를 전달하고, 표는 정량 비교, Mermaid는 과정·구조, LaTeX는 방정식이 논증을 돕는 곳에만 쓴다.
- **스타일.** "Concise, skeptical, and explicit. No fake certainty."

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2026-12-29 11:52–12:05 KST)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 10,930 / 1,154 / 35 | 생성 / 최근 push | 2026-03-19 / 2026-12-28 (약 285일) |
| Open issues | 7 | 커밋 / 기여자 | 888 / 18 |
| 최신 릴리스 | v0.5.92 (12-28) | 8일간 릴리스 | v0.5.88–.92 (5개) |
| 저장소 크기 | 28,583 KB | 파일 | 279 |
| src / 확장 | 3,245줄 / 3,332줄 (29·27파일) | 스킬 / 프롬프트 / 서브에이전트 | 16 / 11 / 4 |
| 테스트 파일 / `test(` 호출 | 62 / 403 | eval 문항 | 12 (결과 6회) |
| 문서(en) / RELEASES.md | website 56파일 / 196,815 B | 라이선스 | MIT |

### B. 비교 — "AI 연구 에이전트·연구 스킬" 범주에서의 위치

비교 대상은 모두 이 아카이브에 이미 실린 항목이라 공개 사실만 쓴다.

| 도구 | 정체 | 인터페이스 | 검색원 | 인용·출처 검증 | 리뷰/게이트 | 재현·실험 실행 | 라이선스 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Feynman** (`Companion-Inc`) | Pi 위 연구 에이전트 CLI | 터미널 CLI + 11 prompt·16 skill·4 subagent | alphaXiv + **과학 DB 8원** + 웹 + HF + 로컬 PDF | verifier: URL 실재·DOI 이중 대조·**철회/정정**·고아 인용 | reviewer FATAL/MAJOR/MINOR, 적대적 패스 1회 | `/replicate`(환경 게이트), `/autoresearch`(유계 20회) | MIT |
| **ARIS** (`wanshuiyin/Auto-claude-code-research-in-sleep`) | 자율 연구 하네스(스킬 88·10역할군·13워크플로) | Claude Code 등 호스트에 얹는 스킬 팩 | 문헌→실험→논문 파이프라인 | 3층 주장 감사 체인·인용 감사·append-only 의무 원장 | 교차 모델(Crex MCP 기본 `gpt-6-astra`) 적대 리뷰 게이트 | GPU 실험 루프·재개 run-state | MIT (arXiv:2605.03042) |
| **Academic Research Skills** (`Imbad0202`) | 연구 스킬 5개·35모드, 10단계 | 스킬 팩 | 연구질문→집필→리뷰→수정→제출 오케스트레이션 | 인용 실재 게이트(제목 유사도 0.70)·위치자 앵커·선택형 주장 감사(FNR <0.15) | Stage 2.5/4.5 무결성 게이트(M1–M7 체크리스트) | — | 저장소 정책 |
| **Scientific Agent Skills** (`K-Dense-AI`) | 과학 스킬 177개 | 스킬 팩 | `database-lookup` 한 스킬에 80개 DB 검색 | 스킬별 검증 절차 내장 | — | — | MIT (v2.72.0) |
| **PaperOrchestra** (`google-research/paper-orchestra`) | 논문 작성 파이프라인(에이전트 5) | 파이프라인 | 시간 상한 검색-검증 2단 문헌 탐색 | 컴파일 가능성 제약·점수 기반 롤백 | 200편 역설계 자기 벤치마크 | — | 저장소 정책 |

차별점은 **단독 CLI 제품이라는 점과 검증을 워크플로의 명시적 단계(게이트)로 만든 점**이다. ARIS·Academic Research Skills·Scientific Agent Skills는 호스트 코딩 에이전트에 붙이는 스킬 팩이고, Feynman은 Pi를 감싼 별도 CLI로 자체 모델 로그인·세션·프로파일 로그·평가 하네스까지 들고 있다. 검증 면에서는 ARIS의 교차 모델 리뷰 게이트와 Academic Research Skills의 인용 실재 게이트와 겹치지만, Feynman은 **DOI 단위 철회/정정 확인**과 **12문항 결정론 eval의 전후 비교 규약**을 함께 가진다.

### C. 평가 결과 — 저장소에 커밋된 실행 표(2026-09-23·24)

`evals/results/`의 `.md` 요약 표를 그대로 옮긴다(`lit` 워크플로, 문항 4개 부분집합).

| 실행 | 모델 | done | cites | valid | title | recall | wall | tokens |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 09-23 lit 0.5.0 | claude-sonnet-5 | 75% (3/4) | 51 | 100% | 97% | 75% | 7,895 s | 72.19M |
| 09-24 lit 0.5.2 | gpt-5.6-terra | 100% (4/4) | 43 | 100% | 100% | 100% | 2,806 s | 14.05M |
| 09-24 lit 0.5.3 pre-wait | gpt-5.6-terra | 75% (3/4) | 28 | 100% | 100% | 75% | 2,724 s | 14.07M |
| 09-24 lit 0.5.3 | gpt-5.6-terra | 100% (4/4) | 44 | 100% | 100% | 100% | 2,508 s | 13.35M |
| 09-24 lit 0.5.3 pre-wait | claude-opus-5-5 | 50% (2/4) | 54 | 100% | 100% | 50% | 2,459 s | 13.04M |
| 09-24 lit 0.5.3 | claude-opus-5-5 | 100% (2/2) | 85 | 100% | 97% | 100% | 2,199 s | 10.95M |

문항별 편차도 크다: 0.5.3 terra의 q01은 11개 인용(652 s, 3.48M 토큰), q07은 7개(578 s, 4.26M), q10은 15개(650 s, 3.03M). Opus 5.5는 q04(CRISPR base editing)와 q07을 **거절**해 비생물학 문항만 돌렸고, 0.5.0 sonnet-5의 q10은 2,700 s 타임아웃으로 `done: no`(recall 0%)였다. 저장소는 "한 번의 실행은 잡음이 크다"며 전후 비교와 실패 목록 확인을 권한다. 다음 차선으로 ScholarQA-CS2(AstaBench) 인용 정밀도·재현율, DeepResearch Bench FACT, SciCoQA의 92개 논문-코드 불일치(`/audit`)를 "아직 만들지 않은 차선"으로 적어 두었다.

### D. 정량적으로 측정되는 것과 아닌 것

- **저장소에서 직접 센 것**: 파일·줄·스킬·프롬프트·서브에이전트·테스트·eval 문항 수, 릴리스 5개(8일), 기여자 18명, 커밋 888개. 테스트 62파일·`test(` 403개. tool 등록 10개(확장 소스의 `name:` 문자열 기준).
- **저장소가 보고한 것**: eval 표 6회(위 C절)는 자체 결과 파일이고, 4문항 부분집합·2026-09 시점의 프롬프트(0.5.0·0.5.2·0.5.3)이므로 **현재 0.5.92의 성능을 대표하지 않는다**. `cost`가 모두 $0으로 찍힌 것은 `models.json` 제공자 항목에 `cost` 블록이 없었기 때문이다.
- **측정하지 않은 것**: 독립 벤치마크(외부 평가 없음), `/review`·`/audit`·`/replicate`·`/autoresearch`의 품질 수치, 검증 실패율의 집계, 토큰당 비용 벤치마크. 12문항 중 4문항만 반복 실행된 기록이 대부분이다.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 프라이버시·텔레메트리

- **텔레메트리가 기본 켜짐이다.** PostHog로 명령·워크플로·도구·모델·토큰 수·오류 메시지·스택 트레이스를 보낸다. 프롬프트·모델 출력·논문 내용·도구 인자는 보내지 않는다고 README에 적혀 있지만, 스택 트레이스에 로컬 경로(홈은 `~`로 치환)와 오류 문맥이 들어갈 수 있다. 민감한 환경이면 `FEYNMAN_TELEMETRY=off` 또는 `DO_NOT_TRACK=1`을 먼저 설정해야 한다.
- **연구 질문·문헌은 외부 서비스로 간다.** alphaXiv 로그인, Semantic Scholar·OpenAlex·PubMed·arXiv·Crossref·Hugging Face에 질의가 나가고, 웹 검색은 설정된 제공자를 거친다. 공유 풀은 요율 제한에 취약해 무료 API 키(`OPENALEX_API_KEY`, `SEMANTIC_SCHOLAR_API_KEY`)를 권장한다.
- **로컬 파일 접근**: `researcher`·`verifier`는 `read`·`bash`·`grep`·`find` 도구를 가진다. 프로젝트 디렉터리의 파일을 읽을 수 있으므로 격리된 작업 폴더에서 돌리는 편이 안전하다. untrusted 프로젝트의 `.pi/settings.json`이 전역 `sessionDir`·기본 모델을 덮지 못하게 v0.5.77에서 막았지만, 프로젝트 파일 자체의 신뢰는 사용자 몫이다.

### B. 검증의 한계

- **verifier는 LLM이다.** URL을 실제로 열어 확인하고 DOI를 이중 대조하지만, "이 출처가 이 주장을 지지하는가"의 판단은 모델의 독해다. URL이 죽어 주장을 지우면 커버리지가 줄어들 수 있고, 철회 조회가 실패하면 "확인하지 못함" 상태로 남는다.
- **철회·정정은 색인 메타데이터에 의존한다.** Crossref의 `isRetracted`·`updatedBy`, OpenAlex의 `isRetracted`가 비어 있으면 탐지하지 못한다. 저장소도 "조회 실패는 철회 없음의 증거가 아니다"라고 명시한다.
- **실증 재현은 별개다.** `/audit`은 논문 주장과 공개 코드를 대조하지만 코드를 실행해 검증하지는 않는다. 실행 기반 검증은 `/replicate`·`/autoresearch`에서 사용자가 환경을 고를 때만 일어난다.
- **리뷰 게이트는 프롬프트 규율이다.** FATAL 판정은 reviewer 모델이 내린다. 코드가 강제하는 하드 실패가 아니라 프롬프트 계약이므로, reviewer가 문제를 놓치면 조용히 지나간다.

### C. 비용·성능·재현성

- **토큰·시간 소비가 크다.** eval 한 실행이 문항 4개에 10.95M–72.19M 토큰, 2,199–7,895초였다(0.5.0 sonnet-5는 q10에서 2,700초 타임아웃, 18.03M 토큰). 문항당 벽시계 443–2,564초. 서브에이전트 병렬은 `globalConcurrencyLimit 4`로 제한되지만, 긴 작업은 수십 분–수 시간이 걸린다.
- **eval은 작고 낡았다.** 고정 12문항, 대부분 4문항 부분집합, 2026-09 실행, 단일 실행(잡음 큼), 모델·게이트웨이 의존(`Ferrylane` 게이트웨이 경유), Opus의 생물학 문항 거절. "질문 집합을 고정하고 바꾸면 id를 올려라"는 규칙 때문에 확장도 쉽지 않다.
- **v0.x와 빠른 변동.** 8일간 5개 릴리스(v0.5.88–.92), Pi·pi-subagents·pi-web-access·pi-btw 버전을 여러 번 올렸다. v0.5.88에서 단일 `subagent({workflow})` 도구가 9개 도구(`subagent_workflow`+`file`·`subagent_wait` 등)로 바뀌어 옛 프롬프트 형태가 깨졌고, v0.5.91에서 `semver` ReDoS, v0.5.86에서 Gemini Web 검색·DuckDuckGo 첫 요청 차단 등 외부 변화에 계속 맞춰 고친다. 설정·행동이 릴리스마다 바뀔 수 있다.
- **플랫폼 마찰.** Node 22.22+ 필수. Windows는 BOM 문제(v0.5.80에서 시작 시 제거), 콘솔 종료 시 bash 자식 정리(v0.5.74), Ctrl+Break 종료(v0.5.75) 등 고친 이력이 있다. `npm test`는 `--test-concurrency=1`로 직렬 실행된다.
- **패키지 크기 예산.** 타르볼 2 MiB·언팩 8 MiB·1,000파일 상한이 있어 큰 번들 자산·모델·평가 데이터는 npm 패키지에 들어가지 않는다(`evals/`도 제외).

### D. 범위·자율성의 위험

- **코드 실행은 사용자 승인 뒤에만이지만, 일단 승인하면 로컬 셸에서 돈다.** `/autoresearch`는 변경 범위 안의 파일을 편집하고 벤치마크 명령을 실행한다. 새 git 브랜치·venv·Docker·Modal·RunPod 중 하나를 고르라는 안내가 있지만, 사용자가 Local을 고르면 작업 디렉터리를 직접 수정한다.
- **파이프라인 밖의 일반 작업은 거절한다.** AGENTS.md는 펀딩·제안서·영업·행정·일반 글쓰기·프로젝트 관리를 Feynman의 기본 범위에서 배제한다. 범용 어시스턴트로 쓰려면 기대가 어긋난다.
- **환각 방지는 확률적이다.** "Never fabricate a source"는 프롬프트 명령이고, verifier가 모든 인용을 다시 확인하는 구조지만, 초안이 스스로 수치를 지어내거나 verifier가 놓치면 남는다. 결과 provenance 감사가 방어선이지만 자동 증명은 아니다.
- **유지보수 규모.** 열린 이슈 7개, 기여자 18명, 감시 35명. 회사(Companion Inc) 제품이자 오픈소스(MIT)다. `docs parity`가 README·RELEASES·metadata·website를 함께 고치도록 요구하지만, 사내 소스(예: Ferrylane 게이트웨이) 기준의 eval 결과가 중심이라 외부 재현은 설정 부담이 있다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

- **런타임**: Node.js `>=22.22.0`(npm 패키지 `@companion-ai/feynman`), 또는 설치 스크립트. Pi와 형제 패키지 1.12.0이 `package.json`에 고정되어 있다.
- **모델 인증**: `feynman setup`으로 모델 제공자에 로그인(또는 API 키). alphaXiv 도구는 `feynman alpha status`로 로그인 상태 확인, 셸에서는 공용 `alpha`가 아니라 `feynman alpha …`를 호출한다.
- **선택 키**: `OPENALEX_API_KEY`·`SEMANTIC_SCHOLAR_API_KEY`(공유 한도 회피), `CROSSREF_MAILTO`(Crossref polite 풀), `HF_TOKEN`(Hugging Face 401·429 완화). `FEYNMAN_TELEMETRY=off`·`DO_NOT_TRACK=1`로 텔레메트리 끔.
- **산출물 위치**: `outputs/`(리뷰·읽기 목록·요약), `papers/`(논문형 초안), `experiments/`(실험 코드·로그), `notes/`(세션 로그), `outputs/.plans/`(장기 작업 계획), `CHANGELOG.md`(로컬 실험 노트, git 무시).
- **세션·설정**: `~/.feynman/` 아래 설정·세션(`~/.feynman/sessions/*.jsonl`), 키바인딩 `~/.feynman/agent/keybindings.json`. `FEYNMAN_HOME`으로 위치 변경.

### B. 설치·사용 커맨드

```bash
# macOS / Linux
curl -fsSL https://feynman.is/install | bash

# Windows (PowerShell)
irm https://feynman.is/install.ps1 | iex

# 또는 npm (Node.js 22.22+)
npm install -g @companion-ai/feynman

# 모델 제공자 로그인·설정
feynman setup
feynman doctor
```

```bash
# 자유 질의와 워크플로
feynman "what do we know about scaling laws"
feynman lit "RLHF alternatives"
feynman deepresearch "mechanistic interpretability"

# 슬래시 워크플로(대화형 세션 포함)
/deepresearch <topic>
/lit <topic or lab>
/review <paper or draft>
/audit <paper>
/replicate <paper>
/recipe <task>
/compare <topic>
/draft <topic>
/autoresearch <idea>
/summarize <source> [--window-size 6000] [--overlap 500] [--tier1-threshold 8000] [--tier2-threshold 60000]
/log

# MCP 도구 연결(예: Zotero)
feynman mcp add <name> ...
```

```bash
# 대화형 단축키
#   Enter 전송, Shift+Enter(또는 Ctrl+J) 새 줄, Alt+Enter(Ctrl+Q on Windows/WSL) 후속 큐잉
#   /hotkeys 로 확인, ~/.feynman/agent/keybindings.json 으로 변경
```

### C. 평가·개발·검증 커맨드

```bash
# 평가(먼저 빌드: npm ci && npm run build)
node evals/run.mjs --model ferrylane-openai/gpt-5.6-terra --models-json /path/to/models.json \
  [--ids q01,q04] [--workflow lit|deepresearch] [--concurrency 2] [--timeout-min 45]
node evals/run.mjs --workflow deepresearch --continue   # 계획 게이트 뒤 승인 1턴
node evals/run.mjs --rescore evals/results/<file>.jsonl # 재실행 없이 재채점
# 결과: evals/results/<date>-<workflow>-<model>.jsonl + .md, 작업 폴더 ~/.cache/feynman-evals/

# 테스트·정적 검사
npm test
npm run typecheck
npm run architecture:check
npm run health:verify
node scripts/check-pi-rpc.mjs      # CLI를 RPC 모드로 부팅해 로드 경로 확인
```

`models.json`(eval·커스텀 제공자) 예시는 `evals/README.md`에 있다: `providers` 아래 `baseUrl`·`api`(`openai-responses`)·`apiKey`(환경변수 참조 `$FERRYLANE_API_KEY`)·`models`(id·reasoning·input·contextWindow·maxTokens). 키는 환경변수에서 읽고 디스크에 쓰지 않는다.

### D. 워크플로별 입출력 요약

| 워크플로 | 입력 | 출력 |
| :--- | :--- | :--- |
| `/deepresearch` | 주제 | `outputs/<slug>.md` + `.provenance.md`, 계획·초안·인용본·검증 로그 |
| `/lit` | 주제·연구실·PI | `outputs/<slug>.md` + provenance; 연구실이면 `notes/<slug>-publications.md` |
| `/review` | 논문·초안(arXiv ID·URL·파일) | `outputs/<slug>-review.md`(요약·강점·치명·주요·경미·재현성·추천·Sources) |
| `/audit` | 논문 + 공개 저장소 | `outputs/<slug>-audit.md`(주장-코드 불일치·누락·재현 위험·Sources) |
| `/replicate` | 논문·주장·벤치마크 | 계획 + (환경 선택 시) 스크립트·원출력, `CHANGELOG.md` |
| `/recipe` | 과제·논문 | `outputs/<slug>-recipe.md` + provenance(추천 1개·순위 표·데이터 노트·갭) |
| `/compare` | 주제 | `outputs/<slug>-comparison.md`(출처·주장·증거 유형·주의·확신 행렬) |
| `/draft` | 주제 | `papers/<slug>.md`(제목·초록·문제·관련연구·방법·증거·한계·결론·Sources) |
| `/autoresearch` | 아이디어·지표·명령·범위 | `autoresearch.md`·`.jsonl`·`.sh`, `CHANGELOG.md`; 모든 설정의 지표 보고 |
| `/summarize` | URL·저장소·PDF·파일 | `outputs/<slug>-summary.md`(+`outputs/.notes/<slug>-raw.txt`) |
| `/log` | 현재 연구 작업 | `notes/` 세션 로그(완료·발견·열린 질문·다음 단계) |

### E. 연구·실무 활용 포인트

- **문헌 조사 파이프라인을 재현 가능한 아티팩트로.** `outputs/<slug>.md` 옆의 `.provenance.md`(날짜·라운드·조회/수용/거부 출처 수·검증 상태·계획 경로·중간 연구 파일)는 같은 조사를 다시 돌릴 때 비교 기준이 된다. 검증을 통과한 출처 목록 자체가 재사용 가능한 근거 자산이다.
- **인용이 있는 초안을 위한 검증기.** `verifier`의 URL 실재·DOI 이중 대조·철회 조회는 자기 논문·리포트에 대한 사전 점검으로도 쓸 수 있다. 논문의 DOI가 철회·정정되었는지 확인하는 절차를 도구 호출로 외부화한 사례다.
- **프롬프트 회귀의 기계적 기준선.** 12문항 결정론 eval(LLM 심사자 없음)은 프롬프트·스킬·Pi 버전을 바꿀 때마다 같은 조건으로 돌려 커밋하는 규율을 제안한다. citation validity·title match·recall은 결정론적으로 재현 가능해 다른 연구 에이전트의 변경 회귀 측정에도 이식할 수 있다.
- **서브에이전트 위임의 파일 계약.** 자식은 파일에 쓰고 부모에 참조만 돌려주며, "건너뛴 과제는 계획 아티팩트에 기록"하고 "합성 뒤 적대적 검증 1회"를 요구하는 패턴은 조사형 에이전트 설계의 일반 원칙으로 참고할 만하다.
- **재현 실험의 안전 게이트.** `/replicate`·`/autoresearch`의 "환경 선택 전 실행 금지"와 Docker 샌드박스 스킬(`Bash(docker:*)`)은 에이전트가 코드를 실행하기 전에 권한 경계를 사람이 정하게 만드는 사례다.
- **주의**: 실행 전 텔레메트리 opt-out과 로컬 파일 접근 범위를 확인하고, eval 결과를 현재 버전의 성능으로 일반화하지 않는다. 무료 데이터베이스 API 키를 설정해 공유 한도로 인한 재현 실패를 줄이는 편이 좋다.
