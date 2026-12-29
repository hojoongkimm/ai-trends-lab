# 📂 AutoRAG (Marker-Inc-Korea/AutoRAG): 내 파일·메일·채팅에 과적합하는 로컬 RAG — WASM XGBoost LTR, 제로 재임베딩 Query-LoRA, HippoCamp 82.6%

- **Repository**: [Marker-Inc-Korea/AutoRAG](https://github.com/Marker-Inc-Korea/AutoRAG) · 문서 [autorag-docs.nomadamas.org](https://autorag-docs.nomadamas.org) · 아키텍처 [docs/contributing/architecture.md](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/contributing/architecture.md) · 벤치마크 [docs/retrieval/benchmarks.md](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/retrieval/benchmarks.md) · Learning to Rank [learning-to-rank.md](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/retrieval/learning-to-rank.md) · Query-LoRA [query-lora.md](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/retrieval/query-lora.md) · 검색 기억 [memory.md](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/retrieval/memory.md) · Jev 결정 [jev.md](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/retrieval/jev.md) · 데스크톱 앱 [dazziapp.com](https://dazziapp.com)
- **Stars**: ⭐ 6,240 (forks 583, watchers 34, open issues 118, discussions 사용, created **2024-01-10 12:25 UTC**, last push **2026-12-29 02:40 UTC**, 기본 브랜치 `main`, 누적 커밋 **1,702개**, 기여자 **55명**, 최신 정식 릴리스 **`v2.20.1`**("AutoRAG v2.20.1", 2026-12-28 12:47 UTC), 직전 `v2.20.0`(12-27)·`v2.19.5`(12-27)·`v2.19.4`(12-26)·`v2.19.0`(12-25), GitHub 언어 **TypeScript**, **Apache-2.0**(`LICENSE`, 11,353 B), 저장소 크기 116,856 KB, topics 20개(`local-rag`·`agentic-rag`·`learning-to-rank`·`lora`·`fine-tuning`·`document-parser`·`mcp-server`·`local-first-ai`·`file-search`·`memory`·`claude-code`·`embeddings`·`knowledge-base`·`local-first`·`macos`·`windows`·`rag`·`semantic-search`·`ai-agents`·`finder-alternative`), 최신 커밋 `657710b`("fix(windows): run the whole test suite on Windows and fix what it hid (#2591)", 2026-12-29 11:40 KST), 홈페이지 [dazziapp.com](https://dazziapp.com)); 2026-12-29 11:52~12:05 KST `gh api`·얕은 클론 실측. 같은 날 07:50 KST 조회 값은 6,226 별·포크 582이었고, TypeScript daily **+71**(9위)이었다.
- **Category**: `LLM` / Local-First RAG · On-Device Small-Model Fine-Tuning (LTR + Query-LoRA) · Hybrid Retrieval (SPLADE + Dense) · MCP Librarian Agent · Evidence Ledger & Citations
- **Project**: 한국 팀 Marker Inc의 **자기 진화형 로컬 RAG 에이전트**. "**Local RAG that overfits to your files, emails & chats via on-device small-model fine-tuning**." 일반 ML에서 과적합은 버그지만 개인·팀 문서 검색에서는 목표다 — 프로젝트 코드명·계약 서식·사내 약어·반복 질문에 특화된 검색기를 만들기 위해, 평소 검색 기록을 로컬 SQLite(`ranking.db`)에 남기고 **온디바이스 소형 모델**(WASM XGBoost Learning-to-Rank, 제로 재임베딩 Query-LoRA)을 계속 학습한다. PDF·Office·**HWP/HWPX**·오디오·비디오·Gmail/IMAP·Google Drive·iCloud·Dropbox·Slack·Discord·Teams·Telegram·WhatsApp·**KakaoTalk(macOS)**·iMessage(macOS)·Lark·Notion·Obsidian·GitHub·브라우저 기록·RSS·코딩 에이전트 세션까지 제자리에서 검색한다. 표면은 MCP 서버, CLI·Lite, TUI, TypeScript SDK, 메신저 브리지(Telegram·Discord·WhatsApp), 데스크톱 앱 **Dazzi**(macOS·Windows)다. 저장소 `legacy/`에는 원래의 Python AutoRAG(RAG AutoML·파이프라인 최적화, `pip install AutoRAG`)가 별도 트리로 남아 유지된다.
- **License / Runtime**: **Apache-2.0**(`legacy/`도 Apache-2.0). **Node.js `>=24.0.0`** 또는 **Bun `>=1.2`**, **RAM 8 GB 이상**, macOS·Linux·Windows. **Docker 없음**. 로컬 임베딩은 MinSync의 EmbeddingGemma 2 + SPLADE 희소 검색이 기본(비용 $0)이고, Ollama·llama.cpp 또는 사용자의 API 키(BYOK)로 모델을 붙인다. 문서 파싱은 HWP/HWPX·PDF·DOCX에 `kordoc`(4.26.21), PDF.js 6.4.299, 스프레드시트 SheetJS, OCR `tesseract.js` 7. 결정 모델 **Jev**(`jev-use` 0.8.0)가 필수이고, Pi(`@earendil-works/pi-coding-agent` 1.7.0)를 호스트로 쓴다. `@autorag/librarian` v2.20.1, 바이너리 `autorag`·`autorag-mcp`·`librarian`.
- **Key Themes**: 8단계 검색 흐름(라우팅→분해→데이터소스 선택→병렬 검색→읽기·판단→빠른 답+검증→큐레이션→기억), **Jev 타입 결정**(`noul`·`choice`·`score`, 문턱 0.75·0.5·0.5·0.7), 결과 병합의 최소-최대 정규화 + **보강 보너스**(상한 0.3), `RecordCut`(문서당 상한)·읽기 예산, **ranking.db 로그 → WASM XGBoost `rank:ndcg` 랭커**(5시드 앙상블, 홀드아웃 부트스트랩 게이트), **제로 재임베딩 Query-LoRA**(문서 벡터 동결, 상위 9층 어댑터, 검증 게이트 0.002 롤백), **EvidenceLedger**(`[eN]`→`[n]` 측정된 줄·쪽·섹션), 검색 기억(v5, 판정 증거·유사 질문·장기 인사이트), **readonly 기본 OS 샌드박스**(sandbox-exec·bwrap·Win32 Low Integrity), 읽기 전용·전체 2모드 권한, 데이터소스 연합(in-place, 마이그레이션 없음)

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

README의 첫 문단이 문제를 정면으로 쓴다: "대부분의 로컬 검색·세컨드 브레인 도구는 모든 노트북을 똑같이 취급한다 — 하나의 얼어붙은 범용 임베딩 모델과 한 번 손으로 조정한 랭킹 공식이 당신이 일하는 방식을 배우지 않는다. 한편 코딩 에이전트는 바이너리 폴더를 `ls`와 `grep`으로 무식하게 훑으며 시간과 토큰을 태운다." AutoRAG가 겨냥하는 병목은 다음 여섯이다.

1. **범용 임베딩은 내 코퍼스에 특화되어 있지 않다.** 웹 전체에 평균적인 검색기는 프로젝트 코드명·계약 서식·사내 약어·반복 질문에 약하다. 개인 코퍼스에서는 **과적합이 목표**이며, 평소 검색 기록이 학습 신호가 된다.
2. **형식의 파편화.** `.pdf`·`.docx`·**`.hwp`/`.hwpx`**·`.pptx`·`.xlsx`·`.csv`·`.eml`·오디오·비디오뿐 아니라 메일(Gmail/IMAP)·클라우드 드라이브·메신저·노션·옵시디언·GitHub·브라우저 기록·코딩 세션까지 검색해야 한다. `ripgrep`은 이 바이너리·오피스·오디오·채팅을 못 읽는다.
3. **데이터를 옮겨야 검색된다는 전제.** 별도 볼트·Docker 스택·Postgres·Redis를 요구하는 RAGFlow·AnythingLLM·세컨드 브레인 앱은 마이그레이션을 강제한다. AutoRAG의 첫 번째 핵심 가치는 "**Never migrate your data to search it**" — CLI가 소유한 저장소(`lazykatok`·`discrawl`·크롤러)를 제자리에서 연합한다.
4. **정적 랭킹.** 수작업 융합(최소-최대 정규화·상한 있는 보강 보너스·선택적 리랭커)은 검색 기록이 쌓여도 변하지 않는다. AutoRAG는 검색마다 후보 풀·채널 순위·노출 위치·인용 지원 여부를 로그로 남겨 **학습형 랭커**로 넘긴다.
5. **증거의 신뢰성.** 답이 어떤 청크에 근거했는지, 그 청크가 파일의 몇 줄·몇 쪽·어느 섹션인지 모델이 지어내면 안 된다. AutoRAG는 검색 도구가 돌려준 모든 결과를 `EvidenceLedger`에 등록하고, 모델의 `[eN]` 인용을 하네스가 측정된 위치와 함께 `[n]`으로 다시 쓴다.
6. **무엇을 고치면 되는지 모르는 복잡도.** "RAG 학위 없이도 바로 작동" — 파이프라인 튜닝·벡터 DB 운영·OpenAI 키 없이 로컬 임베더와 MinSync 자동 설치로 숨긴다. 세 번째 가치는 "**Fast by design**" — 한 설정 모델이 전체 루프를 소유하고, 검색은 사전 빌드 인덱스만 읽는다(검색·refresh·MCP retrieve는 인덱싱을 하지 않는다).

| 병목 | 대안이 실패하는 방식(README 표) | AutoRAG의 기제 |
| :--- | :--- | :--- |
| 텍스트만 검색 | `ripgrep` — `.docx`·`.pdf`·`.hwp`·오디오·비디오·메일·채팅 불가 | kordoc·PDF.js·im-not-llm 파싱 미러 + SPLADE·dense 하이브리드 |
| 코드 중심 에이전트 | Claude Code·OpenCode — 대형 오피스·오디오 폴더에서 느리고 비쌈(HippoCamp 3.6배 느림·2.2배 비쌈) | 로컬 `$0` 색인 + 검색 도구 + 증거 원장 |
| 일회성 변환기 | MarkItDown·Whisper — 증분 동기화·하이브리드 인덱스·리랭크·최신 버전 인식·연합 검색 없음 | MinSync CDC + dupey 버전/중복 + 메일·채팅 연합 |
| 중앙 RAG 스택 | RAGFlow·AnythingLLM — 무거운 Docker·별도 볼트·정적 임베딩 | 제자리 인덱스, Docker 없음, 자기 적응 소형 모델 |
| 최신 버전·중복 | `proposal-final`·`proposal-v3`·`proposal (1)` 혼재 | dupey 중복·근사 중복 가족 탐지, 최신본 강조 |
| 인용 환각 | 모델이 경로·쪽·줄을 지어냄 | EvidenceLedger + 측정된 `lineNumber`·`pageStart`·`section` |

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 2,161파일, src 544파일 117,994줄, 테스트 526파일, legacy Python 318파일

| 영역 | 규모(실측) | 내용 |
| :--- | ---: | :--- |
| `src/` | 544파일 **117,994줄** TS | `agent/`(AutoRAGAgent·2단계 검색·라우팅·분해·evidence ledger·answer citations·permission gate·readonly sandbox), `retrieval/`(레지스트리·ParallelRetriever·ResultMerger·record-cut·time-window·reranking), `minsync/`, `memory/`, `datasource/`, `parser/`, `mirror/`, `find/`, `cli/`, `tui/`, `mcp/`, `cloud/`, `lightfind/`, `dupey/`, `convert/`, `profiles/`, `automation/`, `web/`, `embedding/`, `filesystem/`, `process/`, `observability/`, `ltr/`, `htmem/`, `messaging/`, `relay/` 등 30여 영역 |
| `test/` | **526개** `.test.ts` | Vitest 5.0.5, `it(`·`test(` 호출 약 **5,480개**(문자열 카운트), `scripts/run-test-files.mjs`로 실행, Windows 전체 스위트 통과 수정(#2591, 12-29) |
| `legacy/` | 698파일(Python **318파일**) | 원래 Python AutoRAG(RAG AutoML), 별도 `pyproject.toml`·문서, 유지보수 중 |
| `docs/` | **70개** md | retrieval 8편(benchmarks·learning-to-rank·query-lora·memory·jev·reranking·evidence-and-citations·overview), datasources 25여 편, agents·indexing·guide·reference·contributing |
| `skills/` | **4개** `SKILL.md` | `autorag`, `autorag-lite-setup`, `autorag-setup`, `autorag-doctor` |
| `plugins/` | 51파일 | Claude·Cursor 플러그인 매니페스트(`.claude-plugin/`·`.cursor-plugin/`), `server.json`(MCP), `glama.json` |
| `package.json` | `@autorag/librarian` 2.20.1 | 의존성: `@bubblyworld/xgboost-ts` 1.0.0(정확 핀), `@earendil-works/pi-*` 1.7.0, `kordoc` 4.26.21, `pdfjs-dist` 6.4.299, `tesseract.js` 7, `jev-use` 0.8.0, `mailparser`, `discord.js`, `@llblab/pi-telegram`, `@modelcontextprotocol/server`, `@parcel/watcher`, `gpt-tokenizer`, `puppeteer-core`, `slides-grab` |
| README | 4개 언어 | 영문·한국어·중국어·일본어 |

### B. Pi 호스트 경계와 표면

AutoRAG는 Pi를 개조한 **사서(librarian)** 에이전트다. Pi가 런타임(모델 제공자·자격증명·세션 영속·확장 로딩·파일 도구)을 소유하고, AutoRAG는 도메인 도구(검색·데이터소스·기억·중복·계산기 등)와 오케스트레이션(Jev 라우팅·판정, 데이터소스 조율, MinSync 준비, 검색 기억, 2단계 검색, 구조화 결과 방출)을 등록한다. 패키지는 사설 제공자를 가정하지 않고, 첫 실행은 Pi의 `/login`·`/model`가 소유한다. TUI(`autorag tui`)는 Pi의 `InteractiveMode`를 쓰고, `/login`·`/logout`·`/model`·`/resume`·`/new`·`/tree`·`/compact`·`/settings`는 Pi의 명령이다.

| 표면 | 용도 | 시작점 |
| :--- | :--- | :--- |
| MCP 서버(`autorag-mcp`·`librarian`) | Claude Code·Claude Duet·OpenCode·Codex·Cursor·Gemini CLI·Hermes 등에 파일·메일·채팅 검색을 붙임 | `autorag.search`·`autorag.search_datasource_<id>`·`autorag.report`·`autorag.evidence`·refresh. 검색·보고·refresh·evidence만 노출하며 파일을 지우고 옮기고 편집하는 도구는 없다 |
| CLI·Lite | 스크립트·인덱싱·검색·중복 스캔·LTR/Query-LoRA 학습 | `autorag lite`(`init`·`retrieve`·`report`), `autorag refresh`, `autorag ltr …`, `autorag htmem …` |
| TUI | 번호 붙은 출처와 함께하는 대화형 검색 | `autorag tui` |
| TypeScript SDK | `AutoRAGAgent`·커스텀 `RetrievalMethod` 내장 | `@autorag/librarian` 패키지 |
| 메신저 브리지 | Telegram·Discord·WhatsApp에서 질문 | `--telegram`·`--discord`·`--whatsapp` |
| 데스크톱 앱 | Dazzi(macOS·Windows) — 인용 대화·Quick Look·중복 묶음 | dazziapp.com |

**한 검색의 데이터 흐름(문서 8단계)**:

1. **라우팅(Jev)** — 질문이 `local`·`organize`(파일·폴더 작업)·`extra`(지식 답·기타)·`config`(자기 설정) 중 어느 분기인지 결정 모델이 답한다. `local`을 벗어나려면 분기 확률이 `NON_LOCAL_ROUTE_PROBABILITY_THRESHOLD = 0.75` 이상이어야 하고, 아니면 `local`로 돌아간다.
2. **분해** — 여러 검색이 필요한 질문은 Jev의 `noul` 확률이 `DECOMPOSE_PROBABILITY_THRESHOLD = 0.5`에 닿으면 **최대 5개** 하위 질의로 나눈다.
3. **데이터소스 선택** — 구성된 데이터소스마다 하나, 그리고 예약된 공개 웹 후보에 대해 Jev가 "검색해야 하는가"를 `noul`로 답한다.
4. **검색** — `RetrievalMethodRegistry`의 메서드를 `ParallelRetriever`가 병렬 실행하고 `ResultMerger`가 정규화·중복 제거·보강 후 병합한다. 데이터소스 결과는 `filterDatasourceScope`를 거친다. 돌아온 모든 출처는 그 실행의 `EvidenceLedger`에 등록되고 `[eN]` id가 붙는다.
5. **읽기·판단** — 사서가 유망한 출처를 실제 경로로 `bash` 읽기로 열어 충분성·최신성을 평가하고 충돌을 해소한다.
6. **빠른 답 → 검증** — 모델이 빠른 첫 답을 쓰고, Jev의 후속 확인(`FOLLOW_UP_PROBABILITY_THRESHOLD = 0.5`)이 검증 단계가 필요한지 정한다. 첫 답의 오류는 `revise_answer` 도구로 주장 단위(`c1`, `c2`, …) 교정·철회·추가로 고친다 — 사용자는 실제로 읽은 원문을 그대로 보고 취소선·교체 표시를 본다.
7. **큐레이션** — `deriveResultsFromAnswer`가 모델의 인라인 `[eN]`·`[file:<절대 경로>]` 인용을 원장으로 해석해 첫 등장 순서대로 `[1]`, `[2]`, …로 다시 쓰고 인용된 출처마다 결과 하나를 만든다. 일치하는 증거가 없거나 모델이 스스로 쓴 숫자 표시는 **버리고 보고**한다(`citation-without-result`).
8. **기억** — 최종 답 뒤 인용된 증거를 출처 메서드로 되돌려 한 번의 배치 Jev 호출로 판정하고, `EVIDENCE_SUPPORT_THRESHOLD = 0.7` 이상만 검색 기억에 저장한다.

### C. Jev — 생성이 아니라 계량된 확률로 묻는다

AutoRAG는 하나의 **결정 모델**(TypeSafe의 Jev, `jev-use` 엔진, `jev` 도구)을 **필수**로 요구한다. Jev는 채팅 모델이 아니라 상태에 대한 타입 질문(`noul` 예/아니오 확률, `choice` 옵션 선택, `score` 서열 눈금)에 **보정된 확률**로 답한다. "숫자를 돌려주고 **문턱은 호출자가 소유**한다 — 모델은 자기 일을 채점하거나 실행 간에 표류할 수 없다." 질문 라우팅·분해 확인·후속 확인·인용 관련성·증거 판정이 모두 Jev에게 묻는다.

| 문턱 | 값 | 쓰임 |
| :--- | ---: | :--- |
| 비-로컬 경로 | 0.75 | `organize`·`extra`·`config`로 빠지려면 이상 |
| 분해 | 0.5 | 이 이상이면 최대 5개 하위 질의 |
| 후속 확인(검증 단계) | 0.5 | 이 이상이면 검증 |
| 증거 지원(`EVIDENCE_SUPPORT_THRESHOLD`) | 0.7 | 이 이상만 기억에 저장 |
| 인용 관련성 컷 | < 0.3 | 이 아래면 무관으로 판정해 인용 제거 |

백엔드는 Dazzi Models(로그인 시 기본) 또는 OpenRouter(미로그인 기본, `typesafe/jev-1.13` — AutoRAG의 라우팅 바닥·권한 문턱이 이 모델로 보정되었다), OpenAI(`gpt-6-luna`), TypeSafe, Vercel AI Gateway, Cloudflare Workers AI, OpenCode, Bivia를 지원한다. 세션 첫 질문에서 예/아니오+선택 두 프로브로 세션 검사를 하고, 실패하면 **sLLM 폴백**(작은 채팅 모델, 기본은 분해 모델 또는 `dazzi/openai/gpt-6-luna`·`openrouter/qwen/qwen3.7-flash`)으로 넘어가며 `decision-model-fallback` 경고를 남긴다. 둘 다 실패하면 `DecisionModelUnavailableError`(CLI 종료 코드 3)로 **검색도 답도 하지 않는다**. sLLM은 채팅 모델의 확률이라 보정된 결정 헤드가 아니며 덜 신뢰할 수 있다고 문서가 명시한다. 요청은 온도 0, 추론 끔, 출력 최대 4,096토큰, 30초 타임아웃, 1회 재시도이며, `submit_decisions` 도구 스키마(`strict: "prefer"`)와 JSON 파싱 폴백으로 타입 답을 읽는다.

### D. 병합·중복·보강 — 최소-최대 정규화와 로그 보너스

`ResultMerger`(실측 `src/retrieval/merger.ts`)는 메서드별 점수를 먼저 [0,1]로 최소-최대 정규화한다(BM25 크기와 코사인 유사도를 위치로 비교하게).

$$
s'_i = \frac{s_i - \min_j s_j}{\max_j s_j - \min_j s_j}
$$

같은 `source`+`id`의 순수 중복은 버리고(첫 등장이 이김, `duplicateHitCount`만 기록) 다른 청크는 유지한다. 어떤 출처 $c$가 여러 청크·여러 메서드로 뒷받침되면 보강 항목 수

$$
\mathrm{corr}(c) = (\mathrm{chunks}(c) - 1) + (\mathrm{methods}(c) - 1)
$$

에 대해 로그 보너스를 더한다(상수 `SAME_SOURCE_CORROBORATION_BONUS = 0.15`, `MAX_CORROBORATION_BONUS = 0.3`).

$$
b(c) = \min\left(0.3,\quad 0.15 \cdot \ln(1 + \mathrm{corr}(c))\right)
$$

보너스를 더한 뒤 생존자 전체를 다시 최소-최대로 [0,1]로 재정규화한다(범위 0이면 1).

$$
S(c) = \frac{s'(c) + b(c) - \min}{\max - \min}
$$

`ParallelRetriever`는 등록된 모든 메서드를 병렬 실행하고 예외가 나면 그 메서드만 건너뛰되, `MinSyncRequiredError`만은 전체 실행을 실패시킨다("내용 검색 없이 조용히 답하는 것보다 오류가 낫다"). 등록 메서드는 `hybrid`(MinSyncHybridMethod: SPLADE 희소 + 공유 CDC 청크의 dense, 희소만으로도 자체 저하), `minsync`(MinSyncVectorMethod — 중복 계상을 피하려고 팬아웃에서 일부러 제외), `<datasource>-lexical`(BM25, 연결마다 하나)이다. 데이터소스는 하이브리드 체인을 제공할 수 있으면 연결마다 `FallbackRetrievalMethod` 하나를 등록해 하이브리드와 그 구성요소를 이중 계상하지 않는다. 파일명 검색(`filename_search`, lightfind + Spotlight/Windows Search/유계 파일시스템 순회)과 웹(`web_search`·`web_fetch`)은 레지스트리 메서드가 아니라 에이전트 도구다.

### E. RecordCut과 읽기 예산 — 긴 문서가 목록을 독차지하지 못하게

`RecordCut`은 백엔드에 원하는 수보다 더 많이(`depth` × limit) 요청하고, 결과를 문서별로 나눠 상한 `perRecord`를 넘지 않게 자른다.

| `limits.recordCut` | 기본 | 범위 | 의미 |
| :--- | ---: | --- | :--- |
| `enabled` | true | — | 끄려면 `false` |
| `depth` | 3 | 1–10 | 백엔드에 `depth` × limit을 요청 |
| `newRecordShare` | 0.5 | 0–1 | 아직 안 보여준 문서를 위해 남기는 몫 |
| `perRecordFloor` | 4 | 1–300 | 한 문서가 최소한 지키는 머리 슬롯 |
| `perRecordDivisor` | 6 | 1–300 | 한 문서 최대 `max(floor, limit/6)` 머리 슬롯 |
| `resultChars` | 60,000 | 양수 | 한 검색 도구 결과 문자 상한 |
| `minReadChars` | 2,000 | 양수 | 이 아래는 "읽지 않음"으로 표시 |

절차는 (1) 최고의 절반을 `perRecord` 상한으로, (2) 아직 안 보인 문서의 최고 구절을 하나씩, (3) 남는 자리를 순위대로. 같은 모듈의 `planReadBudget`은 한 도구 호출의 결과 예산을 결과들 사이에 **max-min 공정하게** 나눠 첫 큰 결과가 전부 쓰지 못하게 한다. 기타 기본 한도: `mergedEvidenceCeiling` 500, `singleDatasourceTopK` 20, `minSyncTopK` 50, `minSyncScopedQueryTopK` 100, `prefetch.minSyncTopK` 100(리랭커 있음)·10(없음), `prefetch.datasourceTopK` 20·10, `prefetch.sectionLimit` 100. `scope`는 가상 경로(`/docs`, `/docs/**`)로 사후 필터하고 over-fetch(`topK*5+20`, 상한 100), `since`/`until`은 ISO-8601 시간창으로 각 메서드에 `max(5×topK, topK+20)`(상한 300) 요청 후 사후 필터한다 — 시간이 없는 결과는 제외하고 보고한다.

### F. 검색 신호에서 학습형 랭커로 — ranking.db에서 WASM XGBoost까지

**로그(`<memoryPath>.ranking.db`)**: 끝난 검색마다 한 행(실행·후보·관측·리랭크·노출·텍스트 신호·기억 사전·라벨). 후보 청크는 텍스트를 저장하지 않고 `source`·`chunkId` 해시·길이·텍스트 신호만 남긴다. 관측은 (채널, 질의)마다 `stage`(prefetch/tool)·`surface`(minsync·datasource:<id>·web·도구명)·`rank`(1-기반)·원 점수·리랭크 점수 등을 담는다. **노출은 피처가 아니다** — 본 적 없는 후보는 인용될 수 없으므로 "보여졌는가"를 피처로 넣으면 모델이 옛 랭커를 다시 학습한다. 노출 위치는 LightGBM의 위치 편향 보정(`lambdarank_position_bias_regularization`)용 `.position`으로 따로 간다.

**등급 라벨 0–3**(LightGBM 기본 `label_gain` $2^{\ell} - 1$에 맞춤):

| 라벨 | 의미 |
| :---: | :--- |
| 3 | 최종 답이 인용하고 Jev $P(\mathrm{supports}) \ge 0.7$ |
| 2 | 최종 답이 인용 |
| 1 | 초안만 인용했고 무관으로 판정되지 않음 |
| 0 | 그 밖(무관 인용 $P(\mathrm{relevant}) < 0.3$ 포함) |

내보내기(`autorag memory export-ltr`)는 LightGBM 텍스트 파일(`train.tsv`·`valid.tsv`·`.tsv.query`·`.tsv.position`·`.rows.jsonl`·`manifest.json`)을 쓴다. 설계 결정: 채널 표현은 `origin_id`·`method_id`(범주형) + `primary_rank`·`primary_raw_score`·`primary_norm_score`로, 새 데이터소스가 와도 `origin_id`가 `nan`이 되어 기존 사전·정규화 점수로 우아하게 떨어진다. 없음(missing)은 0이 아니다(랭크 0은 1위보다 좋게 읽힌다). 전체 실행 단위로 시간 순 분할한다.

**학습(`autorag ltr train`)**: AutoRAG 프로세스 안에서 Python 없이 XGBoost의 WebAssembly 빌드(`@bubblyworld/xgboost-ts` 1.0.0, 정확 핀)로 `rank:ndcg`(LambdaMART)를 적합한다 — `eta` 0.05, `depth` 4, `subsample`·`colsample` 0.8, 검증 nDCG@10 조기 종료, **1스레드**(기계에 따라 결과가 달라지지 않게), `TRAINING_SEEDS = 5`개 시드 모델 평균을 하나의 서빙 모델로 저장. 데이터는 기준 리랭커가 후보를 돌려준 실행만, 서빙 피처(`LTR_SERVING_FEATURE_NAMES`)만, 실행 단위 시간 순으로 학습(가장 오래된)·검증(조기 종료)·**홀드아웃(최신 20%)** 으로 나눈다(사용 가능 실행 **300개** 이상 필요). 한 시드 적합은 시드에 의존한다(944 실행 로그에서 5시드 홀드아웃 MRR 0.759~0.783).

**홀드아웃 게이트**: 학습된 모델을 서빙과 같은 TypeScript 예측기로 홀드아웃에서 채점해 기준 리랭커 순서와 비교하고, 질의별 차이 $\Delta \mathrm{MRR}$과 $\Delta \mathrm{nDCG}\text{@}10$의 95% 부트스트랩 구간(재표본 **5,000**)이 다음 두 조건 중 하나를 만족해야 `passedGate`를 단다.

$$
\left[\ \mathrm{CI95}(\Delta \mathrm{MRR}) > 0 \ \land\ \Delta \mathrm{nDCG}\text{@}10 \ge -0.005\ \right] \ \lor\ \left[\ \mathrm{CI95}(\Delta \mathrm{nDCG}\text{@}10) > 0 \ \land\ \Delta \mathrm{MRR} \ge -0.005\ \right]
$$

점 추정치가 기준선보다 높다는 것만으로는 부족하다("몇백 질문에서는"). 탈락한 모델도 검사를 위해 보관하지만 `latest`가 선택하지는 않는다. **서빙은 opt-in**(`ltr.enabled`, 기본 false)이며, 활성화하면 기준 리랭커 직후 모델이 후보를 채점해 답변 모델이 읽는 순서를 바꾼다 — 증거를 더하거나 빼지 않고, 점수 없는 후보는 뒤에 리랭커 순서로 붙고, 실패하면 리랭커 순서를 유지하고 경고를 남긴다. `autoTrain`은 기본 꺼짐, 새 실행 200개마다 백그라운드 재학습(프로세스당 하나, 메모리 디렉터리당 락 하나).

### G. 제로 재임베딩 Query-LoRA — 문서 벡터는 얼리고 질의 인코더만 적응

`autorag htmem`은 Apache-2.0 `ht-mem` 런타임·트레이너를 쓴다. 서브리트려는 핵심은 **문서 임베딩을 100% 동결**하고(코퍼스 재임베딩 0초) 질의 인코더에만 경량 LoRA 어댑터를 학습한다는 점이다. 순서는 (1) MinSync LanceDB의 동결 문서 벡터, (2) `ranking.db`·`memory.json`에서 검증된 질의-증거 쌍 내보내기(기본 최소 LTR 라벨 2, 검증 질의가 학습에 새지 않게 중복 제거, `valid-fraction` 0.2), (3) `ht_mem.train_lancedb`로 단일 벡터 `query_lora` 어댑터 학습(상위 **9층**, `mix_4qhard_4kmeans` 이중 공간 네거티브 마이닝, 기본 **8 에폭**), (4) 검증 게이트 — 검증 nDCG@10이 최소 이득 `val_gate_min_gain = 0.002`을 넘지 못하면 동결(cold) 모드로 자동 롤백, (5) opt-in 서빙(`htmem.enabled`) — 스코프 없는 로컬 벡터 검색을 `HtMemRetrievalMethod`로 보내고 스코프 질의거나 `ht-mem`이 0건이면 MinSync 벡터로 폴백.

$$
\Delta \mathrm{nDCG}\text{@}10^{\mathrm{val}} < 0.002 \ \Rightarrow\ \text{roll back to frozen query encoder}
$$

전제: 초기화된 MinSync dense 인덱스, crates.io `ht-mem-cli` 바이너리(`cargo install ht-mem-cli --features accelerate,metal`), `ht_mem`·`lancedb`가 있는 Python 환경(`HT_MEM_PYTHON` 또는 `htmem.pythonPath`). Query-LoRA 자동 백그라운드 학습은 없다(전적으로 opt-in). 융합 가중치의 자동 적응이 필요하면 LTR(`autorag ltr auto-train on`)과 함께 쓰라고 안내한다. 벤치마크는 문서 `benchmarks.md`의 표(아래 3절)를 참조한다.

### H. 검색 기억 — 판정을 통과한 증거만, 권고로만

기억은 세션을 넘어 **판정을 통과한 증거 기록**(judged evidence)만 저장한다. 단위는 하나의 기록(질문·그 질문에서 인용된 증거·검색 질의·검색 메서드·Jev의 $P(\mathrm{supports})$·발췌·시각)이다. 최종 답 뒤 인용된 모든 증거를 한 번의 배치 Jev 호출로 "이 증거가 그 문장을 직접 지지하는가, 질문에 필요한가"로 판정하고, **0.7 이상만** 저장한다. Jev에 닿지 못하면 아무것도 저장하지 않고 `evidence-judgment-fallback` 진단에 오류를 그대로 적는다. 판정은 검색을 막지 않는다. 기억은 **지시가 아니라 참고 문맥**이며(`<memory_context>` 사용자 메시지, `check_memory` 도구) 검색 결과 순서를 바꾸지도, 앞의 증거를 덮지도 않는다. 저장은 상한 없이 유지되고(삭제 없음), 100개 판정 기록마다 장기 인사이트로 한 번 요약한다(실패 시 재시도 없음).

프롬프트에 들어가는 세 가지:

| 구성 | 규모 | 규칙 |
| :--- | ---: | :--- |
| 현재 대화 기억 | 최근 **50개** 기록까지 전부 | 오래된 것은 생략 표시 |
| 유사 과거 질문 | 최대 **25개** 질문(다른 대화) | BM25+벡터 하이브리드, **RRF 상수 60**; 질문당 최대 **3**개 기록, 발췌 240자 |
| 장기 인사이트 | 최대 **5개** | 도메인·추천 출처/메서드·근거 수·신뢰도·근거 |

인사이트는 질문 주제로 묶어 **최소 5개 판정 기록 + 최소 2개 검색 실행**을 가진 클러스터만 인사이트가 된다("한 번의 운 좋은 검색이 교훈이 되지 않게"). 기억 파일은 `~/.autorag/memory.json` **버전 5**, 질문 벡터 캐시는 옆의 `memory.json.vectors.db`(질문 해시 키, 임베딩 정체성에 묶임). 파일은 임시 파일+rename 원자 쓰기와 `memory.json.lock` 잠금으로 다른 프로세스의 쓰기를 접는다. 기억 메시지는 질문의 첫 모델 요청 때 한 번 만들어 그 질문의 사용자 메시지 바로 앞에 두고, 이후 요청은 **바이트 단위로 같은 위치에** 다시 보내 제공자의 프롬프트 캐시가 앞 턴을 덮게 한다. 개인정보 경계: 현재 실행이 구성하지 않은 데이터소스의 증거는 **절대 표시하지 않는다**(기억은 워크스페이스·설정을 공유하므로). 원격 세션으로 기억을 읽으면 안 되는 경우 빈 기억으로 답한다. 질문 문구와 인용 발췌·제목은 Jev 백엔드(기본 OpenRouter)로 나가고, 벡터 캐시를 데우면 과거 질문 텍스트가 임베딩 런타임으로 나간다.

### I. EvidenceLedger와 인용 — 모델이 아니라 하네스가 경로를 쓴다

검색 도구가 돌려주는 모든 결과는 대화의 `EvidenceLedger`에 등록되고 `[eN]` id가 옆에 찍힌다. 원장은 `source` + 정규화된 전체 청크의 다이제스트로 키를 잡는다 — 같은 청크를 다시 검색하면 **같은 id**가 나오고 추가 메서드가 `retrieverMix`에 기록된다. id는 프로세스 수명 동안 증가하며 **재발급하지 않는다**(이전 턴에서 본 id는 어느 청크를 가리켰는지 계속 그대로). 저장 내용은 항목당 **2,000자** 상한이고, id는 저장 접두사가 아니라 전체 청크로 키를 잡으므로 앞 2,000자가 같은 두 청크는 다른 id를 유지한다. 모델은 경로·청크를 다시 타이핑하지 않으므로 잘못 인용하거나 발명할 수 없다.

최종 답은 모델이 도구 호출 없이 턴을 끝낸 마지막 어시스턴트 메시지다(도구 호출 전 텍스트는 진행 메모). 모델은 `[e3]`, `[e3, e7]`, 또는 자기가 연 로컬 파일 `[file:<절대 경로>]`로 인라인 인용하고, 하네스가 이를 결과 번호 `[1]`, `[2]`로 다시 쓴다. 출처 번호는 대화의 `CitationNumbers`에서 나오고(이전 답에서 번호가 붙은 출처는 번호 유지, 새 출처는 다음 미사용 번호) 재발급하지 않는다. 한 출처의 결과에는 `number`·`title`·`summary`(인용이 뒷받침하는 문장, **280자** 상한)·`evidence[]`(청크마다 발췌 **400자** + 측정된 `lineNumber`/`lineEnd`·`pageStart`/`pageEnd`·`section`)가 담긴다. 모델이 스스로 적은 `confidence`는 넣지 않는다("측정한 것이 없다"). 위치 측정(`locateChunk`)은 1-기반 줄 번호, 가장 가까운 문서/조항·마크다운 제목, 파서가 실제 쪽을 준 경우에만 쪽 번호(계속된 표의 합성 구분선·헤더 반복 정렬, HWP/HWPX의 `PAGE_BOUNDARY_APPROXIMATE` 경고 이후 쪽 인용 보류, 한 쪽 표 행 25개 초과 시 보류 등)를 쓰며, 청크가 **정확히 한 곳**에만 일치할 때만 위치를 보고한다. 진단 코드: `citation-without-result`, `line-reference-unverified`, `page-reference-unverified`, `citation-irrelevant`, `citation-relevance-fallback`. 최종 조정(`stripUnresolvedCitations`)이 "응답의 모든 `[n]`은 `results[].number`로 해석되고, 해석 안 되는 인용은 결과로 남기지 않는다"는 불변식을 강제한다.

### J. 권한·샌드박스 — 쓰기를 커널 경계에서 막는다

권한은 **결정 모델(Jev)도 호출별 승인 팝업도 없이** 두 모드뿐이다: **`readonly`(기본)** 와 **`full`**.

| 모드 | 동작 |
| :--- | :--- |
| `readonly`(기본) | 읽기·검색·검사는 자유. 디스크 수정·삭제 불가. 모든 `bash`(TUI `!`, Windows `powershell` 포함)가 세션 임시 디렉터리(`$TMPDIR`/`%TEMP%`) 밖 쓰기를 막는 OS 수준 읽기 전용 샌드박스에서 실행된다. 쓰기 도구(`write`·`edit`·`convert_files`, `manage_automations`·`manage_ltr`의 변경 동작)는 차단 |
| `full` | 무제한 읽기·쓰기, 셸 직접 실행 |

운영체제 강제: macOS `/usr/bin/sandbox-exec`(Seatbelt, `(deny file-write*)` + 스크래치·`/dev` 예외), Linux `bwrap`(`--ro-bind / /` + 스크래치 `--bind`), Windows Win32 Mandatory Integrity Control(Low Integrity `S-1-16-4096`) + `CreateRestrictedToken(DISABLE_MAX_PRIVILEGE | LUA_TOKEN)` + kill-on-close Job Object. 샌드박스가 없는 호스트는 **fail-closed** — 읽기 전용 모드에서 샌드박스 없이 셸을 실행하지 않고 읽기 도구를 쓰라며 설명한다. 전환은 TUI Shift+Tab·`/permissions`, CLI `--permission-mode`, 환경 `AUTORAG_PERMISSION_MODE`, 설정 `"permissionMode"` 순의 우선순위이며 모르는 값은 설정 오류다(조용히 `full`로 떨어지지 않는다). `autorag search`와 브리지 세션(Telegram·Discord·WhatsApp)도 기본 `readonly`다. `send_message`는 디스크 쓰기는 아니지만 되돌릴 수 없으므로 모드와 무관하게 매번 사용자 승인을 받는다. MCP Lite(`autorag-mcp`)는 검색·보고·refresh·evidence만 노출하고 파일을 지우고 옮기고 편집하는 도구가 없으며 에이전트 루프를 돌리지 않는다.

### K. 귀납적 편향(Inductive Bias)과 설계 철학

- **제자리 연합, 마이그레이션 없음.** CLI가 소유한 저장소를 연합하고 결과에 출처 고유의 정체성(`/kakao/<instance>/chunks/<chunk>`)을 붙이며 비밀은 그 도구에 남긴다. 중앙 ETL·Postgres/Redis가 없다.
- **로컬 기본, $0.** EmbeddingGemma 2 + SPLADE + 리랭크 없음(opt-in)이 기본. 원격 리랭크·원격 임베더는 명시적 신뢰 설정이고 제공자 사이에 조용히 폴백하지 않는다.
- **측정·검증 우선의 문장 훈련.** WASM XGBoost는 Python `xgboost` 결과와의 패리티 픽스처(`scripts/ltr/make-train-parity-fixture.py`, `test/ltr/wasm-trainer.test.ts`)로 고정한다. 홀드아웃 게이트는 점 추정이 아니라 95% 부트스트랩 구간으로 판정한다.
- **opt-in 서빙, 권고로서의 기억.** LTR·Query-LoRA 서빙은 기본 꺼짐. 검색 기억은 순서를 바꾸지 않고, 에이전트가 묻지 않고 LTR을 켜거나 모델을 바꾸거나 학습하지 말라고 시스템 프롬프트가 지시한다. 자동 재학습은 시도 자체를 `state.json`에 기록해 탈락·실패를 다음 검색에서 반복하지 않는다.
- **fail-open 검색, fail-closed 권한.** 리랭커·메서드·Jev 판정이 실패해도 검색 결과와 진단(`rerank-failed`·`retrieval-method-failed`·`unsearched` 원문 오류)을 남기고 답을 만든다. 반면 권한 샌드박스가 없으면 읽기 전용 모드에서 실행하지 않는다. 결정 모델이 없으면 세션을 시작하지 않는다.
- **최신·중복 인식.** dupey가 버전·근사 중복 가족을 묶어 최신 개정을 앞세운다. 시점 일관 피처(`origin_prior_win_rate`는 더 이른 완료 실행만으로 계산)처럼 누출을 막는 규율이 로그 피처에도 있다.
- **정직한 한계 문서화.** LTR 문서는 "라벨이 한 모델의 인용과 한 심사자의 판단에서 나와 두 모델의 편향을 물려받는다", "서빙 모델은 기준 리랭크 직후 피처만 쓸 수 있다", "홀드아웃 판정은 더 나은 답의 증명이 아니라 그 경향에 대한 증거"라고 적는다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2026-12-29 11:52~12:05 KST)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 6,240 / 583 / 34 | 생성 / 최근 push | 2024-01-10 / 2026-12-29 (약 1,084일) |
| Open issues | 118 | 커밋 / 기여자 | 1,702 / 55 |
| 최신 릴리스 | v2.20.1 (12-28) | 4일간 릴리스 | v2.19.0~2.20.1 (5개) |
| 저장소 크기 | 116,856 KB | 파일 | 2,161 |
| src | 544파일 **117,994줄** | 테스트 파일 / 호출 | 526 / 약 5,480 |
| legacy Python | 318파일 | 문서 | 70 md |
| 스킬 | 4 | 라이선스 | Apache-2.0 |

### B. HippoCamp 엔드투엔드 — 같은 LLM(`qwen4-35b`), AutoRAG 로컬 인덱싱 $0

**42.4 GB**의 실제 로컬 파일(`.pdf`, `.docx`, `.pptx`, `.xlsx`, `.mp3`, `.mp4`)로 평가한 표다(문서 `benchmarks.md` 3절).

| 시스템 | 중앙 지연(P50) | 꼬리 지연(P90) | 총비용 | 정확도 |
| :--- | ---: | ---: | ---: | ---: |
| **AutoRAG** | **18.8 s** | **71 s** | **$1.36** | **82.6%** |
| Claude Code | 67.2 s | 7.4 m | $3.04 | 80.6% |
| PageIndex | 18.5 s | 51.7 s | $5.91 | 52.7% |
| RAG-Anything | 15.7 s | 25.9 s | $0.60 | 46.0% |

읽는 법: README의 "**3.6× faster and 2.2× cheaper**"는 **Claude Code 대비**다. 중앙 지연만 보면 PageIndex(18.5 s)가 AutoRAG(18.8 s)보다 0.3초 빠르고, RAG-Anything($0.60)은 더 싸지만 정확도가 46.0%로 떨어진다. 꼬리 지연(P90)과 정확도에서 AutoRAG가 앞선다(71 s vs Claude Code 7.4 m, 정확도 82.6% vs 80.6%).

### C. Learning-to-Rank(자체 보고) — 3개 실제 파일 RAG 벤치마크

문서 서문은 "**3,835** live AutoRAG agent queries: **2,835** training-log runs + **1,467** held-out paired A/B test queries"라고 적는다(두 구성요소의 합은 4,302로 3,835와 맞지 않는다 — 문서 내 산술 불일치로 그대로 기록한다). 모든 평가 질의는 새로 만든 기억 디렉터리에서 돌고(교차 질의 누출 0), 5시드 WASM XGBoost 앙상블을 학습 분할과 겹치지 않는 `ranking.db`로만 학습하고, 짝지은 부트스트랩 5,000회로 유의성을 본다.

**Salesforce HERB**(8개 미지 기업 제품, `n=418` 홀드아웃 질의, 실제 파일 1,361개, 학습 22개 제품 1,096 질의 → 테스트 8개 제품 418 질의, 제품·정답 파일 겹침 0, WASM 학습 **5.92초**)

| 스택 | 지표 | LTR 꺼짐 | LTR 켜짐 | 델타 | 상대 | p |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| 격리(MinSync+Rerank) | 내용 합성 정확도(Likert 0–100, n=66) | 22.98 | **30.36** | +7.38 | **+32.11%** | **0.0272** |
| | HERB 공식 거시 평균(n=418) | 37.63 | **40.92** | +3.29 | +8.74% | 0.1536 |
| | 같은 풀 청크 nDCG@10 | 0.4640 | **0.4779** | +0.0139 | +3.00% | **0.0048** |
| | 거짓 기권(cited=0) | 66/211 | **57/211** | −9 | −13.64% | — |
| 전체 로컬 스택 | E2E 청크 nDCG@10 | 0.4618 | **0.4800** | +0.0182 | +3.94% | **0.0016** |
| | E2E 청크 Recall@10 | 0.4332 | **0.4542** | +0.0210 | +4.85% | **0.0172** |
| | 인용/지원 nDCG@10 | 0.6200 | **0.6517** | +0.0317 | **+5.11%** | **<0.0001** |
| | 내용 합성 정확도(n=66) | 24.71 | **30.17** | +5.45 | +22.06% | 0.1360 |
| | 인용 F1 | 0.338 | **0.368** | +0.029 | +8.6% | 0.08–0.10 |

**MultiHop-RAG**(뉴스 파일 609개, `n=300` 홀드아웃, 학습 1,000 질의 중 867 유효, 홀드아웃 게이트 통과: MRR 0.912→0.938, +2.63pp)

| 지표 | LTR 꺼짐 | LTR 켜짐 | 델타 | 상대 |
| :--- | ---: | ---: | ---: | ---: |
| 시간 질의 정확도(n=69) | 55.07% | **62.32%** | +7.25 pp | **+13.16%** |
| 전체 답 정확도(n=300) | 74.67% | **76.67%** | +2.00 pp | +2.68% |
| 비어 있지 않은 답 정확도(n=265) | 72.08% | **74.34%** | +2.26 pp | +3.14% |
| 인용 F1 | 76.83% | **78.47%** | +1.64 pp | +2.13% |
| 청크 nDCG@10 | 77.97 | **78.40** | +0.43 pp | +0.56% |

**ViDoRe V3**(영문 원시 PDF 5개 도메인, PDF 101개·12,969쪽, `n=749` 홀드아웃, 50/50 층화: 학습 739 기록·714 유효): 기존 리랭커가 이미 내부 MRR 0.9526으로 포화된 상태여서 **홀드아웃 게이트(`holdoutPasses`)가 잡음 모델을 거절**했고, 5도메인 통합 학습은 Recall@10 67.47→67.92, 인용 쪽 F1 40.20→41.00, 답 정확도 65.82%→66.62%(HR 도메인 61.88%→66.88%)를 올렸다.

### D. 제로 재임베딩 Query-LoRA(자체 보고) — 문서 재임베딩 0초의 dense nDCG@10

| 벤치마크 | 코퍼스 | 동결 dense | 제로 재임베딩 적응 | 절대 이득 | 상대 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| HERB 3B(`bge-small`, 3시드) | 38.5k 문서 | 0.1541 | **0.3885** | +23.44 pp | **2.52× (+152%)** |
| MultiHop-RAG(`bge-small`, 3시드) | 609 문서 | 0.6292 | **0.8720** | +24.28 pp | +38.6% |
| HERB 3A(미지 제품, 3시드) | 38.5k 문서 | 0.1314 | **0.2657** | +13.43 pp | 2.02× (+102%) |
| LegalBench-RAG(`EG2`, 맞춤 LoRA) | 18.3k 문서 | 0.4328 | **0.6162** | +18.34 pp | +42.4% |
| HippoCamp(`bge-small`, 3시드) | 1.5k 청크 | 0.5598 | **0.6352** (Dual 0.6883) | +7.54 pp | +13.5% |

4개 통합 스위트(MultiHop·HippoCamp·HERB 3A·HERB 3B) 평균에서 제로 재임베딩 적응(순수 dense 0.5404, dual 0.5641)이 전체 코퍼스 재임베딩 12층 `Sym-LoRA`(0.5147)를 순수 모드에서 3/4, dual 모드에서 4/4 스위트로 앞서며 문서 재임베딩은 0이다. 또 표준 질의 공간 하드 네거티브 마이닝(`nv_margin`)이 도메인 이동에서 무너지는 문제를, 동결 인덱스 클러스터를 재사용하는 이중 공간 마이닝(`plain_kmeans`·`mix_4qhard_4kmeans`)이 332K 파라미터 Query-LoRA에서 `nv_margin` 대비 **+9.71 pp**(0.3972→0.4943 nDCG@10, HERB 3A, 5시드)로 앞선다고 적는다.

### E. 비교 — "로컬·개인 코퍼스 RAG" 범주에서의 위치

| 도구 | 정체 | 배치·마이그레이션 | 검색 채널 | 자기 적응 학습 | 인용·증거 추적 | 로컬 $0 기본 | 라이선스 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **AutoRAG** | Pi 기반 사서 에이전트 + MCP·CLI·TUI | **제자리, Docker 없음** | SPLADE + dense + 리랭크(opt-in) + 데이터소스 연합 | **LTR(WASM XGBoost) + Query-LoRA** | EvidenceLedger·측정 위치·Jev 판정 | 예(EmbeddingGemma 2) | Apache-2.0 |
| `HKUDS/LightRAG`(아카이브) | 2단계 계층 그래프 RAG | 인덱스 구축(파이썬) | 그래프+벡터 이중 수준 | — | 그래프 근거 | 아님(LLM API) | MIT |
| `microsoft/graphrag`(아카이브) | Leiden 커뮤니티 그래프 RAG | 파이프라인 구축 | 커뮤니티·엔티티 그래프 | — | 커뮤니티 요약 | 아님 | MIT |
| Claude Code·OpenCode | 코딩 에이전트 | 없음 | `ls`·`grep`·읽기 | — | 파일 읽기 | 에이전트 구독 | 사유 |
| PageIndex | 트리 추론 검색 | — | 추론 기반 트리 탐색 | — | — | — | — |
| RAG-Anything | 멀티모달 RAG | — | — | — | — | — | — |
| RAGFlow·AnythingLLM | 중앙 RAG 플랫폼 | **볼트 마이그레이션** | 하이브리드(정적 임베딩) | — | — | 아님/부분 | 오픈소스 |

차별점은 **제자리 연합 + 로컬 $0 하이브리드 + 온디바이스 소형 모델 적응 + 측정된 증거 원장**의 조합이다. 그래프 RAG(LightRAG·GraphRAG)가 지식 그래프 위의 다단계 검색에 강하지만 문서를 인덱스로 옮겨야 하는 것과 달리, AutoRAG는 파일·메일·채팅을 옮기지 않고 연합하며, 학습 신호는 자기가 남긴 검색 로그다. 코딩 에이전트(Claude Code)와 비교하면 README의 HippoCamp 결과(정확도 82.6% vs 80.6%, 중앙 지연 18.8 s vs 67.2 s, 비용 $1.36 vs $3.04)가 근거지만 자체 측정이다.

### F. 정량적으로 측정되는 것과 아닌 것

- **저장소에서 직접 센 것**: 파일·줄·테스트·문서·스킬·릴리스 수, 의존성 핀, 상수(`MAX_CORROBORATION_BONUS 0.3`, `SAME_SOURCE_CORROBORATION_BONUS 0.15`, `NON_LOCAL_ROUTE_PROBABILITY_THRESHOLD 0.75`, `DECOMPOSE_PROBABILITY_THRESHOLD 0.5`, `EVIDENCE_SUPPORT_THRESHOLD 0.7`, `MIN_TRAINING_RUNS 300`, `OVERFETCH_ABSOLUTE_CAP 300`, `DEFAULT_RESULT_CHARS 60,000`, `DEFAULT_MIN_READ_CHARS 2,000`). 문서와 소스의 문턱을 대조했다.
- **저장소가 보고한 수치(자체 보고)**: HippoCamp·HERB·MultiHop-RAG·ViDoRe V3·Query-LoRA 표와 p값, WASM 학습 5.92초. 이 작업에서 벤치마크를 재실행하지 않았으므로 독립 검증은 아니다. 원시 증거는 저장소 밖 `ht-mem` 문서(`TRACK19_UNIFIED_V5_BENCHMARK.md` 등)를 링크한다.
- **문서 내 불일치 2건**: ① LTR 평가 서문의 3,835와 구성요소 합 2,835+1,467=4,302, ② README의 "3.6× faster and 2.2× cheaper than Claude Code"를 전체 표의 절대 수치와 같이 읽으면 PageIndex(18.5 s)·RAG-Anything($0.60)과의 관계를 오해한다(표는 정확하다).
- **측정하지 않은 것**: 같은 하드웨어 요구(RAM 8 GB)에서의 메모리 실측, 인덱싱 시간·디스크 사용량의 벤치마크, 메신저·메일 커넥터별 처리량, 보안 테스트 결과. 테스트 526파일·약 5,480개 호출은 저장소 내부 회귀 검사다.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 자원·의존성·프라이버시

- **로컬 자원을 먹는다.** 최소 RAM 8 GB, Node 24/Bun 1.2. 온디바이스 임베딩(EmbeddingGemma 2)과 MinSync 인덱스, 파싱 미러·LanceDB·SQLite가 디스크를 쓴다. Query-LoRA 학습은 Rust 바이너리(`cargo install ht-mem-cli --features accelerate,metal`)와 `ht_mem`·`lancedb` Python 환경이 추가로 필요하고 GPU·저장공간을 먹을 수 있다. LTR은 프로세스 안에서 돌지만 300개 이상의 유효 실행 로그가 쌓여야 첫 학습이 가능하다.
- **Jev는 선택이 아니다.** 라우팅·분해·후속 확인·인용 관련성·증거 판정이 모두 Jev에게 묻기 때문에 **결정 모델이 없으면 아무것도 시작되지 않는다**(`decision-model-unavailable`, CLI 종료 3). 기본 백엔드(로그인 시 Dazzi Models, 아니면 OpenRouter)로 **질문 문구와 인용 발췌·제목이 외부로 나간다**. "Jev를 끄면 전부 로컬"이지만, 그 끄기는 지원되지 않는다(`jev: false`는 설정 오류). sLLM 폴백은 채팅 모델의 확률이라 보정된 결정 헤드가 아니며 덜 신뢰할 수 있다.
- **기억의 경계는 설정에 묶인다.** 현재 실행이 구성하지 않은 데이터소스의 증거는 표시되지 않지만, 기억 파일은 워크스페이스·설정을 공유한다. 원격 세션은 기억을 읽으면 안 될 때 빈 기억으로 답해야 한다(운영 규율). 판정·임베딩을 위해 질문과 발췌가 외부로 나가므로, 전부 로컬이 필요하면 Jev를 쓸 수 없는 구조적 긴장이 있다.
- **데이터소스 연결은 계정·권한의 문이다.** Slack·Discord·Teams·Telegram·WhatsApp·KakaoTalk(macOS)·iMessage(macOS)·Gmail/IMAP·클라우드 드라이브·Notion·GitHub 등은 각 계정 인증과 범위 설정이 필요하다. KakaoTalk·iMessage·Apple Notes는 **macOS 전용**이다. 메신저 브리지(Telegram·Discord·WhatsApp)로 들어오는 원격 질의는 기본 읽기 전용이지만, 아무나 쓰는 채널이면 데이터를 노출할 수 있다.

### B. 학습·검증의 구조적 한계

- **라벨은 한 모델의 인용과 한 심사자의 판단에서 나온다.** 두 모델의 편향을 물려받으며, `judgments`로 Jev가 판정하지 않은 실행을 걸러내야 한다. 로컬 파일을 `bash`로 직접 연 것은 후보가 아니다(채널 점수가 없다).
- **서빙 모델의 피처는 좁다.** 기준 리랭크 직후 존재하는 피처만 쓰므로 도구 호출 결과·병합 계수·기억 사전은 못 쓴다(전체 내보내기는 오프라인 연구용으로 유지). 서빙은 리랭커가 남긴 후보의 순서만 바꾸고, 리랭커가 자른 후보를 승격하지 못한다.
- **"더 나은 답"의 증명이 아니다.** 문서 스스로 "라벨이 모델 자신의 인용이라 그 라벨로 학습한 모델은 답변 모델이 하던 인용을 배운다. 홀드아웃 판정을 그 경향에 대한 증거로 다루라"고 적는다. HERB 공식 거시 평균(p=0.1536)과 내용 합성 정확도(n=66, p=0.1360)는 유의하지 않았고, 유의한 것은 청크 nDCG·Recall·인용/지원 nDCG·거짓 기권이다. 평가 서문의 3,835 vs 4,302 불일치는 재현 시 어느 수를 기준으로 삼을지 확인해야 함을 보여 준다.
- **ViDoRe V3처럼 포화되면 게이트가 거절한다.** 이는 올바른 동작이지만, LTR이 개선할 여지가 없으면 켜져도 바뀌지 않는다. 거짓 기권·인용 F1 개선은 p값이 0.08–0.10 수준으로 약하다.
- **Query-LoRA는 수동 opt-in이고 검증 게이트가 보수적이다.** 개선 이득이 0.002 nDCG@10을 못 넘으면 롤백한다. 스코프가 걸린 질의나 0건 반환이면 MinSync로 폴백하므로, 모든 검색이 적응되는 것은 아니다.
- **메시지·인사이트의 규모 상한.** 기억은 50개 최근 기록·25개 유사 질문·5개 인사이트만 프롬프트에 넣는다. 100개 판정마다 인사이트 요약은 한 번 시도하고 실패하면 재시도하지 않으며, 인사이트 클러스터는 최소 5기록·2실행을 요구한다.

### C. 권한·보안·거버넌스

- **`readonly`가 기본이지만 `full`은 무제한이다.** Shift+Tab 한 번으로 전체 쓰기 모드로 바뀌고, 설정·환경변수·CLI 플래그로도 켜진다. 원격·브리지 세션도 `--permission-mode full`·`AUTORAG_PERMISSION_MODE=full`로 열 수 있다. `organize` 분기는 파일·폴더 작업을 하므로 `full`에서 에이전트가 파일을 옮기고 지울 수 있다 — README의 스킬 안내가 "Never move, rename, edit, or delete my documents"를 요구하는 이유다.
- **OS 샌드박스의 한계.** macOS Seatbelt·Linux bwrap·Windows Low Integrity는 커널 경계에서 쓰기를 막지만, 샌드박스가 없는 호스트에서는 읽기 전용 모드가 아예 셸을 실행하지 않는다(fail-closed — 기능 손실). 활성 설정 파일 경로는 쓰기 가능하게 남겨 자기 설정 편집을 허용한다. `send_message`는 매번 승인을 받는다.
- **결정 모델 의존은 공격면이기도 하다.** 질문·발췌가 Jev 백엔드로 나가고, Jev·sLLM이 모든 판단을 내리므로 결정 모델의 프롬프트 주입·오작동이 라우팅·증거 판정을 흔들 수 있다. `jev-use`가 요청 선별·응답 검증·에스컬레이션을 소유하지만 한계는 남는다.
- **자주 바뀐다.** 4일에 5개 릴리스(2.19.0→2.20.1), 최신 커밋이 12-29 오전. 버전 2.20.1의 `package.json` 의존성에 정확 핀(`@bubblyworld/xgboost-ts` 1.0.0 등)이 많아 XGBoost 패키지 업그레이드가 학습 패리티 테스트에 걸린다 — 안전하지만 생태계 변화에 느리게 반응한다. 열린 이슈 **118개**.
- **저장소 이름과 두 코드베이스.** `AutoRAG`라는 이름은 `legacy/`의 Python RAG AutoML과 v2 TypeScript 사서 에이전트가 공유한다. 문서는 "2.0 lives at repository root, old tool is `legacy/`"라고 구분하지만, 외부 글·패키지(`pip install AutoRAG` vs `@autorag/librarian`)가 섞이기 쉽다. 저장소 크기 116 MB의 대부분이 legacy·테스트·자산일 가능성이 크다.
- **상용 제품과의 경계.** 데스크톱 앱 Dazzi는 별도 상용 제품(dazziapp.com)이고, README는 "Apache-2.0 엔진 위에 만들어진 공식 macOS·Windows 파일 매니저"라고 소개한다. 오픈소스 엔진과 상용 앱의 기능 차이를 구분해 읽어야 한다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

- **런타임**: Node.js `>=24.0.0` 또는 Bun `>=1.2`, RAM 8 GB 이상, macOS·Linux·Windows(`darwin`·`linux`·`win32`), **Docker 없음**.
- **로컬 기본 구성**: MinSync + EmbeddingGemma 2 + SPLADE(dense·sparse 하이브리드), kordoc(HWP/HWPX·PDF·DOCX), PDF.js, SheetJS, tesseract.js. 리랭커·원격 임베더·원격 LLM은 opt-in.
- **모델·결정 모델**: Pi의 `/login`과 `/model`로 제공자 인증, Ollama·llama.cpp 또는 API 키. 결정 모델 Jev는 `OPENROUTER_API_KEY`·`OPENAI_API_KEY`·`TYPESAFE_API_KEY`·`AI_GATEWAY_API_KEY`·`CLOUDFLARE_API_KEY`·`OPENCODE_API_KEY`·`BIVIA_API_KEY`/`A8_API_KEY` 또는 Dazzi `/login` 중 하나.
- **상태 위치**: `~/.autorag`(`$AUTORAG_HOME`) — `config.json`, `memory.json`, `memory.json.vectors.db`, `memory.json.ranking.db`, `memory.json.ltr/`, `automations.json`; `<workspace>/.autorag/` — `parsed/`, `minsync/`, `bin/minsync`, `lightfind/`, `datasources/<skill>/<instance>/chunks.json`, `htmem/bundle`.

### B. 설치·실행 커맨드

```bash
# 설치 (Node 24+ 또는 Bun 1.2+)
bun install -g @autorag/librarian    # 또는: npm install -g @autorag/librarian

# 제자리 폴더 설정 — Docker 없음, $0 로컬 임베딩
autorag lite init --search-paths "$HOME/Documents" --workspace "$HOME/.autorag/workspace"

# 바로 사용 가능(TUI / CLI / MCP), 하이브리드 인덱스는 병렬로 빌드
autorag tui
autorag-mcp

# 하이브리드 인덱스 점진 빌드(1단계 BM25 -> 2단계 SPLADE + 로컬 벡터)
autorag refresh --background-upgrade --json
autorag lite retrieve "refund approval policy" --top-k 5 --json
autorag lite retrieve "renewal clause" --top-k 20 --scope /contracts \
  --since 2026-01-01 --until 2026-04-01 --strict
```

```bash
# 에이전트에 Lite MCP 서버 설치·등록(에이전트에 붙여넣는 프롬프트)
# https://raw.githubusercontent.com/Marker-Inc-Korea/AutoRAG/main/skills/autorag-lite-setup/SKILL.md
# 전체 사서 에이전트: skills/autorag-setup/SKILL.md

# 검색·증거
autorag search "…" --permission-mode readonly
autorag evidence <sessionId> [--result N]
autorag lite report <query> [--input FILE]
autorag memory inspect [--json]
```

```bash
# Learning to Rank (opt-in 서빙)
autorag ltr train
autorag ltr status
autorag ltr list
autorag ltr enable && autorag ltr auto-train on --min-new-runs 200
autorag memory export-ltr --output ./ltr --valid-fraction 0.2
# config.json: "ltr": { "enabled": true, "model": "latest", "autoTrain": { "enabled": true, "minNewRuns": 200 } }
```

```bash
# 제로 재임베딩 Query-LoRA (opt-in)
cargo install ht-mem-cli --features accelerate,metal     # ht-mem Rust 바이너리
autorag htmem status
autorag htmem export-train --output ./htmem-data --valid-fraction 0.2 --min-label 2
autorag htmem train --enable                              # 검증 게이트 통과 시에만 서빙, 실패 시 cold 롤백
autorag htmem search "refund approval clause" --top-k 10
autorag htmem disable
# config.json: "htmem": { "enabled": true, "bundlePath": "...", "binaryPath": "...", "pythonPath": "...", "device": "auto", "topK": 10 }
```

```bash
# 개발·검증
npm test                      # vitest 526개 테스트 파일
npm run typecheck
npm run lint                  # biome check
bun run supply-chain          # SBOM 게이트
```

### C. 권한·표면 요약

| 표면 | 명령/도구 | 비고 |
| :--- | :--- | :--- |
| TUI | `autorag tui` | Shift+Tab으로 `readonly`↔`full`, `/permissions`, `/login`·`/model`·`/resume`·`/compact` |
| CLI 검색 | `autorag search "…" [--json]` | 기본 `readonly`; 종료 코드 3 = 결정 모델 불가 |
| MCP Lite | `autorag-mcp` / `librarian` | `autorag.search`·`autorag.search_datasource_<id>`·`autorag.report`·`autorag.evidence`·refresh; 파괴 도구 없음; 에이전트 루프 없음 |
| CLI·Lite | `autorag lite …` | 모델 없는 검색(`--top-k`·`--scope`·`--since/--until`·`--refresh`·`--strict`) |
| 브리지 | `--telegram`·`--discord`·`--whatsapp` | 기본 `readonly`; `send_message`는 매번 승인 |
| SDK | `AutoRAGAgent`, `RetrievalEngine` | 커스텀 `RetrievalMethod`·`Reranker` 주입 |

### D. 연구·실무 활용 포인트

- **자기 지도 검색 신호의 재사용.** `ranking.db`의 등급 라벨(0–3)·채널 관측·노출 위치는 "내 검색 로그로 랭커를 학습한다"는 표준 설정을 그대로 구현한다. `autorag memory export-ltr`로 내보내 LightGBM·XGBoost 오프라인 연구에 쓸 수 있고, 서빙은 별도 opt-in이다. 이 로그 설계(노출은 피처가 아니라 위치로, 채널은 범주형+정규화 점수로, 누출 없는 시점 일관 사전)는 다른 개인화 검색 연구에도 이식할 수 있다.
- **온디바이스 소형 모델 적응의 비교 대상.** 문서 벡터를 얼린 채 질의 인코더만 LoRA(상위 9층, 332K 파라미터)로 적응하는 설정은 "재임베딩 없는 분포 적응"의 실용적 기준선이고, 검증 게이트 롤백(0.002)과 이중 공간 네거티브 마이닝(+9.71 pp)은 그대로 연구 질문이 된다.
- **측정된 증거 위치와 인용 원장.** `EvidenceLedger`의 `[eN]`→`[n]` 재작성, 청크 다이제스트 키, 재발급 없는 id, 측정된 줄·쪽·섹션(`locateChunk`)은 LLM 검색 에이전트의 인용 환각을 하네스 수준에서 줄이는 설계로 참고할 만하다. HWP/HWPX·표 행 분할·쪽 경계 불확실 처리 같은 한국어 문서 특수성도 구체적이다.
- **권한 경계의 구현 사례.** "결정 모델 판정이 아니라 OS 커널 샌드박스로 읽기 전용을 강제하고, 샌드박스가 없으면 실행하지 않는다(fail-closed)"는 에이전트 파일 도구 설계의 참고 사례다. 원격·브리지 세션 기본 `readonly`와 `send_message` 승인 규칙도 함께 본다.
- **재현 시 주의.** HippoCamp·HERB·MultiHop·ViDoRe·Query-LoRA 수치는 저장소가 보고한 값이고 평가 서문의 3,835 vs 4,302 불일치가 있다. Jev·임베딩 백엔드·모델(`qwen4-35b`)·플랫폼(macOS/Windows/Linux)을 고정해 재실행해야 비교가 성립하며, `readonly` 기본값과 `full`의 파일 쓰기 범위를 먼저 확인한다.
