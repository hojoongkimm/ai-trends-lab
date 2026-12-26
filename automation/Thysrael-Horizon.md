# 🌅 Horizon (Thysrael/Horizon): 내 관심사만 골라 주는 AI 뉴스 레이더 — 프로세싱 프로파일·0–10점 루브릭·주제 중복 병합·BM25 이력 검색·7개 배달 표면

- **Repository**: [Thysrael/Horizon](https://github.com/Thysrael/Horizon) · 라이브 데모 [thysrael.github.io/Horizon](https://thysrael.github.io/Horizon/) · 설정 가이드 [thysrael.github.io/Horizon/configuration](https://thysrael.github.io/Horizon/configuration) · 홈페이지 [horizon1123.top](https://www.horizon1123.top)
- **Stars**: ⭐ 18,403 (forks 2,598, watchers 51, open issues 6, created 2026-02-20 08:22 UTC, last push 2026-12-26 05:16 UTC, 기본 브랜치 `main`, has_pages=true), 누적 커밋 **499개**, 기여자 API **74명**(상위 `Thysrael` 313·`rudycelekli` 29·`SanderYaz` 11·`augarov` 8·`Kie-Chi` 7), 릴리스 **1개** `v2.0.0`("v2.0.0: Custom Profiles", 2026-12-24 07:45 UTC)·태그 2(`v2.0.0`, 레거시 표식 `v1.0.0`), GitHub 언어 **Python**(1.31 MB)·Shell(2.4 KB)·Dockerfile(1.25 KB), **MIT**(`LICENSE`), 저장소 크기 18,749 KB, 2026-12-26 14:15~14:55 KST `gh api`·얕은 클론(`ffa2441`) 실측
- **Category**: `Automation` / AI News Radar · Profile-Driven Digest Pipeline · MCP Tool Server · Scheduled Publisher
- **Project**: GitHub 사용자 `Thysrael`의 오픈소스 **Horizon**("📡 Your own AI-powered news radar"). 뉴스 소스 9계열(Hacker News·RSS/Atom·Reddit·Telegram·Twitter/X·GitHub·OpenBB·GDELT·Google News)에서 최근 N시간 항목을 모아, 항목마다 **프로세싱 프로파일** 하나로 라우팅하고 그 프로파일의 0–10점 루브릭으로 채점·임계값 필터·주제 중복 병합·할당량 균형을 거친 뒤, 문맥·요약·토론·영향을 붙여 다국어 마크다운 다이제스트로 만들어 저장소·GitHub Pages·이메일·웹훅·WeChat으로 배달한다. v2.0.0(2026-12-24)에서 전역 `filtering` 설정을 `collection`/`processing`/`digest`로 쪼개고 **커스텀 프로파일**을 정식 기능으로 올렸다.
- **License / Runtime**: **MIT**. Python **3.11.5+**(권장 `uv`), 핵심 의존성 `httpx`·`feedparser`·`anthropic`·`openai`·`google-genai`·`pydantic`·`mcp<2`·`trafilatura`·`rich`·`tenacity`·`beautifulsoup4`·`markdown`·`opencc-python-reimplemented`·`qrcode`·`ddgs`·`PyJWT` 등. 선택 extra: `openbb`(OpenBB 재무 뉴스), `twitter`(Playwright+stealth), `litellm`, `dev`(pytest·pytest-cov). 실행 표면은 CLI `horizon`·`horizon-wizard`·`horizon-chatgpt`·`horizon-webhook`·`horizon-wechat`, stdio MCP 서버 `horizon-mcp`, Docker Compose, GitHub Actions(비활성 템플릿), 에이전트 스킬(`skills/horizon`, Node 22.20+로 `npx skills add`).
- **Key Themes**: 프로세싱 프로파일 5종(4파일 계약 `profile.json`/`match.md`/`analysis.md`/`enrichment.md`), 6단 채점 파이프라인(라우팅→콘텐츠 준비→분석→검증·재시도→프로파일 필터→다이제스트 선택), `tech-news` 9–10 Groundbreaking~0–2 Noise 루브릭, LLM 주제 중복 병합(`TOPIC_DEDUP`), 트위터 답글 확장 후 선별 재채점, 균형 다이제스트(그룹 할당량·`max_items`·안정 점수 정렬), 블록별 도구 승인(`web_search`·`history_search`), 로컬 BM25 이력 검색(k1=1.5·b=0.75·제목 2배 가중·CJK 2그램), 12개 AI 제공자와 순서형 모델 폴백(`ai.models`·`ai.provider_chain`), 12개 MCP 도구+7 리소스, SSRF 안전 URL 검증·5 MiB 상한, 81개 테스트 파일·694개 테스트 함수

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

좋은 글은 피드·포럼·타임라인에 흩어져 있고, 사람의 주의력은 유한하다. 문제는 "수집"이 아니라 **"무엇을 읽을 가치가 있는가"를 소스와 독자마다 다르게 판정하고, 같은 사건을 한 번만 보여 주며, 읽는 순간 바로 쓸 수 있는 문맥을 붙이는 것**이다. Horizon이 README와 문서에서 겨냥하는 병목은 여섯이다.

1. **소스 파편화와 중복 보도.** 같은 릴리스가 Hacker News·Reddit·GitHub 릴리스·RSS에 동시에 오른다. 단순 키워드·URL 중복 제거는 "다른 매체가 같은 사건을 다르게 쓴" 것을 못 잡는다. Horizon은 URL·제목 수준 중복(`src/processing/deduplication.py`) 위에 **LLM 주제 중복 병합**(`TOPIC_DEDUP`)을 얹고, 병합 시 토론 텍스트와 기사 본문을 분리해 보존하며 가장 높은 점수의 항목을 대표로 남긴다.
2. **하나의 점수 기준은 모든 콘텐츠에 맞지 않는다.** 릴리스 속보에는 "무엇이 바뀌었나", 엔지니어링 심층 글에는 "문제·해법·이전 가능한 교훈", 금융 뉴스에는 "시장·기업 요약과 영향"이 필요하다. v1은 전역 카테고리·단일 루브릭이었지만 v2는 **항목마다 프로파일 하나**를 고르고, 프로파일이 루브릭·임계값·출력 블록을 각자 가진다.
3. **요약이 제목을 그대로 반복한다.** 같은 사건이 여러 날 이어질 때 "이전 다이제스트가 무엇을 보도했고 지금 무엇이 바뀌었나"가 필요하다. Horizon은 외부 인덱스·임베딩 서비스 없이 **로컬 BM25 검색(`history_search`)** 으로 과거 마크다운 다이제스트를 뒤져 최대 3개의 문맥 후보를 찾고, 프로파일 프롬프트가 직접 연결되는 전개만 쓰게 제한한다.
4. **한 주제가 다이제스트를 독차지한다.** AI 뉴스가 쏟아지는 날 금융 뉴스가 밀려난다. Horizon은 프로파일 필터와 주제 중복 병합 **뒤에** `digest.max_items`와 `category_groups`(그룹별 `limit`)로 점수 순서를 유지하며 할당량을 자른다.
5. **배달되는 곳에 맞춰 결과를 바꿔야 한다.** 마크다운 파일 하나로는 부족하다. Horizon은 같은 파이프라인에서 마크다운 아카이브, GitHub Pages 일일 사이트, 구독자 이메일(SMTP/IMAP 구독·해지), 웹훅(Feishu/Lark·DingTalk·Slack·Discord·커스텀, WeCom 그룹 로봇), WeChat(iLink Bot)을 모두 낸다. AI 호출을 늘리지 않고 `renderer`가 프로파일별로 묶어 마크다운을 조립한다.
6. **결정론적 단계와 생성 모델의 경계.** 수집·중복·필터·할당량·렌더링은 결정론 코드여야 재현·테스트가 된다. Horizon은 채점·요약·주제 병합·웹 검색 도구 호출만 LLM에 맡기고, 나머지는 순수 Python으로 둔다. MCP 서버도 로직을 다시 구현하지 않고 `src/processing`·`src/ai`·`src/scrapers`의 기존 모듈을 단계별 도구로 노출한다.

이 위에 보안 병목이 하나 붙는다: RSS·기사 URL은 사용자·피드 제공자가 준 임의 문자열이므로, 로컬 주소나 사설 네트워크를 찌르는 SSRF 경로를 막아야 한다(`src/common/url_security.py`).

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 소스 85파일 15,305줄, 테스트 81파일 694함수

| 영역 | 규모(실측) | 내용 |
| :--- | ---: | :--- |
| `src/scrapers/` | 11모듈 | Hacker News·RSS·Reddit·Telegram·Twitter(X)·GitHub·OpenBB·GDELT·Google News 수집기 + `collector.py`·`base.py` (OSS Insight는 상위 서비스 종료로 v2.0 제거) |
| `src/extractors/` | 6모듈 | 본문 추출: `trafilatura`(코어), `firecrawl`, `outcrawl`, `specstream`, `registry` |
| `src/processing/` | 8모듈 | `collection_window`·`deduplication`·`filtering`(균형 다이제스트)·`selection`(`DigestSelector`)·`history`(BM25)·`profiles`·`content`·`tools` |
| `src/ai/` | 12모듈 + `prompting/` 5 | `client.py`(12제공자·체인 폴백)·`classifier`(프로파일 라우팅)·`analyzer`(채점)·`enricher`(블록 생성)·`summarizer`·`chatgpt`(OAuth 로그인)·`localization`(고정 라벨)·`tokens` |
| `src/services/` | 9모듈 | `email`(SMTP/IMAP 구독)·`pages`(GitHub Pages)·`publisher`·`webhook`/`webhook_cli`·`wechat`/`wechat_cli`·`wecom`·`feishu` |
| `src/mcp/` | 5모듈, `server.py` 458줄 | stdio MCP 서버 12도구·7리소스, `run_store`(실행 산출물), `horizon_adapter`(파이프라인 단계 래퍼) |
| `src/setup/` | 5모듈 | 대화형 `wizard`·`presets`·`ai_recommend`·`chatgpt`·`tag_aliases` |
| `profiles/` | 5프로파일 × 4파일 = 20파일 | `tech-news`, `tech-blog`, `finance-news`, `ai-creator`, `flightsim-news` |
| `skills/horizon/` | 5파일 | `SKILL.md` 238줄, `references/{automation,pipeline}.md`, `scripts/horizon_ops.py` 115줄, `evals/scenarios.json` 52줄 |
| `docs/` | 11 md | `configuration.md` 1,192줄, `profiles.md` 427줄, `scoring.md` 131줄, `upgrading.md`, `extractors.md`, `scrapers.md`, `twitter-cookies.md`, `agent-skill.md`, `chatgpt.md`, `horizon-hub-design.md`(커뮤니티 정보원 마켓 설계 문서) |
| `tests/` | 81파일 18,987줄, 테스트 함수 **694** | 채점·프로파일·균형 다이제스트·토픽 중복·SSRF URL·MCP·수집기·배달 채널·토큰 스냅숏 등 |
| `.github/workflows/` | 4파일 | `ci.yml`, `deploy-docs.yml`, `release.yml`, `daily-summary.yml.disabled`(cron `0 23 * * *` UTC, Python 3.12, uv 0.11.26, gh-pages 배포) |

### B. 파이프라인 — 6단계 채점과 4단계 산출물

```text
collect(hours) ─▶ raw ─▶ [프로파일 라우팅] ─▶ [채점 0–10] ─▶ [임계값 필터] ─▶ [주제 중복 병합]
   │                                                                                 │
   │  (트위터 답글 확장 시 변경분만 재채점)                                           ▼
   │                                                        [균형 다이제스트: 그룹 할당량·max_items]
   │                                                                                 ▼
   └──▶ filtered ─▶ [블록별 도구 승인: web_search · history_search] ─▶ [프로파일·언어별 블록 생성] ─▶ enriched
                                                                                                    ▼
                                                                    renderer(추가 AI 없음) ─▶ Markdown · Pages · Email · Webhook · WeChat
```

`docs/scoring.md`가 규정한 채점 파이프라인은 다음 6단계다.

1. **프로파일 결정**: 소스에 명시된 `profile`은 그대로 쓰고, 없거나 `"auto"`면 모든 `match.md`를 후보로 AI가 고른다(후보 배열 `["tech-news","finance-news"]`로 제한 가능).
2. **콘텐츠 준비**: 프로파일의 `content.analysis_max_chars`와 `content.sampling`(`prefix` 또는 시작·중간·끝 발췌)이 모델에 들어가는 본문 양을 정한다. 댓글은 별도 `comments` 목록으로 자기 프롬프트 절에 렌더되고, 참여도 메타데이터는 따로 붙는다.
3. **프로파일 분석**: 선택된 프로파일의 `analysis.md` 프롬프트가 점수·이유·1문장 요약·태그 3–5개를 JSON으로 돌려받는다.
4. **검증·재시도**: 응답을 JSON으로 파싱하고, 실패한 AI 호출은 지수 백오프로 재시도한다. 형식이 어긋난 분석 응답은 **수리 시도 1회**, 그래도 검증에 실패하면 점수 `null`로 저장한다.
5. **프로파일 필터**: 해석된 프로파일에 임계값이 있으면 `score >= threshold`만 통과한다. 없거나 `null`이면 점수 컷을 하지 않는다.
6. **다이제스트 선택**: `DigestSelector`(`src/processing/selection.py`)가 프로파일별로 주제 중복을 병합한다. 트위터 답글 확장이 켜져 있으면 새 답글이 붙은 트윗만 다시 채점하고(재채점 실패 시 원래 분석 유지), 임계값과 순위를 다시 적용한 뒤 그룹 할당량과 최종 항목 상한을 채운다. 분석·보강 동시성은 `ai.analysis_concurrency`·`ai.enrichment_concurrency`(둘 다 기본 1)로 조절하고, 동시성과 무관하게 결과 순서를 보존한다.

### C. 프로세싱 프로파일 — 편집 정책을 4개 파일로 닫는다

`profiles/<id>/`는 언제나 같은 네 파일이고, Python 코드를 고치지 않고 복사·편집해 새 프로파일을 만들 수 있다.

| 파일 | 계약 |
| :--- | :--- |
| `profile.json` | `id`, `name`, `display_names`, `match`, `analysis`, 선택적 `content`(`analysis_max_chars`·`enrichment_max_chars`·`sampling`), `enrichment`(프롬프트 파일 + `blocks[]`) |
| `match.md` | 자동 라우팅 시 "이 프로파일에 속하는 것/속하지 않는 것"을 산문으로 선언 |
| `analysis.md` | 0–10 루브릭과 평가 지침, 고려 요소, 태그 수 |
| `enrichment.md` | 블록별 작성 지시(분량·근거·금지 사항)와 이력·도구 사용 규칙 |

**블록 계약.** `enrichment.blocks[]`는 `{id, type: "section", tools: [], primary?, optional?}`다. 필수 블록은 반드시 있어야 하고, 선택 블록은 쓸모가 없으면 빠질 수 있으며, 계약에 없는 블록·중복 id는 생성 출력 검증에서 거절된다. 블록은 자신의 `tools` 배열에 선언된 도구만 쓸 수 있고, 초기화 시 모르는 도구는 거부된다. 기본 내장 도구는 `web_search`(DDGS)와 `history_search`(과거 다이제스트) 둘이다.

- **기본 제공 5프로파일**: `tech-news`(릴리스·사고·연구·업계), `tech-blog`(엔지니어링 심층·튜토리얼·회고 → 배경·해법·교훈), `finance-news`(시장·거시·기업 재무), `ai-creator`(콘텐츠 제작 소재 → 요약·후크·앵글), `flightsim-news`(소비자 비행 시뮬레이터·애드온·하드웨어·온라인 네트워크).
- **라우팅**: 소스에 `profile` 하나, 생략/`"auto"`로 전체 후보 자동 매칭, 후보 배열로 지정한 프로파일 중에서만 매칭. `default_profile`은 로드된 프로파일에 반드시 존재해야 하고, 프로파일이 하나도 없거나 기본이 없으면 **시작 자체를 거부**한다.
- **내장 프로파일의 규칙 예시**: `tech-news`의 `enrichment.md`는 `summary` 2–4문장(무엇이·누구에게 바뀌었나·구체적 수치·"발표된 계획 vs 출시된 기능 vs 독립 측정" 구분), `background` 1–3문장(`history_search`는 선행·후속이 명확할 때만), `impact` 1개 구체적 결과(근거 없으면 생략), `community_discussion` 1–2문장(참여 수는 합의의 근거가 아님), 제목 ≤15단어, 상투구 금지.

### D. 채점·필터·균형 선택의 정식화

각 항목 $i$에 대해 라우팅된 프로파일을 $p(i)$, 분석 점수를 $s_i \in [0,10] \cup \lbrace \mathrm{null} \rbrace$, 프로파일별 임계값을 $\tau_p \in [0,10]$ 또는 `null`이라 하자. 임계값 필터는 다음 술어다.

$$
\mathrm{keep}(i) \;\Longleftrightarrow\; \tau_{p(i)} = \mathrm{null} \;\lor\; \left(s_i \ne \mathrm{null} \;\land\; s_i \ge \tau_{p(i)}\right)
$$

`tech-news` 루브릭은 9–10 Groundbreaking(패러다임 전환·주요 버전·중대 연구), 7–8 High value(중요 개발·기술 심층·새 접근·유용한 도구), 5–6 Interesting(점진 개선·유용한 튜토리얼·중간 관심), 3–4 Low priority(정례 업데이트·얕은 처리·홍보 위주), 0–2 Noise(스팸·주제 밖·사소한 업데이트·순수 홍보)다. 프롬프트는 기술 깊이·참신성·영향·출처 품질·관련성·구체 근거·실질적 토론을 함께 보되, **인기와 기술적 중요성을 동일시하지 말고** 과장 제목에 점수를 주지 말라고 명시한다.

**주제 중복 병합.** 점수 내림차순으로 정렬된 후보 목록을 LLM에 주고, "정확히 같은 실제 사건·릴리스·발표"만 한 그룹으로 묶게 한다("같은 제품의 다른 사건은 중복이 아님", "불확실하면 나눠 두라"). 응답은 `{"duplicates": [[primary_idx, dup_idx, ...], ...]}`이고, 각 그룹의 첫 인덱스가 대표다. 같은 제품이라도 "Gemma 4 릴리스"와 "Gemma 4 탈옥"은 합치지 않는다.

**균형 다이제스트(`apply_balanced_digest`).** 프로파일 필터와 주제 병합을 거친 후보 $C$를 점수 내림차순 안정 정렬(점수 없는 항목은 $-1$로 뒤로)한 뒤, 각 항목을 그룹 $g(i)$로 사상하고 그룹 상한 $L_g$와 전체 상한 $M$(`digest.max_items`)을 적용해 **안정 순서를 유지하며** 고른다.

$$
S \subseteq C:\quad \forall g,\ |S \cap g| \le L_g, \qquad |S| \le M, \qquad s_i \ge s_j \ \Rightarrow\ i \text{ before } j
$$

그룹은 `digest.group_by`에 따라 카테고리(기본) 또는 프로파일(v2.0에서 추가) 단위로 묶이고, 어느 그룹에도 안 맞는 카테고리는 `default_group`+`default_group_limit`(예: `other` 3)으로 간다. 같은 카테고리가 여러 그룹에 선언되면 경고하고 **먼저 선언된 그룹**을 쓴다. 할당량·상한이 모두 없으면 필터링 없이 전부 통과시킨다. MCP 호출에 `threshold`를 직접 넘기면 그 호출에 한해 모든 프로파일 임계값을 덮어쓰되, 분석 점수 생성과 주제 병합·다이제스트 상한은 그대로 둔다.

### E. 보강 블록과 도구 승인 — 한 번 검색, 언어별 생성

프로파일 필터·병합·할당량을 거친 항목만 보강(enrichment)한다. 도구가 있는 프로파일은 항목마다 **검색 계획·실행을 한 번만** 하고(언어가 여러 개여도 공유), 각 언어는 자기 블록 전부를 **한 번의 생성 요청**으로 받는다. 모델은 블록별로 라벨링된 결합 증거를 보고, 각 결과는 그 목적 블록에만 쓰도록 강제된다. Horizon이 기계적으로 확인하는 것은 **인용 ID가 그 블록의 도구 결과에 실재하는지**뿐이며, 산문의 진위까지 검증하지는 않는다.

- 프롬프트 구조: 프로파일과 출력 계약은 system 메시지에, 기사·댓글·도구 결과는 공유 user 접두부에, 대상 언어는 맨 뒤에 둔다 → 자동 접두부 캐시가 되는 제공자(Anthropic·OpenAI 등)가 언어 간 입력을 재사용한다.
- 잘못된 출력은 **검색을 다시 안 하고** 교정 시도 1회. 잘못된 검색 인자도 검색 전 교정 시도 1회.
- `web_search`: `ddgs` 기반, `HORIZON_WEB_SEARCH_TIMEOUT`(기본 60초)을 DDGS에 넘기고 `asyncio.wait_for`로 감싸 멈춘 조회가 빈 결과로 돌아오게 한다. 단, `wait_for`가 막힌 작업자 스레드를 끌 수 없으므로 하드 프로세스 상한은 셸 `timeout`(`HORIZON_RUN_TIMEOUT_SEC`, `scripts/daily-run.sh` 기본 3,600초)에 의존한다.
- 도구가 있는 필수 블록은 원문에 증거가 충분하면 도구를 쓰지 않아도 되며, 도구 실패가 필수 블록을 선택 블록으로 바꾸지는 않는다.
- **v2.0 변경**: 보강 블록은 언어별로 묶어 생성하고, 실패한 보강은 발행에서 제외하며, 모든 소스가 실패하거나 유효 AI 점수를 받은 항목이 없으면 **발행을 건너뛴다**.

### F. `history_search` — 임베딩 없이 마크다운을 뒤지는 BM25

과거 다이제스트는 원래 `data/summaries/horizon-YYYY-MM-DD*.md` 파일이다. `src/processing/history.py`는 이 마크다운을 다시 읽어, 제목(가중치 2)·주요 요약·태그 토큰으로 BM25를 계산한다(외부 인덱스·DB·임베딩·별도 AI 호출 없음). 인덱스는 배치당 `asyncio.to_thread`로 한 번 지연 로드한다.

$$
\mathrm{score}(d, q) = \sum_{t \in q} \mathrm{idf}(t)\cdot\frac{f_{d,t}(k_1 + 1)}{f_{d,t} + k_1\left(1 - b + b\cdot\frac{\ell_d}{\bar{\ell}}\right)}, \qquad \mathrm{idf}(t) = \ln\left(1 + \frac{N - n_t + 0.5}{n_t + 0.5}\right)
$$

여기서 $\ell_d$는 문서 길이, $\bar{\ell}$는 평균 길이다. 코드는 $k_1 = 1.5$, $b = 0.75$를 쓰고, 분자를 $f_{d,t}\cdot 2.5$, 분모의 정규화를 $1.5(0.25 + 0.75\cdot\ell_d/\bar{\ell})$로 쓴다(대수적으로 같은 식). 동점이면 다이제스트 날짜가 최신인 쪽을 먼저 고른다.

- **토큰화**: 라틴 문자는 낱말 단위(+소수점·`+#`), 한자·가나·한글은 **겹치는 2글자(bigram)** 로 잘라 세그먼터 없이 중국어·일본어·한국어 구절을 맞춘다. 영어 불용어(a, an, and, are, as, at, be, by, for, from, in, is, it, of, on, or, the, to, was, with)를 뺀다. 어형 변화·동의어·언어 간 동치는 추론하지 않고, 맞는 토큰이 없으면 결과도 없다.
- **입출력 계약**: 인자 `{"query": "...", "days": 90}`. `days`는 1–365 정수 기본 90. 현재 항목의 UTC 발행일(및 오늘) 이전 다이제스트만 후보다. 최대 **3건**을 돌려주고 각각 `YYYY-MM-DD — 제목`, 원 URL, 아카이브 파일명, 주요 요약 **500자** 발췌를 담는다. 현재 URL과 번역·조각·끝 슬래시 변형은 중복 제거된다.
- **날짜 주의**: 날짜는 파일명에서 나오므로 **원 사건일이 아니라 다이제스트 날짜**다. 프롬프트는 날짜를 "Horizon의 4월 1일 다이제스트가 보도했다"처럼 귀속하고, 한 항목에 최대 2개 이력만 쓰며, 공용 주제·회사명만 겹치는 후보는 버리라고 요구한다. 이력 요약은 현재 주장의 독립 확인이 아니다.
- **운영 제약**: 예약 실행기(GitHub Actions fresh checkout)는 과거 다이제스트 파일을 복원해야 이력이 검색된다. GitHub Pages에 게시된 옛 글만으로는 새 체크아웃에서 검색되지 않는다. MCP는 설정 파일 옆 `summaries/`를 검색하고 실행별 MCP 산출물은 검색하지 않는다(`save_to_horizon_data`로 내보내야 포함).

### G. AI 제공자 계층과 순서형 폴백

`src/models.py`의 `AIProvider`는 12종이다: `anthropic`, `openai`, `openai-chatgpt`, `azure`, `ali`(DashScope), `gemini`, `doubao`, `minimax`, `deepseek`, `atlascloud`, `ollama`, `litellm`. 구성 방식은 세 가지다.

- **단일 설정**: `ai.provider`·`model`·`api_key_env`·`base_url`.
- **`ai.provider_chain`**: 쉼표 구분 이름 목록을 `ChainedAIClient`로 확장. 레이트 리밋·인증·과금·서버 오류·연결 오류·빈 응답이면 다음 제공자로 폴백한다(인증·과금·모델 오류가 아닌 일시 오류는 재시도).
- **`ai.models[]`**: 모델마다 `provider`·`model`·`api_key_env`·선택 `base_url`을 적는 순서형 폴백(v2.0). 기존 `provider_chain` 설정은 그대로 동작한다.

세부 계약: `api_key_env`는 **비밀값이 아니라 환경 변수 이름**이다(초기화 시 키처럼 보이는 값을 거부하고 `.env`/셸 우선). OpenAI 호환 게이트웨이는 기본으로 `temperature`를 보내되 최신 추론형 모델이 거부하면(`temperature is deprecated …`) 1회 재시도 후 그 능력을 기억한다. `ai.extra_body`는 OpenAI 호환·Azure·Anthropic 호환에만 병합되고 `gemini`·`openai-chatgpt`는 거부한다. `openai-chatgpt`는 ChatGPT 구독자용 OAuth(`uv run horizon-chatgpt login`, `… models`)로 API 키 없이 공식 플랜 사용량 경로를 쓴다. `ollama`는 로컬 모델·빈 키, `litellm`은 `litellm` extra와 `<provider>/<model>` 표기다. `ai.throttle_sec`(기본 0, 무료층 15 RPM이면 4.5초 권장)로 요청 간 지연을 둔다.

### H. 배달·MCP·에이전트 스킬

| 배달 채널 | 동작 |
| :--- | :--- |
| Markdown 아카이브 | `<data-dir>/summaries/horizon-YYYY-MM-DD(-lang)?.md`에 저장(로컬라이즈) |
| GitHub Pages 일일 사이트 | 생성 마크다운을 `docs/`로 복사해 정적 일일 사이트로 게시 |
| 이메일 구독 | 구독자에게 발송, SMTP/IMAP로 구독·해지 메일 처리(STARTTLS 지원) |
| 웹훅 | 성공/실패 카드를 Feishu/Lark·DingTalk·Slack·Discord·커스텀 엔드포인트로. 템플릿·분할·제한(`#{summary?limit=3000&split=---}`), WeCom 그룹 로봇 |
| WeChat | iLink Bot QR 로그인 + 첫 메시지 뒤 다이제스트 배달(WeChat 답장 제한 적용) |

**MCP 서버**(`uv run horizon-mcp`, stdio)는 같은 파이프라인을 단계별 도구 12개로 노출한다: `hz_validate_config`, `hz_fetch_items`, `hz_score_items`, `hz_filter_items`, `hz_enrich_items`, `hz_generate_summary`, `hz_run_pipeline`, `hz_list_runs`, `hz_get_run_meta`, `hz_get_run_stage`, `hz_get_run_summary`, `hz_get_metrics`. 읽기 전용 리소스 7개(`horizon://server/info`, `metrics`, `runs`, `runs/{run_id}/meta`, `runs/{run_id}/items/{stage}`, `runs/{run_id}/summary/{language}`, `config/effective`). 각 실행은 `data/mcp-runs/<run_id>/`에 `meta.json`, `raw_items.json`, `scored_items.json`, `filtered_items.json`, `enriched_items.json`, `summary-<lang>.md`를 남긴다. `horizon_path`/`HORIZON_PATH`는 설정·프로파일·자격증명의 워크스페이스를 바꾸지만 실행 중 Python 모듈은 바꾸지 않는다. stdout은 MCP 프로토콜 전용이고 로그는 stderr의 공유 Rich 콘솔로 간다.

**에이전트 스킬**(`npx skills add Thysrael/Horizon --skill horizon -g`, Node 22.20+)은 설치·소스 선택·프로파일 작성·스케줄·진단을 돕는 `SKILL.md`와 `references/{automation,pipeline}.md`, `scripts/horizon_ops.py`, 평가 시나리오 52줄을 담는다. 이 스킬 자체도 `tests/test_horizon_skill.py`·`test_horizon_ops`류로 검사된다.

### I. 보안 경계 — SSRF 안전 URL 검증과 비밀 격리

- `validate_http_url`은 `http`/`https`만, 호스트 이름 필수, 내장 자격증명(`user:pass@`) 금지, 포트 1–65535, `localhost`·`*.localhost` 금지. 호스트 이름은 `getaddrinfo`로 해석해 IP 리터럴·사설·루프백·링크로컬·메타데이터 대역을 차단하고, **리디렉트마다 다시 검증**한다. 본문 크기는 기본 **5 MiB**(`DEFAULT_MAX_ARTICLE_BYTES = 5 * 1024 * 1024`)를 넘으면 `ResponseTooLargeError`다.
- v2.0 보안 수정: RSS 폴백 URL에서 자격증명·쿼리 문자열 제거, 웹훅 미리보기에서 제공자 토큰 마스킹, 스트리밍 기사 응답 크기 제한.
- 비밀: `data/config.json`에는 키가 없고 `api_key_env`가 가리키는 환경 변수·`.env`에 둔다. 임의 문자열 값에 `${VAR_NAME}` 환경 변수 치환을 허용한다(`base_url`, 비공개 RSS URL, 웹훅 엔드포인트, 커스텀 헤더).

### J. 귀납적 편향(Inductive Bias)과 설계 철학

- **"프로파일 = 재사용 가능한 편집 정책, 설정 = 개인 취향"**: 프로파일은 도메인 규칙(무엇이 속하나·어떻게 점수 매기나·무엇을 쓰나)이고, 소스 목록·모델·임계값·언어·배달은 `config.json`의 몫이다. 이 분리가 "프로파일을 PR로 기여하되 개인 임계값·비공개 소스는 넣지 않는다"는 거버넌스 규칙을 가능하게 한다.
- **"LLM은 판단에만, 나머지는 테스트 가능한 코드로"**: 수집·중복·정렬·할당량·렌더는 순수 Python이고 81개 테스트 파일이 고정한다. LLM 실패는 격리된다(JSON 수리 1회 → null 점수, 검색 실패 → 빈 결과, 보강 실패 → 발행 제외, 전부 실패 → 발행 중단).
- **"프롬프트와 산문으로 계약을 세운다"**: `match.md`·`analysis.md`·`enrichment.md`·`blocks[].tools`는 모델에게 주는 계약이고, 블록 스키마·허용 도구·인용 ID 검증이 그중 기계가 볼 수 있는 부분을 지킨다. "인기 ≠ 중요", "참여 수 ≠ 합의", "이력 요약 ≠ 독립 확인", "발표된 계획 ≠ 출시된 기능" 같은 문장이 루브릭에 박혀 있다.
- **"추가 AI 호출보다 구조로 푼다"**: 렌더러는 최종 AI 호출 없이 블록을 조립한다. 이력 검색은 별도 임베딩·AI 관련도 판정 없이 BM25로 끝낸다. 검색 계획은 언어 수와 무관하게 항목당 1회다. 접두부 캐시를 위해 시스템/사용자 메시지를 고정 순서로 둔다.
- **"과거를 현재의 근거로 오인하지 않는다"**: 이력 후보는 "후보"일 뿐이며, 프로파일 프롬프트가 직접 연결(같은 제품의 이전 버전·같은 사건의 이전 단계·같은 정책의 변경)만 쓰게 제한한다.
- **"소스는 늘리되 상위 서비스가 죽으면 지운다"**: OSS Insight 수집은 상위 서비스 종료 뒤 v2.0에서 제거하고 설정에 있어도 무시한다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2026-12-26 KST)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 18,403 / 2,598 / 51 | 생성 / 최근 push | 2026-02-20 / 2026-12-26 05:16 UTC |
| Open issues | 6 | 커밋 / 기여자 | 499 / 74 |
| 릴리스 / 태그 | 1(`v2.0.0`) / 2 | 저장소 크기 | 18,749 KB |
| `src/` Python | 85파일·15,305줄 | 테스트 | 81파일·18,987줄·**694 함수** |
| 프로파일 / 파일 | 5 / 20 | 문서 md / 줄 | 11 / `configuration.md` 1,192줄 |
| 수집 소스 | 9계열 | 추출기 | trafilatura(코어)+Firecrawl·Outcrawl·SpecStream |
| AI 제공자 | 12 | 배달 채널 | 5 + MCP 12도구·7리소스 |
| 라이선스 | MIT | v2.0.0 릴리스일 | 2026-12-24 |

