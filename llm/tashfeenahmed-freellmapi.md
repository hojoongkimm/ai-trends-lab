# 🔀 FreeLLMAPI (tashfeenahmed/freellmapi): 87개 무료 LLM 제공자의 1,313개 엔드포인트를 하나의 OpenAI 호환 `/v1`로 묶는 자기호스팅 라우터 — 톰슨 샘플링 밴딧 득점, 4중 쿼터 원장, 사다리형 쿨다운, Ed25519 서명 카탈로그

- **Repository**: [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) · 아키텍처 [docs/en/architecture/00-high-level-index.md](https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/architecture/00-high-level-index.md) · 라우팅·밴딧 [01-routing-and-bandit-scoring.md](https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/architecture/01-routing-and-bandit-scoring.md) · 쿼터·쿨다운 [02-quota-and-cooldown-engine.md](https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/architecture/02-quota-and-cooldown-engine.md) · 스트리밍 [03-streaming-pipeline.md](https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/architecture/03-streaming-pipeline.md) · 저하 모드·폴백 [04-degraded-mode-and-failover.md](https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/architecture/04-degraded-mode-and-failover.md) · 카탈로그 동기화 [05-catalog-sync.md](https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/architecture/05-catalog-sync.md) · 압축 파이프라인 [01-compression-pipeline.md](https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/compression/01-compression-pipeline.md) · 홈페이지 [freellmapi.co](https://freellmapi.co)
- **Stars**: ⭐ 70,138 (forks 10,868, watchers 445, open issues 65, created **2026-04-21 13:38 UTC**, last push **2026-12-28 20:58 UTC**, 기본 브랜치 `main`, 누적 커밋 **1,458개**, 기여자 **180명**, 최신 정식 릴리스 **`v0.16.90`**(2026-12-28 20:55 UTC), 직전 `v0.16.89`(12-28 10:16)·`v0.16.88`(12-27)·`v0.16.87`(12-26)·`v0.16.86`(12-25), GitHub 언어 **TypeScript**, **MIT**(`LICENSE`, 1,071 B), 저장소 크기 34,658 KB, 최신 커밋 `5aaebe7`("fix(keys): stop suggesting Sail and Experiential Labs; desktop 0.16.90 (#2720)", 12-28 20:35 UTC)); 2026-12-29 11:52–12:05 KST `gh api`·얕은 클론 실측. 같은 날 07:50 KST 조회 값은 70,084 별·포크 10,857이었고, TypeScript daily **+385**(7위)였다.
- **Category**: `LLM` / OpenAI-Compatible Gateway · Free-Tier Pooling · Contextual Bandit Routing · Quota & Cooldown Ledger · Signed Auto-Updating Catalog
- **Project**: GitHub 사용자 `tashfeenahmed`의 자기호스팅 **FreeLLMAPI**("10.1 billion tokens per month. 87 free LLM providers. 1,313 free model endpoints. One OpenAI-compatible endpoint."). 각 제공자의 무료 티어(월 약 **101억 토큰**)를 모아 **하나의 OpenAI 호환 `/v1` 주소**로 내보내는 로컬 라우터다. 요청마다 라이브 신뢰도·속도·지능 점수로 제공자·모델·키를 고르고, 한도에 닿거나 429·5xx가 오면 쿨다운을 걸고 체인의 다음 모델로 넘어간다. 제공자 키는 SQLite에 **AES-256-GCM**으로 암호화해 저장하고 응용 프로그램에는 단일 `freellmapi-…` 베어러 토큰 하나만 노출한다. 모델 카탈로그는 freellmapi.co의 **Ed25519 서명 피드**로 자동 갱신된다. 사이트는 "**Personal experimentation only**"라고 명시한다.
- **License / Runtime**: 저장소는 **MIT**, 라우터 자체는 무료·영구 MIT이며 유료($19/년 또는 $49 평생)는 갱신이 빠른 **live 카탈로그 피드**와 그 운영비만을 위한 것이다. Node.js `>=20.18.0`·npm `>=10`(`package.json` `engines`, `.nvmrc` 22), SQLite(`better-sqlite3`, 로드 불가 시 Node 22.13+ 내장 `node:sqlite`), Express 프록시(`:3001`) + React·Vite·shadcn/ui 대시보드(`:5173` 개발), Electron 38 데스크톱 앱(`desktop/`, macOS·Windows·Microsoft Store·Play Store), Docker 이미지 `ghcr.io/tashfeenahmed/freellmapi`. 문서 `docs/en` 79개 md, README **12개 언어**(영문 포함), 대시보드 **61개 로케일**.
- **Key Themes**: OpenAI 호환 표면 9종(`/v1/chat/completions`·`/v1/responses`·`/v1/completions`·`/v1/images/generations`·`/v1/videos/generations`·`/v1/audio/speech`·`/v1/audio/transcriptions`·`/v1/embeddings`·`/v1/models`) + Anthropic `/v1/messages`·Gemini `/v1beta`·Ollama 에뮬레이션, **5축 점수**(신뢰도·속도·지능 + 승법 가드레일 2개), **톰슨 샘플링 밴딧**(Beta 사후, 2일 반감기 감쇠, 커뮤니티 사전 상한 50), 쿼터 **4창 원장**(RPM·RPD·TPM·TPD) + 제공자 전역 풀 + **인플라이트 리스**(check-then-act 경쟁 차단), **쿨다운 사다리**(2분→10분→1시간→24시간), 저하 모드 상태 기계(비율 0.5·60 s 진입·120 s 이탈), 7개 라우팅 전략 + `decision` 라우팅, **fusion** 다중 모델 합성, opt-in 프롬프트 압축(4모드, fail-open), 30분 고정 세션, `X-Routed-Via`·`X-Fallback-Trail`·`X-Fallback-Detail` 헤더

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

이제 대부분의 AI 연구소가 무료 티어를 제공한다. 하나만 보면 장난감이지만, 쌓으면 상당한 작업 용량이 된다. README는 이를 **"월 약 101억 토큰"** — 무료 카탈로그가 추적하는 **87개 제공자, 736개 모델 패밀리, 1,313개 제공자/모델 엔드포인트** — 로 요약한다. 문제는 손으로 쌓는 일이 고통스럽다는 것이다. 제공자마다 SDK가 다르고, 요율 한도가 다르고, 실패 지점이 87곳이다. FreeLLMAPI가 겨냥하는 병목은 다섯이다.

1. **87개 SDK와 87개 요율 한도.** 카탈로그의 엔드포인트는 유형별로 **채팅 1,137 · 이미지 29 · 오디오 41 · 임베딩 68 · 전사(transcription) 19 · 비디오 6 · 결정(decision) 13**이다. 요청마다 최적의 모델을 고르고, 한도에 걸리면 다음 제공자로 넘기는 일을 OpenAI 클라이언트가 보는 단일 주소 하나 뒤에 감춘다.
2. **무료 티어 한도는 네 갈래이고 창(window)이 서로 다르다.** 분당 요청(RPM)·분당 토큰(TPM)은 60초 슬라이딩 창, 일당 요청(RPD)·일당 토큰(TPD)은 24시간 슬라이딩 창이며, Google의 일 한도만 **태평양 자정**에 초기화된다. 제공자 전역 일 한도(OpenRouter 등)는 **UTC 자정**에 초기화된다. 이질적인 창을 하나의 원장으로 다루지 않으면, 라우터는 "한도가 남았다"고 믿고 보낸 요청이 429를 맞는다.
3. **동시 요청의 check-then-act 경쟁.** 키를 고른 시점과 성공 후 사용량을 기록하는 시점 사이에 N개의 동시 요청이 같은 사전 검사를 통과하면 함께 한도를 넘는다. 문서는 이를 "**check-then-act closer**"라 부르며, 아직 끝나지 않은 요청이 쓰는 몫을 **임대**로 먼저 예약한다(lease).
4. **무료 티어 지형은 주마다 바뀐다.** 제공자는 모델을 내고 폐기하고 한도를 바꾼다. 라우터가 카탈로그를 스스로, 그러나 **서명 검증을 통과한 피드에서만** 받아 갱신하지 않으면 금방 낡는다.
5. **실패는 빠르게 전파되지만, 좋은 모델은 재정렬하면 안 된다.** 가드레일(월 예산·요율 창·요율 한도 벌점)은 **승법**이어야 좋은 모델의 순서를 뒤엎지 않으면서 한도 직전의 모델만 아래로 내린다. 문서는 "Demotes hard but never excludes — model recovers as penalty decays"라고 적는다.

| 병목 | 기제 | 소스/문서 |
| :--- | :--- | :--- |
| 이기종 SDK·표면 | 단일 `/v1` + Anthropic·Gemini·Ollama 어댑터, SSE 전용 스트리밍 | `server/src/routes/`, `docs/en/architecture/03-streaming-pipeline.md` |
| 이기종 한도 | RPM·RPD·TPM·TPD 4창 + 제공자 전역 풀 + 리스 | `server/src/services/ratelimit.ts`, `02-quota-and-cooldown-engine.md` |
| 모델 선택 | 5축 점수 + 톰슨 샘플링 + 7개 전략 | `server/src/services/scoring.ts`, `01-routing-and-bandit-scoring.md` |
| 실패·복구 | 오류 분류표, 쿨다운 사다리, 모델·키 벤치, 저하 모드, 회로 차단기 | `02-quota-and-cooldown-engine.md`, `04-degraded-mode-and-failover.md` |
| 카탈로그 노후화 | Ed25519 서명 피드, 트랜잭션 적용, live/monthly 두 계층 | `server/src/services/catalog-sync.ts`, `05-catalog-sync.md` |
| 컨텍스트 비대 | opt-in 4모드 압축 + 충실도 게이트(fail-open) | `docs/en/compression/01-compression-pipeline.md` |

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 1,768파일, 서버 TypeScript 196,863줄, 제공자 어댑터 78개, 마이그레이션 68개

| 영역 | 규모(실측) | 내용 |
| :--- | ---: | :--- |
| `server/src/` | **196,863줄** TS | 라우트 32파일, 서비스 73파일, `providers/` **80파일**(어댑터 78 + `base.ts`·`index.ts`), 라이브러리(`lib/`) 다수, 테스트 `server/src/__tests__` **567파일** |
| `client/src/` | **41,900줄** | React·Vite·shadcn/ui 대시보드, `i18n/locales` **61개 로케일** |
| `server/src/db/migrations/` | **68개** | 스키마 마이그레이션(모델·키·요율 원장·카탈로그 등) |
| `desktop/` | Electron 38 | 트레이 메뉴바 앱 + 대시보드 번들, 6개 언어 트레이 문자열 |
| `cli/` | npm `freellmapi` | 23종 `setup-*` 생성기, `launch`·`launch-codex`, `mcp` 설정 서버, `keys` |
| `docs/en/` | 79개 md | 아키텍처 8편, API·클라이언트·설치·데이터소스·환경변수 문서 |
| 테스트 | 서버 567파일(전 저장소 **712파일**) | `npm test`가 부트스트랩·훅·도커·서버·CLI·클라이언트를 순차 실행 |
| README | 12개 언어 | 영문 81,564 B + 번역 11종 |

### B. 요청 수명 주기 — 한 요청이 거치는 고정 파이프라인

`/v1/chat/completions` 기준 흐름은 `proxy.ts`와 공유 폴백 루프(`lib/fallback-loop.ts`)가 소유한다. 문서가 적은 순서는 다음과 같다.

1. **파싱·검증**(zod) → **압축**(opt-in, `X-FreeLLM-Compress`) → **시스템 프롬프트 주입**(프로필) → **이미지 축소** → **토큰 추정**(`chars/4` 휴리스틱) → **비전·도구 게이트**(가능한 모델이 없으면 422) → **토큰 예산 가드레일** → **응답 캐시**(opt-in, 정확 일치 LRU) → **고정 세션/컨텍스트 핸드오프** → **라우팅 체인 해석**(`auto`, `auto:fast`, `auto:<profile>`, 핀 모델, 통합 그룹).
2. `runFallbackLoop()`: `route()`가 모델+키를 고르고 → `dispatch()`가 업스트림을 호출하고 → 성공하면 `recordUpstreamSuccess()`·로깅·캐시 저장, 재시도 가능한 실패면 `recordRetryableFailure()`·쿨다운·키 건너뛰기 후 다음 후보로, 치명적 실패면 502, 고갈이면 429/502/413/404/503으로 마감한다.
3. 모든 응답에 `X-Routed-Via: <platform>/<model>`이 붙고, 선택적으로 `X-Fallback-Trail`(어느 홉이 왜 탔는지)과 `X-Fallback-Detail`(홉별 시간)가 붙는다.

### C. 5축 점수 — 볼록 가중 합 × 승법 가드레일

라우터는 라운드로빈 밸런서가 아니라 **맥락적 밴딧**이다. 체인 항목 $m$의 기준 점수는 세 축의 볼록 결합이다.

$$
\mathrm{base}(m) = w_{\mathrm{rel}} r(m) + w_{\mathrm{speed}} s(m) + w_{\mathrm{intel}} i(m), \qquad w_{\mathrm{rel}} + w_{\mathrm{speed}} + w_{\mathrm{intel}} = 1
$$

최종 점수는 가드레일을 곱한다.

$$
\mathrm{eff}(m) = \mathrm{base}(m) \cdot g_{\mathrm{head}}(m) \cdot g_{\mathrm{rate}}(m) \cdot \lambda(m)
$$

여기서 $\lambda(m) \in [0, 2]$는 운영자 수동 배율(`MODEL_ROUTING_OVERRIDES`)이고, 가드레일 항은 $[\mathrm{floor}, 1]$ 범위로 곱셈만 한다. `match_tier`(기본 0, 통합 그룹 슬러그가 해석된 멤버가 1)는 점수보다 상위의 **바깥 정렬 키**로, 직접 `model_id` 요청을 우선한다.

| 전략 | 신뢰도 $w_{\mathrm{rel}}$ | 속도 $w_{\mathrm{speed}}$ | 지능 $w_{\mathrm{intel}}$ |
| :--- | ---: | ---: | ---: |
| `balanced` (기본) | 0.50 | 0.25 | 0.25 |
| `smartest` | 0.35 | 0.10 | 0.55 |
| `fastest` | 0.35 | 0.55 | 0.10 |
| `reliable` | 0.70 | 0.15 | 0.15 |
| `custom` | 운영자 조정(정규화) | | |
| `priority` | 수동 순서 + 429 벌점(밀집 순위 + 벌점) | | |
| `decision` | 요청마다 결정 모델이 위 네 프리셋 중 하나를 고름 | | |

**`decision` 라우팅(opt-in, #1354)** 은 결정 모델이 시스템 프롬프트 앞 400자와 마지막 사용자 메시지 앞 1,600자만 읽고 `smartest`·`fastest`·`balanced`·`reliable` 중 하나를 고른다. 사용자 턴당 한 번만 묻고 판정 텍스트에 대해 30분 캐시한다. 최고 확률이 `routing_decision_min_probability`(기본 0.5) 미만, 1.5초 초과, 결정 모델 키 없음, 호출 실패 중 하나면 `balanced`로 떨어진다. 응답은 `X-FreeLLM-Routing-Strategy` 헤더로 어느 프리셋인지 밝힌다.

**용량 가드레일(헤드룸 램프)** 은 월 예산 잔여율 $u_{\mathrm{month}} = 1 - \mathrm{usedTokens}/\mathrm{budgetTokens}$와 요율 창 잔여율 $u_{\mathrm{win}} = 1 - \max_k (c_k / L_k)$ (c 는 소비량, L 은 한도)에 같은 램프를 적용하고 **둘 중 나쁜 값**을 택한다(곱이 아니라 `min`이다 — 둘 다 낮은 모델을 $\mathrm{floor}^2$로 밀어내지 않기 위해서다).

$$
g_{\mathrm{head}}(u) = 1 \quad \text{if } u \ge r
$$

$$
g_{\mathrm{head}}(u) = f + (1 - f) \cdot \frac{u}{r} \quad \text{if } u < r
$$

기본값은 $r = 0.2$(잔여 20%에서 강등 시작), $f = 0.1$(0에서 점수의 10%). 같은 두 문턱이 월 예산과 요율 창 양쪽을 지배한다. 요율 창 사용률은 5초 스냅숏(`WINDOW_USAGE_TTL_MS = 5000`)으로 한 번의 그룹 스캔을 모든 체인 항목이 공유하며, 하드 게이트(요청 가능 여부)는 종전처럼 실시간 카운트를 읽는다. 창 사용률이 없으면(월 한도 미선언 또는 측정할 키 없음) $g_{\mathrm{head}} = 1$, 즉 "의견 없음"이다.

**요율 한도 벌점 가드레일**은 429 에스컬레이션 사다리에서 나온 벌점 $\pi \in [0, 10]$(2분마다 1 감쇠)에 대해

$$
g_{\mathrm{rate}}(\pi) = 1 - \frac{\pi}{10} \cdot 0.6
$$

로, 최대 벌점에서도 점수의 40%를 남긴다 — 강하게 밀지만 배제하지는 않는다. **피크 시간 조정**(opt-in, 기본 꺼짐)은 운영자가 선언한 혼잡 시간대(기본 18시–6시, IANA 시간대 기준)에 속도 가중치의 60%를 신뢰도로 옮기되 `fastest`·`reliable`(축의 양 끝)과 `priority`·`custom`(운영자 명시 선택)은 건드리지 않고 `balanced`·`smartest`에만 적용한다.

### D. 신뢰도 축 — 2일 반감기로 감쇠한 표본 위의 톰슨 샘플링

신뢰도는 원시 성공률이 아니다. 7일 창의 요청 버킷(`platform, model_id, key_id, age_days`)에 지수 감쇠 가중치를 곱해 의사 표본(pseudo-count)을 만든다.

$$
w(\Delta t) = 0.5^{\Delta t / 2}
$$

(Δ t 는 일 단위 — 2일 반감기.) 사후 분포는 베타 분포이고, 균등 사전 $\mathrm{Beta}(1,1)$을 더한다.

$$
\alpha_m = S_m + S_{m}^{\mathrm{comm}} + 1, \qquad \beta_m = F_m + F_{m}^{\mathrm{comm}} + 1
$$

**라이브 라우팅**은 한 표본 $r(m) \sim \mathrm{Beta}(\alpha_m, \beta_m)$을 뽑고(톰슨 샘플링), **대시보드 표시**는 기댓값 $\alpha_m / (\alpha_m + \beta_m)$을 쓴다. 불확실성에 비례한 탐험이 자동으로 붙는다. 커뮤니티 사전(opt-in)은 다른 자기호스팅 인스턴스의 집계를 시작 잔액으로 접되 각 사전을 **50개 유효 표본**으로 상한해, 로컬 증거가 수백 요청 안에 지배하게 한다. 탐험 하한(opt-in)은 감쇠 표본 합이 5 미만인 미측정 모델에 **10% 확률**을 보장해 사전이 두꺼운 경쟁자에게 굶지 않게 한다. 시간 초과는 신뢰도에는 **실패**로 세지만 속도에는 **실제 경과 시간**(토큰 0)으로 들어간다.

### E. 속도 축 — 포화 지수 + TTFB 선형 램프

$$
s_{\mathrm{tp}}(v) = 1 - \exp\left(-\frac{v}{60}\right)
$$

$$
s_{\mathrm{ttfb}}(t) = \mathrm{clip}\left(\frac{5000 - t}{5000 - 300}, 0, 1\right)
$$

$$
s(m) = 0.6 s_{\mathrm{tp}} + 0.4 s_{\mathrm{ttfb}}
$$

둘 다 있을 때의 식이고, 표본이 없으면 낙관적 사전 $0.6$을 반환해 미측정 모델이 속도에서도 탐험되게 한다. TTFB만 있으면 TTFB만 쓴다. 시간 초과는 상한 120초의 경과 시간을 처리량 분모에 넣되 출력 토큰은 0으로 센다(#619) — 계속 멈추는 모델은 더 이상 좋은 속도 점수를 유지하지 못한다. 10분마다 감쇠 속도 표본이 20개 이상인 모델은 관측 속도를 카탈로그의 `speed_rank`(1–11, 1이 가장 빠름)로 되돌려 쓴다.

### F. 지능 축 — 계층 우선, √ 압축 순위

$$
i_{\mathrm{comp}}(m) = 1000 \cdot \mathrm{tier}(m) - 31\sqrt{\mathrm{rank}(m)}
$$

$\mathrm{tier} \in \lbrace \mathrm{Frontier}=4,\quad \mathrm{Large}=3,\quad \mathrm{Medium}=2,\quad \mathrm{Small}=1,\quad \mathrm{unknown}=0 \rbrace$, $\mathrm{rank} \in [1, 1000]$이다. 계층이 순위를 엄격히 지배하도록(한 계층 최악 순위의 $\sqrt{1000}\cdot 31 \approx 980$이 아래 계층 최고의 1000보다 낮아지지 않도록) 상수를 골랐고, √ 압축으로 1→3→10 같은 순위 편집이 눈에 보이게 한다. 축은 활성 체인 전체에서 [0,1]로 최소-최대 정규화하고, 사용자 지정 모델은 카탈로그 중앙 계층으로 시드한다("unknown = 의견 없음, 최악 아님").

### G. 쿼터 원장, 인플라이트 리스, 쿨다운 사다리

**4창 원장**: `rate_limit_usage` 테이블에 요청/토큰 이벤트(`kind = 'request' | 'tokens'`, `created_at_ms`) 한 행씩 남기고, RPM·TPM은 60초, RPD·TPD는 24시간 슬라이딩 창(Google은 태평양 자정 시작)으로 센다. 보존 기간은 1일(삽입 시 정리, 분당 1회로 제한). DB 쓰기가 실패하면 인메모리 창으로 내려간다.

**인플라이트 리스**: 키 선택과 성공 후 기록 사이의 경쟁은 `acquireLease(platform, modelId, keyId, estimatedTokens) → leaseId` / `releaseLease(leaseId)`(finally, 멱등)로 닫는다. 리스는 **분 창과 일 창 모두**에 더해지고, 누수 리스의 백스톱은 `max(30분, 2 × 채팅 타임아웃 + 2분)`이다. 키별 동시성 상한(opt-in)이 마지막으로 검사되며, 남은 후보가 모두 바쁜 경우에만 최대 30초(또는 요청 자체의 시간 한도) 기다린다.

**제공자 전역 풀**(모델이 아니라 계정 전체에 하나의 쿼터가 걸린 제공자): OpenRouter는 일 1,000회(크레딧 10 미만이면 50회) + 월 $10 크레딧 경로, ModelScope 일 100회(관측 약 125회), Requesty 일 200회→180 여유분, NavyAI 일 150K 토큰(모델 배율), Cloudflare Workers AI 일 10K 뉴런(로컬 상한 9K), NVIDIA NIM 계정 전체 분당 40회, APINex Free 키당 분당 5회. 풀 키(`openrouter::free`, `google::project`, `nvidia::credit-pool` 등)는 분석과 라우팅의 공유 버킷 귀속에 쓰이고, `least-remaining` 키 선택은 `::account` 풀을 건너뛴다(모든 키가 같은 숫자를 보고하므로 재정렬은 소음만 만든다).

**쿨다운 사다리**(모델+키 단위, 롤링 24시간):

| 타격 | 지속 | 비고 |
| :---: | :--- | :--- |
| 1 | 2분 | |
| 2 | 10분 | |
| 3 | 1시간 | |
| 4+ | 24시간 | |

일시적 RPM·TPM 429(일 카운터 건강)는 **90초** 쇼트 쿨다운이고 사다리에 **세지 않는다**. 한도 미상 모델(`NULL` RPD/TPD)은 1시간에 429가 2회 이상이면 "사실상 일 소진"으로 올리되 **10분 상한**을 둔다. 로컬 엔드포인트(loopback·사설 IP)는 **5초 상한**이며 승격되지 않는다(#592). 제공자가 `Retry-After`를 주면 그 값이 우리 벤치보다 길 때만 채택하고 출처를 `authoritative`로 바꾼다(최대 24시간).

**실패 분류·부기 표**(문서 01·02의 표를 요약):

| 오류 | 건너뛰기 | 쿨다운 | 모델 벌점 | 한도 학습 |
| :--- | :--- | :--- | :---: | :---: |
| 401 잘못된 키 | 키만 | 5분(헬스 주기) | 아니오 | 아니오 |
| 402 결제 필요 | 키만 | 24시간 | 아니오 (#2271) | 아니오 |
| 403 계정 정지 | 플랫폼의 모든 모델 키 + 이 요청 플랫폼 | 24시간 | 아니오 | 아니오 |
| 403 모델 금지 | 모델 | 24시간 | 가벼움(1) | 아니오 |
| 429 일 소진 | 모델+키 | `Retry-After`, 없으면 다음 UTC 자정(Gemini는 태평양 자정) | 무거움(3) | 예 |
| 429 일시적(rpm·tpm) | 키만 | 90초 / 사다리 | 무거움(3) | 예 |
| 5xx·타임아웃·전송 | **플랫폼**(#788) | 90초 / 사다리 | 가벼움(1) | 아니오 |
| 빈 완료(추론만) | 모델(#2519) | `finish_reason=length`면 면제(3연속까지) | 아니오 | 아니오 |
| 컨텍스트 초과 | 모델 | — | 아니오 | 예(컨텍스트 창) |
| `response_format` 무시 | 모델 | — | 아니오 | 아니오 |

추가로 **모델 단위 벤치**(#806)는 15분 안에 서로 다른 키에서 재시도 가능 실패가 3회 누적되면 그 모델의 모든 키를 10분 벤치하고, **키 단위 연속 벤치**(#2490)는 한 키가 1시간 안에 10분 이상 떨어져 서로 다른 모델 3개 이상에서 5회 실패하면 그 키를 플랫폼의 모든 모델에서 24시간 벤치한다. 키·계정 단위 실패(401·402·계정 정지)와 요청 크기 거부(`failure_attribution = 'request_size'`)는 신뢰도에 세지 않는다.

### H. 폴백 루프, 헤징, 저하 모드 상태 기계

| 매개변수 | 기본 | 의미 |
| :--- | ---: | :--- |
| `fallback_max_attempts` | **20** | 요청당 최대 시도(1–100으로 검증) |
| `fallback_time_budget_ms` | **45 s** | 새 시도를 시작하지 않는 벽시계 예산(시도 0·1은 항상 실행) |
| 헤징(`abortInFlight`) | 켜짐 | 예산이 도중 만료되면 `AbortController`로 업스트림 취소. 단독 시도가 예산의 ≥75%를 무음으로 보낸 경우만 재시도 가능 실패로 기록 |
| `max_consecutive_upstream_fails` | 0(꺼짐) | 연속 재시도 가능 실패가 이 수에 닿으면 503 `upstream_unhealthy` |
| `X-Fallback-Detail` | opt-in | 홉별 시간 + 정제된 오류 요약, 총 2,048자·요약당 120자·최대 10홉 |

스켈레톤 상태 기계는 **건강한 제공자 비율** $\rho = n_{\mathrm{healthy}} / n_{\mathrm{total}}$(enabled·키 보유 제공자 기준, 키가 `unknown`이면 건강으로 셈)로 돈다. $\rho < 0.5$가 60초 지속되면 `degraded`로 들어가고, $\rho \ge 0.5$가 120초(더 긴 히스테리시스) 지속되면 `normal`로 돌아온다. 활성 제공자가 3개 미만이면 평가하지 않는다(단일 제공자 배포가 요동치지 않게). 저하 모드에서는 밴딧 탐험 하한을 끄고 남은 건강 제공자의 점수 순서를 고수한다.

### I. 스트리밍, 고정 세션, fusion, 압축

- **스트리밍은 SSE만 쓴다**(WebSocket 0). 스트림은 전송이 아니라 "한 턴"으로 검증된다 — 첫 사용 가능한 페이로드 전까지 실제 내용을 붙잡아 두어, 내용 전에 실패한 시도는 다음 제공자로 깨끗하게 넘어간다. 옵션 keep-alive(`STREAM_KEEPALIVE_MS`, 기본 0, 권장 10,000 ms)는 첫 내용 전 대기 중 응답 헤더 200을 먼저 흘려보내며, 타이머는 커밋 지점에서 멈춘다. 내용이 나간 뒤의 오류는 정직한 인스트림 오류 프레임으로 표면화한다.
- **고정 세션(sticky)** 키는 `x-session-id` 헤더 또는 `SHA-1(첫 사용자 메시지 [:: 전략키])`, TTL 30분이다. 대화 중 모델이 바뀌며 환각이 튀는 것을 막는다. 세션에 묶인 추론 흔적 기억(#797)은 클라이언트가 재전송에서 지운 `reasoning_content`를 생성 모델 범위로 복원한다.
- **fusion**(가상 모델 `fusion`)은 프롬프트를 다양한 무료 모델 패널에 병렬로 팬아웃하고 심사 모델이 초안들을 합성해 한 답을 만든다.
- **프롬프트 압축**(`FREELLMAPI_COMPRESSION`, 기본 꺼짐)은 `off` / `lossless` / `standard` / `aggressive` 4모드이고 `X-FreeLLM-Compress` 헤더로 요청별 하향만 가능하다(상향 불가). 응답 헤더로 `X-FreeLLM-Compress: standard; saved~=1840`처럼 추정 절감량을 보고한다. 파이프라인은 **fail-open**이며, 숫자 리터럴·diff hunk 전부, 명시적 제약·보안 지시·오류 줄 전부, JSON 키 ≥90%, 그 밖의 보호 구간 ≥95%가 살아남아야 결과를 채택한다.

### J. 서명 카탈로그 동기화 — Ed25519 고정 키, 트랜잭션 적용, 두 계층

`catalog-sync.ts`는 freellmapi.co의 `/v1/latest`에서 서명된 카탈로그를 받아 **고정된 Ed25519 공개 키**로 검증하고(`crypto.verify(null, bytes, pubkey, signature)`), 하나의 트랜잭션(`applyCatalog`)으로 로컬 SQLite에 적용한다. 서명 없는·변조된 페이로드는 버려지므로 침해된 CDN·중간자가 모델이나 쿼크를 주입할 수 없다.

| 계층 | 대상 | 갱신 주기 | 인증 |
| :--- | :--- | :--- | :--- |
| **live** | 프리미엄 라이선스 보유자 | 2–3일(README는 "하루 두 번"이라고 서술) | `premium_license_key` 베어러 |
| **monthly** | 무료 설치 | 약 30일 | 없음(공개) |

무료 설치도 번들 마이그레이션을 기준선으로 두고 `MIN_CATALOG_VERSION`보다 새 카탈로그만 적용하므로, 낡은 월간 스냅숏이 새 앱 버전의 모델을 되돌리지 못한다. 무료 설치는 현재 live 피드보다 약 **303개 모델** 뒤처져 있다. 적용 규칙은 사용자 데이터를 지키도록 정해져 있다: 메타데이터(이름·순위·한도·컨텍스트·능력)는 사용자 로컬 재정의가 없을 때만 따라가고, 카탈로그의 `enabled: false`는 새로 꺼진 모델만 비활성화하며, `enabled: true`는 사용자가 끈 모델을 **절대 다시 켜지 않는다**. 카탈로그 서버는 프롬프트·완성·제공자 키를 보지 못한다.

### K. 귀납적 편향(Inductive Bias)과 설계 철학

- **가드레일은 승법이고 배제하지 않는다.** 좋은 모델의 순서를 가드레일이 뒤엎지 않고, 벌점이 있어도 0으로 만들지 않는다("Demotes hard but never excludes").
- **탐험은 불확실성에 비례한다.** 톰슨 샘플링이 자동 탐험이고, 하한 10%는 별도 opt-in 안전장치다.
- **문턱은 운영자의 것이다.** `rampStart`·`floor`·전략 가중치·피크 시간을 설정 API(`GET/PUT /api/settings/headroom` 등)로 노출하고, 범위 밖·비유한 입력은 조용히 클램프하지 않고 기본값으로 되돌린다.
- **정직한 한계 문서화.** "Limitations"는 무료 티어 누적의 대가(프론티어 모델 없음, 변동 지연, SLA 없음, 하루가 갈수록 실효 지능 하락)를 README 본문에 그대로 적는다. 카탈로그·수치도 "listed free-tier capacity"처럼 주장임을 표시한다.
- **로컬 우선·단일 사용자.** 멀티테넌트 인증과 `n > 1`은 의도적으로 없다. "Run this for yourself; don't expose it to the internet."

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2026-12-29 11:52–12:05 KST)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 70,138 / 10,868 / 445 | 생성 / 최근 push | 2026-04-21 / 2026-12-28 (약 251일) |
| Open issues | 65 | 커밋 / 기여자 | 1,458 / 180 |
| 최신 릴리스 | v0.16.90 (12-28) | 4일간 릴리스 | v0.16.86–.90 (5개) |
| 저장소 크기 | 34,658 KB | 파일 / 마이그레이션 | 1,768 / 68 |
| 서버 TS / 클라이언트 | 196,863줄 / 41,900줄 | 제공자 어댑터 | 78 (디렉터리 80파일) |
| 서버 테스트 파일 | 567 (저장소 712) | 서버 테스트 호출 수 | 5,629 (`it(`·`test(` 문자열 카운트) |
| 문서(en) / README 언어 | 79 md / 12 | 대시보드 로케일 | 61 |
| 라이선스 | MIT | 홈페이지 | freellmapi.co |

### B. 비교 — "다중 제공자 LLM 게이트웨이" 범주에서의 위치

README는 OpenRouter·LiteLLM·Portkey와의 기능 비교 이미지를 싣고 "Based on public documentation, July 2026 — corrections welcome"이라고 밝힌다. 그 이미지를 직접 읽지는 못했으므로, 아래 표는 **이 저장소의 문서에서 검증한 사실**과 일반적으로 알려진 각 제품의 성격만 구분해 적는다.

| 도구 | 정체 | 자기호스팅 | 무료 티어 집계 | 학습형 라우팅 | 쿼터 원장 | 키 저장 | 카탈로그 갱신 | 라이선스 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **FreeLLMAPI** | 로컬 OpenAI 호환 게이트웨이 | 예(단일 사용자) | **예 — 87 제공자·1,313 엔드포인트** | **톰슨 샘플링 5축** | RPM·RPD·TPM·TPD + 풀 + 리스 | SQLite AES-256-GCM | **Ed25519 서명, 자동** | MIT |
| OpenRouter | 클라우드 모델 중개 서비스 | 아니오 | 무료 경로(`:free`)를 자사가 호스팅 | 비공개 | 자사 관리 | 자사 계정 | 자사 관리 | 사유(서비스) |
| LiteLLM | OSS LLM 프록시·SDK | 예 | 아님(자체 키) | 라우팅 전략 설정은 있음(학습형 밴딧 여부 미확인) | 예산·요율 제한 설정 | 환경 변수/설정 | 아님 | MIT(오픈소스 코어) |
| Portkey | LLM 게이트웨이(상용·OSS) | 부분 | 아님 | 설정 기반 | 예산·가드레일 | 자사/자체 저장 | 아님 | 오픈소스 코어 + 상용 |

차별점은 **무료 티어의 이질적 한도를 학습형 라우팅과 결합한 것**이다. LiteLLM·Portkey 같은 게이트웨이가 "내가 가진 키의 한도 안에서 어떻게 보낼 것인가"에 초점을 두는 반면, FreeLLMAPI는 "**무료로 쓸 수 있는 87개 풀 전체**에서 요청마다 무엇이 제일 좋은가"를 문제로 삼는다. 신뢰도(베타 사전), 속도(포화 지수 + TTFB 램프), 지능(계층·√ 순위) 세 축과 승법 가드레일, 사다리형 쿨다운, 인플라이트 리스, 서명 카탈로그는 이 문제 설정에서 나온 구성요소다.

### C. 기본값·문턱 요약(코드·문서 실측)

| 영역 | 매개변수 | 기본값 |
| :--- | :--- | ---: |
| 라우팅 | 전략 / 가중치 | `balanced` 0.50·0.25·0.25 |
| 헤드룸 | `rampStart` / `floor` | 0.2 / 0.1 |
| 감쇠 | 반감기 / 창 | 2일 / 7일 |
| 사전 | 커뮤니티 사전 상한 / 탐험 하한 | 50 표본 / 10% |
| 쿨다운 사다리 | 1·2·3·4+ 타격 | 2분·10분·1시간·24시간 |
| 일시적 429 / 미상 한도 상한 / 로컬 상한 | | 90초 / 10분 / 5초 |
| 폴백 | 최대 시도 / 시간 예산 | 20 / 45초 |
| 저하 모드 | 비율 / 최소 제공자 / 진입·이탈 유예 | 0.5 / 3 / 60초·120초 |
| 요율 창 스냅숏 TTL | `WINDOW_USAGE_TTL_MS` | 5,000 ms |
| 고정 세션 TTL | | 30분 |
| 결정 라우팅 | 최소 확률 / 타임아웃 / 캐시 | 0.5 / 1.5초 / 30분 |
| fusion | 패널 | 가상 모델 `fusion`, 다중 초안 + 심사 모델 |

### D. 정량적으로 측정되는 것과 아닌 것

- **저장소에서 직접 센 것**: 파일·줄·어댑터·마이그레이션·테스트 파일·로케일·릴리스·기여자·커밋 수, 4일간 5개 릴리스. 기본값과 공식은 문서와 소스(`scoring.ts`의 `balanced: { reliability: 0.5, speed: 0.25, intelligence: 0.25 }` 등)에서 대조했다.
- **유지보수자 주장이고 저장소에서 독립 검증하지 못한 것**: "월 101억 토큰", "87개 제공자", "736개 모델 패밀리", "1,313개 엔드포인트", "무료 설치가 303개 모델 뒤처짐". 저장소 안에는 **78개 제공자 어댑터 파일**이 있고, 1,313의 분해(채팅 1,137 등)는 문서에 적혀 있지만, 실제 라이브 카탈로그와 무료 티어 합계를 이 작업에서 조회하지는 않았다.
- **문서 간 불일치 1건**: README는 카탈로그를 "하루 두 번" 받는다고 쓰지만, `05-catalog-sync.md`의 두 계층 표는 live 갱신 주기를 "Every 2–3 days"로 적는다. 어느 쪽이 실제 배포 설정인지는 저장소 밖(freellmapi.co 서버)에 있다.
- **측정하지 않은 것**: 라우팅 전략별 품질 비교 수치(README·문서에 A/B 벤치마크 없음), 지연·비용 절감의 정량 벤치마크, 대규모 동시성 시험 결과. 테스트는 단위·통합 테스트(567파일)이고 공개 벤치마크 표는 없다.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 약관·라이선스·윤리 경계

- **"Personal experimentation only"** — README 첫머리가 이 말로 성격을 못 박는다. 게이트웨이는 단일 사용자·로컬 우선이며 멀티테넌트 인증이 없다. 문서는 "Run this for yourself; don't expose it to the internet"이라고 경고한다.
- **제공자별 약관 검토 표(2026년 5월 재검토)** 가 저장소에 있다: Google Gemini **⚠️ 주의**(2026년 3월 약관이 "전문·사업 목적으로 한정, 소비자용 아님"으로 좁아짐), Cohere **❌ 회피**(§14가 "개인·가족·가정 목적"을 금지), NVIDIA NIM **⚠️ 주의**(평가 전용, 프로덕션 아님), Z.ai **⚠️ 주의**(반트래픽 리다이렉트 조항), Cloudflare **⚠️ 모호**, Groq·Cerebras·Mistral·OpenRouter·Zhipu·Ollama Cloud·OVH·AI Horde **✅ 대체로 허용**. 문서는 "법률 자문이 아니다"라고 밝히고 한 계정당 제공자 1개·재판매 금지·엔드포인트 공유 금지·프로덕션 백엔드로 무료 티어를 두드리지 말라는 경험칙을 제시한다.
- **프리미엄 의존**: 라우터는 MIT·무료지만, **live 카탈로그 피드는 유료($19/년·$49 평생)** 다. 무료 설치는 30일 지연 피드여서, 제공자가 한도를 조이거나 형식을 바꾸면 카탈로그 업데이트가 올 때까지 429·인증 오류를 볼 수 있다.

### B. 구조적·기술적 실패 모드

- **한도와 가용성이 천장이다.** 프론티어 모델(GPT-5.x·Grok 4.x·Kimi K3·DeepSeek V4 Pro·Gemini 3.x)이 무료 티어에 있기는 하지만, 가장 작은 일 한도·가장 긴 대기·가장 잦은 회수/유료 전환을 가진 행들이다. 문서는 "capability limit이 아니라 capacity와 uptime을 예산에 잡으라"고 말한다.
- **하루가 갈수록 실효 지능이 떨어진다.** 상위 모델(Gemini 3.6 Flash·DeepSeek V4·Kimi K2.6 등)의 일 한도가 가장 작아, 소진되면 체인이 더 작고 약한 모델로 내려간다. 일 창이 비면(24시간 슬라이딩, Gemini는 태평양 자정) 회복한다. 지연은 제공자마다 크게 다르다(Cerebras·Groq는 매우 빠름). **SLA는 정의상 없다.**
- **무료 티어는 예고 없이 바뀐다.** 카탈로그 갱신 전까지 429·인증 오류가 난다. live 설치는 며칠 안, 무료 설치는 30일 지연.
- **고갈 시 클라이언트가 받는 것.** 시도 루프는 동기 고갈 시 `summarizeExhaustion()`으로 버킷 친화 메시지를 만든다(예: "All models exhausted: 5 routes checked (3 rate-limited or on cooldown, 2 no usable key configured). … Soonest reset ~2m."). 모든 모델이 컨텍스트 창 부족·요율 초과·쿨다운이면 그 어떤 것도 요청을 살리지 못한다.
- **컴파일/설치 표면의 위험.** 빠른 설치가 `curl … | bash`, Docker one-liner, Microsoft Store·미서명 `.exe`·`.dmg`, Electron 앱이다. Windows 비스토어 빌드는 서명되지 않아 SmartScreen·Defender 경고가 날 수 있고 README가 SHA-256 확인을 권한다. Docker compose는 기본적으로 `127.0.0.1`에만 포트를 열고, 루프백 밖으로 열면(`HOST_BIND=0.0.0.0`) 첫 대시보드 계정 생성에 일회용 설정 코드를 요구한다. Watchtower 자동 업데이트 프로필은 Docker 소켓(root 등가)을 요구하므로 기본은 꺼져 있다.
- **키·비밀 관리.** 제공자 키는 SQLite에 AES-256-GCM으로 암호화되지만, 서버 프로세스 메모리에서 요청마다 복호화된다. `ENCRYPTION_KEY`가 필수이며(개발 모드에서는 미설정 시 `.encryption-key` 파일을 0600으로 자동 생성 — 실제 키에는 의존하지 말라고 문서가 경고), 키를 회전해도 기존 암호문은 자동 재암호화되지 않는다. 통합 키 하나가 모든 제공자 키의 대리이므로 그 베어러 토큰이 단일 실패점이다.
- **프롬프트가 제3자에게 간다.** 라우터는 로컬이지만 요청은 사용자가 켠 업체 제공자에게 그대로 나간다. 무료 소규모 제공자(커뮤니티·중계·프록시성 업체 다수)에 민감한 프롬프트가 흘러갈 수 있다는 점은 라우터가 아니라 카탈로그 구성의 문제다. 프롬프트 압축은 fail-open이고 숫자·제약·오류 줄 보존 게이트를 통과한 결과만 채택하지만, 압축 결과의 의미 보존을 모델이 검증하지는 않는다.
- **버전 변동 속도.** 4일에 5개 릴리스(v0.16.86→.90), 251일에 1,458커밋, 78개 어댑터. 무료 티어 하나가 형식을 바꾸면 어댑터 하나가 깨지고 테스트(567파일)가 잡는 구조지만, 운영자는 잦은 업데이트와 마이그레이션(68개)을 감수해야 한다. 열린 이슈 65개.

### C. 범위·기대의 실패 모드

- **`n > 1` 미지원, 멀티테넌트 인증 없음** — 문서가 "Not yet supported"로 명시한다. 여러 사용자가 공유하는 게이트웨이가 필요하면 다른 도구다.
- **Anthropic `/v1/messages`의 Claude 모델 이름은 라우팅 별칭**이다. 문서는 "Claude model names are routing aliases, not proof that Anthropic-hosted Claude generated the reply"라고 명시한다 — Claude Code가 붙어도 실제 생성은 무료 풀의 다른 모델일 수 있다.
- **"무료 101억 토큰"은 카탈로그 라벨의 합**이지 보장된 처리량이 아니다. 계정·지역·가입·쿨다운·모델 회수에 따라 실제 가용량은 훨씬 작을 수 있다.
- **통합 그룹(fusion·Unify)의 함정**: 통합 그룹은 그룹 안에서만 엄격히 폴백하고 다른 모델로 대체하지 않는다. 그룹 멤버가 모두 고갈되면 조용히 다른 모델을 쓰는 대신 실패한다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

- **런타임**: Node.js `>=20.18.0`, npm `>=10`(권장 `.nvmrc` 22). SQLite는 `better-sqlite3`(Native), 로드 불가·Android에서는 Node 22.13+의 내장 `node:sqlite`. Docker·Docker Compose·OpenSSL(ENCRYPTION_KEY 생성) 또는 Electron 데스크톱 앱.
- **포트**: 서버 `:3001`(API + 대시보드 정적 번들), 개발 대시보드 `:5173`. 기본 바인딩 `127.0.0.1`.
- **필수 비밀**: `ENCRYPTION_KEY`(32바이트 hex) — 프로덕션 컴포즈에서는 필수. 대시보드 계정은 첫 방문 시 생성(루프백) 또는 서버 로그의 일회용 설정 코드(외부 바인딩·프록시).
- **클라이언트**: OpenAI SDK·curl·Claude Code·Codex CLI·Gemini CLI·Cursor·Cline·Roo Code·OpenCode·Aider 등, 그리고 Anthropic·Gemini·Ollama 와이어 클라이언트.

### B. 설치·실행 커맨드

```bash
# 1) 한 줄 설치(Docker 필요): ~/freellmapi 생성, 암호화 키 생성, 이미지 pull, 컨테이너 기동
curl -fsSL https://freellmapi.co/install.sh | bash

# 2) Docker Compose로 직접
git clone https://github.com/tashfeenahmed/freellmapi.git
cd freellmapi
ENCRYPTION_KEY="$(openssl rand -hex 32)"
printf "ENCRYPTION_KEY=%s\nPORT=3001\n" "$ENCRYPTION_KEY" > .env
docker compose up -d

# 3) 소스에서 로컬 개발(서버 :3001 + 대시보드 :5173, HMR)
npm install
npm run dev

# 4) 테스트·빌드
npm test            # bootstrap·hooks·docker·server·cli·client
npm run build       # server·cli·client
npm run test:migrations
```

```bash
# 에이전트에 자동 등록(라이브 카탈로그를 읽어 기존 설정 백업 후 병합)
npx freellmapi setup-claude --url http://localhost:3001 --api-key <unified-key>
npx freellmapi setup-codex  --url http://localhost:3001 --api-key <unified-key>   # --dry-run / --undo 지원

# MCP 설정 서버로 에이전트가 설치·키 등록·검증까지 수행
claude mcp add --scope user freellmapi -- npx -y freellmapi mcp
codex  mcp add freellmapi -- npx -y freellmapi mcp

# 대시보드 세션 토큰으로 터미널에서 키 관리
npx freellmapi keys add|list|remove|test <platform>
```

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:3001/v1",
    api_key="freellmapi-your-unified-key",
)
response = client.chat.completions.with_raw_response.create(
    model="auto",  # auto:fast, auto:smart, auto:<profile>, fusion, 또는 모델 id
    messages=[{"role": "user", "content": "Summarise the fall of Rome in one sentence."}],
)
completion = response.parse()
print(completion.choices[0].message.content)
print("Routed via:", response.headers.get("x-routed-via"))
```

### C. 표면별 입출력 요약

| 표면 | 경로/명령 | 반환 |
| :--- | :--- | :--- |
| Chat Completions | `POST /v1/chat/completions` | SSE 스트림 또는 JSON, `X-Routed-Via`·`X-Fallback-Trail`(·`X-Fallback-Detail` opt-in) |
| Responses(Codex) | `POST /v1/responses` | Responses 와이어, `--json-schema` 구조화 출력 |
| Anthropic Messages | `POST /v1/messages` | Anthropic 와이어(Claude Code·Anthropic SDK), `X-FreeLLM-Routing-Strategy` |
| Gemini / Ollama | `/v1beta` · Ollama NDJSON | Gemini CLI·로컬 모델 클라이언트 |
| 미디어·임베딩 | `/v1/images/generations`·`/v1/videos/generations`·`/v1/audio/speech`·`/v1/audio/transcriptions`·`/v1/embeddings` | 생성 결과·임베딩 |
| MCP | `/mcp` | 추론 호출, 모델 목록, 건강·사용량·캐시·라우팅 메타, 라우팅 전략 관리 |
| 문서 | `/v1/docs` | 의존성 없는 OpenAPI 뷰어 |
| CLI | `npx freellmapi …` | 23개 `setup-*` 생성기, `launch`·`launch-codex`, `mcp`, `keys` |
| 대시보드 | `:3001` | Models(전략·토큰 예산), Keys, Playground, Analytics(24h–90d, p50/p95/TTFT) |

### D. 검증·연구 활용 포인트

- **라우팅 정책 실험대**: `X-Routed-Via`·`X-FreeLLM-Routing-Strategy`·`X-Fallback-Trail` 헤더와 Analytics 창(24h/7d/30d/90d)이 정책별 경로·지연·성공률을 그대로 남긴다. 같은 무료 풀에서 `balanced`·`smartest`·`fastest`·`reliable`·`decision`을 바꿔 가며 비교하고, `/api/settings/headroom`으로 램프 문턱을 조정해 "한도 직전 강등"의 효과를 측정할 수 있다.
- **밴딧·쿨다운 알고리즘 해석**: Beta 사후 + 지수 감쇠 + 사다리형 쿨다운 + 승법 가드레일은 소규모 오픈소스로 공개된 구현이라, 컨텍스트 밴딧·요율 제한 환경에서의 라우팅 연구용 기준선으로 쓰기 좋다. `server/src/services/scoring.ts`와 `ratelimit.ts`가 수식의 원문이다.
- **재현의 전제**: 무료 티어는 외부 조건이라 재현성이 낮다. 벤치마크를 하려면 고정 키 집합·고정 시간대·동일 화이트리스트를 문서화하고, 카탈로그 버전(`version: 2026.06.07` 형태)과 릴리스 태그를 함께 기록해야 한다. 서명 카탈로그를 자체 호스팅하려면 `CATALOG_BASE_URL`·`CATALOG_PUBKEY`로 피드를 고정할 수 있다.
- **주의**: 개인 실험 범위를 넘어 공유·재판매·프로덕션 백엔드로 쓰면 다수 제공자의 약관 위반이 된다. 프롬프트 압축·MCP 서버·`/v1/docs`는 로컬에서만 열고, 키는 대시보드에서만 넣는다(채팅·깃에 넣지 않는다).
