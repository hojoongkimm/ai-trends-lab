# 🔌 Cursor Plugins (cursor/plugins): A Plugin Manifest as a Distribution Contract — 160 Manifests over Five Component Surfaces, Three MCP Custody Modes, and a Generated Cross-Harness Projection

- **Repository**: [cursor/plugins](https://github.com/cursor/plugins)
- **Stars**: ⭐ 20,382 (forks 2,380, watchers 86, created 2026-01-23, last push 2026-11-29, 열린 이슈 727). 저장소 루트에는 `LICENSE`가 없고 플러그인마다 MIT `LICENSE`가 붙는다. 태그 0개, 릴리스 0개.
- **Category**: `Skills` / Plugin Specification & Official Marketplace Index
- **Marketplace / Plugin**: 마켓플레이스 식별자 `cursor-plugins`, 등재 플러그인 **160개**(루트 17 + `third_party/` 143). 범주는 `integrations` 128, `developer-tools` 16, `productivity` 11, `finance-and-legal` 4, `utilities` 1. Claude Code용 어댑터 마켓플레이스는 같은 저장소의 다른 파일에 2항목만 등재한다.
- **License / Runtime**: MIT(플러그인별, 생성 미러 포함 `LICENSE` 161개) / 본체는 Markdown과 JSON이다. 실행 코드는 훅 3개 플러그인의 셸 스크립트 8개와 TypeScript 1개, `orchestrate`의 Bun/TypeScript 57파일 13,924줄, 검증 스크립트 3개가 전부이고, CI는 Node 22 + `ajv` + `fast-check`로 스키마·생성 트리·스크립트 테스트를 돈다.
- **Key Themes**: 매니페스트 한 장을 배포 단위로 삼는 자족 폴더 규칙, `additionalProperties: false`로 닫힌 18키 스키마와 9가지 컴포넌트 조합, `minClientVersions`의 `never`를 흡수원으로 둔 클라이언트 가시성 술어, 공급자 호스팅·로컬 stdio·Cursor 보관(옵트인)의 세 가지 MCP 보관 모드, `api.cursor.com` 단일 호스트에 모인 16개 자격증명 위탁, 계획 JSON과 구조화 핸드오프만으로 결선된 병렬 클라우드 에이전트 트리, 그리고 같은 스킬 원본을 두 하네스로 사영하는 생성 트리

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

IDE 안의 코딩 에이전트가 쓸 수 있는 확장 표면은 이미 다섯 개로 갈라져 있다. 스킬은 호출 시점에 로드되는 Markdown이고, 규칙은 편집마다 주입되는 `.mdc`이며, 서브에이전트는 별도 컨텍스트에서 돌고, 훅은 편집·응답·정지 이벤트에 붙고, MCP 서버는 프로세스나 네트워크 경계를 연다. 이 저장소는 다섯 표면을 하나의 배포 단위로 묶는 규격과 그 규격의 공식 구현을 같은 자리에 둔다. 설계가 출발한 병목은 다섯이다.

1. **표면별로 다른 문법과 수명**: 스킬은 폴더와 frontmatter, 규칙은 `alwaysApply`, 에이전트는 도구·모델 필드, 훅은 이벤트 표, MCP는 전송 방식과 인증 블록을 각자 요구한다. 소비자가 다섯 문법을 모두 알아야 하는 한, 확장 하나를 배포하는 일은 문서 작성이 아니라 설치 절차의 안내문이 된다.
2. **배포 단위의 부재**: 스킬만 있는 배포 형식은 "파일을 어디에 둘 것인가"를 해결하지만, 규칙·에이전트·훅·MCP를 함께 켜는 단위는 해결하지 못한다. 반대로 설정 전체를 복사하는 방식은 무엇이 켜졌는지 추적할 수 없다. 이 저장소는 플러그인 폴더 하나를 설치·제거의 원자 단위로 두고, 그 안의 다섯 표면을 매니페스트로 선언한다.
3. **클라이언트의 다중성**: 같은 플러그인이 데스크톱 IDE, 별도 클라이언트, 그리고 아직 이름이 바뀌는 중인 후속 클라이언트에 동시에 노출된다. 저장소는 이를 `minClientVersions`의 클라이언트별 최소 버전과 `never`라는 리터럴로 표현하고, 실제로 14개 플러그인은 Cursor에서 목록에 뜨지 않도록 숨겨져 있다.
4. **자격증명의 위치**: 135개 플러그인이 MCP 서버를 선언하지만 그중 107개는 인증 블록이 없고, 16개는 `api.cursor.com` 아래 단일 게이트웨이를 가리키며, 7개는 서버 정의 자체를 저장소에 두지 않는다. 즉 자격증명은 플러그인 안에 없고, 플러그인 밖의 위탁 계층에 있다. 이 경계가 사용성과 감사 가능성을 동시에 결정한다.
5. **검증의 비대칭**: 매니페스트가 스키마를 통과한다는 사실과 그 플러그인이 실제로 설치·실행된다는 사실 사이에는 아무 관계가 없다. CI는 스키마·이름 일치·버전 일치만 보고, 컴포넌트가 로드되는지, 훅이 발화하는지, 원격 MCP가 응답하는지는 보지 않는다.

응답은 능력의 추가가 아니라 **선언의 형식화**다. 폴더 하나를 단위로 두고, 그 안의 표면을 매니페스트 키로 열거하고, 클라이언트 적합성을 버전 술어로 적고, 검증은 스키마 검사기가 감당할 수 있는 범위로 자른다. 이 문서는 그 형식이 어떤 대수와 술어로 표현되는지, 그리고 어디서 조용히 어긋나는지를 다룬다.

---

## 2. 아키텍처 및 수학적 정식화 (Architecture & Formulation)

### A. 저장소 지형: 마켓플레이스가 플러그인 디렉터리의 전수 함수다

저장소는 다중 플러그인 마켓플레이스이고, 루트의 `.cursor-plugin/marketplace.json`이 160개 항목을 열거한다. 각 항목은 자기 디렉터리를 `source`로 가리키고, 그 디렉터리 안의 `.cursor-plugin/plugin.json`이 실제 매니페스트다. 파일 2,384개 가운데 실행 코드는 위에 적은 60여 개뿐이고, 나머지는 매니페스트·README·CHANGELOG·로고·스킬 Markdown이다.

$$
M : \mathrm{Names} \to \mathrm{Dirs}, \qquad |\mathrm{dom}(M)| = 160, \qquad \mathrm{codom}(M) = 17_{\text{root}} \cup 143_{\text{third-party}}
$$

정합성 요구는 두 가지다. 마켓플레이스 항목의 `source` 디렉터리가 존재하고, 그 안의 매니페스트 `name`이 항목 `name`과 같아야 한다. 검증 스크립트는 이 둘만 강제한다.

### B. 매니페스트 규격: 닫힌 18키와 성분 키 여섯

`schemas/plugin.schema.json`은 draft-07 스키마이고 `required: ["name"]`, `additionalProperties: false`다. 즉 알 수 없는 키 하나로 매니페스트가 거부된다. 이름은 kebab-case 정규식 `^[a-z0-9]([a-z0-9.-]*[a-z0-9])?$`를 만족해야 한다. 실제 160개 매니페스트가 쓰는 키는 18종이고, 그중 컴포넌트를 가리키는 키는 여섯이다.

$$
K_{\text{comp}} = \lbrace \text{skills}, \text{agents}, \text{rules}, \text{hooks}, \text{mcpServers}, \text{commands} \rbrace
$$

`commands`는 스키마에 있으나 160개 매니페스트 중 하나도 쓰지 않는다(디렉터리도 0개). 반면 `variables`는 컴포넌트가 아니라 설치 시 수집할 값의 JSON 스키마를 담는 계약 키다. 매니페스트 크기는 평균 879바이트, 최소 643, 최대 2,153바이트로 작다. 선언만 하고 내용은 폴더에 두는 구조이므로, 매니페스트는 목차이고 본문은 파일이다.

클라이언트 적합성은 별도의 술어다. `minClientVersions`는 클라이언트 id를 최소 semver 또는 리터럴 `never`로 사상하고, `never`는 그 클라이언트에 대해 목록·설치를 모두 금지하는 흡수원으로 동작한다.

$$
\mathrm{vis}(p, c, v) = [ \min_c(p) \neq \text{never} ] \land [ v \ge \min_c(p) ]
$$

측정된 분포는 `cursor` 기준 3.13.0이 99개, 3.19.0이 19개, 3.22.0이 4개, `never`가 14개이고, 키 자체를 선언하지 않은 매니페스트가 24개다. 흥미로운 것은 `never` 14개 중 6개(`tesla`, `uber-courier`, `power-bi`, `google-ads`, `google-analytics`, `google-search-console`)가 E절의 `api.cursor.com` 게이트웨이를 쓰는 플러그인이라는 점이다. 즉 자격증명을 Cursor에 위탁하는 것과 Cursor 클라이언트에 노출되는 것은 서로 독립인 축이다. 이 여섯은 Cursor가 보관한 서버를 다른 클라이언트(Grok Bot)에만 열어 주는 구성이다.

### C. 마켓플레이스 규격과 이중 등재

`schemas/marketplace.schema.json`의 `pluginEntry`는 `name`, `source`를 필수로 하고 `description`, `minClientVersions`를 선택으로 받는다. 저장소는 이 파일을 두 벌 유지한다. Cursor용 `.cursor-plugin/marketplace.json`이 160항목, Claude Code용 `.claude-plugin/marketplace.json`이 2항목(`origin-apps`, `harness/pstack/claude-code`)이다. 즉 같은 저장소가 두 클라이언트에 서로 다른 카탈로그를 노출하며, 그 차이는 컴포넌트의 이식성이 아니라 큐레이션 결정이다.

검증 스크립트는 마켓플레이스 스키마, 각 플러그인 스키마, 마켓플레이스 이름과 매니페스트 이름의 일치, 그리고 같은 플러그인이 여러 매니페스트 형식(`.cursor-plugin/plugin.json`, `.claude-plugin/plugin.json`, `plugin.json`)을 동시에 가질 때 그 버전이 서로 같은지를 확인한다. 마지막 규칙은 `pstack`처럼 세 형식을 함께 쓰는 플러그인의 버전 드리프트를 막는다.

### D. 컴포넌트 대수: 아홉 가지 조합과 그 무게중심

플러그인 $p$의 컴포넌트 집합 $C(p) \subseteq K_{\text{comp}}$로 전체를 분류하면 조합은 아홉 가지이고 분포는 한쪽으로 심하게 치우친다.

| 조합 $C(p)$ | 플러그인 수 | 대표 |
| :--- | ---: | :--- |
| $\lbrace \text{mcpServers} \rbrace$ | 127 | `github`, `salesforce`, `gmail` |
| $\lbrace \text{skills} \rbrace$ | 9 | `teaching`, `cli-for-agent`, `orchestrate`, `tailscale` |
| $\varnothing$ | 7 | `zoho-desk`, `workday`, `sap-s4hana-cloud` |
| $\lbrace \text{mcpServers}, \text{skills} \rbrace$ | 6 | `google-docs`, `x`, `x-money` |
| $\lbrace \text{agents}, \text{skills} \rbrace$ | 4 | `agent-compatibility`, `create-plugin`, `dyl-stack`, `pstack` |
| $\lbrace \text{agents}, \text{rules}, \text{skills} \rbrace$ | 2 | `create-plugin`, `cursor-team-kit` |
| $\lbrace \text{agents}, \text{hooks}, \text{skills} \rbrace$ | 2 | `advisor`, `continual-learning` |
| $\lbrace \text{mcpServers}, \text{rules} \rbrace$ | 2 | `onepay`, `shopify-store` |
| $\lbrace \text{hooks}, \text{skills} \rbrace$ | 1 | `ralph-loop` |

구성 요소 총량은 스킬 `SKILL.md` 175개(소스 116 + 생성 미러 59), 에이전트 정의 14개/8플러그인, 규칙 `.mdc` 5개/4플러그인, 훅 3플러그인/이벤트 5종(`stop` 3, `afterAgentResponse` 2, `afterFileEdit` 1, `subagentStop` 1), MCP 서버 135개다. 스킬을 가진 플러그인은 24개이고, 범주로는 developer-tools 16, productivity 4, integrations 3, utilities 1이다. 나머지 136개 플러그인이 선언하는 것은 도구 표면 하나뿐이라는 사실이 이 저장소의 성격을 결정한다. **플러그인은 절차의 묶음이 아니라 연결의 묶음으로 쓰인다.**

### E. MCP의 세 가지 보관 모드

135개 `mcp.json`의 서버 항목을 전송과 인증으로 나누면 세 모드가 드러난다.

| 모드 | 정의 위치 | 수 | 인증 블록 | 성격 |
| :--- | :--- | ---: | :--- | :--- |
| 공급자 호스팅 원격 | 플러그인의 `mcp.json` | 117 | 없음 91, 베어러 헤더 11, OAuth 클라이언트 전달 15 | 서버는 벤더가 운영, 토큰은 클라이언트가 관리 |
| Cursor 게이트웨이 경유 원격 | 플러그인의 `mcp.json` | 16 | 없음(`api.cursor.com/rest-mcp/...`) | 서버 정의는 있으나 호스트와 동의 창구는 Cursor 소유 |
| 로컬 프로세스 | 플러그인의 `mcp.json` | 2 | `env`로 비밀 전달 | `xero`(npx), `playwright`(npx) |
| Cursor 보관 옵트인 | 저장소 밖 | 7 | 없음(서버 정의 자체가 없음) | 설치가 곧 승인, 엔드포인트도 키도 없음 |

세 번째 모드는 저장소가 직접 문서화한 예외다. `zoho-desk`의 README는 "이 플러그인은 `mcp.json`을 싣지 않으며 그것은 의도된 것"이라 적고, "서버가 여기 선언되어 있지 않으므로 로컬 `mcp.json`에서 찾을 수 없고 다른 MCP 클라이언트를 그것에 겨눌 수도 없다. Cursor에서만 도달 가능하다"고 밝힌다. 해당 7개는 `zoho-crm`, `zoho-desk`, `zoho-books`, `workday`, `sap-s4hana-cloud`, `business-central`, `whatsapp-business`이고, 모두 `minClientVersions.cursor`가 3.19.0이다.

원격 서버의 호스트는 114개로 흩어져 있으나, 최다 호스트는 `api.cursor.com`이고 16개 플러그인이 그 아래 `rest-mcp/<plugin>/mcp` 경로를 쓴다. 내역은 Google 7종(ads·analytics·docs·drive·search-console·sheets·slides), Microsoft 6종(onedrive·outlook·outlook-calendar·power-bi·sharepoint·teams), 그리고 `tesla`, `uber-courier`, `lark-base`다. 이 배열은 플러그인 정의가 **자격증명을 담지 않는 선언**임을 실증한다.

$$
\text{플러그인 정의} \cap \text{비밀값} = \varnothing, \qquad \text{비밀값} \in \lbrace \text{클라이언트 저장소}, \text{Cursor 위탁}, \text{벤더 OAuth} \rbrace
$$

### F. 변수 계약: 설치 시점에 채워지는 환경 스키마

`variables`는 플러그인이 요구하는 값을 JSON Schema로 선언한다. 25개 플러그인이 이 키를 쓰고, 그 스키마들이 참조하는 고유 변수명은 20종, `mcp.json` 안의 치환 자리(`\${VAR}`)는 36개다. 형식은 두 가지가 섞인다. 필수 토큰형(`GITHUB_PERSONAL_ACCESS_TOKEN`, `SMARTSHEET_API_TOKEN`)과, 기본값을 빈 문자열로 두는 선택형(`\${CLIENT_ID:-}`)이다. 후자는 `gong`의 OAuth 블록에서 쓰이는데, 값이 없으면 저장소가 등록한 클라이언트를 쓰지 않고 클라이언트가 자기 것을 쓰라는 뜻으로 읽힌다.

이 계약의 성질은 **선언과 값의 분리**다. 저장소가 배포하는 것은 "무엇이 필요한가"이고, "그 값이 무엇인가"는 설치 시점의 사용자 환경에 있다. 그래서 플러그인 하나를 공개 저장소에 두는 일과 그 플러그인을 쓰는 일 사이에 비밀값의 이동이 없다.

### G. `orchestrate`: 계획 DAG와 핸드오프라는 단일 간선

가장 야심찬 플러그인은 `orchestrate`다. 스킬 본문 한 장이 아니라 13,924줄의 TypeScript 루프와 28개 테스트, 10개 프롬프트, 4개 참조 문서로 이루어진다. 모델은 계획을 세우고, 스크립트가 실행하고, 핸드오프가 다음 계획의 입력이 된다.

계획 $P$는 노드 집합 $T$와 선행 관계 $\to$의 DAG이고, 노드는 세 타입 중 하나다.

$$
\mathrm{type}(t) \in \lbrace \text{worker}, \text{subplanner}, \text{verifier} \rbrace, \qquad \text{verifier} \Rightarrow \mathrm{verifies}(t) = v \in T
$$

정보 흐름은 트리로 제한된다. 형제 노드 사이의 직접 간선은 금지되고, 모든 간선은 자기를 낳은 플래너를 향한다.

$$
H \subseteq T \times T, \qquad (t_1, t_2) \in H \Rightarrow \mathrm{parent}(t_2) = t_1, \qquad \mathrm{sibling}(t_1, t_2) \Rightarrow (t_1, t_2) \notin H
$$

이 제약이 "동기화 대신 전파"라는 규칙의 형식적 내용이다. 노드 사이에 공유 상태가 없으므로 잠금도 없고, 대신 하류 노드가 상류 결과를 알아야 하면 스크립트가 `dependsOn`에 적힌 상류 핸드오프 본문을 하류 프롬프트에 그대로 붙여 넣는다. 정보는 복사되고, 복사본은 한 방향으로만 흐른다.

자기 보고의 드리프트는 스크립트가 다시 측정해 잡는다. 워커는 `## Measurements` 절에 지표를 적고, 스크립트는 선언된 명령을 워커 브랜치에서 다시 실행해 다음 술어로 표시한다.

$$
\mathrm{flag}(m) = 1 \iff |v_{\text{report}} - v_{\text{actual}}| > 0.10 \cdot v_{\text{actual}} \ \lor \ \mathrm{unit}(v_{\text{report}}) \neq \mathrm{unit}(v_{\text{actual}})
$$

표시는 기록일 뿐 재시도를 강제하지 않는다. 판단은 플래너에게 남는다. 검증 수준은 산문이 아니라 열거형으로 남고, 그 열거형은 전순서가 아니라 사슬과 두 개의 예외로 이루어진다.

$$
\text{not-verified} \prec \text{type-check-only} \prec \text{unit-test-verified} \prec \text{live-ui-verified}
$$

`verifier-blocked`는 증거가 없는 상태이고 `verifier-failed`는 반증된 상태이므로 이 사슬에 놓이지 않는다. 저장소는 레거시 `## Verdict pass|fail|inconclusive`를 각각 `type-check-only`, `verifier-failed`, `verifier-blocked`로 **보수적으로** 사상해 마이그레이션한다. 판정을 약한 쪽으로 내리는 변환이 기본값이라는 점이 이 설계의 태도다.

실패도 계약이다. 워커가 핸드오프를 쓰지 못하고 죽으면 스크립트가 대신 사후 핸드오프를 쓰고 실패 모드를 분류한다. `cap-hit`(70–80분 근처에서 종료), `oom`(메모리 관련 문자열이나 종료 코드 137), `network-drop`(fetch 실패·타임아웃·DNS), `tool-error`(`tool_use_failed`), `unknown`의 다섯 가지이고, 모드별 재시도 정책이 다르다. 같은 과제에서 두 번 재시도한 뒤에는 세 번째보다 폐기를 선호하라는 지시가 문서에 있다.

### H. 네 가지 오케스트레이션 원형

작은 플러그인들은 각각 하나의 제어 원형을 담는다. 넷을 나란히 놓으면 이 저장소가 "에이전트 제어"를 어떤 어휘로 나누는지 보인다.

| 플러그인 | 원형 | 형식적 조건 |
| :--- | :--- | :--- |
| `thermos` | 병렬 검증자와 중복 가중 합성 | 두 서브에이전트를 같은 메시지에서 `run_in_background`로 띄우고, 겹치는 발견을 더 무겁게 가중해 하나의 판정으로 합친다 |
| `advisor` | 체크포인트 상담과 읽기 전용 강자 | 상담 시점을 3개 체크포인트로 제한하고 과제당 약 4회로 상한, 상담자는 파일을 쓰지 않는다 |
| `ralph-loop` | 고정점 반복 | 완료 문구 `<promise>`가 응답에 나타나거나 반복 상한에 닿을 때까지 같은 프롬프트를 재주입 |
| `continual-learning` | 조건부 메모리 갱신 | 아래 술어가 참일 때만, 델타만, 상한 있는 불릿으로 갱신 |

`continual-learning`의 발화 술어는 세 조건의 논리곱이다.

$$
\mathrm{fire}(\tau) = [ n_{\text{turn}} \ge 10 ] \land [ \Delta t \ge 120 \text{ min} ] \land [ \mathrm{mtime}(\tau) > \mathrm{idx}(\tau) ]
$$

시험 모드는 3턴·15분으로 완화되지만 24시간 뒤 스스로 만료되어 기본값으로 돌아간다. 출력은 `AGENTS.md`의 두 절로 제한되고, 각 절은 12개 불릿을 넘지 않는다. 즉 메모리의 증가율에 상한을 두고, 중복은 의미 단위로 병합한다. 갱신기가 쓸 것이 없으면 `No high-signal memory updates.` 한 줄만 남기고 파일을 건드리지 않는다.

`agent-compatibility`는 점수 하나로 접는다. 결정론적 스캔과 워크플로 점검을 7:3으로 섞는다.

$$
S = \mathrm{round}(0.7 S_{\text{det}} + 0.3 S_{\text{work}})
$$

스캐너는 저장소에 포함되지 않고 npm 패키지를 실행 시점에 당겨 쓴다. 플러그인은 CLI를 묶지 않고 **계약만** 묶는다.

### I. 하네스 사영: 같은 원본에서 두 개의 트리를 생성한다

`pstack`은 스킬 62개를 가진 가장 큰 개발자 플러그인이고, 저장소는 그중 59개를 Claude Code용 트리 `harness/pstack/claude-code/`로 생성한다. 원본은 하나이고 배포 대상이 둘이다.

$$
\pi : S_{\text{pstack}} \to T_{\text{claude-code}}, \qquad |\mathrm{dom}(\pi)| = 62, \qquad |\mathrm{im}(\pi)| = 59
$$

사영은 기계적 복사가 아니다. 생성 스크립트는 각 스킬의 Markdown에서 하네스 고유 어휘를 20개 정규식으로 탐지해 집합 $K(s)$를 만들고, $K(s) \neq \varnothing$이면 그 스킬이 어댑터 문서를 먼저 읽으라는 문장을 H1 아래에 삽입한다.

$$
K(s) = \lbrace k \in \mathcal{K} : \exists f \in F(s) \text{ where } r_k \text{ matches } f \rbrace, \qquad |\mathcal{K}| = 20
$$

$\mathcal{K}$에는 `Task`, `AskQuestion`, `run_in_background`, `resume`, `environment: "cloud"`, 모델 슬러그 패턴(`claude-*`, `grok-*`, `gpt-*`), `.cursor/` 경로 계열이 들어 있다. $K(s)$의 각 원소는 `pstack/docs/harness/claude-code.md`의 대응 행(도구·서브에이전트 필드·모델 세 표, 19행)을 가져야 하고, 행이 없으면 CI가 실패한다. 이름 규칙도 강제된다. 폴더 이름과 frontmatter `name`이 같아야 하고, 소문자 단어를 하이픈으로 이은 64자 이하여야 한다. 후자는 Agent Skills 규격의 제약이다.

이 구조의 의미는 명확하다. **이식성은 문장의 중립성이 아니라 탐지·치환·검증의 3단 절차로 얻어진다.** 원본이 Cursor 어휘를 그대로 쓰는 것을 허용하고, 대신 그 어휘가 쓰인 곳을 목록화해 어댑터로 지도한다. 어휘를 지우는 대신 위치를 기록하는 방식이므로, 어느 스킬이 어느 하네스에서 위험한지가 파일 목록으로 남는다.

### J. 직접 계수한 값

이 저장소는 성능 벤치마크를 공개하지 않는다. 따라서 아래 수치는 전부 `git ls-files`, 매니페스트 파싱, 스키마·스크립트 독해로 얻은 직접 계수이거나 규격에서 유도한 값이며, 벤치마크 인용은 하나도 없다.

| 값 | 측정 | 출처 |
| :--- | ---: | :--- |
| 파일 수 | 2,384 | `git ls-files` |
| 플러그인 수 | 160 (루트 17 + third_party 143) | 디렉터리·매니페스트 계수 |
| 매니페스트 크기 | 평균 879 B, 최대 2,153 B, 합 140,638 B | 파일 크기 |
| 매니페스트 키 | 18종, 컴포넌트 키 6종 | 전체 키 합집합 |
| 범주 분포 | integrations 128 / developer-tools 16 / productivity 11 / finance-and-legal 4 / utilities 1 | `plugin.json.category` |
| 컴포넌트 조합 | 9종 | 키 조합 계수 |
| `mcpServers` 선언 | 135 | 매니페스트 계수 |
| MCP 서버 항목 | 135 (http 명시 132, stdio 명시 1, command 1, url 1) | `mcp.json` 계수 |
| 원격 호스트 | 114개, 최다 `api.cursor.com` 16 | URL 파싱 |
| 인증 블록 | 헤더 11, OAuth 전달 15, 로컬 명령 2, 없음 107 | `mcp.json` 계수 |
| 옵트인 전용 플러그인 | 7 (`mcp.json` 없음) | 디렉터리·README 계수 |
| `variables` 선언 | 25 플러그인, 고유 변수명 20, 치환 자리 36 | 매니페스트·`mcp.json` |
| `SKILL.md` | 175 (소스 116, 생성 미러 59) | 파일 계수 |
| 스킬 보유 플러그인 | 24 | 디렉터리 계수 |
| 에이전트 정의 | 14개 / 8 플러그인 (미러 포함 16) | 파일·키 계수 |
| 규칙 `.mdc` | 5개 / 4 플러그인 | 파일·키 계수 |
| 훅 | 3 플러그인, 이벤트 5종 | `hooks.json` 계수 |
| `commands` | 0 | 파일·키 계수 |
| 버전 | 123/160이 1.0.0, 고유 13종, `pstack` 0.15.49 | `plugin.json.version` |
| `minClientVersions` | 선언 136: cursor 3.13.0 99 / 3.19.0 19 / 3.22.0 4 / never 14, 미선언 24 | 매니페스트 계수 |
| README 표 | 150행 / 160항목 (93.75%), 누락 10 | README 대조 |
| 태그·릴리스 | 0 / 0 | GitHub API |
| 커밋 | 누적 855, 최근 30일 131, 최근 60일 395 | GitHub 검색 API |
| 스킬 Markdown | `pstack` 62개 합 2,860줄 (평균 46줄) | 파일 계수 |
| `orchestrate` | 57 TS 파일 13,924줄, 테스트 28, 프롬프트 10, 참조 4 | 파일 계수 |

---

## 3. 귀납적 편향 및 설계 철학 (Inductive Bias & Design Philosophy)

1. **자족 폴더가 배포의 원자다**: 모든 플러그인은 루트 한 단계의 디렉터리이고, 매니페스트·README·CHANGELOG·LICENSE를 스스로 갖는다. 설치·제거가 폴더 복사·삭제로 끝나고, 부분 설치 상태가 존재하지 않는다. 이 선택은 플러그인 사이의 의존을 표현할 수단을 없앤다. 실제로 `dyl-stack`은 README에 "`pstack`, `cursor-team-kit`, `thermos`를 먼저 설치하라"고 적지만 매니페스트에는 그 의존이 없다. 의존은 절차로만 존재하고, 기계는 그것을 모른다.
2. **선언적 매니페스트, 감당 가능한 검증만**: 스키마는 `additionalProperties: false`로 닫혀 있어 오타가 조용히 무시되지 않는다. 대신 검증기는 선언과 파일의 관계를 최소한만 본다. 이름 일치, 스키마 적합, 매니페스트 간 버전 일치. 이 절제는 의도로 읽힌다. 검증할 수 없는 것을 검증하는 척하지 않는다.
3. **판단은 모델, 집행은 훅**: "파일을 편집한 뒤 상담하지 않았으면 정지 시점에 한 줄 알림을 붙인다"(`advisor`), "턴이 끝날 때 완료 문구가 없으면 같은 프롬프트를 재주입한다"(`ralph-loop`), "정지 시점에 학습 조건을 평가해 후속 메시지를 낸다"(`continual-learning`). 세 플러그인 모두 규칙을 프롬프트 문장이 아니라 이벤트 훅으로 집행하고, 상태 파일은 `.cursor/` 아래 로컬에 둔다. 안내는 문장으로, 강제는 실행 경로로 나눈다.
4. **검증자의 독립성을 구조로 확보**: `thermos`는 두 검증자를 같은 diff에 병렬로 붙이고, `orchestrate`는 검증자를 별도 노드 타입으로 두어 대상 노드의 수용 기준만 보게 한다. `advisor`는 읽기 전용 서브에이전트이고, 상담 내용은 `.cursor/advisor/log.md`에 남는다. 검증자에게 쓰기 권한을 주지 않는 것이 독립성의 구현이다.
5. **메모리는 델타와 상한으로**: `continual-learning`은 전체 대화를 요약하지 않는다. 인덱스 이후 변경된 트랜스크립트만 읽고, 기존 불릿은 제자리에서 고치며, 절마다 12개를 넘기지 않는다. 좋은 메모리의 조건을 "많이 기억하는 것"이 아니라 "증가분만, 중복 없이, 상한 안에서"로 정의한 셈이다.
6. **유통은 사영이다**: 하나의 원본을 여러 하네스에 배포할 때 내용을 복제하지 않고, 원본의 하네스 의존 어휘를 탐지해 어댑터라는 별도 문서로 지도한다. 이 방식은 원본을 중립화하는 비용을 지불하지 않는다. 대가는 어댑터 표의 유지이고, 그 유지는 CI가 강제한다.
7. **자격증명은 플러그인 밖에 둔다**: 선언은 `variables` 스키마로, 값은 설치 환경으로, 토큰 보관은 클라이언트나 벤더로 밀어낸다. 플러그인 저장소는 공개 저장소이므로 이 분리는 선택이 아니라 전제다. 그 대가로 저장소는 "이 플러그인이 무엇을 요구하는가"는 알지만 "무엇에 접근했는가"는 모른다.

이 일곱 원칙은 서로를 보강하지만 한 곳에서 충돌한다. 자족 폴더는 의존을 금지하고, 사영은 원본과 사본을 함께 유지하며, 선언적 매니페스트는 컴포넌트의 실제 로드를 보증하지 않는다. 다음 절의 비교와 5절의 실패 모드는 모두 이 충돌의 국소적 발현이다.

---

## 4. 정량 분석 및 타 프레임워크 비교 (Comparative Analysis)

| 기준 | **cursor/plugins** | vercel-labs/skills | anthropics/skills | claude-plugins-official | obra/superpowers | MCP 표준 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 배포 단위 | 플러그인 폴더 1개 | 스킬 폴더 + 잠금 파일 | 스킬 폴더 | 플러그인 폴더 | 플러그인 1개 | 서버 프로세스 |
| 매니페스트 | `plugin.json` 18키, 닫힌 스키마 | 잠금 v2(프레임 SHA-256) | `SKILL.md` frontmatter | `plugin.json` | `plugin.json` + 세션 훅 | 서버 capability 협상 |
| 표면 수 | 6(스킬·규칙·에이전트·훅·MCP·변수) | 1(스킬) | 1(스킬) | 5(스킬·훅·에이전트·MCP·커맨드) | 1(스킬)+훅 1 | 1(도구) |
| 다중 하네스 | 2(Cursor·Claude Code, 생성 트리) | 79 어댑터·64 경로 쌍 | 형식 표준 | 1(Claude Code) | 1 | 다수 클라이언트 |
| 카탈로그 규모 | 160 플러그인, 이슈 727 | 154만 스킬 리더보드 | 공식 스킬 소수 | 317 플러그인 | 스킬 15개 | 서버 무한 |
| 검증 계층 | CI 3단계(스키마·생성 트리·스크립트 테스트) | 내용 해시·frozen CI | 없음 | 없음 | 20,000자 절단점 CI | 없음(구현별) |
| 오케스트레이션 | 계획 DAG·핸드오프·검증자 노드 | 해당 없음 | 해당 없음 | 해당 없음 | 과업당 서브에이전트 | 해당 없음 |
| 버전·릴리스 | semver 13종, 태그·릴리스 0 | 잠금이 좌표 | 저장소 태그 | 버전 필드 | 릴리스 태그 | 스펙 리비전 |

가장 가까운 이웃은 `claude-plugins-official`이다. 두 저장소 모두 공식 마켓플레이스이고 플러그인 폴더를 배포 단위로 삼는다. 차이는 표면의 수와 그 표면을 닫는 방식이다. `claude-plugins-official`은 커맨드를 5번째 표면으로 두고 317개 항목을 한 파일에 열거한다. `cursor/plugins`는 커맨드를 스키마에만 남기고(실제 사용 0건) `variables`라는 설치 계약을 6번째로 추가하며, 160개 항목을 두 개의 다른 클라이언트 카탈로그로 나눈다. 전자가 표면을 넓히는 방향이라면, 후자는 표면을 고정하고 적합성 조건을 붙이는 방향이다.

`vercel-labs/skills`와의 대비는 검증의 단위에서 갈린다. 그쪽은 스킬 폴더의 내용을 프레임 해시로 고정해 재현 가능한 설치를 얻고, 79개 에이전트 경로를 하나의 정본에 사영한다. `cursor/plugins`는 스킬 내용을 해시로 고정하지 않는다. 대신 플러그인 폴더 전체를 버전 필드 하나로 묶고, 배포 좌표는 저장소 HEAD다(태그 0, 릴리스 0). 즉 전자는 **설치의 결정성**을, 후자는 **번들의 응집성**을 산다. 둘 다 얻을 수는 있으나, 이 저장소는 그 교환을 하지 않았다.

`anthropics/skills`와는 계층이 다르다. 그쪽은 스킬이라는 형식을 정의하고, 여기는 그 형식을 다섯 표면 중 하나로 흡수한다. 흥미로운 것은 흡수 방식이다. 스킬 frontmatter의 이름·폴더 일치와 64자 제한은 `pstack` 생성 스크립트에서만 강제되고, 나머지 116개 소스 스킬에는 같은 검사가 없다. 규격을 가장 엄격하게 적용한 곳이 사영 지점이라는 사실은, 이 저장소에서 형식 검증이 유통 경로에 붙어 있음을 보여준다.

MCP 표준과의 관계는 보관의 문제다. 표준은 서버와 클라이언트의 대화를 규정하지만, 누가 토큰을 보관하는지는 규정하지 않는다. 이 저장소는 그 빈자리를 세 모드로 채운다. 공급자 호스팅, 로컬 프로세스, Cursor 보관. 세 번째 모드는 표준의 관할 밖에 있다. 서버 정의가 저장소에 없으므로 다른 클라이언트는 그 서버에 도달할 수 없고, 그 플러그인의 이식성은 정의상 0이다.

카탈로그의 무게중심도 수치로 드러난다. 160개 중 135개가 MCP를 선언하고, 107개는 인증 블록조차 없다. 다시 말해 이 마켓플레이스의 대부분은 "절차를 가르치는 플러그인"이 아니라 "연결을 여는 플러그인"이다. 스킬·에이전트·훅을 함께 쓰는 24개가 절차를 담은 플러그인이고, 그중 9개가 스킬 단독이며 범주별로는 developer-tools 16, productivity 4, integrations 3, utilities 1이다. 생태계의 규모는 커넥터의 수로 커지고, 아키텍처의 밀도는 소수의 플러그인에 집중된다.

---

## 5. 한계점 및 실패 모드 (Limitations & Open Questions)

1. **README가 정본이 아니다**: README 표는 150행인데 마켓플레이스는 160항목이다. 누락은 `beehiiv`, `buffer`, `greenhouse`, `onedrive`, `outlook`, `outlook-calendar`, `plaud`, `posthog-mcp`, `tinyfish`, `trello`의 10개다. 이 어긋남은 2026-11-18 열린 이슈 #1280("README plugin table is out of sync")으로 이미 보고되었고, 그때는 144 대 154였는데 지금은 150 대 160으로 격차가 그대로다. 범주 집계도 README 표 기준 122/16/8/3/1과 매니페스트 기준 128/16/11/4/1로 다르다. 사람이 읽는 인덱스와 기계가 읽는 인덱스가 두 개의 진실을 가진다.
2. **옵트인 7종은 저장소 밖에서만 검증된다**: `zoho-*`, `workday`, `sap-s4hana-cloud`, `business-central`, `whatsapp-business`는 서버 정의가 없어 로컬에서 재현할 수 없다. README가 "Cursor에서만 도달 가능하다"고 밝히는 것은 정직하지만, 그 플러그인에 문제가 생겼을 때 디버깅 경로도 Cursor 안에만 있다. 저장소는 이 7개에 대해 계약만 배포하고 동작은 위탁한다.
3. **자격증명의 단일 통로**: 16개 플러그인이 `api.cursor.com/rest-mcp/`를 통과한다. OAuth 동의·토큰 갱신·범위 강제가 한 호스트에 모인다는 뜻이고, 그 호스트의 가용성·정책 변경이 16개 통합의 가용성·정책이 된다. 플러그인 정의에는 scope 목록이 없어, 어떤 범위가 요청되는지는 마켓플레이스 밖에서만 확인된다.
4. **버전이 배포 좌표가 아니다**: 태그 0, 릴리스 0, 123/160이 1.0.0이다. semver는 매니페스트에 있으나 그것으로 과거 상태를 복원할 수단이 없다. 실제로 버전이 움직이는 것은 `pstack`(0.15.49) 같은 소수이고, 나머지는 필드가 장식으로 남아 있다. 대규모 유통에서 "1.0.0이 160개"는 정보량이 0인 라벨이다.
5. **컴포넌트 선언과 로드의 간극은 검사되지 않는다**: 검증기는 스키마·이름·버전만 본다. 선언된 경로가 존재하는지, frontmatter가 유효한지, 훅 스크립트가 실행 가능한지, `mcp.json`의 치환이 해석되는지는 보지 않는다. 현재 24개 스킬 선언 플러그인은 모두 `SKILL.md`를 실제로 갖지만, 이 일치는 검사 결과가 아니라 관리의 결과다. `commands`가 스키마에 있고 사용처가 0이라는 사실도 같은 종류의 무증거다.
6. **유지보수 부하가 한 플러그인에 쏠린다**: 열린 이슈 727건 가운데 최근 40건을 세면 24건이 `pstack` 관련이고, 그 플러그인은 62개 스킬과 세 형식의 매니페스트를 동시에 유지한다. 이슈 #1270은 Cursor 모델 슬러그가 Claude Code에서 폴백 모델로 실행되는 문제를, #1343·#1351은 모델이 역할 표 밖에서 Opus로 하드코딩된 문제를 다룬다. 하네스 어휘를 지우지 않고 어댑터로 지도하는 전략의 비용이 여기에 나타난다.
7. **자기 보고가 측정의 정의를 쥔다**: `orchestrate`의 드리프트 검사는 워커가 쓴 명령을 재실행한다. 측정 명령과 지표 이름을 정하는 것이 워커이므로, 얕은 측정을 쓰면 검사도 얕아진다. 10% 허용 오차는 반올림 오차가 아니라 **정의의 여유**다.
8. **검증자 없는 과제는 자기 보고가 최종 판정이다**: 계획 스키마에서 `verifier`는 선택이고, 검증자를 붙이지 않은 워커의 `## Verification` 값이 그대로 분류에 쓰인다. 저장소는 이 사실을 숨기지 않지만, 계획 작성자가 검증자를 빠뜨리면 구조가 그것을 막지 않는다.
9. **이식성의 상한은 어휘 표다**: 어댑터 표 19행이 두 하네스 사이의 의미를 지탱한다. 표에 없는 필드는 "버리고 그렇다고 말하라"는 지시로 처리되므로, 미매핑 필드는 조용한 기능 상실이 된다. `resume`이 "새 에이전트를 띄우고 이전 결과를 붙여 넣으라"로 사상되는 것이 그 예이고, 이는 동일 기능이 아니라 근사다.
10. **통합 테스트가 없다**: 160개 플러그인의 설치·실행을 확인하는 테스트는 저장소에 없다. CI 3단계는 스키마, 생성 트리의 최신성, `pstack` 스크립트 테스트다. 마켓플레이스 규모의 생태계에서 이 수준의 검증은 "형식이 맞다"까지만 말해 준다.

열린 질문은 다섯이다. (i) 마켓플레이스·README·어댑터 카탈로그의 정본을 하나로 접으려면 무엇이 기계 판독 형식이어야 하는가. (ii) 컴포넌트 선언이 실제 로드로 이어지는지 확인하는 최소 검사는 무엇인가(경로 존재, frontmatter 파싱, 훅 실행 파일 비트, 치환 해석). (iii) 저장소 밖 호스팅 7종의 재현성 없이 그 통합의 신뢰를 어떻게 측정하는가. (iv) 하네스 어휘의 중립 표준(`agent-plugins.org` 계열 스키마)이 자리 잡으면 사영 계층은 사라지는가, 아니면 의미 사상은 남는가. (v) 플러그인 사이의 의존을 매니페스트로 표현하지 않는 규칙이 160개 규모에서 유지 가능한가. 이 다섯은 모두 "선언과 실행 사이의 거리를 누가 검사하는가"라는 한 질문의 변주다.

---

## 6. 연구 및 실무 활용 포인트 (Research Impact)

- **매니페스트를 배포 계약으로 읽기**: `additionalProperties: false`와 `required: ["name"]`만으로 이루어진 닫힌 스키마는, 확장 생태계에서 가장 값싼 거버넌스 수단이다. 오타가 무시되지 않고, 알 수 없는 필드는 거부되며, 버전 일치가 도구로 강제된다. 새 표면을 추가할 때 스키마를 먼저 닫고 구현을 나중에 붙이는 순서는 다른 플러그인 생태계에 그대로 옮길 수 있다.
- **클라이언트 가시성을 술어로 두기**: `never`를 흡수원으로 둔 `minClientVersions`는 "이 플러그인은 이 클라이언트에 존재하지 않는다"를 데이터로 표현한다. 플래그 조합이나 문서 주석 대신 사상 하나로 처리하는 이 방식은, 다중 클라이언트 제품에서 배포 정책을 코드 밖으로 꺼내는 표준적 패턴이 된다.
- **정보 흐름을 트리로 제한한 병렬 오케스트레이션**: 형제 간 간선을 금지하고 상류 핸드오프를 하류 프롬프트에 복사하는 설계는, 동기화 비용 없이 수렴을 얻는다. 대가는 중복 전송과 프롬프트 팽창이며, 저장소는 그 대가를 "상류에서 요약을 내려라"는 지시로 관리한다. 멀티에이전트 시스템에서 잠금을 피하는 한 가지 답으로 참조할 만하다.
- **검증 수준을 사슬로, 실패를 분류기로**: 검증을 열거형 사슬로 두고 레거시 판정을 보수적으로 사상하는 규율은, "통과/실패" 이진 판정이 잃는 정보를 복원한다. 실패 모드 분류기와 모드별 재시도 정책은 재시도 예산을 근거 있게 쓰는 최소 장치다.
- **사영 기반 다중 하네스 유통**: 원본의 하네스 의존 어휘를 탐지해 어댑터 행과 짝지음으로써, 원본을 중립화하지 않고도 이식성을 확보한다. 이 절차는 문서 번역·API 버전 전환·프레임워크 마이그레이션에도 같은 형태로 적용된다. 핵심은 탐지 목록을 코드로 두고, 표에 행이 없으면 빌드를 실패시키는 것이다.
- **메모리 갱신에 상한과 델타를 두기**: 조건부 발화, 변경분만 처리, 절당 12개 상한, 중복의 의미 병합. 장기 실행 에이전트의 메모리 설계에서 반복적으로 문제가 되는 것은 용량이 아니라 증가율이다. 이 네 장치는 증가율을 상수로 묶는 최소 구성이다.
- **후속 측정 방향**: (i) 플러그인 설치 후 첫 성공까지의 시간과 실패율(현재 미측정), (ii) 컴포넌트 선언과 실제 로드의 불일치율, (iii) `orchestrate` 계획에서 검증자 부착률과 그에 따른 재작업 감소, (iv) 드리프트 검사의 10% 허용 오차가 잡아내는 실제 오류의 비율, (v) 어댑터 표 미매핑으로 인한 기능 상실의 빈도, (vi) 사영 트리와 원본의 의미 동등성을 자동 판정할 수 있는지.
