# 🕸️ Ontology Anything (gogoymh/ontology-anything): 모든 데이터를 출처 있는 온톨로지로 바꾸는 Rust 엔진 — 원문 인용이 없으면 버리는 Proof-before-output·17전략·한국어(HWP·KLUE-NER)·무인증 로컬 서비스

- **Repository**: [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) · [docs/how-it-works.md](https://github.com/gogoymh/ontology-anything/blob/main/docs/how-it-works.md) · [docs/benchmarks.md](https://github.com/gogoymh/ontology-anything/blob/main/docs/benchmarks.md) · [docs/api.md](https://github.com/gogoymh/ontology-anything/blob/main/docs/api.md) · [docs/schemas.md](https://github.com/gogoymh/ontology-anything/blob/main/docs/schemas.md) · [docs/output-formats.md](https://github.com/gogoymh/ontology-anything/blob/main/docs/output-formats.md) · [docs/extending.md](https://github.com/gogoymh/ontology-anything/blob/main/docs/extending.md) · [docs/agents.md](https://github.com/gogoymh/ontology-anything/blob/main/docs/agents.md) · [docs/integrations.md](https://github.com/gogoymh/ontology-anything/blob/main/docs/integrations.md) · [docs/inputs.md](https://github.com/gogoymh/ontology-anything/blob/main/docs/inputs.md) · [docs/development.md](https://github.com/gogoymh/ontology-anything/blob/main/docs/development.md) · [CHANGELOG.md](https://github.com/gogoymh/ontology-anything/blob/main/CHANGELOG.md) · [릴리스 v0.2.0](https://github.com/gogoymh/ontology-anything/releases/tag/v0.2.0) · 자매 저장소 [meta-ontology-lean](https://github.com/gogoymh/meta-ontology-lean)·[auto-ontology-mcp](https://github.com/gogoymh/auto-ontology-mcp)
- **Stars**: ⭐ 2,004 (forks 225, watchers 7, open issues 4, created 2026-12-06 03:33 UTC, last push 2026-12-28 13:01 UTC, 기본 브랜치 `main`, 저장소 크기 50,386 KB, topics `ai-agents`·`entity-extraction`·`grpc`·`information-extraction`·`json-ld`·`knowledge-graph`·`llm`·`mcp`·`multimodal`·`ontology`·`rag`·`rust`·`yuniverse`, homepage [goyodrive.com](https://goyodrive.com/)), 누적 커밋 **652개**, 기여자 `gogoymh` 639·`dante01yoon` 5·`MaxGSEO` 2·`nickgogerty` 2·`NiklasUllmann`·`Ostrzyciel`·`preconquer`·`Bernardstanislas` 각 1, GitHub Release **2개**(`v0.2.0` 2026-12-28, `v0.1.0` 2026-12-13, 각 6자산 = 5타깃 바이너리+`SHA256SUMS.txt`), 태그 `v0.2.0`·`v0.1.0`, 브랜치 3개(`main`+`preconquer-*` 2), GitHub 언어 **Rust 9.38 MB**·Python 477.7 KB·HTML 117.6 KB·Shell 43.1 KB·Swift 828 B·Dockerfile 688 B, **Apache-2.0**, 2027-01-02 13:30~14:00 KST `gh api`·`--depth 1` 클론·이슈 API 실측
- **Category**: `Graph` / Knowledge Graph · Ontology Extraction · Provenance & Evidence Verification · Multimodal Document Understanding · Rust Service(CLI/HTTP/gRPC)
- **Project**: **Minhyeong Yu**(`gogoymh`, Goyo Drive, 소개 "AI Researcher & Founder")가 만든 **모든 데이터를 검증된 온톨로지로 바꾸는 엔진**이다. "명사적 온톨로지 삼부작(Ontology Trilogy)"의 **제I장**으로, II장 [Meta Ontology Lean](https://github.com/gogoymh/meta-ontology-lean)(Lean으로 집단 간 온톨로지 매핑을 검사, MIT, ⭐101, 2026-12-12 생성)과 III장 [Auto Ontology MCP](https://github.com/gogoymh/auto-ontology-mcp)(온톨로지·사실 저장소를 AI 비서가 확인된 SQL·검색으로 질의, Apache-2.0, ⭐677, 2026-11-06 생성)과 서로의 산출물을 읽어 하나의 루프로 돈다. 인용(CITATION.cff)은 `Yu, Minhyeong. Ontology Anything, 2026-12-28, version 0.2.0`. HWP 리더는 한컴이 공개한 HWP 문서 파일 형식 문서를 참고해 직접 구현했다고 밝힌다.
- **License / Runtime**: **Apache-2.0**(상업 이용 허용). Rust 2021, Cargo 워크스페이스 `ontology-anything` + `crates/oa-convert`·`oa-charset`·`oa-names`, 기본 feature `documents`(= `oa-convert`). `cargo install --git ...` 또는 릴리스 바이너리 5종(x86_64/aarch64 Linux·macOS, x86_64 Windows), `Dockerfile`은 `ffmpeg`를 포함하고 서버를 띄운다. 비디오는 `ffmpeg`가 PATH에 있어야 한다. 모델은 OpenRouter(기본 `google/gemini-3-flash-preview` LLM/VLM + TypeSafe `jev-1.14` 결정 모델) 또는 **로컬 Ollama·OpenAI 호환 서버**(키 불요).
- **Key Themes**: **Proof before output** — 모델이 말한 사실은 Rust가 인용문을 원문에서 찾아야 남고 아니면 `held`, 모든 사실에 출처(PDF 쪽·슬라이드·셀·줄·JSON Pointer·프레임·타임스탬프), **0회 모델 호출 경로**(표·레코드·코드·채팅·로그·캘린더·미디어 태그), 가장 싼 증명 경로로 보내는 **라우팅 사다리**, 17개 내장 전략(기본 `grounded_v17`), 스키마 유도·9가지 스키마 형식·평문 영어 스키마, 7가지 출력 형식과 `--loss-report`, BLAKE3 캐시, 세마포어 배압 `429`, 512 MB 비동기 작업, 스키마 주도 모드(`strict`·`hybrid`·`auto`·`open`)와 `--check-direction`, 0.000% UFR(지원되지 않는 사실), dev/test/held-out 3분할 평가와 오프라인 카세트 재생

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

온톨로지는 한 도메인이 공유하는 모델이다 — 어떤 종류의 것이 존재하고, 어떻게 관계되며, 어떤 규칙을 따르는지. 그 모델에 맞는 데이터가 하나의 **지식그래프**로 모여 사람과 프로그램이 질의·검증하고, 에이전트는 같은 그래프를 **에이전트 기억**과 **RAG의 근거 문맥**으로 읽는다. 문제는 사실들이 문서·다이어그램·녹음·영상에 흩어져 있고, 보통은 미디어 전처리기·즉석 프롬프트·중복 제거 스크립트·스키마 검사를 풀로 이어 붙여야 한다는 것이다. 이 저장소가 겨냥하는 병목은 일곱이다.

1. **파이프라인 접착 비용.** PDF·한글(HWP)·오피스·메일·스프레드시트·DB·코드·채팅·이미지·오디오·비디오를 한 명령·한 엔드포인트로 받으려면 형식마다 리더와 출처 표기가 따로 필요하다. Ontology Anything은 매직 바이트로 리더를 고르고, 모든 사실에 위치를 붙이는 단일 Rust 서비스(CLI·HTTP·gRPC)를 지향한다.
2. **환각.** LLM은 그럴듯하지만 원문이 뒷받침하지 않는 사실을 낸다. 기준선 `map_reduce_v1`은 출력 사실의 **10.09%**가 원문이 받쳐 주지 않았다. 그래서 "**Proof before output**" — 모델이 말한 사실은 Rust가 인용문을 원문에서 찾아야 남고, 아니면 이유와 함께 `held`로 간다. 작은 모델이 쓴 방향이 뒤바뀐 스키마 관계도 마찬가지다(`--check-direction`).
3. **출처 없는 지식은 검증할 수 없다.** 모든 엔티티·관계가 PDF 쪽·슬라이드·시트 셀·줄·JSON Pointer·프레임·오디오 타임스탬프를 갖는다. 사실마다 입력 BLAKE3 해시·알고리즘·본 모델·통과시킨 검사의 계보(lineage)가 붙는다.
4. **비용과 지연.** 표와 레코드는 모델에 보낼 필요가 없다. Rust가 스트리밍으로 CSV·JSON·YAML·XML·HTML 표·Markdown 표를 직접 읽고, `strict` 모드에서는 스키마를 영어·한국어 규칙으로 컴파일해 선언적 문장("Alex Chen leads Core Platform")을 모델 없이 뽑는다. 남은 산문·이미지·오디오·비디오만 모델로 보내고, 같은 바이트·옵션·전략은 BLAKE3 캐시가 답한다.
5. **스키마는 사용자마다 다르다.** YAML, LinkML, JSON Schema, GraphQL SDL, SQL DDL, OWL, SHACL, OBO, Neo4j OGS, 평문 영어 문장, ohi.dev 카탈로그 이름으로 스키마를 주거나, 아예 안 주고 첫 청크에서 유도(`auto`)한다. 값은 선언한 타입으로 변환하고(`"$1,299"` → 1299.0, `3 lb` → kg), 규칙을 어긴 사실은 버리지 않고 이유와 함께 `held`로 둔다.
6. **폭주하는 요청.** 서비스는 세마포어 배압으로 무한 대기 대신 `429`를 돌려주고, 큰 미디어는 async 작업으로 디스크에 스풀한다.
7. **평가의 자기기만.** 모든 버전이 시험 점수를 보며 개발됐다. 저장소는 그 사실을 인정하고(`Every version above was developed while its test scores were visible, so those scores flatter it`) dev(150문서, 승격 게이트)·test(보고용)·held-out(200문서, 아무도 안 봄) 3분할과 스크립트 게이트(`scripts/next_version.sh gate`)로 새 전략의 승격을 강제한다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 20,441 파일, Rust 257,544줄, 데이터셋 101 MB

| 영역 | 규모 | 내용 |
| :--- | ---: | :--- |
| `crates/oa-convert` | 125파일 | PDF·DOCX·PPTX·XLSX·DOC·PPT·XLS·MSG·HWP·HWPX·EPUB·EML → 위치 붙은 세그먼트(라이브러리+CLI, 순수 Rust) |
| `crates/oa-charset`·`oa-names` | 6·2파일 | 인코딩 감지(BOM·선언 charset·점수), 표·열·외래키 이름 규칙 |
| `src/pipeline` | 79파일 | `grounded_v2`~`grounded_v17`·`map_reduce_v1`, `resolver`·`validator`·`verifier`·`routing`·`plugin`·`schema_driven`·`closure`·`evidence_levels`·`fact_status`·`nary`·`lineage` |
| `src/schema`·`src/ir`·`src/serializer`·`src/preprocess` | 29·6·12·23파일 | 스키마 파서, 온톨로지 IR(동일성·숫자·시간·충돌·알려진 것), 직렬화기, 모달리티 감지·문서/미디어 전처리 |
| `src/api`·`src/provider`·`src/jobs`·`src/cache` | 3·8·1·1파일 | Axum HTTP, Tonic gRPC, OpenRouter/OpenAI 호환/offline/mock provider, 비동기 작업·디스크 스풀, BLAKE3 LRU 캐시 |
| `src/ontologybench`·`src/bench`·`src/bin/ontology_bench` | 6파일+ | 정확도·효율·런타임 벤치 하네스 |
| `tests/` | `.rs` 123파일 | CLI·HTTP/gRPC·데이터셋·멀티모달 E2E·플러그인·방향·도메인·그림·보류(holdout) 시험, 픽스처 263개 |
| `datasets/` | 19,604파일 101 MB | `open` 44 MB·`gold` 26 MB·`open-holdout` 17 MB·`schema-robustness` 13 MB·`domains` 1.2 MB·`direction` 500 KB·`sample` 200 KB·`figures` 160 KB — 사람 주석 문서와 **녹음한 모델 응답 카세트** |
| `docs/` | Markdown 115편(저장소 전체) | `benchmark-results.md` 826줄·`integrations.md` 296줄·`output-formats.md` 303줄·`benchmarks.md` 168줄·`api.md` 155줄·`schemas.md` 154줄·`ontologybench-results.md` 138줄 등 |

- **전체**: 파일 **20,441개**, Rust **378파일 257,544줄**(`src`+`crates` 250파일 192,474줄, `tests` 65,060줄), Cargo.lock 패키지 **388개**, `Cargo.toml` 의존성 45항목. 테스트는 `#[test]` **1,256개** + `#[tokio::test]` **316개**다.
- **버전**: 패키지 `0.2.0`(2026-12-28), 출력 계약은 별도로 진화한다(`property_graph` 1.5 — 1.4의 n-ary 관계 `roles`에 이어 엔티티 타이핑 귀속 추가, `auto_ontology_mcp` 번들 계약 1.6). 패키지 버전과 출력 계약 버전을 소비자는 따로 봐야 한다.

### B. 가장 싼 증명 경로 — 기본 전략 `grounded_v17`

입력의 각 부분은 **그것을 증명할 수 있는 가장 싼 길**로 보내진다. README의 여섯 문장이 곧 파이프라인이다.

1. **캐시.** 같은 바이트·옵션·전략은 저장된 답을 돌려준다. 캐시 키에는 입력 BLAKE3가 들어간다.
2. **파서.** Rust가 표·레코드·코드·채팅·로그를 행 단위로 스트리밍하며 읽는다 — 모델 호출 0회.
3. **문장 규칙.** `strict` 모드에서 스키마가 영어·한국어 규칙으로 컴파일되어, 평문 선언("Alex Chen leads Core Platform")을 모델 없이 뽑는다. 한국어 어간·접속·절 경계를 보존하고, 프롬프트 주입·프로토콜 스푸핑·지표 필러는 버린다.
4. **모델.** 남은 산문만 LLM으로 보내고 두 번째 패스가 놓친 관계를 찾는다. 오디오에서 들린 이름은 **두 번째 청취**가 확인해야 한다(비디오는 화면 OCR 또는 오디오 모델이 확인). 두 청취의 철자가 다른 분쟁 이름은 전사 전용 **세 번째 청취**로 간다. 합의가 없으면 `held`.
5. **증거 검사.** Rust가 각 인용문을 원문에서 찾는다. 선언한 키로 중복을 병합하고, 스키마 규칙을 돌리고, 실패한 것은 이유와 함께 `held`로 보낸다.
6. **출력.** 하나의 내부 그래프를 요청한 형식으로 쓴다.

**핵심 정식화.** 사실 $f$가 남으려면 $f$의 인용문 $q$가 $f$가 가리키는 원문 위치 $L(f)$에 실제로 있어야 한다.

$$
\mathrm{keep}(f) = \mathbf{1}\left[\exists\, q \in Q(f): q \text{ appears in } S \text{ at } L(f)\right]
$$

여기서 $S$는 원문, $Q(f)$는 사실에 붙은 인용문 집합, $L(f)$는 쪽·셀·줄·JSON Pointer·프레임·타임스탬프 같은 위치다. 이 게이트를 통과하지 못한 사실은 `evidence_not_found`, `type_conflict`, `low_agreement`, `inferred_only`, `escalation_cap`, `schema_violation` 중 하나의 이유로 `held`에 남는다 — 조용히 버리지 않는다. **UFR**(unsupported fact rate)은 출력 관계 중 gold에 없고 원문의 3문장 창 안에서도 두 이름이 함께 나오지 않는 비율이다.

$$
\mathrm{UFR} = \frac{N_{\mathrm{unsup}}}{N_{\mathrm{out}}}, \qquad F_1 = \frac{2 P R}{P + R}
$$

**`grounded_v17`의 0~10 단계**(`docs/how-it-works.md`). 고정 백본은 `google/gemini-3-flash-preview`(LLM/VLM)와 TypeSafe `Jev` `typesafe/jev-1.14`(OpenRouter Decisions API의 `Choice`·`Noul`·순서형 `Score`)이다.

0. **전처리** — 문서를 위치 붙은 세그먼트로, PDF 텍스트 페이지 위 그림·도표는 쪽·박스를 가진 그림 세그먼트로, 텍스트는 문장으로, 이미지는 축소, 오디오는 창 분할, 비디오는 `ffmpeg`로 키프레임·오디오 트랙 추출. 스키마는 `strict`·`hybrid`로 컴파일하거나 `auto`면 첫 청크에서 유도.
1. **구조 파서** — CSV·TSV·JSON·JSONL·YAML·TOML·XML·HTML 표·Markdown 표를 행 단위 스트리밍. 열 순서를 저자가 쓴 그대로 보존해 `project, lead, organization, tool` 행이 `project`를 통해 연결된다. `office city`·`hq city` 같은 `<qualifier> <alias>` 헤더를 결정론적으로 스키마 열에 사상하고, 못 놓는 헤더만 모델에 한 번 묻는다.
2. **상징적 빠른 길** — `strict`에서 스키마가 영어·한국어 규칙으로 컴파일되어 선언적 사실을 뽑고, 규칙이 맞았는데 이름이 엔티티 경계 검사를 통과하지 못하면 문장 전체를 절반만 뽑지 않고 residual로 표시한다.
3. **미디어 합의(VLM 경로)** — 이미지·비디오 키프레임·오디오 모두 `google/gemini-3-flash-preview`. 오디오는 두 번째 청취가 각 이름을 확인, 비디오는 사운드트랙에만 들린 이름을 오디오 모델 또는 화면의 같은 철자가 확인. 두 청취가 몇 글자 다른 상품·프로젝트·회사명(`ClaimDesk`/`claim task`)은 인정하고, 철자가 다른 분쟁 이름(`Sarah Cant`/`Sarah Kent`)만 전사 전용 세 번째 청취로 보내 다수 철자를 따르고 없으면 `held`. 검증된 OCR·전사 줄 위에 상징 규칙을 다시 돌려 관계를 추가 호출 없이 회수한다.
4. **두 패스 산문 추출·`closure_v5`·4단계 재판** — Pass 1(`compact_v4`)과 Pass 2(엔티티 조건부 관계 gleaning + 적대적 자기비평), SimHash 근접 중복 건너뛰기와 BLAKE3 청크 캐시. 인용된 엔티티는 증거 단위에 나타나야 하고, `closure_v5`가 추이 포함·장소-사건·국적-국가·조직 계층 연결을 더하며, 4단계 적대적 증거 재판이 근거 없는 비(非)엔티티와 지지 없는 문장 간 추측을 쳐낸다.
5. **그래프 위생·중첩 이름·멘션 검토(0 AI 호출)** — 익명 이니셜은 이니셜만(`A 씨`→`A`, `K기자`→`K`), 같은 타입의 관사·약어 변형 병합(`the United States`·`U.S.`→`United States`), 자기 루프·대명사만 있는 엔티티는 `held`, 한국어 직함·소유격·겹친 접두어는 원문 그대로 별칭(`김`→`김 선수`, `박씨의 딸`→`박`, `전 전 청장`→`전`), 앞의 직함은 벗긴 별칭(`Engineer Ingrid Holm`→`Ingrid Holm`), 더 긴 이름 안에만 나오는 엔티티(`Canada` in `Liberal Party of Canada`)는 관계와 함께 `held`.
6. **Jev 담화 모드 라우터(5A)** — 짧은 단일 단락(≤2문장 또는 ≤6문장·≤800자)은 0회 호출로 `Snippet`, 긴 산문은 Jev `choice`로 `Coherent`(이야기)와 `Independent`(독립 문장 모음)를 가른다.
7. **모드 적응 재현율 정련(5B)** — `Coherent`는 문서 수준 누락 엔티티(`+E`)·관계(`+R`) 회수와 Jev 이중 합의 검증 CoT 관계 회수, `Independent`는 문장별 누락 엔티티만(문장 간 연결 없이), 비한글에는 Diverse Few-Shot CoT View B를 더해 합의 $A \cap B$는 그대로, 불일치 $A \triangle B$는 문장 로컬 Jev가 재판. `Snippet`은 정밀도를 위해 넓은 재현 패스를 건너뛴다.
8. **Jev 보정 엔티티 분류기(5C)** — 기존·신규 엔티티를 20개씩 `choice`로 `[스키마 타입들..., None]` 중 고른다. 새 `+E`는 원문 근거·비중첩·높은 Jev 확률을 모두 만족할 때만 들인다. 고신뢰 비엔티티는 `held`(`low_agreement`), 고신뢰 타입 혼동은 재타이핑.
9. **국소성 필터·Jev 보정 관계 검증기·zero-UFR 게이트(5D/5E)** — `Independent`의 문장 간 관계는 0회 호출로 버리고, 남은 모든 관계를 20개씩 `noul`로 채점해 모드·타입 보정 문턱을 적용한다. `review_v11::apply`가 3문장 창 안에서 근거를 다시 검증해 공개 벤치마크 전체 **UFR 0.000%**를 만든다.
10. **보류 사실·해소·직렬화** — 실패한 것은 구조화된 이유와 함께 `held`로. Union-Find가 같은 타입 이름·별칭을 합친다. `--verifier exact`가 아닌 검증기는 여기서 텍스트 사실을 다시 검사하고, 모든 사실에 계보를 찍고, 흔한 타입에 schema.org IRI를 준다. Rust만 돈 그래프는 `property_graph` JSON을 아레나에서 바로 스트리밍한다.

이전 전략 16개는 기준선으로 등록돼 있다(`grounded_v16`…`grounded_v2`, `map_reduce_v1`). 17개 내장 전략 수는 `grounded_v2`~`grounded_v17` 16개 + `map_reduce_v1` 1개다.

### C. 입력·스키마·출력 계약

**입력.** 텍스트·데이터(TXT·Markdown·CSV·TSV·JSON·JSONL·YAML·TOML·XML·HTML 표, UTF-8·UTF-16·레거시 인코딩), 문서(PDF·DOCX·DOC·PPTX·PPT·XLSX·XLS·ODT·ODS·ODP·RTF·EPUB·**HWP·HWPX**), 메일(EML·MSG·MBOX), 압축(ZIP·TAR·TAR.GZ·gz·zst·bz2·xz), DB·컬럼(SQLite·SQL 스크립트/덤프·Parquet·Avro·Arrow/Feather), 통계·GIS, RDF, 그래프(GraphML·GEXF·GML·DOT·Mermaid·Neo4j CSV·NetworkX·Cytoscape), 코드(12개 언어+노트북), 대화(Slack·Discord·Telegram·KakaoTalk·WhatsApp·SRT·WebVTT·SBV), 레코드(서버 로그·ICS·vCard·RSS/Atom·BibTeX·GeoJSON·GPX·KML·Obsidian), 미디어(PNG·JPEG·WebP·GIF·BMP·TIFF·WAV·MP3·M4A·OGG·Opus·FLAC·MP4·MOV·WebM·MKV·OGV). 아카이브·메일은 열어서 첨부를 각자의 파일로 읽고(`deal.eml/orders.csv` 4줄), 잘린 파일은 마지막 완전 레코드까지 읽고 `meta.warnings`로 알린다.

**스키마.** 이 엔진 YAML/JSON, 평문 영어 문장, LinkML, JSON Schema, GraphQL SDL, SQL DDL, OWL(Turtle·RDF/XML·OWL/XML·Functional·Manchester), SHACL, OBO, Neo4j OGS, auto-ontology-mcp·Meta Ontology Lean 내보내기, ohi.dev 카탈로그 이름(`--schema ohi:w3c/prov-o@2013`). 모드는 `-m strict`(스키마가 정의한 것만) · `hybrid`(확장 제안) · `auto`(유도) · `open`(스키마 무시). 값은 선언 타입으로 변환하고, 규칙 위반은 `held`(`schema_violation`)로 간다. v0.2.0은 ODCS v3.1.0·Unity Catalog 메타데이터 가져오기와 `schema --compare-catalog`를 더했다.

**방향 검사(`--check-direction`).** `TAKES (Medication -> Patient)` 같은 뒤집힌 스키마를 보여 주면 모델이 `ticagrelor TAKES Elliot Marsh`처럼 사실을 스키마에 맞춰 구부린다 — 그러면 엄격 검사를 통과하고 `held`가 하나도 안 생긴다. 이 옵션은 모든 관계 타입의 양 끝을 숨기고 이름·설명만 보여 문서를 한 번 더 읽게 해, 스키마 방향과 어긋나는 관계를 `schema_violation`(`detail.check: "direction"`)으로 보류한다. 첫 읽기의 사실은 그대로 쓴다. 모델 호출이 두 배(30→60)라 기본은 꺼져 있다.

**출력 7형식.** `property_graph`(기본, 그래프 API·RAG·Meta Ontology Lean용), `json_ld`(schema.org 링크), `turtle`(SPARQL·규칙을 SHACL 모양으로), `neo4j_csv`(`neo4j-admin database import full`용 + 스키마를 Neo4j OGS `schema.ogs.json`으로), `graphml`(Gephi·yEd·Cytoscape·NetworkX), `mermaid`, `auto_ontology_mcp`(auto-ontology-mcp 지식 저장소 적재용). 모든 형식이 출처를 담고, 형식마다 못 담는 것을 출력을 되읽어 세는 `--loss-report`가 있다(예: mermaid는 출처 17/17, 인용 0/17). 각 사실은 입력 BLAKE3·알고리즘·본 모델·통과 검사라는 계보를 갖는다.

**코드 없이 알고리즘·검증기·출력 교체.** 전략은 17개 내장 외에 stdin으로 JSON을 받아 엔티티·관계를 인쇄하는 **어떤 언어의 스크립트**(Python·JavaScript·Ruby·셸 등)도 될 수 있고, 그러면 엔진이 파일 감지·캐시·근거 검사·7형식 출력을 계속 맡는다. 검증기는 `--verifier exact|fuzzy|off|<스크립트>`, 모델은 `--model`·`--base-url`로 바꾼다.

### D. 로컬 우선·프로바이더 계약

`--base-url`을 Ollama·vLLM·LM Studio·llama.cpp 같은 OpenAI 호환 서버로 향하면 API 키 없이 내 기계에서 돌고 아무것도 밖으로 나가지 않는다. 프로바이더는 `openai_compatible`(`/v1/chat/completions`)와 `ollama`(네이티브 `/api/chat`, `num_ctx`·`keep_alive`·`think`·로컬 System One `decision_model` 설정 가능) 두 종류다. 두 종류 모두 기본 OpenRouter 모델 id를 자기 `text_model`로 바꾸고 **절대 OpenRouter로 폴백하지 않는다**. `ollama`는 리다이렉트를 따르지 않고, 오류 메시지에 서버 본문(문서를 인용할 수 있음)을 싣지 않으며, 오디오 입력·`fallback_models`·`pin_models`가 없다. 결정 모델의 점수는 벤치마크의 Jev 캘리브레이션이 아니다.

### E. 서빙 — HTTP·gRPC·작업·한도

| 경로 | 기본값 | 한도·특징 |
| :--- | :--- | :--- |
| HTTP REST | `0.0.0.0:8080` | `/healthz`·`/readyz`·`/metrics`·`/v1/strategies`·`POST /v1/ontology/extract`(동기 multipart: `file`·`options`)·`POST /v1/ontology/jobs`·`GET .../jobs/{id}`·`GET .../result`·`DELETE .../jobs/{id}` |
| gRPC | `0.0.0.0:50051` | `ontology.v1.OntologyService`: `ExtractOntology`·`SubmitExtractionJob`(클라이언트 스트리밍)·`GetJobStatus`·`WatchJob`·`GetJobResult`·`CancelJob` |
| 동기 한도 | 20 MB·미디어 60초 | 초과 시 비동기 작업 안내 |
| 비동기 한도 | 512 MB | 업로드를 디스크 스풀에 스트리밍, TTL 3600초 뒤 정리 |
| 동시성 | 요청 16·AI 호출 8·작업 8 | 세마포어 배압: 24 동시 요청 중 8 통과·16 `429` |
| 캐시 | 1024 항목 | BLAKE3 키 LRU |
| 전처리 상수 | 텍스트 청크 3,000자·겹침 0.12·이미지 최대 1,280 px·오디오 창 30초·겹침 3초·비디오 키프레임 5초 | `config.example.toml` |

`config.example.toml`의 `[provider.openrouter]` 기본값은 `text_model`·`vision_model`·`audio_model` = `google/gemini-3-flash-preview`, `decision_model` = `typesafe/jev-1.14`, `fallback_models` = `openai/gpt-4o-mini`·`google/gemini-2.5-flash-lite`, `decisions_enabled = true`, 타임아웃 60초·재시도 3회·기본 백오프 200 ms다. 에이전트 통합은 `ontology-anything skill install`이 `~/.agents/skills`와 감지한 에이전트(Claude Code·Codex·Antigravity·Grok·Muse·Cursor·Gemini CLI·OpenCode·GitHub Copilot·Windsurf·Agents) 경로에 스킬을 쓰고, Claude Code 플러그인 매니페스트(`.claude-plugin/`)를 갖는다.

### F. 평가 체계 — 공개·보류·도메인·그림·스키마·방향·OntologyBench

- **공개 4벤치마크(200문서·7개 언어)** — Re-DocRED 첫 60개 영어 위키백과 문서(엔티티 666·관계 641), KLUE-NER dev 200문장(5문장씩 40문서, 엔티티 331), CrossRE test 250문장(정치·과학·음악·문학·AI, 엔티티 790·관계 145), RED-FM test 50문단(독일어·스페인어·프랑스어·이탈리아어·중국어, 엔티티 155·관계 36). 파일 순서대로, 체리피킹 없이. 실제 OpenRouter 응답을 `datasets/open/cassettes`에 한 번 녹음해 오프라인 재생.
- **dev 150문서** — 새 전략 승격 게이트. `scripts/next_version.sh gate grounded_v17`가 dev를 재생하고 후보가 이기지 않으면 종료 코드 1. 이기려면 평균 카테고리 F1이 엄격히 높고, 어떤 카테고리도 떨어지지 않고, 지원되지 않는 사실이 늘지 않아야 한다.
- **held-out 200문서** — 같은 네 원본의 다음 200문서(Re-DocRED test 60–119, KLUE-NER 70–109, CrossRE·RED-FM test 10–19). 어떤 버전도 여기서 튜닝·선택되지 않았다.
- **5개 분야 자체 골드(30문서·434 gold 관계)** — 계약·주문/제품·연구 논문·의료 기록·회의록을 각 6문서(하나씩 한국어)로 저자가 직접 작성(Apache-2.0).
- **텍스트 페이지 위 차트(4 PDF)** — 16 gold 엔티티 중 9, 10 gold 관계 중 7이 그림에만 있다.
- **스키마 견고성(7개 스키마)** — 같은 200문서·같은 gold를 같은 3타입·9관계를 다르게 쓴 7개 스키마로.
- **방향 벤치(10개 뒤집힌 관계·30문서)** — `examples/plugins/claude_cli.py`(Claude Haiku)로 `--check-direction` 전 3/10 → 후 10/10.
- **OntologyBench T1** — 마스킹한 엔터프라이즈 데이터 레이크(CSV·TSV·JSON·JSONL·Parquet)를 모델 호출 0회로 3층 Apache Ossie+EOB 온톨로지로 바꾸는 `ontology-anything ossie` 출력을 공식 11지표 채점기로 12유닛(BI-Bench 10·RelBench rel-f1·KramaBench legal)에서 평가.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2027-01-02 13:30~14:00 KST, GitHub API + 클론 + 이슈 API)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 2,004 / 225 / 7 | 생성 / 최근 push | 2026-12-06 03:33 UTC / 2026-12-28 13:01 UTC |
| Open issues | 4 (#15·#8·#4·#2) | 커밋 / 1인 기여 | 652 / `gogoymh` 639(97.9%) |
| GitHub Release / 태그 | 2(`v0.2.0` 12-28·`v0.1.0` 12-13) / 같음 | 릴리스 자산 | 각 6개(5타깃 바이너리+SHA256SUMS) |
| 저장소 크기 | 50,386 KB | 파일 | 20,441(데이터셋 19,604) |
| Rust 파일 / 줄 | 378 / 257,544 | 테스트 | `tests/*.rs` 123파일, `#[test]` 1,256 + `#[tokio::test]` 316 |
| Cargo.lock 패키지 | 388 | 의존성(Cargo.toml) | 45 |
| 스키마·단계 | 17개 전략(기본 `grounded_v17`) | 계약 버전 | `property_graph` 1.5, `auto_ontology_mcp` 1.6 |
| 라이선스 | Apache-2.0 | 자매 저장소 | meta-ontology-lean ⭐101(MIT), auto-ontology-mcp ⭐677(Apache-2.0) |

- **GitHub 언어 바이트**: Rust 9.38 MB, Python 477.7 KB(스크립트·골드 빌더), HTML 117.6 KB, Shell 43.1 KB, Swift 828 B 등. 최근 커밋(12-28)은 `[OA-324] Merge mission 245: validate inferred table keys across all rows`, `[OA-326] Merge mission 246: publish annotated release tags safely` 등 `OA-` 미션 단위의 작은 머지가 몰려 있다.
- **기여 구조**: 652커밋 중 `gogoymh` 639개(97.9%), 나머지 7명이 소수 기여. `preconquer` 계열 브랜치 둘이 남아 있다. 열린 이슈 4개는 기능·문서·보안 제안이다(#15 LiteLLM 프로바이더 비용 보고, #8 `cargo install` 명령에 패키지명, #4 보안 문서의 프롬프트 주입 설명, #2 서버 기본 loopback 바인드와 선택적 API 토큰).

### B. README·문서 주장과 실측의 대조

| README·문서 문구 | 실측(문서 표·코드·API) | 판정 |
| :--- | :--- | :--- |
| "0.889 F1 (English Re-DocRED), 0.880 F1 (Korean KLUE-NER), 0.620 F1 (relations), 0 of 2,757 unsupported (baseline 10.09%)" | `docs/benchmarks.md` 표 `grounded_v17`: Re-DocRED E 0.889·R 0.620, KLUE-NER E 0.880, UFR 0.00%; `map_reduce_v1` E 0.711·KLUE 0.696·R 0.256·UFR 10.09%. 2,757은 공개 4벤치마크 출력 사실 합계 | 일치(자체 보고) |
| "held-out ... 0 of 2,653 ... mean F1 0.644 vs 0.713" | held-out 표 `grounded_v17` 평균 0.644, test 0.713, UFR 0/2,653. 다만 같은 문단이 "`grounded_v17` is not better than `grounded_v16` held out (0.644 vs 0.646)"라고 인정 | 일치(스스로 한계 명시) |
| "17 built in" 전략 | `src/pipeline`의 `grounded_v2`~`grounded_v17` 16개+`map_reduce_v1` 1개 = 17 | 일치 |
| "Rust reads tables, nested JSON, YAML and XML, Parquet, SQL dumps, graphs, code, chats, logs, calendars and media tags itself" | `--offline` 데모·`grounded_v3` 이후 0회 호출 경로, `docs/inputs.md` | 일치 |
| "Speed, best of 20 runs on an Apple M5 Max **with the model calls simulated**" | `docs/benchmarks.md`가 `simulated_ai_ms=5ms`, 오프라인 결정론 프로바이더로 명시 | 조건부(모델 지연 제외) |
| "0.00% UFR ... drives unsupported facts to 0.000%" | 공개·보류·5분야(0.31% 평균, 의료 1.94%)·스키마 견고성(0.64–1.81%)을 보면 "모든 곳에서 0"이 아니라 **벤치마크 튜닝 경로에서 0** | 범위 한정 필요 |
| "Your schema, any domain ... 연구 논문 0.887·0.671" | 5분야 표: 계약 0.904/0.835, 주문 0.986/0.889, 연구 논문 0.887/0.671, 의료 0.894/0.645, 회의 0.881/0.759 | 일치 |
| "one stateless Rust microservice" | 요청은 상태를 안 갖지만 서버는 BLAKE3 LRU 캐시(1024)·비동기 작업 스풀(TTL 3,600초)을 가진다 | 표현 완화 필요 |
| "Commercial use is allowed" | `LICENSE` Apache-2.0, `Cargo.toml` license = "Apache-2.0". HWP 리더는 한컴 공개 문서 참고 문구를 README에 명시 | 일치 |
| "jobs for files up to 512 MB" | `config.example.toml` `async_max_bytes = 536870912`(512 MiB), 동기 20 MB·미디어 60초 | 일치 |
| "download a binary from Releases" | v0.2.0·v0.1.0 각각 6자산(리눅스·맥 x86_64/aarch64·윈도우 x86_64 + SHA256SUMS) | 일치 |
| "Supported: main / latest 0.1.x" (SECURITY.md) | 2026-12-28에 v0.2.0이 나왔는데 SECURITY.md는 아직 0.1.x를 최신 지원으로 적는다 | 문서 드리프트 |
| "Works with ... Claude Code, Codex, Antigravity, Grok, Muse, Cursor, Gemini CLI, OpenCode, GitHub Copilot, Windsurf" | `--agent` 선택지 `claude`·`codex`·`antigravity`·`grok`·`muse`·`cursor`·`gemini`·`opencode`·`copilot`·`windsurf`·`agents`·`all` | 일치 |

### C. 정량 결과(저장소가 공개한 표)

**① 공개 4벤치마크(200문서·7개 언어·캐시 끔, 전부 같은 Gemini 3 Flash 백본)** — 17전략 중 발췌

| 전략 | Re-DocRED E / R | KLUE-NER E | CrossRE E / R | RED-FM E / R | UFR | 비용/문서 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `map_reduce_v1`(기준선) | 0.711 / 0.256 | 0.696 | 0.748 / 0.303 | 0.676 / 0.198 | 10.09% | $0.005990 |
| `grounded_v4` | 0.865 / 0.507 | 0.771 | 0.780 / 0.329 | 0.670 / 0.250 | 1.15% | $0.001423 |
| `grounded_v14` | 0.888 / 0.599 | 0.835 | 0.871 / 0.455 | 0.710 / 0.360 | 0.00% | $0.002490 |
| `grounded_v16` | 0.889 / 0.618 | 0.854 | 0.894 / 0.549 | 0.726 / 0.386 | 0.00% | $0.004456 |
| **`grounded_v17`(기본)** | **0.889 / 0.620** | **0.880** | **0.895 / 0.586** | **0.736 / 0.386** | **0.00%** | $0.007389 |

- v17은 v16 대비 평균 F1 0.7020 → 0.7131(+1.10pp), 7개 지표에서 회귀 0, 0/2,757 UFR. CrossRE 관계 +3.7pp, KLUE-NER 엔티티 +2.7pp, RED-FM 엔티티 +1.0pp, Re-DocRED 관계 +0.3pp.
- **대가**: 비용/문서가 기준선 `$0.005990`보다 **`$0.007389`로 약 23% 비싸다**(TypeSafe Jev 결정 모델 호출 때문).
- 관계 정밀도는 v17이 이 test split에서 0.615다.

**② held-out 200문서(아무도 안 본 데이터)**

| 전략 | Re-DocRED E / R | KLUE-NER E | CrossRE E / R | RED-FM E / R | 평균 F1(holdout) | 평균 F1(test) | UFR |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `grounded_v14` | 0.852 / 0.497 | 0.840 | 0.846 / 0.541 | 0.718 / 0.175 | 0.638 | 0.674 | 0.00% |
| `grounded_v16` | 0.852 / 0.523 | 0.864 | 0.865 / 0.543 | 0.718 / 0.156 | 0.646 | 0.702 | 0.00% |
| **`grounded_v17`** | 0.852 / 0.523 | **0.884** | **0.869 / 0.565** | 0.708 / 0.110 | **0.644** | 0.713 | 0.00%(0/2,653) |

- v14→v17 이득이 test에서 3.9점인데 held-out에서는 **0.6점**이고, v17은 held-out에서 v16보다 낮다(0.644 vs 0.646). 관계 정밀도 0.553(holdout) vs 0.615(test). RED-FM 관계 F1은 held-out 0.110.

**③ 5개 분야 자체 골드(30문서·434 gold 관계, `strict`, Gemini 3 Flash+Jev)**

| 분야 | 문서 | gold 관계 | 엔티티 F1 | 관계 F1(이전→현재) | UFR | 모델 호출/문서 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 계약 | 6 | 86 | 0.904 | 0.533 → **0.835** | 0.00% | 3.3 |
| 주문·제품 | 6 | 88 | 0.986 | 0.732 → **0.889** | 0.00% | 3.5 |
| 연구 논문 | 6 | 88 | 0.887 | 0.354 → **0.671** | 0.00% | 3.3 |
| 의료 기록 | 6 | 83 | 0.894 | 0.257 → **0.645** | 1.94% | 3.0 |
| 회의록 | 6 | 89 | 0.881 | 0.667 → **0.759** | 0.00% | 3.3 |
| **평균** | 30 | 434 | 0.911 | 0.509 → **0.760** | 0.31%(이전 2.87%) | |

관계 정밀도는 분야별 0.86–0.97. 남은 misses 대부분은 모델이 아예 제안하지 않은 관계(예: 두 문장 떨어진 약이 `TREATS`하는 질환)다.

**④ 검증기·방향·스키마 견고성**

| 실험 | 결과 |
| :--- | :--- |
| 검증기 `exact`(기본) vs `fuzzy` vs `off` — 5분야 | 0.911/0.760/0.31% · 0.909/0.771/**2.74%** · 0.909/0.770/**2.84%** |
| 같은 검증기 3종 — 차트 4 PDF | 0.941/0.857/0.00% · 0.941/0.909/0.00% · 0.941/0.909/0.00% |
| `--check-direction` (뒤집힌 관계 10개·30문서, Claude Haiku) | 잡힌 관계 3/10 → **10/10**(호출 30→60) |
| 스키마 7종(같은 200문서·같은 gold) | 엔티티 F1 0.751–0.786, 관계 F1 0.266–0.308, off-schema 사실 0, UFR 0.64–1.81%. 최악 `inverted`가 canonical 관계 F1의 90.2% 유지 |
| 튜닝 참조 행(`grounded_v17`, 벤치마크 스키마) | 엔티티 0.876·관계 0.602·UFR 0.00%(분모·정규화가 위 ①과 달라 ①과 직접 비교 금지) |

**⑤ OntologyBench T1(데이터 레이크 → Apache Ossie 온톨로지, 모델 호출 0회, 12유닛)**

| 목표 점수 | S(의미) | M(매핑) | O(온톨로지) | BI-Bench | RelBench | KramaBench |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **0.400** | 0.407 | 0.481 | 0.313 | 0.469 | 0.679 | **0.052** |

**⑥ 런타임·규모 마이크로벤치(Apple M5 Max, 오프라인 결정론 프로바이더·`simulated_ai_ms=5ms`, 20회 최고)**

| 영역 | 결과 |
| :--- | :--- |
| 멀티모달 E2E·BLAKE3 캐시 | 웜 적중 100%(70/70), 웜 AI 호출 0, 비디오 **657×** 가속(42.70 → 0.065 ms) |
| 전처리(CPU) | 텍스트 0.034 ms(156 MB/s), 1080p PNG 33.71 ms, 3초 WAV 0.013 ms, 3초 MP4 37.21 ms |
| 엔티티 해소·검증 | 500개 7.76 ms, 5,000개 **27.74 ms**(중복 제거 99.0%, 위반 0) |
| 동시성·배압 | 24 동시 vs 한도 8: 8 OK·16 `429`·오류 0, 682.9 req/s, p95 34.94 ms |
| 결정론 파서·검증기 | CSV **2.57M 행/s**, Markdown 1.40M, JSONL 544K, YAML 296K, 근거 검증기 2.18M 검사/s |
| 증분 청크 캐시 | 10청크 문서 1청크 수정: 10 → **1** AI 호출(중앙값 10.3×) |
| 7형식 직렬화(500 엔티티) | `property_graph` 0.230 ms, `json_ld` 1.079 ms, `auto_ontology_mcp` 0.473 ms |
| 상징 빠른 길·주입 필터 | 2,000 EN/KO 문장 27.38 ms(73.1K 문장/s), 커버리지 100%, 주입 400건 차단 |
| 확장 파서 | XML 1.40M·HTML 표 2.27M·TOML 1.61M·스트리밍 CSV 7.48M 행/s |
| 10,000 엔티티 그래프·힙 | 합쳐진 엔티티 52개·50.73 ms, 1,000행 CSV 피크 힙 3,866 → **2,214 KiB**(v3) |

### D. 비교 — 온톨로지·추출 지형에서의 위치

| 접근 | 입력 | 지식 구조 | 근거(출처) | 환각 방지 | 스키마 | 배포 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 수동 온톨로지 편집(Protégé 등) | 사람 | OWL·RDF | 사람이 기록 | 사람 검토 | OWL/RDF | 데스크톱 도구 |
| 규칙·정규식 추출 | 정형·반정형 | 표·관계 | 규칙 위치 | 규칙이 보장 | 규칙 | 스크립트 |
| 단순 LLM 청크·병합(기준선 `map_reduce_v1`) | 텍스트 | 엔티티·관계 | 없음·부분 | 없음(10.09% UFR) | 없음 | 프롬프트 |
| NVIDIA Auto Ontology(별도 프로젝트, ⭐19.4k+) | 카탈로그·쿼리 이력 | 의미 계층(용어·열 사상·지표 SQL·의미 외래키) | 데이터 카탈로그 | 결정론 검사·조인 프로브 | 엔터프라이즈 카탈로그 | MCP·CLI |
| RAGFlow·LightRAG·GraphRAG | 문서 | 청크 그래프·커뮤니티 | 청크 참조 | 검색 기반 | 없음 | RAG 엔진 |
| LangExtract(google) | 비정형 텍스트 | 구조화 레코드 | 문자 구간 | 문자 구간 그라운딩 | 출력 스키마 | 파이썬 라이브러리 |
| **Ontology Anything** | 텍스트·문서·**HWP**·메일·표·DB·코드·채팅·이미지·오디오·비디오 | 스키마 기반 온톨로지(엔티티·n-ary 관계·규칙) | **모든 사실에 쪽·셀·줄·프레임·타임스탬프** | **인용문 원문 검사, 아니면 `held`** | YAML·LinkML·OWL·SHACL·SQL DDL·평문 등+유도 | Rust CLI·HTTP·gRPC·MCP 스킬·Docker·5타깃 바이너리 |

차별점은 ① **원문 인용이 없으면 남기지 않는** 결정론적 게이트와 `held` 사유 체계, ② 원문 문자 위치가 아니라 파일·쪽·셀·프레임·타임스탬프까지 넘어가는 멀티모달 출처, ③ 한국어(HWP·KLUE-NER 0.880·한국어 상징 규칙)를 정면으로 다루는 점, ④ 출력 형식 7종과 무료·로컬 프로바이더, ⑤ 같은 저장소 안에 17전략·오프라인 카세트·dev/test/holdout 게이트·런타임 벤치가 함께 있다는 점이다. 반대로 **성능은 고정된 상용 백본(Gemini 3 Flash Preview+TypeSafe Jev) 한 조합**에서 잰 것이고, 모델을 바꾸면 점수는 보장되지 않는다. NVIDIA의 Auto Ontology와 이름이 비슷하지만 별개의 개인 프로젝트다.

### E. 정량적으로 측정되는 것과 아닌 것

- **측정(공개)**: 공개 4벤치마크 엔티티·관계 F1·UFR·비용/문서(17전략), held-out 평균 F1·UFR·정밀도, 5분야·차트·스키마 7종·방향 벤치, OntologyBench T1 11지표, 10계열 런타임·처리량·힙 마이크로벤치, 캐시 적중·배압, 테스트·코드 규모.
- **측정되지 않음(문서에 없음)**: 로컬 모델(Ollama·vLLM·LM Studio) 품질 — 점수표는 전부 OpenRouter 고정 모델이고 "결정 모델의 점수는 Jev 캘리브레이션이 아니다"라고만 적는다. 실제 모델 지연이 들어간 종단 지연(런타임 벤치는 `simulated_ai_ms=5ms`), 사람이 `held`를 얼마나 수용하는지의 사용자 연구, 장시간 운영 안정성·메모리 누수, 다중 사용자·동시 작업의 격리, 7개 언어 밖 성능, 미디어 두 청취 합의의 정확도·오류율, 온톨로지의 하류 응용(RAG·질의)에서의 이득.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 라이선스·비용·배포

- **Apache-2.0·상업 이용 허용.** 다만 HWP 리더는 한컴의 공개 형식 문서를 참고해 직접 구현했다고 README에 명시하므로, HWP 관련 재배포·상표 표기는 사람이 확인하는 편이 좋다. 데이터셋(`datasets/`)은 `Cargo.toml` `exclude = ["datasets/gold/", "docs/assets/", "target/"]`로 크레이트에서 빠지지만 저장소에는 101 MB가 들어 있다(카세트가 상당량).
- **비용은 모델에 달렸다.** 공개 벤치마크에서 기본 전략이 기준선보다 문서당 약 23% 비싸다(`$0.007389` vs `$0.005990`). 대량 문서·긴 미디어에서는 TypeSafe Jev 결정 호출과 VLM 호출이 비용을 키운다. 로컬 경로는 API 비용이 없지만 품질 점수가 없다.
- **모델 id 고정과 수명.** 기본 프로바이더가 `google/gemini-3-flash-preview`(미리보기)와 `typesafe/jev-1.14`를 기본값으로 박아 둔다. 미리보기 모델이 바뀌거나 폐기되면 비용·점수·동작이 달라질 수 있어 모델 버전 핀·`--model` 교체가 필요하다.
- **네트워크 의존 선택지.** OpenRouter 기본 경로와 `--schema ohi:<namespace>/<name>` 카탈로그 조회는 바깥 네트워크를 쓴다. 로컬 경로와 `--offline`은 네트워크 없이 돈다.

### B. 플랫폼·빌드·하드웨어

- **빌드.** Rust 툴체인으로 `cargo install --git` 또는 릴리스 바이너리(리눅스·맥 x86_64/aarch64, 윈도우 x86_64)를 쓰고, 비디오는 `ffmpeg`가 PATH에 있어야 한다(도커 이미지는 ffmpeg 포함). iOS·ARM 윈도우 등은 바이너리 목록에 없다.
- **기본 바인드가 모든 인터페이스다.** `config.example.toml`의 `http_addr = "0.0.0.0:8080"`, `grpc_addr = "0.0.0.0:50051"`이고, `docs/api.md`에도 인증 절차가 없다. Docker 실행 안내는 `-p 8080:8080 -p 50051:50051`로 호스트에 연다. 이슈 #2가 "기본 loopback 바인드와 선택적 API 토큰"을 제안하며 열려 있다(2026-12-15).
- **모델 호출 한도.** 동시 AI 호출 8·작업 8·요청 16, 동기 20 MB·60초, 비동기 512 MB, 작업 TTL 1시간. 이 한도를 넘으면 429 또는 거절이며, 긴 미디어는 비동기 작업·디스크 스풀(임시 파일 정리)을 전제로 한다.
- **시뮬레이션 벤치.** 런타임 표의 빠른 수치는 대부분 모델 지연을 빼고 잰 것이므로, 실제 서비스에서는 모델 호출 시간이 지배한다.

### C. 기능·품질의 실패 모드

- **보류(held)가 곧 실패 모드는 아니다 — 그러나 재현율을 깎는다.** 문서도 "관계의 두 끝이 다른 문장에 있으면 대부분 `held`로 두고 추측하지 않는다"고 적는다. 문장 간 관계, 재진술된 인용, 다르게 쓴 스키마에서 관계 F1이 0.27–0.31로 떨어지고 UFR은 0.6–1.8%로 오른다.
- **스스로 밝힌 성능 한계.** held-out 평균 F1 0.644로 test 0.713보다 낮고 v16(0.646)보다도 낮다. v14→v17 이득이 test 3.9점에서 held-out 0.6점으로 줄고, 오늘의 dev 게이트라면 CrossRE 엔티티 F1 0.889→0.888로 통과하지 못했을 것이다. RED-FM 관계는 held-out 0.110. 다른 schema-driven 경로 관계 F1은 0.294(정밀도 0.460·재현율 0.217)로 0.60 목표와 거리가 있다. OntologyBench T1의 KramaBench는 0.052다.
- **검증기를 느슨하게 하면 UFR이 돌아온다.** `fuzzy`·`off`는 5분야에서 UFR을 2.74%·2.84%로 올린다(재현율은 소폭 오름). 차트 4 PDF에서는 0.00%를 유지한다.
- **방향 검사 비용.** 스키마가 뒤집힌 경우 `--check-direction`이 없으면 10개 중 3개만 잡히고, 켜면 호출이 두 배가 된다(기본 꺼짐).
- **미디어·오디오의 불확실성.** 오디오 이름은 두 번째 청취가 확인해야 하고, 철자가 다르면 세 번째 전사 청취로 가며 합의가 없으면 `held`. 두 청취가 몇 글자 다른 이름은 같은 것으로 보므로(설계상 의도) 이름 오염 가능성은 남는다. 비디오는 키프레임 5초 간격·오디오 30초 창(3초 겹침)이라는 전처리 상수 위에서 동작한다.
- **파서 경계.** 매직 바이트로 리더를 고르고, 잘린 파일은 마지막 완전 레코드까지 읽으며 `meta.warnings`로 알린다. 손상·암호화·배포 전용 HWP 등은 오류 메시지와 함께 실패한다. 압축·메일 첨부는 경로 표기(`deal.eml/orders.csv`)로 출처를 붙인다.
- **출력 형식이 무엇을 못 담는지.** 모든 형식이 모든 것을 담지는 못한다(`--loss-report`로 출력을 되읽어 셈; mermaid 예시는 출처 17/17·인용 0/17). 소비자는 계약 버전(`property_graph` 1.5 등) 변화에 맞춰 검증기를 고쳐야 한다.

### D. 에이전트·보안 경계의 위험

- **기본 무인증 서버.** HTTP·gRPC가 `0.0.0.0`에 열리고 `docs/api.md`에 인증 절차가 없으며 `/metrics`도 열린다. 사내망·로컬 밖에 그대로 열면 누구나 파일을 올려 모델 비용을 쓰게 할 수 있다(이슈 #2가 바로 이 점을 지적). 공개 전에는 방화벽·리버스 프록시 인증·바인드 주소 변경이 필요하다.
- **문서·미디어가 모델 제공자로 나간다.** 기본 OpenRouter 경로는 텍스트·이미지·오디오·비디오(키프레임·트랙)를 `google/gemini-3-flash-preview`와 Jev로 보낸다. 문서는 "원격 `base_url`·게이트웨이·서버 뒤 클라우드 모델은 그 서버가 보내는 곳으로 간다"고 경고하고, 로컬 프로바이더로 데이터가 기계를 떠나지 않게 할 수 있다고 적는다. 민감 문서는 로컬 프로바이더·`--offline`이 아니면 밖으로 나간다고 봐야 한다.
- **프롬프트 주입.** SECURITY.md는 "프롬프트 주입 격리와 스키마 검증: 추출 출력은 활성 스키마에 비추어 결정론적으로 검증되고 인용 원문으로 그라운딩되며 지원되지 않는 사실은 `held`"라고 적고, 상징 패스가 프롬프트 주입·프로토콜 스푸핑·지표 필러를 버린다고 한다. 그러나 원문 인용을 통과한 사실이라도 원문 자체가 문장 안의 지시에 끌려가게 만든 결과일 수 있다 — 근거 검사는 "원문에 있다"를 보장할 뿐 "원문이 옳다"나 "모델이 주입에 넘어가지 않았다"를 완전히 보장하지 않는다. 이슈 #4가 보안 문서의 프롬프트 주입 설명을 더 정확히 고치자고 열려 있다.
- **커스텀 플러그인 = 코드 실행.** `--strategy`에 넘기는 스크립트(Python·JS·Ruby·셸 등)는 엔진의 stdin/stdout 파이프로 임의 코드를 돈다. 신뢰하는 스크립트만 써야 하고, 서버에 플러그인을 등록하면 그 서버의 실행 경계가 넓어진다.
- **캐시·스풀.** 같은 바이트·옵션·전략이면 저장된 답을 돌려주는 캐시와, 업로드를 디스크에 스풀하는 작업(TTL 정리)은 서버에 상태를 만든다. 다중 사용자 격리·캐시 키 분리·스풀 접근 권한에 대한 설명은 문서에 보이지 않는다.
- **입력 검증·크기 경계.** 매직 바이트·헤더 검증, 크기·길이·동시성 한도, 완료·실패·TTL 시 스풀 정리, 제공자 API 키와 업로드 페이로드를 로그에 남기지 않음(SECURITY.md)은 좋은 기본이지만, ffmpeg·PDF/오피스 파서 같은 네이티브 파서 표면은 별도 샌드박스 없이 프로세스 안에서 돈다.

### E. 유지보수·문서 드리프트·생태계

- **한 사람이 거의 전부.** 652커밋 중 `gogoymh` 639개(97.9%). 2026-12-06 생성 후 3주 남짓에 v0.1.0(12-13)·v0.2.0(12-28) 두 릴리스와 17전략, 커밋 652개는 놀라운 속도이지만 버스 팩터는 1에 가깝다.
- **문서 드리프트의 실례.** SECURITY.md는 아직 "main / latest `0.1.x`"를 지원 버전으로 적는다(v0.2.0 공개 뒤). CHANGELOG는 패키지 버전과 출력 계약 버전이 따로 움직인다고 밝히며, README의 "0.000% UFR"은 벤치마크 튜닝 경로 기준인데 일부 표(5분야 0.31%, 스키마 견고성 최대 1.81%)를 보면 어디서나 0은 아니다. 문서가 115개 Markdown·수백 KB라 고칠 곳이 많다.
- **카세트 의존 평가.** 공개·보류·5분야·방향·그림 점수는 한 번 녹음한 모델 응답을 재생한다. 모델·프롬프트·엔진이 바뀌면 카세트는 재녹음(`--live`)해야 하고, 그전까지 점수는 과거 모델의 것이다. 성능은 고정 백본 하나에 대한 것이다.
- **삼부작 결합.** `property_graph`·`auto_ontology_mcp` 계약이 자매 저장소(Meta Ontology Lean·Auto Ontology MCP)와 맞물려 있고, 계약이 바뀌면 소비자를 함께 고쳐야 한다. 편의상 한 저장소가 다른 저장소의 산출물 형식을 결정한다.
- **생태계 의존.** Cargo.lock 388패키지, `ohi-sdk`·`oa-*` 크레이트, 오프라인 카세트 101 MB, Python 골드 빌더 스크립트, 그리고 Rust 바이너리 5타깃 릴리스. 새 기능마다 CI(Linux·macOS·Windows, 벤치 게이트, 릴리스 바이너리)가 돌지만, 이슈 4개가 모두 프로젝트 외부인의 제안인 만큼 외부 기여 리뷰 부담이 남는다.
- **동명 혼동.** NVIDIA `auto-ontology`(⭐19.4k+)와 이름·토픽이 겹친다. README는 "Ontology Trilogy의 제I장"임을 명시하지만, 검색·인용에서 혼동될 수 있다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경 요약

| 경로 | 요구 사항 |
| :--- | :--- |
| CLI(바이너리) | `cargo install --git https://github.com/gogoymh/ontology-anything` 또는 Releases의 5타깃 바이너리. `ontology-anything doctor`로 설정·API 키·ffmpeg 점검 |
| 비디오 | `ffmpeg`가 PATH에 필요. 도커 이미지는 ffmpeg를 포함하고 서버를 띄운다(`docker build -t ontology-anything .`, `docker run -p 8080:8080 -p 50051:50051 -e OPENROUTER_API_KEY ontology-anything`) |
| 호스티드 모델 | `OPENROUTER_API_KEY`, 기본 모델 `google/gemini-3-flash-preview`·결정 모델 `typesafe/jev-1.14` |
| 로컬 모델 | Ollama·vLLM·LM Studio·llama.cpp의 OpenAI 호환 엔드포인트(키 불요). `[[providers]]` 또는 `--base-url` |
| 오프라인 | 표·레코드·코드·채팅·로그·캘린더·미디어 태그는 `--offline`으로 모델 없이 |
| 테스트·벤치 | `cargo test --workspace`, `cargo run --release --bin ontology_bench -- --check` 등, 전부 결정론 mock 프로바이더·API 키 불요 |
| 서버 설정 | `ONTOLOGY_CONFIG`로 TOML·YAML 지정(없으면 예제 기본값) |

### B. 설치·빠른 시작

```bash
cargo install --git https://github.com/gogoymh/ontology-anything   # 또는 Releases 바이너리
ontology-anything doctor                                           # 빠진 것 알려줌

# API 키 없이: 표 하나에서 스키마·엔티티 9·관계 8을 줄 인용과 함께
ontology-anything extract examples/team.csv --offline
ontology-anything extract examples/team.csv --schema examples/team.schema.yaml --offline
ontology-anything extract examples/mixed/ --offline --merge -f mermaid
ontology-anything extract examples/team.csv --offline -f neo4j_csv -o import/
ontology-anything extract examples/team.csv --offline -f mermaid --loss-report
```

```bash
# 산문·이미지·오디오·비디오는 모델로: 로컬 Ollama
ontology-anything extract examples/mixed/standup.txt --base-url http://localhost:11434/v1 --model llama3.1
# 또는 OpenRouter
export OPENROUTER_API_KEY="sk-or-v1-..."
ontology-anything extract datasets/sample/files/architecture_meeting.txt
ontology-anything extract datasets/sample/files/demo_walkthrough.mp4 -f auto_ontology_mcp -o demo.json

# 알고리즘·스키마·출력 교체 예
ontology-anything extract datasets/sample/files/architecture_meeting.txt --strategy examples/plugins/cooccurrence.py -f turtle
ontology-anything schema tests/fixtures/linkml/team.linkml.yaml --ogs
ontology-anything extract examples/inventory.csv --schema examples/inventory.schema.yaml -m strict --offline

# 에이전트 스킬 설치(감지된 에이전트 경로 + ~/.agents/skills)
ontology-anything skill install
ontology-anything skill install --agent claude
ontology-anything skill install --project
```

### C. 서비스로 띄우기

```bash
ontology-anything serve      # HTTP :8080, gRPC :50051 (ONTOLOGY_CONFIG로 설정)

curl -X POST http://localhost:8080/v1/ontology/extract \
  -F "file=@datasets/sample/files/architecture_meeting.txt;type=text/plain" \
  -F 'options={"extraction_strategy": "grounded_v17", "output_format": "property_graph"}'

# 큰 파일(최대 512 MB): 비동기 작업
JOB_ID=$(curl -s -X POST http://localhost:8080/v1/ontology/jobs \
  -F "file=@datasets/sample/files/demo_walkthrough.mp4;type=video/mp4" \
  -F 'options={"schema_mode":"hybrid","output_format":"auto_ontology_mcp"}' | jq -r '.job_id')
curl -s "http://localhost:8080/v1/ontology/jobs/${JOB_ID}" | jq
curl -s "http://localhost:8080/v1/ontology/jobs/${JOB_ID}/result" | jq
```

```toml
# config.example.toml 발췌(값은 예제 기본값). 외부 노출 전 http_addr·grpc_addr를 127.0.0.1로 바꾸고 앞단 인증을 두라.
[server]
http_addr = "0.0.0.0:8080"
grpc_addr = "0.0.0.0:50051"
[limits]
sync_max_bytes = 20971520
async_max_bytes = 536870912
sync_max_media_secs = 60
max_concurrent_requests = 16
max_concurrent_ai_calls = 8
max_concurrent_jobs = 8
job_ttl_secs = 3600
[[providers]]
name = "ollama"
kind = "ollama"
base_url = "http://localhost:11434"
text_model = "qwen3.5:4b"
```

### D. 검증·벤치마크 재현

```bash
cargo test --workspace                                   # 단위·통합·CLI·oa-convert
cargo test --test cli                                    # 바이너리 종단
cargo test --test dataset_benchmark                      # 7샘플 멀티모달 데이터셋
cargo run --release --bin ontology_bench -- --check      # 10계열 런타임·규모 벤치(문턱 포함)
cargo run --release --bin ontology_bench -- --schema-robustness --check --repro-check

# 공개 벤치마크 17전략 오프라인 재생(녹음된 응답, API 키 불요, 빌드 뒤 1분 이내)
cargo run --release --bin ontology_bench -- --compare \
  --gold datasets/open/manifest.json --cassettes datasets/open/cassettes --check

# 5분야(자체 골드)·차트·방향·검증기
cargo test --release --test domain_bench                 # datasets/domains 카세트 재생
ontology_bench --verifiers                               # exact·fuzzy·off × 5분야·그림
ontology_bench --figures
python3 scripts/direction_bench.py --replay --check      # datasets/direction 카세트

# 새 버전 승격 게이트(dev 150문서에서 이겨야 기본이 됨)
scripts/next_version.sh gate grounded_v17
scripts/next_version.sh promote grounded_v17
scripts/next_version.sh verify

# OntologyBench T1(데이터 레이크 → Ossie, 모델 호출 0회)
ontology-anything ossie eob-lake/relbench/rel-f1 --dataset relbench -o out/
scripts/ontologybench/run_t1.sh
```

### E. 연구·실무 활용 포인트

- **"근거를 찾지 못하면 남기지 않는다"는 계약.** 인용문을 원문에서 결정론적으로 찾아 통과한 사실만 남기고 나머지는 이유와 함께 `held`로 두는 설계는, RAG·지식그래프·에이전트 기억 어디에나 이식할 수 있는 환각 억제 패턴이다. 특히 `--loss-report`처럼 출력 형식이 무엇을 잃는지 되읽어 세는 발상이 좋다.
- **비용 사다리.** 표·레코드·코드·채팅은 0회 호출로, 선언적 문장은 스키마 컴파일 규칙으로, 남은 산문만 모델로 보내는 "가장 싼 증명 경로" 라우팅은 문서 처리 비용을 크게 낮춘다. 기준선에서 v17까지 전략별 UFR·비용/문서를 함께 공개한 표가 이 거래를 정직하게 보여 준다.
- **한국어 자료 처리.** HWP·HWPX 리더, KLUE-NER 0.880, 한국어 직함·소유격·접두어 정규화, 한국어 상징 규칙은 한국어 논문·보고서·공공문서를 지식그래프로 바꿀 때 직접 참고할 만하다. 단 관계 점수는 영어 Re-DocRED 기준이라는 점을 기억해야 한다.
- **평가 규율.** dev 게이트·test 보고·held-out 검증의 3분할, "모든 버전이 test를 보며 개발됐다"는 자기 고백, held-out에서 v17이 v16보다 못하다는 공개는 다른 연구·오픈소스 프로젝트가 본받을 태도다.
- **적용 전 점검.** ① 기본 서버가 무인증·`0.0.0.0` 바인드이므로 공개 전 loopback 변경과 앞단 인증, ② 문서·미디어가 OpenRouter로 나간다는 점(민감 자료는 로컬 프로바이더·`--offline`), ③ `--check-direction`은 비용 두 배·기본 꺼짐, ④ 커스텀 플러그인은 임의 코드 실행, ⑤ held-out F1 0.644·스키마 민감도(관계 0.27–0.31)·5분야 의료 1.94% UFR 같은 한계, ⑥ 패키지 버전과 출력 계약 버전(`property_graph` 1.5 등)을 따로 핀, ⑦ SECURITY.md의 0.1.x 표기 같은 문서 드리프트.
