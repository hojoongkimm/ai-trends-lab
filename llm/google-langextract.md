# 🔍 LangExtract (google/langextract): LLM이 뽑은 값마다 원문 문자 구간을 그라운딩하는 구조화 추출 라이브러리 — LCS 퍼지 정렬, 청킹·병렬·다중 패스, 스키마 제약 출력, 인터랙티브 HTML 검증

- **Repository**: [google/langextract](https://github.com/google/langextract) · PyPI [langextract](https://pypi.org/project/langextract/) · 라이브 데모 [google-langextract.hf.space](https://google-langextract.hf.space/) · RadExtract 데모 [google-radextract.hf.space](https://google-radextract.hf.space/) · 논문 인용 DOI [10.5281/zenodo.17015089](https://doi.org/10.5281/zenodo.17015089) · 프로바이더 시스템 문서 [langextract/providers/README.md](https://github.com/google/langextract/blob/main/langextract/providers/README.md) · 커뮤니티 프로바이더 [COMMUNITY_PROVIDERS.md](https://github.com/google/langextract/blob/main/COMMUNITY_PROVIDERS.md) · 출력 스키마 예제 [docs/examples/output_schema.md](https://github.com/google/langextract/blob/main/docs/examples/output_schema.md) · 장문 예제 [docs/examples/longer_text_example.md](https://github.com/google/langextract/blob/main/docs/examples/longer_text_example.md)
- **Stars**: ⭐ 40,116 (forks 2,848, watchers 170, open issues 210, created **2025-07-08 20:46 UTC**, last push **2026-12-23 23:07 UTC**, 기본 브랜치 `main`, 누적 커밋 **234개**, 기여자 **34명**(익명 포함), 최신 정식 릴리스 **`v1.7.3`**("v1.7.3", 2026-12-22 20:00 UTC), 직전 `v1.7.2`(11-07)·`v1.7.1`(10-08)·`v1.7.0`(09-13)·`v1.6.0`(07-02)·`v1.5.0`(05-20), GitHub 언어 **Python**, **Apache-2.0**(`LICENSE`, 11,358 B), 저장소 크기 13,448 KB, topics 11개(`gemini`·`gemini-ai`·`gemini-api`·`gemini-flash`·`gemini-pro`·`information-extration`·`large-language-models`·`llm`·`nlp`·`python`·`structured-data`), 최신 커밋 `2f0cef6`("Keep cloud API keys away from Ollama and honor OLLAMA_BASE_URL (#621)", 2026-12-23 18:07 -0500 = 12-24 08:07 KST), 패키지 버전 `1.7.3`, `requires-python >=3.10`; 2026-12-30 11:10–11:20 KST `gh api`·얕은 클론 실측. 같은 날 07:52 KST 조사 값은 40,111 별(포크 2,846)이었고, Python daily **+122**였다.
- **Category**: `LLM` / Grounded Structured Extraction · Source Span Grounding · Few-Shot Schema-Constrained Output · Long-Document Chunking & Multi-Pass · Interactive Visualization
- **Project**: 구글의 Python 라이브러리 — 비정형 텍스트에서 사용자가 정한 **프롬프트·few-shot 예시**(또는 `output_schema`)대로 구조화 정보를 뽑고, 뽑힌 **모든 값의 원문 문자 구간(`char_interval`)을 정확히 되찾아** 하이라이트하는 추출 프레임워크다. README는 "Precise Source Grounding, Reliable Structured Outputs, Optimized for Long Documents, Interactive Visualization, Flexible LLM Support, Adaptable to Any Domain, Leverages LLM World Knowledge" 일곱 가지를 내세운다. 진입점은 `lx.extract(...)` 하나이고, 결과는 `AnnotatedDocument`(문서 텍스트 + `Extraction` 목록)로 돌아온다. **비공식 지원 Google 제품**("This is not an officially supported Google product")임을 README가 명시하며, Zenodo DOI로 릴리스별 소프트웨어 인용을 제공한다.
- **License / Runtime**: **Apache-2.0**. Python `>=3.10`. 기본 의존성 `google-genai>=1.39.0`·`absl-py`·`aiohttp`·`async_timeout`·`exceptiongroup`·`google-cloud-storage`·`ml-collections`·`more-itertools`·`numpy`·`pandas`·`pydantic`·`python-dotenv`·`PyYAML`·`regex`·`requests`·`tqdm`·`typing-extensions`. 선택 의존성 `openai>=1.50.0`(`langextract[openai]`), 테스트 `pytest`·`tomli`, 개발 `pyink 24.3.0`·`isort 5.13.2`·`pylint`·`pytype`·`tox`·`import-linter`·`pre-commit`. 클라우드 모델은 API 키(`LANGEXTRACT_API_KEY`·`GEMINI_API_KEY`·`OPENAI_API_KEY`) 또는 Vertex AI 서비스 계정, 로컬은 **Ollama**(`http://localhost:11434`)를 쓴다.
- **Key Themes**: 3단 그라운딩 파이프라인(정확 monotonic DP → difflib 부분 일치 `MATCH_LESSER` → **LCS 퍼지 정렬** `MATCH_FUZZY`), 정렬 상태 `MATCH_EXACT`·`MATCH_LESSER`·`MATCH_FUZZY`와 미정렬 `char_interval = None`, LCS 커버리지 문턱 $\tau = 0.75$와 밀도 문턱 $\rho = 1/3$, DP 상한(추출 토큰 256개·연산 2,500만), 문장 경계 청킹(`max_char_buffer` 기본 1,000), 이전 청크 꼬리 문맥(`context_window_chars`), 다중 패스 병합(**first-pass wins**), 배치·병렬(`batch_length` 10·`max_workers` 10), Q&A 프롬프트(`Q:`/`A:`·`[Previous text]: ...`), JSON/YAML 펜스 처리와 사고(think) 태그 제거, `output_schema` 봉투(`extractions` 배열·`<class>_attributes` 접미사), 예시 정렬 사전 검증(OFF/WARNING/ERROR·strict), 프로바이더 라우터와 엔트리포인트 플러그인, JSONL 입출력과 자체 완결 HTML 시각화

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

README의 첫 문단은 라이브러리의 목적을 분명히 적는다: "LangExtract is a Python library that uses LLMs to extract structured information from unstructured text documents based on user-defined instructions. It processes materials such as clinical notes or reports, identifying and organizing key details **while ensuring the extracted data corresponds to the source text**." 핵심 명제는 "LLM이 뽑은 값은 원문에서 왔다는 증거를 문자 단위로 가져야 한다"이다. 이를 위해 겨냥하는 병목은 다음 여섯이다.

1. **값은 나오지만 출처 위치가 없다.** 일반적인 구조화 출력은 JSON 필드만 돌려주므로, 그 값이 원문 몇 번째 글자에서 왔는지 알 수 없다. 요약·패러프레이즈가 섞이면 원문 검증 자체가 불가능하다. LangExtract는 모든 추출에 원문의 정확한 문자 구간(**exact character span**)을 붙여 "시각적 하이라이트로 추적·검증"하게 한다.
2. **스키마가 매번 흔들린다.** 자유 생성 JSON은 필드명·중첩·형식이 표본마다 달라진다. LangExtract는 few-shot 예시에서 스키마 제약을 유도하고, 지원 모델(Gemini의 controlled generation·OpenAI의 structured outputs)에서는 **스키마 강제 디코딩**을 붙여 "Reliable Structured Outputs"를 만든다.
3. **긴 문서의 바늘 찾기(needle-in-a-haystack).** 한 번의 긴 호출은 먼 문맥의 사실 회수가 흔들린다. README는 "text chunking, parallel processing, and multiple passes for higher recall"로 이 문제를 정면으로 다룬다 — 작은 문맥을 병렬로 처리하고, 여러 패스를 독립 실행해 비겹침 결과를 합친다.
4. **검증이 눈으로만 가능하다.** 추출 수백~수천 개를 원문과 대조하려면 도구가 필요하다. `lx.visualize`가 자체 완결 **인터랙티브 HTML**을 만들어 원문 위 하이라이트·클래스별 색·범례·애니메이션 순서로 검토하게 한다.
5. **도메인마다 모델을 파인튜닝하기 어렵다.** LangExtract는 파인튜닝 없이 "just a few examples"로 어떤 도메인이든 정의한다("Adaptable to Any Domain"). 예시 문구와 속성 설계가 곧 작업 사양이다.
6. **모델 선택의 종속.** 클라우드(Gemini·OpenAI)·로컬(Ollama)·커스텀 프로바이더를 `model_id` 패턴 라우팅과 플러그인으로 갈아 끼울 수 있게 한다.

| 병목 | 기존 방식이 멈추는 지점 | LangExtract의 기제 |
| :--- | :--- | :--- |
| 출처 추적 | JSON 출력 — 필드 값이 원문 어디서 왔는지 모름 | 토큰 정렬 3단계(정확 DP → difflib → LCS 퍼지)로 `char_interval` 부여, 못 찾으면 `char_interval = None`으로 표시 |
| 스키마 일관성 | 자유 형식 JSON — 키·형식 표류 | 예시에서 유도한 스키마 제약(`use_schema_constraints`), `output_schema` 봉투, `lx.schema` 헬퍼 |
| 긴 문서 회수 | 단일 긴 호출 — 먼 문맥 누락 | 문장 경계 청킹(`max_char_buffer` 기본 1,000)·배치 병렬(`batch_length`·`max_workers`)·다중 패스(`extraction_passes`) |
| 대명사·문맥 단절 | 청크 경계에서 "She"가 누구인지 모름 | `context_window_chars`로 이전 청크 꼬리를 `[Previous text]: ...`로 주입 |
| 추출 검토 | 수백 개 추출을 원문과 수작업 대조 | 자체 완결 HTML 시각화(하이라이트·범례·애니메이션·GIF 최적화) |
| 예시 자체의 품질 | 예시의 `extraction_text`가 원문과 어긋나도 모름 | `prompt_validation_level` 사전 정렬 검사(OFF/WARNING/ERROR·strict) |

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 패키지 46파일 13,560줄, 테스트 32파일 814 함수

| 영역 | 규모(실측) | 내용 |
| :--- | ---: | :--- |
| `langextract/` | 46파일 **13,560줄** Python | 최상위 `extraction.py`·`annotation.py`·`chunking.py`·`resolver.py`·`prompting.py`·`prompt_validation.py`·`factory.py`·`io.py`·`visualization.py`·`plugins.py`·`registry.py`·`data_lib.py`, 하위 `core/`(10파일)와 `providers/`(13파일) |
| `langextract/core/` | 10파일 | `data.py`(Extraction·AnnotatedDocument·AlignmentStatus·CharInterval), `tokenizer.py`(647줄), `format_handler.py`(556줄), `output_schema.py`(322줄), `base_model.py`, `schema.py`, `exceptions.py`, `debug_utils.py`, `types.py` |
| `langextract/providers/` | 13파일 | `router.py`(257줄)·`patterns.py`·`builtin_registry.py`, `gemini.py`(639줄)·`gemini_batch.py`(1,143줄)·`openai.py`(462줄)·`openai_batch.py`(593줄)·`ollama.py`(657줄), `schemas/` |
| `tests/` | **32개** 파일 **27,747줄** | `def test_` **814개**, `pytest` + `tox`(Python 3.10·3.11 매트릭스, pylint 포함) |
| `benchmarks/` | 5파일 | `benchmark.py`·`fuzzy_benchmark.py`·`config.py`·`plotting.py`·`utils.py` — 토큰화·추출 속도·퍼지 정렬 측정 스크립트 |
| `docs/` | 13파일 | `docs/examples/` 5편(longer_text·medication·output_schema·batch_api·japanese_extraction)과 이미지 자산 |
| `examples/` | 12파일 | `ollama/`·`custom_provider_plugin/`·`notebooks/` |
| `skills/` | `langextract-usage` | `SKILL.md` + `examples/` + `references/`(에이전트용 사용 스킬) |
| `.github/workflows/` | 12개 | CI·PR 보안·PR 크기·링크 이슈·커뮤니티 프로바이더 검증·Zenodo 퍼블리시 등 |

가장 큰 모듈은 `resolver.py`(1,518줄)와 `gemini_batch.py`(1,143줄)다. 전자는 LLM 원문 응답을 파싱·정렬하는 핵심이고, 후자는 대량 작업용 Vertex AI Batch API 경로다.

### B. 요청 하나의 데이터 흐름 — `lx.extract()`가 하는 일

1. **사전 조건 확인** — `examples`가 비었고 `output_schema`도 없으면 `ValueError`("Examples are required for reliable extraction"). `output_schema`가 활성인데 `fence_output=True`면 즉시 거부한다.
2. **예시 정렬 검증** — `prompt_validation_level`이 OFF가 아니면 `validate_prompt_alignment`가 각 예시의 `extraction_text`를 예시 `text`에 정렬해 FAILED·NON_EXACT 이슈를 보고한다(기본 WARNING).
3. **모델 생성** — `model`(사전 구성) > `config`(`factory.ModelConfig`) > `model_id` 기본 `gemini-3.5-flash` 순. `factory.create_model`이 라우터로 프로바이더를 고르고 예시/스키마 제약과 펜스 설정을 적용한다.
4. **포맷 핸들러 구성** — `FormatHandler`가 JSON/YAML, 펜스 유무, 속성 접미사(`_attributes`), 래퍼 키(`extractions`)를 정규화한다.
5. **리졸버·애노테이터 생성** — `resolver.Resolver`(정렬 파라미터 포함)와 `annotation.Annotator`(모델·프롬프트 템플릿·포맷 핸들러)를 만든다.
6. **문서 순회·청킹** — `ChunkIterator`가 문장 경계를 지키며 `max_char_buffer` 이하의 `TextChunk`를 만든다.
7. **배치 추론** — 청크를 `batch_length` 단위 배치로 묶어 `max_workers` 병렬로 모델에 보낸다(유효 병렬도는 `min(batch_length, max_workers)`).
8. **파싱·정렬** — 모델 원문을 `FormatHandler.parse_output`으로 구조화하고, 리졸버가 각 `extraction_text`를 청크 원문 토큰에 정렬해 `token_interval`·`char_interval`·`alignment_status`를 채운다. 한 청크의 파싱 오류는 기본적으로 경고 후 건너뛴다(`suppress_parse_errors=True`).
9. **패스 병합** — `extraction_passes > 1`이면 같은 문서를 독립적으로 여러 번 처리한 뒤 겹치지 않는 결과만 합친다(먼저 패스가 이김).
10. **반환·저장·시각화** — `AnnotatedDocument` 반환 → `lx.io.save_annotated_documents`로 JSONL → `lx.visualize`로 HTML.

### C. 청킹 — 문장 경계를 지키는 `ChunkIterator`

`ChunkIterator`(506줄 `chunking.py`)의 규칙은 docstring이 세 경우로 정리한다. (A) 문장이 버퍼보다 길면 개행 우선·토큰 경계로 최대한 길게 자르고, (B) 단일 토큰 자체가 버퍼보다 길면 그것만 한 청크로 내보내며, (C) 여러 온전한 문장이 버퍼에 들어가면 문장을 묶어 한 청크로 만든다.

- **문장 경계 판정** — `_END_OF_SENTENCE_PATTERN`(마침표·물음표·느낌표·데바나가리 문장부호 뒤 닫는 따옴표·괄호를 허용하는 정규식)과 약어 목록(문장 종결로 보지 않는 축약어)을 쓰는 `find_sentence_range`가 토큰 단위로 문장을 자른다. "terminates a sentence early if the first line ends with newline"처럼 조기 종료를 허용해 경계를 놓치지 않는 쪽을 택한다.
- **개행 우선 절단** — 버퍼를 넘기 직전에 `first_token_after_newline`으로 최근 개행 토큰을 찾아 그 앞에서 자른다. 그러면 시(poem)처럼 짧은 줄이 많은 텍스트에서도 줄 중간을 덜 자른다.
- **기본값** — `max_char_buffer=1000`. README는 작은 문맥이 정확도를 올린다고 적고, 장문 예제는 1,000자를 쓴다.
- **토크나이저** — 기본 `RegexTokenizer`, 문자 클래스 기반 `UnicodeTokenizer`도 있다. 문장 분리용 `find_sentence_range`는 두 구현 모두 공유한다.
- **청크 간 문맥** — `ContextAwarePromptBuilder`가 문서별로 직전 청크를 기억하고, `context_window_chars`가 설정되면 그 꼬리 `window = prev_text[-context_window_chars:]`를 `[Previous text]: ...` 접두로 현재 질문 앞에 붙인다. 대명사 해소(예: "She" → 이전 청크의 사람 이름)를 위한 장치다.

### D. 프롬프트와 스키마 제약 — 예시가 곧 사양이다

`QAPromptGenerator.render`는 프롬프트를 다음 순서로 조립한다: `prompt_description` → (`additional_context`) → `Examples` → 각 예시의 `Q: {예시 텍스트}` / `A: {예시 추출을 포맷한 답}` → `Q: {청크 텍스트}` → `A: `. 즉 모델에게는 "같은 형식으로 질문에 답하라"는 Q&A 패턴을 보여 준다.

- **예시 규칙** — README는 "Each `extraction_text` should ideally be verbatim from the example's `text` (no paraphrasing), listed in order of appearance"를 요구하고, 어긋나면 `Prompt alignment` 경고를 낸다. 다만 검증기는 정렬만 보며("The validator does not enforce rules 2–4 above"), 순서·클래스 일관성·속성 일관성은 지도 원칙이다.
- **포맷 핸들러** — `FormatHandler`가 JSON·YAML을 모두 다루며, 삼중 백틱 `json` 펜스와 민감 없는 본문을 정규식 `_FENCE_RE`로 추출하고, 사고(think) 태그 블록을 지운다. YAML은 별칭(alias)을 금지한 안전 로더(`_NoAliasSafeLoader`)로 읽고, 파싱 실패 시 완화 경로(`_parse_with_fallback`)를 둔다.
- **출력 스키마** — `output_schema`는 LangExtract JSON 출력 봉투를 기술한다. 최상위 `extractions` 배열, 각 항목은 클래스 이름 키(예: `condition`)와 `<class>_attributes` 객체, 그리고 `lx.schema.extractions_schema(...)`·`lx.schema.extraction_item_schema("condition", attributes={...})` 헬퍼가 `additionalProperties: False`를 붙여 OpenAI strict 모드에서도 동작하게 한다. 여러 클래스는 `anyOf`로 감싼다. 지원 범위는 Gemini·OpenAI이며 **Ollama는 현재 `output_schema`를 지원하지 않는다**. `output_schema`가 있으면 예시 없이도 호출할 수 있고, YAML·강제 펜스는 스키마와 함께 쓸 수 없다.
- **라우팅과 기본값** — `gemini-3.5-flash`가 권장 기본값, 대량·비용 민감에는 `gemini-3.1-flash-lite` 권장. `temperature=None`이면 `language_model_params`/`config.provider_kwargs` 값, 그것도 없으면 모델 기본값을 쓴다.

### E. 그라운딩 정렬 — 정확 monotonic DP, difflib 부분 일치, LCS 퍼지 정렬

`WordAligner`(resolver.py 587줄~)가 청크 원문 토큰열 $S$와 추출 텍스트 토큰열 $E$를 맞춘다. 상태는 `AlignmentStatus` 네 값으로 표현되지만 현재 코드가 실제로 부여하는 것은 `MATCH_EXACT`, `MATCH_LESSER`, `MATCH_FUZZY` 셋이고(`MATCH_GREATER`는 `core/data.py`의 enum 정의만 남아 있다), 어디에도 맞지 않으면 세 구간 필드를 모두 비우고 `char_interval = None`으로 남긴다.

1. **정확 일치(기본 `exact_alignment_algorithm="dp"`)** — `_apply_monotonic_exact_matches`가 각 추출의 토큰열이 원문 토큰열에 나타나는 모든 시작 위치를 찾고, `_select_monotonic_matches`가 "추출 출력 순서를 지키는 비겹침 사슬" 중 **매칭 토큰 수 합이 최대**인 선택을 프런티어 DP로 고른다. 같은 점수면 더 일찍 끝나는 사슬을 택해, 같은 이름이 반복되는 원문에서 후보들이 차례대로 배정된다. 선택된 구간은 `MATCH_EXACT`가 된다.
2. **difflib 부분 일치** — DP가 놓친 추출은 `difflib.SequenceMatcher`의 매칭 블록으로 시도한다. 추출 토큰 수가 블록 길이와 같으면 `MATCH_EXACT`, 추출이 더 길면(원문에 일부만 나타남) `accept_match_lesser=True`일 때 `MATCH_LESSER`로 받아들이고 아니면 버린다. 이를 위해 추출들을 구분자(delim)로 이어 붙여 한 번에 정렬한다.
3. **LCS 퍼지 정렬(기본 `fuzzy_alignment_algorithm="lcs"`, `legacy`는 폐기 예정)** — 여전히 맞지 않은 추출만 대상으로, 소문자화와 가벼운 복수형 어간 제거(`s`로 끝나고 `ss`가 아니면 끝 글자 제거)로 정규화한 토큰열에서 **가장 좁은 부분수열 일치 구간**을 찾는다. `_best_lcs_spans`는 $O(n m^2)$ 시간과 $O(m^2)$ 메모리의 롤링 DP로, 각 매치 수 $k$마다 가장 짧은 원문 구간 $[s,e]$를 추적한다(같은 길이면 시작이 이른 쪽). 수용은 두 문턱을 모두 넘어야 한다.

$$
\mathrm{matches} \ge \max\left(1, \left\lceil \tau \cdot |E| \right\rceil\right), \qquad \frac{\mathrm{matches}}{e - s + 1} \ge \rho
$$

기본값은 $\tau = 0.75$(`fuzzy_alignment_threshold`), $\rho = 1/3$(`fuzzy_alignment_min_density`)이다. 첫 식은 "추출 토큰의 75% 이상이 원문에 실제로 있다"는 커버리지 문턱, 둘째 식은 "매칭이 한 구간에 촘촘히 모여 있다"는 밀도 문턱이다 — 흩어진 단어 몇 개를 억지로 붙이는 가짜 일치를 걸러 낸다. 최대 매치 수의 구간이 밀도 문턱을 통과하지 못하면 더 적은 매치 수의 더 촘촘한 구간을 시도한다.
   - **복잡도 상한** — 추출 토큰이 256개를 넘거나 $n \cdot m^2 > 25{,}000{,}000$이면 경고를 남기고 퍼지 정렬을 건너뛴다(그 추출은 미정렬로 남음). `legacy` 알고리즘은 difflib `SequenceMatcher` 비율 최대 창 탐색으로, 결과가 $\tau$ 이상일 때만 받는다.
4. **미정렬 처리** — README는 "LLMs may occasionally extract content from few-shot examples rather than the input text. LangExtract automatically detects this: extractions that cannot be located in the source text will have `char_interval = None`. Filter these out with `[e for e in result.extractions if e.char_interval]`"라고 안내한다. 즉 그라운딩 실패가 곧 예시 암기·패러프레이즈 탐지 신호가 된다.

### F. 다중 패스와 first-pass-wins 병합

`extraction_passes > 1`이면 `_annotate_documents_sequential_passes`가 같은 문서를 전체 범위로 독립 실행한다. 패스마다 같은 프롬프트·예시·파라미터를 쓰고, 결과는 `_merge_non_overlapping_extractions`로 합친다 — 첫 패스의 추출을 먼저 채우고, 뒤 패스의 추출은 이미 채워진 어느 추출과도 **문자 구간이 겹치지 않을 때만** 추가한다. 겹침 판정은 반열린 구간 $[s_1, e_1) \cap [s_2, e_2) \ne \varnothing$, 즉 `start1 < end2 and start2 < end1`이다. 그라운딩되지 않은 추출(`char_interval = None`)은 겹침 검사가 성립하지 않으므로 항상 추가된다. README는 이 과정을 "independent runs of the same extraction task"로 설명하며, 확률적 생성에서 한 번의 실행이 놓친 엔터티를 다른 패스가 회수한다고 적는다.

### G. 배치·병렬과 비용

`batch_length` 기본 10, `max_workers` 기본 10. `batch_length < max_workers`이면 경고하고 `batch_length`만큼만 병렬로 돌린다. `extraction_passes`는 토큰을 `passes`배 다시 처리하므로 비용도 배수로 늘고, `max_char_buffer`를 줄이면 호출 수가 늘어난다. README는 대량·프로덕션에는 유료 Gemini 티어로 처리량을 늘리라 권한다. Vertex AI Batch API는 `language_model_params`에 `vertexai=True`·`project`·`location`·`batch` 설정을 넘겨 켜고, OpenAI Batch API는 `language_model_params.batch`(`enabled`·`threshold`·`poll_interval`)로 켜며 프롬프트 수가 임계 미만이면 실시간 호출로 떨어진다.

### H. 프로바이더 라우터와 플러그인 계약

`providers/router.py`는 패턴 라우터다. `patterns.py`는 `^gemini`, `^o[1-9]`·GPT 계열, Ollama 모델 패턴을 각각 우선순위 10으로 등록하고, `router.resolve(model_id)`가 정규식에 맞는 프로바이더 클래스를 고른다. 세 내장 프로바이더는 `pyproject.toml`의 엔트리포인트 그룹 `langextract.providers`(`gemini`·`ollama`·`openai`)로 발견되며, `@router.register(...)` 데코레이터와 `ModelConfig(model_id=..., provider=..., provider_kwargs=...)`로 명시 선택·우선순위 덮어쓰기가 가능하다. `langextract.plugins`가 엔트리포인트·설치 모듈을 찾아 프로바이더 클래스를 로드한다. 커뮤니티 프로바이더 표에는 AWS Bedrock(`langextract-bedrock`)·LiteLLM(`langextract-litellm`)·Llama.cpp(`langextract-llamacpp`)·Outlines(`langextract-outlines`)·vLLM(`langextract-vllm`) 5개가 등록돼 있고, README는 이들이 커뮤니티 유지·비보증 패키지임을 경고한다. 의존 계층은 `import-linter` 계약 3개로 고정된다 — `providers`는 `inference`를 import 금지, `core`는 `providers`를 import 금지, `core`는 `annotation`·`chunking`·`prompting`·`resolver`를 import 금지.

### I. 예시 정렬 사전 검증

`prompt_validation.py`의 `validate_prompt_alignment`가 런타임 추출 전에 예시를 문서로 취급해 같은 정렬기로 검사한다. 이슈는 두 종류다: `FAILED`(어디에도 정렬 안 됨, `alignment_status is None`)와 `NON_EXACT`(`MATCH_FUZZY`·`MATCH_LESSER`). `prompt_validation_level`은 `OFF`·`WARNING`(기본, 기록 후 진행)·`ERROR`(실패 시 `PromptAlignmentError`), `prompt_validation_strict=True`이면 ERROR 모드에서 NON_EXACT까지 예외로 올린다. 즉 "예시가 원문과 정확히 일치하지 않을 때 개발 중 빠르게 실패"하게 만드는 품질 게이트다.

### J. 직렬화와 시각화

- **JSONL** — `lx.io.save_annotated_documents([result], output_name=..., output_dir=...)`이 `AnnotatedDocument`를 한 줄 한 JSON으로 쓰고(문서 ID가 없는 결과는 건너뜀), `load_annotated_documents_jsonl`로 다시 읽는다. `Dataset`은 CSV의 텍스트 열·ID 열로 `Document`를 만든다.
- **시각화** — `lx.visualize(data_source, animation_speed=1.0, show_legend=True, gif_optimized=True)`는 `AnnotatedDocument`나 JSONL 경로를 받아 자체 완결 HTML 문자열(노트북에서는 `IPython.display.HTML`)을 돌려준다. 클래스별 색 배정, 범례, 추출 순서대로 하이라이트가 커지는 애니메이션, GIF 캡처용 큰 폰트·대비 스타일을 지원한다. 유효한 `char_interval`이 있는 추출만 그린다.
- **장문 사례** — README 예제는 Project Gutenberg의 *Romeo and Juliet*(147,843자·25,976단어, 약 44,000토큰)을 `extraction_passes=3`, `max_workers=20`, `max_char_buffer=1000`, `model_id="gemini-3.5-flash"`로 처리해 **4,088개** 엔터티(고유 인물 153명, character 1,685·emotion 1,524·relationship 879)를 얻은 샘플 출력을 싣는다. 이는 재현 벤치마크가 아니라 예제 실행 예시다.

### K. 귀납적 편향과 설계 철학

- **예시가 곧 스키마이자 작업 정의.** 파인튜닝 대신 few-shot 예시로 행동을 정한다. README는 "Examples drive model behavior"라고 못박고, "The balance between text-evidence and knowledge-inference is controlled by your prompt instructions and example attributes"라며 텍스트 근거와 세계 지식의 비중도 프롬프트가 정한다고 적는다.
- **그라운딩 불가는 조용히 버리지 않는다.** 원문에서 찾지 못한 추출은 삭제하지 않고 `char_interval = None`으로 표시해 호출자가 걸러 내거나 검토하게 한다.
- **보수적 정렬 문턱.** 커버리지 0.75와 밀도 1/3, DP 상한은 "그럴듯한 오정렬"보다 "정렬 실패"를 택하는 편향이다.
- **계층 분리.** `core`가 라우팅·추출을 모르고, `providers`가 추론 계층을 모르게 import-linter로 강제한다.
- **출처 정직성.** README는 "not an officially supported Google product", 의료 예시가 제품이 아니다(진단·치료 조언 아님), 건강용 사용은 Health AI Developer Foundations 이용약관 적용, 인용 시 버전별 Zenodo DOI 사용을 요구한다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2026-12-30 11:10–11:20 KST)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 40,116 / 2,848 / 170 | 생성 / 최근 push | 2025-07-08 / 2026-12-23 (약 533일) |
| Open issues | 210 | 커밋 / 기여자 | 234 / 34 |
| 최신 릴리스 | v1.7.3 (12-22) | 직전 릴리스 | v1.7.2 (11-07)·v1.7.1 (10-08) |
| 저장소 크기 | 13,448 KB | 패키지 버전 | 1.7.3 |
| 패키지 Python | 46파일 13,560줄 | 테스트 | 32파일 27,747줄·814 함수 |
| CI 워크플로 | 12 | 라이선스 | Apache-2.0 |

### B. 정렬 경로 비교 — 같은 추출이 어느 단계에서 어느 상태로 수용되는가

| 단계 | 알고리즘 | 복잡도·상한 | 수용 조건 | 상태·결과 |
| :--- | :--- | :--- | :--- | :--- |
| 정확 DP(기본) | 비겹침 monotonic 사슬 DP, 매칭 토큰 수 최대 | 추출별 원문 내 출현 위치 탐색 + 프런티어 DP | 추출 토큰열이 원문 토큰열과 완전 일치 | `MATCH_EXACT`, 정확 구간 |
| difflib 부분 일치 | `SequenceMatcher` 매칭 블록, delim로 이어 붙인 배치 정렬 | difflib 휴리스틱 | 블록 길이 = 추출 길이 → EXACT, 블록 < 추출 → `accept_match_lesser` | `MATCH_EXACT` 또는 `MATCH_LESSER` |
| LCS 퍼지(기본) | $O(n m^2)$ 롤링 DP, 매치 수별 최소 폭 구간 | $m \le 256$ 토큰, $n m^2 \le 25000000$ 연산 | 매치 수 $\ge \lceil 0.75 \cdot m \rceil$ 그리고 매치 수 / 구간 길이 $\ge 1/3$ | `MATCH_FUZZY` |
| legacy 퍼지(폐기 예정) | difflib 비율 최대 창 탐색 | 창 크기 $m$에서 $n$까지 전수 | 비율 $\ge 0.75$ | `MATCH_FUZZY` |
| 실패 | — | — | 모든 단계 불통과 | `char_interval = None`(호출자가 필터) |

정규화는 소문자화와 "3자 초과·`s` 끝·`ss` 아님"일 때 끝 `s` 제거의 가벼운 복수형 어간 제거다. 즉 "blocks"와 "block"은 퍼지 단계에서 같아지고, 정확 DP에서는 원문 토큰을 소문자만 취해 일치시킨다.

### C. 같은 문제를 푸는 다른 접근과의 위치(개념 비교)

| 접근 | 출력 보장 | 원문 위치 추적 | 스키마 강제 | 검증 시각화 | 비고 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LangExtract** | few-shot 예시 유도 스키마 + `output_schema` 봉투 | **문자 구간**(정확 DP·difflib·LCS 퍼지) | Gemini controlled generation·OpenAI structured outputs | 자체 완결 HTML | Apache-2.0, Python |
| 단순 "JSON으로 뽑아 줘" 프롬프트 | 형식 표류 | 없음 | 없음 | 없음 | 비용 낮음, 검증 불가 |
| 구조화 출력 래퍼(Instructor·Pydantic 검증 일반론) | 타입·스키마 검증 | 없음(또는 모델이 쓴 인용) | 호출별 스키마 | 없음 | 스키마는 강하나 원문 증거는 별도 |
| 문법 제약 디코딩(Outlines 등) | 문법 수준 형식 보장 | 없음 | 토큰 마스크 | 없음 | LangExtract가 플러그인으로 연동(`langextract-outlines`) |
| 전통 NER·규칙 추출(spaCy 등 일반론) | 라벨·구간 | 있음 | 라벨 스키마 | 도구 의존 | 표현력이 라벨·폭 제한 |
| RAG·문서 QA(`graph/HKUDS-LightRAG`·`graph/microsoft-graphrag`·`llm/infiniflow-ragflow` 등) | 답변·인용 | 청크·문장 인용(문자 구간 단위 추출값 아님) | — | 청크 하이라이트 | 질문 답변용이지 사용자 정의 추출 스크립트용이 아님 |

차별점은 **"값 + 문자 구간 + 정렬 상태 + 시각화"를 라이브러리 계약으로 묶은 것**이다. 스키마 강제 디코딩은 다른 도구도 제공하지만, 예시에서 유도한 스키마로 추출하고 다시 원문 토큰에 역정렬해 그라운딩 실패를 상태로 노출하는 흐름은 LangExtract의 고유 조합이다.

### D. 정량적으로 측정되는 것과 아닌 것

- **저장소에서 직접 센 것**: 파일·줄·테스트·워크플로·릴리스 수, 상수(`_FUZZY_ALIGNMENT_MIN_THRESHOLD = 0.75`, `_FUZZY_ALIGNMENT_MIN_DENSITY = 1/3`, `_MAX_LCS_EXTRACTION_TOKENS = 256`, `_MAX_LCS_DP_OPS = 25_000_000`, 기본 `max_char_buffer = 1000`·`batch_length = 10`·`max_workers = 10`·`extraction_passes = 1`), 의존성·엔트리포인트·import-linter 계약.
- **저장소가 제공하는 측정 도구**: `benchmarks/benchmark.py`(토큰화 성능 — 100·1,000·10,000단어, 크기별 10회 반복 평균, `gemini-2.5-flash`·Ollama `gemma2:9b`, 온도 0.0, Gemini 배치 간 8초 대기), `fuzzy_benchmark.py`(퍼지 정렬), 4개 언어 Gutenberg 텍스트(영어 *Alice*·일본어 *Rashomon*·프랑스어 *Alice*·스페인어 *El clavo*).
- **저장소가 보고한 수치(자체 보고, 예제 실행)**: *Romeo and Juliet* 147,843자에서 4,088개 추출·고유 인물 153명(character 1,685·emotion 1,524·relationship 879, 패스 3·워커 20·버퍼 1,000). 정확도·재현율을 견주는 공개 벤치마크 표는 README에 없다 — 이 작업에서 벤치마크를 재실행하지 않았으므로 독립 검증이 아니다.
- **측정하지 않은 것**: 정렬 단계별 오정렬률, 퍼지 문턱 0.75·1/3의 민감도, 패스 수 대비 회수 이득 곡선, 모델별 비용·지연 비교, 210개 열린 이슈의 재현율.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 정렬·그라운딩의 구조적 실패 모드

- **패러프레이즈는 그라운딩되지 않는다.** 모델이 원문을 바꿔 쓰면 정확 일치가 깨지고, LCS 퍼지 문턱(커버리지 0.75)을 못 넘으면 `char_interval = None`으로 떨어진다. 품질 좋은 추출도 "값은 맞는데 근거 표시가 없는" 상태가 될 수 있다. README는 `extraction_text`를 원문 그대로 쓰라는 지시를 프롬프트에 넣으라고 거듭 강조한다.
- **예시 암기 추출.** LLM이 입력이 아니라 few-shot 예시에서 값을 베끼는 경우가 있고, LangExtract는 이를 원문에 없으므로 `char_interval = None`으로 남긴다. 호출자가 필터하지 않으면 결과 목록에 섞여 들어온다.
- **퍼지 정렬의 계산 상한.** 추출 토큰 256개 초과 또는 $n m^2 > 2.5 \times 10^7$이면 퍼지 정렬을 건너뛴다 — 긴 추출·긴 청크 조합에서 미정렬이 늘 수 있다.
- **밀도 문턱의 양날.** 흩어진 매치는 거르지만, 원문에 단어가 흩어져 등장하는 정당한 추출(예: 표 행과 각주가 떨어진 값)도 버려질 수 있다.
- **MATCH_LESSER의 부분 구간.** 추출이 원문 매칭 블록보다 길면 `MATCH_LESSER`로 부분만 그라운딩된다. 어느 부분이 근거인지 해석은 호출자 몫이다.
- **문장 분리 휴리스틱.** `find_sentence_range`는 약어 목록과 문장부호 패턴에 의존하고 "조기 종료를 허용"한다. 도메인 고유 약어(의학·법률)는 문장을 잘못 끊을 수 있다.
- **delim 제약.** 정렬기는 delim이 단일 토큰이어야 하고 추출 텍스트에 delim이 들어가면 `ValueError`를 낸다.

### B. 비용·한도·프로바이더 차이

- **비용 배수.** `extraction_passes`는 토큰을 그만큼 다시 처리하고, 작은 `max_char_buffer`는 호출 수를 늘린다. 장문 예제는 약 44,000토큰이라 "will incur costs" 경고를 달고 Tier 2 Gemini 쿼터를 권한다.
- **모델 수명 주기.** Gemini 모델은 폐기(retirement) 일자가 있어 `gemini-3.5-flash` 같은 기본값이 언젠가 바뀐다. README는 공식 모델 문서를 확인하라 안내한다.
- **프로바이더별 기능 격차.** `output_schema`는 Gemini·OpenAI만 지원하고 Ollama는 미지원. OpenAI는 structured outputs/JSON 모드를 쓰며 `fence_output`·`use_schema_constraints`를 비워 두라고 안내한다. Ollama는 `FormatModeSchema`(JSON 모드)만 노출한다.
- **폐기 예정 파라미터.** `language_model_type`은 v2.0.0에서 제거 예정(v1.7.3에서도 경고), `gemini_schema`는 무시된다. `--` `fence_output=True`와 `output_schema` 조합은 즉시 오류다.
- **배치 모드의 전제.** Vertex AI Batch·OpenAI Batch는 `language_model_params`의 중첩 설정이 필요하고, OpenAI Batch는 임계 미만이면 실시간으로 폴백한다.
- **네트워크 가져오기 위험.** `fetch_urls=True`는 `requests.get`으로 아무 정리 없이 URL을 가져온다 — README가 SSRF(내부 메타데이터·루프백·리다이렉트·DNS 리바인딩) 위험을 경고하고 "신뢰하는 출처일 때만, 샌드박스 안에서" 쓰라 적는다. 기본값 False.
- **API 키 경계.** 최신 커밋(`2f0cef6`)이 "클라우드 API 키를 Ollama에서 멀리하고 `OLLAMA_BASE_URL`을 존중"하도록 고쳤다는 점은, 로컬 엔드포인트로 키가 새지 않게 하는 경계가 실제로 이슈였음을 보여 준다.

### C. 품질·운영·거버넌스

- **예시 설계 의존.** 결과 품질은 예시의 정확도·순서·속성 설계와 프롬프트 문구에 크게 좌우된다. 검증기는 정렬만 검사하고 "순서·클래스 일관성·속성 일관성" 규칙은 강제하지 않는다.
- **열린 이슈 210개, 활발한 변동.** 2025-07-08 생성 후 약 17개월에 v1.7.3, 이슈 210개. 문서·권장 모델다운 값이 릴리스마다 바뀔 수 있다.
- **공식 제품 아님.** "not an officially supported Google product"이며, 건강·의료 용도는 HAI-DEF 약관이 추가로 걸리고, 의료 예시는 제품이 아니라 기능 설명용이다.
- **프로바이더 플러그인의 신뢰 경계.** 커뮤니티 플러그인은 별도 패키지이고 구글이 안전성을 보증하지 않는다. `router.register`의 우선순위 덮어쓰기는 내장 동작을 바꿀 수 있다.
- **시각화 범위.** `visualize`는 첫 문서만 그린다(JSONL에서 첫 `AnnotatedDocument`). 대규모 결과는 HTML 안에서 스크롤·탐색하지만 수천 개를 넘으면 브라우저 부담은 사용자 몫이다.
- **출력 스키마 봉투의 제약.** 스키마는 LangExtract JSON 출력 봉투(`extractions` 배열)를 기술해야 하고, 속성 키 접미사 `<class>_attributes`를 지켜야 한다. 임의의 JSON 스키마를 그대로 넣는 용도가 아니다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

- **런타임**: Python `>=3.10`, `pip install langextract`(OpenAI는 `pip install langextract[openai]`).
- **키 설정**: 환경변수 `LANGEXTRACT_API_KEY`(또는 `.env` 파일), Gemini는 AI Studio 키·Vertex AI 서비스 계정(`language_model_params={"vertexai": True, "project": ..., "location": "global"}`), OpenAI는 `OPENAI_API_KEY` 자동 인식. Ollama는 키 없이 `model_url="http://localhost:11434"`.
- **Docker**: 저장소 루트 `Dockerfile`로 `docker build -t langextract .`, `docker run --rm -e LANGEXTRACT_API_KEY=... langextract python your_script.py`.

### B. 설치·실행 커맨드

```bash
# 설치
python -m venv langextract_env && source langextract_env/bin/activate
pip install langextract                    # Gemini·Ollama 내장
pip install "langextract[openai]"          # OpenAI 추가

# 개발·테스트
pip install -e ".[dev,test]"
pytest tests                               # 32개 테스트 파일
tox                                        # pylint + pytest (Python 3.10·3.11)
```

```python
import langextract as lx
import textwrap

prompt = textwrap.dedent("""\
    Extract characters, emotions, and relationships in order of appearance.
    Use exact text for extractions. Do not paraphrase or overlap entities.
    Provide meaningful attributes for each entity to add context.""")

examples = [
    lx.data.ExampleData(
        text="ROMEO. But soft! What light through yonder window breaks? It is the east, and Juliet is the sun.",
        extractions=[
            lx.data.Extraction(extraction_class="character", extraction_text="ROMEO",
                               attributes={"emotional_state": "wonder"}),
            lx.data.Extraction(extraction_class="emotion", extraction_text="But soft!",
                               attributes={"feeling": "gentle awe"}),
            lx.data.Extraction(extraction_class="relationship", extraction_text="Juliet is the sun",
                               attributes={"type": "metaphor"}),
        ]
    )
]

# 단문 추출 (기본 model_id="gemini-3.5-flash")
result = lx.extract(
    text_or_documents="Lady Juliet gazed longingly at the stars, her heart aching for Romeo",
    prompt_description=prompt,
    examples=examples,
    model_id="gemini-3.5-flash",
)
print([(e.extraction_class, e.extraction_text, e.char_interval, e.alignment_status)
       for e in result.extractions])
print("grounded only:", [e for e in result.extractions if e.char_interval])

# 장문 — 원격 URL(SSRF 주의, fetch_urls 명시), 다중 패스, 병렬, 문맥 창
result = lx.extract(
    text_or_documents="https://www.gutenberg.org/files/1513/1513-0.txt",
    fetch_urls=True,
    prompt_description=prompt,
    examples=examples,
    model_id="gemini-3.5-flash",
    extraction_passes=3,
    max_workers=20,
    max_char_buffer=1000,
    context_window_chars=400,          # 이전 청크 꼬리 문맥
)

# JSONL 저장 → 인터랙티브 HTML
lx.io.save_annotated_documents([result], output_name="extraction_results.jsonl", output_dir=".")
html_content = lx.visualize("extraction_results.jsonl", animation_speed=1.0, show_legend=True)
with open("visualization.html", "w", encoding="utf-8") as f:
    f.write(html_content.data if hasattr(html_content, "data") else html_content)
```

```python
# output_schema로 속성 enum 강제 (Gemini·OpenAI)
output_schema = lx.schema.extractions_schema(
    lx.schema.extraction_item_schema(
        "condition",
        attributes={"status": {"type": "string", "enum": ["present", "absent"]}},
    )
)
result = lx.extract(
    text_or_documents="Patient has hypertension. Patient denies diabetes.",
    prompt_description="Extract medical conditions and classify each status.",
    examples=examples_condition,
    model_id="gemini-3.5-flash",
    output_schema=output_schema,
    temperature=0.0,
)

# Ollama 로컬 모델 (API 키 불필요: ollama pull gemma2:2b && ollama serve)
result = lx.extract(
    text_or_documents=input_text,
    prompt_description=prompt,
    examples=examples,
    model_id="gemma2:2b",
    model_url="http://localhost:11434",
)

# OpenAI Batch API (opt-in, 임계 미만은 실시간 폴백)
result = lx.extract(
    text_or_documents=documents,
    prompt_description=prompt,
    examples=examples,
    model_id="gpt-4o-mini",
    language_model_params={"batch": {"enabled": True, "threshold": 50, "poll_interval": 10}},
)

# 예시 정렬을 빡빡하게 (개발 중 fast-fail)
from langextract.prompt_validation import PromptValidationLevel
result = lx.extract(..., prompt_validation_level=PromptValidationLevel.ERROR,
                    prompt_validation_strict=True)

# 정렬 파라미터 조정
result = lx.extract(..., resolver_params={
    "enable_fuzzy_alignment": True,
    "fuzzy_alignment_threshold": 0.75,
    "fuzzy_alignment_algorithm": "lcs",
    "fuzzy_alignment_min_density": 1 / 3,
    "exact_alignment_algorithm": "dp",
    "accept_match_lesser": True,
})
```

```bash
# 커스텀 프로바이더 스캐폴드
python scripts/create_provider_plugin.py MyProvider --with-schema
```

### C. 재현·연구 활용 포인트

- **체계적 문헌조사·보고서의 "값-근거" 쌍.** 추출마다 문자 구간이 붙으므로 논문·보고서·설문에서 표·수치·주장을 뽑고 원문 위치로 회수·검증하는 워크플로에 직접 쓴다. RAGFlow(`llm/infiniflow-ragflow.md`)의 "claim-evidence 쌍"과 같은 문제를, LangExtract는 **인덱스 구축 없이 호출 시점 추출**로 해결하는 대향점이다.
- **그라운딩 실패율을 측정 가능한 지표로.** `char_interval = None` 비율, `MATCH_EXACT`/`MATCH_LESSER`/`MATCH_FUZZY` 분포는 추출 신뢰도의 정량 지표가 된다. 패스 수·문맥 창·버퍼 크기 변화에 따른 이 분포와 회수를 비교하는 재현 실험이 가능하다(현재 저장소는 이런 표를 제공하지 않음).
- **프롬프트를 계약처럼 검증.** `validate_prompt_alignment`는 예시의 `extraction_text`를 원문에 정렬해 FAILED·NON_EXACT를 보고하는데, 같은 방법으로 새 도메인 예시 세트의 품질을 자동 검사할 수 있다.
- **정렬 알고리즘 연구의 기준선.** 정확 monotonic 사슬 DP(최대 매칭 가중, 비겹침), $O(n m^2)$ LCS 밀도 게이트(0.75·1/3)는 LLM 출력 그라운딩 문헌에서 비교 가능한 구현 사례다. 상한(256토큰·2.5×10⁷연산)과 legacy 경로가 남아 있어 복잡도-정확도 절충을 실측으로 재검토할 수 있다.
- **재현 시 주의.** 예시는 원문 그대로(패러프레이즈 금지)·등장 순서대로 쓰고, `temperature=0.0`, 모델 ID·릴리스 버전(v1.7.3)을 고정하며, Zenodo DOI로 버전을 인용한다. 비용은 `extraction_passes ×` 호출과 청크 수에 비례하므로 소량으로 먼저 추정한다. `fetch_urls=True`는 신뢰 URL·샌드박스에서만 쓴다.