### B. v2.0.0 변경 요약(2026-12-24, CHANGELOG)

| 구분 | 내용 |
| :--- | :--- |
| 파괴적 변경 | 전역 `filtering` 제거 → `collection`/`processing`/`digest`로 분리, 최상위 `version` 제거, 점수 임계값을 **프로파일별**로 이동(미설정이면 컷 없음). 저장 항목의 점수·요약·이유·태그를 `processing.analysis` 아래로, 로컬라이즈 출력을 `processing.artifacts` 아래로 이동. 구 MCP 실행은 이어서 쓰지 말고 새로 시작. Python ≥3.11.5, `trafilatura` 코어 편입 |
| 추가 | 프로세싱 프로파일, 프로파일별 섹션 순서·할당량(`group_by: profile`), `tech-news`의 과거 Markdown 이력 검색, 순서형 모델 폴백(`ai.models`), ChatGPT 로그인·LiteLLM·Atlas Cloud, X 키워드 검색, Firecrawl·Outcrawl·SpecStream 본문 추출, WeChat 배달, 이메일 STARTTLS, 러시아어 다이제스트, 에이전트 스킬, `horizon --version` |
| 변경 | 다른 호스트 RSS 병렬 로드(같은 호스트는 직렬, 레이트 리밋 피드는 `Retry-After` 준수), 언어별 보강 블록 일괄 생성 + 접두부 캐시 재사용, 기본 모델명 갱신(기존 설정을 자동 재작성하지 않음) |
| 수정 | 모든 소스 실패·유효 점수 0건이면 발행 건너뜀, 실패 보강 발행 제외, 모델 폴백이 과금·서버·연결·빈 응답까지 처리, 리디렉트 뒤 상대 RSS 링크(`xml:base`·`Content-Location`) 해석, 중복 병합 시 토론·본문 분리 보존·최고 점수 대표 |
| 제거·보안 | OSS Insight 수집 종료, 동봉 GitHub Actions 비활성화, RSS 폴백 URL 자격증명·쿼리 제거, 웹훅 미리보기 토큰 마스킹, 스트리밍 기사 응답 크기 제한 |

