# 📦 Plugins (openai/plugins): 플러그인을 배포 단위로 만든 공식 예제 65종 — 여섯 표면의 조합 대수, 마켓플레이스 정책 3필드, 그리고 플러그인을 스스로 채점하는 평가기

- **Repository**: [openai/plugins](https://github.com/openai/plugins)
- **Stars**: ⭐ 9,328 (forks 1,197, watchers 56, open issues 73, created 2026-03-04, last push 2026-12-14 22:05 UTC, 저장소 118,160 KB, 기본 브랜치 `main`, 릴리스·태그 0개, 클론 HEAD `b81fd9e`). 파일 5,791개. GitHub 언어 집계는 JavaScript 10,409,281 B, Python 7,164,272 B, HTML 6,648,071 B, TypeScript 522,328 B, CSS 279,928 B, Shell 242,117 B, Standard ML 174,952 B, HCL 53,144 B, Go Template 52,857 B, Liquid 30,753 B, R 28,377 B, Swift 16,821 B이고, 클론 트리는 Markdown 3,513파일 479,649줄, Python 443파일 180,459줄, JavaScript 18,753줄이다.
- **Category**: `Skills` / Plugin Specification & Official Marketplace Index
- **Project**: OpenAI. 플러그인 **65개**가 `plugins/<name>/`에 있고, 각자 `.codex-plugin/plugin.json` 매니페스트를 갖는다. 카탈로그는 두 개다 — 기본 `.agents/plugins/marketplace.json`(65항목, `openai-curated`)과 API 키 로그인 사용자용 `.agents/plugins/api_marketplace.json`(54항목, `openai-api-curated`). 저장소 루트는 `README.md` 한 장이고, 규격 생성기는 `.agents/skills/plugin-creator/`에 스킬로 들어 있다.
- **License / Runtime**: 루트 `LICENSE` 파일이 없고 GitHub API도 `license: null`로 판정한다. 플러그인별 `license` 필드는 MIT 37, 미기입 13, Proprietary 8, Apache-2.0 3, `GPL-3.0-only` 1, `LicenseRef-Figma-Developer-Terms` 1, `UNLICENSED` 1, `Apache-2.0 AND CC-BY-4.0` 1로 갈린다. 실행 코드는 플러그인마다 다르고(스크립트 디렉터리 11개, 훅 1개, 로컬 stdio MCP 서버 7개), CI 워크플로는 없다(`.github/`에 `CODEOWNERS` 한 파일).
- **Key Themes**: 매니페스트 한 장을 배포 단위로 삼아 **스킬·에이전트·커맨드·훅·MCP·앱** 여섯 표면을 폴더 하나로 묶는 조합 규격, 카탈로그 쪽에 설치 가능성·인증 시점·제품 게이트를 선언하는 3필드 정책, `plugin.lock.json`의 커밋 좌표 + SHA-256 무결성, 그리고 플러그인 자신의 상시·호출·지연 토큰 비용을 **등급과 감점 내역으로 환산하는** 자체 평가기 `plugin-eval`

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

에이전트 확장은 원래 흩어져 있었다. 프롬프트 모음은 저장소에, 도구 서버는 MCP 설정 파일에, 슬래시 커맨드는 하네스 디렉터리에, 외부 SaaS 권한은 각 서비스의 OAuth 화면에 있다. 사용자는 이 넷을 스스로 조합하고, 조합이 맞지 않을 때 무엇이 깨졌는지 알기 어렵다. 이 저장소의 문제 설정은 "더 좋은 플러그인"이 아니라 그 흩어짐이 만드는 네 가지 병목이다.

1. **배포 단위의 병목**. 스킬과 도구와 훅이 별도 경로로 배포되면, "이 기능 묶음"이라는 단위가 존재하지 않는다. 단위가 없으면 설치·제거·버전·권한을 한 번에 다룰 수 없다.
2. **발견의 병목**. 무엇이 설치 가능하고, 설치 시점에 인증을 요구하는지, 어떤 제품에서 보이는지는 코드가 아니라 **카탈로그**의 문제다. 이 정보가 플러그인 코드 안에 흩어지면 마켓플레이스가 그것을 렌더할 수 없다.
3. **권한 위탁의 병목**. 플러그인 다수가 원격 MCP 서버를 쓴다. 사용자 입장에서 "이 플러그인을 설치하면 내 Figma·Notion·Slack 자격증명이 어디로 가는가"가 한 화면에 보여야 한다.
4. **공급망의 병목**. 벤더가 제공한 스킬을 저장소에 복사해 넣으면(vendoring) 출처 커밋·무결성·갱신 경로가 흩어진다. 복사본이 조용히 늙는다.

여기에 다섯 번째가 붙는다. **작성자에게 피드백이 없다**. 스킬 하나를 쓰면 매 턴 토큰을 쓰고, 플러그인 하나를 설치하면 매니페스트와 스킬 설명이 상시 로드된다. 그 비용이 얼마인지, 어디를 고쳐야 줄어드는지를 작성자가 알 방법이 없으면 품질은 취향이 된다. 이 저장소는 그 피드백을 자기 안에 넣는다(`plugins/plugin-eval`). 마켓플레이스 운영자가 자기 카탈로그를 채점하는 도구를 같이 배포하는 구성은 흔치 않다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 65개 플러그인, 두 개의 카탈로그

| 카테고리 | 기본 카탈로그 | API 카탈로그 |
| :--- | ---: | ---: |
| Developer Tools | 27 | 28 |
| Productivity | 12 | 7 |
| Creativity | 9 | 7 |
| Communication | 5 | 1 |
| Education & Research | 4 | 4 |
| Data & Analytics | 3 | 2 |
| Finance | 2 | 1 |
| Security | 1 | 3 |
| Business & Operations | 1 | 0 |
| Scientific Research | 1 | 1 |
| **합계** | **65** | **54** |

두 카탈로그의 11항목 차이는 제품 게이트에서 생긴다. 기본 카탈로그 65항목 중 `policy.products: ["CODEX"]`를 지정한 것이 15개이고, 그 게이트가 걸린 항목은 API 카탈로그에서도 유지된다. 나머지는 제품 무관으로 남아 양쪽에 실린다. 즉 카탈로그는 마켓플레이스 하나가 아니라 **같은 플러그인 집합의 두 사영**이다.

플러그인 폴더는 자족적이다. 매니페스트가 있고, 있으면 좋은 표면들이 형제 디렉터리로 붙는다.

| 표면 | 경로 | 실린 플러그인 | 역할 |
| :--- | :--- | ---: | :--- |
| 스킬 | `skills/` | 49 (565개 `SKILL.md`) | 절차 지식 |
| 에이전트 | `agents/` | 12 | 역할 페르소나 + 출력 형식 |
| 커맨드 | `commands/` | 6 | 명시적 진입점 |
| 훅 | `hooks.json` | 1 | 결정론적 검사(도구 사용 후) |
| MCP | `.mcp.json` | 34 (원격 http 27, 로컬 stdio 7) | 도구 표면 |
| 앱 커넥터 | `.app.json` | 36 | 호스팅 커넥터 식별자 |
| 자산 | `assets/` | 61 | 로고·스크린샷·아이콘 |
| 실행 스크립트 | `scripts/` | 11 | 번들 로직 |

매니페스트의 키 분포는 이 규격이 실제로 무엇을 요구하는지 보여준다. `name`·`version`·`description`·`author`·`interface`는 65개 전부에 있고, `repository` 53, `homepage` 52, `license` 52, `keywords` 52, `skills` 48, `apps` 36, `mcpServers` 11, `codexSecurity` 2, `hooks` 1이다. 즉 **표면 경로는 선택이고, 카탈로그에 필요한 서술은 사실상 필수**다.

### B. 매니페스트 규격 — 닫힌 키 집합과 UI 계약

`.agents/skills/plugin-creator/references/plugin-json-spec.md`가 이 저장소의 규격 문서다. 상위 키는 `name`, `version`, `description`, `author{name,email,url}`, `homepage`, `repository`, `license`, `keywords`, `skills`, `hooks`, `mcpServers`, `apps`, `interface`로 닫혀 있고, 표면 경로는 상대 경로로 `./`로 시작한다. 중요한 문장이 하나 있다. `skills`·`hooks`·`mcpServers`는 **기본 컴포넌트 탐색 위에 보충되는 것이지 기본값을 대체하지 않는다**.

`interface` 블록은 사람이 보는 계약이다. `defaultPrompt`는 최대 3개(초과분은 무시), 각 128자 상한(초과분은 잘림), 권장 50자 내외이고, 스크린샷은 `./assets/` 아래 PNG 파일명이어야 한다. `capabilities`는 `Read`·`Write`·`Interactive` 세 값이 사실상 전부다(48·28·44개 플러그인이 사용, 일부는 자유 서술).

이 규격의 성격은 "스키마가 닫혀 있다"보다 **"경로가 계약이다"** 쪽에 가깝다. 폴더 하나를 옮기면 매니페스트의 상대 경로가 깨지고, 마켓플레이스의 `source.path`도 깨진다. 두 파일이 같은 상대 경로 규칙을 공유하기 때문에, 카탈로그는 플러그인 디렉터리의 **전수 함수**가 된다.

### C. 예산 모형 — 상시·호출·지연의 세 갈래

`plugin-eval`은 플러그인의 토큰 비용을 세 갈래로 나눈다. 플러그인 $p$의 스킬 집합 $S_p$, 스킬 $s$의 이름·설명·본문 길이를 $n_s, d_s, b_s$라 하고 추정기를 $\tau(x) = \lceil |x|/4 \rceil$라 하면,

$$
T_{\mathrm{trigger}}(p) = \tau(\mathrm{desc}_p) + \tau(\mathrm{prompts}_p) + \sum_{s \in S_p^{\mathrm{implicit}}} \tau(d_s)
$$

$$
T_{\mathrm{invoke}}(p) = \tau(\mathrm{manifest}_p) + \sum_{s \in S_p^{\mathrm{implicit}}} \tau(b_s), \qquad T_{\mathrm{deferred}}(p) = \sum_{f \in F_p^{\mathrm{text}} \setminus K_p} \tau(f)
$$

여기서 $K_p$는 그 플러그인이 소유한 `SKILL.md` 파일 집합이다(본문은 호출 예산에서 이미 계수되므로 지연 예산에서 제외한다). 네 번째 갈래가 정책 인식용이다. `agents/openai.yaml`의 `policy.allow_implicit_invocation: false`가 붙은 스킬은 트리거·호출 예산에서 빠지고 **명시 호출 상한**으로만 계상된다. 이 저장소에서 그 값을 가진 플러그인은 4개이고 총 93,469토큰이다(temporal 35,144, build-web-data-visualization 42,320, zoom 9,221, product-design 6,784).

경계값은 코드에 상수로 박혀 있다. 기본 기준선은 스킬 `[48, 92, 150]`·`[220, 480, 900]`·`[180, 520, 1200]`, 플러그인 `[120, 260, 420]`·`[500, 1200, 2400]`·`[320, 900, 2200]`이고, 네 구간은 `good ≤ moderate ≤ heavy ≤ excessive`다. 배포된 스킬·플러그인 코퍼스가 로컬에 있으면 4개 이상 표본에서 50·75·90 백분위로 기준선을 다시 잡는다. 즉 **경계가 절대값이 아니라 동료 집단의 분포**다.

이 모형을 클론 `b81fd9e` 전체에 적용해 직접 계산한 결과는 다음과 같다(추정기는 `ceil(자수/4)`, 계산은 저장소가 정의한 모형을 그대로 재현했다).

| 구간 | 중앙값 | 합계 | excessive | heavy | moderate | good |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 상시(trigger) | 342 | 37,308 | 27 | 8 | 13 | 17 |
| 호출(invoke) | 4,854 | 1,052,387 | 40 | 7 | 4 | 14 |
| 지연(deferred) | 16,020 | 11,247,083 | 42 | 1 | 7 | 15 |

상위 3개가 상시 비용의 29.8 %(twilio-developer-kit 5,398, vercel 3,322, life-science-research 2,380)를 차지한다. 호출 비용도 상위 3개가 30.1 %다. 지연 비용의 중앙값 16,020토큰은 `excessive` 경계 2,200의 **7.3배**로, 이 갈래에서는 사실상 전원이 최고 구간이다. 원인은 명확하다. 지연 예산이 플러그인 폴더의 모든 텍스트 파일을 합산하므로, SDK 문서를 통째로 vendoring한 플러그인(zoom Markdown 104,191줄, cloudflare 54,103줄)이 그대로 잡힌다.

### D. 점수 모형 — 감점의 합으로서의 등급

`plugin-eval`의 점수는 가산이 아니라 감점이다. 검사 $c$의 심각도 $\mathrm{sev}_c \in \lbrace \mathrm{error}, \mathrm{warning}, \mathrm{info} \rbrace$와 상태 $\mathrm{stat}_c \in \lbrace \mathrm{fail}, \mathrm{warn}, \mathrm{info}, \mathrm{pass} \rbrace$에 대해,

$$
S = \max\left(0, 100 - \sum_{c \in C} w(\mathrm{sev}_c) m(\mathrm{stat}_c)\right)
$$

$w$는 14·6·1, $m$은 1·0.75·0.25·0이다. 등급은 A 93, B 85, C 70, D 55로 잘린다. 이 설계의 성질을 세 가지 짚어 둘 만하다.

- **통과 검사는 점수를 올리지 않는다**. 100점에서 시작하므로 좋은 구조를 많이 갖춰도 감점이 0이 아니면 100이 되지 않는다. 이는 "품질의 총량"이 아니라 "결함의 부재"를 재는 척도다.
- **error 하나가 warning 2.33개와 같다**. 14 대 6의 비율이 그렇다. 스키마 위반(매니페스트·경로)이 문서 스타일보다 무겁다는 판단이 가중치에 들어 있다.
- **정렬이 곧 개선 순서다**. 감점은 (감점, 상태, 카테고리, id) 순으로 정렬되고, 카테고리 우선순위는 manifest → skill-structure → budget → measurement → best-practice → complexity → readability → code-quality다. 결과물에는 상위 개선 항목과 그 이유(`why`), 그리고 `improvementBrief`가 붙는다.

즉 이 평가기는 점수를 주는 도구가 아니라 **작업 목록을 만드는 도구**다. README가 "왜 그 점수가 나왔는지 / 무엇을 먼저 고칠지"를 첫 번째 사용 사례로 두는 이유다.

### E. 공급망 — 커밋 좌표와 무결성 해시

벤더 스킬을 복사한 흔적이 `plugin.lock.json`에 남는다. 3개 플러그인(figma, notion, test-android-apps)이 이 파일을 갖는다.

```json
{
  "lockVersion": 1,
  "pluginId": "com.openai.figma",
  "pluginVersion": "2.0.7",
  "generatedBy": "codex plugin pack (draft)",
  "skills": [{
    "id": "figma-code-connect",
    "vendoredPath": "skills/figma-code-connect-components",
    "source": { "type": "github", "repo": "figma/mcp-server-guide",
                "path": "skills/figma-code-connect", "ref": "500e8738…" },
    "integrity": "sha256-ed5fbc28…"
  }]
}
```

세 가지가 한 파일에 있다. **출처 좌표**(저장소·경로·커밋), **복사 위치**(`vendoredPath`가 원본 경로와 다르다 — 이름이 바뀌어 들어왔다는 뜻), 그리고 **무결성**(`sha256-…`). 생성기 이름이 `codex plugin pack (draft)`인 것은 이 형식이 아직 초안이라는 표시다. 실제로 notion의 항목들은 `"integrity": "sha256-<fill-during-pack>"`라는 **미기입 자리표시자**를 갖고 있어, 잠금 파일이 있어도 무결성 검증은 성립하지 않는다.

### F. 카탈로그 정책 — 3필드와 경로 규칙

마켓플레이스 항목은 세 필드를 항상 갖는다.

| 필드 | 값 | 이 저장소 분포 |
| :--- | :--- | :--- |
| `policy.installation` | `NOT_AVAILABLE` / `AVAILABLE` / `INSTALLED_BY_DEFAULT` | 65개 전부 `AVAILABLE` |
| `policy.authentication` | `ON_INSTALL` / `ON_USE` | `ON_INSTALL` 58, `ON_USE` 7 |
| `policy.products` | 제품 배열(선택) | `["CODEX"]` 15 |
| `category` | 표시용 범주 | 10종 |

경로 규칙이 미묘하다. `./plugins/<name>`은 카탈로그 파일의 위치를 기준으로 해석된다. 그래서 `~/.agents/plugins/marketplace.json`에서 `./plugins/x`는 `~/plugins/x`이고, `<workspace>/.agents/plugins/marketplace.json`에서는 `<workspace>/plugins/x`다. **같은 문자열이 두 곳에서 다른 곳을 가리킨다**. `plugin-eval`의 설치 절이 이 함정을 따로 설명하는 이유다.

`authentication: ON_INSTALL`이 58개라는 사실은 이 카탈로그의 성격을 말해 준다. 대부분의 플러그인이 설치 즉시 OAuth를 요구하고, `ON_USE`는 7개뿐이다. 인증 마찰을 설치 시점에 몰아넣는 선택이며, 사용자 입장에서는 "설치했더니 로그인 화면이 여섯 개"가 될 수 있는 구성이다.

### G. 저장소가 자기 규격의 생성기를 갖는다

`.agents/skills/plugin-creator/`는 이 규격으로 플러그인을 만드는 스킬이다(본문 178줄 + 규격 참조 173줄 + `create_basic_plugin.py`). 여기서 눈여겨볼 것은 **규칙이 산문이 아니라 생성기 안에 있다**는 점이다. 카탈로그 생성 규칙은 이렇게 적힌다.

- `interface.displayName`은 항목이 아니라 최상위 `interface`에 둔다.
- 모든 항목에 `installation`·`authentication`·`category`를 항상 포함한다.
- `policy.products`는 명시 요청이 없으면 **생략**한다(덮어쓰기로 취급).
- 기존 항목은 의도적 덮어쓰기일 때만 교체하고, 아니면 추가한다.
- 개인/팀 마켓플레이스가 모호하면 묻는다.

마지막 규칙이 특히 실무적이다. 카탈로그 파일이 두 위치에 존재할 수 있으므로, 생성기는 **쓰기 전에 어느 카탈로그인지 확인**하도록 지시받는다. 스키마 검증만으로는 잡히지 않는 종류의 오류이고, 산문 규칙으로만 존재할 수 있는 종류다.

---

## 3. 구조적 비교 (Comparative Positioning)

| 축 | openai/plugins | cursor/plugins | Claude Code 공식 플러그인 | 스킬 유통 도구(`npx skills`) |
| :--- | :--- | :--- | :--- | :--- |
| 등재 단위 | 65 플러그인 | 160 매니페스트 | 플러그인 | 스킬 폴더 |
| 표면 수 | 6(스킬·에이전트·커맨드·훅·MCP·앱) | 5(+변수) | 5 내외 | 1(스킬) |
| 카탈로그 | 2개(기본·API) | 2개(본체·어댑터) | 1개 | 원격 인덱스 |
| 정책 선언 | 설치·인증·제품 3필드 | 클라이언트 최소 버전 술어 | 마켓플레이스 소속 | 없음 |
| 무결성 | `plugin.lock.json`(3개) | 생성 트리 + 스키마 검증 | 없음 | `skills-lock.json` |
| 품질 평가 | **내장 평가기**(`plugin-eval`) | 없음 | 없음 | 리더보드(설치 수) |
| CI | 없음 | 스키마·생성 트리 테스트 | 불명 | 불명 |
| 라이선스 | 플러그인별 8종, 루트 없음 | 플러그인별 MIT | 플러그인별 | 스킬별 |

비교에서 드러나는 차이는 **누가 품질을 말하는가**다. 다른 카탈로그는 설치 수나 별 수로 품질을 대신하고, 이 저장소는 자기 카탈로그를 채점하는 CLI를 같이 낸다. 반대로 자동 검증은 가장 얇다. 스키마 검증 CI가 없고 `CODEOWNERS`만 있으며, 평가기도 기본 실행되지 않는다. 즉 이 저장소는 **규격과 계측은 갖췄지만 강제는 갖추지 않았다**.

또 하나 주목할 점은 이 저장소가 **다른 사람의 스킬 묶음을 배포 채널로 흡수한다**는 것이다. `plugins/superpowers`는 별도 저장소로도 운영되는 에이전트 스킬 프레임워크를 매니페스트로 감싼 것이고, `plugins/remotion`·`plugins/vercel`·`plugins/cloudflare`는 벤더가 자기 SDK 문서와 스킬을 함께 넣은 형태다. 마켓플레이스가 자사 예제 모음이 아니라 **제3자 저작물의 큐레이션 채널**로 동작하는 구조이고, 그래서 라이선스가 8종으로 갈리고 루트 라이선스가 비어 있다.

선행 연구와의 관계도 정리해 둘 만하다. 플러그인 매니페스트 규격은 이 아카이브에 이미 있는 Cursor의 매니페스트 계약, Claude Code의 플러그인 배포, 스킬 유통 계층과 같은 계보에 있다. 이 저장소의 기여는 그중 **표면을 여섯으로 늘리고, 정책을 카탈로그로 옮기고, 비용을 계측했다**는 세 가지다. 특히 세 번째는 이 계보에서 유일하다.

---

## 4. 한계점 및 실패 모드 (Limitations & Trade-offs)

1. **루트 라이선스가 없다**. GitHub API가 `license: null`로 판정하고, 플러그인별 필드는 8종으로 갈리며 13개는 아예 비어 있다. `UNLICENSED` 1개, `Proprietary` 8개가 섞여 있으므로 "이 저장소 전체를 복제해 쓰면 어떻게 되는가"에 한 문장으로 답할 수 없다.
2. **자동 검증이 없다**. `.github/`에 `CODEOWNERS` 한 파일뿐이다. 매니페스트 스키마, 경로 규칙, 카탈로그 중복, 표면 조합 어느 것도 CI가 검사하지 않는다. 플러그인이 늘어난 속도에 비해 규격 강제가 뒤처져 있다.
3. **평가기가 기본 실행되지 않는다**. `plugin-eval`은 마켓플레이스에 실려 있지만 65개 중 하나일 뿐이고, 다른 64개를 채점한 결과가 저장소에 없다. 계측 도구는 있으나 계측 관행은 없다.
4. **지연 예산이 판별력을 잃었다**. 중앙값 16,020토큰이 `excessive` 경계 2,200의 7.3배이고 65개 중 42개가 최고 구간이다. SDK 문서를 vendoring한 플러그인이 구조적으로 상위에 오므로, 이 갈래는 "비용이 큰가"를 가르지 못한다. 원인은 모형이 **모든 텍스트 파일을 합산**한다는 데 있다.
5. **문서 번들이 저장소 무게의 대부분이다**. Markdown 3,513파일 479,649줄 중 zoom 104,191줄, cloudflare 54,103줄, nvidia 45,920줄이 상위다. 제품 문서를 그대로 넣은 결과이고, 검색·리뷰·복제 비용으로 돌아온다.
6. **상시 비용이 소수에 몰려 있다**. 상위 3개가 상시 비용의 29.8 %, 호출 비용의 30.1 %다. 스킬 수 분포도 같다 — twilio-developer-kit 55, vercel 54, zoom 53, life-science-research 50. 565개 스킬의 4분의 1이 네 플러그인에 있다.
7. **인증 마찰이 설치 시점에 집중된다**. `ON_INSTALL` 58 대 `ON_USE` 7. 설치 직후 OAuth를 요구하는 플러그인이 다수이므로, 카탈로그를 훑어보는 사용자는 설치 전에 그 사실을 알기 어렵다.
8. **제품 게이트가 절반만 쓰인다**. `products: ["CODEX"]`가 15개뿐이고, 나머지는 제품 무관으로 남는다. API 카탈로그(54)와 기본 카탈로그(65)의 11개 차이가 이 필드 하나에 걸려 있어, 게이트를 빠뜨린 항목은 의도와 다르게 노출된다.
9. **잠금 파일이 초안이다**. `generatedBy`가 `codex plugin pack (draft)`이고, notion의 무결성 값은 `sha256-<fill-during-pack>` 자리표시자다. 잠금 파일 3개 중 최소 1개는 검증 불가다.
10. **두 카탈로그의 유지보수 비용**. 65항목과 54항목을 따로 관리하므로, 한쪽만 갱신된 항목이 생길 수 있다. 두 파일의 일관성을 검사하는 스크립트가 없다.
11. **실행 표면이 소수에 있다**. 스크립트 디렉터리 11개, 훅 1개, 로컬 stdio MCP 7개. 나머지는 문서와 원격 MCP다. 즉 위험 표면은 작지만, 그 11개의 스크립트가 무엇을 하는지 검사하는 장치도 없다.
12. **매니페스트 필드가 반쯤 필수다**. `skills` 48/65, `apps` 36/65, `mcpServers` 11/65로 표면은 선택인데, `description`·`author`·`interface`는 사실상 전 필수다. 폴더만 옮겨도 깨지는 상대 경로 계약과 결합하면, 규격의 엄격도가 표면마다 다르다는 인상을 준다.
13. **평가기의 토큰 수치는 추정이다**. 문서 스스로 "Codex 호스트가 플러그인 실행의 토큰 원격측정을 노출한다는 공식 문서를 찾지 못했다"고 적고, 관측 사용량 파일(`--observed-usage`)을 선택적으로 받아 추정과 실측의 드리프트를 기록하는 중간 단계를 둔다. 즉 기본값은 추정이고, 이 문서의 §2-C 수치도 같은 추정기 위에 있다.

---

## 5. 연구 및 실무 활용 포인트 (Research Impact)

- **폴더 하나를 배포 단위로 만들기**. 스킬·에이전트·커맨드·훅·MCP·앱을 한 디렉터리에 모으면 설치·제거·버전·권한이 같은 좌표를 갖는다. 표면 경로를 "기본 탐색 위의 보충"으로 정의한 문장이 이 규격의 핵심이다. 새 표면을 추가할 때 기존 탐색을 깨지 않으면서 확장할 수 있는 형태다.
- **정책을 카탈로그로 옮기기**. 설치 가능성·인증 시점·제품 게이트를 플러그인 코드가 아니라 마켓플레이스 항목에 두면, 코드를 실행하지 않고도 "설치하면 무엇을 요구하는가"를 렌더할 수 있다. 3필드라는 최소 구성은 사내 카탈로그에도 그대로 쓸 수 있다.
- **경로 규칙이 계약이라는 사실을 문서화하기**. `./plugins/<name>`이 카탈로그 파일 위치에 상대적이므로 같은 문자열이 두 곳에서 다른 곳을 가리킨다. 이 함정을 생성기 스킬에 명시한 것은, 스키마 검증으로 잡을 수 없는 오류를 산문으로 막는 좋은 예다.
- **토큰 비용을 세 갈래로 나눠 계측하기**. 상시(이름·설명·시작 프롬프트), 호출(매니페스트·본문), 지연(나머지 참조). 이 분해는 어떤 스킬·플러그인 묶음에도 적용되고, 특히 "상시 비용은 사용자가 아무것도 하지 않아도 매 턴 지불된다"는 사실을 작성자에게 보여 준다. 추정기가 `ceil(자수/4)`라는 단순한 규칙이라는 점도 이식성을 높인다.
- **감점 합산형 점수를 작업 목록으로 쓰기**. 100에서 시작해 심각도×상태 가중치를 빼고, 정렬해 상위 개선 항목을 뽑는 형식은 "품질 점수"보다 실무적이다. 통과 검사가 점수를 올리지 않는다는 성질을 의도된 것으로 이해하면, 이 지표는 성숙도가 아니라 **부채 잔액**을 읽는 도구가 된다.
- **벤더 스킬에 출처 좌표와 무결성을 붙이기**. `plugin.lock.json`의 세 필드(출처 커밋, 복사 위치, sha256)는 vendoring의 최소 감사 기록이다. 다만 자리표시자가 남아 있으면 검증이 성립하지 않으므로, 잠금 파일을 만드는 시점에 해시를 채우는 것을 파이프라인의 필수 단계로 두어야 한다.
- **배포 채널이 제3자 저작물을 흡수할 때의 표시**. 8종 라이선스, 플러그인별 `author`·`homepage`·`privacyPolicyURL`·`termsOfServiceURL`, 그리고 루트 라이선스 부재. 큐레이션 마켓플레이스가 법적으로 무엇을 책임지는지는 이 필드 조합이 사실상 답한다. 사내 카탈로그를 만들 때 같은 표시를 미리 넣어 두면 나중에 문제가 줄어든다.
- **규격과 생성기를 같은 저장소에 두기**. `plugin-creator` 스킬이 규격 문서와 스캐폴드 스크립트를 함께 갖는 구성은, 규격이 산문과 코드로 이중 정의되는 것을 막는다. 새 플러그인을 만드는 경로가 규격을 읽는 경로와 같아지기 때문이다.
