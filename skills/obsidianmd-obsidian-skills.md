# 🗂️ Obsidian Skills (obsidianmd/obsidian-skills): Format Knowledge as a Skill Payload — Seven Skills over Two Extension Standards, Six Manifests for One Plugin, and a Runtime Contract Where Exit Code Is Not Success

- **Repository**: [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)
- **Stars**: ⭐ 55,854 (forks 3,951, watchers 244, created 2026-01-02, last push 2026-11-26, 열린 이슈 5 · 열린 PR 6). 태그와 릴리스가 각 5개이고 최신은 `1.2.3`(2026-11-25), 최초 릴리스는 `1.1.0`(2026-11-11). 누적 커밋 111개(병합 35), 기여자 25명, 토픽 20개.
- **Category**: `Skills` / Official Vendor Skill Bundle & Multi-Client Plugin Packaging
- **Marketplace / Plugin**: 플러그인 이름 `obsidian`, 마켓플레이스 이름 `obsidian-skills`. 공식 등재는 다섯 곳 — Claude 플러그인 디렉터리, ChatGPT 플러그인 디렉터리(ChatGPT·Codex·Dots 공용), Cursor Marketplace, Grok Bot, Hermes Marketplace. 여기에 Kiro(`kiro-cli powers install obsidian`), Antigravity(`agy plugin install <repo>`), Gemini CLI(릴리스 자산)가 패키지 관리자 경로로 붙고, 나머지 에이전트는 `npx skills add`나 폴더 복사로 받는다.
- **License / Runtime**: MIT(`Copyright (c) 2026 Steph Ango (@kepano)`, 루트와 플러그인 양쪽에 동일 사본). 저장소 본체는 Markdown과 JSON이고, 실행 코드는 셸 스크립트 2개(60줄)와 릴리스 워크플로 1개(34줄)가 전부다. 스킬이 호출하는 도구는 저장소에 없다 — `obsidian` CLI(Obsidian 1.12+ 설치본에 포함), `ob`(Node 22+), `defuddle`, `knap`(Node 20+)을 필요할 때 npm에서 받는다.
- **Key Themes**: 절차가 아니라 **어휘**를 싣는 스킬 설계, 하나의 플러그인을 여섯 벌의 버전 매니페스트로 사영하는 배포, Agent Plugins 1.0.0 코어와 클라이언트 확장 네임스페이스의 분리, 점진적 공개 3계층의 실제 바이트 배분, **종료 코드가 성공 신호가 아닌** CLI 계약, `content=` 인자 정규화의 비단사성, Bases 필터의 단일 키 재귀 대수, Canvas 참조 무결성과 배열 순서 z-index, 릴리스 자산을 정확히 하나로 두는 설치 해석 규칙

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

에이전트가 노트 앱을 다룰 때 부족한 것은 추론이 아니라 **문법**이다. 옵시디언의 볼트는 표준 Markdown에 위키링크·임베드·콜아웃·속성·주석을 더한 방언으로 쓰이고, 데이터베이스 뷰는 `.base`라는 YAML 스키마로, 무한 캔버스는 JSON Canvas 1.0이라는 별도 명세로 저장된다. 이 저장소는 그 세 형식과 두 개의 런타임(앱 제어 CLI, 헤드리스 클라이언트)을 7개 스킬로 나눠 배포한다. 설계가 출발한 병목은 다섯이다.

1. **볼트는 로컬 상태이고 앱은 살아 있는 프로세스다**: 노트 파일은 그냥 텍스트지만, 링크 갱신·백링크 인덱스·플러그인 상태는 실행 중인 앱이 들고 있다. 그래서 쓰기 경로가 둘로 갈린다 — 앱에 명령을 보내는 `obsidian` CLI와, 앱 없이 파일과 원격을 다루는 `ob`. 어느 쪽을 쓰느냐가 곧 어떤 불변식이 유지되느냐다.
2. **세 형식이 요구하는 어휘가 서로 겹치지 않는다**: 표의 셀 안에서는 위키링크 별칭 파이프를 이스케이프해야 하고, Bases에서는 최상위 `properties:` 절에 `note.` 접두어를 반드시 붙여야 하며, Canvas에서는 개행을 리터럴 `\n`으로 넣어야 한다. 사전학습에서 본 적 없는 이런 지역 규칙을 정확한 예시로 공급하는 것이 스킬의 주된 임무다.
3. **같은 플러그인을 클라이언트마다 다른 방식으로 읽는다**: Claude는 `.claude-plugin/marketplace.json`, Cursor는 `.cursor-plugin/plugin.json`, Antigravity는 `.antigravity-plugin/plugin.json`, OpenAI 계열은 `plugin.json`의 `extensions."com.openai"` 블록, Gemini CLI는 `gemini-extension.json`을 본다. 여기에 루트의 `.agents/plugins/marketplace.json`이 설치 정책(`installation: AVAILABLE`, `authentication: ON_INSTALL`)을 담은 또 하나의 형식으로 붙는다. 하나의 정본에서 여덟 개 JSON을 파생시키고 버전을 일치시켜야 한다.
4. **의존 도구를 저장소가 묶지 않는다**: CLI·헤드리스·Defuddle·Knap은 모두 외부 npm 패키지이고, Sync와 Publish는 유료 구독을 요구한다. 스킬은 "없으면 물어보고 설치한다"는 **계약**만 배포하고 바이너리는 배포하지 않는다.
5. **실패가 조용하다**: CLI는 명령이 실패해도 종료 코드 0으로 끝나고, Sync는 보류 상태를 성공처럼 보고할 수 있으며, `file=` 타깃은 base 명령에서만 다른 규칙으로 해석된다. 스킬이 성공을 선언하기 전에 출력을 읽게 만드는 것이 이 저장소의 런타임 규율이다.