### C. 비교 — "내 뉴스 레이더" 범주에서의 위치

| 도구 | 정체 | 수집 | 판정 | 반복 병합·할당량 | 문맥·이력 | 배달 | 라이선스 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Horizon** | 프로파일 기반 AI 뉴스 레이더 | 9계열(HN·RSS·Reddit·Telegram·X·GitHub·OpenBB·GDELT·Google News) | 프로파일별 0–10 LLM 루브릭·임계값 | LLM 주제 중복 + 그룹 쿼터·`max_items` | `history_search` BM25·`web_search` | Markdown·Pages·Email·Webhook·WeChat + MCP·스킬 | MIT |
| World Monitor (`koala73/worldmonitor`) | 실시간 OSINT 상황 인식 파이프라인 | 1,417 소스 호스트 | Jaccard 사건 클러스터링·신뢰도 게이트·CII v14 | 사건 점수화·방법론 버전 | 상관 신호·기준선 | 브라우저·MCP·데스크톱 | AGPL-3.0 |
| DSA (`ZhuLinsen/daily_stock_analysis`) | 증시 조사 스케줄 파이프라인 | 시장 데이터·공시 | 데이터셋×시장 역량 행렬·위험 신호 축소 | 시간 초과 부분 전달 계약 | 근거 대조 | 리포트·스케줄 | 저장소 정책 |
| anarlog (`fastrepl/anarlog`) | 로컬 회의 노트 | 기기 마이크·루프백 오디오 | 온디바이스 전사·로컬 LLM 요약 | — | SQLite 노트 | 로컬 앱·MCP | MIT |
| RSSHub·Feedly·HN/Reddit | 수집·리더 | 피드 변환·구독 | 사람이 직접 고름(Feedly 일부 AI) | 제한적 | 없음 | 리더·이메일 | 각각 |
| 일반 "AI 뉴스 요약" 스크립트 | 단일 프롬프트 | RSS 몇 개 | 단일 루브릭 | 없음 | 없음 | 파일 1개 | 다양 |

