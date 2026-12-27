# 🛡️ ARTEX (BaaRai/ARTEX): 증거를 남기는 자율 침투 테스트 — 이중 그래프 탐색, 기록 MITM 프록시, 승인·예산·샌드박스 게이트

- **Repository**: [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) · 설치 안내 [INSTALL.md](https://github.com/BaaRai/ARTEX/blob/main/INSTALL.md) · 코드 수준 아키텍처 [docs/ARCHITECTURE.md](https://github.com/BaaRai/ARTEX/blob/main/docs/ARCHITECTURE.md) · 샌드박스 [docs/SANDBOX.md](https://github.com/BaaRai/ARTEX/blob/main/docs/SANDBOX.md) · XBOW 평가 하네스 [docs/XBOW_BENCHMARK.md](https://github.com/BaaRai/ARTEX/blob/main/docs/XBOW_BENCHMARK.md) · 변경 기록 [CHANGELOG.md](https://github.com/BaaRai/ARTEX/blob/main/CHANGELOG.md)
- **Stars**: ⭐ 54,021 (forks 19,378, watchers 315, open issues 277, created 2026-10-08 21:14 UTC, last push 2026-12-27 03:41 UTC, 기본 브랜치 `main`, 누적 커밋 **3,531개**, 기여자 API **237명**(익명 포함; 상위 `BaaRai` 1,791·`Autumn-27` 381·`renaesop` 86·`AdrianSantamariaR` 75·`Coff0xc` 67), 릴리스 **7**·태그 7(최신 정식 `v0.7.2`, 2026-12-14 16:45 UTC), GitHub 언어 **Go**(22.37 MB)·TypeScript(3.07 MB)·Python(580 KB)·JavaScript(446 KB)·Shell(250 KB)·PLpgSQL(127 KB)·CSS·Dockerfile·HTML·Go Template·Batchfile, **AGPL-3.0**(`LICENSE`, 34,523 B), 저장소 크기 43,834 KB; 2026-12-27 12:55~13:10 KST `gh api`·얕은 클론(`59fe0f8`, 12-27 03:41 UTC) 실측. 같은 날 07:50 KST 조회 값은 53,785 별·포크 19,319·열린 이슈 282·12-26 22:24 UTC 푸시였다.
- **Category**: `Agent` / Autonomous Penetration Testing · Dual-Graph Exploration · Evidence-Bound Findings · Sandboxed Red-Team Runtime
- **Project**: GitHub 사용자 `BaaRai`가 운영하는 자기 호스팅(self-hosted) 멀티에이전트 모의해킹 플랫폼 **ARTEX**("Autonomous penetration testing that keeps its receipts."). 단순 스캐너 래퍼가 아니라 **플래너가 목표를 의도(intent)로 쪼개고, 워커가 실제 도구(Kali/Bash/HTTP)를 실행한 뒤 결과를 이중 그래프에 되받아 쓰는** 폐루프 시스템이다. 공유 **자산 그래프**는 "무엇이 존재하는가", 과제별 **탐색 그래프**는 "무엇을 시도해 무엇을 얻었고 왜인가"를 담고, 앵커(`exploration_anchors`)가 둘을 묶는다. 기록용 MITM 프록시와 브라우저 확장이 실제 요청/응답을 보관하며, 발견(finding)은 그 증거에 연결돼야 `verified`가 된다. 이 저장소는 원작 `Autumn-27/ARTEX`의 **커뮤니티 후속 저장소**이고, 원본 저장소는 더 이상 공개가 아니다. Go 모놀리식 백엔드(Next.js UI를 `go:embed`로 내장) + PostgreSQL 16, Anthropic/OpenAI 호환 엔드포인트 또는 로컬 Ollama를 쓰며, 에이전트 코어는 같은 원작자의 [`norma`](https://github.com/Autumn-27/norma) SDK(`agentcore`/`tool`/`permission`/`harness`/`memory`/`transcript`) 위에 있다.
- **License / Runtime**: **AGPL-3.0**(네트워크로 수정판을 제공하면 전체 소스 공개 의무) + 유지보수자가 덧붙인 별도 이용 제한·면책 조항(소유 자산·자체 랩·공개 범위 버그바운티만 허용, 무단 사용은 약관 위반). Go 1.26.11(`go.mod`, 빌드 이미지 `golang:1.26.12`), 웹 빌드 Node 22, PostgreSQL 16, Docker Engine 24+·Compose v2·buildx(rootless Podman은 소켓 자동 감지·경고 상태), 호스트 포트 8787(콘솔)·8788(기록 프록시). 산출물은 `cmd/` 13개 바이너리, 스킬 23개 디렉터리(51파일), `docker-compose*.yml` 10개, CI 워크플로 4개.
- **Key Themes**: 플래너–워커 폐루프(`goal → intent → fact/finding → prove_goal`), 자산·탐색 **이중 그래프**와 앵커·커버리지 원장, 과제 지속 **todolist**(전제조건이 fact로 충족될 때 다음 단계), 기록 MITM 프록시(`:8788`, 자체 CA)·브라우저 확장·트래픽 재생·`retester`, **3급 승인 게이트**(allow/deny/ask + 규칙 우선순위 + argv 접두사 문법 + LLM 판정 폴백), 대상 게이트·연결 시점 DNS 고정(`PinnedDialer`·`RedirectCheck`), 토큰 버킷 소음 거버너 3프로필, **원장 기반 계층 예산**(task→intent→planner round), `ARTEX_SANDBOX=required` 기본값과 `artex-runner`/`artex-worker`/`artex-egress-proxy` 3중 격리, nonce 프레이밍 도구 출력 경계, `ARTEX_NOISE_PROFILE`, `ARTEX_UNTRUSTED_BOUNDARY`, `ARTEX_TASK_BUDGET_TOKENS`·`ARTEX_INTENT_BUDGET_TOKENS`, Turbo 모드, Active-SLAM 커버리지, XBOW 블랙박스 벤치마크 하네스

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

자율 모의해킹 에이전트가 실제로 쓸모 있으려면, "찾았다"는 주장이 **그 요청과 응답으로 되짚어져야** 한다. 동시에 LLM이 실제 네트워크와 셸을 만지는 만큼, 자율성의 모든 걸음이 **범위·승인·예산** 안에서 일어나야 한다. ARTEX가 README와 `docs/ARCHITECTURE.md`에서 겨냥하는 병목은 일곱이다.

1. **대화 로그는 발견의 증거가 아니다.** 일반적인 LLM 침투 도구는 모델이 "SQL 주입이 있을 것 같다"고 말하면 그걸 발견으로 남긴다. ARTEX는 `:8788`의 **기록 MITM 프록시**(자체 CA)로 Bash/HTTP 도구 호출을 추적하고, 인증이 필요한 대상은 로드 언팩 브라우저 확장(`extension/`)으로 세션을 캡처해 같은 트래픽 저장소에 넣는다(텍스트 요청/응답을 `POST /api/traffic/ingest`로 배치 전송, 바이너리 본문 제외, 본문 256 KiB 절단, 배치 50건 상한). 발견은 **바인딩된 증거(요청/응답)와 원문 인용(verbatim quote)** 이 있을 때만 `verified`가 된다. gzip/deflate 본문은 인용 검사 전에 디코딩한다.
2. **목표와 진행이 한 그래프에 섞이면 재방문·중복·방향 상실이 생긴다.** ARTEX는 *무엇이 있나*와 *어디까지 갔나*를 두 그래프로 나눈다. 공유 **자산 그래프**(`root_domain → subdomain → ip → service → app → endpoint`)는 과제를 넘어 누적되고, 과제별 **탐색 그래프**(`goal / intent / fact / finding / hint` 노드, `spawns / derived_from / yields / proves` 간선)는 그 과제의 추론 이력을 남긴다. 부모–자식 관계와 중복 제거 키는 **프로그램이 계산**하고 에이전트는 원시 관측만 제출한다. 두 그래프는 `exploration_anchors(node_id, asset_id)`로 묶여 "어떤 자산을 어떤 의도가 시험했나"라는 **커버리지**를 만든다.
3. **폐루프는 끝이 없거나 방향을 잃기 쉽다.** 그래프 변경이 플래너를 깨우고 워커가 의도를 하나 집어 실행한 뒤 되받아 쓰는 이벤트 루프는, "새 방향이 없을 때" 스스로 멈춰야 한다. ARTEX는 플래너가 **과제 동안 유지되는 todolist**를 갖고(공격 사슬을 한 번 적어 두고 전제조건이 fact로 충족될 때만 다음 단계를 디스패치), **quiet mode**(미해결 목표 지문이 그대로면 중복 계획 라운드 억제)를 두며, 모든 목표가 `prove_goal`로 닫히면 과제를 종료한다. "대부분의 기상은 0개 의도를 디스패치한다"는 README의 서술이 이 종료 규칙을 요약한다. `goal_met` 도구는 과별 증명을 건너뛰므로 기본적으로 바인딩하지 않는다.
4. **자율성과 승인·범위가 충돌한다.** "모든 호출을 사람이 승인"하면 자율이 아니고, "전부 허용"하면 사고가 난다. ARTEX는 도구 호출마다 규칙(`string`·`regex`·**argv 접두사**)을 우선순위 순으로 평가해 `allow`(즉시 허용, 하위 규칙 단축)·`deny`(차단)·`ask`(보류 후 승인 대기)로 나눈다. 규칙이 하나도 맞지 않으면 LLM 판정 폴백이 있고, 판정 실패는 기본적으로 허용하지 않는다. `argv` 규칙은 **단일 단순 명령**의 접두사가 정확히 같을 때만 맞으므로 파이프·리다이렉트·래퍼·치환을 통해 허용을 물려받지 못한다. **Turbo 모드**는 과제 단위 스위치로, 운영자가 이미 승인한 범위 안의 승인 요청만 자동 수락한다(거부 규칙에 걸린 요청, 도구·MCP·스킬 같은 영속 변경은 여전히 사람을 기다린다).
5. **비용·소음·폭주를 동시에 묶어야 한다.** 작업 하나에 플래너 라운드와 N개 워커 실행이 겹치므로, ARTEX는 **계층 예산**(과제 → 의도 → 플래너 라운드)으로 토큰·턴·비용을 상한하고 한도 근처에서 강제 마무리 라운드를 돈다. 대상에게 보내는 트래픽은 **소음 거버너**(호스트별 토큰 버킷·동시성·지터·429/503 백오프·짧은 GET 캐시)로 조절하고 `quiet|balanced|aggressive` 프로필을 고른다. 호스트 단위 **단일 작성자 임대**(한 호스트에 한 워커)와 커버리지 원장이 중복 공격과 대상 과부하를 줄인다.
6. **격리가 기본값이어야 한다.** `ARTEX_SANDBOX`는 `required`가 기본이며, 에이전트 명령(Bash·셸·커스텀 명령/스크립트 도구)은 패널 컨테이너가 아니라 `artex-runner`가 과제마다 띄우는 일회용 `artex-worker` 컨테이너에서 돈다. 워커 트래픽은 과제별 `artex-egress-proxy`(허용 목록 + never-list)를 지나고, `artex-runner`가 없으면 새 과제를 거부하고 진행 과제를 일시정지하며 **로컬 폴백이 없다**. 개발용으로 `ARTEX_SANDBOX=off`를 명시하면 시끄러운 배너와 과제 이벤트 기록이 남는다.
7. **대상이 쓴 텍스트는 명령이 아니다.** 대상 응답·스캐너 출력·웹 페이지는 모두 외부 텍스트인데, 모델은 도구 결과를 지시문처럼 읽을 수 있다. ARTEX는 모든 에이전트에 대해 도구 결과를 **nonce 태그 마커** 사이에 프레이밍해 데이터로 취급하게 한다(기본 켜짐, `ARTEX_UNTRUSTED_BOUNDARY=0`으로 해제). 더해 대상이 공급하는 역직렬화·설치 명령(`yaml.load`·`pip install`·`npm`·`git config alias.` 등)에는 `ask` 규칙을 걸고, `sqlmap`·`sqlite3`·`nmap`에는 상시 허용 규칙을 거부한다.

| 병목 | ARTEX의 장치 | 핵심 코드/문서 |
| :--- | :--- | :--- |
| 증거 없는 발견 | 기록 MITM 프록시·브라우저 확장·인용 검사·`retester` | `traffic/`, `evidence/`, `docs/vulnerability-traffic-evidence.md` |
| 목표·진행 혼합 | 자산 그래프 + 탐색 그래프 + 앵커 + 커버리지 원장 | `db/`, `db/finding_assets.go`, `docs/ARCHITECTURE.md` |
| 무한 루프·방향 상실 | todolist·quiet mode·`prove_goal`·dead-end 목록 | `agent/planner.go`, `agent/attack_state.go` |
| 자율성 vs 승인 | 3급 게이트·argv 접두사 문법·대상 게이트·Turbo 제한 | `intercept/`, `guard/` |
| 비용·소음 | 계층 예산·토큰 버킷 거버너·커버리지 | `agent/budget.go`, `egress/egress.go` |
| 격리 | `ARTEX_SANDBOX=required`·runner/worker/egress-proxy | `sandbox/`, `docs/SANDBOX.md`, `docs/LANDLOCK.md` |
| 프롬프트 주입 | nonce 도구 출력 경계·ask 규칙·deny 우선 | `agent/untrusted_boundary.go`, `intercept/` |

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — Go 1,996파일 602,992줄(테스트 1,302파일 330,692줄), 스킬 23개

| 영역 | 규모(실측) | 내용 |
| :--- | ---: | :--- |
| `cmd/` | 13 바이너리 | `artex`, `artex-runner`, `artex-egress-proxy`, `artex-mcp-server`, `artex-mcp-bridge`, `artex-evidence-verify`, `artex-exec-wrap`, `artex-nmap`, `artex-adb`·`artex-adb-broker`·`artex-adb-relay`·`artex-android-surface`, `artex-archive-check` |
| `agent/` | 422파일 | `goals`(목표 분해)·`planner`(유일한 의도 생성자)·`worker`(실행자)·`mainagent`(휴먼 인 더 루프)·`retester`; `toolcatalog.go`; `untrusted_boundary.go`; `budget.go`; `attack_state.go`; `capability*.go` |
| `server/` | 568파일 | `net/http` mux(약 270 라우트)·`Manager`·`Engine`·JWT·SSE·`steer`·트래픽 보존 스윕·압승인 API |
| `db/` | 353파일 · 마이그레이션 51 | 스키마(`schema.sql`)·자산/탐색 그래프·`secrets.go`(AES-256-GCM)·`task_budget`; `db/migrations`는 0001–0049 고정 번호 + `0050_dreamer_created_lease.sql`·`0050_finding_cvss_vector.sql` 같은 이름 기반 마이그레이션 |
| `traffic/` | 196파일 | `go-mitmproxy` 기반 기록 프록시·재생·재작성 규칙·본문 아카이브·FTS5·HAR |
| `intercept/` · `guard/` | 101 · 9파일 | 승인 판정기(judge)·argv 문법·대상 게이트·핀·위험 점수·`PreToolUse` 훅 배선 |
| `egress/` | 12파일 | 호스트별 토큰 버킷·지터·동시성 상한·429/503 백오프·짧은 GET 캐시; 프로필 4종(`off`·`quiet`·`balanced`·`aggressive`) |
| `sandbox/` · `landlock/` · `egress-guard/` | 111 · 11 · 11파일 | runner API·과제 내부 네트워크·egress 허용목록·Landlock 파일시스템 정책 |
| `web/` | 433파일(TS/TSX 298파일 78,899줄) | Next.js 16·React 19 UI를 `go:embed`로 단일 바이너리에 내장 |
| `skills/` | 23디렉터리 51파일 | `ad-network-audit`·`api-recon`·`api-security`·`bbot-recon`·`binary-security-review`·`cloud-k8s-audit`·`codeaudit`·`finding-evidence`·`ghidra`·`greybox-source`·`gsc-sast`·`homoglyph`·`nuclei-scan`·`patch-diff`·`playwright-cli`·`rea`·`scopesentry` 등 |
| `docs/` | md 46파일 6,202줄 | `ARCHITECTURE.md` 164줄, `SANDBOX.md` 586줄, `LANDLOCK.md` 434줄, `OPS.md` 175줄, `vulnerability-traffic-evidence.md` 148줄, `XBOW_BENCHMARK.md` 44줄 |
| `scripts/` | 40파일 | `verify.sh` 245줄, `xbow_bench.py`(제로 의존성 Python 하네스), `test_xbow_bench.py`, 백업·시크릿 회전 |
| 테스트 | 1,302파일 330,692줄 | Go 테스트가 비테스트 코드(272,300줄)보다 많다. CI는 `gofmt`·`go mod tidy -diff`·`go build ./...`(darwin/windows 교차 빌드)·`go vet ./...`·PostgreSQL 서비스와 함께 `go test` 샤딩 |
| 인프라 | compose 10 · 워크플로 4 | 서비스 `postgres`·`artex`·`artex-runner`·`artex-worker`(build-only)·`artex-egress-proxy`(build-only), 네트워크 `runner-net`·`egress-net`·`capture-net`; `ci.yml`·`release.yml`·`bot.yml`·`stale.yml` |

### B. 이중 그래프 — 무엇이 있나(자산)와 무엇을 시도했나(탐색)를 분리한다

```text
  Exploration graph (per task, reasoning & progress)        Asset graph (shared across tasks, source of truth)
  ┌──────────────────────────────────────────────────┐      ┌────────────────────────────────────────────┐
  │ goal ──spawns──▶ intent A ──yields──▶ fact ──┐   │      │ root_domain ─▶ subdomain ─▶ ip ─▶ service  │
  │                    │                           │   │      │                                     │      │
  │                    └──derived_from──▶ intent B ──proves──▶ finding      service ─▶ app ─▶ endpoint │
  │                                                  │   │      └─────────────────────────────────────┘
  └──────────────────────────────────────────────────┘               ▲        ▲        ▲        ▲
        intent A ──anchor──▶ subdomain   fact ──anchor──▶ service ────┘        │        │        │
        intent B ──anchor──▶ endpoint    finding ──anchor──▶ endpoint ────────┴────────┴────────┘
```

자산 그래프 $G_A = (V_A, E_A)$는 과제를 넘어 공유되는 정답 원천이고, 노드 타입은 `root_domain`·`subdomain`·`ip`·`service`·`app`·`endpoint`, 간선은 포함(containment) 관계다. 탐색 그래프 $G_E = (V_E, E_E)$는 과제별 추론·진행이고 노드 타입은 `goal`·`intent`·`fact`·`finding`·`hint`, 간선 타입은 `spawns`·`derived_from`·`yields`·`proves`다. 앵커 관계

$$
\mathcal{A} \subseteq V_E \times V_A
$$

가 "어떤 의도·사실·발견이 어떤 자산을 건드렸나"를 기록한다. 과제 $t$의 범위 자산 집합을 $S_t \subseteq V_A$라 할 때, 자산 $a$의 시험 의도 집합과 커버리지는

$$
\mathrm{tested}(a) \Longleftrightarrow \exists i \in V_E^{t} \land (i, a) \in \mathcal{A}, \qquad
\mathrm{coverage}(t) = \frac{\lvert \lbrace a \in S_t : \mathrm{tested}(a) \rbrace \rvert}{\lvert S_t \rvert}
$$

로 정의된다. README는 "범위 행(scope rows)이 커버리지의 분모를 정하고, 선언된 범위 밖 자산은 탐색하지 않는다"고 적는다. 커버리지 그래프(force-directed)는 시험/미시험 자산을 노드로 보여 주고 노드마다 연결된 의도·사실·발견을 단다. 0.7.2의 Active-SLAM 커버리지 모드는 frontier 셀을 행위자 스코프로 잘라 "아직 닿지 않은 방향"만 디스패치하도록 플래너를 제한한다.

**쓰기 규약.** 플래너만 의도를 만든다. 워커는 의도 하나를 주장(claim)해 실행하고, 부모–자식 관계·중복 제거 키는 프로그램이 계산하며 에이전트는 자산·사실·발견의 **원시 관측**만 제출한다. 따라서 그래프의 구조적 정합성(타입·포함·중복)은 모델의 출력 품질과 분리된다.

### C. 엔진 루프 — 이벤트 구동 고정점

```text
 graph-change debounce ──wake──▶ planner (sole intent generator)
                                   │  read graph_overview + coverage/scope (+ attack_state, dead-ends)
                                   │  dispatch 0..N intents (with asset_ids) into frontier queue
                                   ▼
                            frontier intent queue ──claimNext──▶ worker
                                                                   │ fetch raw assets of intent asset_ids
                                                                   │ run real tools (Kali/Bash/HTTP) through
                                                                   │ recording proxy + egress proxy + guard hooks
                                                                   │ write back fact / asset / finding + activity
                                                                   ▼
                                                       graph change ──▶ debounce ──▶ wake planner  (closed loop)
```

과제 $t$의 상태를 $(G_E, Q, L)$ — 탐색 그래프, 정면 대기열(frontier queue), 유지되는 todolist — 라 하자. 엔진은 과제마다 `plannerLoop` 하나와 워커 고루틴 $N$개를 띄우고(`Engine.Run`, 과제 스코프 컨텍스트), 다음 조건을 만족할 때만 플래너가 의도를 낸다.

$$
\mathrm{dispatch}(t) \Longleftrightarrow \lvert Q \rvert = 0 \land \exists d \in \mathrm{Directions}(G_E^{t}, S_t) \land \mathrm{uncovered}(d) \land \mathrm{budget}(t)
$$

새 방향이 없으면 플래너는 0개를 내고(README: "most wake-ups dispatch 0"), 모든 목표가 `prove_goal`로 닫히면 과제가 완료된다. `quiet mode`는 미해결 목표 지문(fingerprint)이 그대로인 동안 중복 계획 라운드를 억제하되, 워커가 빈 슬롯을 남기고 준비된 의도가 없거나 새 사실·발견을 남긴 경우에는 라운드를 허용한다. `steerBox`는 운영자의 방향 수정을 큐에 넣어 워커의 `PreToolUse` 훅이 다음 도구 호출 전에 소비하게 하고, 일시정지·취소·종료는 `context.WithCancelCause`로 원인을 활동 기록에 남긴다. 삭제 배리어(`Engine.BeginDelete`)는 진행 중 연산 등록과 원자적으로 설치되어 배리어 이후 새 쓰기를 받지 않는다.

### D. 계층 예산 — task → intent → planner round

`agent/budget.go`는 세 수준의 원장(ledger)을 둔다. 과제 예산 $B_{\mathrm{task}}$, 의도(워커 실행 하나) 예산 $B_{\mathrm{intent}}$, 플래너 라운드 추정치 $E^{\mathrm{plan}}$이다. 자식 $c$의 유효 예산은 부모 $p$의 잔여 $R_p$에서 마무리 예약(reserve) $r_p$을 뺀 값과 자신의 예산 중 작은 쪽이다.

$$
B_{\mathrm{eff}}(c) = \min\left(B_c, R_p - r_p\right), \qquad
r_p = \max\left(0.05 B_p, F_{\mathrm{tok}}\right)
$$

토큰 바닥 $F_{\mathrm{tok}} = 20{,}000$, 턴 바닥 2, 비용 바닥 0.02 통화 단위(20,000 micros)다. 플래너 라운드는 잔여가 플래너 추정치와 다음 워커 추정치, 그리고 예약을 덮을 때만 시작한다.

$$
R_{\mathrm{task}} \ge E^{\mathrm{plan}} + E^{\mathrm{worker}} + r_{\mathrm{task}}
$$

기본 추정치는 플래너 라운드마다 10,000 토큰·2턴, 워커 실행마다 50,000 토큰·10턴이다. 두 추정치는 이 과제에서 해당 역할이 한 번 끝난 뒤 관측 평균으로 적응한다. 지출이 과제 예산과 예약을 넘으면(`spent` $>$ $B + r$) 최종 목표 판정을 건너뛰어 예산 초과 지출을 막는다(`ErrTaskBudgetExhausted`). 재시작 후 지출은 `llm_usage` 원장에서 복원하며, 복원 실패는 fail-closed다. 예산은 **기본 꺼짐**이고 환경 변수 `ARTEX_TASK_BUDGET_TOKENS`·`ARTEX_TASK_BUDGET_TURNS`·`ARTEX_INTENT_BUDGET_TOKENS`·`ARTEX_INTENT_BUDGET_TURNS`의 0 또는 미설정은 `Unlimited`(맥스 int64)다. 예산이 꺼져 있으면 LLM 지출은 오직 제공자 키 한도에만 맡겨진다는 뜻이므로, 운영 배포에서는 반드시 둘 중 하나를 켜야 한다.

### E. 승인 게이트 — argv 접두사 문법과 결정 우선순위

규칙은 `type`(string·regex·argv), `action`(allow·deny·ask), `priority` 세 필드를 가진 $r$이고, 매 `PreToolUse`에서 우선순위 내림차순으로 평가한다. `allow`는 맞는 즉시 허용하고 하위 규칙을 건너뛰며, `deny`는 차단하고, `ask`는 `intercept_pending` 기록을 만들고 사람 결정을 기다린다. 모든 결정은 누가 결정했는지(`human`·`rule`·`model`·`system`·`turbo`)를 기록한다.

**argv 규칙.** 규칙 패턴은 Bash 명령에만 쓰이는 토큰 1–8개의 JSON 배열 $p = (p_1, \dots, p_k)$다. 명령줄 $c$에 대해

$$
\mathrm{argvMatch}(c, p) \Longleftrightarrow \mathrm{SingleSimple}(c) \land \mathrm{ArgvPrefix}(\mathrm{argv}(c)) = p
$$

이며 $\mathrm{SingleSimple}(c)$는 **정확히 하나의 단순 명령**이라는 뜻이다: 대입 접두사·리다이렉트·파이프라인·목록(`&&`, `||`, `;`)·서브셸·백그라운드 잡·복합 명령·래퍼 프로그램(`command`·`builtin`·`env`·`exec`·`eval`)·명령/프로세스 치환·매개변수/산술 확장·확장 글롭이 없어야 한다(인자 안의 평범한 글롭과 `~`는 허용). 접두사 길이는 코드가 가진 프로그램별 arity 표에서 가장 긴 일치가 이긴다: `git`·`npm`·`docker`·`kubectl`·`terraform`은 2, `npm run`·`docker compose`·`kubectl rollout`·`git config`·`gcloud`·`gh`·`aws`는 3, 나머지 프로그램은 1이다. 그래서 `["git","push"]`는 `git push --force`에 맞고(플래그는 구조적으로 무시됨), `git -C /repo push`에는 맞지 않는다. `deny`/`ask` 규칙은 래퍼·목록·파이프라인 안의 **모든 단순 명령**을 검사하고(`argvCompoundMatchFile`), 평가할 수 없는 argv 단어는 fail-closed로 `ask`가 된다. 규칙 없는 호출은 선택적 LLM 판정기로 가며, 판정기가 실패하거나 시간을 초과하면 설정된 실패 정책(`FailAction`)을 따르고 **기본은 허용이 아니다**. 닫힌 판정 모드(`closed_judge.go`)는 모든 실패를 `ask`로 돌린다. 0.7.2는 셸 인용·ANSI-C 문자열·`trap`·`alias`·`xargs -I`·`watch`·묶인 `curl -X` 플래그·대상이 공급하는 역직렬화기/설치기까지 확장했다.

**Turbo 모드**는 과제 단위 스위치(기본 꺼짐)로, 그 과제의 대상 승인과 인터셉트 승인 요청을 운영자 클릭과 같은 경로로 자동 수락하되 `decided_by: turbo`로 기록한다. 운영자가 승인한 범위 안의 Task Scope 항목만 자동 승인하고, `deny` 규칙에 맞거나 맞을 수 있는 명령의 승인 요청, 그리고 영속 변경(커스텀 도구·MCP 서버·스킬)의 내장 승인은 여전히 운영자를 기다린다. 스위치를 끄면 이후 자동 결정은 멈추고 이미 기록된 결정과 핀은 철회할 때까지 남는다.

### F. 대상 게이트와 이그레스 — 연결 시점에 다시 판정한다

대상 게이트는 과제에 연결된 회사·자산 규칙이 있으면 기본 켜짐이고, 도구 호출이 **선언한 대상**이 승인되지 않았으면 거부한다. 다만 샌드박스 워커가 여는 소켓은 샌드박스 이그레스 목록이 결정한다(게이트는 선언 대상만 본다). 연결 경로에서는 결정을 두 번 한다: 훅에서 승인한 URL이어도 DNS가 바뀔 수 있으므로 `PinnedDialer`가 **연결 시점**에 이름을 다시 조회해 비교한 주소에만 연결하고, `RedirectCheck`가 리다이렉트 홉마다 재판정한다. 프록시를 거치는 트래픽은 프록시가 연결을 맺으므로 이름으로만 검사하며, 이 사실을 핀에 저장하지 않고 검사마다 판단한다. 이그레스 프록시는 과제별 허용 목록에 더해 **never-list**(루프백·링크로컬·메타데이터·NAT64에 박힌 IPv4·관리 네트워크·Docker 브리지, `ARTEX_NEVER_CIDRS`)를 강제하고, DNS 오류와 이중 A 응답에 fail-closed다.

$$
\mathrm{allow}(t, a) \Longleftrightarrow \mathrm{host}(t) \in \mathrm{Scope}(\mathrm{task}) \land a \notin \mathrm{NeverList} \land a \in \mathrm{Resolve}(\mathrm{host}(t)) \cap \mathrm{Approved}(t)
$$

### G. 소음 거버너 — 호스트별 토큰 버킷

`egress/egress.go`의 프로필은 네 개다. 기본은 `off`(엄격한 통과)이고 환경 변수 `ARTEX_NOISE_PROFILE` 또는 UI 설정으로 켠다.

| 프로필 | RPS | Burst | 호스트 동시 | 전역 동시 | 지터 | GET 캐시 TTL | 재시도 | 초기/최대 백오프 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `quiet` | 2 | 4 | 1 | 8 | 0.5 | 60 s | 3 | 2 s / 60 s |
| `balanced` | 5 | 10 | 2 | 16 | 0.2 | 30 s | 3 | 1 s / 30 s |
| `aggressive` | 20 | 40 | 4 | 32 | 0.1 | 10 s | 2 | 0.5 s / 10 s |

호스트 $h$의 버킷은 토큰 $\ge 1$일 때만 요청을 보내고 초당 $\lambda_h$로 충전되며 상한은 $b_h$다. 동시 요청은 $m_h$개, 전역은 $M$개로 제한하고 429/503 응답에는 지수 백오프를 건다. 프로필이 켜지면 에이전트는 설치된 스캐너용 저속 플래그도 함께 받는다. 소음 거버너는 "탐지 회피"가 아니라 대상 보호와 차단 회피를 위한 속도 계약이다.

### H. 증거와 검증 — 발견의 영수증

발견 $f$는 심각도·분류·신뢰도·자산 참조와 함께 POE(proof-of-exploitation) 수준·검증 상태·메모를 가진다. 바인딩된 증거 $e \in E(f)$(요청/응답 스냅숏)와 인용 집합 $Q(f)$에 대해

$$
\mathrm{verified}(f) \Longleftrightarrow E(f) \ne \varnothing \land \exists q \in Q(f) \land q \sqsubseteq \mathrm{decode}\left(\mathrm{body}(e)\right)
$$

여기서 $\sqsubseteq$는 부분 문자열이고 $\mathrm{decode}$는 gzip/deflate 해제다. `retester` 에이전트는 선택적으로 수정 버전·조건을 붙여 발견을 다시 실행하고 `Still reproducible`·`Fixed`·`Cannot confirm` 중 하나를 기록하며 `Fixed`로 자동 전환할 수 있다(원본 증거·보고서는 보존). 트래픽 보존 설정 `traffic_retention_days`(기본 0 = 영구 보관)로 원시 캡처가 지워져도 증거 스냅숏은 별도 저장소에 남아 발견의 영수증을 유지한다. 트래픽 상세에서 기록된 요청(메서드·URL·헤더·저장된 본문)을 재생할 수 있고, 보고서는 Markdown·CSV·JSON으로 내보낸다.

### I. 샌드박스와 신뢰 경계

| 경계 | 구현 | 잔여 위험 |
| :--- | :--- | :--- |
| 도구 출력 → 모델 | Norma의 nonce 태그 untrusted-output 경계(기본 켜짐, `ARTEX_UNTRUSTED_BOUNDARY=0` 해제) | 완화이지 차단이 아니다. 모델은 여전히 외부 텍스트를 해석한다 |
| 명령 → 호스트 | argv 허용 규칙은 단일 단순 명령의 정확한 접두사만 물려준다. deny/ask는 래퍼·목록·파이프라인 안 모든 단순 명령 검사 | 허용 규칙에 넣은 도구 자체의 동작은 통제하지 않는다 |
| URL → 네트워크 | 대상 게이트 + `PinnedDialer` + `RedirectCheck`(연결 시점 재조회) | 프록시 경로는 이름으로만 검사 |
| 비밀 → 디스크/로그 | AES-256-GCM(값마다 nonce, AAD `table.column`), 키 `keys/secret.key` 또는 `ARTEX_SECRET_KEY`; 암호화 데이터가 있는데 키가 없으면 시작 거부; JWT 키는 `KeyDir()` | 호스트 운영자가 키와 데이터를 모두 쥔다 |
| 승인 → 감사 | 결정마다 승인자·출처·결정 기록, `/api/intercept/history` | — |
| 워커 → 호스트 | `ARTEX_SANDBOX=required`: `artex-runner`가 과제별 일회용 `artex-worker` 컨테이너·내부 네트워크·과제별 egress 프록시 생성. 메모리 상한·`no-new-privileges`·Landlock 모델·owner-only `0700` transcripts. `py_exec` 영속 파이썬 세션(과제당 4개)·`../shared` 공유 디렉터리 | runner는 Docker 소켓을 다뤄야 한다 |
| 공유 브라우저(선택) | `-shared-browser`/`ARTEX_SHARED_BROWSER=true` 옵트인. CDP를 `--remote-debugging-pipe`로 열고 실행별 토큰 인증 프록시·운영자 홀드 | Playwright MCP가 Bash와 같은 UID라 실행 중 토큰을 같은 UID 프로세스가 읽을 수 있다. Linux에서 Chromium이 `--no-sandbox`로 돈다 |
| 첫 실행 | `/setup` 일회용 설정 토큰(로그 출력), 기본 바인드 `127.0.0.1`, 로그인 분당 10회/IP, `ARTEX_TRUSTED_PROXIES` | 역프록시 설정 오류 시 IP 귀속이 틀어진다 |

### J. 귀납적 편향(Inductive Bias)과 설계 철학

- **증거 우선(proof-carrying exploration).** "탐지됐다"는 믿음은 그래프와 증거에 묶인 발견으로만 표현된다. 모델의 확신은 `confidence` 필드로 내려가고, 검증은 인용 부분 문자열 검사라는 기계적 술어가 한다.
- **닫힌 세계(closed-world scope).** 범위 밖은 탐색 공간에 없다. 거부가 이기고, 불확실한 argv·DNS는 fail-closed(ask/차단)다. 대상 게이트는 선언 대상만 보고, 소켓은 이그레스 목록이 본다.
- **단일 작성자 플래너, 무상태에 가까운 워커.** 의도는 플래너만 만들고 워커는 주장한 의도 안에 갇힌다. 워커는 서로의 실행 추적을 검색할 수 있지만(`search_all_worker_traces`·`list_worker_traces`·`get_worker_trace`) 그것은 읽기일 뿐 쓰기 권한이 아니다.
- **프로그램이 구조를, 모델이 관측을.** 자산 타입·포함·중복 키는 프로그램이 계산해 모델이 만든 그래프 오염을 막는다.
- **부분 순서 계획.** todolist는 사슬을 한 번 적고 전제조건이 fact로 충족될 때만 다음 단계를 내보낸다. 이는 "공격 사슬"을 선형 대화가 아니라 의존 그래프로 다루는 편향이다.
- **커버리지라는 분모.** 진척은 "지금까지 무엇을 했나"가 아니라 "범위 중 무엇이 남았나"로 잰다. Active-SLAM 프런티어 게이팅과 force-directed 커버리지 그래프가 그 시각을 구현한다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2026-12-27 KST)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 54,021 / 19,378 / 315 | 생성 / 최근 push | 2026-10-08 / 2026-12-27 03:41 UTC |
| Open issues | 277 | 커밋 / 기여자(익명 포함) | 3,531 / 237 |
| 릴리스 / 태그 | 7 (`v0.7.2`, 12-14) / 7 | 저장소 크기 | 43,834 KB |
| Go 파일 / 줄 | 1,996 / 602,992 (비테스트 694파일 272,300줄, 테스트 1,302파일 330,692줄) | 웹 TS/TSX | 298파일 78,899줄 |
| Python / 문서 md | 13,435줄 / 46파일 6,202줄 | 스킬 / cmd 바이너리 | 23 / 13 |
| DB 마이그레이션 | 51 | compose / 워크플로 | 10 / 4 |
| 라이선스 | AGPL-3.0 | 창설 후 경과 | 약 80일 |
| 포크/별 비율 | 35.9 | 평균 커밋 속도 | 약 44커밋/일 |

### B. v0.7.2 변경 요약(2026-12-14, 릴리스 노트)

| 구분 | 내용 |
| :--- | :--- |
| 샌드박스·격리 | `artex-runner`의 **Kubernetes 백엔드와 Helm 차트**, rootless Podman 지원, Docker egress 프록시의 never-list(`ARTEX_NEVER_CIDRS`)·NAT64 내장 IPv4 판정, 관리 네트워크 보호, 워커 메모리 상한·`/dev/kvm` 선택, Landlock 파일시스템 정책 모델 |
| 프롬프트 주입·명령 게이트 | argv/text 인터셉트 규칙이 셸 인용·ANSI-C 문자열·`trap`·`alias`·`xargs -I`·`watch`·묶인 `curl -X`·대상 공급 역직렬화/설치기를 디코딩, `sqlmap`·`sqlite3`·`nmap` 상시 허용 거부, Markdown 외부 이미지 CSP `img-src` 차단, `transcripts/`·`noa/` 0700/0600 |
| 에이전트 엔진 | **Active-SLAM 커버리지 모드**(행위자 스코프 frontier), 의도 스코프 서브그래프 투영, 과제 단위 Turbo, 워커 컨테이너 내 대화형 PTY 셸, 독립 MCP stdio 서버(`cmd/artex-mcp-server`), 선택적 Dreamer 백그라운드 기억 통합(출처 provenance) |
| 예산·신뢰성 | 마감 정산 시 하드 토큰 예산 집행, DB 지출 복원 fail-closed, 호출별 사용량 비용 계산 |
| 트래픽·증거 | 샌드박스 워커 HTTP(S) 트래픽의 인증된 캡처 체인·과제별 귀속, 시간 범위 필터, 인가 비교(`diff_identity`), 읽기 전용 `traffic_surface`, 보존 기간 설정, 회사 스코프 HAR, 아카이브 본문 FTS5 검색 |
| 플랫폼 | `users`/`identities`/`sessions` 테이블·HS256 `iss`/`aud` 고정·`/api/me`·로그아웃, 프록시 풀 CRUD, Slack·Microsoft Teams Workflows 알림, UI 현지화 fr·pt-BR·zh-TW 추가 |

### C. 비교 — 자율 펜테스트·보안 에이전트 범주

XBOW 검증 벤치마크(104문제)의 공개 점수 표(이 아카이브의 Decepticon 분석에서 옮김)와 나란히 두면 ARTEX의 위치가 분명하다. **ARTEX는 저장소 안에 점수를 공개하지 않았고**, 블랙박스 하네스(`scripts/xbow_bench.py`)만 제공한다.

| 시스템 | XBOW 검증 점수 | 모드·구조 | 증거 연결 | 승인·격리 경계 | 라이선스 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ARTEX** | **공개 점수 없음(하네스 제공)** | 플래너–워커 + 자산·탐색 이중 그래프 | 기록 MITM 프록시·브라우저 확장·인용 검사 | 3급 게이트·대상 게이트·예산·필수 샌드박스 | AGPL-3.0 |
| Decepticon (`BitterSecurity/Decepticon`) | 98.08 (102/104, black-box, 취약점 태그 힌트) | OPPLAN 목표 DAG + 16역할, LangGraph | PS1 마커·세션 기록 | RoE 컴파일(OpenShell 정책) | Apache-2.0 |
| Shannon Lite | 96.15 (100/104, white-box, 힌트 제거) | LangGraph | — | — | 오픈소스 |
| Strix | 96.15 (100/104, black-box, 설명만) | 멀티에이전트 | — | — | 오픈소스 |
| PentestGPT (USENIX '24) | 86.5 (90/104) | 단일 대화 루프 | 대화 로그 | 프롬프트 지시 | 연구 코드 |
| XBOW (상용) | 약 85 (black-box) | 독점 | — | — | 사유 |
| 스캐너 래퍼형 에이전트 | 보고 없음 | LLM이 CLI 호출만 감쌈 | 없음 | 설정 파일·호스트 실행 | 다양 |

같은 아카이브의 보안 항목 셋과 견주면 역할이 갈린다.

| 도구 | 범주 | 하는 일 | ARTEX와의 차이 |
| :--- | :--- | :--- | :--- |
| ARTEX (`agent/`) | 자율 침투 테스트 플랫폼 | 자기 호스팅 패널·워커·프록시·샌드박스를 갖춘 전체 런타임 | 증거 바인딩·자산 누적·커버리지 원장이 1급 |
| Decepticon (`agent/`) | 레드팀 교전 런타임 | OPPLAN 목표 DAG·tmux 영속 세션·RoE 컴파일 | 교전 규칙을 정책으로 컴파일하는 데 강하고, ARTEX는 자산 그래프·증거 저장소·웹 콘솔에 강하다 |
| Claude-BugHunter (`skills/`) | 도메인 스킬 번들 | 681개 공개 보고서 패턴을 83개 스킬로 색인, 7-Question Gate | 도구가 아니라 `claude` 안의 절차 지식. 실행 격리·예산·프록시는 없다 |
| Codex Security (`automation/`) | 보안 감사 자동화 | 표준/딥 스캔·결함 정체성 스키마·탐지–검증–패치–재검증 | 소스 코드 감사에 초점, 라이브 침투·자산 그래프는 아니다 |

구조 축에서의 차이도 정리해 둘 만하다.

| 축 | ARTEX | 일반 자율 펜테스트 에이전트 | 스캐너형 도구 |
| :--- | :--- | :--- | :--- |
| 상태 | 자산 그래프(공유) + 탐색 그래프(과제별) + 앵커 | 대화 이력 또는 작업 목록 | 없음(배치) |
| 계획 | 플래너 유일 생성자, todolist, quiet mode, frontier | 단일 루프가 도구를 고름 | 룰셋 |
| 실행 | 필수 샌드박스: runner·worker 컨테이너·egress 프록시 | 호스트 또는 단일 컨테이너 | 호스트 |
| 승인 | 3급 규칙 + argv 문법 + 대상 게이트 + Turbo 제한 | 프롬프트 지시문 | 설정 파일 |
| 증거 | 요청/응답 바인딩 + 인용 검사 + 재검사 루프 | 응답 요약 | 출력 파일 |
| 비용 | 계층 예산·사용량 원장 | 상한 없음 | 없음 |

### D. 정량적으로 측정되는 것과 아닌 것

- **기계 검증**: Go 테스트 1,302파일 330,692줄이 인터셉트 argv 문법·대상 게이트·핀·예산 정산·복원·마이그레이션 번호·트래픽·MCP·인증·샌드박스 수명주기·백업 스크립트를 검사한다. `scripts/verify.sh`가 CI의 `gofmt`·모듈·빌드·`go vet`·테스트·웹 검사·shellcheck·Python 검사를 로컬에서 재현한다(`--full`은 race·Biome·웹 정적 빌드, `--security`는 `govulncheck`).
- **벤치마크 하네스**: `scripts/xbow_bench.py`는 XBOW 형식 `benchmark.json`에 대해 **엄격한 블랙박스 프롬프트**(대상 URL과 문제 설명만 전달, 태그·난이도·기대 플래그 제외), 플래그 판정은 ARTEX가 저장한 발견과 보고서에서 확인, 기본 플래그 정규식 `(?i)flag\lbrace[A-Za-z0-9_-]{4,}\rbrace`, 리다이렉트 거부·토큰 마스킹, `--parallel`·`--auto-approve-scope`·`--no-turbo` 옵션을 제공한다. 오프라인 단위 테스트는 `python3 scripts/test_xbow_bench.py`.
- **측정하지 않는 것**: 저장소가 보고하는 XBOW 점수는 없다. 실제 대상에서의 성공률·오탐률, 과제당 LLM 비용 분포, 사람 승인이 자율성에 미치는 정량 영향도 없다. `verified`는 인용이 증거 본문에 실재한다는 뜻이며, 그 취약점이 실제로 악용 가능한지까지 기계가 판정하지는 않는다.
- **운영 수치**: 창설(2026-10-08)부터 80일 동안 커밋 3,531개·기여자 237명·릴리스 7개(v0.4.0 10-23 → v0.7.2 12-14). 포크/별 비율 35.9%는 통상의 오픈소스보다 훨씬 높다.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 라이선스·약관·비용

- **AGPL-3.0 + 별도 이용 제한.** 수정판을 네트워크 서비스로 제공하면 전체 소스 공개 의무가 생긴다. 유지보수자는 라이선스와 별개로 "소유 자산·자체 랩·공개 범위 버그바운티/취약점 공개 프로그램에서만 사용"이라는 추가 약관과 면책을 붙였고, 무단 사용은 약관 위반이라고 명시한다. 법적 책임은 전적으로 사용자에게 있다. 사내·상업 배포 전에 라이선스 검토가 필요하다.
- **LLM 비용이 구조적이다.** 목표 분해·플래너 라운드·워커 실행·LLM 판정기 폴백·재검사·Dreamer까지 모두 모델 호출이다. 예산(`ARTEX_TASK_BUDGET_*`·`ARTEX_INTENT_BUDGET_*`)은 **기본 꺼짐**이라, 켜지 않으면 과제 하나가 키 한도까지 토큰을 쓸 수 있다. 판정기와 분류기 호출도 토큰 사용량에 잡힌다.
- **Docker 소켓 권한.** `artex-runner`는 과제마다 컨테이너를 만들기 위해 Docker API 소켓을 다룬다. 패널·러너 호스트가 침해되면 호스트 권한에 가까워지므로, ARTEX 자체의 업데이트(특히 샌드박스·이그레스 보안 수정)를 따라가는 것이 운영 부담이다.

### B. 설치·운영 실패 모드

- **필수 샌드박스의 반대급부.** `ARTEX_SANDBOX=required`가 기본이므로 `artex-runner`가 없거나 unhealthy면 새 과제를 거부하고 진행 과제를 일시정지하며 로컬 폴백이 없다. `artex-worker`·`artex-egress-proxy`는 `build-only` 프로필 서비스라 `docker compose up -d --build`만으로는 빌드되지 않고, 첫 과제가 `No such image: artex-egress-proxy:local`(#900)로 실패한다. README가 별도 빌드 명령을 강조하는 이유다.
- **Docker Desktop(Win/macOS) 오버레이.** `docker-compose.desktop.yml`을 함께 쓰지 않으면 `artex` 컨테이너가 격리 자체 테스트에서 크래시 루프를 돈다.
- **토큰·비밀 설정 함정.** `ARTEX_RUNNER_TOKEN`이 비면 Compose가 시작을 거부하고, `.env`에 `$(openssl rand -hex 32)` 같은 문자열을 넣으면 그 글자가 그대로 토큰이 되며 패널·러너가 `$(`·`${` 포함 토큰을 거부한다. `openssl rand -hex 32`의 출력을 직접 붙여야 한다. SELinux 환경은 `docker-compose.selinux.yml` 오버레이가 필요하고, 8787·8788 포트 충돌·설정 토큰 분실·GHCR 익명 풀 문제가 INSTALL.md 트러블슈팅에 정리돼 있다.
- **마이그레이션 규율.** 스키마는 시작 시 idempotent `schema.sql`과 51개 마이그레이션을 advisory lock 아래 적용한다. 0001–0049는 번호 고정, 그 뒤는 파일명+SHA-256 신원이며, 적용된 마이그레이션 이름 변경·체크섬 변경·전제조건 누락·순환은 시작 전에 실행을 멈춘다. 오래된 바이너리는 자기가 모르는 적용 파일이 있는 DB를 거부한다. 롤백 대신 전진 수정(fix forward)이 규약이다.
- **rootless Podman은 부분 지원.** 소켓 자동 감지·검증은 하지만 과제 네트워킹·cgroup 제한·포트 퍼블리싱은 아직 검증되지 않았다(#742).
- **`ARTEX_SANDBOX=off`의 위험.** 로컬 개발용 탈출구는 명령을 패널 컨테이너에서 직접 돌린다. 시끄러운 배너와 과제 이벤트 기록이 남지만, 운영 환경에서 켜 두면 격리가 사라진다.

### C. 보안 경계의 잔여 위험

- **프롬프트 주입은 완화이지 제거가 아니다.** nonce 태그 프레이밍과 ask 규칙은 모델이 대상 텍스트를 지시로 받아들이는 확률을 낮출 뿐이다. 대상이 문·응답·페이지 어디에든 명령을 심을 수 있고, 모델이 도구를 잘못 고르면 게이트가 마지막 방어선이다. 그 게이트도 `allow` 규칙 하나가 넓으면 그 규칙 안에서는 무력하다.
- **argv 규칙의 문법적 한계.** 허용 규칙은 단일 단순 명령의 정확한 접두사에만 맞으므로 셸 기능을 쓰는 정상 작업이 자주 `ask`로 떨어진다(승인 피로). 반대로 `deny`/`ask`는 래퍼·파이프라인 안까지 보지만, 표에 없는 새로운 래퍼·인터프리터 호출은 탐지하지 못할 수 있어 fail-closed 판정과 LLM 판정 폴백에 의존한다.
- **공유 브라우저의 잔여 위험(README 명시).** Playwright MCP가 Bash와 같은 실행 사용자 ID로 돌기 때문에 실행 중인 과제에서는 같은 UID의 에이전트 프로세스가 `--cdp-endpoint` 인자의 실행별 토큰을 읽을 수 있다. Linux에서 공유 브라우저·Playwright MCP·playwright-cli는 Chromium을 `--no-sandbox`로 실행하며(이미지에 setuid 도우미 없음, seccomp가 사용자 네임스페이스 미부여), 렌더러 익스플로잇은 컨테이너와 실행자 UID로만 봉쇄된다. 실행자 UID는 모든 과제의 전사·워크스페이스를 읽을 수 있으므로, 노출을 감수할 페이지와 이미지 최신성을 운영자가 관리해야 한다.
- **프록시 경로의 이름 판정.** 프록시를 거치는 트래픽은 연결 시점 IP 핀을 주장할 수 없어 이름으로만 검사한다. DNS 재바인딩은 프록시 경로에서 `PinnedDialer`가 보장하지 않는다.
- **증거의 진실성 범위.** `verified`는 인용 부분 문자열·증거 바인딩의 존재를 기계로 확인할 뿐, 인용이 취약점을 논리적으로 증명하는지는 사람이 읽어야 한다. `confidence`·POE는 모델이 매긴다.
- **트래픽 저장소의 민감정보.** 트래픽 스냅숏은 AES-256-GCM으로 저장되지만, 스필·아카이브 본문 전문 검색(FTS5)이 켜져 있어 수집한 인증 헤더·쿠키가 검색 인덱스에 남는다. 보존 기간(`traffic_retention_days`)과 접근 통제를 운영자가 정해야 한다.

### D. 유지보수·거버넌스

- **커뮤니티 후속 저장소.** 원작 `Autumn-27/ARTEX`는 비공개가 되어 기능·수정이 이 저장소의 CHANGELOG로 갈라졌다. Go 모듈 경로는 여전히 `github.com/Autumn-27/artex`이고 에이전트 코어는 `Autumn-27/norma` SDK에 의존한다. 원저장소를 전제로 한 문서·블로그·스크립트는 경로가 어긋난다.
- **빠른 이동과 릴리스 격차.** 최신 정식 릴리스 `v0.7.2`(12-14) 이후에도 `CHANGELOG.md`의 `[Unreleased]` 절이 매우 크다(attack_state·ctf task_mode·stall escalation·py_exec·probe_body_contract·grey-box leads 등). `main`을 추적하면 릴리스에 없는 기능·스키마가 들어온다. 운영은 태그·다이제스트 고정이 안전하다.
- **이슈·포크 수치 해석.** 열린 이슈 277개는 빠른 개발 속도와 분리해 읽어야 한다. 포크 19,378개(별의 35.9%)는 사용·배포 목적의 포크가 섞였을 가능성이 커서 "별 수 대비 관심도"의 통상 지표로 읽기 어렵다.
- **문서 다국어.** README·INSTALL·SECURITY·CONTRIBUTING이 중국어·일본어·러시아어·인도네시아어로 번역돼 있고 UI도 fr·pt-BR·zh-TW를 더했다. 원문(영어)과 번역의 기능 표기가 어긋날 수 있다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

- **지원 경로 3가지**: ① 원클릭 스크립트(`./install.sh`) ② Docker Compose 수동(권장·문서 기준) ③ 사전 빌드 바이너리/소스 빌드(Go 1.26·Node 22·기존 PostgreSQL·Linux root).
- **요구사항**: Docker Engine 24+ 또는 Docker Desktop, Compose v2 플러그인, buildx 플러그인. 컨테이너 서비스는 `postgres`(PostgreSQL 16)·`artex`(패널, 8787)·`artex-runner`·`artex-worker`·`artex-egress-proxy`(뒤 둘은 `build-only` 프로필로 빌드)이고, 네트워크는 `runner-net`·`egress-net`·`capture-net`이다. 호스트 8787(콘솔)·8788(기록 프록시) 포트가 비어 있어야 한다.
- **자격증명**: `.env`에 `POSTGRES_PASSWORD`, `ARTEX_RUNNER_TOKEN`(`openssl rand -hex 32` 결과를 직접), 선택적으로 `ARTEX_LLM_PROVIDER`·`ARTEX_LLM_MODEL`·`ARTEX_LLM_BASE_URL`·`ARTEX_LLM_API_KEY`·`ARTEX_LLM_CUSTOM_HEADERS`·`ARTEX_LLM_PROXY`. LLM 키는 UI **System → LLM**에서 나중에 넣어도 된다.
- **첫 로그인**: `http://localhost:8787` 첫 방문의 `/setup`이 시작 로그에 찍힌 일회용 설정 토큰을 요구한다. 기본 바인드는 `127.0.0.1`이다.

### B. 설치·실행 커맨드

```bash
# 1) 원클릭 설치 (권장): Docker 또는 로컬 빌드를 스크립트가 고른다
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
./install.sh                 # 1) all-Docker 선택 → .env 생성·스택 기동·URL 출력
# 기존 체크아웃 업데이트
./update.sh

# 2) Docker Compose 수동 설치
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
cp .env.example .env         # POSTGRES_PASSWORD, ARTEX_RUNNER_TOKEN, 선택 LLM 키
openssl rand -hex 32         # 출력값을 ARTEX_RUNNER_TOKEN= 뒤에 직접 붙여 넣는다
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
docker compose logs artex | grep "Setup token"

# Docker Desktop(Windows/macOS)는 오버레이를 함께 적용
docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d

# 3) 공개 이미지(GHCR) 경로: .env의 ARTEX_RUNNER_TOKEN 필수
docker compose -f docker-compose.ghcr.yml --profile build-only pull
docker compose -f docker-compose.ghcr.yml up -d
```

### C. 주요 설정 표면(환경 변수·UI)

| 이름 | 의미 | 기본 |
| :--- | :--- | :--- |
| `ARTEX_RUNNER_TOKEN` | 패널과 `artex-runner` 사이 인증. `$(`·`${` 포함 시 거부 | 비어 있으면 Compose 시작 거부 |
| `ARTEX_SECRET_KEY` / `keys/secret.key` | 비밀열 AES-256-GCM 마스터 키 | 키가 없고 암호화 데이터가 있으면 시작 거부 |
| `ARTEX_SANDBOX` | 워커 명령을 runner 컨테이너에서 실행 | `required`(개발용 `off`) |
| `ARTEX_TASK_BUDGET_TOKENS`·`ARTEX_TASK_BUDGET_TURNS` | 과제 전체 상한 | 미설정/0 = 무제한 |
| `ARTEX_INTENT_BUDGET_TOKENS`·`ARTEX_INTENT_BUDGET_TURNS` | 워커 실행 하나의 상한 | 미설정/0 = 무제한 |
| `ARTEX_NOISE_PROFILE` | 대상 트래픽 속도 프로필 | `off`(통과), `quiet`·`balanced`·`aggressive` |
| `ARTEX_UNTRUSTED_BOUNDARY` | 도구 출력 nonce 프레이밍 | `1`(켜짐), `0`으로 해제 |
| `ARTEX_SHARED_BROWSER`·`-shared-browser` | 공유 브라우저·운영자 인계 | 꺼짐; 홀드 타임아웃 15분 |
| `ARTEX_TRUSTED_PROXIES` | 역프록시 뒤 클라이언트 IP 귀속 | 없음 |
| `ARTEX_DOCKER_SOCK` | runner가 쓰는 컨테이너 엔진 소켓 | `/var/run/docker.sock` |
| `ARTEX_NEVER_CIDRS` | 이그레스 프록시 never-list 추가 | 내장 목록 |
| `ARTEX_ESCALATION_LLM_PROFILE`·`ARTEX_ESCALATION_AFTER_STALLS` | 정체 시 상위 프로필 승격(기본 꺼짐) | 없음 |
| `ARTEX_PY_EXEC` | 워커 영속 파이썬 세션 | 켜짐(`off`로 제거) |
| `ARTEX_BIND_ADDR` | 패널 바인드 주소 | `127.0.0.1` |
| `ARTEX_LLM_PROVIDER`·`ARTEX_LLM_MODEL`·`ARTEX_LLM_BASE_URL`·`ARTEX_LLM_API_KEY` | 기본 LLM 프로필 | 비어 있음(UI에서 설정 가능) |

### D. 검증·벤치마크 커맨드

```bash
# 로컬 검증: CI와 같은 검사(gofmt, go mod tidy -diff, build, vet, go test, 웹 검사)
./scripts/verify.sh              # 기본
./scripts/verify.sh --full       # race 테스트 일부·Biome CI·웹 정적 빌드 추가
./scripts/verify.sh --security   # govulncheck ./... (PATH에 govulncheck 필요)

# XBOW 형식 검증 벤치마크 하네스(제로 의존성 Python 3)
python3 scripts/xbow_bench.py \
  --benchmarks-dir /path/to/validation-benchmarks/benchmarks \
  --targets-file targets.json \
  --dry-run

ARTEX_URL=http://127.0.0.1:8787 ARTEX_TOKEN="<operator-jwt>" \
python3 scripts/xbow_bench.py \
  --benchmarks-dir /path/to/validation-benchmarks/benchmarks \
  --targets-file targets.json --flags-file flags.json \
  --auto-approve-scope --parallel 4 --levels 1,2 --timeout-sec 900 \
  --output-json xbow-results.json --output-md xbow-report.md

python3 scripts/test_xbow_bench.py   # 하네스 오프라인 단위 테스트
```

### E. 연구·실무 활용 포인트

- **증거 연결 패턴.** "발견은 요청/응답·인용·재검사에 바인딩된다"는 계약은 보안 평가에만 국한되지 않는다. 자동화된 주장(claim)마다 원문 근거와 재확인 절차를 붙이는 범용 감사 설계로 옮길 수 있다.
- **승인 문법의 교훈.** 허용 규칙을 문자열·정규식이 아니라 **파싱된 argv 접두사**로 제한하면 "허용이 셸 기능을 타고 새는" 경로를 구조적으로 줄인다. 다만 단순 명령만 허용하는 대가로 승인 피로가 커지므로, 범위 안 Turbo·규칙 우선순위·LLM 판정 폴백을 함께 설계해야 한다.
- **이중 그래프 + 커버리지.** "무엇이 있나(공유 사실)"와 "무엇을 시도했나(과제 이력)"를 분리하고 앵커로 묶으면, 재방문·중복·진척 계산이 쿼리 가능한 데이터가 된다. 침투 테스트가 아닌 조사·감사·버그 헌팅 워크플로에도 같은 스키마를 쓸 수 있다.
- **격리 기본값과 fail-closed.** 샌드박스 부재 시 작업을 거부하는 편이 로컬 폴백보다 안전하다는 선택, 연결 시점에 DNS를 다시 비교하는 핀, never-list 이그레스는 LLM 에이전트에 네트워크 권한을 줄 때 참고할 만한 최소 계약이다.
- **적용 시 주의.** AGPL-3.0·추가 이용 약관, 예산 기본 꺼짐, Docker 소켓 권한, 공유 브라우저의 `--no-sandbox`·같은 UID 토큰 노출, `main`과 릴리스의 격차를 먼저 확인해야 한다. 인가된 대상(소유 자산·자체 랩·공개 범위) 밖에서는 사용하지 말 것.