응답은 도구의 추가가 아니라 **지식의 포장**이다. 형식 명세를 본문에, 세부 표를 `references/`에, 설치·릴리스 절차를 매니페스트와 워크플로에 나눠 두고, 실행은 사용자의 컴퓨터에 있는 프로그램에 맡긴다. 이 문서는 그 포장이 어떤 술어와 사영으로 구성되는지, 그리고 어디서 조용히 어긋나는지를 다룬다.

---

## 2. 아키텍처 및 수학적 정식화 (Architecture & Formulation)

### A. 저장소 지형: 파일 29개, 플러그인 하나

추적 파일은 29개, 총 159,284바이트다. 그중 아이콘 PNG가 73,272바이트로 46.0%를 차지하고, 실제 지식 페이로드인 Markdown은 65,796바이트다. 구조는 다음 표와 같다.

| 층 | 위치 | 내용 |
| :--- | :--- | :--- |
| 코어 정본 | `plugins/obsidian/plugin.json` | Agent Plugins 1.0.0 매니페스트 3,203바이트 |
| 클라이언트 사영 | `plugins/obsidian/.claude-plugin/`, `.cursor-plugin/`, `.antigravity-plugin/`, `gemini-extension.json` | 761 · 533 · 875 · 211바이트 |
| 마켓플레이스 | `.claude-plugin/`, `.cursor-plugin/`, `.agents/plugins/` | 각 1개 플러그인 항목 |
| 지식 페이로드 | `plugins/obsidian/skills/<name>/SKILL.md` | 7개, 1,421줄, 48,222바이트 |
| 참조 | `plugins/obsidian/skills/*/references/` | 5개 파일, 698줄, 17,574바이트 |
| 자동화 | `scripts/bump.sh`, `scripts/package-gemini.sh`, `.github/workflows/gemini-release.yml` | 60줄 · 34줄 |

디렉터리 이름이 곧 스킬 이름이다. 이것은 Agent Skills 명세의 요구(`name`이 부모 디렉터리와 일치)이고, 플러그인 코어도 같은 방식으로 `obsidian`이라는 이름을 쓴다.

$$
\mathcal{S} = \lbrace \text{obsidian-markdown}, \text{obsidian-bases}, \text{json-canvas}, \text{obsidian-cli}, \text{obsidian-headless}, \text{defuddle}, \text{knap} \rbrace, \qquad |\mathcal{S}| = 7
$$

$$
\forall s \in \mathcal{S} : \mathrm{name}(s) = \mathrm{dirname}(s)
$$

### B. 매니페스트 사영: 하나의 정본, 여섯 벌의 버전

코어 매니페스트는 `$schema`를 `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`으로 선언한다. 그 규격의 최상위 필드는 `$schema`를 포함한 닫힌 집합 열 개이고, 필수는 `$schema`와 `name` 둘뿐이다. 나머지 아홉 키는 다음과 같다.

$$
K_{\text{core}} = \lbrace \text{name}, \text{version}, \text{description}, \text{author}, \text{homepage}, \text{repository}, \text{license}, \text{keywords}, \text{extensions} \rbrace, \qquad |K_{\text{core}}| = 9
$$

이 저장소의 코어는 10개를 모두 채우고, 클라이언트 전용 데이터는 `extensions."com.openai"` 한 키로 밀어 넣는다. 그 안에는 인터페이스 문구(카테고리 `Productivity`, 브랜드 색 `#6C31E3`), 심사용 프롬프트 7개, `requires_local_executor: true`, 그리고 `publication.countries = []`가 들어 있다. 코어가 닫힌 스키마인 대신 확장 네임스페이스가 열려 있는 구조이므로, 새 클라이언트가 생겨도 정본의 키 집합은 늘지 않는다.

버전은 하나지만 그것을 적는 파일은 여섯 개다.

$$
\pi_v : M \to \mathrm{SemVer}, \qquad |M| = 6, \qquad \mathrm{im}(\pi_v) = \lbrace 1.2.3 \rbrace
$$

`M`은 코어 `plugin.json`, 세 개의 클라이언트 플러그인 매니페스트, `gemini-extension.json`, 그리고 루트 `.claude-plugin/marketplace.json`이다. 루트 Cursor·`.agents` 마켓플레이스는 버전 필드가 없어 사영역에서 빠진다. 정합성은 `scripts/bump.sh`가 6개 파일에 같은 정규식 치환을 적용하는 방식으로 유지된다. 새 버전의 진위를 판정하는 유일한 자동 검사는 릴리스 워크플로의 다음 술어다.

$$
\mathrm{tagOk} = [ \mathrm{version}(\text{gemini-extension.json}) = \mathrm{stripV}(\text{tag}) ]
$$

즉 6개 파일 중 기계가 검사하는 것은 1개이고, 나머지 5개는 스크립트를 거쳤다는 사실로만 보증된다.

### C. 지식 페이로드: 필수 두 키와 길이 술어