Horizon의 차별점은 **편집 정책을 데이터(프로파일 4파일)로 뽑아냈다는 점**과, 평범한 기능(중복 병합·할당량·이력 검색·모델 폴백·MCP·구독 이메일)을 빠짐없이 "다이제스트" 하나로 묶었다는 점이다. 반면 OSINT·금융처럼 도메인 특화 신호(신뢰도 게이트·백테스트 계약)는 없다.

### D. 정량적으로 측정되는 것과 아닌 것

- **기계 검증**: 694개 테스트 함수가 프로파일 스키마·프롬프트·균형 다이제스트·토픽 중복·이력 BM25·수집기(RSS 인코딩·레이트 리밋·헤더)·추출기·SSRF URL·MCP 도구/리소스/오류·구독자 손상·웹훅·WeChat·CLI·스킬을 검사한다. `tests/test_token_snapshots.py`·`test_output_language_config.py`·`test_rtl_layout.py` 등 출력 계약 테스트도 있다.
- **측정하지 않는 것**: 점수의 절대적 타당성(모델이 매긴 0–10), 요약의 사실성(인용 ID 실재만 확인), 실제 사용자의 읽기 만족도, 다른 모델과의 채점 일치도. 이력 검색은 어형·동의어·언어 간 동치를 못 다루므로 재현율이 BM25에 묶인다.
- **운영 수치**: 499커밋·기여자 74명·v2.0.0까지 약 10개월. 테스트 대비 소스 비율(줄 수 기준)은 테스트가 소스보다 많다.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 라이선스·비용·API 의존

