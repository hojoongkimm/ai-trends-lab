# 🔎 qmd (tobi/qmd): 마크다운 노트·회의록·문서를 전부 로컬에서 찾는 하이브리드 검색 엔진 — BM25 FTS5 + sqlite-vec + GGUF LLM 리랭크, RRF 융합과 위치 인식 블렌딩, 컨텍스트 트리, MCP 서버·Claude Code 플러그인

- **Repository**: [tobi/qmd](https://github.com/tobi/qmd) · npm [`@tobilu/qmd`](https://www.npmjs.com/package/@tobilu/qmd) · 질의 문법 [docs/SYNTAX.md](https://github.com/tobi/qmd/blob/main/docs/SYNTAX.md) · 컬렉션 프로세서 [docs/PROCESSORS.md](https://github.com/tobi/qmd/blob/main/docs/PROCESSORS.md) · 변경 이력 [CHANGELOG.md](https://github.com/tobi/qmd/blob/main/CHANGELOG.md) · 설정 템플릿 [example-index.yml](https://github.com/tobi/qmd/blob/main/example-index.yml) · 에이전트 스킬 [skills/qmd/SKILL.md](https://github.com/tobi/qmd/blob/main/skills/qmd/SKILL.md) · 플러그인 매니페스트 [.claude-plugin/marketplace.json](https://github.com/tobi/qmd/blob/main/.claude-plugin/marketplace.json) · 확장 모델 파인튜닝 [finetune/README.md](https://github.com/tobi/qmd/blob/main/finetune/README.md)
- **Stars**: ⭐ 32,410 (forks 2,055, watchers 108, open issues 344, created **2025-12-08 14:22 UTC**, last push **2026-12-19 03:07 UTC**, 기본 브랜치 `main`, 누적 커밋 **820개**, 기여자 **102명**(익명 포함), 최신 정식 릴리스 **`v2.9.0`**("2.9.0", 2026-11-18 03:48 UTC), 직전 `v2.8.3`(08-16)·`v2.5.3`(05-29)·`v2.5.2`(05-22)·`v2.5.1`(05-20)·`v2.1.0`(04-05), GitHub 언어 **TypeScript**, **MIT**(`LICENSE`, 1,072 B), 저장소 크기 9,698 KB, topics 없음, 홈페이지 없음, 최신 커밋 `efce8a2`("Merge pull request #1050 from igrigorik/fix/origin-guard-opaque-origins", 2026-12-19 03:07 UTC = 12-19 12:07 KST), npm 패키지 버전 `2.9.0`, `engines.node >=22.0.0`; 2026-12-30 11:10–11:25 KST `gh api`·얕은 클론 실측. 같은 날 07:53 KST 조사 값은 32,402 별(포크 2,055)이었고, TypeScript daily **+48**이었다.
- **Category**: `Skills` / Agent Tool Ecosystem · Local-First Hybrid Search Engine · MCP Server · Claude Code Plugin · SQLite FTS5 + sqlite-vec + GGUF Reranker
- **Project**: "**QMD - Query Markup Documents** — An on-device search engine for everything you need to remember. Index your markdown notes, meeting transcripts, documentation, and knowledge bases. Search with keywords or natural language. Ideal for your agentic flows." 작성자는 Tobi Lütke(`@tobi`), 라이선스 MIT. README 첫 줄이 기능을 요약한다: "QMD combines BM25 full-text search, vector semantic search, and LLM re-ranking—all running locally via node-llama-cpp with GGUF models." 검색 표면은 CLI(`qmd search`·`vsearch`·`query`), TypeScript SDK(`createStore`), **MCP 서버**(stdio·HTTP, 도구 5개), 그리고 **Claude Code 플러그인**·에이전트 스킬(`skills/qmd`)이다.
- **License / Runtime**: **MIT**. Node `>=22`, Bun `>=1.0.0`, macOS는 SQLite 확장 지원을 위해 Homebrew `sqlite` 필요. 핵심 의존성: `better-sqlite3` 13.2.0, `sqlite-vec` 0.1.9(플랫폼별 선택 의존성 darwin-arm64/x64·linux-arm64/x64·windows-x64), `node-llama-cpp` 3.22.3, `@modelcontextprotocol/server` 2.4.0, `fast-glob`·`picomatch`·`yaml`·`zod`. 코드 청킹용 선택 의존성 `tree-sitter-typescript`·`tree-sitter-go`·`tree-sitter-python`·`tree-sitter-rust`·`web-tree-sitter`. 기본 GGUF 모델 3개(첫 사용 시 HuggingFace에서 자동 다운로드, `~/.cache/qmd/models/` 캐시): 임베딩 `embeddinggemma-300M-Q8_0`(약 300 MB), 리랭커 `qwen3-reranker-0.6b-q8_0`(약 640 MB), 질의 확장 `qmd-query-expansion-1.7B-q4_k_m`(약 1.1 GB, Qwen3-1.7B 파인튜닝). 인덱스는 `~/.cache/qmd/index.sqlite`, 설정은 `~/.config/qmd/index.yml`.
- **Key Themes**: 3모드 검색(`search` BM25 전용·`vsearch` 벡터 전용·`query` 하이브리드+리랭크), 타입 지정 하위 질의(`lex`→FTS, `vec`/`hyde`→벡터), GBNF 문법 제약 질의 확장(`/no_think Expand this search query: ...`), **BM25 강신호 우회**(점수 0.85 이상·격차 0.15 이상이면 LLM 확장 생략), **RRF(k=60·원 질의 리스트 가중 2배·상위 순위 보너스 +0.05/+0.02)**, 후보 40개 절단, **위치 인식 블렌딩**(RRF 순위 1–3: 0.75, 4–10: 0.60, 11+: 0.40), 청크 900토큰·15% 겹침, 문맥 점수 감쇠 컷(헤딩 100→H6 50·코드 펜스 80·수평선 60·빈 줄 20·리스트 5·개행 1, 200토큰 창, 감쇠 0.7), tree-sitter AST 청킹(클래스 100·함수 90·별칭 80·import 60), **컨텍스트 트리**(`qmd://` 가상 경로·최장 접두 일치), `qmd.metadata` frontmatter와 재귀 필터 AST, 메타데이터 탐색(`--filter`·`--match`), CJK FTS 문자 분리 정규화, 원격 임베딩·TypeSafe 원격 리랭크, 프로젝트 로컬 `.qmd` 설정 **신뢰 게이트**, 컬렉션 프로세서, 학습 랭킹·질의 확장 파인튜닝, TLA+ 명세

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

README는 qmd를 "An on-device search engine for everything you need to remember"로 규정한다. 목표는 **내 디스크에 있는 마크다운 묶음(노트·회의록·위키·문서)을 클라우드로 보내지 않고**, 사람은 자연어로, 에이전트는 도구 호출로 찾게 하는 것이다. 이를 위해 겨냥하는 병목은 다음 여덟이다.

1. **키워드만으로는 못 찾고, 벡터만으로는 놓친다.** 정확한 식별자·코드·제목은 BM25가 강하고, 바꿔 말한 질문은 벡터가 강하다. README는 두 검색을 한 파이프라인에 넣고 리랭크로 마무리한다.
2. **질의 확장이 정확 일치를 희석한다.** 원 질의와 확장 질의를 단순 RRF로 합치면, 확장 질의가 빗나갈 때 원 질의 1위 문서가 순위에서 밀릴 수 있다. qmd는 원 질의 리스트에 **가중 2배**, 리스트 내 1위에 **+0.05**, 2–3위에 **+0.02** 보너스를 주고, 상위 후보는 리랭커보다 검색 순위를 더 신뢰하는 **위치 인식 블렌딩**을 쓴다("Pure RRF can dilute exact matches when expanded queries don't match").
3. **기계적 절단이 의미를 자른다.** 900토큰마다 무작위로 자르면 제목·문단·코드 블록이 반토막 난다. qmd는 마크다운 구조에 점수를 매겨 목표 지점 앞 200토큰 창에서 가장 좋은 경계를 고르고, 코드 펜스 안은 자르지 않으며, 코드 파일은 tree-sitter AST 경계를 추가한다.
4. **청크는 자기 맥락을 모른다.** "주간 회의"라는 3줄 메모가 어느 프로젝트의 회의록인지 청크만으로는 알 수 없다. **컨텍스트 트리**(`qmd context add qmd://notes "Personal notes and ideas"`, 경로 접두 최장 일치, 전역 `global_context`)가 결과에 함께 반환되고 랭킹·스니펫 선택에 쓰인다. README는 이것을 "the key feature of QMD"라고 부른다.
5. **에이전트는 사람용 출력으로는 못 쓴다.** `--json`·`--files`·`--min-score`·`--all`·`--explain`, MCP 도구 5개, SDK를 제공해 에이전트가 구조화된 결과·점수 추적·문서 본문 회수를 하게 한다.
6. **작은 모델로도 충분한 로컬 품질.** 질의 확장(Qwen3-1.7B 파인튜닝)·임베딩(EmbeddingGemma 300M)·리랭크(Qwen3-Reranker 0.6B)를 GGUF로 로컬 실행한다. README 첫 줄의 "Tracking current sota approaches while being all local"이 프로젝트의 자세다.
7. **저장소에 실려 오는 설정은 코드다.** `.qmd/index.yml`은 `git clone`과 함께 따라온다. 그 안의 `update` 명령(셸 실행), 프로젝트 밖 경로, 커스텀 모델 URI는 자동으로 쓰지 않고 **신뢰 승인**을 요구한다. MCP HTTP 서버는 `Origin`/`Host` 검사로 DNS 리바인딩을 막는다.
8. **동시성이 곧 신뢰성이다.** 임베딩 배치·색인 갱신·MCP 데몬·LLM 수명 주기가 겹치면 데이터가 깨진다. 저장소는 부분 갱신 잠금·원자적 설정 게시와 함께 **TLA+ 명세**(`test/formal/` 12개 `.tla`, 41개 `.cfg`)로 이 불변식을 검사한다.

| 병목 | 기존 방식이 멈추는 지점 | qmd의 기제 |
| :--- | :--- | :--- |
| 단일 검색 채널 | 키워드(정확·의미 누락) 또는 벡터(식별자 누락) | BM25 FTS5 + sqlite-vec + RRF + LLM 리랭크 + 위치 인식 블렌딩 |
| 확장 질의 희석 | 순수 RRF에서 원 질의 1위 밀림 | 원 질의 리스트 2배 가중, 상위 순위 보너스(+0.05/+0.02), 위치 인식 블렌딩 |
| 확장 비용 | 매 질의마다 LLM 확장 | BM25 강신호(0.85·격차 0.15)면 확장 생략, 확장 결과·리랭크 점수는 SQLite 캐시 |
| 의미 단위 절단 | 고정 길이 분할 | 문맥 점수 감쇠 컷·코드 펜스 보호·AST 경계·서로게이트 페어 보호 |
| 맥락 부재 | 청크만 반환 | 컨텍스트 트리(경로 접두 최장 일치) 결과 부착·랭킹 반영 |
| 필터 불가 | 전체를 훑은 뒤 사후 제거 | `qmd.metadata` + 재귀 필터 AST, FTS SQL 수준 푸시다운, 벡터 2만 청크 이하 정확 스캔 |
| 에이전트 접근 | CLI 출력 파싱 | MCP 도구 5개(stdio·HTTP), Claude Code 플러그인·스킬, SDK, `--explain` 점수 추적 |
| 저장소 설정 신뢰 | 체크인된 설정이 셸 실행·외부 경로 접근 | `.qmd` 게이트 필드 3종 신뢰 승인, 비대화형(에이전트·CI·MCP)에서는 건너뜀 |
| 한국어·CJK 검색 | FTS5 unicode61 토크나이저가 CJK 단어를 못 나눔 | CJK 런(한자·히라가나·가타카나·한글)을 문자 단위로 띄어 FTS 정규화 |

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — src 33파일 28,502줄, 테스트 78파일 1,804 케이스

| 영역 | 규모(실측) | 내용 |
| :--- | ---: | :--- |
| `src/` | 33파일 **28,502줄** TS | `store.ts`(검색·융합·리랭크·임베딩·메타데이터·CJK FTS), `llm.ts`(node-llama-cpp 래퍼·GGUF 풀·질의 확장·리랭크·수명 주기), `db.ts`·`collections.ts`·`metadata*.ts`·`store-migrations.ts`, `cli/qmd.ts`(CLI), `mcp/server.ts`·`mcp/origin-guard.ts`, `bench/score.ts`, `trust.ts`, `remote-embed.ts`, `remote-http.ts`, `jev.ts`, `processors.ts`, `ast.ts`, `vec-layout.ts` |
| `test/` | **78개** `.test.ts` **39,051줄** | `it(`·`test(` 호출 **1,804개**, Vitest 3.2.7 + Bun 테스트 병행(`test:unit`이 둘 다 실행), `test/eval-docs/` 예제 코퍼스 6문서, `test/eval-harness.ts` |
| `test/formal/` | 12개 `.tla`·41개 `.cfg` | TLA+ 명세 — 설정 동기화(`ConfigSync`)·이름 변경 복구(`ConfigRenameRecovery`)·임베딩 정리 경쟁(`EmbedCleanupRace`)·LLM 수명 주기(`LlmLifecycle`)·MCP PID 파일(`McpDaemonPidfile`)·프로세서 재색인(`ProcessorReindex`) 등 |
| `finetune/` | 62파일 | 질의 확장 모델 SFT·평가·GGUF 변환 파이프라인, 데이터 JSONL 11종, 평가 질의 31개(8범주), 실험 `grpo/`·`gepa/`·`lfm2/` |
| `skills/` | `qmd/`·`release/` | `qmd/SKILL.md`(+`references/`) — 에이전트가 qmd를 쓰는 절차, `release/` 유지보수 스킬 |
| `docs/` | 2파일 | `SYNTAX.md`(질의 EBNF 문법), `PROCESSORS.md`(문서 프로세서 계약) |
| `.claude-plugin/` | `marketplace.json` | 플러그인 `qmd` v2.9.0 — 스킬 `./qmd`·`./release`, MCP 서버 `qmd mcp` |
| `.github/workflows/` | 3개 | CI·배포 워크플로 |
| `package.json` | `@tobilu/qmd` 2.9.0 | `bin.qmd`, 엔진 Node `>=22`, MIT |

### B. 세 가지 검색 모드와 하나의 하이브리드 파이프라인

| 명령 | 백엔드 | LLM 필요 | 용도 |
| :--- | :--- | :--- | :--- |
| `qmd search` | BM25(FTS5) 전용 | 없음 | 정확한 단어·제목·이름·코드 기호·희귀 문구 |
| `qmd vsearch` | 벡터(sqlite-vec) 전용 | 임베딩 모델 | 의미가 같은 다른 표현 |
| `qmd query` | FTS + 벡터 + 질의 확장 + 리랭크 | 세 모델 모두 | 최고 품질, 기본 권장(`deep-search` 별칭) |

`qmd query`의 `hybridQuery`(`store.ts`)는 README 다이어그램보다 세밀하다. 코드 주석의 8단계를 그대로 옮기면 다음과 같다.

1. **BM25 프로브** — 원 질의로 FTS 상위 20건을 먼저 조회한다. 1위 점수가 `STRONG_SIGNAL_MIN_SCORE = 0.85` 이상이고 2위와의 격차가 `STRONG_SIGNAL_MIN_GAP = 0.15` 이상이면 **강신호**로 보고 LLM 질의 확장을 건너뛴다. 단, `intent`가 주어지면 우회를 끈다("당연해 보이는 BM25 일치가 호출자가 원한 것이 아닐 수 있다").
2. **질의 확장** — 강신호가 아니면 `expandQuery`가 타입 지정 하위 질의(`lex`·`vec`·`hyde`)를 만든다.
3. **타입 라우팅** — 원 질의는 FTS와 벡터 양쪽에 보내고(원 질의 FTS는 1단계 결과 재사용), `lex` 확장은 FTS만, `vec`·`hyde` 확장은 벡터만 조회한다. FTS는 즉시, 벡터 질의는 한 번의 `embedBatch`로 배치 임베딩 후 조회한다.
4. **RRF 융합** — 리스트별 가중(원 질의 리스트 2.0, 확장 유래 1.0)으로 RRF를 계산하고 상위 `RERANK_CANDIDATE_LIMIT = 40`개를 후보로 남긴다.
5. **청크 선택** — 후보 문서마다 청크를 만들고, 질의어 포함 개수(의도어는 가중 0.5)로 **가장 잘 맞는 청크 하나**를 리랭크 입력으로 고른다("Reranking full bodies is O(tokens) — the critical perf lesson").
6. **청크 리랭크** — Qwen3-Reranker로 후보 청크를 점수화한다. `--no-rerank`면 RRF 점수만으로 반환한다.
7. **위치 인식 블렌딩** — RRF 순위 구간별 가중으로 검색 순위 점수와 리랭크 점수를 섞는다.
8. **파일 단위 중복 제거·`minScore` 필터·`limit` 절단** — 여기서 결과 메타데이터를 붙여 반환한다.

확장 캐시의 실패 처리도 눈에 띈다. 확장 결과가 있는데 그중 실행 가능한 하위 질의가 하나도 결과를 못 냈으면, 캐시된 확장을 무효화해 다음 같은 질의가 같은 빈손 재현을 반복하지 않게 한다.

### C. 점수 변환과 RRF — "원 질의 2배 + 상위 순위 보너스"

백엔드 점수는 서로 스케일이 달라 그대로 더할 수 없다. README 표는 세 백엔드의 변환을 이렇게 적는다: FTS(BM25)는 SQLite FTS5 BM25의 절댓값(0–25 이상), 벡터는 코사인 거리 $d$에 대해 `1/(1+d)`(0–1), 리랭커는 0–10 평가를 `/10`(0–1). 다만 현재 코드의 벡터 결과 점수는 `1 - row.distance`(store.ts 5696행)로 계산된다 — README 표의 `1/(1+d)`와 다른 식이므로 재현 시 어느 쪽을 기준으로 삼았는지 확인해야 한다.

RRF는 리스트 $\ell$에서 문서 $d$의 순위 $r_\ell(d)$(0-기반)에 대해 가중 $w_\ell$로 다음을 합산한다(기본 $k = 60$).

$$
s_{\mathrm{RRF}}(d) = \sum_{\ell} \frac{w_\ell}{k + r_\ell(d) + 1} + b(d)
$$

- 가중 $w_\ell$: 리스트 메타 `queryType === "original"`이면 2.0, 그 밖(`lex`·`vec`·`hyde` 확장)이면 1.0(`getHybridRrfWeights`).
- 보너스 $b(d)$: 어떤 리스트에서든 1위(topRank 0)면 $+0.05$, 2–3위(topRank 1–2)면 $+0.02$. 등장한 리스트 중 최고 순위 하나만 본다.
- 정렬은 $s_{\mathrm{RRF}}$ 내림차순, 상위 40개를 리랭크 후보로 쓴다.

리랭크 점수 $s_{\mathrm{rerank}}(d) \in [0,1]$와 RRF 순위 $r$을 섞는 **위치 인식 블렌딩**은 다음과 같다.

$$
S(d) = w_p(r) \cdot \frac{1}{r} + \left(1 - w_p(r)\right) \cdot s_{\mathrm{rerank}}(d), \qquad w_p(r) = 0.75\text{ if } r \le 3, \quad 0.60\text{ if } 4 \le r \le 10, \quad 0.40\text{ if } r \ge 11
$$

즉 RRF 상위 1–3위는 검색 순위 점수 $1/r$에 75%를 실어 리랭커가 "아니오"라고 해도 잘 지우지 못하고(SKILL.md 표현으로 "preserves exact matches"), 11위 밖은 리랭커에 60%를 실어 재정렬을 허용한다. 리랭커는 질의 앞에 `intent`를 붙여(`intent + "\n\n" + query`) 도메인 맥락으로 채점한다. 점수 구간 해석은 README 표대로 0.8–1.0 매우 관련, 0.5–0.8 보통, 0.2–0.5 어느 정도, 0.0–0.2 낮음이다.

`--explain`은 `explain` 객체에 `ftsScores`·`vectorScores`·`rrf`(rank·weight·baseScore·topRankBonus·totalScore·contributions)·`rerankScore`·`blendedScore`를 담아 "왜 이 점수가 나왔는가"를 JSON으로 노출한다.

### D. 타입 지정 질의 문법과 문법 제약 질의 확장

`docs/SYNTAX.md`가 질의 문법을 EBNF로 고정한다: 단일 행 질의는 확장 질의(`expand:` 접두 가능), 여러 줄 문서는 선택적 `intent:` 헤더와 `lex:`·`vec:`·`hyde:` 행으로 이뤄진다.

| 타입 | 백엔드 | 문법 | 예 |
| :--- | :--- | :--- | :--- |
| `lex` | BM25 | 단어(접두 일치)·`"구문"`·`-단어`·`-"구문"` 배제 | `lex: "machine learning" -"deep learning"` |
| `vec` | 벡터 | 자연어 질문 | `vec: how does the rate limiter handle burst traffic` |
| `hyde` | 벡터 | 가상 답변 문단(50–100단어) | `hyde: The rate limiter uses a sliding window ...` |
| `intent` | (검색 안 함) | 명확화 맥락 | `intent: API throttling and abuse prevention` |

확장은 확장 모델에 `"/no_think Expand this search query: {query}"` 프롬프트를 넣고, **GBNF 문법**으로 출력 형식을 강제한다.

```
root ::= line+
line ::= type ": " content "\n"
type ::= "lex" | "vec" | "hyde"
content ::= [^\n]+
```

생성 설정은 Qwen3 비사고 모드 권장값(온도 0.7, topK 20, topP 0.8, `repeatPenalty` lastTokens 64·presence 0.5, 최대 600토큰, 확장 전용 문맥 크기 기본 2,048)이고, `temp=0` 순탐욕은 무한 반복 때문에 금지한다고 코드가 적는다. 생성된 행은 `type:` 파싱과 "원 질의 단어를 하나라도 포함"하는 에코 필터를 거친 뒤 채택되고, 비면 `hyde: Information about {query}`·원 질의 `lex`·`vec` 폴백을 쓴다. 코드 주석은 **`intent`를 확장 프롬프트에 넣지 않는 이유**를 명시한다 — 자유 서술 intent를 확장 모델이 그대로 하위 질의로 베껴 "아무것과도 안 맞는 퇴화 용어"가 되기 때문이며, intent는 리랭크 질의 접두와 키워드 기반 청크 선택에만 쓴다.

에코 필터의 구현도 정직하게 읽어야 한다. 코드는 `queryLower.replace(/[^a-z0-9\s]/g, " ")`로 질의어를 만들기 때문에, 한글처럼 ASCII 영숫자가 없는 질의에서는 질의어 목록이 비고 필터가 모든 행을 통과시킨다. 즉 확장 필터는 라틴 문자 질의에 맞춰져 있다.

### E. 청킹 — 마크다운 경계 점수와 제곱 거리 감쇠

임베딩 청크는 900토큰에 15% 겹침(135토큰)이 목표이고, 토크나이저 없는 경로에서는 약 4자/토큰 근사로 **3,600자·540자 겹침·800자 창**을 쓴다. `chunkDocumentWithBreakPoints`는 목표 끝 위치(현재 시작 + 3,600자)에서 최대 800자 뒤까지의 경계 후보를 보고, 다음 점수가 가장 높은 곳에서 자른다.

$$
\mathrm{score}(b) = \mathrm{base}(b) \cdot \left(1 - 0.7 \cdot \left(\frac{d(b)}{W}\right)^2\right)
$$

여기서 $d(b)$는 목표 끝과 후보 경계의 거리, $W = 800$자(약 200토큰)다. 감쇠는 제곱이라 창 끝(배수 0.3)에서도 H1(100×0.3 = 30)이 목표 지점의 단순 개행(1×1.0 = 1)을 이긴다. 경계 기본 점수(`BREAK_PATTERNS`)는 다음과 같다.

| 패턴 | 점수 | 패턴 | 점수 |
| :--- | ---: | :--- | ---: |
| `#` H1 | 100 | `---`/`***`/`___` 수평선 | 60 |
| `##` H2 | 90 | 빈 줄(문단 경계) | 20 |
| `###` H3 / 코드 펜스(백틱 3개) | 80 | 리스트 항목(`-`·`*`·`1.`) | 5 |
| `####` H4 | 70 | 개행 | 1 |
| `#####` H5 | 60 | `######` H6 | 50 |

- **코드 펜스 보호** — 백틱 3개로 열고 닫는 구역 안의 경계는 후보에서 제외한다. 닫히지 않은 펜스는 문서 끝까지 보호한다.
- **AST 청킹(선택)** — `--chunk-strategy auto`면 `.ts`·`.tsx`·`.js`·`.jsx`·`.py`·`.go`·`.rs` 파일을 tree-sitter로 파싱해 클래스·인터페이스·구조체·impl·trait(100), 함수·메서드(90), 타입 별칭·enum(80), import·use 선언(60) 경계를 추가하고 정규식 경계와 병합(같은 위치는 높은 점수)한다. 문법이 없으면 조용히 정규식으로 떨어지고, 마크다운은 항상 정규식이다.
- **서로게이트 페어 보호** — UTF-16 코드 단위로 자를 때 이모지 같은 서로게이트 페어 중간을 절대 가르지 않는다(원격 임베딩 JSON 직렬화를 깨뜨리지 않기 위해).
- **문서 제목** — 첫 헤딩(`^\*+\s+(.+)$` 또는 파일명)을 제목으로 저장하고, 임베딩 입력은 `title: {제목} | text: {내용}`, 질의 입력은 `task: search result | query: {질의}`(EmbeddingGemma 형식)로 포맷한다.

### F. 저장소 스키마와 CJK FTS 정규화

인덱스는 SQLite 한 파일이다. README가 나열하는 테이블은 `collections`(경로·마스크), `path_contexts`(가상 경로별 컨텍스트), `documents`(본문·메타데이터·6자 `docid`), `documents_fts`(FTS5), `content_vectors`(청크 해시·순번·위치·900토큰), `vector_collection_ids`(컬렉션 이름별 정수 ID), `vector_rows`(벡터 행↔해시·순번·컬렉션), `vectors_by_collection`(sqlite-vec 인덱스 — 청크×컬렉션당 한 행), `llm_cache`(질의 확장·리랭크 응답 캐시)다.

- **CJK FTS 정규화** — FTS5의 `porter unicode61` 토크나이저는 CJK 텍스트를 단어로 나누지 못한다. `store.ts`는 `\p{Script=Han}\p{Script=Hiragana}\p{Script=Katakana}\p{Script=Hangul}` 런을 찾아 **글자 사이에 공백을 넣어**("한글" → "한 글") 색인·질의를 정규화한다. 마이그레이션은 `fts_cjk_normalized_version` 표지로 한 번만 수행하고, **그림자 테이블에 유계 배치로 재구축한 뒤 원자적으로 교체**한다(중간 크래시에도 FTS가 비지 않음; 테스트 `store-cjk-fts.test.ts`가 OOM·"database is busy" 회귀를 고정한다).
- **임베딩 지문** — 모델 URI, 질의·문서 프롬프트 포맷, 청크 토큰 수(900)·겹침(135)을 합친 SHA-256 앞 6자리를 지문으로 저장해, 모델·청크 설정이 바뀌면 오래된 벡터를 구분한다. 원격 임베딩은 지문 전체를 쓴다.
- **컬렉션 파티션** — 벡터 테이블은 하나지만 `vector_collection_ids`로 컬렉션별 파티션을 만들고(sqlite-vec `vec0` 파티션 키), 같은 내용 해시는 모든 컬렉션에 대해 한 번만 임베딩된다.
- **임베딩 배치** — 기본 1배치 64문서·64 MB·최대 30분(`embed --max-docs-per-batch`·`--max-batch-mb`로 조정), 색인 재진입 상한 파일 크기 10 MB(`REINDEX_MAX_FILE_SIZE`), 벡터 조회 K 상한은 `SQLITE_VEC_MAX_K = 4096`.

### G. 컨텍스트 트리와 메타데이터 필터 AST

**컨텍스트**는 `qmd://컬렉션/경로` 가상 경로에 붙는 설명 문자열이다. `qmd context add qmd://notes "Personal notes and ideas"`처럼 추가하고, 컬렉션 내 디렉터리에서 상대 경로로 추가할 수도 있으며, `/`에 추가하면 `global_context`가 된다. 검색 결과마다 경로에 맞는 **가장 긴 접두** 하나가 선택돼 `Context:` 줄로 반환되고, 리랭크·스니펫 선택에도 반영된다.

**메타데이터**는 문서 frontmatter의 `qmd.metadata` 블록에만 둔다. 값은 문자열·숫자·불리언, 또는 그것들의 **균질한 1차원 배열**만 허용하고(중첩 객체·null·빈 배열·혼합 배열은 거부 — 인덱싱은 되지만 고칠 때까지 필터 검색에서 빠진다), `qmd.metadata`가 없는 문서는 예전 그대로 동작한다.

필터는 CLI·SDK·MCP·HTTP 모두에서 같은 **재귀 JSON AST**(`operator`로 판별)다.

| 노드 | 형태 |
| :--- | :--- |
| 논리 그룹 | `{"operator": "and" / "or", "operands": [...]}` |
| 부정 | `{"operator": "not", "operand": {...}}` |
| 비교 | `{"field", "operator": "eq" / "ne" / "gt" / "gte" / "lt" / "lte", "value"}` |
| 소속 | `{"field", "operator": "in" / "nin" / "all", "value": [...]}` |
| 텍스트 | `{"field", "operator": "contains" / "prefix" / "suffix", "value": "..."}` |
| 타입 | `{"field", "operator": "type", "value": "string" / "number" / "boolean"}` |
| 존재 | `{"field", "operator": "exists", "value": true / false}` |

의미론은 의도적으로 엄격하다: 타입이 다른 값은 어떤 연산자와도 일치하지 않고(`ne`·`nin` 포함), 배열은 집합이라 "어느 원소가 조건을 만족"하면 일치이며 `all`은 필터 값 전부 존재, `ne`/`nin`은 어느 원소도 같지 않음(같은 타입 원소가 최소 1개)을 요구한다. 없는 키는 `ne`/`nin`과 일치하지 않으므로 `exists: false`와 `or`로 묶어야 한다. 암묵적 AND는 없고 `$` 접두 축약도 없다. 문자열·문자열 배열 조건에만 `caseInsensitive: true`(ASCII 접기)가 허용된다. 보장과 한도: 모든 결과는 융합·리랭크 **이전에** 필터를 만족하고, 어휘 검색은 유계 오버페치 창에서 사후 필터, 벡터 검색은 필터 적합 벡터가 **20,000개 이하일 때 정확 스캔**하고 넘으면 오버페치 후 사후 필터한다.

**메타데이터 탐색**은 필터를 쓰기 전에 색인에 무엇이 있는지 보여 준다. `--filter`는 **문서**를 거르는 조건(검색과 같은 AST), `--match`는 **메타데이터 항목** 자체(필드 `key` 또는 `value`)를 거르는 조건이다. 출력은 키별 커버리지(문서 수 — 값 수가 아님)·타입별 분리·상위 값·숫자의 min/median/max와 창(`--key-limit`/`--value-limit`/`--all-keys`/`--all-values`/`--sort`/`--min-count`)을 보여 준다. MCP `metadata` 도구·HTTP `POST /metadata`·SDK `store.listMetadata`가 같은 옵션·결과 모양을 공유한다.

### H. MCP 서버·HTTP 전송·오리진 가드·플러그인

**MCP 도구 5개**가 노출된다.

| 도구 | 핵심 파라미터 | 비고 |
| :--- | :--- | :--- |
| `query` | `searches`(타입 지정 1–10개, 첫 항목 2배), `collections`(배열 전용), `filter`, `intent`, `limit`(기본 10), `minScore`, `candidateLimit`(기본 40), `rerank`(기본 true) | RRF+리랭크 하이브리드 |
| `get` | `file`(경로·`#docid`·`path:from:count`), `fromLine`, `maxLines`, `lineNumbers`(기본 true) | 문서 회수, 못 찾으면 유사 경로 제안 |
| `multi_get` | `pattern`(글로브·쉼표 목록·docid), `maxBytes`(기본 10,240), `maxLines`, `lineNumbers` | 배치 회수 |
| `status` | — | 색인 건강·컬렉션 정보·상위 메타데이터 키 |
| `metadata` | `collections`, `match`, `filter`, `keyLimit`(50)·`keyOffset`, `valueLimit`(10)·`valueOffset`, `sort`, `minCount` | 메타데이터 탐색 |

README는 **알 수 없는 파라미터를 조용히 무시**하고(거부하지 않음), `collections`는 배열만 받으며 단수 `collection`은 무시된다고 경고한다 — 도구 호출 이름을 확인해야 결과가 의도대로 범위 지정된다.

**HTTP 전송**은 `qmd mcp --http`(기본 `localhost:8181`, `--port`·`--host`·`QMD_HOST`)로 공유 장기 서버를 띄운다. `POST /mcp`(MCP Streamable HTTP), `POST /query`(`/search` 별칭), `POST /metadata`, `GET /health` 네 엔드포인트가 있고, 백그라운드 데몬은 `--daemon`으로 PID를 `~/.cache/qmd/mcp.pid`에 쓰며 `qmd mcp stop`으로 멈춘다. 종료는 진행 중 요청에 5초 유예 후 취소하고, 그 뒤에도 작업이 남는 독립 서버는 비정상 종료 코드로 끝난다. 모델은 요청 사이 VRAM에 유지하고, 임베딩·리랭크 컨텍스트는 유휴 5분 뒤 해제했다가 다음 요청에서 약 1초 페널티로 재생성한다.

**오리진·호스트 검증**(`mcp/origin-guard.ts`)은 요청 처리 전에 모든 요청을 검사한다: `Origin` 헤더가 루프백을 가리키지 않으면 `403`, `Host`가 바인딩 주소가 아니면 거부. "이는 당신이 방문하는 웹 페이지가 DNS 리바인딩으로 색인을 읽는 것을 막는다" — 루프백 바인딩만으로는 막을 수 없다. 헤더 없는 요청(curl·MCP 클라이언트·에디터)은 영향받지 않는다. `QMD_ALLOWED_ORIGINS`·`QMD_ALLOWED_HOSTS`로 확장하고, `--host 0.0.0.0`은 호스트 검사를 건너뛰며 경고한다 — **인증이 없으므로** 외부 도달 서버 앞에는 별도 인증을 두라고 README가 적는다.

**Claude Code 플러그인**은 `claude plugin marketplace add tobi/qmd` → `claude plugin install qmd@qmd` 두 줄로 설치되고, 매니페스트가 스킬 `./qmd`·`./release`와 MCP 서버 `qmd mcp`를 함께 등록한다. `skills/qmd/SKILL.md`는 "검색으로 후보 문서 → `qmd get`/`multi-get`으로 원문 회수 → 경로·docid를 인용해 답"하는 루프를 규정하고, 내장 확장 모델보다 에이전트가 직접 `intent:`·`lex:`·`vec:`·`hyde:`를 쓰는 것을 기본으로 권한다.

### I. 신뢰 경계 — 저장소 설정은 기본 불신

프로젝트 로컬 `.qmd/index.yml`은 `git clone`과 함께 오고, 그 안에서 tree로 명령을 실행하면 자동으로 채택된다. qmd는 이 중 프로젝트 **밖으로 나가는 세 필드**(`update` 명령, 프로젝트 밖을 가리키는 `collections.*.path`, 내장 기본값이 아닌 `models.*` URI)를 감지해 게이트한다.

- 터미널에서 `qmd update`/`embed`/`pull`/`query`를 실행하면 게이트 필드 목록을 보여 주고 묻는다. 승인하면 `~/.config/qmd/trusted.json`에 기록된다.
- 물어볼 터미널이 없는 곳 — **에이전트·CI·MCP** — 에서는 게이트 필드를 **건너뛰고** 프로젝트 내부 색인만 계속한다.
- 승인은 그때 본 정확한 집합에만 적용된다. 명령을 고치거나 경로·모델 URI를 바꾸면 다시 묻는다. `qmd trust`·`list`·`revoke`로 검토·목록·철회. CI용 `QMD_TRUST_LOCAL_CONFIG=1`(또는 `QMD_TRUST_UPDATE_HOOKS=1`)이 있다. 사용자 자신의 `~/.config/qmd/*.yml`은 게이트되지 않는다.
- 수집 `update` 명령은 컬렉션의 `path`에서 `bash -c`로 실행되고, 비정상 종료하면 `qmd update` 전체가 중단된다("Let's you `git pull` before reindex").

### J. 원격 모델 경계 — 임베딩과 리랭크를 HTTP로 대신할 때

로컬 GGUF 기본값은 그대로 두고, 선택적으로 각 역할을 원격으로 바꿀 수 있다.

- **원격 임베딩** — `models.embed: "http://localhost:1234/v1#my-embedding-model"`(OpenAI 호환 `/embeddings`) + `embedOptions`(`dimensions` 1..4096, `revision`, `apiKeyEnv` — **환경변수 이름**만 받고 키 값은 절대 저장·표시하지 않음). 자격 증명 자동 폴백(`OPENAI_API_KEY` 등)은 없고, 한 번의 HTTP 호출당 64입력·입력당 64 KiB·요청 2 MiB·응답 8 MiB·4,096차원·30초 타임아웃이며 초과 입력은 잘라 내지 않고 거부한다. 원격·로컬 벡터가 섞이지 않도록 선택 컬렉션·필터 범위의 모든 벡터 행이 모델·지문과 정확히 일치해야 하고, 네트워크 응답 뒤 같은 경계를 다시 확인한 뒤 한 SQLite 읽기 스냅숏에서 KNN·문서·메타데이터를 읽는다.
- **원격 리랭크(TypeSafe System One)** — `models.rerank: "typesafe:jev-latest"` + `rerankOptions.revision`·`apiKeyEnv`(기본 `TYPESAFE_API_KEY`). 고정 엔드포인트 `api.openai`가 아닌 `https://api.typesafe.ai/v1/systemone`에 문서마다 `state: {query, document}`와 noul 질문 하나("Does the document contain information that answers or directly addresses the search query?")를 보내 `answers.relevant.noul`(0..1)을 점수로 쓴다. 파일 식별자는 보내지 않는다. 호출당 최대 2개 인플라이트·64문서·2 MiB 요청·30초 기한. README는 "**이것은 자원 한도이지 지출 상한이 아니다** — 서비스는 보낸 문서마다 과금할 수 있고 취소는 이미 보낸 요청을 되돌리지 못한다"고 경고한다.
- 두 원격 선택 모두 `status`·`doctor`는 **설정됨**을 보여 줄 뿐 **검증**하지 않는다(서버 프로브 없음). `qmd pull`은 원격 임베딩 역할을 건너뛰지만 나머지 로컬 모델은 받는다.

### K. 질의 확장 모델 파인튜닝 — Qwen3-1.7B LoRA SFT

`finetune/`은 확장 모델 자체를 만드는 파이프라인이다. 베이스는 `Qwen/Qwen3-1.7B`, 방법은 **LoRA(rank 16, alpha 32, 모든 투영 레이어 q/k/v/o/gate/up/down)**, 학습 데이터 약 **2,290 예시**, 유효 배치 16(4×4 누적), **5에폭**, 학습률 `2e-4`(코사인), HuggingFace Jobs에서 A10G 약 45분·약 $1.50. 출력 형식은 `hyde:` 0–1행 + `lex:`·`vec:` 여러 행이며 `/no_think` 지시로 사고 모드를 끈다. 평가는 8범주 31질의(`evals/queries.txt`)를 `reward.py`로 채점한다 — 형식 30·다양성 30·HyDE 20·품질 20·엔터티 −45~+20·비사고 보너스 20(최대 120, HyDE 포함 140)이고, 채팅 템플릿 누출이나 `lex/vec/hyde` 접두 없는 행은 즉시 0점이다. GRPO는 `experiments/grpo/`로 **실험적**이며 기본 경로가 아니다.

### L. 귀납적 편향과 설계 철학

- **로컬 우선.** 검색은 모델 없이도 되고(`qmd search`), 두 번째 모델이 없으면 `--no-rerank`, 문법이 없으면 정규식 청킹으로 떨어진다. 기본 경로는 $0이며, 원격 선택은 명시적이고 폴백하지 않는다.
- **순위를 보존하는 융합.** 원 질의 2배·상위 순위 보너스·위치 인식 블렌딩은 "고신뢰 검색 결과를 리랭커가 파괴하지 못하게" 하려는 편향이다.
- **구조를 아는 절단.** 마크다운 헤딩·코드 펜스·AST를 경계 점수로 쓰고, 페어를 자르지 않는다.
- **거버넌스 없는 자동 실행 금지.** 저장소 설정의 외부 접근·셸 실행·모델 교체는 기본 불신(신뢰 게이트), HTTP 서버는 인증 대신 오리진 검증 + 외부 인증 권고.
- **측정과 명세.** `qmd bench`(백엔드 4종 비교), `--explain`(점수 추적), `qmd doctor`(런타임·sqlite-vec·임베딩 지문·GPU 프로브), TLA+ 명세로 동시성 불변식 검사. `DESIGN.md`는 "명령 출력과 구조화 결과 형식이 관찰 가능한 인터페이스 계약"이라고 규정한다.
- **정직한 한계 표기.** "configured, not verified", "resource bounds, not a spending cap", "bench runs to completion and reports all zeros with no warning if collection not indexed".

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2026-12-30 11:10–11:25 KST)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 32,410 / 2,055 / 108 | 생성 / 최근 push | 2025-12-08 / 2026-12-19 (약 376일) |
| Open issues | 344 | 커밋 / 기여자 | 820 / 102 |
| 최신 릴리스 | v2.9.0 (11-18) | 직전 릴리스 | v2.8.3 (08-16)·v2.5.3 (05-29) |
| 저장소 크기 | 9,698 KB | 패키지 버전 | 2.9.0 |
| src TS | 33파일 28,502줄 | 테스트 | 78파일 39,051줄·1,804 케이스 |
| TLA+ 명세 | 12 `.tla`·41 `.cfg` | 라이선스 | MIT |

### B. 백엔드 비교 — 같은 질의에 네 채널이 얼마를 내는가

`qmd bench <fixture>`는 질의마다 알려진 정답 문서를 갖고 네 백엔드를 평가해 precision@k·recall·recall@1/3/5·MRR·F1을 `src/bench/score.ts`로 계산한다. 저장소의 예제 픽스처(`src/bench/fixtures/example.json`)는 6문서 코퍼스(`test/eval-docs/`)에 질의 10개(exact 3·semantic 4·topical 1·cross-domain 1·alias 1)다.

| 백엔드 | 검사 대상 | LLM 필요 | README가 말하는 예제 픽스처 경향 |
| :--- | :--- | :--- | :--- |
| `bm25` | FTS5 키워드만 | 아니오 | 약 0.50 |
| `vector` | 의미 유사도만 | 임베딩 모델 | 약 0.70 |
| `hybrid` | BM25 + 벡터 융합(리랭크 없음) | 임베딩 모델 | 약 1.00 |
| `full` | 확장 + 리랭크 포함 전체 파이프라인 | 세 모델 모두 | 약 1.00 |

점수는 1.00이 완벽(정답 문서 전부가 상위 k), 0.00이 완전 실패다. 이 수치는 README가 "typically"로 소개하는 **자체 보고 경향치**이고 10질의 소규모 픽스처에서는 변동이 크므로, 이 작업에서 `qmd bench`를 재실행하지 않았으므로 독립 검증이 아니다. README는 또한 픽스처의 컬렉션이 색인되지 않았으면 bench가 **경고 없이 0점으로 끝난다**고 경고한다.

### C. 같은 어려움을 다루는 다른 도구와의 위치(아카이브·개념 비교)

| 도구 | 정체 | 데이터 이동 | 검색 채널 | 질의 확장·리랭크 | 에이전트 표면 | 로컬 전용 | 라이선스 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **qmd** | 로컬 마크다운 하이브리드 검색 엔진 | 인덱스만 제자리(SQLite) | FTS5 BM25 + sqlite-vec | GGUF 확장(GBNF) + 리랭크 + RRF·블렌딩 | CLI·MCP 5도구·SDK·Claude Code 플러그인·스킬 | 예(기본 3모델 로컬) | MIT |
| `Marker-Inc-Korea/AutoRAG`(아카이브 `llm/`) | Pi 기반 로컬 RAG 사서 에이전트 | 제자리 연합, Docker 없음 | SPLADE+dense+BM25·LTR·Query-LoRA | 온디바이스 학습 랭커·질의 LoRA | MCP Lite·CLI·TUI·SDK | 부분(결정 모델 Jev가 외부로 질의·발췌 전송) | Apache-2.0 |
| `Thysrael/Horizon`(아카이브 `automation/`) | 뉴스 레이더 | 별도 이력 파일 | 로컬 BM25 이력 검색(CJK 2그램) | LLM 주제 병합·루브릭 | MCP 12도구·스킬 | 부분(LLM 비용) | MIT |
| `fastrepl/anarlog`(아카이브 `automation/`) | 회의 노트 | SQLite·로컬 파일 | 전문검색·전사 | 없음 | 로컬 stdio MCP 13도구 | 예 | MIT |
| ripgrep | 정규식 검색 | 없음 | 어휘만 | 없음 | 셸 명령 | 예 | MIT |
| 클라우드 RAG·노트 검색(개념) | 서비스 | 업로드·마이그레이션 | 하이브리드 | 사업자 모델 | API | 아님 | 사유 |
| `HKUDS/LightRAG`·`microsoft/graphrag`(아카이브 `graph/`) | 그래프 RAG | 인덱스 구축 | 그래프+벡터 | 그래프 탐색 | — | 아님(LLM API) | MIT |

qmd의 차별점은 **설치 한 줄의 CLI·MCP·플러그인 삼위일체 + 세 GGUF 모델로 완결되는 로컬 하이브리드 + 순위 보존 융합 + 컨텍스트 트리 + 저장소 설정 신뢰 경계**의 조합이다. AutoRAG가 "온디바이스 소형 모델을 내 검색 로그로 학습"하는 쪽이라면, qmd는 "고정된 세 모델과 잘 설계된 융합·절단·블렌딩"으로 같은 로컬 검색 문제를 다룬다.

### D. 정량적으로 측정되는 것과 아닌 것

- **저장소에서 직접 확인한 것**: 파일·줄·테스트·TLA+ 명세·릴리스 수, 상수(`CHUNK_SIZE_TOKENS = 900`, `CHUNK_OVERLAP_TOKENS = 135`, `CHUNK_SIZE_CHARS = 3600`, `CHUNK_OVERLAP_CHARS = 540`, `CHUNK_WINDOW_TOKENS = 200`, 감쇠 `0.7`, `STRONG_SIGNAL_MIN_SCORE = 0.85`, `STRONG_SIGNAL_MIN_GAP = 0.15`, `RERANK_CANDIDATE_LIMIT = 40`, RRF `k = 60`, 상위 보너스 `0.05`/`0.02`, 블렌딩 가중 `0.75`/`0.60`/`0.40`, `INTENT_WEIGHT_CHUNK = 0.5`, `SQLITE_VEC_MAX_K = 4096`, `REINDEX_MAX_FILE_SIZE = 10 MB`, `DEFAULT_MULTI_GET_MAX_BYTES = 64 KiB`, 원격 임베딩 한도 64입력·64 KiB·2 MiB·8 MiB·4,096차원, 리랭크 문맥 4,096·임베딩 문맥 2,048·유휴 해제 5분), 모델 URI·파일 크기.
- **저장소가 제공하는 측정 도구**: `qmd bench`(네 백엔드, precision@k·recall@k·MRR·F1), `qmd doctor`(GPU·sqlite-vec·지문 표본 비교), `--explain`(RRF 기여·리랭크·블렌드 추적), `finetune/eval.py`(31질의 5차원 보상).
- **문서·코드 불일치 3건(재현 시 확인 필요)**: ① README 벡터 점수 변환 표는 `1/(1+distance)`인데 코드는 `1 - distance`(store.ts 5696행)다. ② README 다이어그램은 "Top 30 candidates"·"2 alternative queries"·"1 LLM variation"이라 적지만 코드의 후보 상한은 40(`RERANK_CANDIDATE_LIMIT`)이고 확장 산출 개수는 문법 제약 출력 행 수에 따라 달라진다. ③ README 텍스트의 "Original query (×2 for weighting) + 1 LLM variation"과 아키텍처 그림의 "2 alternative queries"가 서로 다르다.
- **측정하지 않은 것**: 실제 개인 노트 규모(수천~수만 문서)에서의 콜드 스타트·검색 지연·메모리·VRAM 사용, 한국어 코퍼스에서 기본 EmbeddingGemma와 Qwen3-Embedding의 회수 차이, 리랭커·질의 확장 모델의 정확도 기여 분해, 원격 임베딩·TypeSafe 리랭크의 실제 비용. 이 작업에서 벤치마크를 재실행하지 않았다.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 로컬 모델·자원·언어

- **모델 3개를 내려받고 돌려야 한다.** 합계 약 **2 GB** GGUF(임베딩 300 MB·리랭크 640 MB·확장 1.1 GB)를 첫 사용 시 HuggingFace에서 받는다. 콜드 스타트 로드 시간과 RAM/VRAM 사용이 있고, GPU 백엔드는 `QMD_LLAMA_GPU`(metal·vulkan·cuda·false)·`QMD_FORCE_CPU`·`--no-gpu`로 고른다. Windows CUDA는 병렬 컨텍스트가 `ggml-cuda.cu:98`로 크래시한 사례 때문에 `QMD_EMBED_PARALLELISM` 기본이 1이다. Linux에서 Bun의 llama 백엔드를 쓰려면 Nix 셸로 C++ 런타임을 공급해야 한다.
- **기본 임베딩 모델은 영어 최적화다.** README는 "embeddinggemma-300M — English-optimized, small footprint"라 적고, 다국어(CJK 포함)에는 `QMD_EMBED_MODEL="hf:Qwen/Qwen3-Embedding-0.6B-GGUF/Qwen3-Embedding-0.6B-Q8_0.gguf"`와 `qmd embed -f` 재임베딩을 안내한다. 모델을 바꾸면 벡터가 호환되지 않아 전체 재임베딩이 필수다. 확장 프롬프트·질의어 에코 필터도 라틴 문자 질의 중심이다(한글 질의에서는 에코 필터가 사실상 무력).
- **CJK FTS는 문자 단위(유니그램) 정규화다.** 한글·한자·가나를 글자 사이 공백으로 나눠 `porter unicode61`이 찾게 한다 — 어절·형태소 분석이 아니므로 단어 경계 기반 정밀도·구문 검색 품질에는 한계가 있고, 인덱스 크기가 커지며, 정규화 버전이 바뀌면 전체 FTS 재구축이 필요하다.
- **리랭크·확장 품질은 모델에 종속된다.** Qwen3-Reranker 0.6B·확장 1.7B LoRA의 한계가 곧 순위 품질의 상한이다. `--no-rerank`는 빠르지만 RRF 점수만 반환한다. 유휴 5분 뒤 컨텍스트를 해제하므로 드문 질의는 약 1초 재생성 페널티를 낸다.
- **리랭크 절단.** 리랭크 문맥 4,096토큰에서 템플릿 오버헤드 512토큰과 질의 토큰을 뺀 만큼만 문서를 넣고, 초과분은 잘라 낸다(잘못 조용히 잘리지 않게 예산을 보수적으로 잡음). 리랭크 대상은 문서당 "가장 잘 맞는 청크 하나"뿐이라 다른 청크가 정답이면 회수하지 못할 수 있다.

### B. 검색 파이프라인의 구조적 실패 모드

- **`intent`는 검색 범위를 바꾸지 않는다.** MCP 도구 표에도 "does not search on its own"이라 적혀 있다. 대신 강신호 우회를 끄고 리랭크 질의 앞에 붙는다. intent가 길거나 확장 모델에 들어가면 하위 질의를 오염시키므로 일부러 확장 프롬프트에서 제외한 설계 의존이 있다.
- **확장 실패·퇴화.** 문법 제약 출력이 비거나 에코 필터를 전부 통과하지 못하면 `hyde: Information about ...`·원 질의 `lex`·`vec` 폴백으로 떨어진다. 빈손 확장은 캐시를 무효화하지만, 같은 빈손 결과가 없는 답이라는 보장은 없다.
- **필터의 한도.** 벡터 필터 검색은 필터 적합 벡터가 **20,000개를 넘으면** 오버페치·사후 필터로 바뀌어 선택도가 높은 필터에서 `limit`보다 적은 결과가 나올 수 있다. 어휘 검색도 유계 오버페치 창이라 마찬가지다. 메타데이터가 추출되지 않은 문서(업그레이드 직후)는 `qmd update` 전까지 필터 검색에서 빠진다.
- **타입 충돌은 해결하지 않는다.** 같은 키가 문서마다 숫자·문자열로 섞여 있어도 둘 다 색인되고 탐색에서 타입별로 나뉜다 — 필터 작성자가 타입 조건을 명시해야 한다.
- **알 수 없는 MCP 파라미터 무시.** 오타 낸 필터 키·`collection`(단수)은 조용히 무시되어 범위가 넓어진 결과를 만든다.
- **bench의 침묵.** 픽스처 컬렉션이 색인되지 않았으면 bench가 경고 없이 0점을 보고한다.
- **문서 간 불일치.** 벡터 점수 변환식(`1/(1+d)` vs `1-d`)과 후보 상한(30 vs 40)은 README와 코드가 어긋난다 — 점수 해석·재현 비교 시 기준을 코드에 맞춰야 한다.

### C. 보안·프라이버시·거버넌스

- **프로젝트 로컬 설정의 비대화형 침묵.** 에이전트·CI·MCP에서 실행하면 `.qmd`의 `update` 명령·외부 경로·커스텀 모델이 **건너뛰어진다**(실패가 아니라 무시). `QMD_TRUST_LOCAL_CONFIG=1`을 주지 않으면 체크인된 `git pull` 훅도 돌지 않는다 — 보안은 안전한 편이지만 기대 동작과 어긋날 수 있다.
- **수집 `update` 명령은 셸이다.** 신뢰 승인 뒤에는 그 디렉터리에서 `bash -c`로 실행되고, 실패하면 전체 갱신이 중단된다. 컬렉션 경로·마스크 변경은 자동 재색인을 하지 않는다(`qmd update` 수동).
- **HTTP 서버에는 인증이 없다.** 오리진·호스트 가드는 DNS 리바인딩(브라우저 경유)을 막지만, `--host 0.0.0.0`은 호스트 검사를 끄고 인증 없는 엔드포인트를 노출한다. 같은 네트워크의 누구나 질의·문서 회수를 할 수 있으므로 별도 인증·방화벽이 전제다.
- **원격 모델의 데이터·비용 경계.** 원격 임베딩을 켜면 문서 청크 텍스트가, TypeSafe 리랭크를 켜면 질의와 문서 청크가 외부로 나간다(파일 식별자는 안 보냄). 자격 증명은 환경변수 이름으로만 받고 오류에 응답 본문·키를 넣지 않지만, 리랭크는 "자원 한도이지 지출 상한이 아니다". `status`·`doctor`는 원격 설정을 검증하지 않는다.
- **색인 잠금·동시성.** 임베딩은 인덱스별 배타 잠금을 공유해 SDK 동시 호출은 `EmbedLockBusyError`로 거부된다. 구버전 qmd는 이 잠금을 쓰지 않으므로 동시 임베딩을 금지한다. SDK `close()`는 진행 중 작업을 기다리며, 멈춘 작업이 있으면 종료가 무한정 지연될 수 있다. 신버전은 이미 초기화된 색인을 읽기 명령이 열 때 쓰기 잠금을 잡지 않고 열도록 미출시 수정이 `main`에 있다.
- **빠른 변동.** 820커밋·열린 이슈 **344개**, 최신 정식 릴리스 v2.9.0(11-18) 이후에도 `main`에 미출시 수정이 쌓여 있다. CLI 옵션·MCP 파라미터·스키마 마이그레이션이 자주 바뀐다(README에 `--index`, `--full-path`, `trust`, `processors`, 메타데이터 등 최근 기능이 다수). 레거시 빈 지문 벡터·다른 로컬 모델 라벨 같은 하위 호환 경로도 남아 있다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

- **런타임**: Node `>=22` 또는 Bun `>=1.0.0`. macOS는 `brew install sqlite`(확장 지원), Linux에서 Bun llama 백엔드는 `nix develop`.
- **저장 위치**: 인덱스 `~/.cache/qmd/index.sqlite`, 모델 `~/.cache/qmd/models/`, 설정 `~/.config/qmd/index.yml`(`XDG_CONFIG_HOME`·`QMD_CONFIG_DIR` 존중, `--index work`로 `work.yml` 선택), 승인 `~/.config/qmd/trusted.json`. 프로젝트 로컬 `qmd init`은 `.qmd/index.yml`·`index.sqlite`를 프로젝트 안에 둔다.
- **환경 변수**: `QMD_LLAMA_GPU`(auto/metal/vulkan/cuda/false), `QMD_FORCE_CPU`, `QMD_EMBED_PARALLELISM`(1–8), `QMD_EMBED_MODEL`, `QMD_EDITOR_URI`, `QMD_ALLOWED_ORIGINS`, `QMD_ALLOWED_HOSTS`, `QMD_HOST`, `QMD_RERANK_CONTEXT_SIZE`, `QMD_EMBED_CONTEXT_SIZE`, `QMD_TRUST_LOCAL_CONFIG`, `QMD_TRUST_UPDATE_HOOKS`.

### B. 설치·실행 커맨드

```bash
# 설치 (Node 또는 Bun)
npm install -g @tobilu/qmd
# 또는: bun install -g @tobilu/qmd  /  npx @tobilu/qmd ...  /  bunx @tobilu/qmd ...

# 컬렉션·컨텍스트·임베딩
qmd collection add $HOME/notes --name notes
qmd collection add $HOME/Documents/meetings --name meetings --mask "**/*.md"
qmd context add qmd://notes "Personal notes and ideas"
qmd context add qmd://meetings "Meeting transcripts and notes"
qmd embed                                   # 900토큰/청크·15% 겹침, 첫 실행 시 GGUF 다운로드
qmd embed --chunk-strategy auto             # 코드 파일 tree-sitter AST 청킹(TS/JS/Python/Go/Rust)
qmd embed --max-docs-per-batch 50 --max-batch-mb 64

# 세 검색 모드
qmd search "project timeline"               # BM25 전용(모델 불필요)
qmd vsearch "how to deploy"                 # 벡터 전용
qmd query "quarterly planning process"      # 하이브리드 + 확장 + 리랭크
qmd query -n 10 --min-score 0.3 "API design patterns"
qmd query --json --explain "quarterly reports"   # 점수 추적(RRF·리랭크·블렌드)
qmd query "dependency injection" -c notes --filter '{
  "operator": "and",
  "operands": [
    { "field": "status", "operator": "eq", "value": "published" },
    { "field": "topics", "operator": "all", "value": ["typescript"] }
  ]
}'
qmd query --no-rerank "vec: your semantic query"  # 원격 임베딩만으로 RRF 검색

# 문서 회수
qmd get notes/meeting.md:120:40
qmd get "#abc123"
qmd multi-get "journals/2025-05*.md" --max-bytes 20480 --format json

# MCP 서버 — stdio(클라이언트가 띄움)
# Claude Desktop: {"mcpServers":{"qmd":{"command":"qmd","args":["mcp"]}}}
# Claude Code 플러그인(권장)
claude plugin marketplace add tobi/qmd
claude plugin install qmd@qmd

# HTTP 전송(공유 장기 서버)
qmd mcp --http                    # localhost:8181: POST /mcp, /query, /metadata, GET /health
qmd mcp --http --daemon           # PID ~/.cache/qmd/mcp.pid
qmd mcp stop

# 진단·유지보수
qmd status
qmd doctor
qmd update                        # 컬렉션 update 명령이 있으면 먼저 실행
qmd pull                          # 모델 내려받기
qmd cleanup                       # 캐시·고아 정리, 벡터 테이블 재패킹
qmd trust / qmd trust list / qmd trust revoke
qmd collection metadata notes --match '{"field":"key","operator":"eq","value":"topics"}'

# 벤치마크(저장소 체크아웃에 예제 픽스처·eval-docs 포함)
qmd collection add test/eval-docs --name eval-docs
qmd embed -c eval-docs
qmd bench src/bench/fixtures/example.json
qmd bench my-fixture.json -c my-collection --json
```

```typescript
// SDK — 인라인 설정, 검색, 필터
import { createStore } from '@tobilu/qmd'

const store = await createStore({
  dbPath: './my-index.sqlite',
  config: { collections: { docs: { path: '/path/to/docs', pattern: '**/*.md' } } },
})
await store.update()
await store.embed({ chunkStrategy: 'auto' })
const results = await store.search({
  query: 'rate limiting',
  intent: 'API throttling and abuse prevention',
  limit: 5,
  minScore: 0.3,
  explain: true,
  filter: { operator: 'and', operands: [
    { field: 'topics', operator: 'all', value: ['typescript'] },
    { field: 'status', operator: 'ne', value: 'draft' },
  ] },
})
const lex = await store.searchLex('auth middleware', { limit: 10 })     // LLM 없음
const vec = await store.searchVector('how users log in', { limit: 10 }) // 임베딩만
await store.close()
```

```bash
# 개발·테스트(체크아웃에서)
git clone https://github.com/tobi/qmd && cd qmd && bun install && bun link
bun run test:unit        # Vitest + Bun 테스트(test/)
bun run test:types       # tsc --noEmit
bun run lint             # oxlint
# 질의 확장 모델 파인튜닝(SFT, HuggingFace Jobs A10G 약 45분)
cd finetune && hf jobs uv run --flavor a10g-large --secrets HF_TOKEN --timeout 2h jobs/sft.py
uv run eval.py tobil/qmd-query-expansion-1.7B
```

### C. 재현·연구 활용 포인트

- **RRF + 위치 인식 블렌딩의 실증 기준선.** 원 질의 가중 2배, 상위 순위 보너스(0.05/0.02), 순위 구간별 블렌딩(0.75/0.60/0.40)은 "분해 질의가 원 질의 정확 일치를 희석하는" 문제를 다루는 구체적 구현이고, `--explain`이 기여도를 전부 노출하므로 다른 융합식과 비교 실험하기 좋다.
- **비용 캐스케이드.** BM25 강신호(0.85·격차 0.15)일 때 질의 확장과 리랭크를 건너뛰는 우회는 검색 파이프라인 비용 절감의 단순·측정 가능한 예시다. 강신호 임계의 재현율–지연 곡선을 실측할 수 있다.
- **구조 인식 절단의 정량화.** 헤딩·펜스·AST 경계 점수와 제곱 감쇠(0.7, 200토큰 창)는 "고정 길이 절단 vs 구조 경계 절단"의 회수·nDCG 비교에 바로 쓸 수 있는 파라미터를 노출한다.
- **검색 시 맥락 주입.** 컨텍스트 트리(경로 접두 최장 일치 설명)를 결과에 붙여 리랭커·스니펫 선택에 쓰는 설계는 메타데이터가 없는 개인 코퍼스에서 맥락을 싸게 얻는 방법으로 참고할 만하다.
- **필터 AST의 타입 의미론.** 타입 불일치 무일치, 배열=집합(`all`/`ne`/`nin`), 암묵적 AND 없음, 존재 검사 결합 — 구조화 필터 문법을 설계할 때의 명세 사례로 그대로 인용할 수 있다.
- **온디바이스 확장 모델 학습.** Qwen3-1.7B LoRA(rank 16)·GBNF 출력 제약·`/no_think`·5차원 보상 함수는 "작은 로컬 모델을 검색 질의 확장기로 만드는" 재현 가능한 파이프라인이다.
- **동시성 명세와 신뢰 게이트.** TLA+ 12모델이 잠금·설정 동기화·수명 주기 경쟁을 다루고, 저장소 설정의 세 게이트 필드에 승인·비대화형 건너뛰기 규칙을 둔 것은 에이전트 도구의 공급망 신뢰 설계 참고 사례로 유용하다.
- **재현 시 주의.** 벡터 점수 변환(README `1/(1+d)` vs 코드 `1-d`)·후보 상한(30 vs 40)·확장 개수 설명의 불일치를 먼저 확인하고, 픽스처 컬렉션 색인 여부를 `qmd ls eval-docs`로 검증한 뒤 bench를 돌린다. 한국어 코퍼스 실험은 Qwen3-Embedding으로 재임베딩하고 FTS 유니그램 정규화를 미리 체크한다. 기본 모델 3종 다운로드와 `qmd doctor`로 GPU·sqlite-vec 상태를 확인한 뒤 측정해야 한다.
