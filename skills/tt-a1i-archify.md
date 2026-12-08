# 🗺️ archify: Delivery as a Transaction — A Typed JSON IR for Ten Diagram Types, Nine Static Checks Plus a Real-Browser Gate, and the Last-Good Artifact That Survives a Failed Render

- **Repository**: [tt-a1i/archify](https://github.com/tt-a1i/archify)
- **Stars**: ⭐ 105,831 (forks 7,321, watchers 247, open issues 373, created 2026-04-15, last push 2026-12-08)
- **Category**: `Skills` / Diagram Authoring Skill & Artifact Delivery Contract
- **Project**: tt-a1i (individual maintainer; Archify author is a Devin Ambassador); homepage [archify.si](https://archify.si); distribution through the `skills` installer (`npx skills add https://archify.si`), a bundled `archify-pr` companion, an `archify.zip` for Claude.ai upload, and community integrations for DeepSeek Harness and Hermes Agent
- **License / Runtime**: Apache-2.0 (historical MIT grants retained in `NOTICE` and `LICENSE-MIT`) / Node `>=18`; the skill has **no runtime npm dependency** (CLI imports only `node:crypto`, `node:fs`, `node:os`, `node:path`, `node:url`; `ajv` and `simple-icons` are dev-time only, and validators and brand marks are compiled into checked-in generated bundles); Chrome, Chromium or Edge is required for the browser gate and for video export; the artifact is one self-contained offline HTML file, and version 3.3.5 shipped on 2026-12-06 with 31 releases
- **Key Themes**: a typed JSON intermediate representation over ten diagram types plus a four-style Explainer, a conjunctive gate chain from schema to layout to nine artifact checks to provenance to a real browser, composition quality expressed as numeric thresholds, delivery as a transaction with a directory lock, recovery journal and atomic pair commit, four evidence claims that may never be merged, repair receipts carrying machine-readable `supportedFixes` under a two-round budget, and a commit-pinned PR walkthrough plus 1080p60 story video export

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

다이어그램 생성은 이미 "그릴 수 있는가"의 문제가 아니다. 모델은 서비스 경계와 요청 순서를 서술할 수 있고, Mermaid 문법도 쓸 수 있다. 실패하는 지점은 그 다음이다. **산출물이 검증되었는지, 그리고 검증되었다고 말하는 것이 무엇을 뜻하는지**가 무너진다. 이 프로젝트는 그 네 곳을 겨냥한다.

1. **검증 불가능한 그럴듯함**: 그림에는 테스트가 없다고 여겨진다. 그래서 겹친 화살표, 라벨을 관통하는 커넥터, 화면 밖으로 나간 박스, 겹친 화살촉이 조용히 배포된다. Mermaid는 렌더와 diff가 되지만 좌표를 통제할 수 없고, 그리기 도구는 통제할 수 있지만 산출물이 도구에 묶인다. 두 쪽 모두 "이 도면이 읽히는가"를 기계가 판정하지 않는다.
2. **스킬 컨텍스트의 폭발과 절단**: 타입이 열 개이고 타입마다 스키마와 예시가 있으면, 참조를 한 번에 읽히는 순간 컨텍스트가 잘린다. 잘린 스키마로 쓴 JSON은 존재하지 않는 필드를 갖거나 필수 필드를 빠뜨리고, 그 오류는 렌더 단계에서야 드러난다. 계약 문서 자체가 절차의 일부이므로, **읽는 순서와 읽는 양이 설계 대상**이 된다.
3. **비원자적 배포**: 에이전트는 같은 HTML 경로를 반복해서 덮어쓴다. 렌더가 중간에 실패하면 반쯤 쓰인 파일이 남고, 직전의 정상본은 사라진다. 두 프로세스가 같은 폴더에 동시에 쓰면 서로의 결과를 밟는다. 파일 하나를 내는 일이 트랜잭션이어야 하는 이유다.
4. **증거 주장의 혼동**: 스키마 검증 통과, 기하 검사 통과, 실제 브라우저에서의 수용, 스크린샷, 사람의 지각 검토는 서로 다른 주장이다. 하나가 통과했다고 다음 것이 보장되지 않는데, 보고는 대개 "검증됨" 한 단어로 뭉개진다. 이 프로젝트는 그 네 주장을 **분리해서만** 말하도록 계약에 못 박는다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 배포 단위와 컨텍스트 분해

스킬 패키지 `archify/`는 671개 파일, 146,788줄의 JavaScript다. 그중 CLI가 14,547줄, 렌더러가 51,717줄, 코드 분석 모듈이 56,047줄이다. 그런데 에이전트가 요청 하나를 처리하며 읽는 절차 문서는 훨씬 작다.

| 계층 | 파일 | 규모 | 역할 |
| :--- | :--- | ---: | :--- |
| 진입 절차 | `SKILL.md` | 160줄 | 산출물 선택, 타입 라우터, 네이티브 저작 절차, 전달·수리 규칙 |
| 분기 참조 | `references/*.md` | 11개, 2,517줄 | 저장소 저작, 저작 계약, 전달 계약, Explainer, Story, PR, 레이아웃 수리 |
| 스키마 | `schemas/*.schema.json` | 15개 | 타입별 IR과 공통 정의(총 228개 정의·속성) |
| 예시 | `examples/*.json` | 35개 | 타입별 형태 학습용 표본 |
| 렌더·검증 | `renderers/`, `bin/` | 51,717 + 14,547줄 | 레이아웃, 경로 계획, artifact 검사, 전달 트랜잭션 |
| 코드 분석 | `modules/code-analysis/` | 350개 파일 | 원자적 저장소 진단(Atlas 2D·3D) |

핵심은 참조를 "필요할 때만" 읽게 하는 것과, 예시·스키마·프로젝트 문서를 **서로 다른 배치로** 읽게 하는 것이다. `SKILL.md`는 "예시와 완전한 스키마를 프로젝트 문서와 분리된 제한된 배치로 읽고, 누락된 절은 쓰기 전에 복구하라"고 지시한다. 절단이 곧 오류가 되는 구조에서 이 분리는 선택이 아니라 정확성 조건이다.

$$
C_{\text{ctx}}(q) = c_{\text{SKILL}} + \sum_{b \in B(q)} c_{\text{ref}}(b) + c_{\text{ex}} + c_{\text{sch}}, \qquad B(q) \subseteq R,\ \lvert B(q) \rvert \le 4
$$

$R$은 분기 참조 집합이고, 각 참조는 "이 조건일 때 읽으라"는 트리거를 머리에 갖는다. 저장소 저작은 실제 코드베이스를 추적할 때, PR 검토는 사용자가 PR이나 diff를 이름으로 지목했을 때, Story는 안내 재생이나 영상을 요청했을 때만 열린다.

### B. 타입 IR: 열 개의 다이어그램과 하나의 해석기

`architecture`, `workflow`, `sequence`, `dataflow`, `lifecycle`, `erd`, `class`, `tree`, `timeline`, `waterfall`이 네이티브 타입이고, Explainer가 열한 번째 렌더 모드다. 모든 타입이 스키마로 닫혀 있다. 최상위 객체는 `additionalProperties: false`이고, `diagram_type`은 `const`로 고정되며, 출력 경로는 POSIX 상대 경로 정규식으로 검사된다. 즉 **존재하지 않는 필드를 쓰면 렌더 전에 거절되고, 예약된 장치 이름이나 상위 경로 탈출도 스키마 수준에서 막힌다**.

이 설계가 값싼 이유는 스키마가 런타임 의존성을 만들지 않기 때문이다. `scripts/generate-validators.mjs`가 스키마를 342줄의 JavaScript 검증기로 컴파일해 저장소에 커밋하고, CI의 `check:validators`가 재생성 결과와 비교한다. `ajv`가 없으면 "degraded mode"로 떨어지되, 커밋된 검증기가 정상 경로다. 브랜드 마크 107종도 같은 방식으로 2,003줄 번들로 생성되며, 손으로 고치지 못하게 CI가 막는다.

### C. 합격 조건은 다섯 게이트의 논리곱

`finalize`는 후보 JSON 하나를 받아 게이트를 **순서대로** 통과시키고, 처음 실패한 게이트에서 멈춘다. 성공은 게이트 전체의 논리곱이고, 실패는 마지막 정상본을 건드리지 않는다.

$$
G(c) = g_{\text{schema}} \wedge g_{\text{layout}} \wedge g_{\text{check}} \wedge g_{\text{provenance}} \wedge g_{\text{browser}}
$$

정적 검사 `check`는 아홉 항목을 한 번에 본다. 이 목록은 그림에서 실제로 깨지는 방식과 대응한다.

| 검사 | 판정 대상 |
| :--- | :--- |
| `single_svg` | `<svg>` 블록이 정확히 하나이고 루트가 닫혔는가 |
| `finite_svg` | 좌표·크기에 NaN·Infinity가 없는가 |
| `orthogonal_arrows` | 직교 구간만 쓰는가(명시적으로 저작된 직선 경로 예외) |
| `label_route_clearance` | 라벨 사각형이 다른 관계선과 최소 간격을 지키는가 |
| `relationship_crossings` | 관계선끼리 진짜 교차가 없는가 |
| `relationship_corridors` | 두 선이 같은 복도를 공유하거나 화살촉이 겹치지 않는가 |
| `container_border_runs` | 선이 경계 프레임의 변을 따라 흐르지 않는가 |
| `route_rhythm` | 꺾임·늘어남·짧은 구간이 예산 안인가 |
| `legend_clearance` | 범례 상자를 관통하지 않는가 |

`quality_profile`이 `showcase`면 위 항목이 **오류**로 승격되고, `standard`면 경고로 남는다. 그래서 "출하용"과 "빽빽한 초안"이 같은 검사기를 쓰면서도 다른 판정을 받는다.

### D. 조판 품질을 부등식으로

기하 품질은 형용사가 아니라 임계값으로 적혀 있다. 경로 하나의 꺾임 수와 늘어남, 구간 길이, 라벨 여유, 투영 텍스트 크기가 모두 수치다.

$$
\beta(r) \le 2, \qquad \sigma(r) = \frac{\ell(r)}{\ell_{\min}(r)} \le 1.35, \qquad s_k \ge 16\mathrm{px}, \qquad s_k^{\text{micro}} \ge 8\mathrm{px}
$$

라벨 간격은 프로파일에 따라 문턱이 다르다.

$$
\kappa(\ell_k) \ge 4\mathrm{px}\left(\text{showcase}\right), \qquad \kappa(\ell_k) \ge 2\mathrm{px}\left(\text{standard}\right)
$$

가장 흥미로운 항은 **투영 텍스트 크기**다. viewBox가 넓으면 같은 14px 글자가 화면에서 작아진다. 그래서 레이아웃은 "가장 넓은 다이어그램 폭 안에서 가장 작은 글자가 6px 아래로 내려가지 않을 때"의 viewBox 폭 상한을 계산해 배치한다.

$$
p_{\min} = \frac{W_{\text{wide}}}{W_{\text{vb}}} f_{\min} \ge 6\mathrm{px}
$$

이 부등식이 없으면 노드가 40개인 도면이 "겹치지 않음"을 만족하면서도 읽을 수 없게 나온다. 검사기가 잡는 실패와 사람이 느끼는 실패가 갈라지는 대표적인 지점이다.

### E. 브라우저 증거: 정적 검사와 다른 주장

좌표가 맞다는 것과 브라우저가 그 좌표를 그렇게 그린다는 것은 다르다. `browser-check`는 전달된 HTML 바이트를 다시 렌더하지 않고 Chrome·Chromium·Edge를 DevTools 파이프로 붙여 측정한다. 라이트 테마 수용성을 1440×900, 1600×1000, 1920×1080, 2048×1320 네 뷰포트에서 재고, 요청 테마가 모든 뷰포트에서 일치하는지, 다크 테마가 양 끝점에서 성립하는지, READ·Still 두 런타임 상태가 유효한지 본다.

$$
N_{\text{browser}} = 4 + 6 + 2 = 12
$$

괄호 안 순서대로 수용성 4회, 테마 일치 6회, 런타임 상태 2회다.

가로 넘침은 언제나 실패다. 세로 스크롤은 렌더러가 선언한 계약(`data-reader-fit`)과 측정된 판독 가능 텍스트가 있을 때만 "읽을 수 있는 세로 스크롤"로 수용하고, 수용 사실을 영수증에 남긴다. 브라우저가 없으면 게이트는 `skipped`(exit 2)로 끝나며, skip은 절대 pass로 정규화되지 않는다. 이 구분이 없으면 "검증했다"는 말이 실행 환경에 따라 조용히 거짓이 된다.

### F. 전달은 트랜잭션이다

`deliver`는 스펙을 한 번 읽어 **같은 디렉터리의 사적 후보 스냅샷**에 정확한 바이트를 쓰고, 그 스냅샷을 렌더하고, 모든 검사를 통과한 뒤에만 대상 경로를 교체한다. 영수증은 스펙과 산출물 각각의 SHA-256과 바이트 수를 갖는다.

$$
\mathrm{bind}\left(\text{receipt}\right) = H\left(\text{bytes}\left(a\right)\right) = h
$$

이 해시가 증거 소유권의 단위다. 브라우저 증거는 특정 바이트에 묶이므로, HTML을 고친 뒤의 이전 영수증은 새 파일의 증거가 아니다. 그래서 수정 후에는 `--out-dir review-n`으로 **새 증거 디렉터리**를 잡는다.

동시성은 디렉터리 하나당 잠금 파일 하나로 직렬화한다. `open(..., "wx")`의 성공만이 소유권을 주고, 소유권은 저널 생성·쌍 커밋·롤백·저널 확정·잠금 해제의 각 변이 지점에서 다시 검사된다. 잠금 상태는 다섯 가지 실패로 분류된다(`concurrent-attempt`, `lock-stale`, `lock-invalid`, `ownership-lost`, `lock-release`), 그리고 어떤 경우에도 산출물·현재 영수증·대기 저널을 자동으로 지우지 않는다. 대소문자·유니코드 정규화·Windows 단축 이름·심볼릭 링크가 같은 물리 위치를 가리키는 경우까지 같은 잠금으로 묶는 것이 목적이고, 그 대가로 같은 디렉터리의 다른 파일로 가는 전달도 직렬화된다는 점을 문서가 명시한다.

### G. 수리 예산과 회귀 계측

실패 영수증은 Node 스택이 아니라 **안정된 규칙 코드 + 대상 + 측정 근거 + 지원되는 수정 수단**을 준다. 에이전트는 진단이 지목한 인접 영역만 고치고 같은 명령을 다시 돌린다. 예산은 이슈 단위로 센다.

$$
\text{repair}\left(k\right) \le 2, \qquad k = \left(\text{code}, \text{subject}, \text{stage}, \text{evidence}\right)
$$

두 번의 집중 수리에도 같은 이슈가 살아남으면 세 번째를 시도하지 않고 측정된 기하나 계약을 확인한 뒤 구체적 간극을 보고한다. 새로 드러난 이슈는 자기 수리 순서를 새로 시작하므로, "오류 수가 줄었다"는 비교를 금지하고 코드·대상·단계·근거로 비교하라 요구한다.

회귀는 릴리스마다 코퍼스 재생으로 측정된다. v3.3.5는 176개 입력(검증된 예시 39개 + 테스트 픽스처 137개, 동일 거절 21건, 오류 0건)을 재생해 SVG 기하가 155개 중 14개에서만 바뀌었고, 바뀐 모든 지표가 개선되었음을 기록한다. 해소된 교차는 118에서 74로, 꺾임 초과 경로는 53에서 45로, 늘어남 초과 경로는 17에서 12로 줄었다. 나머지 136개는 픽셀 단위로 동일하다.

$$
\Delta_{\text{cross}} = \frac{74 - 118}{118} = -0.373
$$

배포 계약의 규모 자체가 이 프로젝트의 성격을 보여준다. `delivery-contract.md` 748줄, `authoring-contract.md` 674줄이 레이아웃 수리와 증거 경로를 규정한다. 판단은 모델이 하고, 스킬은 **판단의 순서와 증거 요건**을 고정한다.

---

## 3. 구조적 비교 (Comparative Positioning)

| 항목 | Mermaid | Graphviz / D2 | draw.io · Figma | diagram-design | Archify |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 시각 통제 | 낮음 | 중간 | 높음 | 높음(제약으로 고정) | 높음(타입별 렌더러 + 자동 배치) |
| 타입 수 | 약 10(문법별) | 임의 그래프 | 임의 | 51개 도식 타입 | 10개 네이티브 + Explainer |
| 텍스트 diff | ✓ | ✓ | ✗ | ✗ | ✗ (단일 HTML) · JSON IR은 diff 가능 |
| 기하 자동 검증 | ✗ | 부분 | ✗ | ✓ (겹침·부착점) | ✓ (교차·복도·라벨·리듬·범례) |
| 읽기 가능성 검증 | ✗ | ✗ | ✗ | ✗ | ✓ (투영 텍스트 6px + 4뷰포트) |
| 브라우저 증거 | ✗ | ✗ | ✗ | ✓ (렌더 린트) | ✓ (12개 측정 + 바이트 결속 영수증) |
| 배포 원자성 | — | — | — | ✗ | ✓ (잠금·저널·쌍 커밋·last-good) |
| 소스 증거 핀 고정 | ✗ | ✗ | ✗ | ✗ | ✓ (커밋 SHA + 파일·행 범위) |
| 영상 산출 | ✗ | ✗ | 부분 | ✗ | ✓ (1080p60 WebM·MP4) |
| 런타임 의존성 | 렌더러 필요 | 바이너리 필요 | 웹/앱 | Python 검사기 | Node 내장 모듈만, 오프라인 HTML |

`skills/` 안에서의 위치는 "지식 주입형"도 "도구 호출형"도 아닌 **렌더러 + 검증기 + 배포기**다. 같은 카테고리의 디자인 스킬이 취향을 정적 규칙으로 옮겼다면, 이 스킬은 취향을 넘어 **산출물의 인도 조건**을 계약으로 만든다. 다이어그램 품질 논의가 "예쁜가"에서 "어떤 측정을 통과했는가"로 이동하는 지점이다.

---

## 4. 한계점 및 실패 모드 (Limitations & Trade-offs)

1. **저장소와 도구의 무게**: 저장소 크기가 약 2 GB(2,090,060 KB)로, 전체 클론이 HTTP 413으로 실패해 partial·sparse clone이 필요하다. 패키지 JavaScript만 146,788줄이고, 브라우저 게이트와 1080p 영상은 Node 18 이상과 Chrome 계열 실행 파일에 의존한다. 스킬 하나를 쓰기 위한 환경 조건이 "Node 내장 모듈"로 끝나지 않는 구간이 분명히 있다.
2. **skip과 pass의 경계**: 브라우저가 없는 환경에서 게이트는 exit 2로 끝나고 영수증은 `skipped`가 된다. 계약은 이를 pass로 정규화하지 말라고 하지만, 자동화된 파이프라인에서 skip을 통과로 취급하는 순간 품질 주장은 다시 거짓이 된다. 브라우저 설치를 강제하지 않는 선택의 대가다.
3. **스폰서·제휴 링크의 혼재**: README 상단에 Devin Ambassador 표기와 OpenLux·PackyCode·Infistar의 제휴 링크(`channel=`, `aff=` 파라미터)가 있고, "공식 가격의 1–8%", "최대 80% 절감", "$1 무료 크레딧" 같은 문구가 실려 있다. 문서는 "제3자 서비스의 가격·데이터 처리·지원은 각 제공자가 결정하며 Archify와 공식 제휴를 의미하지 않는다"고 분리하고 스킬 본문에는 이를 넣지 않았지만, **금전적 인센티브가 걸린 링크가 제품 문서에 있다는 사실 자체는 남는다**. 해당 수치를 독립적으로 검증한 근거는 문서 안에 없다.
4. **자체 보고 지표**: skills.sh 설치 200K+ 배지, "2026-09-01 GitHub Trending 주간 전체 언어 1위" 스크린샷, QbitAI 보도는 모두 작성자 또는 제3자 플랫폼이 제공한 서사다. 10만 스타에도 불구하고 "이 스킬로 만든 도식이 그렇지 않은 도식보다 낫다"를 측정한 통제 실험은 없다.
5. **검증되는 것과 되지 않는 것**: 아홉 검사와 조판 부등식은 기하와 배치를 본다. "이 도식이 논점을 말하는가", "주 경로가 독자의 질문에 답하는가"는 검사 대상이 아니다. `semanticChecks`(허용 루트·터미널·필수 간선·필수 경로)는 저작자가 선언해야 존재하는 부분적 장치이고, 의미의 정당성을 판정하지 않는다.
6. **레이아웃 판단의 잔여**: `layout.mode: "auto"`는 관계에서 배치를 계산하고 저작된 좌표를 고정으로 지키지만, 밀집 그래프에서는 교차 해소가 여전히 사람의 손을 부른다. v3.3.5의 개선도 `resolvedCrossovers` 74건이 남은 상태에서의 감소다.
7. **문서 표면의 드리프트**: README는 "10 diagram types"라 하고, 체인지로그는 "모든 11 타입", Proof Lab은 "11개 시나리오"라 한다. 열 개 네이티브 타입에 Explainer를 더한 수를 문맥마다 다르게 부르는 것으로 기능 문제는 아니지만, 타입 수가 제품 주장의 일부인 만큼 표기 통일 부재는 남는다.
8. **계약 문서의 학습 곡선**: 748줄의 전달 계약과 674줄의 저작 계약, 11개 참조, 아홉 검사, 두 단계 수리 예산을 기여자가 모두 이해해야 한다. 규칙이 늘수록 기여 장벽과 유지비가 함께 오르고, 실제로 열린 이슈가 373건이다.
9. **정적 분석의 한계**: 코드 분석은 7개 언어(JS/TS, Python, Java, Go, Rust, C, C++)를 지원하지만 런타임 추적이 아니다. PR 모드의 영향 계층은 32개 변경 파일, 4 MiB 소스, 80개 정의, 160개 레코드로 예산이 잘리고, 지원하지 않는 모델·파싱 실패·예산 소진은 "명시적 미지"로 남는다. 문서 스스로 "소스 변경이 런타임 거동 변화나 확정 결함을 뜻하지 않는다"고 반복해 밝힌다.
10. **업데이트 확인의 기본값**: 전달 영수증은 고정 매니페스트에 GET을 보내 새 버전을 확인한다(성공 후 약 24시간 ±20%, 실패 시 6시간·24시간 재시도). 전송 항목에서 버전·에이전트·프로젝트 데이터·프롬프트·계정·기기 ID·ETag를 배제하도록 설계했고 `ARCHIFY_UPDATE_CHECK_DISABLED=1`로 끌 수 있지만, **기본이 네트워크 접촉**이며 오프라인 페이지에는 선택적 알림이 남는다.
11. **출력의 diff 불가**: 최종 산출물이 단일 HTML이라 리뷰에서 좌표 변화가 전체 변경으로 보인다. JSON IR이 diff 가능하다는 점이 이를 부분적으로 상쇄하지만, GitHub에서 보는 사람은 HTML을 본다.

---

## 5. 연구 및 실무 활용 포인트 (Research Impact)

- **증거 주장의 분해**: "결정론 검사 / 자동 브라우저 증거 / 캡처 / 지각 검토"를 네 개의 독립 주장으로 선언하고 서로를 함의하지 못하게 한 설계는, 생성형 산출물 파이프라인 전반에 그대로 옮길 수 있는 규율이다. 에이전트 보고에서 "검증했다"는 한 단어를 없애는 가장 실용적인 방법이다.
- **산출물 배포를 트랜잭션으로**: 사적 스냅샷 렌더, 통과 후 교체, 같은 디렉터리 잠금, 대기 저널, 바이트 해시 결속 영수증, last-good 보존은 파일을 쓰는 모든 에이전트 도구(문서·보고서·슬라이드·코드 생성)에 재사용 가능한 패턴이다. 특히 "실패가 마지막 정상본을 파괴하지 않는다"는 성질은 사용자 신뢰에 직결된다.
- **기계 판독 진단과 수리 예산**: 안정된 규칙 코드, 대상, 측정 근거, 지원 수단만 돌려주고 이슈당 두 번으로 수리를 제한하는 루프는, 에이전트의 자기 수정 루프가 발산하지 않게 만드는 조건을 보여준다. 오류 개수 비교를 금지하고 진단 동일성으로 비교하라는 규칙은 루프 설계의 핵심이다.
- **산출물 억제 정책**: Explainer는 기본 `offer` 모드로 답을 텍스트로 먼저 하고, 대화당 한 번만 제안하며, 잡담·한 줄 답변·단순 수정·명령 출력에는 생성도 제안도 하지 않는다. 모드를 `on-demand`·`proactive`·`always-on`으로 바꾸는 규칙 한 줄을 에이전트의 전역 규칙 파일에 쓰게 한 것은, **생성 능력이 아니라 생성 절제를 인터페이스로 만든** 사례다.
- **소스 증거의 핀 고정**: 노드가 `SRC n`으로 자신을 표시하고, 공개 커밋 SHA에 고정된 파일·행 범위를 열며, 범위를 좁히는 자동 수리조차 해시로 기록한다. 문서·리뷰·보고서에서 "그 사실이 어디서 왔는가"를 되짚는 비용을 구조적으로 낮춘다.
- **후속 연구 방향**: (i) 도식 품질의 독립 벤치마크(교차·밀도·강조 일관성·과업 완수 시간), (ii) 의미 정당성 검증(주 경로가 질문에 답하는가)을 기하 검사와 분리해 측정하는 방법, (iii) diff 가능한 중간 표현과 HTML 렌더의 분리, (iv) 자동 배치 수렴의 이론적 조건(언제 손배치가 필요한가), (v) 검증 계약의 유지비와 기여 장벽 사이의 균형, (vi) 브라우저 증거를 요구하지 않는 환경에서의 등급화된 품질 주장.
