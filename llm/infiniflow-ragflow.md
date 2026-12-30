# 🧩 RAGFlow (infiniflow/ragflow): 문서를 읽어 "주장-증거 쌍" 지식으로 컴파일하는 에이전트 네이티브 데이터베이스 — DeepDoc, 템플릿 청킹, 지식 컴파일(Wiki·Graph·Tree·PageIndex·Mindmap), 근거 인용 에이전틱 RAG, Go 재작성 v1.1.0

- **Repository**: [infiniflow/ragflow](https://github.com/infiniflow/ragflow) · 문서 [ragflow.io/docs/dev](https://ragflow.io/docs/dev/) · 클라우드 [cloud.ragflow.io](https://cloud.ragflow.io) · 논문 *Context as Infrastructure: Knowledge Compilation for Retrieval in Agentic Systems with Harnesses* [arXiv:2610.41172](https://arxiv.org/abs/2610.41172) · 릴리스 노트 [docs/release_notes.md](https://github.com/infiniflow/ragflow/blob/main/docs/release_notes.md) · 에이전트 네이티브 DB 설명 [docs/basics/agent_native_database.md](https://github.com/infiniflow/ragflow/blob/main/docs/basics/agent_native_database.md) · HTTP API [docs/references/http_api_reference.md](https://github.com/infiniflow/ragflow/blob/main/docs/references/http_api_reference.md) · 파이썬 SDK [sdk/python](https://github.com/infiniflow/ragflow/tree/main/sdk/python) · 에이전트 플러그인 [plugins/ragflow](https://github.com/infiniflow/ragflow/tree/main/plugins/ragflow) · 로드맵 [#12241](https://github.com/infiniflow/ragflow/issues/12241)
- **Stars**: ⭐ 96,714 (forks 11,857, watchers 364, open issues 1,004, created **2023-12-12 06:13 UTC**, last push **2026-12-30 01:44 UTC**, 기본 브랜치 `main`, 누적 커밋 **12,249개**, 기여자 **1,118명**(익명 포함), 최신 정식 릴리스 **`v1.1.0`**(2026-12-07 11:54 UTC), 직전 `v1.0.0`(11-06)·`v1.0.0-rc3`(10-30)·`v0.27.3`(10-23)·`v1.0.0-rc2`(10-16), GitHub 언어 **Go**, **Apache-2.0**(`LICENSE`), 저장소 크기 221,351 KB, topics 16개(`agent-harness`·`agent-native-database`·`agentic-ai`·`agentic-retrieval`·`agentic-search`·`context-engine`·`context-engineering`·`context-management`·`harness-engineering`·`knowledge-compilation`·`rag`·`retrieval-augmented-generation`·`retrieval-harness`·`search-harness` 등), 홈페이지 [ragflow.io](https://ragflow.io), 최신 커밋 `a14bbb4`("feat(somark): add browser sign-in, usage, page rotation and the OXR Free API (#24337)", 2026-12-29 22:33 +0800 = 14:33 UTC = 12-29 23:33 KST), 파이썬 SDK `ragflow-sdk` 1.1.0(`requires-python >=3.13,<3.14`), `go.mod` Go **1.27.4**; 2026-12-30 11:10–11:30 KST `gh api`·얕은 클론 실측. 같은 날 07:53 KST 조사 값은 96,634 별(포크 11,849)이었고, Go daily **+273**(1위)였다.
- **Category**: `LLM` / RAG Engine · Agent-Native Database · Knowledge Compilation · Agentic Retrieval · Grounded Citations · Ingestion Pipeline · Agent Harness
- **Project**: InfiniFlow의 오픈소스 RAG 엔진. 최신 저장소 설명은 "**RAGFlow is an agent-native database: a Retrieval-Augmented Generation (RAG) engine that grew into context infrastructure.**" v1.0(2026-11-06 GA)에서 Go로 전면 재작성하며 스스로를 "**RAG engine → context supply layer**"로 재정의했다. 문서 `agent_native_database.md`는 "It is not a RAG engine, not a vector database, and not a relational database. It is the layer that produces and delivers context, while the harness decides what enters the model window"라고 적는다. 구성은 ① **DeepDoc** 깊은 문서 이해 파서, ② 템플릿 기반 청킹, ③ **Knowledge Compilation**(문서·데이터셋 단위로 Wiki·Graph·Tree·PageIndex·Mindmap·Timeline·Skills 생성), ④ **Agentic RAG**(근거 우선 ReAct 루프·근거 충분성 결정 모델·기계적 인용), ⑤ 에이전트 하네스·워크플로 캔버스·MCP·메모리다.
- **License / Runtime**: **Apache-2.0**. Docker `>=24.0.0` + Docker Compose `>=v2.26.1`, 권장 시작 구성 **4 CPU 코어·16 GB RAM·50 GB 디스크**(문서 엔진·데이터량·동시성에 따라 증가). 기본 스택은 RAGFlow 컨테이너 + MySQL(메타데이터 DB) + Elasticsearch(문서 엔진, `vm.max_map_count >= 262144` 필요) + MinIO + NATS(메시지 큐) + Kvrocks(캐시·체크포인트). `docker/.env`의 `DOC_ENGINE`으로 Elasticsearch(기본)·Infinity·OpenSearch·OceanBase·seekdb·GaussDB·openGauss·Vastbase·SereneDB를, `DB_TYPE`으로 mysql(기본)·postgres·gaussdb·oceanbase·vastbase를 고른다. v1.1.0은 **단일 프로세스 독립 모드**(Admin·API·Ingestor·Syncer·Chatter를 한 Go 프로세스에서)를 추가했다(Admin 9381, API 9380). 소스 빌드는 Go 1.27.4·Clang 20·LLD 20·CMake `>=4.0`·PCRE2 개발 파일이 필요하고, `uv run tools/scripts/download_dev_deps.py`가 pdfium·pdf_oxide·office_oxide·onnxruntime(패치 빌드 `v1.29.0-patch2`)과 DeepDoc `.ort` 가중치(`det.ort`·`layout.ort`·`tsr.ort`·`rec.ort`·`ocr.res`)·cl100k 어휘·임베딩 토크나이저 자산을 받는다. 프런트엔드는 React(`web/` 2,542파일), SDK는 Python(`sdk/python` 26파일).
- **Key Themes**: DeepDoc 레이아웃 분석·OCR·표 구조 인식(오픈소스 1.0은 **CPU 추론**), Vision 파서 연동(MinerU·PaddleOCR-VL·Unlimited-OCR-2·SoMark·Docling·MonkeyOCRv2·Mistral OCR), 템플릿 청커 10종(general·token·title·manual·one·page·QA·table·group title·hierarchy title), 인제스션 파이프라인 DSL(Parser → Chunker → Compiler → Indexer, `POST /api/v1/ingest`), **지식 컴파일**(Wiki·Graph·Tree·PageIndex·Mindmap·Timeline·Skills; "A claim without a locatable span is not stored"), **claim-evidence 쌍**(정규화된 주장 + 원문 인용 구간 + 오프셋 + 유효성 메타데이터), **에이전틱 RAG** `Progressive Agentic RAG` 템플릿(`smart-reasoning`, 온도 0.5, ReAct 최대 120회), 도구 16종(grep_chunks·search_bm25_chunks·search_semantic_chunks·search_metadata·list_chunks·navigate_tree·navigate_structure·graph_explore·graph_doc_outline·search_ontology·traverse_ontology·think·todo_write·run_javascript·web_search 등), **EvidenceRegistry** `[ID:n]` 핸들과 기계적 인용 재작성, **근거 결정 모델**(관련성 질문 4개 표현 평균, 보정 운용점 0.80/0.71, 재보정 문턱 0.30), 하이브리드 점수 $\mathrm{sim} = w_k \cdot \mathrm{tsim} + w_v \cdot \mathrm{vsim}$(기본 키워드 0.7·벡터 0.3)·`NormalizeRerankScores`·`tag_score×10 + pagerank`, `similarity_threshold` 0.2·`knn_top_k` 1024·`rerank_candidates_count` 64, Go 하네스(Pregel식 BSP 그래프 엔진·체크포인트·인터럽트·OTel·리플레이), 워크플로 캔버스 컴포넌트 125개·템플릿 17개, MCP 서버 도구 3개(`ragflow_retrieval`·`ragflow_list_datasets`·`ragflow_list_chats`), 모델 제공자 112개·모델 1,065개

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

RAGFlow의 문제 정의는 두 층이다. 첫째는 전통적인 **깊은 문서 이해**의 문제다: "Corporate knowledge mostly exists in the form of multimodal documents containing text, charts, tables, and formulas. Simple OCR extraction loses a large amount of semantic information."(docs/basics/rag.md) 둘째는 **에이전틱 검색 이후의 문맥 문제**다.

> "This shift has largely solved the accuracy problem: a harness with only BM25, grep, and MiniMax M3 answers 85% of BrowseComp-Plus and reaches 91% on the multi-hop FRAMES benchmark in our runs, without any compiled index and without any vector index. What the shift exposes is a context problem. An undisciplined loop repeats the same queries, rereads the same documents, and fills the window with passages that are never used." — docs/basics/agent_native_database.md

그래서 v1.0의 핵심 주장은 "검색기를 더 잘 만드는 것"이 아니라 "**문맥 공급 계층을 만드는 것**"이다: "Compilation is not a better retriever. It is a supply layer." 이 문서는 다음 일곱 병목을 겨냥한다.

1. **복잡한 문서의 의미 손실.** 텍스트·차트·표·수식이 섞인 PDF·Office·스캔본에서 단순 OCR은 구조를 잃는다. DeepDoc(레이아웃·OCR·표 구조 인식)과 Vision 파서 연동으로 문서를 구조화된 청크로 바꾼다.
2. **청킹의 이율배반.** "Semantic Matching requires small text chunks ... Context Understanding requires large text chunks."(rag.md) RAGFlow는 문서 형식에 맞는 **템플릿 청커**와 청킹 시각화·인간 개입으로 이 절충을 다룬다.
3. **벡터 DB 하나로는 부족하다.** 정확한 키워드(BM25)와 의미(벡터)를 합친 하이브리드, 리랭크, 메타데이터 필터가 필요하다.
4. **검색으로는 문맥을 만들지 못한다.** 반복 질의·재독·버려지는 구절을 줄이려면 질의와 무관하게 한 번 컴파일해 두는 구조화 산출물이 필요하다("**Compilation is query-independent.** Understanding moves from query time to index time").
5. **구조만으로 정확도가 오르지 않는다.** 이 팀의 문서는 "Structure alone adds no accuracy — under a competent harness, summary trees, PageIndex outlines, wikis, and graphs produced no detectable accuracy gain on FRAMES, and a PageIndex outline degraded at scale"라고 **부정적 결과까지 인정**한다. 그래서 내비게이션 트리의 잎은 요약이 아니라 **claim-evidence 쌍**이어야 한다("The tree organizes; the leaves carry evidence").
6. **인용 환각.** 답변이 어떤 청크에 근거했는지 모델이 지어내면 안 된다. 에이전틱 경로는 `[ID:n]` 핸들을 모델이 본 시점에 확정하고 하네스가 기계적으로 인용 마커로 바꾼다("Provenance is mechanical").
7. **원문과 파생의 혼합.** 파생 산출물이 원문을 덮어쓰면 추적성이 깨진다. "Raw and derived channels are separate. Derived artifacts are read-only and never written back into the source." 모든 claim은 살아 있는 원문 구간으로 해소돼야 한다.

| 병목 | 기존 RAG가 멈추는 지점 | RAGFlow v1.x의 기제 |
| :--- | :--- | :--- |
| 복잡한 문서 | 텍스트 추출 후 평탄화 | DeepDoc 레이아웃·OCR·표 구조 + 템플릿 청킹 + 청크 시각화 |
| 구조화된 지식 | 청크 나열 | Knowledge Compilation: Wiki·Graph·Tree·PageIndex·Mindmap(+Timeline·Skills) |
| 근거 추적 | 모델이 적은 인용 신뢰 | claim-evidence 쌍(원문 구간 필수), `[ID:n]` 핸들, 기계적 인용 재작성 |
| 문맥 낭비 | 매 질의 크롤·재독 | 컴파일 산출물 `navigate_tree` → `navigate_structure` 경로, 근거 게이트 |
| 다단계 질문 | 1회 검색·1회 생성 | 에이전틱 RAG(Progressive Agentic RAG, 최대 120스텝)와 다중 도구 회수 |
| 키워드·의미 절충 | 단일 채널 | 하이브리드 용어 유사도 $\mathrm{tsim}$와 벡터 유사도 $\mathrm{vsim}$의 가중 합 + 리랭크 정규화 + 랭크 피처 |
| 에이전트 통합 | 별도 글루 코드 | MCP 서버, OpenAI 호환 API, Python SDK, 워크플로 캔버스·에이전트 플러그인 |
| 거버넌스 | 산출물 추적 불가 | 파이프라인 버전과 컴파일 버전 분리, 계보·버전 스냅숏·감사 |

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — Go 4,402파일 1,368,130줄, Go 테스트 2,422파일 17,948 함수

| 영역 | 규모(실측) | 내용 |
| :--- | ---: | :--- |
| `internal/`+`cmd/` Go | 4,402파일 **1,368,130줄** | Go 테스트 **2,422파일**·`func Test` **17,948개** |
| `internal/ingestion/` | 596파일 **185,553줄** | 파서·청커·추출기·임베딩·**knowledge_compile**(knowledge_compiler/{structure,tree,wiki,mindmap})·파이프라인·캐시·미디어 |
| `internal/agent/` | 444파일 **147,139줄** | 워크플로 캔버스 컴포넌트 125계열, `templates/` 워크플로 JSON 17개, tool 60여 모듈, runtime·sandbox·chat·dsl |
| `internal/harness/` | 277파일 **93,996줄** | Pregel식 BSP 그래프 엔진(`graphengine`), Agent Development Kit(`agentcore`), 푸시 기반 AgentLoop, 체크포인트·인터럽트·리플레이·OTel |
| `internal/deepdoc/` | 356파일 **78,532줄** | 레이아웃·OCR·표 구조(TSR) 네이티브 파서, 추론 설정·장치·워밍업 |
| `internal/engine/` | 241파일 **73,070줄** | 문서 엔진 백엔드 9종(elasticsearch·infinity·opensearch·oceanbase·opengauss·vastbase·serenedb·clickhouse·kvrocks·nats) + 메타필터 |
| `internal/parser/` | 223파일 **57,462줄** | 형식별 파서(pdf·docx·xlsx·pptx·html·epub·email·audio·image 등)와 청크 분할 |
| `internal/syncer/` | 183파일 **87,345줄** | 데이터 소스 커넥터·증분 동기화 스케줄러·체크포인트 |
| `internal/agentic_rag/` | 108파일 **33,928줄** | 에이전틱 검색 에이전트·도구 16종·EvidenceRegistry·인용·결정 모델·컴파일 지식 서빙 |
| `internal/mcp/` | 11파일 3,322줄 | MCP 서버·HTTP·`tools.json`(도구 3개) |
| `web/` | 2,542파일 | React 프런트엔드 |
| `docs/` | 143파일 | basics 3편(rag·agent_context_engine·agent_native_database), guides(agent·chat·data_source·dataset·file·knowledge_compilation·memory·models·search), references, develop, administrator |
| `test/` | 163파일 | 통합·E2E 테스트 자산 |
| `sdk/python/` | 26파일 | `ragflow-sdk` 1.1.0, 의존성 `requests`·`beartype` |
| `conf/` | 133파일 | `agentic_rag.yaml`(에이전트 템플릿), `llm_factories.json`(**제공자 112개·모델 1,065개**), 서비스 설정·매핑 |
| `plugins/ragflow/`·`.agents/` | 스킬 3개 | `ragflow-deploy`·`ragflow-mcp`·`ragflow-python-sdk`, `.mcp.json`(HTTP `127.0.0.1:9380/api/v1/mcp`, `RAGFLOW_API_KEY`), Claude/Codex 플러그인 매니페스트 |

1.37M줄 Go 중 ingestion·agent·harness·syncer·deepdoc 다섯 패키지가 약 59만줄로 절반 가까이를 차지한다 — 문서 처리·에이전트·동기화가 이 프로젝트의 본체다.

### B. v1.0 Go 재작성과 배포 위상

v1.0.0-rc1(2026-09-29)이 "RAGFlow를 Go로 전면 재작성"했다. 릴리스 노트가 밝힌 변화는 다음과 같다.

- **메시지 큐**가 Redis에서 **NATS**로, **캐시·체크포인트**가 **Kvrocks**로 바뀌었다. 리소스 소비를 크게 줄이고 무거운 배포 모델을 가벼운 구조로 대체했다는 설명이다.
- **데이터 업그레이드**는 v0.27.2에서 v1.0.0-rc1로 자동 수행되며 **비가역적**이다(백업 필수). v1.0.0은 rc3에서 직접 업그레이드.
- **CLI**가 Go로 재구현됐고, 폐기된 API 별칭은 1.0에서 지원하지 않으며, **Python SDK는 영향 없음**.
- rc1 알려진 문제: DeepDoc은 CPU 환경만 지원, 로컬 샌드박스 미지원, Team/Me 권한 모델 미지원. rc2에서 Team/Me 공유, arm64 Docker 이미지, 12개 내장 문서 파서와 파이프라인 파서 통합, 체코·슬로바키아어 검색이 추가됐고 "Low, Medium, High, Ultra 사고 수준"이 **Agentic 모드**로 대체됐다.
- v1.1.0(2026-12-07): UI 재설계, MiniMax M3.1-Flash·M4·Unlimited-OCR-2·PaddleOCR-VL-1.8 지원, 모델 제공자 12개·웹 검색 제공자 3개 추가, **단일 프로세스 독립 배포 모드**.
- v0.27.0(2026-08-19): Knowledge Compilation 도입으로 이전 GraphRAG·RAPTOR는 UI에서 폐기(기존 생성물은 검색 가능). Agentic RAG 4단계 사고 모드 도입.

배포는 두 길이다: Docker Compose(`docker compose -f docker-compose.yml up -d`, 기본 HTTP 80, 이미지 진입점이 마이그레이션 수행) 또는 소스 실행(의존 서비스는 Compose의 `docker-compose-base.yml`, 서버는 `./bin/ragflow_server`). 소스 실행 시 하나의 Go 프로세스가 Admin(9381)·API(9380)·Ingestor·Syncer·Chatter를 모두 띄운다.

### C. DeepDoc과 파서 계층 — "Quality in, quality out"

- **구성 요소** — 레이아웃 분석(layout), 문자 검출·인식(det·rec), **표 구조 인식**(tsr)이 ONNX Runtime 위의 `.ort` 가중치(`det.ort`·`layout.ort`·`tsr.ort`·`rec.ort` + `ocr.res`)로 돌고, 문서 형식별 파서(`internal/parser/parser/`: pdf·docx·docx IR·xlsx·pptx·csv·email·epub·html·json·markdown·audio 등)가 텍스트·표·그림을 요소로 뽑는다. `internal/parser/media`가 미디어 예산·캐시·트랜스코딩·폰트·메타파일을 관리한다.
- **Vision 파서 선택지** — MinerU 4·PaddleOCR-VL·Unlimited-OCR-2·SoMark·Docling·MonkeyOCRv2·Mistral OCR 등 외부·자체 Vision 파서를 파이프라인에서 고를 수 있다(v0.26.3~v1.1.0 릴리스 노트). 오픈소스 1.0의 DeepDoc은 **CPU 추론**이 기본이며 `docker/.env`의 `DEVICE`(cpu·gpu)가 추론 장치를 고른다.
- **다국어·인코딩** — 문자셋 감지, 16개 언어 Snowball 어간 추출기(v0.26.4), 체코·슬로바키아어 검색(rc2), 문서별 `language` 매개변수가 토큰화 전반에 걸친다.

### D. 템플릿 청킹 — 형식에 맞춰 자르고, 자른 결과를 눈으로 본다

인제스션의 청커는 10개 컴포넌트다: `general`·`token`·`title`·`manual`·`one`·`page`·`QA`·`table`·`group_title`·`hierarchy_title`. README의 "**Template-based chunking — Intelligent and explainable. Plenty of template options**"가 이 계층이다. 예를 들어 매뉴얼·QA·표·계층 제목처럼 문서 성격에 맞는 규칙으로 자르고, 청크 필드(제목·키워드·질문·태그 등)와 위치 메타데이터를 채운다. UI는 "Visualization of text chunking to allow human intervention"을 제공하고, API로 청크를 추가·수정·삭제·가용성 변경할 수 있다. `General` 청커는 문장 경계·토큰 한도·표 분할·PDF 원문 위치를 다루는 여러 모듈(`balanced_split.go`·`sentence_boundary.go`·`table_split.go`·`token.go`·`pdfcrop`)로 나뉜다.

### E. 인제스션 파이프라인 DSL — Parser → Chunker → Compiler → Indexer

`internal/ingestion/`은 파이프라인 DSL 기반의 ETL 엔진이다. 표준 흐름은 "**Parser → Chunker → Compiler → Indexer**"이고, 컴포넌트는 `runtime.MustRegister`로 카테고리·버전·입출력 스키마와 함께 등록된다.

| 컴포넌트 계열 | 하는 일 |
| :--- | :--- |
| Parser·DeepDoc 인스턴스 | 형식별 파싱, 레이아웃·표·그림 요소화, Vision 파서 디스패치 |
| Chunker(10종) | 템플릿 청킹, 청크 ID 부여, 이미지 참조·업로드 |
| Extractor | LLM 추출(태그·메타데이터·구조), 추출 캐시·시간 초과·봉투 검증 |
| Embedding | 청크 임베딩, 임베딩 캐시, `embed_chunk` |
| **Knowledge Compiler** | Graph/Wiki/Tree/Mindmap/PageIndex 등 지식 산출물 컴파일 |
| Indexer·문서 저장소 | 문서 엔진·벡터·메타필터 색인, 청크 버전 |
| 공통·전처리 | 캐시·진행률·토크나이저·미디어 예산·중복·SSRF 가드 테스트 자산 |

`POST /api/v1/ingest`(v0.26.3의 Ingest documents)로 사용자 정의 파이프라인을 문서에 적용하고, 파이프라인 문법은 버전 다중 지원(rc3)이다. `embedding_cache`·`parser_cache`·`llmcache`를 두어 재파싱·재임베딩·LLM 재호출 비용을 줄인다.

### F. Knowledge Compilation — 주장-증거 쌍으로 컴파일한다

README가 나열하는 산출물은 Wikis·Graphs·Trees·PageIndex·Mind Maps·Timelines·Skills 일곱이다. 사용자 가이드(`docs/guides/knowledge_compilation/`)의 템플릿 표는 다섯 종류를 설명한다.

| 템플릿 | 적합한 문서 | 무엇을 만드는가 |
| :--- | :--- | :--- |
| **Graph** | 인물·조직·제품 관계 | 엔터티와 관계의 지식 그래프, 엔터티·관계 유형·추출 규칙·전역 규칙 설정 |
| **Tree** | 주제·계층 정리 | 주제와 계층의 지식 트리, `tree/raptor.go` 계열 RAPTOR 요약 클러스터, 트리 잎 단위 재청킹 |
| **PageIndex** | 매뉴얼·사양서·보고서 | 원문 장·페이지 구조를 보존한 계층 인덱스 |
| **Mindmap** | 전체 문서 구조 파악 | 핵심 주제 중심의 마인드맵(배치 토큰 창·JSON 재시도 최대 3) |
| **Wiki** | 주제 간 연결이 많은 문서 | 상호 연결된 위키 페이지(문서 단위 생성 → **데이터셋 단위 병합**, 렉시컬·토픽 색인) |

`README`가 함께 적는 Timeline·Skills는 타임라인과 스킬 산출물이며, 코드의 컴파일 변형은 `structure`(그래프·하이퍼그래프·구조 투영)·`wiki`·`tree`·`mindmap` 네 실행기와 `page_index` 같은 구조 종류(`common/types.go`의 종류 사상: `mind_map`→mindmap, `page_index`→structure)로 구성된다. `internal/ingestion/component/knowledge_compiler/`는 `action_contract.go`·`chain.go`·`compile.go`·`evidence.go`·`graph.go`·`hypergraph.go`·`merge.go`·`prompt.go`·`review_carry.go`·`golden/metrics.go` 등을 갖는다.

`agent_native_database.md`가 정의하는 컴파일 규칙은 다음과 같다.

- **컴파일 템플릿** — 무엇을 뽑을지, 어떤 조직 구조와 생성 규칙을 쓸지. 전역 규칙(엔터티·관계 범위, 명명 규칙 등)과 템플릿별 설정을 갖는다. 재청킹 규칙("원문 순서를 보존하고 모든 원본 청크를 정확히 한 번씩 사용"하도록 요구)을 편집할 수 있다.
- **knowledge artifact** — 구조화 산출물. `Artifacts` 화면에서 **Wiki, Tree/PageIndex, Graph, Mind map**을 본다. 문서 단위 산출물(Graph·Tree·PageIndex·Mindmap)과 데이터셋 단위 산출물(Wiki 병합과 데이터셋 수준 Graph·Tree 등)이 구분되고, 데이터셋 수준 처리는 백그라운드로 별도 진행된다.
- **컴파일 노드** — 파이프라인의 Compiler 컴포넌트. 템플릿을 연결해 실행한다.
- **claim-evidence 쌍** — 컴파일의 단위: 정규화된 주장(claim), 원문 그대로의 증거 구간(verbatim evidence span), 원문 오프셋, 유효성 메타데이터. "**A claim without a locatable span is not stored.**" `navigate_structure`가 돌려주는 claim 행은 실증 인용·청크·`ref` 핸들을 함께 가진다: `- [claim] <statement> | Evidence: "<quote>" [chunks: c1] ref=3`.
- **두 버전 계보** — **파이프라인 버전**("이 문서가 어느 그래프에서 실행되는가")과 **컴파일 버전**("어떤 템플릿이 이 지식을 만들었는가")을 분리해 둘 다 기계적 메커니즘으로 취급한다.
- **검색 통합** — `POST /api/v1/retrieval`의 `include_knowledge_compilation`(기본 true)·`knowledge_compilation_scope`(`dataset` 기본·`document`·`all`)로 컴파일 청크를 검색 결과에 포함하고, 문서·메타데이터 필터를 주면 문서 산출물과 원본 청크가 선택 문서로 제한되며 데이터셋 산출물은 선택 문서를 `source_doc_ids`에 참조해야 한다. 중간 위키 행과 비활성 청크는 제외된다.
- **품질 검토 관점** — 가이드의 산출물별 검토 기준: Graph "엔터티 중복 여부, 관계 방향, 지원하지 않는 노드·엣지", Tree "계층 명확성, 같은 수준 노드의 추상화 수준, 요약 정확성", PageIndex "장 계층 보존, 사실·결론이 해당 장에서 왔는가", Mindmap "중심 주제 명확성, 가지 중복·교차, 노드 이름 간결성", Wiki "페이지 주제 타당성, 링크 유효성, 출처와 사실 일치".

### G. 근거 결정 모델(evidence gate) — "무엇을 보내지 않을지"를 정한다

`agent_native_database.md`는 "**Evidence gate.** A decision model that answers one question before generation: is this block of evidence sufficient to send? Its value is in deciding what not to send, not in ranking what to send"라고 정의한다. `internal/agentic_rag/decision_judge.go`가 이를 구현한다.

- 질문은 **관련성**(*relevance*)이다 — "Sufficiency asks whether the passage alone settles the question, which no answer-blind judge can decide — a multi-hop passage can be a necessary link without answering anything". 각 구절에 대해 영어 표현 **4개**("Is the provided evidence relevant to the question: %s?" 등)로 묻고 **평균**한다.
- 코드 주석에 따르면 보정된 운용점은 **0.80/0.71**이고, 문턱은 네 표현 평균에서 **0.15에서 0.30**(단일 표현 기준)으로 재보정됐다. 새 제공자를 쓸 때는 그 제공자에 맞는 평가 없이 이 운용점을 가정하면 안 된다고 문서화돼 있다.
- 다단계 실행에서는 최종 질문만 묻는 심사자가 필요한 연결 고리를 버린다("it lost 30% of the labelled evidence with no change in accuracy"). 그래서 **호출 단계 자신의 정보 요구(intent)와 전체 질문을 함께** 묻는다.
- 결정 모델 호출은 `decision_config.go`·`decision_failover.go`·`decision_breaker.go`(서킷 브레이커)로 감싸 장애·비용을 다룬다.

### H. 하이브리드 검색 정식화 — 키워드 0.7·벡터 0.3, 리랭크 정규화, 랭크 피처

전통 검색(채팅 어시스턴트·`/api/v1/retrieval`)의 점수는 용어 유사도와 벡터(또는 리랭크) 유사도의 가중 합이다(`internal/service/nlp/reranker.go`·`query_builder.go`).

$$
s_i = w_k \cdot t_i + w_v \cdot v_i, \qquad w_k + w_v = 1
$$

여기서 $t_i$는 질의 키워드와 청크 토큰의 용어 유사도, $v_i$는 질문 벡터와 청크 벡터의 코사인 유사도(또는 리랭크 점수)다.

- 기본 `keywords_similarity_weight`는 **0.7**, 벡터 가중은 $1 - 0.7 = 0.3$(채팅 세션 기본 `VectorSimilarityWeight: 0.3`). 두 가중치를 모두 주면 합이 1이어야 하며 아니면 오류다.
- $\mathrm{tsim}$은 질의 키워드(질문 분해 `Question(query, "qa", 0.6)`로 뽑은 키워드들)와 청크 토큰의 **TokenSimilarity**, $\mathrm{vsim}$은 질문 벡터와 청크 벡터의 **코사인 유사도**다.
- **리랭크 경로**(`RerankByModel`)는 $v_i$ 자리에 리랭커 점수 $m_i$를 넣는다: $s_i = w_k \cdot t_i + w_v \cdot m_i$. 리랭커 제공자마다 점수 스케일이 달라(Cohere·Jina·Voyage는 보정된 [0,1], NVIDIA는 음수까지 가능한 로짓) `NormalizeRerankScores`가 [0,1] 밖 점수만 min-max로 [0,1]에 사상하고, 퍼짐이 1e-3 미만인 배치는 클램프한다 — "보정되지 않은 로짓에 $w_v = 0.7$을 실으면 관련 청크가 순수 키워드 일치 아래로 가라앉는다".
- **랭크 피처** — `applyRankFeatureScores`가 모든 결과에 `tag_score × 10 + pagerank`를 더한다(태그 가중·페이지랭크 인프라).
- **기본값** — `similarity_threshold` 0.2, `knn_top_k` 1024, `knn_num_candidates`는 `max(2048, knn_top_k)`(Elasticsearch만), `rerank_candidates_count` 64, `page_size` 30. `top_k`는 `knn_top_k`의 폐기 별칭이다.
- **다중 회수·융합** — README는 "Multiple recall paired with fused re-ranking"을 내세운다. 키워드 일치가 하나도 없는 하이브리드 후보는 임계 하향 재시도 뒤에도 비면 dense-only 폴백 경로가 있다. 메타데이터 필터는 메타필터 엔진(`internal/engine/metafilter`, 메타데이터 인덱스 푸시다운)으로 내려가고, 문서 엔진별 연산자 패리티를 통합 테스트로 검증한다.

### I. 에이전틱 RAG — Progressive Agentic RAG(`smart-reasoning`)의 ReAct 루프

`conf/agentic_rag.yaml`의 기본 템플릿은 `id: smart-reasoning`, 이름 "Progressive Agentic RAG", 온도 **0.5**("pins 0.5 after the un-pinned model-default runs proved noisier than the exploration its sampling buys")이며 핵심 철학은 "**Evidence-First**: never rely on internal parametric knowledge for facts about the corpus — construct answers solely from data you retrieved and read"다. 실행은 `internal/agentic_rag/agent.go`가 Go 하네스 위에서 돌리는 ReAct 루프이고 기본 최대 반복은 `defaultMaxIterations = 120`이다.

| 도구 | 역할 |
| :--- | :--- |
| `grep_chunks` | 청크 내용에 대한 POSIX 정규식(대소문자 무시, `grep -E -i`식) 패턴 위치 찾기 — 항상 제공 |
| `search_bm25_chunks` | 어휘 회수: 키워드 질의 1–5개를 토큰화된 청크 필드의 BM25로 순위 |
| `search_semantic_chunks` | 의미 다리: 질의 1–5개를 **순수 벡터**로만 순위(키워드 레그 없음) |
| `search_chunks` | 하이브리드 검색(도구 레지스트리 공통) |
| `search_metadata` | 문서 메타데이터 셀렉터 — 조건에 맞는 `doc_ids`를 반환하며 자체 내용 검색은 안 함, 다른 도구의 `doc_scope`로 전달 |
| `list_chunks` | 깊은 읽기: 문서 하나의 `doc_id`와 1–20개 `chunk_ids`(+`number_neighbors`로 양옆 확장)로 원문 읽기 — 코퍼스 주장의 권위 있는 출처 |
| `navigate_tree` | 컴파일 내비게이션 라우터: 질의로 데이터셋 컴파일 트리를 순위 매겨 `doc_ids`와 개요 반환 |
| `navigate_structure` | 문서 하나의 컴파일 구조 드릴다운: 개요 + 질의에 맞는 claim 행(실증 인용·청크·`ref` 핸들) 반환 |
| `graph_explore`·`graph_doc_outline` | 컴파일 그래프 탐색·문서 단위 엔터티·관계 개요 |
| `search_ontology`·`traverse_ontology` | 지식층(온톨로지) 타입 조회·속성 따라가기 — 모델은 무엇을 볼지만 정하고 어느 모델·범위 아래인지는 실행 문맥이 정한다 |
| `think`·`todo_write` | 상태 없는 사고 도구, 다단계 연구 할 일 추적 |
| `run_javascript` | 이미 회수한 데이터에 대한 ES 5.1 샌드박스 산술·JSON 가공(코퍼스·네트워크 접근 불가) |
| `web_search` | 대화에 검색 제공자가 있을 때만 추가. 스니펫은 단서이고 코퍼스 증거가 아니다 |

프롬프트가 규정하는 작업 순서는 (1) 구성된 데이터셋을 먼저 검색하고, (2) "**Navigate before you scan**" — `navigate_tree` → `navigate_structure`로 claim이 돌아오면 그것을 완성된 증거로 인용하고 재독하지 않으며, (3) 청크 스니펫은 위치를 알려 줄 뿐 증명하지 못하므로 회수한 문서는 `list_chunks`로 깊게 읽고, (4) 검색했는데 읽지 않은 결과는 없었던 것으로 취급하며 빈 결과면 더 짧고 희귀한 말로 바꿔 다시 찾고, (5) 증거가 답을 만들면 멈춘다는 것이다. 정확한 수치는 원문 정밀도로 쓰고, 단위·나이·날짜 계산 규칙도 프롬프트에 못박혀 있다.

### J. 기계적 출처 — EvidenceRegistry, `[ID:n]`, claim `ref`

- **EvidenceRegistry**(`evidence_registry.go`)가 모델에게 보여 준 구절마다 **처음 보인 순서대로** `[ID:n]` 핸들을 부여한다. 같은 구절이 두 번 오면 첫 번호를 유지하고, 같은 텍스트를 다시 보낼 때는 본문을 재전송하지 않는다("a ReAct loop re-fetches").
- 모델은 코퍼스·웹 근거 문장마다 도구가 찍어 준 `ref` 값을 `[ID:n]`으로 써야 하고, `navigate_structure`의 claim 행은 `ref=n`으로 끝난다. 파이프라인이 이 핸들을 UI가 렌더하는 번호 인용 마커로 바꾼다("Provenance is mechanical").
- **naive 경로와의 대비** — `citations.go` 주석은 전통 파이프라인이 `[ID:N]` 마커를 "프롬프트로 모델에게 부탁"하고 "임베딩 유사도로 어느 청크에서 왔는지 추측(InsertCitations)"하는 두 확률적 방법으로 얻는다고 적는다. 에이전틱 산출물은 `chunk_id: <id>` 출처 필드를 정규식으로 뽑아 참조 페이로드 순서로 번호를 매기고, 해석 못 하는 인용은 숨기지 않고 남긴다.
- **근거 부족 응답 규칙** — 검색한 코퍼스·웹 증거에 답이 없으면 없다고 말하고 무엇을 검색했는지 밝히며, 세계 지식으로 특정 엔터티·날짜·숫자를 지어내지 않는다. 가까운 수치가 있으면 가정을 명시하고 확정한다.

### K. Go 하네스 — Pregel식 BSP 그래프 엔진과 에이전트 개발 키트

`internal/harness/README.md`가 3계층을 설명한다.

1. **그래프 엔진(`graphengine`)** — 상태 그래프(StateGraph)에 노드·엣지·조건부 엣지·노드 트리거 모드를 정의하고 컴파일해 실행하는 **Pregel 스타일 BSP(bulk-synchronous parallel)** 엔진. 채널·체크포인터 인터페이스·에러 처리를 갖는다.
2. **Agent Development Kit(`agentcore`)** — 그래프 위에 ReAct 에이전트·미들웨어 시스템·워크플로 에이전트·러너·`SubAgentMiddleware`·이벤트 시스템을 얹는다.
3. **푸시 기반 AgentLoop** — 구독·이벤트 주도 루프.

공통 기능: **체크포인트·재개**, **인터럽트(휴먼 인-더-루프)**, 취소 시스템, OpenTelemetry 관측, **이벤트 소싱과 리플레이**, 평가 루프. 이 하네스가 에이전틱 RAG 에이전트와 워크플로 캔버스·에이전트 런타임의 기반이다.

### L. 에이전트·워크플로·MCP·메모리

- **워크플로 캔버스** — `internal/agent/component` 125개 계열 컴포넌트, `internal/agent/templates`의 JSON 템플릿 17개(`deep_research`·`text2sql_data_expert`·`customer_feedback_dispatcher`·`trip_planner`·`reflective_academic_paper_generator`·`market_seo_article_writer`·`stock_market_research_assistant`·`web_search_assistant` 등). v1.0.0-rc3에서 `Categorize` 컴포넌트 추가.
- **MCP 서버** — `internal/mcp/tools.json`의 도구 3개: `ragflow_retrieval`(데이터셋 검색), `ragflow_list_datasets`, `ragflow_list_chats`. HTTP 엔드포인트 `/api/v1/mcp`(기본 `http://127.0.0.1:9380/api/v1/mcp`, `Authorization: Bearer $RAGFLOW_API_KEY`).
- **OpenAI 호환 API** — `POST /api/v1/openai/{chat_id}/chat/completions`(채팅), `POST /api/v1/agents/chat/completions`(에이전트, 본문 `"openai-compatible": true`), 네이티브 `POST /api/v1/chat/completions`·`/api/v1/agents/chat/completions`.
- **메모리** — `MEMORY MANAGEMENT` API: Memory 생성·수정·목록·설정, 메시지 목록·추가·잊기·상태 변경·검색, **memory consolidation** 조회·트리거. `agent_context_engine.md`는 "Memory is a close sibling to RAG, but focused on a temporal stream of data"로 지식(RAG)과 기억(대화 스트림)을 구분한다. 검색은 `memory_retrieval.go`·`memory_rerank.go`·`memory_query_analysis.go`, 사실 추적은 `memory_fact_trace.go`가 맡는다.
- **에이전트 스킬 플러그인** — `.agents/plugins/marketplace.json`이 `plugins/ragflow`를 등록하고, 스킬 3개(`ragflow-deploy`·`ragflow-mcp`·`ragflow-python-sdk`)와 `.mcp.json`(HTTP, `RAGFLOW_API_KEY` 환경변수)을 포함한다.
- **데이터 소스 동기화** — BigQuery·WebDAV·Sitemap·Azure DevOps 등 커넥터와 증분 동기화·체크포인트·정리(`prune_runner`)를 `internal/syncer/`가 맡는다.

### M. 귀납적 편향과 설계 철학

- **원문과 파생의 분리.** 원문은 절대 덮어쓰지 않고, 산출물은 읽기 전용이며 원문 구간으로 되돌아갈 수 있어야 한다("A claim without a locatable span is not stored").
- **컴파일은 질의 무관.** 이해를 질의 시점에서 색인 시점으로 옮기고, 한 번 컴파일한 산출물을 여러 질의·세션·산출물에 재사용한다.
- **구조보다 증거.** "Structure organizes; evidence supplies" — 구조 산출물이 정확도를 올린다는 주장을 하지 않고, 잎에 claim-evidence 쌍을 둔다.
- **벡터 인덱스를 기본으로 두지 않는다.** "Inside a harness, a dense leg added no signal the loop lacked, and in our runs it lowered accuracy." 하네스 구성에는 BM25·grep·컴파일 산출물이 우선이다.
- **하네스 비종속.** RAGFlow의 하네스는 참조 구현이고, "the database serves any harness that can call its tools"(LangGraph·커스텀 루프 포함).
- **정직한 부정 결과.** PageIndex 개요의 규모 확장 시 악화, 밀집 레그의 정확도 하락을 문서에 기록한다.
- **근거 우선 프롬프트.** 코퍼스가 세계 지식과 충돌해도 코퍼스가 권위다. 도구 이름·ID·매개변수를 사용자에게 노출하지 않는다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2026-12-30 11:10–11:30 KST)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 96,714 / 11,857 / 364 | 생성 / 최근 push | 2023-12-12 / 2026-12-30 (약 1,114일) |
| Open issues | 1,004 | 커밋 / 기여자 | 12,249 / 1,118 |
| 최신 릴리스 | v1.1.0 (12-07) | 직전 릴리스 | v1.0.0 (11-06)·v1.0.0-rc3 (10-30) |
| 저장소 크기 | 221,351 KB | Go 모듈 | `ragflow`, Go 1.27.4 |
| Go | 4,402파일 1,368,130줄 | Go 테스트 | 2,422파일 17,948 함수 |
| 웹 프런트엔드 | 2,542파일 | 문서 | 143파일 |
| 모델 제공자 / 모델 | 112 / 1,065 | MCP 도구 | 3 |
| SDK | `ragflow-sdk` 1.1.0 | 라이선스 | Apache-2.0 |

### B. 자체 보고 정량 결과(문서 인용, 독립 검증 아님)

`docs/basics/agent_native_database.md`가 보고하는 수치다. 이 작업에서 실험을 재실행하지 않았으므로 독립 검증이 아니며, 벤치마크 조건·모델·프롬프트는 논문(arXiv:2610.41172)과 문서를 참조해야 한다.

| 주장 | 보고 값 | 조건·비고 |
| :--- | :--- | :--- |
| 하네스만으로(컴파일·벡터 인덱스 없이) | BrowseComp-Plus **85%**, FRAMES **91%** | BM25·grep·MiniMax M3, "in our runs" |
| 충분한 증거일 때 질의 토큰 절감 | **−91%** | claim-evidence 잎을 가진 내비게이션 트리 |
| 불충분할 때 토큰 증가 | **+1.9%** | 같은 트리 |
| 평균 토큰 감소 | **−38%** | 위 두 경우의 평균 |
| 손익분기 충분성 비율 | **2%** | 비대칭 경제성에서 계산 |
| FRAMES 측정 충분성 비율 | 약 **43%** | "near 43%" |
| 구조만의 정확도 효과 | 감지 불가 | 요약 트리·PageIndex 개요·위키·그래프, FRAMES에서; PageIndex 개요는 규모 확장 시 악화 |
| 하네스 안의 밀집 레그 | 정확도 하락 | "added no signal the loop lacked" |
| 최종 질문만 묻는 심사자 | 라벨 증거의 **30%** 상실 | 정확도 변화 없이 |
| 결정 모델 보정 운용점 | **0.80/0.71** → 문턱 0.30 | 코드 주석(4표현 평균 0.15 → 단일 표현 0.30) |

### C. 같은 문제를 다루는 아카이브 프로젝트와의 위치

| 시스템 | 정체 | 배포·무게 | 청킹·문서 이해 | 지식 구조 | 검색·인용 | 라이선스 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RAGFlow** | 에이전트 네이티브 DB(컨텍스트 공급 계층) | Docker 스택(4코어·16 GB·50 GB 권장), 단일 프로세스 모드 | DeepDoc(레이아웃·OCR·표 구조) + 템플릿 청커 10종 + Vision 파서 | Knowledge Compilation(Wiki·Graph·Tree·PageIndex·Mindmap 외) | 하이브리드 + 리랭크 정규화 + 에이전틱 RAG + `[ID:n]` 기계적 인용 | Apache-2.0 |
| `Marker-Inc-Korea/AutoRAG`(아카이브 `llm/`) | 온디바이스 자기 진화형 로컬 RAG(사서 에이전트) | Node 24/Bun 1.2·8 GB RAM·Docker 없음 | kordoc·PDF.js·HWP/HWPX·메일·채팅 연합 | SPLADE+dense+LTR+Query-LoRA(구조 산출물 없음) | EvidenceLedger·측정 위치·Jev 판정(결정 모델 필수) | Apache-2.0 |
| `tobi/qmd`(아카이브 `skills/`) | 로컬 마크다운 하이브리드 검색 엔진 | Node 22/Bun, GGUF 3모델 약 2 GB, SQLite | 마크다운 구조 경계·AST 청킹 | 컨텍스트 트리·메타데이터(컴파일 없음) | BM25+sqlite-vec+GGUF 리랭크+RRF 블렌딩 | MIT |
| `HKUDS/LightRAG`(아카이브 `graph/`) | 이중 수준 그래프 RAG | 파이썬 인덱스 구축, LLM API | 청크→엔터티·관계 그래프 | 지식 그래프(단일 산출물) | 그래프+벡터 이중 수준 | MIT |
| `microsoft/graphrag`(아카이브 `graph/`) | 커뮤니티 그래프 RAG | 파이프라인 구축, LLM API | 청크→엔티티·커뮤니티 요약 | Leiden 커뮤니티 그래프 | 커뮤니티·엔티티 그래프 | MIT |
| PageIndex·RAG-Anything(AutoRAG 벤치 비교군) | 트리 추론 검색·멀티모달 RAG | — | — | 트리 | — | — |
| AnythingLLM 등 중앙 RAG 플랫폼(개념) | 중앙 RAG UI | 볼트·Docker | 기본 파서 | 볼트·임베딩 | 하이브리드 | 오픈소스/부분 |

RAGFlow의 위치는 "**RAG 엔진 + 지식 컴파일 + 에이전트 하네스 + 거버넌스**를 한 배포판에 넣은 무거운 기준점"이다. AutoRAG·qmd가 개인 기기에서 가볍게 검색·적응하는 쪽이라면, RAGFlow는 기업·대규모 문서 집합에서 구조화된 산출물과 기계적 출처를 만드는 쪽이다. 그래프 RAG(LightRAG·GraphRAG)와 비교하면 RAGFlow의 컴파일은 그래프 하나가 아니라 위키·트리·PageIndex·마인드맵을 같은 파이프라인에서 만들고, 회수 도구·근거 게이트·인용 핸들까지 계약화한다.

### D. 정량적으로 측정되는 것과 아닌 것

- **저장소에서 직접 확인한 것**: 파일·줄·테스트·릴리스·커밋·기여자 수, 제공자·모델 카탈로그(112/1,065), MCP 도구 3개, 워크플로 템플릿 17개·컴포넌트 125계열, 상수(`defaultMaxIterations = 120`, 운용점 0.80/0.71, 재보정 문턱 0.30, `keywords_similarity_weight` 기본 0.7, `similarity_threshold` 0.2, `knn_top_k` 1024, `knn_num_candidates` `max(2048, knn_top_k)`, `rerank_candidates_count` 64, `page_size` 30, 템플릿 온도 0.5, `mindmapJSONRetryMax = 3`), DeepDoc 가중치 목록(`det.ort`·`layout.ort`·`tsr.ort`·`rec.ort`·`ocr.res`), 의존성·Go 버전·SDK 버전.
- **문서가 보고한 수치(자체 보고)**: 위 B표의 BrowseComp-Plus 85%·FRAMES 91%·토큰 절감 −91%/+1.9%/−38%·손익분기 2%·충분성 43%·심사자 30% 상실. 논문 arXiv:2610.41172가 원 출처로 링크된다. 이 작업에서 독립 재현하지 않았다.
- **문서 내 표현 차이**: README는 컴파일 산출물로 Wikis·Graphs·Trees·PageIndex·Mind Maps·**Timelines·Skills** 일곱을 나열하지만, 사용자 가이드 템플릿 표는 Graph·Tree·PageIndex·Mindmap·Wiki **다섯**을 설명한다. 코드의 컴파일 변형은 structure·wiki·tree·mindmap 네 실행기이고 `page_index`는 structure 계열로 사상된다 — 문서 버전에 따라 산출물 이름·수가 다를 수 있다.
- **측정하지 않은 것**: 이 저장소의 벤치마크를 재실행한 결과, 한국어 문서에서 DeepDoc·청커 템플릿별 파싱·회수 품질, 16 GB RAM 권장 구성의 실제 메모리·지연·동시성 한계, 임베딩·리랭크·결정 모델의 비용 곡선, 컴파일 산출물 생성 시간·LLM 토큰 비용.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 배포·자원·업그레이드

- **무거운 스택.** Docker Compose로 RAGFlow 컨테이너 + MySQL + Elasticsearch + MinIO + NATS + Kvrocks를 띄운다. 권장 시작 구성이 **4코어·16 GB RAM·50 GB 디스크**이고, Elasticsearch는 호스트 `vm.max_map_count >= 262144`를 요구한다. v1.1.0의 단일 프로세스 모드가 이를 줄이지만 의존 서비스 자체가 사라지는 것은 아니다.
- **소스 빌드 장벽.** Go 1.27.4·Clang 20·LLD 20·CMake 4 이상·PCRE2 개발 파일과 CGO·정적 라이브러리가 필요하고, `download_dev_deps.py`가 pdfium·office_oxide·onnxruntime 패치 빌드·DeepDoc `.ort` 가중치·토크나이저 자산을 내려받는다. 오픈소스 1.0에서 **DeepDoc은 CPU 추론만** 지원한다(rc1 알려진 문제, 릴리스 노트).
- **비가역 업그레이드.** v0.27.2 → v1.0.0-rc1 데이터 마이그레이션은 자동이지만 되돌릴 수 없다. 백업 없이 올리면 복구 경로가 없다. 폐기 API 별칭은 1.0에서 오류가 나고, Python SDK만 호환된다. v1.0.0-rc1에서 **로컬 샌드박스가 더 이상 지원되지 않는다**.
- **거대한 변동 폭.** 2023-12 생성 후 12,249커밋·기여자 1,118명, 열린 이슈 **1,004개**. 최신 커밋이 12-29이고 릴리스 v1.1.0(12-07) 이후에도 계속 push된다. 기능·설정 키(`parse_type`·`parser_id`, `top_k`→`knn_top_k` 폐기 등)·문서가 빠르게 바뀐다.

### B. 지식 컴파일·검색의 구조적 한계

- **컴파일 비용과 지연.** 컴파일은 LLM 분석으로 문서·데이터셋 단위 산출물(Wiki·Graph·Tree·PageIndex·Mindmap)을 만든다. 문서 파싱과 데이터셋 수준 산출물 처리는 별도로 진행되고 Wiki 생성·병합은 더 늦게 끝난다 — 가이드는 "파싱 직후 산출물이 없다고 파이프라인 실패가 아니다"라며 대표 문서 소수로 먼저 품질을 확인하라고 권한다. 파이프라인에 속도 제한(v0.27.2, PR #19156)이 걸릴 정도로 비용이 크다.
- **컴파일의 효익은 조건부.** 문서 스스로 "충분한 증거일 때 −91%, 불충분할 때 +1.9%"의 비대칭과 "구조만으로는 정확도 이득이 감지되지 않았다", "PageIndex 개요는 규모 확장 시 악화"라고 밝힌다. 충분성 비율이 2% 아래인 코퍼스·하네스에서는 컴파일이 손해다. 컴파일이 없어도 BM25·grep 하네스가 이미 85%/91%를 낸다는 자체 수치도 이 기능의 기대치를 조정한다.
- **에이전틱 루프의 비용·반복.** 기본 최대 120스텝의 ReAct 루프는 같은 문서를 다시 읽거나 질의를 반복할 수 있다. `EvidenceRegistry`가 같은 텍스트 재전송을 줄이지만, 토큰·시간·결정 모델 호출은 질문 난이도에 비례한다.
- **결정 모델 보정의 제공자 종속.** 운용점 0.80/0.71과 문턱 0.30은 특정 결정 모델·질문 세트에 맞춰 보정된 값이고, 코드 주석은 "새 제공자는 자기 평가 없이 이 운용점을 가정하면 안 된다"고 경고한다. 결정 모델이 없거나 실패하면 필터가 다르게 동작한다(서킷 브레이커·폴백 경로).
- **인용 계약의 경계.** 에이전틱 경로는 모델이 **보여 준 구절**에만 `[ID:n]`을 붙일 수 있고, 전통(naive) 경로의 인용은 프롬프트 요청과 임베딩 유사도 추측이라는 확률적 방법에 의존한다. `navigate_structure` claim은 `ref` 핸들이 있어야 인용이 성립하며, 해석 못 하는 인용은 남는다(조용히 사라지지 않지만 사용자에게 보인다).
- **검색 가중치·필터의 의미론.** 기본 키워드 0.7·벡터 0.3은 문서·질의 유형에 따라 최적값이 다르고, 리랭크 점수의 스케일 차이를 정규화하지만 리랭커 자체 품질에 종속된다. 필터 적합 벡터가 많으면 오버페치·사후 필터이고, 컴파일 청크 포함·범위는 기본값(`include_knowledge_compilation: true`, scope `dataset`)을 이해해야 기대와 맞는다. `top_k` 같은 폐기 별칭과 새 키를 섞으면 우선순위(`knn_top_k` 우선)에 따라 다른 결과가 난다.

### C. 보안·운영·거버넌스

- **기본 비밀번호 경고.** `docker/.env` 첫 주석이 "SECURITY WARNING: DO NOT DEPLOY WITH DEFAULT PASSWORDS"라며 ELASTIC_PASSWORD·MYSQL_PASSWORD·MINIO_PASSWORD 등 모든 비밀번호를 강한 값으로 바꾸라고 요구한다. 기본값으로 외부에 노출하면 치명적이다.
- **MCP·HTTP 인증.** MCP HTTP는 `RAGFLOW_API_KEY` 베어러 토큰에 의존한다. OpenAI 호환 엔드포인트는 채팅/에이전트 ID가 경로·본문에 있고 1.0에서 경로가 바뀌었다(구 `agents_openai/{agent_id}/...` 미제공).
- **에이전트 도구의 권한·격리.** `run_javascript`는 코퍼스·네트워크에 못 닿는 ES 5.1 샌드박스이고, `list_chunks`·`grep_chunks`는 읽기 도구지만 에이전트가 워크플로 캔버스에서 코드 실행·외부 호출 도구를 붙일 수 있다. 로컬 샌드박스가 오픈소스 1.0에서 제거됐으므로 임의 코드 실행이 필요한 워크플로는 격리를 별도로 설계해야 한다.
- **웹·외부 데이터 소스 수집.** Sitemap·BigQuery·WebDAV·웹 검색 등 외부 입력은 프롬프트 주입·오염 경로가 된다. 에이전틱 프롬프트는 "web snippet is a lead, not corpus evidence"라며 코퍼스와 웹을 분리하라고 요구하지만, 외부 문서를 그대로 컴파일하면 오염이 산출물에 들어갈 수 있다.
- **문서·코드 명명 혼란.** 구 GraphRAG·RAPTOR는 폐기됐지만 생성물은 검색 가능하고, 새 컴파일 산출물 이름(Graph·Tree·PageIndex·Mindmap·Wiki·Timeline·Skills)은 UI·문서·코드에서 서로 다른 부분집합으로 나타난다. 산출물 종류를 코드·버전으로 확인해야 한다.
- **모델 카탈로그·제공자 변동.** 제공자 112개·모델 1,065개가 한 파일에 있고 자주 추가·정리된다. 모델명·제공자별 온도·파라미터 처리(예: Kimi K3 온도 수정)가 릴리스마다 바뀌므로 재현 시 버전 고정이 필요하다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

- **Docker 배포(권장 시작점)**: Docker `>=24.0.0`, Compose `>=v2.26.1`, 4코어·16 GB RAM·50 GB 디스크. 기본 HTTP 80, API 9380, Admin 9381. 의존 서비스: MySQL(기본 메타데이터), Elasticsearch(기본 문서 엔진), MinIO, NATS, Kvrocks.
- **소스 실행**: Go 1.27.4, Clang 20, LLD 20, CMake `>=4.0`, PCRE2 개발 파일. `uv run tools/scripts/download_dev_deps.py`로 네이티브 라이브러리·DeepDoc 모델·토크나이저 자산 준비(기본 `~/ragflow-native-libs`·`deps/`), `DEEPDOC_MODEL_DIR`로 경로 지정 가능.
- **설정**: `conf/service_conf.yaml`(서비스 포트·주소), `docker/.env`(`DOC_ENGINE`·`DB_TYPE`·`DEVICE`·비밀번호·포트·모델 이미지 소스), `conf/agentic_rag.yaml`(에이전트 템플릿 — 파일 mtime이 바뀌면 다음 실행부터 재로드, `AGENTIC_RAG_CONFIG`로 경로 변경).
- **모델**: 로그인 후 모델 제공자 페이지에서 LLM·임베딩·리랭커(모델명·서비스 주소·API 키)를 추가한다. `conf/llm_factories.json`에 112개 제공자·1,065개 모델이 선언돼 있다.
- **SDK**: `ragflow-sdk` 1.1.0(Python `>=3.13,<3.14`, `requests`·`beartype`).

### B. 설치·실행 커맨드

```bash
# Docker 배포
git clone https://github.com/infiniflow/ragflow.git
cd ragflow/docker
git checkout v1.1.0
sudo sysctl -w vm.max_map_count=262144          # Elasticsearch 사용 시
docker compose -f docker-compose.yml up -d      # 진입점이 DB 마이그레이션 수행
curl -f http://localhost/api/v1/system/healthz  # HTTP 200이면 준비 완료
docker logs --tail 50 ragflow-cpu               # 실패 시 로그
```

```bash
# 소스 실행 (개발·디버깅)
uv run tools/scripts/download_dev_deps.py
./build.sh --all
docker compose --env-file docker/.env -f docker/docker-compose-base.yml up -d --wait es01 mysql minio nats kvrocks
./bin/ragflow_server                            # Admin 9381 · API 9380 (요청에 따라 ENV로 덮어쓰기)
./bin/ragflow_server --help
curl -f http://127.0.0.1:9380/api/v1/system/healthz

# 프런트엔드 개발(선택)
cd web && npm install
```

```bash
# 검색(하이브리드) — 기본 키워드 0.7·벡터 0.3, 임계 0.2
curl --request POST --url http://{address}/api/v1/retrieval \
     --header 'Content-Type: application/json' \
     --header 'Authorization: Bearer <YOUR_API_KEY>' \
     --data '{
       "question": "What is advantage of ragflow?",
       "dataset_ids": ["<DATASET_ID>"],
       "knn_top_k": 1024,
       "knn_num_candidates": 2048,
       "rerank_candidates_count": 64,
       "similarity_threshold": 0.2,
       "keywords_similarity_weight": 0.7,
       "include_knowledge_compilation": true,
       "knowledge_compilation_scope": "dataset",
       "metadata_condition": {"logic": "and", "conditions": [
         {"name": "author", "comparison_operator": "=", "value": "Toby"}
       ]}
     }'

# OpenAI 호환 채팅·에이전트
# POST /api/v1/openai/{chat_id}/chat/completions
# POST /api/v1/agents/chat/completions  (본문 "openai-compatible": true)
```

```python
# 파이썬 SDK (ragflow-sdk 1.1.0)
from ragflow_sdk import RAGFlow
rag_object = RAGFlow(api_key="<YOUR_API_KEY>", base_url="http://127.0.0.1")
# 데이터셋·문서·청크·검색·채팅·에이전트·메모리 API는 docs/references/python_api_reference.md 참조
```

```json
// MCP 클라이언트 설정 (플러그인 plugins/ragflow/.mcp.json 과 동일)
{
  "mcpServers": {
    "ragflow": {
      "type": "http",
      "url": "http://127.0.0.1:9380/api/v1/mcp",
      "headers": { "Authorization": "Bearer ${RAGFLOW_API_KEY}" }
    }
  }
}
```

```bash
# 테스트(소스 체크아웃)
go test ./internal/... ./cmd/...     # Go 테스트 파일 2,422개·Test 함수 17,948개
# 에이전트 템플릿 파일 지정(반복 실험용)
export AGENTIC_RAG_CONFIG=/path/to/agentic_rag.yaml
```

### C. 재현·연구 활용 포인트

- **문맥 공급 계층의 설계 패턴.** claim-evidence 쌍(정규화된 주장 + 원문 구간 + 오프셋 + 유효성), "위치를 찾을 수 없는 claim은 저장하지 않는다", 원문·파생 채널 분리, 파이프라인 버전과 컴파일 버전의 분리는 RAG·에이전트 문맥 연구에서 그대로 비교·인용할 수 있는 명세다.
- **근거 게이트의 재현 실험.** 관련성 질문 4표현 평균·운용점 0.80/0.71·문턱 0.30·단계별 intent 병기(최종 질문만 물을 때 라벨 증거 30% 상실)는 "무엇을 보내지 않을지 결정하는 모델"이라는 문제 설정과 함께 실험 설계의 출발점이 된다. 새 결정 모델·한국어 질문에서 운용점을 다시 보정해야 한다는 경고가 이미 코드에 있다.
- **하이브리드·리랭크 정규화 기준선.** $\mathrm{sim} = w_k \mathrm{tsim} + w_v \mathrm{vsim}$(0.7/0.3), 리랭커 로짓 min-max 정규화, `tag_score×10 + pagerank` 랭크 피처, `knn_top_k`·후보 64 기본값은 재현 가능한 파라미터다.
- **기계적 인용과 핸들 설계.** `EvidenceRegistry`의 "처음 보인 순서 고정·같은 텍스트 첫 번호 유지·재전송 생략"과 `chunk_id:` 정규식 추출 후 참조 페이로드 순서로 번호 매기기는 인용 환각을 하네스 수준에서 줄이는 참고 사례다.
- **에이전트 도구 표면의 최소 권한.** 모델이 "무엇을 볼지"만 정하고 "어느 모델·범위 아래"는 실행 문맥이 정하는 온톨로지 도구 바인딩, 읽기 전용 `list_chunks`·`grep_chunks`, 네트워크 없는 `run_javascript` 샌드박스는 도구 권한 설계 사례로 유용하다.
- **부정 결과와 평가 설계.** "구조만으로 정확도 이득 없음", "PageIndex 개요 규모 확장 시 악화", "하네스 안 밀집 레그 정확도 하락"은 문맥 컴파일 평가에서 무엇을 대조군으로 둬야 하는지(컴파일 유무, 벡터 레그 유무, 하네스 구성) 보여 준다.
- **재현 시 주의.** 버전 태그(v1.1.0)와 Go·SDK 버전을 고정하고, Docker 기본 비밀번호를 바꾸며, `vm.max_map_count`·메모리 권장치를 맞춘다. 문서 수치(BrowseComp-Plus 85%·FRAMES 91%·토큰 절감)는 자체 보고이므로 논문 arXiv:2610.41172의 조건을 확인하고, 컴파일 산출물은 데이터셋 수준 백그라운드 처리가 끝난 뒤에 평가한다. 문서와 코드의 산출물 목록·이름 차이를 버전별로 대조한다.