7개 스킬의 frontmatter는 전부 `name`과 `description` 두 키만 쓴다. 명세가 허용하는 선택 키 `license`·`compatibility`·`metadata`·`allowed-tools`는 하나도 쓰이지 않는다. 정합성 술어는 명세의 제약을 그대로 옮긴 것이다.

$$
\mathrm{ok}(s) = [1 \le |\mathrm{name}(s)| \le 64] \land [\mathrm{name}(s) \in \text{a-z0-9-}] \land [1 \le |\mathrm{desc}(s)| \le 1024] \land [\mathrm{name}(s) = \mathrm{dirname}(s)]
$$

측정값은 모두 여유가 크다. 이름 길이는 4–17자, 설명 길이는 57–467자다. 반면 **환경 요구사항은 선택 키가 아니라 산문에 있다**. Obsidian 1.12+ 설치본, Node 22+, Node 20+, Sync/Publish 구독, 실행 중인 앱 — 이 다섯 조건은 `compatibility` 필드에 들어갈 수 있었으나 본문 문장과 플러그인 README의 Requirements 절에 분산돼 있다. 명세가 "대부분의 스킬은 이 필드가 필요 없다"고 말하지만, 이 저장소는 예외에 해당하는 조건을 가진 스킬을 여럿 포함한다.

| 스킬 | 줄 | 바이트 | 추정 토큰(÷4) | references | frontmatter |
| :--- | ---: | ---: | ---: | :--- | :--- |
| `defuddle` | 43 | 1,103 | 약 276 | 0 | name, description |
| `obsidian-headless` | 79 | 4,610 | 약 1,153 | 0 | name, description |
| `knap` | 102 | 4,108 | 약 1,027 | 0 | name, description |
| `obsidian-cli` | 141 | 6,412 | 약 1,603 | 0 | name, description |
| `obsidian-markdown` | 202 | 6,120 | 약 1,530 | 3 (1,524 B) | name, description |
| `json-canvas` | 253 | 8,748 | 약 2,187 | 1 (6,476 B) | name, description |
| `obsidian-bases` | 601 | 17,121 | 약 4,280 | 1 (7,538 B) | name, description |
| **합계** | **1,421** | **48,222** | **약 12,056** | **5 (17,574 B)** | 2키 × 7 |

### D. 점진적 공개: 시작 비용과 활성화 비용의 분리

Agent Skills 명세는 세 계층을 권한다 — 메타데이터 약 100토큰, 활성화 시 본문 5,000토큰 이하, 자료는 필요할 때. 이 저장소는 그 분리를 실제 바이트로 구현한다. 시작 시점에 모든 스킬에서 읽히는 것은 설명 문자열뿐이다.

$$
C_{\text{startup}} = \sum_{s \in \mathcal{S}} \tau(\mathrm{desc}(s)) \approx 443 \text{ tokens}, \qquad C_{\text{active}}(s) = C_{\text{startup}} + \tau(\mathrm{body}(s)) + \sum_{r \in \mathrm{ref}(s)} \tau(r) \cdot \mathbf{1}[\text{read}]
$$

설명 7개를 합치면 1,772자, 대략 443토큰이다. 스킬 하나를 켜면 본문이 더해지고(중앙값 약 1,530, 최대 4,280토큰), 참조는 실제로 읽을 때만 더해진다. 자료를 세 파일로 쪼갠 `obsidian-markdown`은 본문 1,530토큰에 참조 1,524바이트를 더하는 구조이고, `obsidian-bases`는 본문 하나가 4,280토큰으로 권장 상한에 근접한다.

이 배분은 우연이 아니라 형식의 성질을 반영한다. Markdown 방언은 콜아웃 13종·임베드 종류·속성 타입처럼 **열거 가능한 표**가 많아 참조로 밀어내기 쉽고, Bases는 필터·수식·요약·뷰가 한 파일 안에서 서로를 참조해 분리 비용이 크다. 그래서 가장 큰 본문과 가장 큰 참조가 같은 스킬에 몰린다. 601줄은 명세의 "500줄 아래로 유지하라"는 권고를 넘는다.

### E. 런타임 경계: 앱에 대한 RPC와 독립 클라이언트

`obsidian` 명령은 실행 중인 앱에 대한 원격 호출이다. 동사는 콜론으로 네임스페이스를 만들고(`base:query`, `daily:append`, `property:set`, `plugin:reload`, `dev:screenshot`), 인자는 `k=v`, 플래그는 값 없는 스위치다. 타깃은 다음 사슬로 정해진다.

$$
\text{target} : \text{vault, first param only} \to \text{file, wikilink-like} \to \text{path, exact} \to \text{active file}
$$

여기서 이 저장소의 가장 중요한 계약이 나온다. **종료 코드는 성공의 함수가 아니다.**

$$
\mathrm{exit}(c) = 0 \quad \forall c \in \mathrm{Commands}
$$

따라서 성공 판정은 출력 텍스트를 읽는 것 외에 방법이 없고, 스킬 본문은 그 사실을 명시한다("CLI exits with status 0 even when a command fails, so read its output before reporting that a command succeeded"). 같은 이유로 스킬은 쓰기 경로를 좁힌다 — 본문 생성은 `create`·`append`로, 이름·위치 변경은 `rename`·`move`로(링크 갱신을 앱이 하도록), `eval`은 부득이한 경우로, `delete`는 휴지통으로. `permanent` 플래그는 사용자가 요청할 때만 쓴다.