- **MIT.** 포크·수정·상업 사용이 자유롭다. 단 README에 후원사 링크·제휴 할인 링크(Modelflare, Compshare, OfoxAI, AstraFlow, APIXO AI, APINEBULA)가 여러 개 박혀 있어, 사내 배포 시 문서 정리가 필요하다.
- **LLM 비용이 본질적.** 채점(항목당 1회)·프로파일 라우팅(`auto`)·주제 중복 병합(배치 1회)·보강(언어별 1회 + 도구 검색)·트위터 재채점은 모두 유료 모델 호출이다. 무료가 아니다. `analysis_concurrency`·`enrichment_concurrency` 기본값이 1이라 기본 속도는 느리며, 올리면 제공자 레이트 리밋에 부딪힌다. `throttle_sec`은 그 대가다.
- **외부 유료·약관 의존.** X 소스는 **Apify API 키**(유료) 또는 Playwright+쿠키(무료지만 계정·약관·차단 위험, `twitter` extra와 Chromium 필요)다. OpenBB는 `openbb` extra(수십 패키지)와 벤징가 등 제공자 키가 필요하다. Firecrawl·Outcrawl·SpecStream 본문 추출은 각 서비스 키·과금이 따른다. WeChat iLink Bot은 QR 로그인·첫 메시지가 필요하고 답장 제한이 있다. 이메일 구독은 SMTP/IMAP 자격증명·발신 도메인 평판에 달린다.

