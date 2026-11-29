# 🧩 Craft Anything: Software Study as a Constrained Observation Problem — A Whitelisted Observation Set, a Content-Addressed Evidence Ledger, and a Contract-Bound Study → Build → Check Loop

- **Repository**: [storytold/craft-anything](https://github.com/storytold/craft-anything)
- **Stars**: ⭐ 45.5k+ (forks 8,996, created 2026-10-31, last commit 2026-11-29)
- **Category**: `Harness` / Clean-Room Software Reverse Engineering & Agent Rebuild Loop
- **Project**: ArtCraft 팀(storytold), 제품 사이트 https://getartcraft.com/
- **License / Runtime**: MIT OR Apache-2.0 / 순수 Rust. 최소 Rust 1.97, edition 2024, 워크스페이스 v0.6.1(early alpha). 크레이트 13개·앱 3개, `.rs` 파일 891개 약 329,500줄, `#[test]` 5,798개. 데스크톱(egui)·CLI·MCP 서버가 한 엔진을 공유하고, 그 일부가 WebAssembly로 브라우저에서 실행된다.
- **Key Themes**: 관측 집합의 화이트리스트(엔진 도구 311개 중 95개만 Clean room 허용), 내용 주소를 가진 evidence 레코드(정규 JSON의 SHA-256), 신뢰도·권위·커버리지를 분리한 관측 회계, `core_evidence_browse` 페이징의 출처 보존, 도구 ID 하나로 UI·CLI·MCP·에이전트를 묶는 단일 디스패치(103행 패리티 표), 그리고 "측정되지 않은 것은 통과시키지 않는" Check 술어

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

소프트웨어가 어떻게 동작하는지는 화면 위에 적혀 있지 않다. 관측되는 것은 실행 결과와 표면이고, 구조·상태 전이·의존성은 그 표면을 만든 잠재 변수다. 이 저장소는 그 간극을 "역공학 도구 모음"이 아니라 **관측의 허용 범위와 증거의 회계**로 다루고, 관측한 것을 다시 만들어 보게 하는 4단계 루프로 닫는다. 설계가 출발한 병목은 다섯이다.

1. **관측의 비대칭(Observation Asymmetry)**: 만드는 데 필요한 것과 볼 수 있는 것이 다르다. 웹사이트의 색·간격·타이포는 계산된 스타일에서 읽히지만, 서버가 만드는 상태와 권한은 읽히지 않는다. 자유도 높은 도구 모음은 "읽을 수 있는 것"과 "읽어서는 안 되는 것"을 구분하지 못한다.
2. **증거 신뢰도의 혼합(Mixed Provenance)**: 디스어셈블 결과, 결정론적 파생, 이름 규칙에 기반한 추측, 모델의 해석이 같은 채널로 나오면 읽는 쪽은 그 셋을 구분할 수 없다. 구분이 없으면 재현도 반박도 불가능하다.
3. **판정의 텍스트 의존(Text Judged by Text)**: 재구축물이 "비슷하다"는 판단을 산문으로 남기면, 반복 실행에서 같은 판정이 나온다는 보장이 없다. 판정은 타입이 있는 필드에서 읽혀야 한다.
4. **법·윤리 경계의 집행 지점(Where the Boundary Lives)**: 원본을 재구성할 때 코드·에셋 복사를 피하는 규칙은 문서의 권고가 아니라 실행 경로에서 거부되어야 한다. 그렇지 않으면 모델의 준수에 의존한다.
5. **표면의 중복(Surface Drift)**: 같은 기능을 데스크톱 UI, CLI, MCP, 내장 에이전트가 각자 구현하면 감사 지점이 네 곳으로 늘고, 그중 하나만 고쳐지는 드리프트가 생긴다.

응답은 네 층이다. **관측 집합**은 화이트리스트로 고정하고, **증거**는 내용 주소를 가진 레코드로 남기며, **실행 표면**은 도구 등록부 하나로 접고, **재구축**은 계약과 측정으로 채점한다. 이 네 층이 서로 독립적으로 쓰인다는 점이 실용적 강점이고, 동시에 각 층의 한계가 서로를 가리지 않는다는 점이 이 문서 4절의 주제다.

---

## 2. 아키텍처 및 수학적 정식화 (Architecture & Formulation)

워크스페이스는 L0부터 L6까지 7계층으로 나뉘고 `cargo xtask layers`가 그 방향을 강제한다. 아래는 계층별 실제 크기다(직접 계수).

| 계층 | 크레이트 | 파일 | 줄 | 하는 일 |
| :--- | :--- | ---: | ---: | :--- |
| L0 | `formats` | 382 | 80,127 | PE·ELF·Mach-O·APK·DEX·plist·ZIP·PyInstaller·SQLite 등 자체 파서 |
| L0 | `evidence` | 4 | 1,147 | 모든 도구가 반환하는 단일 결과 타입 |
| L1 | `disasm` | 27 | 11,011 | x86-64·AArch64·ARM32/Thumb·RISC-V 디스어셈블러와 의사 C 리프터 |
| L1 | `js` | 57 | 10,024 | 번들 분해, V8 인스펙터, Electron 퓨즈 |
| L2 | `analysis` | 44 | 15,578 | CFG·호출 그래프·값 추적 |
| L2 | `platform` | 21 | 8,487 | 프로세스·뮤텍스·정적 서버·업데이트 |
| L3 | `engines` | 25 | 14,778 | Ghidra·JADX·Frida·adb·CDP·gdb·rizin 어댑터 |
| L4 | `engine` | 118 | 77,961 | 세션·도구 등록부·워크스페이스·Clean room |
| L5 | `ai` | 84 | 50,657 | 재구축 워크플로, 코딩 에이전트 어댑터 |
| L5 | `mcp` | 3 | 1,975 | stdio JSON-RPC 서버 |
| L5 | `setup` | 19 | 4,280 | 설치·닥터·에이전트 앱 등록 |
| L6 | `ui-egui` | 55 | 36,515 | 데스크톱 UI(egui를 쓰는 유일한 크레이트) |

앱은 `craft-anything`(데스크톱, 2,073줄), `craft-anything-cli`(3,480줄), `craft-anything-web`(브라우저 뷰어, 435줄) 셋이고, `testkit`(8,760줄)이 테스트 헬퍼를 제공한다.

### A. 관측 집합: 화이트리스트가 경계를 만든다

도구 등록부 $R$은 유한한 도구 ID 집합이다. 각 도구 $t \in R$은 대상 $T$에서 관측 집합 $\rho_t(T)$을 낸다. 모드 $m \in \lbrace \text{clean}, \text{deep} \rbrace$는 $R$ 위의 허용 술어 $A_m$으로 정의된다.

$$
A_{\text{clean}} = \lbrace t \in R : \text{touchesTarget}(t) = 0 \rbrace, \qquad A_{\text{deep}} = R
$$

대상에서 도달 가능한 관측은 두 허용 집합의 합집합이다.

$$
\mathcal{O}_m(T) = \bigcup_{t \in A_m} \rho_t(T), \qquad A_{\text{clean}} \subset A_{\text{deep}} \Rightarrow \mathcal{O}_{\text{clean}}(T) \subset \mathcal{O}_{\text{deep}}(T)
$$

포함 관계는 도구 수준에서 성립하고, 실제 수치는 직접 세어 확인된다. 생성 문서 `docs/tools.md`는 엔진 도구 **311개**를 17개 툴셋으로 열거하며, `crates/engine/src/clean_room.rs`의 화이트리스트는 **116개 ID**를 담는다. 그중 엔진 도구가 95개이고, 나머지 21개는 AI·셋업 계층의 도구(재구축 제어 10, 프로젝트 빌더 선택 1, 자산 키 3, 모델 선택 4, `setup_*` 4)다. 따라서 엔진 도구 **216개가 Deep 전용**이고, 화이트리스트에 없는 새 도구는 등록 즉시 Deep 전용이 된다. 이 "새 도구는 기본적으로 거부"가 규칙의 핵심이다. Clean room은 기본값이고 Deep은 옵트인이다.

화이트리스트가 통과시키는 것은 세 부류다. 첫째, 대상을 전혀 건드리지 않는 도구(세션·증거·질문·프로젝트·설정·엔진 관리·빌더 자신의 폴더). 둘째, 방문자처럼 밖에서 보는 도구(웹사이트 스크린샷과 계산된 레이아웃, 앱 창 그림, 화면의 컨트롤, 녹화된 실행, 폰 화면). 셋째, 대상이 아닌 산출물을 만드는 도구(생성 이미지·3D 모델, 스크립트 형식 검사).

웹 캡처에서 이 경계는 **투영**으로 구현된다. 원시 설계도 $B$와 HTML $h$를 만들고, Clean room이면 출력을 $\pi(B)$로 바꾸고 $h := \varnothing$으로 둔다. $\pi$는 최상위 키 4개(`meta`, `breakpoints`, `unreadable_stylesheets`, `health`)를 지우고, 아웃라인 항목마다 `class`와 `id`를 지우며, `src`·`href`·폼 `action`에서 질의 문자열과 프래그먼트를 절단한다. 남는 것은 방문자가 실제로 본 것이다. 클래스명과 ID는 마크업이지 방문자의 시야가 아니고, 질의 문자열은 토큰을 실을 수 있다.

거부도 계약이다. 막힌 도구는 `FeatureMissing` 오류와 함께 `details.reason = "clean_room"`을 남기고, 해제 방법(`settings_set deep_mode true`, `--deep`)을 문구로 돌려준다. 그래서 클라이언트는 오류를 읽고 Deep 전환을 제안할 수 있다.

### B. 증거 레코드: 내용 주소와 출처 DAG

모든 도구의 반환은 하나의 레코드 타입이다.

$$
e = (s, \text{op}, p, r, c, a, \varepsilon, L, \kappa, \ell, \text{links})
$$

$s$는 대상(종류·SHA-256·표시 이름), $\text{op}$는 도구 ID, $p$는 매개변수, $r$은 결과, $c$는 신뢰도, $a$는 권위, $\varepsilon$은 환경(Clean room 여부·엔진 ID·호스트·강제 언어), $L$은 한계 목록, $\kappa$는 커버리지, $\ell$은 위치, `links`는 이 레코드가 파생된 부모 ID들이다.

식별자는 내용의 해시다. 표시 전용 필드와 대상 표시 이름만 제외하고, 남은 필드를 정규 JSON으로 만든 뒤 SHA-256을 취해 `ev_` 접두사를 붙인다.

$$
\text{id}(e) = \mathrm{SHA256}\left( \mathrm{canon}\left( e \setminus D \right) \right), \qquad D = \lbrace \text{id}, \text{summary}, \text{flags}, \text{name} \rbrace
$$

$D$는 표시 전용 필드 집합이다. `id`와 `summary`, 표시 전용 부울 플래그, 그리고 대상 표시 이름이 여기 들어가고, `canon`은 키 정렬과 공백 제거를 거친 정규 JSON이다. 결과는 세 가지다. 같은 관측은 언제나 같은 ID를 가지므로 중복 제거가 공짜다. 레코드를 한 글자라도 고치면 `verify()`가 거짓이 되고, 인라인으로 넘어온 레코드가 ID와 다르면 `EvidenceHashMismatch`로 거부된다. 그리고 `summary`가 ID 밖에 있으므로 사람용 문장을 다듬어도 신원이 바뀌지 않는다.

`links`는 순환 없는 출처 그래프를 만든다. 부모는 자식보다 먼저 존재해야 하므로 엣지는 시간 순서를 따르고, 파생 레코드는 자기가 무엇에서 나왔는지 스스로 말한다.

신뢰도는 사슬이 아니라 격자다. $c \in \lbrace \text{Observed}, \text{Derived}, \text{Inferred} \rbrace$이고, 권위는 $a \in \lbrace \text{OriginalFiles}, \text{OurRun}, \text{EarlierRecord}, \text{OutsideService}, \text{Reasoning} \rbrace$다. 화면 문구도 이 값에서 파생된다. `Observed`는 "Seen it", `Derived`는 "Worked it out", `Inferred`는 "Best guess"다. 두 축을 분리한 덕분에 "패시브 캡처로 관측한 웹 요청"(`Observed` + `EarlierRecord`)과 "모델이 정리한 해석"(`Inferred` + `Reasoning`)이 같은 문장 안에서 구분된다.

엔진 교체가 이 설계의 시험대다. Deep 모드에서 Ghidra가 설치되어 있으면 `native_function_pseudocode`라는 같은 ID가 Ghidra의 결과를 돌려주고, 레코드에는 `environment.engine = "ghidra"`, $c = \text{Derived}$, 한계 `deep_engine`이 함께 남는다. Ghidra가 프로그램을 다른 기저에 적재했으면 `engine_rebased` 한계와 함께 두 주소 체계를 병기한다. 실패하거나 설치되어 있지 않으면 내장 리프터로 돌아가고, 그 경로는 바뀌지 않는다. Deep 모드가 켜져 있었는데 Ghidra를 쓰지 못했을 때는 그 이유도 한계 코드와 요약 문장으로 함께 남는다. 즉 **도구 이름은 관측의 의미를 고정하고, 엔진은 레코드의 필드로 기록된다**. 같은 ID가 다른 신뢰도를 낼 수 있다는 사실을 숨기지 않는 쪽이, ID를 엔진마다 쪼개는 쪽보다 감사에 유리하다.

### C. 커버리지와 페이징: 확실성은 페이지를 넘어도 늘지 않는다

커버리지는 기본값이 `Unknown`인 삼상태와 세 수로 표현된다.

$$
\kappa = (\text{status}, n_{\text{examined}}, n_{\text{total}}, o_{\text{next}}), \qquad \text{status} \in \lbrace \text{Complete}, \text{Partial}, \text{Unknown} \rbrace
$$

한 페이지를 자를 때의 규칙은 하나다. $o$에서 시작해 $n$개를 보여줄 때 끝이 $o + n$이고, 그 값이 전체 이상이면 `Complete`에 다음 오프셋이 없고, 아니면 `Partial`에 다음 오프셋이 끝값이다.

$$
o + n \geq N \Rightarrow \kappa = (\text{Complete}, n, N, \bot), \qquad o + n < N \Rightarrow \kappa = (\text{Partial}, n, N, o + n)
$$

큰 결과는 요약 먼저(summary-first)로 나간다. 모든 도구가 `detail: summary | complete`를 받고, `summary`는 전체 레코드를 세션 원장에 **보존한 채** 한 줄 요약, 개수, `summary_view`(결과를 뺀 투영과 결과가 가진 리스트 이름·길이 표), `saved_evidence`, `continue_with: core_evidence_browse`만 돌려준다. 이어서 읽는 도구는 다섯 가지 뷰를 가진다.

| 뷰 | 매개변수 | 반환 |
| :--- | :--- | :--- |
| `summary` | — | 결과를 뺀 투영과 리스트 색인 |
| `part` | 이름 | 최상위(또는 4단계 아래) 한 갈래 |
| `row` | 리스트, 인덱스 또는 이름·주소·ID | 한 행 |
| `rows` | 리스트, offset, limit, matching, fields | 조건에 맞는 행의 페이지와 `next_offset` |
| `function_part` | 이름, offset, limit | 함수 도사의 한 갈래(의사 C·어셈블리·기본 블록 등) |

페이징 호출도 하나의 evidence 레코드다. 자식은 `link(parent)`를 갖고, 부모의 $c$와 $a$를 **그대로** 물려받는다. 따라서 페이지를 아무리 많이 넘겨도 신뢰도가 올라가지 않고, 첫 페이지의 `Partial` 표시가 마지막 페이지에서 사라질 뿐이다. "확실성은 페이징에 대해 단조"라는 성질이 읽는 쪽의 오해를 막는다.

전송 계층에도 예산이 있다. MCP 응답 한 줄의 기본 상한은 8 MiB이고, Claude Code에게는 80 KiB를 준다. 후자는 결과가 텍스트와 `structuredContent`로 두 번 실리고, Claude Code 자체의 도구 출력 상한이 대략 25k 토큰이기 때문이다. 예산을 넘는 응답은 잘라서 보내지 않는다. 원장을 가리키는 `over_limit` 오류로 접히고, 클라이언트는 `evidence://<id>` 리소스로 다시 읽는다. 프레임은 줄어들어도 레코드는 줄어들지 않는다.

### D. 단일 등록부: 네 표면, 하나의 도구 ID

앱·CLI·MCP·내장 에이전트는 같은 등록부를 호출한다. 호출자만 다르다($\text{caller} \in \lbrace \text{Ui}, \text{Cli}, \text{Mcp}, \text{Agent}, \text{Builder} \rbrace$). CLI는 도구 ID의 케밥 표기를 그대로 하위 명령으로 받고(`craft-anything-cli web-page-capture`), MCP는 같은 ID를 도구 이름으로 쓴다.

이 동등성은 문서가 아니라 테스트로 유지된다. `crates/ui-egui/tests/headless_parity.rs`의 표는 앱의 모든 동작을 행으로 나열하고, 각 행에 헤드리스 대응물을 적는다. 직접 센 결과는 **103행**이며, 57행은 도구, 31행은 CLI 명령, 1행은 아직 도구가 없는 대기, 14행은 화면 전용이다. 테스트는 네 가지를 검사한다. 표에 적힌 도구가 모두 등록되어 있는지, CLI 명령과 플래그가 실제로 존재하는지, 대기 중이던 도구가 생겼는데 행이 옮겨지지 않았는지, 그리고 `CraftApp`의 `&mut self` 메서드가 표나 배관 목록에 반드시 있는지. 마지막 항목이 핵심이다. 새 화면 기능이 표를 거치지 않고 들어올 수 없다.

부수효과도 선언된 비트 벡터다. 11개 비트 중에서 힌트가 파생된다.

$$
\text{readOnly}(e) \Leftrightarrow e \setminus \lbrace I \rbrace = \varnothing
$$

$$
\text{destructive}(e) \Leftrightarrow e \cap \lbrace D, X, V \rbrace \neq \varnothing
$$

$$
\text{consent}(e) \Leftrightarrow e \cap \lbrace X, V \rbrace \neq \varnothing
$$

$I$는 `IDEMPOTENT`, $D$는 `MAY_DISCARD_DATA`, $X$는 `EXECUTES_FOREIGN_CODE`, $V$는 `MUTATES_DEVICE` 비트다. 그래서 "이 도구는 읽기 전용"이라는 문장은 도구가 스스로 쓰는 광고가 아니라, 비트 하나에서 결정론적으로 계산되는 값이다. MCP 클라이언트의 주석(`readOnlyHint`, `destructiveHint`, `openWorldHint`)도 같은 함수의 출력이다.

MCP 서버는 문맥 예산도 같은 원리로 다룬다. 시작 시 노출되는 것은 37개 도구의 Core 툴셋이고, 클라이언트가 `enable_toolset` 메타 도구로 필요한 툴셋을 켜면 `notifications/tools/list_changed`가 나간다. `--all-tools`는 전부 노출한다.

### E. Study → Build → Check → Ready: 계약이 붙은 루프

한 프로젝트는 폴더 하나이고, 폴더 구조가 상태 기계다. `craft.json`(요청·대상·상태·이력), `capture/`(대상에서 기록한 것), `app/`(빌더가 만든 프로젝트), `checks/`(회차별 비교), `investigation.cany/`(증거), `inbox/`(사람에게 온 질문과 승인)다.

| 단계 | 하는 일 | 산출물 |
| :--- | :--- | :--- |
| Study | 웹이면 전용 브라우저로 폭별 전체 스크린샷·계산된 스타일·레이아웃 아웃라인·폼 개요·링크·에셋을 캡처하고, 같은 사이트의 다른 페이지를 최대 `max_pages`개까지 1단계 더 따라간다. 로컬이면 트리아지와 (Deep에서) 프로그램 분석을 건다 | `capture/` |
| Build | 코딩 에이전트가 `app/`에서 작업한다. 우리 MCP 서버가 도구를 제공하고, `app/` 밖의 편집과 낯선 명령은 승인 도구를 거친다 | `app/` |
| Check | 웹이면 `app/dist`를 루프백에 띄워 **같은 방식으로** 캡처하고 폭별로 비교한다. 게임·앱이면 빌드 성공과 자체 시험, 스크린샷 유사도 | `checks/round-N/` |
| Ready | 결과를 열거나 실행하고, 변경 요청을 받아 다음 회차로 간다 | — |

웹 비교 지표는 두 개다. 레이아웃 유사도는 16×16 픽셀 타일의 평균 색이 일치하는 비율이고, 지각 유사도는 밝기 채널의 평균 SSIM이다.

$$
L = \frac{1}{|\mathcal{T}|} \sum_{\tau \in \mathcal{T}} \mathbf{1}\left[ \lVert \mu_B(\tau) - \mu_O(\tau) \rVert_{\infty} \leq \delta \right], \qquad S = \frac{1}{|\mathcal{T}|} \sum_{\tau \in \mathcal{T}} \mathrm{SSIM}\left( Y_B(\tau), Y_O(\tau) \right)
$$

두 그림의 높이가 거의 같지 않으므로 공통 영역만 잘라 비교하고, 스스로 변하는 부분(캐러셀·비디오·애니메이션)은 캡처 단계에서 같은 폭을 잠시 뒤에 한 번 더 찍어 흰 사각형 마스크(`noise-<width>.png`)로 남긴 뒤 두 지표 모두에서 제외한다. 기본 폭은 데스크톱·태블릿·폰의 1440·768·390 세 개이고, 최대 4개까지 설정할 수 있다.

준비 여부는 산문이 아니라 술어다.

$$
\mathrm{good}(c, \theta) \Leftrightarrow c.\text{passed} \wedge |c.\text{unknowns}| = 0 \wedge \forall k \in c.\text{claims} : k.\text{passed} \wedge \left( c.\text{sim} = \bot \vee c.\text{sim} \geq \theta_c \right)
$$

세 항이 각각 다른 실패를 막는다. `passed`는 빌드·서빙이 실제로 됐는지, `unknowns`는 "비교하려 했지만 하지 못한 것"의 목록이 비었는지(측정 누락은 유사도로 계산되지 않는다), `claims`는 각 주장의 개별 통과다. 하나의 클레임이 실패하면 나머지가 아무리 비슷해도 준비가 아니다. 기본 임계값은 90점이고, 회차 상한은 앱 6회·CLI 2회다. 회차가 끝나거나 임계값에 닿으면 루프가 닫힌다.

게임 쪽은 오라클을 반대로 둔다. 브리프는 빌드에게 `--self-test <file.json>` 옵션을 요구하고, 보고 형식은 `{"version": 1, "steps": [{"step": "move", "passed": true, "detail": "…"}]}`다. 코어 루프는 이동·주요 행동·HUD 세 단계이고, 하나라도 통과하지 못하거나 아예 시험되지 않았으면 "not tested"로 실패한다. 판정 장치를 밖에 두는 대신 산출물 안에 계약으로 심는 방식이다. 이 선택의 대가가 4절의 첫 항목이다.

### F. 귀납적 편향: 이 설계가 전제하는 것

- **관측 가능성**: 밖에서 보이는 행동이 재구성에 충분하다고 가정한다. 서버 측 로직, 라이선스 검사, 안티치트, 원격 설정은 이 가정 밖이고, 저장소도 "DRM·로그인·안티치트를 우회하지 않는다"고 명시한다.
- **동일성 = 지각적 유사도**: 타일 일치율과 평균 SSIM이 사용자가 느끼는 "같음"과 단조라고 가정한다. 90점은 경험적 임계값이며, 정적 스크린샷 한 장으로 만족시킬 수 있는 지표라는 점은 구조적 약점이다.
- **도구 경계 = 능력 경계**: 화이트리스트가 읽기를 막는다는 가정은 이 프로세스가 실행하는 도구에만 성립한다. 에이전트가 자기 도구로 같은 파일을 읽는 경로는 별도로 막아야 하고, 저장소도 이를 문서에 적는다.
- **계약 준수**: 빌더가 자체 시험을 성실히 구현한다고 가정한다. 얕은 시험은 통과하지만, 시험이 없다는 사실은 통과로 처리되지 않는다.
- **텍스트 비의존 판정**: 준비 여부는 타입 필드만 읽으므로 대상에서 온 텍스트가 판정을 바꾸지 못한다. 다만 빌더의 코드 작성은 여전히 텍스트를 따르므로, 이 불변성은 판정 계층에 한정된다.
- **단일 스택 가정**: 기본 스택과 툴체인 표(`stacks.toml`, `toolchains.toml`)가 "흔한 구성"을 대표한다고 가정한다. 표에 없는 구성은 빌드 성공만으로 채점된다.

---

## 3. 구조적 비교 (Comparative Positioning)

| 항목 | 일반 코딩 에이전트 | CLI-Anything | agent-browser | rea-video | Craft Anything |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 목표 산출물 | 저장소 수정 | GUI의 상태 있는 CLI | 브라우저 조작 | 영상 제작 방식 역설계 | **새 프로젝트**와 그 근거 |
| 관측 표면 | 파일·테스트 | 실제 바이너리 렌더 | CDP·접근성 트리 | 96px 썸네일 픽셀 불변량 | 화이트리스트 도구 116개 |
| 증거 단위 | 대화 로그 | 도구 응답 JSON | 참조·스냅샷 | 샷별 특징 벡터 | SHA-256 내용 주소 레코드 |
| 판정 | 테스트 통과 | 4계층 검증 | `--json` 스키마 | 가중 기하 평균·그룹 2단 | 3폭 유사도 + 클레임 + 공백 목록 |
| 경계 집행 위치 | 사용자 승인 | 백엔드 게이트 | 도메인 허용목록 | 해당 없음 | **도구 허용 집합 + 승인 도구** |
| 재사용 단위 | 스킬·프롬프트 | 69개 pip 패키지 | 160개 MCP 도구 | 5계층 VIDEO.md | 311개 도구 × 4표면 |

가장 가까운 이웃은 `JuneYaooo/rea-video`다. 둘 다 **측정과 판단을 분리**하고, 측정 불가 항목을 0으로 두며, 읽는 쪽의 판단을 데이터 구조로 강제한다. 차이는 판단의 대상이다. rea-video는 영상 한 편의 제작 방식을 11개 라벨로 접고, Craft Anything은 산출물 자체를 판정한다. 그래서 전자는 "이 영상은 어떻게 만들어졌나"의 확률을 남기고, 후자는 "이 빌드는 무엇이 아직 다른가"의 목록을 남긴다.

`HKUDS/CLI-Anything`과는 표면의 방향이 반대다. CLI-Anything은 소프트웨어를 에이전트가 쓸 수 있는 CLI로 **리프팅**하고, Craft Anything은 소프트웨어를 관측해 **다시 만든다**. 계약이라는 발상은 공유한다. 전자가 6튜플 $H=(S,C,I,R,V,D)$로 인터페이스를 규정한다면, 후자는 evidence 레코드의 정규화된 필드 집합으로 관측을 규정하고, 게임 브리프의 `--self-test` JSON 스키마로 산출물의 시험 의무까지 규정한다.

`vercel-labs/agent-browser`는 한 도구(브라우저)의 **실행 경계**를 명령마다 실리는 계약으로 만든다. Craft Anything은 경계를 도구 집합 수준에 두고 대상 전반(프로그램·앱·웹·폰·펌웨어)에 적용한다. 반대로 agent-browser가 참조 정체성과 fail-closed 로딩으로 얻는 결정론을, 이 저장소는 도구 허용 집합과 결정론적 파서로 얻는다. 두 설계 모두 "모델이 규칙을 지키기를 바라지 않는다"는 원칙을 공유하지만, 지키게 하는 수단이 다르다: 전자는 실행 프로토콜, 후자는 실행할 수 있는 동작의 목록이다.

일반 코딩 에이전트와 비교할 때 이 저장소가 파는 것은 코드를 쓰는 능력이 아니다. 그 능력은 빌려 온다(Claude Code를 비롯한 16개 에이전트 CLI를 인식하고, 그중 10개를 ACP로 연결한다). 대신 파는 것은 **무엇을 관측했는지의 회계**와 **그 관측을 다시 만들었는지의 채점**이다. 그래서 빌더가 바뀌어도 산출물의 신뢰도 구조는 그대로 남는다.

---

## 4. 한계점 및 실패 모드 (Limitations & Trade-offs)

1. **Clean room은 샌드박스가 아니다**: 저장소가 직접 밝힌다. Clean room은 "이 앱이 제공하고 거부하는 도구"에 대한 규칙이고 운영체제 격리가 아니다. 빌더는 사용자의 권한으로 실행되며, 어떤 에이전트의 어떤 도구를 거부할 수 있는지는 에이전트마다 다르다. Claude Code의 채팅·질문에서는 `--disallowedTools`로 자체 파일 도구를 막지만, 다른 에이전트의 채팅은 각자의 샌드박스에 맡긴다. 승인 도구도 벽이 아니다. `commands: allow`는 빌더를 신뢰한다는 뜻이고, 빌더가 임의 명령을 실행할 수 있으면 같은 파일을 다른 경로로 바꿀 수 있다. 저장소는 이 점을 "기준을 올릴 뿐 벽은 아니다"라고 적는다.
2. **검증 커버리지가 고르지 않다**: `docs/tool-status.md`의 2026-10-16 감사 표는 208행으로, 검증 134·부분 11·수정 11·미검증 52다. 미검증은 장치나 엔진이 없어서 생긴다. adb 23개(장치 미연결), Frida 9개(미설치), 런타임 5개(외부 코드 실행)가 대부분이다. 이 표는 이 커밋의 생성 목록 311개보다 범위가 좁아, "도구가 있다"와 "도구가 검증됐다"의 간극이 수치로 남아 있다. README의 Status도 "일부 엔진 도구는 대역으로만 시험했다"고 적는다.
3. **문서 수치가 서로 다르다**: README는 "320개 도구(엔진 300 + AI·셋업 20)"라고 쓰지만, 이 커밋의 생성 문서는 엔진 311개를 열거하고 AI·셋업 계층이 21개를 더 등록해 합이 332가 된다. 차이 12는 README의 엔진 수치가 뒤처진 결과로 보이나(추정), 저장소 안에서 확인되지 않는다. 규모를 수치로 파는 프로젝트에서 이런 드리프트는 감사 가능성의 비용이다.
4. **빌더 통합의 미검증 영역**: Claude Code가 1순위이고 문서도 가장 상세하지만, Codex 어댑터는 "실제 설치에서 아직 검증되지 않았다"고 명시된다. Kimi Code CLI는 라이브 실행 전이고, API 키 기반 빌드는 "만들어졌으나 라이브 실행 전"이다. ACP 에이전트 중 라이브 실행이 확인된 것은 Maki와 Devin이다. Flatpak 빌드에서는 홈 폴더 쓰기 제약 때문에 Claude Code의 세션 폴더를 앱 데이터 폴더로 돌려야 했고(#506), 이 역시 실제 Flatpak에서 확인되지 않았다.
5. **판정 지표의 게이밍 가능성**: 게임 판정은 빌더가 구현한 자체 시험에 의존하므로, 시험을 얕게 쓰면 통과한다. 웹의 타일 유사도는 정적 스크린샷으로 만족시킬 수 있고, 애니메이션·스크롤·상호작용은 마스크로 빠진다. `unknowns`가 fail-closed인 것은 "측정하려던 것"에만 적용되고, "측정하기로 하지 않은 것"은 목록에 오르지 않는다.
6. **Clean room의 정보 손실은 법적 경계이지 정보 경계가 아니다**: `class`·`id`·`meta`·중단점·질의 문자열을 지워도, 스크린샷과 렌더된 텍스트, 그리고 색·글꼴·간격의 히스토그램은 원본 디자인의 지문을 그대로 담는다. 경계는 "코드와 에셋을 복사하지 않는다"는 규범을 집행하는 장치이고, 재구성물이 원본과 구별 불가능해지는 것을 막지는 않는다.
7. **빌드 재현성의 외부 의존**: 최소 Rust 1.97과 edition 2024, 그리고 `storytold/craft-libs`를 단일 `rev`로 고정한 git 의존이 빌드의 전제다. `rev` 이동이 별도 PR로 관리되는 규율은 재현성을 지키지만, 저장소 밖 의존이 하나 더 늘어난다. 리눅스 데스크톱은 X11·Wayland·GTK 헤더를 요구하고, Flatpak은 브라우저를 띄울 수 없어 웹 학습 경로가 막힌다.
8. **규모와 초기 단계**: 329,000줄 규모의 워크스페이스를 매 회차 빌드·검사하는 비용은 사용자 몫이다. 회차 상한(앱 6회)과 "프로젝트당 동시 빌드 2개"는 자원 보호이자, Anthropic 약관의 "통상적 개인 사용" 가정에 맞춘 안전장치다. 저장소 스스로 early alpha라 밝히고, 관리형 티어는 다음 계획으로 남겨 둔다.

---

## 5. 연구 및 실무 활용 포인트 (Research Impact)

- **관측 회계(observation accounting)를 하네스의 1급 시민으로**: 대부분의 에이전트 하네스는 "무엇을 했는지"를 대화 로그로 남긴다. 여기서는 "무엇을 관측했고, 얼마나 확실하며, 무엇을 보지 못했는지"를 내용 주소가 붙은 레코드로 남긴다. 이 구조는 재현·감사·캐시를 동시에 얻는다. 같은 관측은 같은 ID이므로 재실행 없이 재사용되고, 편집은 해시 불일치로 드러나며, 부모 링크로 파생 관계를 역추적할 수 있다.
- **화이트리스트를 능력 계약으로**: "새 도구는 등록 즉시 거부되고, 허용 목록에 올릴 때만 밝은 쪽으로 이동한다"는 규칙은 모델·프롬프트와 독립적인 안전 장치다. 같은 패턴은 데이터 파이프라인(새 소스는 기본 비활성), 평가 하네스(새 지표는 기본 미채점), 에이전트 도구 세트에 그대로 옮길 수 있다.
- **판정 장치를 산출물 안에 심는 계약**: 게임의 `--self-test`는 "측정할 수 없는 것은 측정 가능하게 만들어라"의 구현이다. 이 발상은 벤치마크 설계로 확장된다. 산출물이 스스로 보고해야 하는 술어(빌드 성공, 코어 루프 통과, 접근성 하한)를 계약으로 두면, 외부 오라클 없이도 채점이 가능하고 실패 지점이 산출물 안으로 이동한다. 대가는 얕은 자기 보고이며, 그 대가는 별도의 홀드아웃 측정으로만 줄일 수 있다.
- **단일 ID 아래의 엔진 교체**: 같은 `native_function_pseudocode`가 내장 리프터와 Ghidra를 오가고, 신뢰도와 엔진 ID를 레코드에 남기는 설계는 "도구 이름이 의미를 고정하고 구현이 바뀌어도 감사 가능하게" 만드는 실용 패턴이다. 도구를 구현별로 쪼개는 흔한 방식보다, 소비자(에이전트·UI·리포트)의 코드를 안정적으로 유지한다.
- **재구축을 평가 과제로**: 이 저장소에는 과업 수준 벤치마크가 없다. "관측 → 재구축 → 채점"은 좋은 평가 과제의 형태다(입력이 공개 대상, 출력이 코드, 채점이 측정 가능). 후속 연구 방향은 (i) 재구축 채점의 홀드아웃 지표(정적 유사도가 아닌 상호작용·상태 전이), (ii) 관측 집합 크기와 재구성 품질의 관계 곡선, (iii) 클레임 계약의 자기 보고 편향 측정, (iv) 에이전트별 하네스 차이가 재구축 품질에 미치는 영향, (v) 대상 종류(웹·앱·게임)별 최소 충분 관측 집합의 정량화다.
- **포크 지점이 계약으로 정리되어 있다**: 새 대상 종류는 `TargetKind`, 새 판정은 `Check`, 새 스택은 `stacks.toml` 한 행, 새 에이전트는 `AgentAdapter` 한 개다. 연구용으로 변형할 때 어디를 건드려야 하는지가 문서 한 표에 정리되어 있다는 점은, 이 저장소를 "읽는 대상"에서 "실험대"로 바꿀 때의 실질적 이점이다.