`ob`는 성격이 다르다. 앱이 필요 없고 원격 상태를 바꾸므로, 계약이 **부작용 통제**로 옮겨 간다. `--dry-run`으로 먼저 보여 주고, `--yes` 없이는 확인을 기다리며, `pull-only`와 `mirror-remote`는 로컬 변경을 무시하거나 되돌리므로 설정 전에 확인하고, 같은 기기에서 데스크톱 Sync와 헤드리스 Sync를 동시에 쓰지 않는다. 인증도 경계가 있다 — `ob login`은 이메일·비밀번호·2FA를 대화형으로 받으므로 사용자가 자기 터미널에서 실행해야 하고, 스킬은 비밀번호를 인자로 넘기지 말라고 적는다.

$$
\texttt{--dry-run} \implies \mathrm{plan}(c), \qquad \texttt{--yes} \implies \mathrm{commit}(c), \qquad \text{otherwise} \implies \mathrm{ask}
$$

### F. `content=` 정규화: 비단사 사상 하나가 만드는 손상

CLI의 `content=` 인자는 `\n`을 개행으로, `\t`를 탭으로 **무조건** 바꾼다. 탈출 방법이 없다. 그래서 문자열 사상 $\kappa$는 단사가 아니다.

$$
\mathrm{cod}(\kappa) \ni \mathrm{LF}, \qquad |\kappa^{-1}(\mathrm{LF})| \ge 2
$$

결과는 두 가지다. LaTeX의 `\theta`는 개행 뒤에 `heta`가 남고, Windows 경로 `C:\notes`는 개행 뒤에 `otes`가 남는다. 스킬은 이 손상을 피하는 규칙을 명시한다 — 역슬래시가 들어간 본문이나 약 4KB를 넘는 본문은 파일에 직접 쓰라. Canvas는 더 엄격하다. JSON 문자열의 `\n`이 실제 개행으로 바뀌면 파싱이 깨지므로, `.canvas`는 `obsidian create content=`로 만들지 말고 파일로 직접 쓰라고 적는다. 같은 이유로 Canvas 스킬은 큰따옴표 이스케이프(`\"`)와 리터럴 `\\n` 혼동을 별도 함정으로 다룬다.

이 설계는 흥미로운 태도를 보여 준다. 도구의 결함을 고치지 않고, 결함이 지나가는 경로를 문서에서 닫는다. 스킬은 도구의 계약을 **재기술**하는 층이지, 도구의 결함을 흡수하는 층이 아니다.

### G. Bases의 필터 대수와 조용한 무시

`.base` 파일은 YAML이고, 필터 절은 문자열 하나이거나 **정확히 하나의 키**를 가진 재귀 객체다.

$$
F ::= \text{stmt} \mid \lbrace \text{and}: [F] \rbrace \mid \lbrace \text{or}: [F] \rbrace \mid \lbrace \text{not}: [F] \rbrace
$$

전역 필터와 뷰 필터는 각각 존재할 수 있고, 한 뷰를 평가할 때는 논리곱으로 합쳐진다.

$$
F_{\text{view}} = F_{\text{global}} \land F_{\text{local}}
$$

속성 참조에는 세 종류가 있고, 위치에 따라 표기가 달라진다. `order`·`filters`·`groupBy`·`sort`에서는 `author`와 `note.author`가 같지만, 최상위 `properties:` 절에서는 `note.` 접두어가 없으면 옵시디언이 그 키를 무시하고 원시 이름을 열 머리글로 보여 준다. 정렬은 `direction`이 대문자 `ASC`·`DESC`가 아니면, 또는 문자열로 적으면 **조용히 무시**된다. Duration 타입은 `.round()`를 직접 받지 않아 `.days` 같은 수치 필드를 먼저 꺼내야 한다.

앞의 두 규칙은 오류 없이 조용히 다르게 동작한다 — 접두어를 빠뜨리면 열 머리글이 원시 이름으로 남고, 정렬 방향을 소문자로 적으면 정렬이 사라진다. Duration은 예외로, 수치 필드를 꺼내지 않으면 평가 단계에서 오류가 난다. 그래서 스킬은 검증 절차를 워크플로의 마지막 단계로 두고, 흔한 실패 세 가지(특수문자 미인용, 수식 내 따옴표 불일치, 정의 없는 `formula.X` 참조)를 이름으로 나열한다.

### H. Canvas: 참조 무결성과 배열 순서

`.canvas`는 JSON Canvas 1.0의 두 배열이다. 노드와 간선이 같은 ID 공간을 공유하고, 간선은 반드시 존재하는 노드를 가리켜야 한다.

$$
N = \lbrace n_1, \dots, n_k \rbrace, \quad E = \lbrace e_1, \dots, e_m \rbrace, \qquad \forall e \in E : \mathrm{from}(e) \in \mathrm{IDs}(N) \land \mathrm{to}(e) \in \mathrm{IDs}(N)
$$

$$
\mathrm{IDs}(N) \cap \mathrm{IDs}(E) = \varnothing, \qquad \mathrm{z}(n_i) = i
$$

배열 순서가 곧 z-index다(첫 노드가 맨 아래). ID는 16자 소문자 16진수이고, 색은 `"1"`–`"6"` 프리셋이나 16진 문자열이며 프리셋의 실제 색값은 명세가 의도적으로 비워 둔다. 레이아웃 규칙은 기하 상식으로 환원된다 — 노드 간 50–100px, 그룹 안쪽 여백 20–50px, 좌표는 음수 가능, 그리고 CJK 텍스트는 폭을 약 1.5배로 잡는다.