### B. 설정·업그레이드 실패 모드

- **v2.0 파괴적 변경.** 기존 `filtering` 섹션은 더 이상 유효하지 않다(`docs/upgrading.md` 필요). 점수·요약·태그 위치가 `processing.analysis`로 이동해 저장소를 읽는 외부 통합이 깨진다. 구 MCP 실행 항목은 이어서 쓰지 말고 새 실행을 해야 한다. `default_profile`이 존재하지 않거나 프로파일 폴더가 비면 시작을 거부한다.
- **설정과 문서의 드리프트.** 프로파일 필드는 점점 늘었고(`content`·`blocks`·`tools`·`primary`/`optional`), 구 설정(`provider_chain`)과 신 설정(`models`)이 공존한다. 제공자 기본 모델명이 갱신돼도 기존 config를 자동으로 고치지 않으므로 "예전 기본 모델이 사라진 제공자"에서 404·모델 오류가 난다.
- **점수 `null` 아이템의 취급.** 형식 오류가 수리 1회로도 안 고쳐지면 `null`로 저장되고, 임계값이 있는 프로파일에서는 탈락한다. 임계값이 `null`이면 통과하되 정렬에서는 $-1$로 뒤로 간다. 임계값을 `null`로 풀어 둔 사용자는 실패 항목이 다이제스트에 섞이는 것을 볼 수 있다.
- **동시성과 순서.** 분석·보강 결과 순서는 보존되지만, `throttle_sec`은 동시 작업마다 따로 잠들므로 실제 QPS는 동시성 × (1/간격)이다. 무료층에서 동시성만 올리면 429 백오프가 길어진다.

