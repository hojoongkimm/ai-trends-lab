# 🤖 LangBot: The IM Boundary as a Typed Contract — Fourteen Pipeline Stages, a Leased Run Ledger, and a Capability-Gated Sandbox Behind 21 Chat Adapters

- **Repository**: [langbot-app/LangBot](https://github.com/langbot-app/LangBot) (구 `QChatGPT`)
- **Stars**: ⭐ 23,236 (forks 2,240, watchers 249, open issues 77, created 2022-12-07, last push 2026-12-12, 저장소 176,603 KB). 기여자 138명, 최신 릴리스 `v4.12.1`(2026-12-08). 언어 비중은 Python 31.6 MB, TypeScript 9.1 MB, JavaScript 0.86 MB, HTML 0.29 MB, Rust 0.08 MB이고, 본체 `src/langbot`만 Python 918개 파일·229,315줄이다(테스트·SDK·벤더 라이브러리 포함 전체 Python은 602,750줄).
- **Category**: `Agent` / Multi-Platform IM Agent Runtime
- **Project**: `langbot-app` 조직. 제품명은 "AI agents that work in your chats"이고, 호스팅 판(`cloud.langbot.app`)과 자체 호스팅, 확장 마켓플레이스(`space.langbot.app`), 별도 CLI(`langbot-cli`의 `lbctl`)로 배포된다. 문서 사이트 `docs/`는 Fumapress, README는 9개 언어.
- **License / Runtime**: Apache-2.0(단, SDK의 Plugin Runtime `src/langbot_plugin/runtime/`은 별도 AGPL — 저장소 안에 두 라이선스가 공존한다) + 기여 CLA. Python `>=3.11.5,<4.0`, 기본 SQLite·선택 PostgreSQL, Quart/Hypercorn `:5300`, Vite+React Router 7 SPA, Docker Compose 프로필, Tauri 2 데스크톱(`0.1.0-beta.1`), PyPI `langbot-plugin`(SDK 0.7.33), fnOS 패키지.
- **Key Themes**: 데코레이터로 등록되는 14개 파이프라인 스테이지, Chat·Agent·Workflow·플러그인 이벤트 프로세서의 4종 실행 단위, 호스트가 소유하는 실행 원장(claim lease·펜싱·터미널 전이 오류), 167개 동작 어휘의 플러그인 RPC, nsjail·E2B·Docker 백엔드의 Box 샌드박스, 5역할×15권한 워크스페이스 RBAC와 16개 설치 단위 capability 동의, 263개 애플리케이션 오퍼레이션 중 126개를 노출한 MCP 서버, 27개 스텝 타입의 워크플로 실행기

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

LLM을 "데모"에서 "채팅방에서 실제로 일하는 봇"으로 옮기면 모델 품질이 아니라 **경계 조건**이 성능을 지배한다. LangBot이 4년에 걸쳐(`QChatGPT` 2022-12 → `LangBot` 4.x) 쌓은 코드는 그 경계 조건의 목록이다.

1. **플랫폼별 메시지 모델의 불일치**: Discord·Slack·Telegram·LINE·QQ·WeChat·WeCom·Lark·DingTalk·KOOK·Matrix·Mattermost·Satori·HTTP/WebSocket 봇이 각각 다른 이벤트·미디어·권한 체계를 갖는다. 어댑터마다 메시지 모델을 새로 만들면 상위 로직이 플랫폼 수만큼 분기한다. LangBot은 어댑터를 SDK 엔티티(`MessageChain`, `At`, `Image`, `Voice`)로 정규화하고, 어댑터는 그 아래에서만 플랫폼 API를 만진다.
2. **그룹 채팅의 응답 정책**: 사람이 많은 방에서 "언제 답할지"는 모델 문제가 아니라 정책 문제다. 멘션·접두어·정규식·확률 네 가지 규칙과 레이트리밋·금칙어 필터가 얽히고, 같은 메시지가 한 실행 안에서 여러 스테이지를 거치며 **같은 확률 추첨 결과**를 공유해야 재현이 된다.
3. **실행의 내구성**: 응답 생성은 수 초에서 수십 분(도구 호출·워크플로)이고, 프로세스는 재시작된다. "누가 이 실행을 소유하는가"를 DB에서 판정하지 않으면 완료된 실행이 다시 돌거나, 반대로 유령 실행이 세션을 영구 점유한다.
4. **도구 실행의 격리**: 플러그인·MCP·네이티브 파일 도구·코드 실행이 같은 프로세스에 있으면 LLM이 만든 명령이 호스트 파일시스템을 만진다. LangBot은 실행을 Box(컨테이너 샌드박스)로 밀어내고, Core는 Box와 인증 RPC로만 대화한다.
5. **운영 권한**: 팀 단위로 쓰는 순간 "관리자 비밀번호 공유"가 기본값이 된다. 워크스페이스 역할·플러그인 설치 동의·API 키·감사 로그가 제품 표면이 되어야 한다.

병목의 지배항은 LLM 호출이 아니다. 코드에 드러난 실제 비용은 **전달 보장**과 **상태 전이**다. 예를 들어 `pkg/platform/image_urls.py`는 플랫폼이 발급한 이미지 URL이 만료되는 문제를 30분 재확인 규칙과 재발급 캐시로 다루고, SQLite 경로는 `busy_timeout` 30초·`journal_size_limit` 64 MiB·기동 시 `wal_checkpoint(TRUNCATE)`로 쓰기 폭주를 견딘다. 반면 모델 호출 경로는 얇다. 이것이 LangBot을 "프롬프트 래퍼"가 아니라 **메시징 운영체제**로 만드는 성질이다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 실행 단위 — 네 가지 프로세서, 하나의 정책 런타임

사용자에게 보이는 실행 단위는 넷이다. **Chat**(파이프라인, 스테이지 체인), **Agent**(플러그인 Runner가 구동), **Workflow**(그래프 워커), **플러그인 이벤트 프로세서**(독립 구독). 넷은 같은 봇 라우트 테이블(`event_bindings`)에서 갈라지고, 입장·레이트리밋·필터·장문 처리는 `pkg/message_policy/`의 공유 런타임을 통과한다. 이 분리가 핵심이다. 정책을 파이프라인 안에 넣으면 Agent와 커맨드 응답이 같은 규칙을 못 쓰게 된다.

파이프라인 자체는 책임 연쇄(responsibility chain)이고, 스테이지는 생성기일 수 있다(스트리밍).

$$
\mathcal{P} = S_{n} \circ \cdots \circ S_{1}, \qquad S_{i}(q) \to (q', r), r \in \lbrace \mathrm{CONTINUE}, \mathrm{INTERRUPT} \rbrace
$$

`INTERRUPT`는 즉시 체인을 끝내고, `CONTINUE`는 질의를 변형해 넘긴다. 등록은 `@stage_class('Name')` 데코레이터와 패키지 import 부작용으로 이뤄지며, 별도 레지스트리를 만들지 말라는 규율이 `ARCHITECTURE.md`에 명시돼 있다. 등록된 스테이지 계열은 다음과 같다.

| 스테이지 | 역할 | 근거 |
| :--- | :--- | :--- |
| `GroupRespondRuleCheckStage` | 그룹 응답 규칙(멘션·접두·정규식·확률) 판정 | `pipeline/resprule/resprule.py` |
| `BanSessionCheckStage` | 차단 세션 확인 | `pipeline/bansess/` |
| `PreContentFilterStage` / `PostContentFilterStage` | 입·출력 금칙어 필터 | `pipeline/cntfilter/` |
| `RequireRateLimitOccupancy` / `ReleaseRateLimitOccupancy` | 세션 슬롯 획득·반납 | `pipeline/ratelimit/` |
| `RequireDailyMessageQuota` | 일일 메시지 쿼터 | `pipeline/` |
| `PreProcessor` | 전처리(대화 이력 주입 등) | `pipeline/preproc/` |
| `LongTextProcessStage` | 장문 분할·요약 전환 | `pipeline/longtext/` |
| `SpeechRecognitionStage` / `TextToSpeechStage` | STT·TTS | `pipeline/speech/` |
| `MessageProcessor` | Chat 처리기 위임 | `pipeline/process/` |
| `ResponseWrapper` | 응답 래핑(인용·멘션) | `pipeline/wrapper/` |
| `SendResponseBackStage` | 플랫폼 어댑터로 전송 | `pipeline/respback/` |

### B. 동시성과 입장 제어 — 두 개의 세마포어와 하나의 큐

`concurrency` 기본값은 파이프라인 20, 세션당 1, 대기 질의 1,000(워크스페이스당 100)이다. `Controller`는 전역 세마포어와 세션 슬롯을 함께 요구한다.

$$
\mathrm{admit}(q, t) = \left[ \sigma_{p}(t) < C_{p} \right] \wedge \left[ \sigma_{s}(q, t) < C_{s} \right], \qquad C_{p} = 20, C_{s} = 1
$$

세션 슬롯이 1이라는 사실이 중요하다. 같은 대화의 두 메시지가 병렬로 LLM을 호출하면 이력이 갈라지고 순서가 뒤집힌다. 대신 LangBot은 **진행 중 실행에 후속 입력을 흘려넣는 조향(steering)** 경로를 둔다. 같은 대화에 새 메시지가 오면, Runner가 조향을 지원하고 대상 실행이 살아 있을 때 세션 슬롯을 기다리지 않고 그 실행의 큐에 들어간다. 큐 상한은 `MAX_STEERING_QUEUE_ITEMS = 100`이고, 첨부가 있는 메시지는 실행이 사용자의 답을 기다리는 상태(`waiting_run_ids`)일 때만 흡수된다. 참조가 실행 단위이기 때문에 흡수하면 파일을 잃기 때문이다. 커맨드는 조향 대상이 될 수 없다. 커맨드는 슬롯이 풀린 뒤 `CommandHandler`로 가야 한다.

메시지 난타는 집계(aggregation)로 흡수한다. 라우트 정책의 `delay`는 1.0–10.0초로 클램프되고(기본 1.5초), 버퍼가 `MAX_BUFFER_MESSAGES = 10`에 닿으면 즉시 플러시한다. 마지막 메시지 시각 기준 디바운스이므로, 타이머는 매 메시지마다 취소·재장전된다.

### C. 응답 정책의 확률 의미론

그룹 확률 규칙은 한 질의에 한 번만 추첨한다.

$$
\text{reply}(q) = \left[ \rho(q) < r \right], \qquad \rho(q) \sim U(0, 1) \text{ and frozen in } q.\mathrm{variables}
$$

추첨값을 질의에 고정하는 이유가 코드에 드러난다. `Controller`는 세션 슬롯을 잡기 전에 응답 규칙을 **미리 평가**해 조향 가능 여부를 판단하는데, 이때 쓴 난수와 본 실행의 난수가 다르면 "조향되면 답하고 아니면 안 답하는" 모순이 생긴다. 같은 키(`_group_response_random_draw`)를 복사해 넘기는 것이 그 방지책이다. 정책 기본값은 보수적이지 않다. `group-respond-rules.enabled`가 기본 `False`이고, `match_group_rules`는 비활성일 때 **모든 메시지를 통과**시킨다. 즉 그룹에서 멘션 없이 답하지 않게 하려면 규칙을 켜야 한다. 레이트리밋도 기본 비활성(창 60초, 한도 60, 전략 `drop`)이다.

레이트리밋은 고정 창(fixed window) 카운터다.

$$
c_{q, w}(t) = \#\left\lbrace m \in M_{q} : \left\lfloor t_{m} / w \right\rfloor = \left\lfloor t / w \right\rfloor \right\rbrace, \qquad \text{admit} \iff c_{q, w}(t) < L
$$

구현은 세 가지를 더 한다. 첫째, 세션 컨테이너 맵을 10,000개로 상한하고 60초마다 TTL(최소 300초) 정리와 가장 오래된 항목 축출을 수행한다. 둘째, 모든 보유 세션이 대기 중이면 **입장을 거부**해 공격자가 제어하는 맵이 무한히 자라지 않게 한다. 셋째, `wait` 전략은 다음 창까지 `sleep`한다. 다만 대기 후 이전 창의 `count`를 그대로 쓰는 경로가 남아 있어(창이 바뀌면 `records`를 비우고 1로 시작하는 분기와, 아니면 `count + 1` 하는 분기) 한 번의 초과가 창 경계에서 상쇄될 수 있다. §4에서 다시 다룬다.

### D. 실행 원장 — 임차(lease)와 펜싱(fencing)으로 소유권을 정한다

Agent 실행은 호스트와 플러그인 Runner로 분리된다. **호스트가 권한·도구·원장·전사를 소유**하고, Runner는 실행만 한다. 원장 상태 기계는 `created → queued → claimed → running → completed | failed | cancelled | timeout`이고, `running`은 큐 이름 없이 임차로 표현된다.

임차는 60초 단위로 갱신되고(`claim_lease_expires_at`), 만료된 임차의 실행은 다른 런타임이 다시 클레임할 수 있다. 소유권 판정은 시각 비교 하나로 끝난다.

$$
\mathrm{owner}(r, t) = \left[ t < t_{\mathrm{claim}}(r) + T_{\mathrm{lease}} \right], \qquad T_{\mathrm{lease}} = 60
$$

여기에 두 개의 안전장치가 붙는다. 첫째, 터미널 상태로 간 실행을 다른 상태로 옮기려 하면 `TerminalRunTransitionError`가 난다. 둘째, 터미널 쓰기가 지연되면 `TerminalWriteDeferred`로 임차 유지보수에 결과를 넘긴다. 즉 "늦게 도착한 완료"가 "이미 취소된 실행"을 덮어쓰지 못한다. 워크플로 실행은 이 원장이 아니라 별도 영속화(run·step·version·data table)를 쓰고, 모니터링에서 `workflow` 소스로 같은 화면에 합류한다.

그 위에 세 개의 저장소가 얹힌다. `event_log_store`(실행 이벤트), `transcript_store`(사용자·어시스턴트 전사, 인라인 이미지는 `redact_inline_images()`로 메타데이터만), `run_journal`(재개용 저널). 대화 이력은 Runner 프로토콜 v1에서 기본적으로 프롬프트에 인라인되지 않는다. Runner가 호스트의 `history_page`·`history_search` 권한으로 당겨 간다(`context_builder.py`). 컨텍스트를 호스트가 소유하면 플러그인이 임의로 과거를 위조할 수 없다.

### E. 도구 표면 — 28개 플랫폼 도구, 126개 MCP 도구, 16개 capability

에이전트가 만질 수 있는 표면을 세 층으로 나눈다.

| 층 | 규모 | 통제 |
| :--- | :--- | :--- |
| 플랫폼 도구(런타임 내장) | 28개(이벤트 14, 봇 14), 위험 등급 `read` 11 / `write` 5 / `dangerous` 12 | 봇별 `allowed_platform_tools` 허용목록, 이벤트 패턴 매칭, 파이프라인은 `event_reply`·`platform_send_message` 기본 제외 |
| 애플리케이션 오퍼레이션 → MCP | 문서 레지스트리 263개 중 126개를 노출 | 오퍼레이션마다 `Permission`, `side_effect`, 입출력 JSON 스키마, 주체(`principals`) 선언 |
| 플러그인 capability | 16개(위험 3개: `bot.platform_api`, `mcp`, `sandbox`) | 설치 단위 동의, 미선언 플러그인은 레거시 16개 전체 부여 |

MCP 노출은 선언적이다. `MCP_EXPOSURES`가 `operation_id → tool_name` 매핑만 갖고, 스키마와 권한은 오퍼레이션 계약에서 파생된다. 그래서 도구 목록이 계약과 어긋날 수 없다. 반대로 계약에 없는 엔드포인트를 에이전트에 열어 주려면 오퍼레이션·MCP·스킬을 같은 PR에서 갱신하라는 규율이 문서화돼 있다.

권한은 워크스페이스 역할 5종 × 권한 15종의 부분순서다(OWNER ⊃ ADMIN ⊃ DEVELOPER/OPERATOR/VIEWER). 플러그인 호출은 설치 시 부여된 capability 집합과 요청 주체의 권한을 **교집합**으로 평가한다. 즉 "설치 동의는 했지만 호출자가 VIEWER"면 거부된다.

### F. Box — 샌드박스는 자원 벡터와 불변 아티팩트로 계약된다

Box는 Core와 파일시스템을 공유하지 않는다. 통신은 인증 RPC뿐이고 사용자 호스트 마운트는 지원하지 않는다. 백엔드는 `host`(신뢰 개발용, 비샌드박스), `nsjail`, `e2b`, Docker 프로필이며, 실행마다 자원 벡터가 고정된다.

$$
\mathbf{r} = (\mathrm{cpus}, M_{\mathrm{MB}}, \mathrm{pids}, Q_{\mathrm{ws}}), \qquad \mathrm{maxSessions} \in \lbrace 0, 1 \rbrace, \quad \mathrm{maxManagedProcesses} = 0
$$

`SandboxAdmissionPolicy`는 배포가 소유하는 하드 상한이고, 기본값은 `cpus=1.0`, `memory_mb=512`, `pids_limit=128`, `read_only_rootfs=True`, `max_grant_ttl_sec=300`, `max_timeout_sec=120`이다. `max_sessions`가 0 또는 1만 허용되고 `max_managed_processes`가 0만 허용된다는 것은, **grant 기반 실행에서는 동시 세션과 관리 프로세스를 코드 차원에서 금지**한다는 뜻이다. 재사용은 "용량이 남지 않았을 때 기존 Box를 다시 쓰는" 방향으로만 허용된다.

스킬 아티팩트는 이름·메타데이터가 아니라 **내용 다이제스트**로 마운트된다(`/opt/langbot-artifacts/<digest>`). Docker는 Box 생성 시 읽기 전용 캐시를 마운트하고 실행 전에 검증된 패키지를 원자적으로 추가하며, E2B는 사설 스테이징 사본을 봉인·검증한 뒤 안정 프로젝션을 게시한다. nsjail은 실행마다 별도 네임스페이스에 마운트를 적용한다. 그래서 "Box를 잡은 뒤 스킬을 활성화"해도 세션이 재생성되지 않는다. 같은 Box를 공유하는 프로그램 사이는 격리되지 않는다는 점도 문서가 명시한다(공유 파일시스템 경계).

### G. 워크플로 — 27개 스텝, 시간 예산, 루프 상한

워크플로는 Chat·Agent와 나란한 네 번째 프로세서다. 그래프는 트리거별 `start` 스텝 하나에서 출발해 분기·루프·지연을 걷고, LangBot에는 Execution API로만 접근한다. 스텝 카탈로그는 27종(`agent`, `tool`, `operation`, `call`, `llm`, `classify`, `extract`, `knowledge`, `random`, `code`, `history`, `tts`, `asr`, `platform`, `condition`, `remember`, `set`, `transform`, `reply`, `ask`, `send`, `http`, `handoff`, `loop`, `delay`, `table`, `start`)이고, 실행 예산은 다음과 같다.

$$
\text{budget} = 600\mathrm{s} \text{(waits excluded)}, \qquad \#\mathrm{steps} \le 1000, \qquad \left| \mathrm{loop} \right| \le 500, \qquad \mathrm{depth} \le 8
$$

`ask`(사람 대기)와 `delay`(지연)는 시간 예산을 쓰지 않고, 최대 지연·대기 모두 24시간이다. 재시도 가능 스텝 집합(`RETRYABLE`)은 읽기·계산 스텝으로 한정하고, `start`·`condition`·`handoff`는 폴백이 없다. 프로세서가 서로를 부르는 깊이는 8단계로 막는다. 이 수치들은 "워크플로가 조용히 무한 루프에 빠지지 않는다"는 계약을 수로 표현한 것이다.

### H. 플러그인 프로토콜과 아카이브 신뢰

플러그인은 별도 프로세스에서 돈다. 제어 전송은 stdio(로컬 실행) 또는 WebSocket(컨테이너·`--standalone-runtime`)이고, 동작 어휘는 네 방향 167개다(`PluginToRuntimeAction` 89, `LangBotToRuntimeAction` 40, `RuntimeToPluginAction` 26, `RuntimeToLangBotAction` 7). 아카이브는 설치 전에 검증된다. ZIP 주석의 엄격한 인증서 봉투에서 정규화 ZIP 다이제스트를 Ed25519로 검증하고, 아티팩트 SHA-256·키 ID·admission 코드를 설치 행에 남긴다. 신뢰 키 링이 비어 있는 것은 OSS의 정상 상태이고, 잘못된 설정은 **fail-closed**다. 깨진 서명을 "서명 없음"으로 취급하지 않는다.

---

## 3. 구조적 비교 (Comparative Positioning)

LangBot은 "챗봇 프레임워크"와 "에이전트 하네스" 사이에 있다. 비교축을 다섯으로 잡으면 위치가 분명해진다: 어댑터 폭, 정책 런타임의 공유 여부, 실행 상태의 내구성, 도구 격리, 권한 모델.

| 항목 | LangBot 4.12 | CowAgent | AgentScope 2.0 | Dify / Coze | n8n | OpenHuman |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| IM 어댑터 수(공식+커뮤니티) | 21 | 소수 | ✗(코드 퍼스트) | 웹/API 중심 | 웹훅 | ✗ |
| 정책 런타임 공유(Chat·Agent·커맨드) | ✓ | 부분 | ✗ | 부분 | ✗ | ✗ |
| 실행 원장·임차·펜싱 | ✓ | ✗ | 부분(세션 상태) | 부분 | 부분 | ✗ |
| 샌드박스(컨테이너·nsjail·E2B) | ✓ | ✗ | ✓ | ✓(클라우드) | ✗ | ✗ |
| 설치 단위 권한 동의 | ✓(16 capability) | ✗ | 부분 | ✗ | ✗ | ✗ |
| MCP 서버 + 클라이언트 양방향 | ✓(126 + 외부 로더) | ✗ | 클라이언트 | 부분 | ✗ | ✗ |
| 워크플로 스텝 타입 | 27 | ✗ | 코드 | ✓ | ✓(노드) | ✗ |
| 라이선스 | Apache-2.0(+런타임 AGPL) | MIT | Apache-2.0 | 오픈코어 | fair-code | MIT |

숫자로 보면 LangBot의 차별점은 **폭**이다. 어댑터 21종, 모델 requester 구성 46종(OpenAI 호환 계열 포함), 벡터 DB 7종(Chroma, pgvector, Qdrant, Milvus, Valkey Search, SeekDB, Chroma FTS), 플랫폼 도구 28종, 워크플로 스텝 27종, MCP 도구 126종. 같은 폭을 가진 오픈소스가 드물고, 이 폭이 곧 "한 번 붙이면 여러 방에서 쓴다"는 제품 주장의 근거다.

반대로 **깊이의 증거**는 없다. 이 저장소에는 벤치마크 표가 없고, 처리량·지연·정확도에 대한 자체 측정도 없다. 문서가 제시하는 것은 능력 목록과 계약이지 성능 수치가 아니다. 연구 문헌과 비교하려면 "무엇을 측정했는가"가 아니라 "무엇을 계약으로 고정했는가"로 읽어야 한다. 그 계약은 꽤 구체적이다. 263개 오퍼레이션 각각의 권한·부작용·스키마, 167개 RPC 동작, 28개 도구의 위험 등급, 27개 워크플로 스텝의 입출력 키가 코드에 있다.

생태계 위치도 특이하다. LangBot은 스스로를 "에이전트가 운영하는 제품"으로 설계했다. `AGENTS.md`·`ARCHITECTURE.md`·`llms.txt`·`skills/` 9종·MCP 서버·`lbctl`이 모두 "코딩 에이전트가 LangBot을 설치·구성·검증하게" 만드는 표면이다. 즉 이 저장소는 에이전트 하네스이면서 동시에 **에이전트가 조작하는 대상**이다. 이 이중성은 §4의 유지보수 부담과 §5의 재사용 포인트를 동시에 만든다.

---

## 4. 한계점 및 실패 모드 (Limitations & Trade-offs)

1. **성능·정확도 주장의 실측 부재**: 벤치마크·부하 시험·품질 평가가 저장소에 없다. 21개 어댑터의 "지원"은 기능 존재를 뜻하고, 스트리밍·미디어·레이트리밋 하에서의 처리량은 측정되지 않는다. `README`의 "Reliable runtime"은 아키텍처 주장이지 수치가 아니다.
2. **레이트리밋 알고리즘 선택이 하드코딩**: `create_rate_limiter()`는 `algo_name = 'fixwin'`으로 고정한다. 알고리즘 레지스트리(`@algo_class`)가 있으나 설정으로 고를 수 없고, 슬라이딩 윈도·토큰 버킷 구현도 없다. 고정 창은 창 경계에서 2배 버스트를 허용한다(창 전환 직후 `L`개 + 직전 창 잔여).
3. **`wait` 전략의 재검사 누락**: 대기 후 `now`만 다시 계산하고 `count`는 이전 창 값을 유지한다. 창이 바뀌었으면 `count + 1`로 기록되므로 실제 카운트가 한도보다 1 커질 수 있다. 드롭 전략에는 영향이 없지만, "대기 후 반드시 입장"이라는 의미론이 한도 초과를 만든다.
4. **그룹 응답 기본값이 열려 있다**: 정책 스키마의 `group-respond-rules.enabled` 기본값이 `False`이고, 비활성이면 모든 그룹 메시지가 통과한다. 봇을 그룹에 넣고 규칙을 켜지 않으면 모든 발언에 답한다. 안전한 기본값이 아니라 "명시적으로 조이게 하는" 기본값이다.
5. **위험 등급은 게이트가 아니다**: 도구의 `risk`(read/write/dangerous)는 카탈로그 메타데이터로 UI 경고와 문서에 쓰이지만, 실행 시 등급별 승인 절차를 강제하지 않는다. 실효 통제는 봇별 허용목록인데, 새 Agent의 기본 허용목록은 `platform` 범위 도구 14개 전부이고 그중 6개가 `dangerous`다(`default_agent_platform_tools()`). 즉 메시지 삭제·그룹 이름 변경·음소거·추방·그룹 탈퇴가 기본으로 켜진다.
6. **미선언 플러그인의 레거시 권한**: `permission_declaration`이 없는 구 플러그인은 `LEGACY_CAPABILITIES`(16개 전부, 위험 3개 포함)로 확장되고 경고 한 줄만 남는다. 하위 호환을 위한 선택이지만, "동의 없는 설치"가 조용히 광범위 권한을 얻는 경로다.
7. **벡터 검색 인터페이스가 백엔드 능력을 초과한다**: API는 `vector`·`full_text`·`hybrid`와 `vector_weight`를 받지만, pgvector는 하이브리드를 지원하지 않아 벡터 전용으로 폴백하고(컬렉션당 1회 경고), Valkey Search는 `vector_weight`를 받고도 무시한다(filter-then-KNN). 같은 코드가 백엔드에 따라 다른 검색 의미를 갖는다.
8. **Box 동시성은 정책으로만 넓힌다**: `max_sessions`는 0 또는 1, `max_managed_processes`는 0만 허용된다. grant 기반 실행에서 다중 세션·백그라운드 프로세스가 필요한 워크로드는 이 계층 밖으로 나가야 한다.
9. **SQLite 기본값의 운영 부담**: 기본 DB가 SQLite이고, 쓰기 폭주를 30초 `busy_timeout`·64 MiB WAL 한도·기동 시 TRUNCATE 체크포인트로 버틴다. 체크포인트가 끝나지 않으면 기동이 실패하고 다음 기동에서 재시도한다. 다중 인스턴스·멀티테넌트는 PostgreSQL과 별도 백필 게이트(`session_summary_backfill --writers-stopped`)를 요구한다.
10. **자동 재개 없음**: 문서가 명시한다. "This does not add automatic run resumption." 재시작 후 만료된 실행 세션은 도구를 호출할 수 없고, 호스트가 거부한다. 복구는 명시적 retry/resume 요청 경로로만 일어난다. 내구성은 "중복 실행 방지"까지이고 "이어서 실행"은 아니다.
11. **요약 백필이 시작 경로에 있다**: OSS 기동 시 `SessionSummaryBackfill`이 HTTP·메시지 프로듀서보다 먼저 완료된다. 큰 이력에서는 기동 시간이 이력 크기에 비례하고, 잘못된 메타데이터는 진단을 위해 기동을 멈춘다.
12. **문서·자산 비중**: 저장소 176 MB 중 `docs/`가 87 MB다. 코드 대비 문서·이미지 비중이 크고, 문서 사이트가 별도 Node 24 빌드를 요구한다. 기여자가 문서만 고치려 해도 이 빌드 체인을 알아야 한다.
13. **계약 드리프트는 규율에 의존**: MCP 노출 126개와 오퍼레이션 263개, `skills/` 9종이 "같은 PR에서 갱신" 규칙으로만 맞춰진다. 자동 검사가 아니라 리뷰 규율이다. 오퍼레이션을 추가하고 MCP·스킬을 빠뜨리면 에이전트 표면이 조용히 뒤처진다.
14. **이중 라이선스의 해석 부담**: 루트와 SDK 라이선스 파일은 모두 Apache-2.0인데, SDK README는 런타임(`src/langbot_plugin/runtime/`)이 AGPL이라고 선언한다. 파일 헤더가 아니라 README 문장으로만 경계가 표시되어, 배포 형태에 따라 의무가 달라진다.
15. **본체의 언어 혼재**: 사용자 문서는 9개 언어지만 코드 주석·오류 메시지는 중국어와 영어가 섞여 있다(스테이지 docstring, 레이트리밋 알고리즘 오류 메시지 등). 기능에는 영향이 없으나 외부 기여의 진입 비용이다.
16. **4.x는 3.x DB를 업그레이드하지 않는다**: 마이그레이션 체인이 4.x에만 있다. 장기 운영 인스턴스는 데이터 이전을 별도로 계획해야 한다.

---

## 5. 연구 및 실무 활용 포인트 (Research Impact)

- **정책을 실행 단위 밖으로 빼는 패턴**: `message_policy`처럼 입장·레이트리밋·필터·장문·응답 래핑을 공유 런타임으로 두면, Chat·Agent·커맨드가 같은 규칙을 쓴다. 에이전트 시스템에서 "정책은 어디에 사는가"를 정할 때 그대로 참조할 수 있는 배치다.
- **실행 상태를 원장으로**: `created → queued → claimed → running → terminal`과 60초 임차, 터미널 전이 오류, 지연 쓰기 위임은 분산 실행에서 흔한 "중복 완료"와 "유령 실행"을 함께 막는다. 특히 "터미널 상태는 되돌릴 수 없다"는 불변식을 코드 예외로 강제한 것이 재사용 가치가 높다.
- **조향(steering)을 세션 슬롯과 분리**: 세션당 동시성 1을 유지하면서 후속 입력을 진행 중 실행에 흘려넣는 설계는, 대화형 에이전트의 "말 끊기" 문제에 대한 실무적 답이다. 큐 상한 100과 첨부 예외 규칙까지 포함해 그대로 옮길 수 있다.
- **도구 카탈로그에 위험 등급과 주체를 붙이기**: 위험 등급이 게이트는 아니더라도, `read/write/dangerous`와 `side_effect`·`principals`를 계약에 넣어 두면 승인 UI·감사·허용목록을 같은 데이터에서 파생할 수 있다. LangBot은 그것을 MCP 노출 allowlist와 결합했다.
- **스킬의 점진적 공개**: 프롬프트에는 이름과 설명만 넣고, `activate` 도구 호출로 전체 지시를 가져오게 한다(`SkillManager.build_skill_aware_prompt_addition`). 컨텍스트 예산이 작은 모델에서 스킬 수를 늘리는 표준 패턴이다.
- **아티팩트를 다이제스트로 마운트**: 스킬 패키지를 이름이 아니라 내용 해시로 마운트하고, 실행 핀으로 리비전을 고정하면 "활성화 도중 버전이 바뀌는" 문제가 사라진다. 공유 Box 안의 프로그램 간 격리는 보장하지 않는다는 한계까지 명시한 것이 정직하다.
- **어댑터 경계의 규율**: 플랫폼 차이는 `sources/`에서 SDK 엔티티로 흡수하고, URL 수명·재발급은 `image_urls.py` 같은 별도 계층이 맡는다. 새 플랫폼을 붙일 때 "상위 로직을 고치지 않는다"는 규칙이 문서와 코드 구조로 동시에 지켜진다.
- **에이전트가 운영하는 제품 표면**: `llms.txt`, `AGENTS.md`, MCP 서버, CLI, 스킬을 제품의 1급 표면으로 두면, 코딩 에이전트가 설치·구성·검증을 대신할 수 있다. 자동화 파이프라인을 설계할 때 참고할 배포 전략이다.
- **연구로 이어질 지점**: (i) 21개 어댑터 위에서의 종단 지연·처리량 측정, (ii) 고정 창 vs 슬라이딩 윈도 vs 토큰 버킷의 그룹 채팅 공정성 비교, (iii) 임차 기반 실행 원장의 장애 주입(프로세스 킬·DB 지연) 하 정확성, (iv) 위험 등급 기반 승인 게이트의 실제 사고 감소 효과, (v) 스킬 점진 공개의 컨텍스트 절감 대 정확도 곡선.