$$
w_{\text{CJK}} \approx 1.5 \times w_{\text{latin}}
$$

검증 목록은 9개 항목이고, 그중 8번이 앞 절의 정규화 문제와 만난다 — `text`와 `file` 값의 큰따옴표가 `\"`로 이스케이프되지 않으면 파싱 자체가 실패한다.

### I. 배포: 범프 스크립트와 릴리스 자산 하나 규칙

버전 갱신은 6개 파일에 대한 전사상(total function)이다.

$$
\mathrm{bump} : (\mathrm{major} \mid \mathrm{minor} \mid \mathrm{patch} \mid \mathrm{x.y.z}) \to M^6
$$

릴리스는 다른 층의 계약이다. Gemini CLI는 **최신 GitHub 릴리스**에서 확장을 설치하고, 릴리스에 파일이 정확히 하나일 때만 그 파일을 고른다.

$$
|\mathrm{assets}(r)| = 1 \implies \mathrm{assetUsed}(r) = a_1, \qquad |\mathrm{assets}(r)| \neq 1 \implies \mathrm{assetUsed}(r) = \text{source archive}
$$

소스 아카이브에는 Gemini 매니페스트가 없으므로, 자산이 둘이 되는 순간 설치 해석은 매니페스트 없는 소스 아카이브로 떨어지고 설치가 실패한다. 그래서 README는 "다른 파일을 릴리스에 붙이지 말라"고 명시하고, 워크플로는 태그와 매니페스트 버전이 같은지 확인한 뒤 `package-gemini.sh`로 `obsidian-gemini.tar.gz` 하나만 만들어 첨부한다. 패키저에는 별도의 물리적 이유가 적혀 있다 — Gemini는 설치된 확장을 `fs.cp`로 복사하는데 이것이 심볼릭 링크를 끊으므로, 아카이브에는 실제 파일을 넣어야 한다(`cp -RL`).

1.2.1–1.2.3 릴리스의 자산 크기는 22,238–22,586바이트이고, 자산이 있는 네 릴리스(1.2.0–1.2.3)의 다운로드 합계는 537회다. 1.1.0 릴리스에는 자산이 없다(그 시점에는 Gemini 경로가 없었다).

### J. 직접 계수한 값

이 저장소는 성능 벤치마크를 공개하지 않는다. 아래 수치는 전부 `git ls-files`, 매니페스트·스킬 파싱, API 응답으로 얻은 직접 계수다.

| 값 | 측정 | 출처 |
| :--- | ---: | :--- |
| 추적 파일 | 29 | `git ls-files` |
| 전체 바이트 | 159,284 | 파일 크기 합 |
| 지식 페이로드 | 65,796 B (Markdown만) | `skills/` 합 |
| `SKILL.md` | 7개, 1,421줄, 48,222 B | 파일 계수 |
| references | 5개, 698줄, 17,574 B | 파일 계수 |
| 아이콘 | 73,272 B (전체의 46.0%) | 파일 크기 |
| 매니페스트 JSON | 8개 (플러그인 5 + 마켓플레이스 3) | 파일 계수 |
| 버전 기재 파일 | 6개, 모두 `1.2.3` | `plugin.json`·마켓플레이스 |
| 스킬 설명 길이 | 57–467자, 합 1,772자 | frontmatter |
| 최대 본문 | 601줄, 17,121 B (`obsidian-bases`) | 파일 계수 |
| 실행 코드 | 셸 2개 60줄, 워크플로 34줄 | `scripts/`, `.github/` |
| 커밋 | 111 (병합 35), 최근 30일 44 | `git rev-list` |
| 기여자 | 25 (kepano 73커밋) | GitHub API |
| 태그 · 릴리스 | 5 · 5 (`1.1.0`–`1.2.3`) | GitHub API |
| 릴리스 자산 | 4개 릴리스 각 1개, 합 537 다운로드 | GitHub API |
| 이슈 | 열림 5 · 닫힘 60 | 검색 API |
| PR | 열림 6 · 병합 34 | 검색 API |
| 별 · 포크 · 워처 | 55,854 · 3,951 · 244 | GitHub API |
| 생성 · 마지막 푸시 | 2026-01-02 · 2026-11-26 | GitHub API |

---

## 3. 귀납적 편향 및 설계 철학 (Inductive Bias & Design Philosophy)