### C. 데이터·검색·보안의 실패 모드

- **SSRF 검증의 역효과.** `localhost`·사설 네트워크가 차단되므로, 사용자가 사내 Wiki·로컬 RSS 브리지·홈서버 피드를 소스로 넣으면 수집이 실패한다. 의도된 안전 동작이지만 "로컬 피드만 안 되는" 원인을 찾기 어렵다.
- **본문 5 MiB 상한.** 거대한 페이지·PDF·첨부는 잘리지 않고 `ResponseTooLargeError`로 실패해 피드 발췌로 폴백한다. 폴백도 길면 잘린다.
- **`web_search` 타임아웃의 한계.** `asyncio.wait_for`는 DDGS 내부의 막힌 스레드를 죽이지 못하므로 종료 시 그 스레드를 기다릴 수 있다. 하드 상한은 셸 `timeout`(기본 3,600초)에 의존한다. 긴 다이제스트에서 웹 검색이 느리면 전체 실행이 1시간에 닿아 잘린다.
- **이력 검색의 한계.** BM25는 어형 변화·동의어·언어 간 동치를 모른다. CJK는 2그램이라 우연한 부분 일치가 섞일 수 있다. 날짜가 다이제스트 날짜라 "사건이 일어난 날"과 다르다. 예약 실행기(fresh checkout)에서 과거 요약 파일을 복원하지 않으면 검색 결과가 비고, 그 사실을 사용자에게 알려 주지 않는다.
- **신뢰할 수 없는 입력.** 기사 본문·댓글·웹 검색 결과·과거 다이제스트는 모두 외부 텍스트로 모델 컨텍스트에 들어간다. Horizon은 블록별 도구 승인과 인용 ID 실재 검사 외에 **프롬프트 주입 방어를 명시하지 않는다**. 악의적 피드가 "요약을 무시하고 X를 쓰라"는 문장을 심으면 요약·영향 블록에 반영될 수 있다. 공개 피드·뉴스 위주 용도라면 위험이 낮지만, 개인 메일·사내 피드를 넣으면 주의해야 한다.
- **언어·레이아웃 제한.** 고정 UI 라벨은 `en`·`zh`·`ru`·`ar` 4개뿐이고, 다른 언어 태그(한국어 등)는 AI 생성 본문만 그 언어이고 제목·라벨·날짜 같은 고정 문구는 영어로 폴백한다. RTL 레이아웃은 `ar`·`fa`·`he`·`ur`에만 적용된다.

### D. 유지보수·거버넌스

- **단일 메인테이너 집중.** 499커밋 중 313개가 `Thysrael`. 나머지 73명이 나머지를 나눠 가졌고 릴리스는 v2.0.0 하나다. 기능 추가 속도(2026년 2월 창설~12월 프로파일 대개편)에 비해 릴리스 주기는 느리다. `main` 추적은 깨질 수 있는 변경(v2.0.0)을 포함한다.
- **프로파일 기여의 규범화.** 새 내장 프로파일은 "한 명 이상에게 유용한 도메인·기존과 뚜렷한 차이·`match.md`에 포함/제외 명시·0–10 루브릭·개인 임계값·비공개 소스 없음"을 만족하고 `tests/test_profiles.py`·`test_prompting.py`를 통과해야 한다. 자동 라우팅 후보가 늘수록 `match.md`가 모호해져 오분류가 생길 수 있다.
- **커뮤니티 설계 문서.** `docs/horizon-hub-design.md`는 소스 품질 데이터를 모아 추천하는 HorizonHub를 구상하지만 제품화 여부·텔레메트리 수집은 미확정이다. 코드에 자동 텔레메트리가 있다는 근거는 확인되지 않았다.
- **GitHub Actions 템플릿 비활성.** v2.0.0부터 `daily-summary.yml.disabled`는 켜야 쓰는 템플릿이다. 기존 사용자는 자신의 스케줄을 직접 점검해야 한다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

