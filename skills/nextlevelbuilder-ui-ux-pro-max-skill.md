# 🎨 UI/UX Pro Max: 80개 UI 스타일·194개 산업 추론 규칙·1,934개 Google Fonts를 BM25 표준 라이브러리로 검색하는 디자인 인텔리전스 스킬 — 닫힌 결정 규칙 문법·디자인 시스템 생성기·디자인 다이얼과 W3C 토큰 내보내기

- **Repository**: [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
- **Stars**: ⭐ 167,351 (forks 17,505, watchers 628, open issues 100 = 이슈 55 + PR 45, created 2025-11-30 11:36 UTC, last push 2026-12-23 01:04 UTC, 기본 브랜치 `main`, 최신 릴리스 **`v2.15.0`**(2026-08-13 17:10 UTC), 공개 릴리스 30개(첫 릴리스 `v1.0.0`, 2025-12-02), `v2.15.0` 태그 이후 `main` 커밋 **186개**, 머지 PR 297개, 기여자 30명, GitHub 언어 Python 2.22 MB·TypeScript 203 KB·JavaScript 160 KB·HTML 93 KB, **MIT**(Copyright 2024 Next Level Builder), 저장소 9,542 KB, `.git` 제외 813파일·약 26 MB(`src/` 4.1 MB, `cli/assets/` 5.3 MB, `.claude/` 6.8 MB, `gallery/` 416 KB); 2026-12-23 10:2x KST `gh api`·로컬 클론 실측. 홈페이지 [uupm.cc](https://www.uupm.cc). npm `ui-ux-pro-max-cli` 최신 2.15.0(2026-08-13 게시), 직전 30일(2026-11-22~12-21) 다운로드 92,456회, unpacked 4.66 MB, 게시 버전 17개.
- **Category**: `Skills` / Design Intelligence Skill (Searchable UI/UX Knowledge Base + Design System Generator + Multi-Platform Installer)
- **Project**: NextLevelBuilder의 공개 에이전트 스킬. 오케스트레이터 `ui-ux-pro-max` 1개와 같은 저장소에 번들된 형제 스킬 6개(`banner-design`·`brand`·`design`·`design-system`·`slides`·`ui-styling`, 모두 `author: claudekit`)로 구성되고, `uipro init` 한 번에 7개 스킬이 Claude Code·Cursor·Windsurf·Codex·Copilot·Antigravity 등 26개 플랫폼(`templates/platforms/*.json` 26개)에 설치된다. 핵심은 오프라인 로컬 CSV 12개 도메인(스타일 89행 중 검색 가능 80·활성 51, 제품/팔레트/추론 프로파일 각 194, 폰트 페어링 74, Google Fonts 1,934, UX 가이드라인 141, 차트 25, 랜딩 패턴 34, GSAP 프리셋 20, 아이콘 105)과 스택 CSV 23개(가이드라인 1,355행)를 `search.py` 하나로 BM25 검색하고, 5개 도메인 병렬 검색과 194개 추론 규칙으로 완전한 디자인 시스템(패턴·스타일·색·타이포·효과·안티패턴·체크리스트)을 생성하는 것이다.
- **License / Runtime**: 저장소 코드·스킬 **MIT**. 검색 스크립트는 Python 3.x **표준 라이브러리만** 사용하고 설치·네트워크 호출을 하지 않는다. 설치 CLI는 Node 18+·npm(`ui-ux-pro-max-cli`, `uipro` 명령). 형제 스킬 `design`은 로고·아이콘·CIP 이미지 생성에 선택적으로 Gemini·MuAPI·MartLLM·WorldRouter API 키를 요구하고, `ui-styling`은 shadcn/Tailwind Python 스크립트 의존성(`requirements.txt`)과 캔버스용 TTF 54개·OFL 라이선스 27개(5.5 MB)를 싣는다. 메타데이터상 버전은 `skill.json`·`.claude-plugin/*.json` 2.15.0, `cli/package.json`은 저장소 안에서 2.5.0으로 남아 있다.
- **Key Themes**: 26개 플랫폼 설치기(`uipro init`), 단일 원천 `src/ui-ux-pro-max/`와 심링크 없는 미러 3벌, BM25(k1=1.5, b=0.75) + 250개 동의어 정규화 + 도메인 라우팅 + 기권(abstention) 판정, 점수 문턱(스타일 4.3·랜딩 4.0·제품 6.0·아이콘 5.8·React 3.3)과 토큰 커버리지, 정확한 신원 해석과 폐기 스타일 리다이렉트, 스택 세대 라우팅(현재 vs 레거시), RTL 3등급(`full`/`partial`/`caveats`), 194개 산업 추론 규칙과 닫힌 `Decision_Rules` JSON 문법(조건 36종·동작 4종), 5개 도메인 병렬 검색과 결정 우선순위 권위, 색 모드 해소(WCAG 상대 휘도 0.18·대비 4.5/3), 디자인 다이얼 3종(1–10 분위·간격 스케일·GSAP 스니펫), W3C DTCG/CSS 토큰 내보내기, Master+Overrides 영속화(`MASTER.md`·`pages/*.md`·`preview.html`), 92사례 등급 기반 검색 관련도 평가(교정 47·홀드아웃 45·하드 네거티브 210), 307개 단위 테스트·12개 도메인/23개 스택 스모크·14개 Playwright E2E, 주간 Google Fonts/Phosphor 카탈로그 갱신 워크플로

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

코딩 에이전트가 UI를 만들 때의 실패는 모델의 코드 생성 능력만의 문제가 아니다. "어떤 스타일을 골라야 하는가", "이 제품군에서 쓰면 안 되는 색·패턴은 무엇인가", "그 스타일에 맞는 폰트 페어와 간격 스케일은 무엇인가", "이 스택의 최신 버전에서 이 컴포넌트는 어떻게 작성하는가"라는 **결정의 근거**가 모델 가중치나 학습 시점의 기억에만 맡겨져 있다. UI/UX Pro Max는 이 결정을 로컬 데이터·결정론적 검색·명시적 규칙 계약으로 외부화하려는 시도이고, 저장소의 `docs/journals/`는 이 시도가 해결하려는 병목을 실제 실패 기록으로 남긴다.

1. **카탈로그는 있으나 관련도가 측정되지 않았다**. 2026-08-12의 계획 저널(`docs/journals/260812-1844-search-data-quality-planning.md`)은 "기존 36개 단위 테스트, 12개 도메인 스모크, 22개 스택 스모크는 출력이 비어 있지 않음을 증명할 뿐 관련도를 증명하지 못한다"고 적는다. 당시 라우터에서 제품 이외 키워드 122개 중 37개가 자기 도메인에서 0건을 돌려줬고, 정규화가 `navigation`을 `navigationigation`으로 바꾸는 버그가 있었다. 데이터를 더 넣는 일은 측정 없이 노이즈만 키운다.
2. **교차 파일 계약의 드리프트**. 192개 제품이 있는데 추론 행은 161개뿐이었고, 안전하지 않은 부분 문자열 폴백이 누락을 가렸다. 스타일·색·타이포·랜딩·안티패턴이 서로 다른 CSV에서 독립적으로 랭킹되면 "다크 전용 스타일 + 밝은 배경 팔레트 + '다크 모드 금지' 안티패턴" 같은 모순이 한 출력에 동시에 실릴 수 있었다.
3. **프롬프트도 프로덕션 인터페이스다**. 저널은 "항상 design-system을 써라"는 지시가 수정·리뷰·스택 질문에는 틀리고, 광고에 걸린 AI 예시가 실제로는 Marketplace/Directory 랜딩 패턴을 고른다는 점을 지적한다. 질의 의도 분리, 결과 검증, 저신뢰 기권이 검색기만큼 중요하다.
4. **스타일 예제의 잡동사니와 세대 혼합**. 트렌드 스타일을 계속 덧붙이면 Bento·Aurora·Swiss 계열이 중복되고, 공식 시스템(Fluent 2·Shopify Polaris·Adobe Spectrum·Apple Native Experience)은 출처 근거가 있어야 승격된다. 스택 가이드라인도 Svelte 4와 Svelte 5, Next.js 15와 16이 같은 결과에 섞이면 에이전트가 폐기된 API를 학습한다.
5. **다언어·문자 체계·쓰기 방향**. 아랍어·중국어 간체/번체·일본어·포르투갈어 사용자의 질의가 영어 CSV에 닿아야 하고, RTL(Arabic·Hebrew·Persian·Urdu)에서 좌우가 뒤집히지 않는 스타일과 읽기 방향을 부호화한 스타일을 구분해야 하며, 미리보기 HTML은 제목의 문자 체계로 언어·방향을 추론해야 한다.
6. **K개 플랫폼 × M개 미러의 유지비**. 저장소는 심링크가 아니라 실파일 미러 3벌(`src/`, `cli/assets/`, `.claude/skills/ui-ux-pro-max/`)과 Next.js 갤러리 사본 1개를 둔다. Windows 체크아웃에서 심링크가 깨지는 과거 문제를 피하기 위한 선택이고, 대신 `sync-assets.mjs`와 자산 동기 CI가 어긋남을 막는다. 13개 README(영어 포함)와 5개 버전 매니페스트, 주간으로 흐르는 Google Fonts/Phosphor 카탈로그 역시 같은 유지비 문제다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 전체 구조 — 오케스트레이터 1개와 형제 스킬 6개, 단일 원천과 미러

저장소에 번들된 스킬은 7개다. `ui-ux-pro-max`만 이 저장소가 직접 정의한 검색·추론 엔진이고, 나머지 6개는 `author: claudekit`인 형제 스킬로 CLI가 같은 부모 디렉터리에 나란히 복사한다(`copySubSkills`). 형제 스킬 중 `design`은 하위 스킬 라우팅 표로 `brand`·`design-system`·`ui-styling`·`slides`·`banner-design`을 지시한다.

| 스킬 | 파일 수 | 크기 | 역할 | 스크립트·자산 |
| :--- | ---: | ---: | :--- | :--- |
| `ui-ux-pro-max` (오케스트레이터) | 92 | 4.0 MB | 12개 도메인·23개 스택 BM25 검색, 디자인 시스템 생성의 단일 진입점 | `search.py`·`core.py`·`design_system.py`·`preview.py`·`reasoning_contract.py`·`validate_data.py`, 데이터 2.65 MB, 테스트 30편(307개 테스트) |
| `design` | 42 | 456 KB | 로고(55+ 스타일)·CIP(50개 산출물)·아이콘(15개 스타일)·슬라이드·배너·소셜 사진 통합 라우터 | `scripts/logo/*`·`cip/*`·`icon/generate.py`, 선택적 이미지 API 키 |
| `ui-styling` | 98 | 5.8 MB | shadcn/ui + Tailwind 접근성·테마·반응형 참조, 캔버스 기반 비주얼 | `shadcn_add.py`·`tailwind_config_gen.py`, `canvas-fonts/` TTF 54·OFL 27(5.5 MB) |
| `design-system` | 34 | 312 KB | 3층 토큰(원시→의미→컴포넌트) 아키텍처, 슬라이드 생성 | `generate-tokens.cjs`·`embed-tokens.cjs`·`validate-tokens.cjs`·`slide_token_validator.py` 등 |
| `brand` | 19 | 184 KB | 브랜드 보이스·비주얼 아이덴티티·메시징·자산 관리 | `extract-colors.cjs`·`inject-brand-context.cjs`·`sync-brand-to-tokens.cjs`·`validate-asset.cjs` |
| `slides` | 6 | 40 KB | Chart.js 기반 HTML 발표자료 참조 | 문서만 |
| `banner-design` | 2 | 24 KB | SNS·광고·웹 히어로·인쇄 배너 22개 스타일 | 문서만 |

**단일 원천과 미러.** 편집 대상은 `src/ui-ux-pro-max/`뿐이다. `cli/scripts/sync-assets.mjs`가 `src/`의 데이터·스크립트·템플릿을 `cli/assets/`와 `.claude/skills/ui-ux-pro-max/{data,scripts}`로 복사하고, `.github/workflows/check-asset-sync.yml`이 바이트 동등성을 검사한다. `gallery/data/styles.csv`도 `styles.csv`와 바이트 동일한 사본이다(로컬 클론 cmp로 확인). `.claude/skills/ui-ux-pro-max/SKILL.md`만 사람이 직접 쓰는 파일이며, 나머지 플랫폼용 SKILL.md는 `templates/base/skill-content.md` + `templates/platforms/<platform>.json` + `quick-reference.md`에서 CLI가 렌더링한다.

**설치기.** `uipro init --ai <platform>`은 26개 플랫폼(`claude`·`cursor`·`windsurf`·`antigravity`·`copilot`·`kiro`·`opencode`·`roocode`·`codex`·`qoder`·`gemini`·`trae`·`continue`·`codebuddy`·`droid`·`kilocode`·`warp`·`augment`·`codewhale`·`zcode`·`kimi`·`minimax`·`amazonq`·`openclaw`·`autoclaw`·`universal`)에 대해 (1) 플랫폼 JSON의 루트·스킬 경로·전면 머리말을 읽어 SKILL.md를 렌더링하고, (2) `data/`·`scripts/`·`references/`를 복사하고, (3) 형제 스킬 6개를 복사하고, (4) 이전 레이아웃(Copilot의 `.github/prompts/*.prompt.md`)을 제거한 뒤, (5) 중단된 설치가 재시도를 막지 않도록 SKILL.md를 마지막에 쓴다. `--dry-run`은 실제 설치와 같은 경로 해석 함수를 공유해 미리보기와 설치가 어긋나지 않는다. `--global`은 홈 디렉터리로 대상을 바꾸고, Copilot처럼 홈 경로가 다른 플랫폼은 `globalRoot`를 쓴다.

### B. 데이터 계층 — 12개 도메인·23개 스택의 CSV 인벤토리

`catalog-summary.json`(verifiedAt `2026-12-21`)이 모든 수치의 단일 요약이다. 모든 CSV는 UTF-8이며 `.gitattributes`로 LF를 고정해 CRLF 체크아웃에서 스냅숏 SHA-256이 달라지지 않게 한다.

| 도메인(`--domain`) | 파일 | 행 | 핵심 열·역할 |
| :--- | :--- | ---: | :--- |
| `style` | `styles.csv` | 89(검색 가능 80, 활성 51) | 30열. Style ID·Aliases·Status(active 51·supplemental 29·deprecated 9)·Parent Style ID·Replacement Domain/ID·Preferred Mode(auto 79·dark 10)·rtl_level(full 53·partial 26·caveats 10)·AI Prompt Keywords·Implementation Checklist·Design System Variables |
| `product` | `products.csv` | 194 | Product Type·Keywords·1차/2차 스타일·랜딩 패턴·대시보드 스타일·색 초점·rtl_level(partial 93·full 70·caveats 31) |
| `color` | `colors.csv` | 194 | 제품 유형별 19색 토큰(Primary·On Primary·Secondary·Accent·Background·Foreground·Card·Muted·Border·Destructive·Ring 등) 1:1 정렬 |
| `ui-reasoning`(내부) | `ui-reasoning.csv` | 194 | UI_Category·Recommended_Pattern·Style_Priority·Color_Mood·Typography_Mood·Key_Effects·Decision_Rules(JSON)·Anti_Patterns·Severity |
| `typography` | `typography.csv` | 74 | 폰트 페어링·Mood·Google Fonts URL·CSS Import·Tailwind Config |
| `google-fonts` | `google-fonts.csv` | 1,934 | Family·Category(Sans Serif 715·Display 467·Handwriting 352·Serif 349·Monospace 51)·Variable Axes·Subsets·Designers·Popularity/Trending Rank |
| `ux` | `ux-guidelines.csv` | 141 | Accessibility 21·Forms 19·Animation 10·Maps 10·Layout 9·Interaction 9·Performance 8·Responsive 8·Feedback 8·Typography 7·Content 7·Navigation 6 등, Do/Don't·코드 예/나쁜 예·Severity |
| `chart` | `charts.csv` | 25 | 데이터 유형별 추천·비추천 차트, 사용량 문턱, 접근성 등급·위험·대체 |
| `landing` | `landing.csv` | 34 | Pattern ID·Aliases·섹션 순서·CTA 위치·색 전략·전환 최적화 |
| `gsap` | `motion.csv` | 20 | Intensity Tier(Subtle 7·Standard 8·Complex 5)·Duration·Easing·GSAP 코드·프레임워크 주석 |
| `icons` | `icons.csv` | 105 | Icon Name·Library·Import Code·Semantic Role·Allowed Contexts |
| `react` | `react-performance.csv` | 44 | React/Next.js 성능 패턴 |
| `web` | `app-interface.csv` | 32 | iOS/Android/React Native/Flutter 네이티브 UI 가이드 |
| 스택 23개 | `stacks/*.csv` | 1,355 | 13열. Status(active 1,284·deprecated 71)·Applies To(현재 메이저 버전)·Docs URL·Verified At |

- 스타일 89행의 유형 분포는 General 48·Mobile 17·BI/Analytics 10·Landing Page 8·Platform/System 5·Platform/Material 1이고, 활성 51개는 일반 시각 계열 43·모바일 전용 2·공식 플랫폼/디자인 시스템 4(Fluent 2·Shopify Polaris·Adobe Spectrum·Apple Native Experience)·플랫폼 머티리얼 1(Liquid Glass)·분석 코어 1을 덮는다. Material 3 Expressive는 모바일 변형, Spectrum 2는 supplemental이다. 랜딩 구조 34개는 시각 스타일과 경쟁하지 않도록 별도 데이터셋에 둔다.
- 스택 23개는 React(66행, active 64)·Next.js(60)·Vue(49)·Svelte(55, deprecated 11)·Astro(53)·Nuxt.js(67)·Nuxt UI(92)·Angular(50)·Laravel(50)·SwiftUI(50)·React Native(51)·Flutter(52)·Jetpack Compose(52)·HTML+Tailwind(59)·shadcn/ui(68)·Three.js(53)·JavaFX(75)·WPF(56)·WinUI(59)·Avalonia(56)·Uno(59)·UWP(55, 전부 deprecated 레거시 전용)·PySide6/Qt(68)이다.
- 별도 카탈로그로 Google Fonts 라이선스 메타데이터(433 KB, 1,934개 승인 + 검토 보류 8개 패밀리 `Edu NSW ACT Cursive`·`Google Sans Flex` 등)·Phosphor 업스트림 매니페스트(824 KB, 1,512개 아이콘)·`data-provenance.json`(58개 레코드: reasoning 33·dataset-contract 16·style 7·catalog-snapshot 2; 신선도 정책 manual-verified 365일·needs-review 90일)를 둔다.

### C. 검색 엔진 — BM25 + 동의어 정규화 + 도메인 라우팅 + 기권 판정

`core.py`(1,341줄)가 문서와 질의를 같은 토크나이저로 접는다. 순서는 (1) 소문자화, (2) 아랍어 하라카트·타트윌 제거, (3) 250개 동의어 사전의 최장 일치 치환(비ASCII 151개: 아랍어·중국어 간체/번체·일본어·포르투갈어 별칭, `a11y→accessibility`, `dark-mode→dark`, `e-commerce→ecommerce` 등), (4) `[^\w\s]` 제거, (5) 길이 2 이상 토큰, (6) 23개 불용어 제거다. IDF는 표준 BM25+ 형태다.

$$
\mathrm{idf}(t) = \ln\left(\frac{N - n_t + 0.5}{n_t + 0.5} + 1\right), \qquad \mathrm{score}(q, d) = \sum_{t \in q} \mathrm{idf}(t) \cdot \frac{f(t, d) \cdot (k_1 + 1)}{f(t, d) + k_1\left(1 - b + b \cdot \frac{|d|}{\mathrm{avgdl}}\right)}
$$

$k_1 = 1.5$, $b = 0.75$이고 질의어는 문서 빈도로만 가중된다. 점수만으로 결과를 내지 않고 **기권 판정**을 통과해야 결과를 낸다.

$$
\mathrm{abstain} = [\mathrm{top} \le \tau_{\mathrm{score}}] \quad \lor \quad [\mathrm{cov}(q) < \tau_{\mathrm{cov}}] \quad \lor \quad [\mathrm{top} - \mathrm{runner} < \tau_{\mathrm{margin}}]
$$

여기서 $\mathrm{cov}(q)$는 질의 토큰 중 색인 어휘에 존재하는 비율이다. 도메인별 점수 하한은 측정된 캘리브레이션(`_SEARCH_CALIBRATION_VERSION = "2026-08-12-v1"`)으로 고정된다: style 4.3, landing 4.0(커버리지 0.5 추가), product 6.0, icons 5.8, react 3.3, 나머지 0.0; 스택은 3.6과 커버리지 1/3이다. 기권하면 0건과 함께 `difflib.SequenceMatcher` 유사도 0.72 이상인 최근접 어휘 제안(6개)을 내고, 에이전트는 "이건 데이터베이스 일치가 아님"이라고 밝히도록 SKILL.md가 지시한다.

점수 밖의 **정확 신원 경로**가 4개 있다.① 스타일 신원(`Style ID`·`Style Category`·`Aliases`)이 질의와 일치하거나 질의에 포함되면 BM25를 건너뛰고 그 행을 돌려준다. 폐기 스타일이면 `Parent Style ID`로 상위 스타일을 찾거나 `Replacement Domain`/`Replacement ID`로 도메인 간 리다이렉트를 반환한다. ② 랜딩 패턴 신원도 동일하다. ③ 색 도메인 질의가 `#RRGGBB`이면 19개 색 열의 정확 일치를 찾는다. ④ 스택 질의가 공백 없는 6자 이상 식별자면 전 스택 행의 6개 필드에서 단어 경계 정규식으로 정확히 1건일 때만 반환한다(낮은 IDF로 묻히는 `tableview`·`atlantafx` 같은 API 이름 구제). 기본 스타일 검색은 `Status == active`만으로 말뭉치를 피팅하고, RTL 필터 `--rtl[=full|partial|caveats]`는 랭킹 뒤·`-n` 절단 전에 거른다.

**도메인 라우팅.** `--domain`을 생략하면 도메인 키워드 사전(제품은 `products.csv`의 194개 라벨로 동적 로드)으로 점수를 매긴다. 키워드 구절 하나당 단어 수 × 2점(제품 도메인만 × 1), 색상 16진수 패턴이면 color에 +2점, 동점은 고정 우선순위(`ux` → `product` → `style` → `color` → `typography` → `google-fonts` → `chart` → `landing` → `icons` → `gsap` → `react` → `web`)로 깬다. 라우팅 전용 어휘는 도메인별 재작성 표로 치환된다(예: `ux`에서 `wcag→accessibility`, `icons`에서 `lucide→None`, `gsap`에서 `scrolltrigger→scroll`). `icons`에 `lucide`가 있으면 Lucide 아이콘을 데이터가 제공하지 않으므로 0건으로 기권한다.

**스택 세대 라우팅.** `WEB_STACK_CURRENT_MAJORS`(react 19, nextjs 16, vue 3, svelte 5, astro 7, angular 22, html-tailwind 4, nuxtjs 4, nuxt-ui 4)와 `STACK_CURRENT_VERSIONS`(react-native 0.86, flutter 3.44, jetpack-compose 1.11, avalonia 12, winui 3, javafx 26, threejs 0.185, laravel 13, pyside6-qss 6.12 등)를 기준으로, 질의가 명시적 구버전(`Svelte 4`, `Next.js 15`)을 요청하면 `deprecated` 행만, 아니면 `active` 행만 피팅한다. 코드 이름이 붙은 구버전 질의에 해당 레거시 행이 없으면 섞지 않고 0건으로 기권한다. UWP처럼 레거시 전용 스택은 신규 앱 질의에서 후속 스택을 권하는 행을 우선 반환한다. shadcn은 `base ui`·`react aria`·`radix`/`aschild` 질의에 맞는 `Applies To`의 `base=` 표시로 행을 거른다.

### D. 추론 계약 — 닫힌 결정 규칙 문법과 194개 산업 프로파일

`ui-reasoning.csv`의 194개 행은 제품 유형마다 추천 패턴, 스타일 우선순위(`+` 구분), 색 무드, 타이포 무드, 핵심 효과, 안티패턴, Severity, 그리고 `Decision_Rules` JSON을 가진다. 194개 전부가 결정 규칙을 갖고, `reasoning_contract.py`(123줄)가 이를 **실행하지 않는 닫힌 문법**으로 검증·적용한다.

- **조건**: `must_have`와 35종의 `if_*` 신호 조건(`if_mobile`·`if_trust_needed`·`if_ux_focused`·`if_conversion_focused`·`if_light_mode_needed`·`if_content_focused`·`if_low_performance`·`if_dashboard`·`if_luxury`·`if_large_dataset`·`if_engagement_metric`·`if_discovery_focused`·`if_data_heavy`·`if_pre_launch`·`if_video_ready`·`if_checkout`·`if_hero_needed`·`if_medication`·`if_gamification`·`if_children`·`if_boutique`·`if_creative_field`·`if_minimal_portfolio`·`if_competitive`·`if_casual`·`if_collaboration`·`if_meditation`·`if_health`·`if_delivery`·`if_experience_focused`·`if_personalized`·`if_salary_focused`·`if_crop_focused`·`if_team_collaboration`·`if_booking`). 각 조건은 고정된 신호 단어 튜플에 단어 경계 정규식으로 매핑된다.
- **동작**: `style:<kebab-id>`, `constraint:<token>`, `pattern:<문자열>`, `mode:dark|light`의 4종. 토큰은 `^[a-z0-9]+(?:-[a-z0-9]+)*$`로 제한되고, 중복 키·알 수 없는 조건·중복 동작은 파싱 시점에 `ValueError`로 거부된다.
- **발화 통계**(194행 실측): `must_have` 115행, `if_mobile` 45, `if_trust_needed` 44, `if_ux_focused` 38, `if_conversion_focused` 16, `if_light_mode_needed` 13, `if_content_focused` 10, `if_low_performance` 6, `if_dashboard` 5, 나머지 조건은 1–3행씩이다.

발화하면 감사 흔적(`activated`)과 함께 조건 순서대로 `style_ids`·`constraints`·`pattern`·`mode`를 덮어쓴다. 그리고 **정규 추론이 어휘 후보보다 우선한다**: `_select_best_match`는 `Style_Priority`의 각 참조를 신원 해석해 BM25 상위 3개에 밀리지 않고 직접 선택한다. 우선순위 토큰은 `_resolve_style`로 스타일 표에 사상되고, 이 목록은 variance 편향·블러 계열 제외와 고밀도 앱 우선순위 추가·라이트 전용 필터 규칙으로 수정된다.

**색 모드 해소.** 스타일·팔레트·안티패턴이 서로 다른 CSV에서 독립 랭킹되던 모순을 막기 위해, 먼저 모드를 하나로 정한다. 조건은 질의의 다크 요청(부정 표현 `without dark mode`는 제거)·스타일의 `Preferred Mode == dark` 또는 dark-primary 표지·결정 규칙의 `mode`이고, 명시적 `light mode` 질의가 있으면 라이트다. 팔레트의 배경이 어두운지는 WCAG 상대 휘도로 판정한다.

$$
L = 0.2126 R + 0.7152 G + 0.0722 B, \qquad \mathrm{dark} \iff L(\mathrm{Background}) < 0.18
$$

(선형화는 sRGB $c \le 0.04045$ 구간에서 $c/12.92$, 나머지 $((c+0.055)/1.055)^{2.4}$.) 라이트 제품 팔레트에 다크 모드가 필요하면 브랜드 색(Primary·Accent 등)은 유지하고 표면만 `#0F172A`·`#111827`·`#1E293B`·`#334155`·`#F8FAFC`로 파생하며, 반대의 경우 `#F8FAFC`·`#FFFFFF`·`#E2E8F0`·`#CBD5E1`·`#0F172A`로 파생한다. 포커스 링은 배경 대비

$$
\mathrm{CR}(a, b) = \frac{L_{\max} + 0.05}{L_{\min} + 0.05} \ge 3
$$

인 첫 후보(Ring → Accent → Primary → `#60A5FA`)를 고르고, 아웃라인 버튼 텍스트는 Primary와 배경의 대비가 4.5 이상이면 Primary, 아니면 Foreground를 쓴다. 모드와 어긋나는 안티패턴 절(`+` 구분 절 분리)은 삭제하고, 라이트 결과에서 "avoid dark mode"가 남으면 다크 지원 라벨에 "but avoid for this product"를 덧붙인다.

### E. 디자인 시스템 생성기 — 5개 도메인 병렬 검색, 디자인 다이얼, 토큰, 영속화

`DesignSystemGenerator.generate()`의 흐름은 저널의 다이어그램과 같지만 규칙이 더 구체적이다.

1. **제품 검색**: 질의를 `product` 도메인에 1건 검색해 `Product Type`을 얻는다. 0건이면 `General`이 된다.
2. **추론 조회**: `UI_Category` 정확 일치로 추론 행을 찾고 `Decision_Rules`를 적용한다. 미일치 시 기본값(Hero + Features + CTA, Minimalism·Flat Design, Professional·Clean, Medium)으로 내려가고 `reasoning_default: true`·`source_identities.reasoning: null`로 출처를 투명하게 표시한다.
3. **5개 도메인 검색**: `product` 1건, `style` 3건, `color` 5건, `landing` 2건, `typography` 2건. 쿼리는 도메인별로 다르게 조립된다. 스타일은 `질의 + 제품 + 제약 + 우선 스타일 상위 2개`, 색은 `color_mood + 질의 + 제품`, 타이포는 `typography_mood + …`, 랜딩은 추론 패턴이 랜딩 신원에 정확히 있으면 패턴만 질의한다(제품 문구를 섞으면 토큰 커버리지가 문턱 아래로 떨어지기 때문).
4. **모드·스타일·팔레트·타이포 확정**: 모드를 먼저 정하고 모드에 맞는 팔레트를 고른다. 타이포는 랭킹 상위 결과를 쓰며, 미리보기 언어가 중국어 간체/번체면 라틴 무드 랭킹 대신 `typography.csv`의 `Chinese Simplified`/`Chinese Traditional` 행으로 바꿔 CJK 글리프를 보장한다.
5. **패턴 확정**: 추론 패턴과 이름이 같은 랜딩 행을 우선한다. 밀도 다이얼 ≥7이거나 내부 도구 질의(`admin`·`back-office`·`operations`·`erp`·`console`·`internal tool`·`control panel` 등)이고 랜딩 패턴이 랜딩성 마커를 포함하면, 마케팅 구조 대신 내장 앱 셸 패턴(`Sidebar / Top Navigation > Filter & Search Bar > KPI / Status Strip > Primary Data Table > Detail Panel`)으로 대체하고 `source_derivations.pattern = "app_shell"`을 남긴다. 같은 조건에서 유리·블러 계열 스타일(Glassmorphism·Liquid Glass·frosted glass 등)은 우선순위에서 제외하고 `Data-Dense Dashboard`·`Flat Design`·`Minimalism & Swiss Style`·`Real-Time Monitoring`을 뒤에 붙인다.

**디자인 다이얼 3종**(선택, 1–10). 값은 3구간(1–3·4–7·8–10)으로 이산화된다.

| 다이얼 | 낮음(1–3) | 중간(4–7) | 높음(8–10) |
| :--- | :--- | :--- | :--- |
| `--variance` | Centered / Minimal — `Minimalism`·`Exaggerated Minimalism` 키워드를 스타일 우선순위 맨 앞에 삽입 | Balanced / Modern | Bold / Asymmetric — `Brutalism`·`Bento Grids` 키워드를 맨 앞에 삽입 |
| `--motion` | Subtle — `motion.csv`에서 Intensity Tier 일치 스니펫을 골라 부착 | Standard | Complex |
| `--density` | Spacious — 간격 7토큰 `4/8/24/32/48/64/96 px` | Standard — `4/8/16/24/32/48/64 px` | Dense / Dashboard — `2/4/8/12/16/24/32 px`, 앱 셸·블러 제외 |

다이얼과 스타일이 충돌하면(예: 밀도 ≥7 + 블러 계열 스타일) 조용히 덮지 않고 `dial_conflicts`에 기록한다. 아무 다이얼도 주지 않으면 이전 동작과 정확히 같다.

**토큰 내보내기.** `--tokens dtcg`는 W3C Design Tokens Community Group JSON(`$value`/`$type`)으로 color 16개 의미 엔트리·font(heading/body)·`semantic` 참조 계층(`{color.primary}` 등)·선택적 `space` 계층(밀도 스케일)을 내고, `--tokens css`는 자매 스킬 `design-system/scripts/generate-tokens.cjs`와 같은 이름의 `:root` 변수(`--color-primary`, `--font-heading`, …)를 낸다. 결과가 다크 모드면 해소된 다크 값을 내고 `$description`에 모드를 기록한다. 토큰은 master 수준 전용이며 `--page` 오버라이드는 토큰을 내지 않는다.

**영속화(Master + Overrides).** `--persist --output-dir <project-root> -p "Name"`은 `design-system/<slug>/MASTER.md`를 쓰고, `--page dashboard`는 `pages/dashboard.md`를 추가한다. 프로젝트 slug는 유니코드 문자·숫자·`_`·`-`만 남기고(결합 마크 보존) `/`·`\`·`.`를 `-`로 접어 경로 탈출을 불가능하게 하며, 80바이트를 넘으면 SHA-1 앞 8자리를 붙여 서로 다른 이름이 같은 경로로 충돌하지 않게 한다. 파일은 임시 파일에 쓰고 fsync한 뒤 **`os.link`로 원자적 게시**해, `--force` 없이는 기존 파일이 절대 덮이지 않는다(이미 있으면 `skipped_exists`). `--preview`는 자기 완결 `preview.html`을 MASTER.md 옆(또는 `--output-dir`/임시 경로)에 쓰고, `--lang`·`--direction`·`--ui-direction`으로 언어·방향을 명시하거나 질의/프로젝트 이름의 문자에서 추론한다(아랍어/히브리어 → `ar`/`he`+RTL, 한자 전용 문자 집합으로 간체/번체 판별, 가나·한글은 중립, 숫자만으로는 추론하지 않음).

### F. 진화·검증 — 92사례 등급 기반 검색 평가와 카탈로그 거버넌스

2026-08-13 완료된 9단계 개편의 핵심 산출물은 **사람이 등급을 매긴 관련도 코퍼스**다. `scripts/evaluate-relevance.py`는 `relevance-cases.json`(92사례: 검색 78·라우팅 8·디자인 시스템 일관성 8, 추가로 타이포 교정 5, 하드 네거티브 210 검사)을 교정 47사례와 **홀드아웃 45사례로 나누고**, 각 사례의 판정 identity를 질의·도메인·스택과 함께 저장한다. 등급은 2(직접 답)·1(유용하나 덜 구체적)·0(무관, 목록에 없으면 암묵 0)이다. 지표는 P@1, P@3, MRR@3, nDCG@3, 하드 네거티브 기권율, 라우팅 정확도, 타이포 교정@3, 디자인 시스템 일관성 8종이고, `relevance-thresholds.json`이 런타임·오라클 바이트의 SHA-256 지문과 함께 **잠정 회귀 게이트**(최종 품질 목표 아님)를 선언한다. 홀드아웃 분할은 "랭킹 가중치 조정에 사용 금지"라고 명시되고, 제안된 최종 목표(P@1 0.8, MRR@3 0.88, nDCG@3 0.92, 기권 0.95, 타이포 교정 0.85, 일관성 0.9, 라우팅 0.93)는 두 번째 사람 판정 검토 전까지 승격되지 않았다.

**테스트·CI·거버넌스.** 메인 스킬의 Python 테스트 30파일(307개 테스트, 로컬 실행 OK·2 skip)이 검색·색 인덱스·데이터 계약·스타일 분류·포르투갈어/CJK 별칭·RTL·flex/문자 레이아웃·폼 오류·접근성·지도·IME Enter·프리뷰·영속화 slug·텍스트 잘림·침묵 모션·자동 스택 신선도를 검증한다. 저장소 전체로는 `test_*.py` 129파일·테스트 함수 1,323개(형제 스킬 6개의 테스트 포함), Playwright E2E 14스펙, Next.js 14 갤러리 테스트 3파일이 있다. `verify:data`는 CSV 계약(`validate-csv.py`) → 의미 검증(`validate_data.py` 1,103줄) → 에이전트 가이드 → 카탈로그 요약 → Python 테스트 → 관련도 평가 → 도메인 스모크 12/12 → 스택 스모크 23/23 → 자산 동기 검사를 하나로 묶고, CI(`tests.yml`)는 `pytest .claude/skills` 전체와 Playwright·갤러리 빌드·두 OS(ubuntu·windows) npm tarball 스모크를 돌린다. 카탈로그 갱신은 `refresh-catalogs.yml`이 매주 월요일 03:17 UTC에 Google Fonts Developer API와 고정 Phosphor 패키지를 읽어 후보·통합 diff 아티팩트만 만들고 **커밋·PR·머지하지 않는다**; 유지보수자가 라이선스·관련도 보고서를 검토해 수동 승격한다. 릴리스는 semantic-release가 Conventional Commits로 만들고, `bump-versions.yml`이 `skill.json`·`plugin.json`·`marketplace.json`을 맞춘다.

### G. 설치·사용 명령

```bash
# Claude Code 마켓플레이스
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill

# GitHub CLI
gh skill install nextlevelbuilder/ui-ux-pro-max-skill .claude/skills/ui-ux-pro-max

# CLI 설치(26개 플랫폼; npm 패키지명은 ui-ux-pro-max-cli, 명령은 uipro)
npm install -g ui-ux-pro-max-cli
uipro init --ai claude          # .claude/skills/ 에 오케스트레이터 + 형제 스킬 6개
uipro init --ai cursor --global # 홈 디렉터리 전역 설치
uipro init --ai claude --dry-run  # 쓰기 없이 미리보기
uipro uninstall --ai claude

# 디자인 시스템 생성(ASCII 기본, markdown/json 가능)
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "beauty spa wellness" --design-system -p "Serenity Spa"

# 도메인 검색
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "error summary validation" --domain ux
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "glassmorphism" --domain style
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "dashboard" --domain style --rtl=full

# 스택 가이드라인(23개)
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "form validation" --stack react

# 디자인 다이얼·토큰·영속화·프리뷰
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "internal analytics dashboard" --design-system --variance 8 --motion 7 --density 8 -p "Ops Console"
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "fintech dashboard" --design-system --tokens dtcg
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "SaaS dashboard" --design-system --persist --tokens css --preview -p "MyApp" --output-dir "$(pwd)"
```

SKILL.md의 질의 계약은 새 프로젝트/전역 방향이면 `--design-system`, 특정 문제나 컴포넌트 버그면 명시적 `--domain` 하나, 알려진 스택의 구현 질문이면 `--stack` 순서로 가장 작은 모드를 고르고, 질의는 의도 하나·의미 있는 용어 2–5개로 쓰고 결과의 도메인·top identity·제품 적합성을 확인한 뒤 적용하게 한다. 0건이면 한 번만 좁혀 재시도하고, 그래도 없으면 지어내지 않고 기본값 폴백임을 밝히며, 검증되지 않은 출력은 영속화하지 않는다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 정량 요약(2026-12-23 조회·실측)

| 항목 | 값 |
| :--- | :--- |
| 스타 / 포크 / 워처 | 167,351 / 17,505 / 628 |
| 열린 이슈 / PR | 55 / 45(합계 open issues 100) |
| 생성 / 최근 push | 2025-11-30 11:36 UTC / 2026-12-23 01:04 UTC |
| 머지 PR / 기여자 | 297 / 30 |
| 공개 릴리스 / 최신 | 30 / `v2.15.0`(2026-08-13 17:10 UTC) |
| 최신 태그 이후 `main` | 커밋 186개, 미릴리스 |
| 라이선스 / 주 언어 | MIT / Python(2.22 MB) |
| 파일 수(비 `.git`) / 크기 | 813 / 약 26 MB |
| 번들 스킬 | 7개(오케스트레이터 + 형제 6) |
| 지원 설치 플랫폼 | 26개 |
| 검색 도메인 | 12개(스택 제외) |
| 스택 CSV / 가이드라인 행 | 23개 / 1,355행 |
| 메인 스킬 Python 테스트 | 30파일, 307개(로컬 실행 OK) |
| 관련도 코퍼스 | 92사례(교정 47·홀드아웃 45), 하드 네거티브 210 |
| npm `ui-ux-pro-max-cli` | 2.15.0, 최근 30일 92,456 다운로드, unpacked 4.66 MB |

### B. 카탈로그 커버리지(v2.15.0 태그 → 현 `main`, `catalog-summary.json`)

| 항목 | `v2.15.0`(2026-08-13) | 현 `main`(2026-12-21) | 증감 |
| :--- | ---: | ---: | ---: |
| 스타일 전체 / 검색 가능 | 88 / 79 | 89 / 80 | +1 / +1 |
| 활성 / supplemental / deprecated | 50 / 29 / 9 | 51 / 29 / 9 | +1 / 0 / 0 |
| 제품 유형 / 팔레트 / 추론 프로파일 | 192 | 194 | +2 |
| UX 가이드라인 | 119 | 141 | +22 |
| 스택 / 스택 가이드라인 | 22 / 1,260 | 23 / 1,355 | +1 / +95 |
| GSAP 프리셋 | 17 | 20 | +3 |
| Google Fonts / 큐레이션 아이콘 | 1,934 / 105 | 1,934 / 105 | 0 |
| 폰트 페어링 / 차트 유형 | 74 / 25 | 74 / 25 | 0 |

### C. 검색 관련도 실측(로컬 `evaluate-relevance.py`, 92사례)

| 지표 | 전체(92) | 교정(47) | 홀드아웃(45) | 제안 최종 목표 |
| :--- | ---: | ---: | ---: | ---: |
| 라우팅 정확도 | 1.000 | 1.000 | 1.000 | 0.93 |
| P@1 | 0.821 | 0.900 | 0.737 | 0.80 |
| P@3 | 0.393 | 0.408 | 0.377 | — |
| MRR@3 | 0.876 | 0.933 | 0.816 | 0.88 |
| nDCG@3 | 0.866 | 0.920 | 0.809 | 0.92 |
| 하드 네거티브 기권율 | 0.981 | 1.000 | 0.962 | 0.95 |
| 타이포 교정@3 | 1.000 | —(0사례) | 1.000(5사례) | 0.85 |
| 디자인 시스템 일관성 | 1.000 | 1.000 | 1.000 | 0.90 |

P@3이 낮은 것은 등급 2를 기대한 사례에서 등급 1이나 0이 상위 3위 안에 섞인다는 뜻이고, 홀드아웃 P@1 0.737은 교정 분할보다 일반화가 어렵다는 것을 보여준다. 하드 네거티브 210검사는 도메인·스택 교차의 무관한 질의에 기권하는지 본다. 이 표는 **검색 관련도**의 측정이며 생성된 UI 품질의 측정이 아니다.

### D. 버전·문서 정합성 대조 — 태그·npm·main·README

| 표면 | 주장·상태 |
| :--- | :--- |
| `v2.15.0` 릴리스 노트·npm 2.15.0(2026-08-13) | 스타일 79 검색 가능·50 활성, 제품 192, UX 119, 스택 22·1,260행, 관련도 90사례 |
| 현 `main` README·SKILL.md·`catalog-summary` | 스타일 80 검색 가능·51 활성, 제품 194, UX 141, 스택 23·1,355행, 관련도 92사례 |
| README 기능 목록 | "22 Tech Stacks"로 적고 표에도 22개(플러그인 설명·카탈로그·SKILL.md 설명은 23개, `pyside6-qss` 누락) |
| `.claude-plugin/plugin.json` | "23 stacks"(PySide6/Qt 포함) |
| `skill.json` 설명 | "22 tech stacks" |
| SKILL.md "Available stacks" 목록 | 22개 이름만 나열(`pyside6-qss` 없음) |
| `search.py` 사용법 docstring | 스택 16개 이름만 나열(laravel에서 끝) |
| README "What's New in v2.0" 예시 출력 | 패턴 `Hero-Centric + Social Proof`·Primary `#E8B4B8`을 보여주지만, 실제 `search.py "beauty spa wellness service" --design-system`은 `Hero + Testimonials + CTA`·Primary `#EC4899`·Accent `#8B5CF6`을 낸다(예시 박스가 낡음) |
| 저장소 `cli/package.json` | 2.5.0(태그·main 모두), npm 게시본은 2.15.0 |
| Release 워크플로 | 2026-08-13 이후 `main` 푸시마다 실패: `EINVALIDNPMTOKEN Invalid npm token`과 GitHub 이슈 생성 422 |

### E. 구조 비교 — 디자인 지식 스킬·코퍼스의 위치

| 축 | UI/UX Pro Max | awesome-design-md | Impeccable | Stitch Design Skills |
| :--- | :--- | :--- | :--- | :--- |
| 지식 단위 | 12개 도메인 CSV + 23개 스택 CSV(약 4,400행) | 브랜드 134개의 `DESIGN.md`(토큰 10,834) | 62개 결정론 규칙(슬롭 31·품질 31) | `SITE.md`·`DESIGN.md`·토큰 파일 |
| 검색·소비 | BM25 + 동의어 + 라우팅 + 기권, Python 표준 라이브러리 | 파일 선택·참조 | 정규식·정적 HTML·CDP 3엔진 | 4단계 게이트·AST 검사 |
| 결정 산출 | 디자인 시스템(패턴·스타일·색·타이포·효과·안티패턴) + 토큰 JSON/CSS | 텍스트 계약 | 판정·수정 피드백 | 지침·검증 |
| 기계 검증 | 307 단위 테스트·12/23 스모크·92사례 관련도·14 E2E | 14,959 경로 참조 | 24명령·45플레이북·SARIF | 게이트·검사기 |
| 유통 | 26개 플랫폼 CLI, 7개 스킬 번들 | 정적 코퍼스 | 20개 하네스 훅 | Stitch MCP |
| 차별점 | 오프라인·결정론적 검색과 생성기, 측정된 관련도 게이트 | 브랜드 지식 | 슬롭 검출 | 디자인-투-코드 |

차별점은 **모델 호출 없이·네트워크 없이·표준 라이브러리만으로** 지식 검색과 디자인 시스템 합성을 한다는 점이다. 임베딩·벡터 DB·그래프 DB는 "어휘 검색이 병목이라는 증거가 없다"는 이유로 명시적으로 거부되었고, 재검토 조건도 "측정된 패러프레이즈 재현율이 지배적 실패가 될 때"로 못 박혀 있다. 그 대가로 의미 일반화는 동의어 사전·도메인 재작성·정확 신원 경로에 의존한다.

---

## 4. 한계점 및 실패 모드 (Limitations & Trade-offs)

1. **검색 평가는 UI 품질이 아니다**. 관련도 지표는 사람이 매긴 등급 위에서 검색·라우팅·일관성만 잰다. 생성된 페이지가 미적으로 낫는지, 사용성이 개선되는지는 통제 벤치마크가 없다. README의 before/after는 "커뮤니티 제공 예시이며 공식 데모·벤치마크·런타임 테스트가 아니다"라고 스스로 밝히고, 홍보하는 3Dviz GIF도 "벤치마크가 아닌 시각적 영감"이라는 출처 고지를 단다. 별점 16.7만은 마케팅·바이럴과 무관하지 않으므로 채택 근거는 별점이 아니라 코드·데이터·측정에 두어야 한다.
2. **문서·매니페스트·릴리스 드리프트**. 현 `main`의 카탈로그는 v2.15.0 태그보다 앞서 있지만(파일 186커밋), 최신 GitHub 릴리스와 npm 게시본은 2026-08-13의 v2.15.0이다. Release 워크플로가 `EINVALIDNPMTOKEN`과 GitHub 이슈 생성 422로 매 푸시 실패해 새 태그·npm 출판이 멈춰 있고, `cli/package.json`은 2.5.0에 머물러 있다. 따라서 `README`의 최신 수치(80/51·194·141·23·1,355·92사례)는 `main` 기준이며, `uipro init`으로 설치되는 패키지는 더 오래된 자산(79/50·192·119·22·1,260·90사례)을 싣는다. README·`skill.json`·SKILL.md의 "22 Tech Stacks"와 플러그인 설명·카탈로그의 23개, SKILL.md 스택 목록의 `pyside6-qss` 누락, `search.py` docstring의 16개 나열도 같은 표면에서 어긋난다.
3. **어휘 검색의 구조적 한계**. BM25는 패러프레이즈에 약하고, 홀드아웃 P@1 0.737·MRR@3 0.816이 그 비용이다. 의미 일반화는 250개 동의어(비ASCII 151개, 아랍어·중국어 간체/번체·일본어·포르투갈어에 집중)와 도메인 재작성·정확 신원 경로로 보완될 뿐이며, 한국어·스페인어·독일어 등 별칭이 없는 언어의 긴 질의는 미매칭되기 쉽다. 타이포 교정은 편집 거리비 0.72 이상의 어휘 제안에 의존하고, `lucide` 아이콘처럼 데이터가 없는 라이브러리는 기권한다.
4. **규칙 기반 생성기의 표현 한계**. 제품 유형 매칭은 `Product Type` 정확 일치이므로 새로운 제품 서술은 194개 중 하나로 떨어지거나 `General` 기본값으로 간다. 스타일 선택은 추론 우선순위가 어휘 후보를 덮어쓰는 결정론적 구조라 같은 제품·같은 카테고리에서는 출력이 거의 고정된다(여러 안 중 선택을 제시하지 않음). 색 모드 파생은 의미 표면 7–8개 토큰을 바꾸는 수준이고 상태·데이터 시각화 색까지 재설계하지 않는다. 다이얼 충돌은 보고만 하며 자동 해결하지 않는다.
5. **형제 스킬의 번들 부담과 외부 의존**. `uipro init`은 오케스트레이터만이 아니라 `claudekit` 저작 형제 스킬 6개를 함께 설치한다. `ui-styling`은 5.8 MB(캔버스용 TTF 54개·OFL 27개 5.5 MB 포함)로 설치 크기의 대부분을 차지하고, `design`은 로고·아이콘·CIP 이미지 생성을 위해 Gemini·MuAPI·MartLLM·WorldRouter API 키를 선택적으로 요구한다. README의 "Basic vs Premium" 표는 브랜드·로고·CIP·배너·슬라이드·아이콘을 Premium 기능으로 소개하지만, 같은 내용의 형제 스킬이 이미 공개 저장소에 번들되어 있어 포지셔닝 설명이 지금의 저장소 구성과 어긋난다.
6. **문맥 비용과 설치 제약**. 오케스트레이터 `SKILL.md`는 18.7 KB, `references/quick-reference.md` 28.0 KB, `pro-rules.md` 11.3 KB다. SKILL.md는 빠른 참조를 상시 로드하지 않고 필요 시 읽게 하지만, 설명문 하나하나가 이미 상시 문맥에 들어간다. 저장소 전체 ZIP은 813파일이라 Claude.ai의 "Upload a skill" 200파일 제한을 넘어 수동 업로드용 ZIP을 따로 제공하지 않고, 초기 v2.5.1 이전에는 심링크 때문에 마켓플레이스 설치가 실패했다.
7. **스택 가이드라인의 수동 신선도**. 23개 스택의 `Applies To`·`STACK_CURRENT_VERSIONS`·`Verified At`은 사람이 관리한다. 버전 라우팅은 질의에 메이저 번호가 있을 때만 작동하고, `Three.js r185` 같은 `rN` 표기·마이그레이션 의도 단어(`migrate`·`upgrade` 등)에 의존하는 휴리스틱이므로 "2026년 최신 Next.js" 같은 서술은 현재 행으로, "Next.js 15" 같은 명시는 레거시로 간주된다. 버전 번호가 없으면 현재 행만 보인다. UWP는 전 행이 deprecated라 신규 앱에는 후속 스택 안내만 나온다.
8. **카탈로그 갱신의 사람 병목**. 주간 `refresh-catalogs.yml`은 Google Fonts Developer API 키(`GOOGLE_FONTS_API_KEY`)가 필요하고, 후보와 diff 아티팩트만 생성하며 자동 승격하지 않는다. 1,934개 폰트 중 8개 패밀리(`Edu NSW ACT Cursive` 등과 `Google Sans`·`Google Sans Flex`)는 공식 메타데이터에 정확한 패밀리 항목이 없어 검토 보류로 남아 있다. 카탈로그가 오래되면 검색 결과가 최신 폰트·아이콘을 모른다.
9. **번역·표면의 비대칭**. README는 12개 언어 번역 + 영어(13파일)이지만, 카탈로그 수치·설치 플랫폼 수가 바뀔 때마다 모두 동기화되어야 하고, 저장소 CLAUDE.md의 "22개" 같은 옛 수치가 남기 쉽다. SKILL.md·데이터·오류 메시지는 영어 전용이다.
10. **라이선스·출처 분리**. 코드·스킬은 MIT이고 Google Fonts는 OFL·Phosphor는 MIT·형제 스킬은 `claudekit` 저작이다. 생성된 UI의 권리와 각 폰트·아이콘 사용 조건은 사용자 몫이며, 외부 이미지 생성 API를 쓰는 형제 스킬은 각 공급자 약관·요금에 종속된다.

---

## 5. 연구 및 실무 활용 포인트 (Research Impact)

- **검색 관련도를 사람 등급 코퍼스로 고정하는 패턴**. 92사례를 판정 identity와 등급으로 고정하고 교정/홀드아웃으로 나누며, 런타임·오라클 파일의 바이트 SHA-256 지문과 잠정 회귀 게이트를 매니페스트에 저장하는 구조는 에이전트 스킬·문서 검색·RAG 라우터 어디에나 복제할 수 있는 최소 평가 계약이다. "스모크는 비어 있지 않음만 증명한다"는 저널의 경고와 홀드아웃 조정 금지 규칙이 특히 이식성이 높다.
- **데이터로서의 추론 규칙**. `Decision_Rules`를 코드가 아니라 JSON 데이터로 두고, 조건 36종·동작 4종의 닫힌 문법으로 파싱 시점에 검증하며, 발화된 규칙의 감사 흔적을 출력에 싣는 방식은 "프롬프트에 규칙 나열"의 비결정성을 데이터 계약으로 바꾼 구현이다. 새 조건·동작을 추가할 때 문법 테스트만 늘리면 되고, 규칙이 임의 코드를 실행하지 않는다.
- **오프라인·표준 라이브러리 검색의 사례**. 임베딩 없이 BM25 + 동의어 정규화 + 도메인 라우팅 + 기권 임계로 홀드아웃 P@1 0.74·MRR@3 0.82를 얻은 것은, 외부 네트워크·의존성 없이 배포돼야 하는 에이전트 스킬(로컬 CLI·플러그인·에디터 확장)에서 참조할 수 있는 기준선이다. 점수 하한·커버리지·마진을 도메인별로 따로 측정해 문턱으로 박은 점, 0건일 때 어휘 제안과 "목록에 없는 것"을 명시한 점도 함께 볼 만하다.
- **색·모드·접근성의 정합성을 수식으로**. 스타일·팔레트·안티패턴을 독립 랭킹한 뒤 사후 조정하는 대신, 모드를 먼저 정하고 WCAG 상대 휘도 0.18과 대비비 3·4.5를 사용해 팔레트를 파생·검증하며 모순 절을 삭제하는 순서는 디자인 시스템 생성기에서 재사용할 수 있는 작은 형식화다.
- **Master + Overrides 영속화와 DTCG 토큰**. `design-system/<slug>/MASTER.md` + `pages/<page>.md`의 계층 검색, slug의 경로 탈출 차단·80바이트 해시 접미, 임시 파일 + `os.link` 원자 게시, W3C Design Tokens JSON/CSS 이중 내보내기는 "생성 결과를 세션 너머로 보존한다"는 에이전트 산출물 관리의 좋은 참고 구현이다.
- **실무 진입점**. 새 프로젝트는 `--design-system -p "<이름>"`으로 패턴·스타일·팔레트·타이포·안티패턴을 한 번에 얻고, 구현 전 `--domain ux`/`--domain icons`로 접근성·컴포넌트 의미론을, 스택 확정 뒤 `--stack <stack>`으로 구현 세부를 보완하며, 대시보드는 `--density 7+`(또는 `--design-system` 질의에 admin/operations/erp 포함)로 앱 셸·고밀도 간격을 얻고, 결과를 `--persist --tokens css --preview`로 `design-system/`에 고정하는 흐름이 가장 빠르다. 디자인을 바꿀 때는 README의 "retheme" 프롬프트처럼 기존 컴포넌트 구조를 유지하고 의미 토큰을 재사용하는 절차가 권장된다.
- **연구·교육 활용**. 12개 도메인·23개 스택·194개 제품 추론 규칙은 UI/UX 의사결정의 공개 데이터셋에 가깝고, `data-provenance.json`의 58개 출처 레코드와 신선도 정책(manual-verified 365일·needs-review 90일)은 데이터 거버넌스 사례다. 다만 각 수치·문턱·버전은 릴리스·카탈로그 갱신 시점에 재측정해야 하며, 이 문서의 수치는 2026-12-23 10:2x KST의 `main` 스냅숏(커밋 `da1055e`)이다.