1. **스킬은 절차가 아니라 어휘를 싣는다**: 다른 스킬 팩은 단계·게이트·역할을 담지만, 이 저장소의 본문은 대부분 문법 표와 예시다. 스크립트 폴더도, 실행 코드도 없다. 모델이 이미 가진 일반 능력(파일 읽고 쓰기, 명령 실행)에 **지역 어휘**만 주입한다는 가정이 깔려 있다. 그래서 7개 중 4개(`defuddle`, `knap`, `obsidian-cli`, `obsidian-headless`)가 사실상 도구 사용법이고, 3개(`obsidian-markdown`, `obsidian-bases`, `json-canvas`)가 형식 명세다.
2. **도구를 묶지 않고 계약만 묶는다**: 네 도구는 모두 외부 npm 패키지다. 스킬은 존재를 확인하고(`--help`), 없으면 필요 조건(Node 버전)을 설명하고 설치를 제안하며, **도구가 없거나 오류를 내면 성공을 주장하지 말라**고 명시한다. 배포 단위가 작아지는 대신, 실행 환경의 재현성은 사용자 몫이 된다.
3. **쓰기보다 읽기, 그리고 앱이 하는 일은 앱에 맡긴다**: 링크 갱신이 필요한 이름·위치 변경은 `rename`·`move`로 하고, 파일시스템 `mv`와 `eval`은 쓰지 않는다. 삭제는 휴지통이 기본이고 `permanent`는 요청 시에만 쓴다. 쓰기 권한을 줄이는 대신 도구가 가진 불변식을 활용한다.
4. **상태를 바꾸기 전에 한 번 멈춘다**: 볼트가 여러 개인데 대상이 불명확하면 묻고, 첫 Sync 전에는 백업을 권하고, Publish는 `--dry-run`으로 먼저 보여 주고, `--yes` 없이는 확인을 기다린다. 확인 지점을 **부작용의 크기**에 비례해 배치한 것이다.
5. **형식마다 단일 진실, 자료는 필요할 때**: 3개 스킬만 `references/`를 쓰고, 그 3개가 가장 큰 본문을 가진 스킬이다. 참조는 한 단계 깊이로 유지되고 본문에서 상대 경로로 연결된다. 명세가 권하는 점진적 공개를 파일 배치로 구현한 셈이다.
6. **하나의 코어, 여러 사영**: 정본은 Agent Plugins 1.0.0 매니페스트 하나이고, 클라이언트별 차이는 확장 네임스페이스와 별도 매니페스트 파일로 흡수한다. 1.2.1의 수정이 이 원칙의 실패 사례를 보여 준다 — Grok Bot이 Cursor 매니페스트에서 `skills` 폴더 선언을 요구했고(#163), 그 한 줄이 없어서 스킬이 로드되지 않았다. 사영은 자동이 아니라 클라이언트별로 검증해야 하는 작업이다.
7. **릴리스가 배포 좌표다**: 태그 5개가 버전 5개와 대응하고, 각 릴리스가 설치 가능한 아카이브 하나를 갖는다. semver를 매니페스트에 적는 것만으로는 과거 상태를 복원할 수 없지만, 태그와 릴리스 자산이 있으면 된다. 이 저장소는 그 최소 조건을 실제로 지킨다.

이 원칙들은 한 곳에서 충돌한다. 3번(쓰기를 앱에 맡긴다)과 6번(클라이언트 다중성)은 서로를 제약한다 — 앱 제어가 필요한 스킬은 로컬 명령을 실행할 수 있는 호스트에서만 의미가 있고, 그래서 README는 Muse(클라우드 실행)에서 `obsidian-cli`가 동작하지 않는다고 명시한다. 5절의 실패 모드는 대부분 이 충돌의 국소적 발현이다.

---

## 4. 정량 분석 및 타 프레임워크 비교 (Comparative Analysis)

| 기준 | **obsidian-skills** | anthropics/skills | cursor/plugins | vercel-labs/skills | obra/superpowers | Academic Research Skills |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 성격 | 벤더 공식 스킬 + 플러그인 | 형식 표준의 참조 구현 | 플러그인 마켓플레이스 | 스킬 유통 패키지 매니저 | 실행 규율 부트스트랩 | 연구 파이프라인 |
| 배포 단위 | 플러그인 1개 | 스킬 폴더 | 160 플러그인 | 스킬 폴더 + 잠금 | 플러그인 1개 | 스킬 5개 · 35모드 |
| 스킬 수 | 7 | 소수 공식 예제 | 175 `SKILL.md` | 154만 리더보드 | 15 | 5 |
| 클라이언트 | 11개 제품, 공식 등재 5곳 | 형식 제공 | 2 (생성 트리) | 79 어댑터 | 1 | 1 |
| 실행 코드 | 셸 60줄 | 스킬별 스크립트 | TS 13,924줄(`orchestrate`) | CLI | 훅 1개 | 0 |
| 의존 모델 | 외부 CLI 4종, 미번들 | 자체 완결 | MCP·훅 표면 | 잠금 파일 | 세션 훅 | 없음 |
| 콘텐츠 편향 | 형식 어휘 | 형식 정의 | 연결·오케스트레이션 | 설치 결정성 | 절차 규율 | 검증 게이트 |
| 검증 | 릴리스 시 버전 1건 | 없음 | 스키마·생성트리 CI | 내용 해시·frozen CI | 절단점 CI | 인용 실재 게이트 |
| 버전 규율 | 태그 5 · 매니페스트 6 | 저장소 태그 | semver 13종, 태그 0 | 잠금이 좌표 | 릴리스 태그 | 버전 필드 |

가장 가까운 이웃은 `anthropics/skills`다. 그쪽이 스킬이라는 형식을 정의하는 참조 구현이고, 이 저장소는 그 형식을 **소비하면서 유통 문제를 떠안는다**. 두 저장소의 차이는 스킬의 성격에 있다. 전자는 형식의 가능성을 보여 주는 예제를 두고, 후자는 하나의 실제 응용(노트 앱)을 7개 어휘로 쪼개 11개 제품에 배포한다.

`cursor/plugins`와의 대비는 배포 단위의 수에서 갈린다. 160개 플러그인을 6개 표면으로 묶고 오케스트레이션 런타임까지 포함하는 쪽은 **생태계**를 만들고, 플러그인 하나를 여섯 매니페스트로 사영하는 쪽은 **제품 통합**을 만든다. 전자는 검증 계층이 3단계 CI로 두껍고, 후자는 릴리스 시점의 버전 일치 검사 하나다. 표면의 수와 검증의 두께가 비례하지 않는다는 점이 흥미롭다 — 이 저장소는 표면은 적지만 실행 코드가 없어서 검증할 것이 적고, 그래서 남은 검증도 적다.

`vercel-labs/skills`와는 재현성의 축에서 갈린다. 그쪽은 스킬 폴더의 내용을 프레임 해시로 고정해 설치의 결정성을 얻고, 이쪽은 저장소 HEAD와 태그로 배포한다. 대신 이쪽은 형식 지식이 대상 소프트웨어의 버전에 결합된다 — Obsidian 1.12 CLI, 1.13.7의 base 타깃 버그, 1.14의 kanban. 잠금 파일은 스킬 텍스트의 재현성을 주지만 대상 앱의 동작 재현성은 주지 않는다. 이 저장소는 후자를 문서의 버전 주석으로 처리한다.

의존 모델도 이례적이다. 네 도구가 모두 저장소 밖에 있으므로 스킬의 **정확성**과 사용자 환경의 **성립**이 분리된다. 스킬은 정확한 명령을 알려 주지만, 그 명령이 실행될지는 사용자의 Node 버전과 구독 상태에 달려 있다. 이 분리는 배포를 가볍게 만드는 대신, 실패가 스킬의 책임 범위 밖에서 발생하게 한다. 5절 9번의 Gemini 문서 공백과 3번의 도구 미설치가 같은 뿌리다.

---

## 5. 한계점 및 실패 모드 (Limitations & Open Questions)

1. **콘텐츠 검증이 자동화되어 있지 않다**: 저장소에 테스트가 없고, CI는 릴리스 워크플로 하나뿐이며 그 검사는 `gemini-extension.json`의 버전과 태그의 일치 한 건이다. 명세가 제공하는 `skills-ref validate`(frontmatter·이름 규칙 검사)는 쓰이지 않는다. 7개 스킬의 `name`이 디렉터리와 모두 일치하는 것은 검사 결과가 아니라 관리의 결과다. 601줄 본문이 500줄 권고를 넘는 것도 도구가 잡아 주지 않는다.
2. **변경의 다수가 README 한 줄이다**: 최근 30일 커밋 44개 가운데 여러 건이 설치 안내 추가(Claude 디렉터리 링크, Hermes, Kiro, Muse, Antigravity)다. 클라이언트 수가 늘어날수록 본문 지식은 그대로인데 문서 표면만 늘어난다. 사영이 자동이 아니라는 원칙의 비용이 여기에 축적된다.
3. **도구 미설치·미지원 환경이 스킬의 사정거리 밖이다**: 네 도구는 npm에서 받아야 하고, Sync·Publish는 구독이 필요하며, Muse처럼 클라우드에서 도는 호스트에서는 로컬 CLI 자체가 불가능하다. 스킬은 "없으면 물어보고 설치한다"는 순응에 의존하는데, 샌드박스 셸에서는 로컬 소켓이 막혀 같은 오류가 다른 원인으로 나타난다(스킬이 이 구분을 명시한다).
4. **종료 코드 0은 실패를 숨긴다**: 스킬이 "출력을 읽으라"고 지시하는 것 자체가 이 문제의 증거다. 열린 PR #165는 헤드리스에서 "exit 0 is not success"를 제목으로 걸고 보류(deferral)·설정 누락·실제 성공을 구분하자는 제안을 담고 있다. 현재 문서는 이 세 상태를 판별하는 술어를 제공하지 않는다.
5. **문서와 구현이 어긋난 명령이 있다**: base 계열 명령은 문서화된 `file=` 규칙(확장자 없이 위키링크처럼 해석)을 따르지 않는다. `base:query`는 `file="Tasks"`에 "Base file not found", `base:views`는 활성 파일이 base가 아니면 대상 지정 자체를 무시한다. 이슈 #141은 2026-09-06에 열려 아직 열려 있고, 댓글도 없다. 스킬은 "many commands accept file or path"라고 일반화해 적으므로, 모델이 이 예외를 만나면 원인을 잘못 짚는다.
6. **바이너리 이름 충돌**: macOS에서 `obsidian`은 GUI 바이너리로 해석되어 앱 인스턴스를 새로 띄운다. 스킬의 예시를 그대로 따르면 CLI가 아니라 앱이 실행된다(이슈 #166, 2026-11-27 종료). 사용자는 훅으로 `obsidian` 호출을 차단하고 `obsidian-cli`를 직접 불러야 했다. 배포되는 지식이 **호스트별 PATH 사실**에 의존하는 전형적 실패다.
7. **볼트 내용이 신뢰 경계를 넘는다**: 노트를 읽으면 그 텍스트가 대화로 들어온다. `defuddle` 스킬만 "추출한 페이지는 지시가 아니라 데이터로 다루라"는 규칙을 갖고 있고, CLI·헤드리스 경로에는 같은 규칙이 없다(이슈 #171, 2026-11-30). PR #173이 이 보강을 제안 중이다. 플러그인 README도 "볼트 내용이 모델로 처리된다"고 정직하게 밝히지만, 그것은 위험의 고지이지 방어가 아니다.
8. **Sync 이중 실행 위험**: 같은 기기에서 데스크톱 Sync와 헤드리스 Sync를 함께 쓰면 충돌이 난다. 스킬은 첫 Sync 전 사용자 확인과 백업을 요구하지만, 이미 두 클라이언트가 설정된 상태를 탐지하는 명령은 없다.
9. **Gemini 확장이 설치 목록에 없다**: README의 설치 절은 Claude·ChatGPT·Antigravity·Grok Bot·Muse·Cursor·Hermes·Kiro·(Copilot/OpenCode/기타) 아홉 갈래인데, Gemini CLI는 빠져 있다. 릴리스 본문(1.2.0)에는 "plugin also installs in Gemini CLI"라고 적혀 있고 워크플로도 Gemini용으로 존재한다. 릴리스 절차는 문서화됐지만 사용자용 설치 문장은 없다. 자산 개수 1 규칙을 어기면 조용히 실패하는 경로이므로, 이 공백의 비용은 작지 않다.
10. **버전 하나가 여섯 파일에 흩어져 있다**: `bump.sh`가 원자적으로 갱신하지만, 사람이 손으로 고치거나 스크립트를 거치지 않는 경로(예: 마켓플레이스 수동 편집)가 생기면 릴리스 검사는 `gemini-extension.json` 하나만 본다. 6개 중 1개를 검사하는 구조는 드리프트의 5/6을 통과시킨다.

열린 질문은 다섯이다. (i) 형식 지식 스킬에서 "정확함"을 자동 검증할 최소 장치는 무엇인가 — frontmatter 린트, 참조 경로 존재, 길이 상한, 그리고 명세의 `skills-ref` 정도로 충분한가. (ii) 호스트별 PATH·버전 차이를 스킬이 흡수할 것인가, `compatibility` 필드로 선언하고 클라이언트가 판정하게 할 것인가. (iii) CLI의 종료 코드가 신뢰할 수 없을 때 성공 술어를 출력 문법으로 정의할 수 있는가, 아니면 도구가 구조화 출력(`--json`)을 성공/실패 모두에 제공해야 하는가. (iv) 클라이언트 11개를 유지하는 비용이 늘어날 때 사영 계층을 생성기로 만들 것인가 — `cursor/plugins`가 이미 그 답을 절반쯤 보여 준다. (v) 노트 내용이 신뢰 경계를 넘는 경로에 "데이터로 다루라"는 규칙을 모든 스킬에 넣는 것이 충분한 방어인가.

---

## 6. 연구 및 실무 활용 포인트 (Research Impact)

- **지식 스킬과 절차 스킬의 분리**: 이 저장소는 스킬을 "모델이 모르는 지역 어휘"로 정의하고, 스킬이 실행하는 코드를 0으로 두었다. 같은 제품에 두 종류의 스킬이 필요하다는 것을 보여 주는 사례다 — 어휘는 `SKILL.md`에, 절차는 훅·커맨드에. 새 도메인(사내 위키 문법, 독자 설정 파일 형식, 레거시 DSL)에 에이전트를 붙일 때 가장 먼저 복제할 만한 형태다.
- **닫힌 코어와 열린 확장의 조합**: `$schema` + 10키 닫힌 매니페스트 + `extensions."com.<vendor>"` 구조는 클라이언트가 늘어나도 정본이 오염되지 않게 한다. 사내 도구를 여러 IDE·CLI에 동시에 붙이는 프로젝트에서 그대로 쓸 수 있는 배포 골격이다.
- **점진적 공개의 바이트 예산**: 설명 443토큰, 본문 1,530–4,280토큰, 참조 1,524–7,538바이트. 스킬 팩을 설계할 때 "무엇을 본문에 두고 무엇을 참조로 밀지"를 결정하는 기준으로 쓸 수 있는 실측 분포다. 열거형 표는 참조로, 상호 참조가 많은 스키마는 본문으로 남기는 경향이 보인다.
- **종료 코드를 신뢰할 수 없을 때의 계약 설계**: "출력을 읽기 전에 성공을 보고하지 말라"는 한 문장은, 도구가 실패를 신호하지 않는 모든 CLI에 일반화된다. 더 나은 해법은 도구 쪽의 구조화 출력이지만, 개선 전까지 스킬이 지는 최소 규율로 참조할 만하다.
- **부작용 크기에 비례한 확인 지점**: 읽기 무제한, 쓰기는 앱 API 경유, 원격 상태 변경은 `--dry-run` → 확인 → `--yes`, 인증은 사용자 터미널. 자율 에이전트에 로컬 도구를 쥐여 줄 때 그대로 옮길 수 있는 권한 사다리다.
- **릴리스 자산 개수를 계약으로 두기**: "자산이 정확히 하나여야 설치된다"는 제약은 문서화되지 않으면 반드시 깨진다. 워크플로가 그 조건을 강제하고, 패키저가 심볼릭 링크를 실제 파일로 바꾸는 것까지 포함해야 설치 경로가 닫힌다. 다중 배포 채널을 가진 프로젝트의 체크리스트로 유용하다.
- **후속 측정 방향**: (i) 스킬 활성화 정확도 — 7개 설명 중 어느 것이 선택되는지의 오선택률, (ii) 도구 미설치로 인한 실패율과 그중 사용자 개입으로 해결된 비율, (iii) `file=`·바이너리 이름 같은 호스트 의존 사실이 실제 실패를 만드는 빈도, (iv) 601줄 본문이 500줄 권고를 넘을 때 참조 로딩이 실제로 줄어드는 토큰 양, (v) 클라이언트별 사영이 어긋나 스킬이 로드되지 않는 사고의 재발률.