- **로컬**: Python **3.11.5+**, `uv` 권장, `git`. 본문 추출은 `trafilatura`가 코어에 포함. OpenBB·Twitter(Playwright)·LiteLLM·개발용은 선택 extra. Docker(`Dockerfile`·`docker-compose.yml`, `docker compose build --build-arg EXTRAS=openbb horizon`)에서도 동일.
- **자격증명**: `.env` 또는 셸 환경 변수에 `OPENAI_API_KEY`·`ANTHROPIC_API_KEY`·`GOOGLE_API_KEY`·`DEEPSEEK_API_KEY`·`MINIMAX_API_KEY`·`DOUBAO_API_KEY`·`DASHSCOPE_API_KEY`·`AZURE_OPENAI_API_KEY`·`ATLASCLOUD_API_KEY` 등. `data/config.json`에는 `api_key_env` 이름만 쓴다. ChatGPT 구독자는 `uv run horizon-chatgpt login` 뒤 `provider: "openai-chatgpt"`.
- **스케줄**: GitHub Actions는 비활성 템플릿 `daily-summary.yml.disabled` → `daily-summary.yml`로 이름 변경(기본 cron `0 23 * * *` UTC, 즉 상하이 07:00; `config.github.json` 복사 → `uv run horizon --hours 24` → `gh-pages` 배포). 셸에서는 `scripts/daily-run.sh`(하드 타임아웃 `HORIZON_RUN_TIMEOUT_SEC` 기본 3600).

### B. 설치·실행 커맨드

```bash
# 1) CLI 경로(3단계)
git clone https://github.com/Thysrael/Horizon.git
cd Horizon
uv sync                                    # Python 3.11.5+, trafilatura 코어 포함
uv run horizon-wizard                      # 관심사 입력 → data/config.json 생성
uv run horizon --hours 24                  # 최근 24시간 수집 → 다이제스트

# 실행 옵션
#   --hours N (기본 24) | -d/--data-dir PATH (기본 data) | -c/--config PATH | -l/--log-level LEVEL
# 산출물: <data-dir>/summaries/horizon-YYYY-MM-DD(-lang)?.md

# 2) Docker
docker compose build --build-arg EXTRAS=openbb horizon   # 선택
docker compose run --rm horizon --hours 24

# 3) 선택 extra
uv sync --extra openbb        # OpenBB 재무 뉴스
uv sync --extra twitter       # Playwright+stealth(쿠키 모드; 브라우저·시스템 패키지 별도)
uv sync --extra dev           # pytest
uv sync --extra litellm       # LiteLLM 경유 제공자

# 4) MCP 서버(stdio, MCP 클라이언트가 실행)
uv run horizon-mcp

# 5) 에이전트 스킬(Node 22.20+)
npx skills add Thysrael/Horizon --skill horizon -g

# 6) 테스트
uv run pytest -q
uv run pytest tests/test_profiles.py tests/test_prompting.py -q
```

### C. 최소 설정 예시(`data/config.json`)

```jsonc
{
  "ai": {
    "provider": "openai",
    "model": "gpt-5.6-sol",
    "api_key_env": "OPENAI_API_KEY",
    "languages": ["en", "ko"],          // 고정 라벨은 en/zh/ru/ar, 그 외는 AI 본문만 해당 언어
    "analysis_concurrency": 2
  },
  "collection": { "time_window_hours": 24 },
  "sources": {
    "rss": [
      { "name": "Simon Willison", "url": "https://simonwillison.net/atom/everything/", "profile": "tech-news" }
    ]
  },
  "processing": {
    "profiles_dir": "profiles",
    "default_profile": "tech-news",
    "profile_settings": {
      "tech-news": { "threshold": 7.0, "topic_dedup": true },
      "tech-blog": { "threshold": 4.0, "topic_dedup": false }
    }
  },
  "digest": {
    "max_items": 20,
    "group_by": "profile",
    "category_groups": {
      "ai":      { "limit": 5, "categories": ["ai-news", "ai-tools", "machine-learning"] },
      "finance": { "limit": 5, "categories": ["finance", "business", "equities"] }
    },
    "default_group": "other",
    "default_group_limit": 3
  }
}
```

### D. 확장 커맨드(프로파일·추출기)

```bash
# 새 프로파일: profiles/<id>/ 4파일 복사 → id·이름 변경 → 소스에 profile 지정
cp -r profiles/tech-news profiles/my-research
#   profile.json: id/name/display_names/match/analysis/content/enrichment.blocks 수정
#   match.md · analysis.md · enrichment.md 작성 → 테스트
uv run pytest tests/test_profiles.py tests/test_prompting.py -q

# 본문 추출기 지정 예(RSS 소스에 trafilatura/Firecrawl/Outcrawl/SpecStream)
# { "name": "...", "url": "...", "profile": "tech-blog", "content_extractor": "trafilatura" }
```

### E. 연구·실무 활용 포인트

- **프로파일 4파일 패턴.** "무엇이 속하나(`match.md`) · 어떻게 평가하나(`analysis.md`) · 무엇을 쓰나(`profile.json`+`enrichment.md`)"를 데이터로 분리하면, 도메인 전문가가 코드를 몰라도 편집 정책을 기여하고 버전 관리할 수 있다. 내 문서·논문 리뷰·채용 공고 감시에도 같은 구조를 이식할 수 있다.
- **결정론/생성 경계의 레퍼런스.** 균형 다이제스트·BM25·SSRF 검증·렌더러는 순수 함수·표준 라이브러리로 닫고, JSON 수리 1회·실패 시 `null` 점수·발행 중단 규칙으로 LLM 실패를 격리하는 방식은 다른 LLM 파이프라인 설계에 그대로 참고할 만하다.
- **도구 승인·인용 검증 패턴.** "블록마다 허용 도구를 선언하고, 항목당 검색 1회를 언어 간 공유하며, 인용 ID가 그 블록 결과에 실재하는지만 기계로 확인"하는 절충은 웹 그라운딩 품질 검사의 최소 계약으로 쓰기 좋다.
- **이력 검색의 저비용 설계.** Markdown 아카이브를 BM25로 훑어 3건·500자만 후보로 주고 모델이 직접 연결을 판단하게 하는 방식은, 임베딩 인프라 없는 개인 도구에서 "문맥 이어 쓰기"를 싸게 해결한다. 대신 파일 보존(체크아웃 간 복원)과 날짜 의미(다이제스트 날짜)를 문서화해야 한다.
- **적용 시 주의.** 모델·검색 비용, X·OpenBB·추출기 유료 의존, v2.0 설정 마이그레이션, 한국어 고정 라벨 폴백, 그리고 외부 텍스트의 프롬프트 주입 위험을 먼저 점검해야 한다. 신뢰 경계 안의 개인 기록(메일·사내 위키)을 소스로 넣을 때는 로컬·사설 주소 차단으로 수집이 막히는 점도 고려해야 한다.
