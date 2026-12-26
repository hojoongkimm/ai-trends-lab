# 🧪 Gemini DemoLab (google-gemini/demolab): 제미나이 팀의 프런트엔드·딥리서치 스킬 4종 — 병렬 서브에이전트 리서치·3단 타이포그래피 규율·4K 멀티플레인 패럴랙스 RGBA 파이프라인·픽셀 대비 QA

- **Repository**: [google-gemini/demolab](https://github.com/google-gemini/demolab) · 자매 스킬 [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) · 스킬 규격 [agentskills.io](https://agentskills.io/) · 배포 [skills.sh](https://skills.sh)
- **Stars**: ⭐ 10,303 (forks 641, watchers 27, open issues 12, created 2026-10-20 10:05 UTC, last push 2026-12-24 15:00 UTC, 기본 브랜치 `main`), 커밋 **12개**, 기여자 API 4명(`genevieve-h` 5·`philschmid` 5·`ASCCJR` 1·`bebechien` 1), CODEOWNERS `@philschmid @osanseviero @fofr @markmcd`, 릴리스·태그 **없음**, GitHub 언어 **JavaScript**(42,498 B)·Python(6,066 B), **Apache-2.0**(`LICENSE`), 저장소 크기 62 KB, 플러그인 버전 **1.3.0**(루트 `plugin.json`·`.claude-plugin/plugin.json`·`.codex-plugin/plugin.json`·`.cursor-plugin/plugin.json`·`.agents/plugins/marketplace.json` 공통), 2026-12-26 14:15~14:50 KST `gh api`·얕은 클론(`19edd06`) 실측
- **Category**: `Skills` / Official-Vendor Agent Skill Pack (Frontend Design · Multi-Agent Research · Research Visuals · 2.5D Parallax)
- **Project**: Google Gemini 팀 명의의 공개 스킬 라이브러리 **Gemini DemoLab**. "창의적·프런트엔드·실험적 에이전트 스킬"을 표방하며, 제미나이 팀이 앱·웹 인터페이스·인터랙티브 데모를 만들고 재현하기 위해 쓰는 프롬프트·스크립트·레퍼런스를 `skills/` 아래 4개 스킬로 나눠 공개했다. `deep-research`(병렬 서브에이전트 딥리서치), `gemini-frontend-design`(프런트엔드 디자인 규율), `nano-banana-parallax`(4K 멀티플레인 2.5D 패럴랙스 사이트), `research-visuals`(연구 보고서 시각화, `deep-research`의 짝). README는 **"This is not an officially supported Google product"** 라고 밝히며 Google OSS 취약점 보상 대상도 아니라고 명시한다.
- **License / Runtime**: **Apache-2.0**. 스킬 본문은 Markdown(`SKILL.md` + `references/`), 실행 코드는 **Node.js ≥22**(`layer_pipeline.mjs` 743줄·`qa_capture.mjs` 358줄, 의존성 `@google/genai ^3.8.0`·`playwright ^1.52.0`·`sharp ^0.35.6`)와 **Python 3 표준 라이브러리**(`nb3.py` 161줄). 이미지 생성은 `GEMINI_API_KEY`(또는 `GOOGLE_API_KEY`)로 `gemini-nano-banana-3` 모델, 정적 QA는 Playwright Chromium 헤드리스 캡처를 쓴다. 기여는 Google CLA + Apache 2.0 헤더(`Copyright 2026 Google LLC`, `SPDX-License-Identifier: Apache-2.0`)가 전제다.
- **Key Themes**: 에이전트 스킬 4종과 6벌 플러그인 매니페스트 사영, `deep-research`의 3–5 비중복 하위 질문·서브에이전트당 8–12 검색 예산·지연 작업자 취소·1차 출처 인용 합성, `gemini-frontend-design`의 폰트 2종·본문 3크기·WCAG AA 4.5:1·히어로 카피 25단어·금지 패턴 목록(eyebrow·chip·button wall·01/02 번호), `nano-banana-parallax`의 3깊이 평면(`z-scene`/`z-mid`/`z-near`)·16:9 오버스캔 6–10%·동시 활성 4K 텍스처 ≤6·결정론 QA 훅(`?p=`·`?screenshot=1`·`?reducedMotion=1`), `check-contrast`의 중앙값·최악 15%·3×2 하위 셀·하단 30% 마지막 줄·`bg_std` 0.2 검사, `research-visuals`의 표는 네이티브·차트는 HTML/SVG 2x 캡처·컷아웃은 투명 RGBA, Nano Banana 3 Interactions API(`Api-Revision: 2026-05-20`) 계약, AI 심사 블라인드 평가 수치(딥리서치 >90%, 프런트엔드 67%/75%, 시각화 78/80·97.5%)

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

[agentskills.io](https://agentskills.io/)가 규정하는 "스킬"은 **과제가 필요한 순간에만 로드되는 가벼운 Markdown 묶음**이다. 모델을 파인튜닝하거나 매 프롬프트를 부풀리지 않고, 절차·디자인 방향·검증 기준을 그때그때 넣는다. Gemini DemoLab이 겨냥하는 병목은 모델 능력이 아니라 **모델이 습관적으로 내는 나쁜 기본값**이다.

1. **모델 특유의 디자인 버릇(slop).** 프런트엔드 요청에 모델은 습관적으로 (a) 따뜻한 베이지/크림 + 러스트 테라코타, 또는 (b) 짙은 슬레이트 + 네온 퍼플 글로우를 고른다. 히어로는 `좌측 H1 + 긴 문단 + 버튼 + 밑줄 링크 + 구분선 + 3–4개 스탯 열`의 50/50 템플릿으로 수렴하고, 그 위에 eyebrow(`.kicker`)·캡슐 배지·"LIVE" 점·`01/02` 번호를 얹는다. `gemini-frontend-design`은 이 **기본값을 이름으로 지목해 금지**하고 선택의 근거를 주제의 실제 재료·환경·청중으로 돌린다.
2. **딥리서치가 한 갈래 검색으로 무너진다.** 한 모델이 한 스레드에서 순차 검색하면 첫 질문 틀에 갇히고, 인용이 검색 스니펫에 기대고, 한 느린 작업자가 전체를 붙잡는다. `deep-research`는 질문을 **비중복 하위 질문 3–5개**로 쪼개 병렬 서브에이전트에 맡기고, 각자에게 **검색 8–12회 예산**, 1차 출처 검증, 부분 결과+남은 공백 반환을 요구한다.
3. **연구 보고서의 시각화가 장식으로 흐르거나 데이터를 왜곡한다.** 차트를 이미지 모델에 맡기면 숫자가 틀리고, 표를 PNG로 박으면 복사·검색이 안 된다. `research-visuals`는 **빼기(subtractive) 규율**과 **경로 라우팅**으로 고른다: 표·명세 매트릭스는 항상 네이티브 Markdown/HTML, 차트·타임라인·소프트웨어 흐름은 HTML+SVG(`google-chrome --headless=new … --force-device-scale-factor=2 --window-size=960,640`), 컷아웃·하드웨어·해부도는 투명 RGBA 나노 바나나 컷아웃 + HTML 리더선.
4. **2.5D 패럴랙스가 1장 배경 + 떠 있는 스티커로 끝난다.** 진짜 깊이는 배경(`z-scene`)·중경(`z-mid`)·근경(`z-near`) **3개 실제 이미지 평면**과 각기 다른 스크롤 속도에서 나오는데, 생성 모델은 평면을 섞거나 원근을 어긋나게 만든다. `nano-banana-parallax`는 장면마다 16:9 한 프레임으로 모든 구역을 계획하고, `z-scene`을 먼저 만들어 **눈으로 확인한 뒤에만** `z-mid`/`z-near`를 생성하는 게이트를 둔다.
5. **눈으로 훑는 QA는 저대비 작은 글씨를 놓친다.** 스크린샷을 봐도 지평선·나뭇가지·전경 소품에 걸친 마지막 줄이 흐릿한 걸 지나치기 쉽다. `nano-banana-parallax`는 모든 텍스트 박스의 계산된 색·폰트 크기·가중치·경계 상자를 DOM에서 뽑아 **픽셀 단위 WCAG 2.1 대비를 자동 검사**한다.
6. **정적 결과물에 비밀이 샌다.** 생성한 사이트가 API 호출을 하면 키가 번들에 남는다. `layer_pipeline.mjs`는 생성 시점에만 환경 변수에서 키를 읽고, **배포되는 정적 사이트는 런타임 API 호출 0·키 0**이라는 계약을 둔다.

응답은 4개의 `SKILL.md`(총 755줄, 49.8 KB) + 레퍼런스 2편 + Node/Python 스크립트 3개, 그리고 Context7·Claude Code·Codex·Cursor·Antigravity·skills CLI에 걸친 **6개 설치 표면의 매니페스트 6벌**이다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 트리 항목 37개, 파일 19개

| 영역 | 규모(실측) | 내용 |
| :--- | ---: | :--- |
| `skills/deep-research/` | `SKILL.md` 21줄·2,286 B | 병렬 서브에이전트 딥리서치 절차 5단계 |
| `skills/gemini-frontend-design/` | `SKILL.md` 245줄·15,982 B | 시각 방향·타이포·히어로·금지 패턴·배달 전 체크리스트 5장 |
| `skills/nano-banana-parallax/` | `SKILL.md` 459줄·26,663 B, `references/prompt-recipes.md` 138줄, `scripts/layer_pipeline.mjs` 743줄, `scripts/qa_capture.mjs` 358줄, `package.json` | 5단 워크플로(계획→정체성→4K 생성→스테이지 공학→뷰포트·대비 QA→회피 목록), RGBA 파이프라인·Playwright QA |
| `skills/research-visuals/` | `SKILL.md` 30줄·4,852 B, `references/nano-banana-3.md` 167줄, `scripts/nb3.py` 161줄 | 빼기 규율·시각 경로 라우팅 + 나노 바나나 3 호출 계약·stdlib CLI |
| 매니페스트 6벌 | `plugin.json`, `.claude-plugin/{plugin,marketplace}.json`, `.codex-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `.agents/plugins/marketplace.json` | 이름 `demolab`, 버전 `1.3.0`, Apache-2.0, 키워드 16개 |
| 문서·기타 | `README.md` 130줄·5,452 B, `CONTRIBUTING.md`, `LICENSE`, `.github/CODEOWNERS` | 설치 6표면·자체 평가 수치·면책 |

테스트 디렉터리·CI 워크플로·`.gitignore` 외의 자동 검사는 없다. `nano-banana-parallax`의 스크립트가 유일한 실행 코드다(스킬 4개 중 나머지 3개는 Markdown만).

### B. 매니페스트 사영 — 한 스킬 폴더, 여섯 설치 표면

```text
skills/<skill-name>/SKILL.md   (YAML frontmatter: name, description, license: Apache-2.0,
metadata: {author: Google Gemini, origin: gemini-original, version: 1.0.0})
        │
        ├── npx skills add google-gemini/demolab --skill <name>        (vercel-labs/skills, skills.sh)
        ├── npx ctx7 skills install /google-gemini/demolab <name>      (Context7)
        ├── agy plugin install https://github.com/google-gemini/demolab (Antigravity)
        ├── /plugin marketplace add google-gemini/demolab → /plugin install demolab@demolab  (Claude Code)
        ├── /add-plugin google-gemini/demolab                          (Cursor)
        └── codex plugin marketplace add https://github.com/google-gemini/demolab → codex plugin add demolab@demolab  (OpenAI Codex)
```

- 루트 `plugin.json`은 `displayName: "Gemini DemoLab"`·`version: "1.3.0"`·`author.name: "Google"`·`license: "Apache-2.0"`·`repository`·키워드 16개를 담는다.
- `.claude-plugin/marketplace.json`은 `name: "demolab"`, `owner: Google`, `plugins[0].source: "./"`로 루트 전체를 `demolab` 플러그인으로 등록한다.
- `.codex-plugin/plugin.json`·`.cursor-plugin/plugin.json`은 `skills: "./skills"`를 추가로 선언해 스킬 4개를 한 폴더로 묶는다.
- `.agents/plugins/marketplace.json`은 OpenAI 에이전트 마켓 형식으로 `source: {source: "local", path: "./"}`, `policy: {installation: "AVAILABLE", authentication: "ON_INSTALL"}`, `category: "Developer Tools"`를 선언한다.
- README·CONTRIBUTING은 새 스킬을 `skills/<skill-name>/SKILL.md`(필수 frontmatter `name`·`description`)로 올리게 하고, 선택적으로 `README.md`(데모 링크·재현 프롬프트)와 `skills/<name>/scripts/`를 둔다.

### C. `deep-research` — 질문 트리 분해와 예산이 걸린 병렬 서브에이전트

절차는 5단계이고, 각 단계에 **정수 상한**이 붙는다.

1. **방향 잡기(orient)**: 진짜 모호할 때만 범위를 묻는다. 낯선 주제면 빠른 검색 1회로 지형을 잡는다. 좁은/단일 사실 조회는 직접 답하거나 서브에이전트 **≤2**, 넓은 주제는 **중복 없는 하위 질문 3–5개**로 분해(느린·고사고 모델은 **2–3개로 제한**).
2. **병렬 수집(gather)**: 동시 `research` 서브에이전트를 띄운다(전체 페이지·인증 페이지가 필요하면 `browser`). 서브에이전트 도구가 없으면 검색 트랙을 직접 실행한다. 각자에게 **서로 다른 각도·기간·출처 범위**와 **웹 검색·도구 스텝 최대 8–12회 예산**을 준다.
3. **1차 출처 우선(evidence primary)**: 스니펫이 아니라 1차 출처로 주장을 검증하고, 핵심 수치는 정확한 인용/원출력을 포함하며, 예산에 닿으면 무한 반복 대신 **검증된 부분 결과 + 남은 공백**을 돌려준다.
4. **공백 해소·지연 작업자 방지**: 결과를 도착하는 대로 읽고, 대부분 끝났는데 한 트랙이 멈춰 있으면 **그 작업자를 취소하고 넘어간다**. 중요한 공백이 남을 때만 표적 후속 패스 1회, 고위험·데이터 다량 보고서만 새 검증 서브에이전트를 띄운다.
5. **합성(synthesize)**: 세션의 Artifact Directory Path에 최종 보고서를 쓰거나(헤드리스면 직접 응답), 사용자의 언어로 작성(영어면 Simplified Technical English), **클릭 가능한 인라인 인용**, **2문장 톱라인 요약**, 출처가 충돌하거나 데이터가 비면 **Unresolved 절**을 붙인다. 아티팩트를 쓰면 채팅에는 짧은 포인터와 핵심 결정만 남긴다.

자체 평가는 "Gemini 4 모델로 수백 회 블라인드 평가, 심사자가 스킬 출력을 **90% 이상** 선호"다(회사 내부 평가, 독립 재현 아님).

### D. `gemini-frontend-design` — 취향을 부등식과 금지 목록으로 바꾼 계약

스킬은 5개 장(① 시각 방향 ② 열림 화면 ③ 이미지·모션 ④ 피할 UI·카피 패턴 ⑤ 배달 전 체크리스트)으로, 대부분의 항목이 **수치 상한·하한**으로 쓰여 있다.

| 축 | 계약(본문 원문 수치) |
| :--- | :--- |
| 폰트 가족 수 | 프로젝트 전체 최대 **2개**(1개 멀티웨이트 산세리프 또는 2폰트 페어링). 가격·타이머·카운트용 3번째 모노스페이스 금지 → 본문 폰트에 `font-variant-numeric: tabular-nums` |
| 본문 글자 크기 단·위 | 본문 최대 **3단계**(`--text-heading`/`--text-body`/`--text-sm`). 히어로 `<h1>`·내비 브랜드 워드마크는 예외. 하위 제목·버튼·라벨은 크기가 아니라 **굵기·폰트가·색**으로 구분. 조밀 대시보드·표 요청 때만 4단 |
| 접근성·가독 | 본문 대비 **WCAG AA 4.5:1**, 본문 산문 `<= 65ch`, 디스플레이 자간 `-0.02em ~ -0.05em`, 접힘선 위 `< 13px`(0.8125rem) 금지, UI 라벨은 sentence case |
| 히어로 | 뉴스·블로그·대시보드·문서·검색/디렉터리·유틸리티 도구·미니멀 이력서는 **히어로 배너 없이** 콘텐츠로 바로 열기. 히어로가 정당한 페이지는 50/50 분할 금지, 대형 디스플레이 `clamp(3.5rem, 7.5vw, 8rem)`·행간 `0.9–1.0`, 보조 카피 **≤25단어**(1–2줄), 주요 행동 **1개**, 하단 KPI 스트립 금지 |
| 모션 | 전환 `140–240ms`, `cubic-bezier(0.22, 1, 0.36, 1)` 같은 ease-out, `ease-in`·`transition: all` 금지, `transform`/`opacity`/`clip-path`만, `prefers-reduced-motion: reduce` 준수, 유휴 보빙 루프 금지 |
| 금지 패턴 | 섹션 제목 앞 eyebrow/kicker, 비상호작용 칩·배지·카테고리 태그(모양 무관), 섹션당 주요 CTA 1개 초과, 카드 속 카드, 장식 번호(`01`, `[ 01 / 04 ]`, 로마 숫자), 가짜 `LIVE`·`SCROLL`, 회전 세로 텍스트, `em-dash`/`spaced en-dash`(사용자 원문 보존 제외), "seamless"·"elevate" 같은 필러 |
| 배달 전 검증 | 체크리스트 판정 후, 가능하면 개발 서버를 띄우고 **데스크톱 개막 뷰포트 + 접힘선 아래 구간 + 390×844 모바일**을 캡처해 직접 보고, 한 번의 집중 수정 패스로 고친다 |

"3크기 규율"을 부등식으로 쓰면 아래와 같다(히어로 `h1`·내비 워드마크 제외).

$$
N_{\mathrm{fontFamilies}} \le 2, \qquad N_{\mathrm{bodySizes}} \le 3\ (\text{dense table/dashboard only } 4), \qquad \mathrm{CR}_{\mathrm{body}} = \frac{L_1 + 0.05}{L_2 + 0.05} \ge 4.5
$$

여기서 $\mathrm{CR}$은 WCAG 2.1 상대 휘도 대비비다. 타이포그래피 결정을 "어떤 글꼴이 예쁜가"가 아니라 **세는 변수와 부등식**으로 바꾼 덕에, 체크리스트 항목과 실패 모드가 1:1로 대응한다.

### E. `nano-banana-parallax` — 3깊이 평면과 스크롤 진행률의 순수 함수

5단계 워크플로다: ① 전체 프레임 계획 → ② 정체성·타이포·카피 → ③ 4K 자산을 레이어별로 생성·확인 → ④ 스테이지와 탄성 프레이밍 공학 → ⑤ 뷰포트별 캡처·픽셀 대비 QA → 회피 목록.

**① 장면 계획.** 기본 5–6장면(전면 커버 1 + 중간 스토리 ≥3 + 피날레). 커버는 `p = 0`에서 상단 크롬을 완전히 숨기고(`opacity: 0; visibility: hidden; pointer-events: none` 또는 `inert`), 스크롤이 시작되면 투명한 코너 앵커(좌상 워드마크 + 우상 CTA 1–2개)만 드러낸다. 거대 커버 제목은 공유 16:9 레이어 스택 안 **Z-샌드위치**(`z-scene` 뒤, `z-mid`/`z-near` 앞)에 두어 전경 실루엣이 글자 아래·바깥을 부분적으로 가린다. 커버·대부분 장면에 **3개 실제 이미지 평면**을 둔다.

| 평면 | 내용 | 스크롤·포인터 거동 |
| :--- | :--- | :--- |
| `z-scene` | 주 초점 랜드마크·인물·객체·유도선과 트인 열람 영역 | 기준 속도, 오버스캔 안에서 `scale(1.12–1.22)`로 `±6–11%` 팬 여유 |
| `z-mid` | 바닥·측면에 물려 나가는 중경(테이블·문간·좌대·실루엣) | `z-scene`보다 빠름 |
| `z-near` | 렌즈 0.5–2 m 전경 프레임(잎·처마·조리개·조명·문틀) | `z-scene`의 **2–3배** 속도, 반대 방향 미세 포인터 패럴랙스 |

**④ 스테이지 공학.** `position: fixed; inset: 0` 스테이지 + 스크롤 높이 스페이서(Chromium HiDPI `position: sticky` 클립 한계 회피), 모든 16:9 레이어를 **오버스캔 6–10%** 범위의 공유 컨테이너에 적층. 크기·세로 오프셋은 폭과 높이에 함께 묶는다(예: `clamp(..., min(3.2vw, 5.2dvh), ...)`). 가장자리 고정 RGBA 컷아웃의 이동은 **안쪽만 클램프**하고 바깥쪽은 자유롭게(`±10–30%+`) 넘긴다(안쪽 모서리는 이미 투명). 모든 변환·가시성·활성 내비는 **스크롤 진행률 `p`의 가역 순수 함수**다.

$$
\Delta_i(p) = v_i \cdot p + s_i \cdot \delta_{\mathrm{ptr}}, \qquad v_{\mathrm{near}} \approx [2, 3]\cdot v_{\mathrm{scene}}, \quad s_{\mathrm{near}} = -s_{\mathrm{scene}}
$$

- `decoding="async"`를 레이어 `<img>`에서 뺀다(새로 드러난 4K WebP의 빈 깜빡임 방지). Beat 0 부팅 뒤 오프스크린 4K는 `img.decode()`로 미리 데운다.
- 장면 활성화는 와이프/닫힌 문 창 안에서만(`clip-path` 전 **0 패딩**). 100% 가려지거나 뷰포트 밖일 때만 컬링(`visibility: hidden`, `will-change` 해제, `filter: none`)하고, 어떤 `p`에서도 **활성 4K 텍스처 ≤6**을 유지한다.
- 부트 로더는 Beat 0 레이어의 `img.complete && img.naturalWidth > 0`(`load`+`error`+타임아웃)에만 건다. `?screenshot=1`에서는 즉시 `display: none`으로 숨겨 페이드 프레임이 QA 캡처에 고스팅되지 않게 한다.

**⑤ 결정론 QA.** `app.js`가 `?p=<0..1>`, `?screenshot=1`(스크롤 스무딩 끄기, 로더 즉시 숨김, `document.fonts.ready` 대기, `requestAnimationFrame` 2틱, `document.body.id = "screenshot-ready"`, 선택적으로 `window.__QA_TEXT_BOXES__`에 `{label,color,fontSize,fontWeight,x0,y0,x1,y1}` 채움), `?reducedMotion=1`을 지원한다. `qa_capture.mjs`는 뷰포트 `1440×900`(16:10, 대비 감사), `1366×768`(짧은 16:9 노트북, 대비 감사), `390×844`(모바일, 시각 검토만)와 `?reducedMotion=1`, 전환 경계(`start-0.001`, `start`, `25%`, `50%`, `95%`)를 캡처하고 DOM에서 텍스트 박스를 뽑아 `check-contrast`를 자동 실행한다.

**`check-contrast` 판정식.** 박스별 배경 픽셀에서 WCAG 2.1 대비비 $r(x,y)$를 계산해 다음 5개 조건을 모두 만족해야 한다.

$$
\mathrm{med}(r) \ge R, \quad \mathrm{P}_{15}(r) \ge 0.85R, \quad \min_{c \in 3\times 2\text{ subcells}} \mathrm{med}_c(r) \ge 0.85R, \quad \mathrm{P}_{20}\left(r_{\text{last 30 percent}}\right) \ge 0.85R, \quad \mathrm{std}(L_{\mathrm{bg}}) \le 0.2
$$

$R$은 본문·소형 텍스트 **4.5:1**, 큰 텍스트(≥24 px 또는 ≥18.66 px 굵기 ≥700) **3.0:1**이다. `bg_std`가 0.2를 넘으면 "지평선/복잡 경계를 가로지른다"로 실패다. 커버 제목이 전경 실루엣 뒤로 일부 파묻히는 의도된 연출만 `--cover-allow-busy-bg`로 커버에 한정해 완화한다. `check-contrast` 단독 실행(`--image ... --boxes ...` 또는 `--region "label|#HEX|x0,y0,x1,y1|font_px"`)도 가능하고, 실패가 하나라도 있으면 0이 아닌 종료 코드를 낸다. `layer_pipeline.mjs`의 다른 명령은 `generate`(4K 생성, `--background opaque|transparent|auto`, `--thinking minimal|medium|high`), `export-base`(4K WebP q88), `clean-rgba`(테두리 bleed·좌우 분할), `inspect-alpha`(알파 경계, X/Y 85% 고형 밴드 진단)다.

### F. `research-visuals` — 빼기 규율과 시각 경로 라우팅

- **수량 상한**: 텍스트 전용 요청이면 **시각물 0개**로 멈추고, 텍스트 우선 주제는 **0–2개**, 그 밖은 **서로 다른 시각 계열 2–4개**.
- **경로**: ① 표·명세 매트릭스 → 네이티브 Markdown/HTML(절대 PNG 금지). ② 차트·정확한 데이터·타임라인·소프트웨어 흐름 → 인라인 CSS·SVG의 독립 HTML(외부 URL·matplotlib 금지)을 `google-chrome --headless=new --disable-gpu --no-sandbox --force-device-scale-factor=2 --window-size=960,640 --hide-scrollbars --screenshot=visuals/01_<slug>.png file://<abs.html>`로 2배 렌더(이미지 도구·`GEMINI_API_KEY`가 없을 때의 폴백이기도 하다). ③ 평면 도식·UI 프레임·분류·공간 배치 → 나노 바나나 3로 빠른 레이아웃 스케치만 받고 HTML엔 넣지 않으며 검증된 기하·라벨로 HTML/SVG로 다시 그린다(정량 차트에 금지). ④ 컷아웃·하드웨어·라벨 해부도 → **텍스트 없는 투명 RGBA 컷아웃**을 만들어 평면 HTML 캔버스에 늘리지 않고 배치하고, 여백에 얇은 리더선과 HTML 라벨을 단다. ⑤ 지도·생물·자연과학 → 나노 바나나 3 직접(위치 정확도가 중요하면 검증된 HTML/SVG 초안을 넣어 정제). ⑥ 창의 형식(분해 아이소메트릭·건축 단면·편집 은유 등)은 더 풍부한 형식으로.
- **색·타이포 계약**: 보고서 전체에 한 가지 평평한 바탕(기본 `#FFFFFF`, 부드러운 중성이 도울 때만 `#F5F5F7`, 웜 크림·베이지 금지), 잉크 `#111111`, 보조 `#575B5F`, 헤어라인 `#D8DCE0`, 키노트용 매트 다크 `#0B0D11`, 강조색 1개(다계열 데이터 때만 2번째). 카드 상자·틴트 패널·그림자·그라디언트·강조 테두리·부제·전부 대문자 킥커·장식 알약·그림 번호·캔버스 내 출처 푸터 금지. 라벨은 글자 하나까지 검증 사실과 일치시킨다.
- **납품**: HTML 원본(`visuals/01_<slug>.html`), 중간물(`_draft`/`_comp`/`_cutout`), 최종 PNG를 `visuals/`에 두고, 최종 PNG를 열어 철자·리더 점·화살표 방향·눈금·범례·단위·클리핑을 확인한 뒤 `report.md`에 상대 경로와 `*Sources: ...*`를 붙이고 `report.html`에는 base64 인라인으로 박는다.

**Nano Banana 3 호출 계약(`references/nano-banana-3.md`).** 호출 순서는 내장 이미지 도구(`gemini-nano-banana-3`) → `scripts/nb3.py`(Python 3 표준 라이브러리, `GEMINI_API_KEY`) → `gemini-api` CLI(`-m gemini-nano-banana-3 --output-mime-type image/png`) → 직접 `curl`. 엔드포인트는 `POST https://generativelanguage.googleapis.com/v1beta/interactions`, 헤더 `x-goog-api-key`·`Content-Type: application/json`·`Api-Revision: 2026-05-20`. 유효 `aspect_ratio` 14종(`1:1` `2:3` `3:2` `3:4` `4:3` `4:5` `5:4` `9:16` `16:9` `21:9` `1:4` `4:1` `1:8` `8:1`, 기본 `3:2` — `16:10`은 HTTP 400), `image_size` `1K`/`2K`/`4K`/`8K`, `thinking_level` `minimal`/`medium`/`high`, 투명 배경은 `background: "transparent"` + `mime_type: "image/png"`(JPEG면 400). 큰 입력은 JSON 파일로 `-d @req.json`, 429/503은 지수 백오프 3회 뒤 코드 경로로 폴백. `nb3.py`는 모드 5종(`generate` `transparent` `svg` `restyle` `upscale`)을 노출한다.

### G. 귀납적 편향(Inductive Bias)과 설계 철학

- **부정 제약이 곧 취향이다.** `gemini-frontend-design`과 `nano-banana-parallax`는 "이렇게 해라"보다 "이것은 이름째 하지 마라"가 절반 이상이다(eyebrow·chip·button wall·`01/02`·em-dash·베이지/네온·yo-yo 와이프·가짜 RGBA 안개). 모델이 자주 내는 저품질 기본값을 **이름으로 지목**해 차단하는 방식은, 취향을 설명하는 것보다 싸고 일관된다.
- **빼기(subtractive)가 기본값이다.** `research-visuals`는 "한 대상(one unboxed subject)을 전체 크기로 시작하고, 빼면 이해가 깨질 때만 프레임을 더한다". 패럴랙스도 "지울 필요 없는 표식은 지운다".
- **"생성 전에 계획, 생성 후에 눈으로 게이트".** `z-scene`을 먼저 만들고 시선·전경 주머니를 확인한 뒤에만 `z-mid`/`z-near`를 만든다. HTML/SVG 초안을 먼저 검증하고 그림 정제에 넘기며, 모든 단어·단위·화살표·비율을 그대로 유지한다.
- **정적 배포물은 비밀이 없어야 한다.** 스크립트는 생성 시점에만 환경 변수에서 키를 읽고 산출 사이트에는 API 호출·키가 없다. 키는 `--flag`·저장소·`dist/`에 넣지 않고 `.env`는 `node --env-file=.env`로 넘긴다.
- **측정은 결정론적으로, 주관은 AI 심사로 분리한다.** 대비·배경 분산·클리핑·전환 경계 같은 것은 스크립트가 수치로, 시각 품질·"한 사진처럼 보이는가"는 사람/모델의 쌍대 비교로 본다. 다만 성능 수치는 전부 **자체 AI-심사 블라인드 평가**이고 독립 벤치마크가 아니다.
- **스킬은 짧게, 세부는 레퍼런스로.** `deep-research` 21줄, `research-visuals` 30줄로 본문을 얇게 두고 호출 계약·프롬프트 레시피를 `references/`로 분리해 상시 컨텍스트 부담을 줄인다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소·패키지 실측 요약(2026-12-26 KST)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 10,303 / 641 / 27 | 생성 / 최근 push | 2026-10-20 / 2026-12-24 15:00 UTC |
| 커밋 / 기여자 | 12 / 4 | 릴리스 / 태그 | 0 / 0 |
| 트리 항목 / 파일 | 37 / 19 | 저장소 크기 | 62 KB |
| `SKILL.md` 4편 | 755줄·49,783 B | 레퍼런스 / 스크립트 | 2편(305줄) / 3개(1,262줄) |
| JS / Python | 42,498 B / 6,066 B | 플러그인 버전 | 1.3.0(매니페스트 6벌) |
| 테스트·CI | 없음(CODEOWNERS만) | 라이선스 | Apache-2.0 |

### B. README가 보고한 자체 평가(전부 회사 내부 블라인드 평가)

| 스킬 | 평가 설계 | 결과 |
| :--- | :--- | :--- |
| `deep-research` | Gemini 4 모델로 수백 회 블라인드 평가 | 심사자가 스킬 출력을 **>90%** 선호 |
| `gemini-frontend-design` | 사용자 선호 평가 | 스킬 없음 대비 **67%**, 인기 3자 프런트엔드 디자인 스킬 대비 **75%** 선호 |
| `research-visuals` | 40주제·블라인드 멀티모달 AI-심사, 방향 비교 **80회** | `deep-research`+`research-visuals`가 렌더 Mermaid 차트 붙은 `deep-research` 단독을 **78/80**(교대 쌍 38-0-2, 승률 **97.5%**)로 이김. 이전 57줄 버전 대비 39개 매칭 주제에서 **54-17-7**(교대 24-6-9). DeepSearchQA 부분 정확도 5/5(100%), 텍스트 전용 명시 프롬프트에서 시각물 **0개** |
| `nano-banana-parallax` | 정성 서술만("레이아웃 일관성·피사체 가림·WCAG 대비·Playwright QA로 폭넓게 테스트") | 정량 수치 없음 |

### C. 커밋 이력 — 스킬 하나씩 쌓은 2개월

| 날짜(UTC) | 커밋 | 내용 |
| :--- | :--- | :--- |
| 10-20 | `b225b86` | Google OSS 컴플라이언스 파일로 저장소 초기화 |
| 11-10 | `dbb8bb4`·`f4e4539`·`cd0c1f8` | `gemini-frontend-design` 스킬 + 플러그인 매니페스트 추가, README 라이선스 링크 복구 |
| 11-27 | `1998115`·`6a5e364` | `deep-research` 스킬 PR #2 |
| 12-08 | `27dc198`·`482f4ef` | `nano-banana-parallax` 스킬 PR #5 |
| 12-18 | `01886bf`·`5fea8df` | `research-visuals` 스킬 PR #10 |
| 12-21 | `9bef797` | `deep-research`가 사용자 언어를 따르되 영어는 STE 유지 |
| 12-24 | `19edd06` | PR #12 머지(최신 `main`) |

### D. 비교 — 스킬 생태계에서의 위치

| 프로젝트 | 정체 | 핵심 단위 | 실행 코드 | 차별점 | 라이선스 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Google Gemini DemoLab** | Gemini 팀의 창작·프런트엔드·연구 시각화 스킬 4종 | `SKILL.md` + 레퍼런스 + Node/Python 스크립트 | 4K RGBA 파이프라인·Playwright 대비 QA·Nano Banana 3 CLI | 디자인 부정 제약·픽셀 대비 QA·병렬 딥리서치·시각 라우팅 | Apache-2.0 |
| `anthropics/skills` | Anthropic 공식 스킬 규격·예제 모음 | 스킬 폴더 | 일부 | 규격·프로토콜의 원형 | 저장소별(대부분 Apache-2.0/MIT) |
| `google-gemini/gemini-skills` | Gemini API·Live API·SDK용 스킬 | 스킬 폴더 | API 예제 다수 | 모델 API 사용법 중심(시각·디자인 아님) | Apache-2.0 |
| `vercel-labs/skills` | 스킬 배포 CLI·리더보드·잠금 파일 | CLI | Node | DemoLab의 1순위 설치 경로 | MIT 계열 |
| `Imbad0202/academic-research-skills` | 학술 연구 5스킬·35모드 | `SKILL.md` | 인용 게이트 도우미 | 논문 집필·검증 게이트 | 저장소 정책 |
| `nextlevelbuilder/ui-ux-pro-max-skill` | UI/UX 지식 코퍼스 + 디자인 시스템 생성기 | SKILL + CSV + Python | BM25 검색 | 로컬 CSV 검색·194개 산업 규칙·디자인 다이얼 | MIT |
| `pbakaus/impeccable` | 디자인 슬롭 판정 스킬 | 규칙 62개 + Rust 엔진 | Rust·CDP | 정규식·브라우저 3엔진 결정론 감사 | Apache-2.0 |
| `doorlessai/explainer-video` | 결정론 영상 스킬 | SKILL + 132 템플릿 | Node·Chromium·FFmpeg | 코드 영상 렌더·Readcheck QA | MIT |
| `tt-a1i/archify` | 에이전트 다이어그램 스킬 | SKILL + SVG 검사기 | Chrome 렌더 | 9개 정적 검사·바이트 결속 영수증 | Apache-2.0 |

DemoLab은 **거대 공급사의 스킬 팩이 `skills/<name>/` + 매니페스트 6벌 + 실행 스크립트**라는 한 벌의 결합을 보여 주고, 스킬 본문이 아니라 **실행 스크립트에 결정론 QA를 넣었다**는 점에서 `impeccable`(기계 판정)과 `archify`(기하 검사) 사이에 있다. 대신 스킬 수(4)·커밋(12)·테스트(0)는 이 표에서 가장 작다.

### E. 정량적으로 측정되는 것과 아닌 것

- **기계 검증 가능**: `check-contrast`의 5개 조건(중앙값·최악 15%·3×2 하위 셀·하단 30% 마지막 줄·`bg_std ≤ 0.2`), `inspect-alpha`의 85% 고형 밴드 진단, `qa_capture`의 뷰포트 3종·전환 경계 5샘플·텍스트 박스 수, `nb3.py`의 종료 코드/재시도. 이들은 **렌더된 PNG와 DOM**에서 재현 가능하다.
- **기계 검증 불가**: "타이포 3단 규율·히어로 카피 25단어·금지 목록 준수·취향"은 체크리스트 산문이고 스크립트가 강제하지 않는다. 성능 표의 수치(>90%, 67%/75%, 78/80)는 내부 AI 심사이고 평가 프롬프트·원자료·스크립트가 저장소에 없다. DeepSearchQA 5/5는 부분 집합·5문항으로 표본이 작다.
- **설치 표면**: 6개(Claude Code·Codex·Cursor·Antigravity·skills CLI·Context7). npm 패키지 게시 없음(스킬 폴더 배포), 릴리스 태그 없음 → 버전 고정은 커밋 해시/플러그인 버전 `1.3.0`에 의존한다.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 라이선스·지원 상태·거버넌스

- **공식 지원 제품이 아니다.** README 면책: "This is not an officially supported Google product." Google OSS 취약점 보상 프로그램 대상도 아니다. 이슈·PR 응답 SLA가 없다고 보는 편이 안전하다.
- **Apache-2.0 + Google CLA.** 코드 기여에 CLA 서명, Apache 2.0 저작권 헤더, 공개 Gemini API만 사용, 비밀·내부 참조 금지, 모든 제출에 PR과 승인 1회가 필요하다. 스킬의 YAML frontmatter에 `license: Apache-2.0`가 있어 포크·재배포는 가능하나, "Google Gemini 팀 공식"처럼 오인시키는 사용은 면책과 충돌한다.
- **버전·문서 정합성.** 플러그인 매니페스트 6벌은 모두 `1.3.0`이지만 네 `SKILL.md`의 `metadata.version`은 전부 `1.0.0`이다. 릴리스·태그·자동 버전 범프가 없어, 어느 스킬이 어느 플러그인 버전에서 바뀌었는지 README와 커밋 로그로만 추적한다.

### B. 검증·테스트 부재에서 오는 실패 모드

- **CI·테스트 0.** 매니페스트 6벌의 일관성, frontmatter `name`/`description` 존재, 스킬 폴더와 매니페스트의 일치, 스크립트 구문, `references/` 링크 유효성을 자동으로 보는 장치가 없다. 6벌의 매니페스트가 손으로 관리되므로 새 스킬을 추가할 때 한 표면만 빠지기 쉽다.
- **산문 규칙은 강제되지 않는다.** 25단어·3크기·금지 패턴은 모델이 체크리스트를 읽고 지켜야 한다. 긴 페이지에서 뒤로 갈수록 규율이 풀리는 것은 막지 못한다. `gemini-frontend-design`은 "가능하면 스크린샷을 찍어 본다"고 하지만, 헤드리스 호스트에서는 이 단계가 생략될 수 있다.
- **QA 완화 플래그의 오용.** `--cover-allow-busy-bg`는 커버 제목 전용이지만, `check-contrast`의 `--allow-busy-bg`는 **모든 영역에 전역 적용**된다. 커버 제목을 단독 감사할 때만 쓰라고 경고하지만, 편의상 전역 플래그를 켜면 저대비 본문이 통과할 수 있다.
- **뷰포트 커버리지의 한계.** 대비 감사는 데스크톱 두 뷰포트(1440×900, 1366×768)만이고 모바일(390×844)은 "시각 검토"용이다. 태블릿·초광각·세로 16:9 기기는 자동 감사 밖이다. `bg_std ≤ 0.2`는 지평선·덩굴·노이즈 많은 사진 배경에서 과도하게 까다로울 수 있다(허용 여유가 있는 텍스트만 통과).
- **자동 QA가 루프를 만들 수 있다.** 실패 → 수정 → 재캡처가 강제되고, "모든 실패를 고치고 초록이 될 때까지 재실행"이 요구된다. 이미지 생성 비용·시간이 계속 늘어나는 경로다.

### C. 비용·의존성·실행 환경

- **유료 모델 의존.** `nano-banana-parallax`와 `research-visuals`의 이미지 경로는 `gemini-nano-banana-3` 모델과 `GEMINI_API_KEY`가 필수다. 없으면 `research-visuals`는 HTML/SVG만, 패럴랙스는 아예 자산을 만들 수 없다. 2K `thinking_level: "high"`는 흔히 60초를 넘고, 스크립트 타임아웃이 300초(`REQUEST_TIMEOUT_MS = 300_000`)다. 4K 생성은 순차 또는 최대 2개 동시 호출을 권한다(레이트 리밋·타임아웃). 4K×평면 3×장면 6이면 이미지 수십 장이 필요하다.
- **의존성 무게.** `layer_pipeline.mjs`는 `@google/genai ^3.8.0`, `sharp ^0.35.6`, `playwright ^1.52.0`을 쓰고, `qa_capture.mjs`는 `npx playwright install chromium`이 필요하다. Node ≥22, Python ≥3.10(타입 힌트 `str | None`). 오프라인·CI 캐시 없는 환경에선 셋업이 무겁다.
- **키 취급.** `layer_pipeline.mjs`는 환경 변수에서만 키를 읽고, 배포 사이트에는 키가 없다. 다만 `--env-file=.env`로 넘기는 `.env`가 실수로 커밋되면 노출된다(저장소에 `.gitignore`는 있지만 예시·문서 배려가 필요). `nb3.py`는 `Media` 요청을 JSON 파일로 쓸 때 입력 이미지 base64가 임시 파일에 남는다.
- **브라우저 명령 하드코딩.** `research-visuals`의 Chrome 명령이 `google-chrome` 바이너리를 전제한다. Chrome이 없는 환경·크로미움 다른 이름·원격 호스트에서는 깨지기 쉬우며, 없을 때의 명시적 폴백은 "이미지 도구가 없으면 code로 렌더" 정도다.
- **`deep-research`는 호스트 기능에 의존한다.** 서브에이전트(`research`), `browser`, Artifact Directory Path가 없는 하네스에서는 "도구가 없으면 직접 실행"으로 떨어지고, 그 경우 병렬성·인용 검증의 이점이 크게 줄어든다. 8–12 스텝 예산은 모델이 세지 알아서 지켜야 하는 소프트 상한이다.
- **언어.** 스킬·레퍼런스·주석이 전부 영어다. 다른 언어 사용자에게는 지시문이 영어로 로드되며, `deep-research`만 "사용자 언어로 응답"을 명시한다. `gemini-frontend-design`은 카피의 `em-dash`·밴드·수치를 영어 기준으로 정의한다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

- **호스트**: Claude Code·OpenAI Codex·Cursor·Antigravity·skills CLI(`npx skills`)·Context7(`npx ctx7`) 중 하나. `nano-banana-parallax`의 자산 파이프라인은 **Node.js ≥22 + npm**, QA는 Playwright Chromium이 필요하다. `research-visuals`의 이미지 경로는 Python 3 + `GEMINI_API_KEY`. `deep-research`는 `research` 서브에이전트·`browser`·Artifact Directory Path를 지원하는 호스트에서 가장 잘 돈다.
- **자격증명**: `GEMINI_API_KEY`(또는 `GOOGLE_API_KEY`)만 환경 변수로. `GEMINI_IMAGE_MODEL`로 기본 모델(`gemini-nano-banana-3`)을 바꿀 수 있다.

### B. 설치 명령(6개 표면)

```bash
# 1) Vercel skills CLI (권장: 스킬 단위 설치)
npx skills add google-gemini/demolab --skill deep-research
npx skills add google-gemini/demolab --skill gemini-frontend-design
npx skills add google-gemini/demolab --skill nano-banana-parallax
npx skills add google-gemini/demolab --skill research-visuals
npx skills add google-gemini/demolab --list          # 대화형 목록

# 2) Context7
npx ctx7 skills install /google-gemini/demolab deep-research

# 3) Antigravity
agy plugin install https://github.com/google-gemini/demolab

# 4) Claude Code
#   /plugin marketplace add google-gemini/demolab
#   /plugin install demolab@demolab

# 5) Cursor
#   /add-plugin google-gemini/demolab

# 6) OpenAI Codex
codex plugin marketplace add https://github.com/google-gemini/demolab
codex plugin add demolab@demolab
```

### C. 스크립트 재현 커맨드

```bash
# nano-banana-parallax: 의존성·브라우저 준비(1회)
cd {skill_dir}/scripts && npm install && npx playwright install chromium

# 4K 자산: z-scene 생성 → 4K WebP 베이스 플레이트 내보내기
node {skill_dir}/scripts/layer_pipeline.mjs generate \
  --background opaque --thinking high \
  --prompt "<hero sightline + uncluttered copy pocket + simple corner zones>" \
  --out work/s1_scene_raw.png
node {skill_dir}/scripts/layer_pipeline.mjs export-base \
  --src work/s1_scene_raw.png --out assets/layers/s1-scene-3840.webp

# 알파 경계 점검, RGBA 컷아웃 정리(테두리 bleed·좌우 분할)
node {skill_dir}/scripts/layer_pipeline.mjs inspect-alpha --src work/s1_near_raw.png
node {skill_dir}/scripts/layer_pipeline.mjs clean-rgba --src work/s1_near_raw.png --out assets/layers/s1-near-3840.webp

# 로컬 정적 서버 띄운 뒤 멀티 뷰포트 캡처 + 자동 대비 감사
npx serve -l 8124 .          # 또는 python3 -m http.server 8124
node {skill_dir}/scripts/qa_capture.mjs \
  --url "http://localhost:8124" --out-dir "./qa-captures" \
  --chapters "0.00,0.06,0.22,0.44,0.66,0.88,0.98" \
  --transitions "0.14:0.20,0.36:0.42,0.58:0.64,0.80:0.86" \
  --cover-allow-busy-bg

# 단일 스크린샷 대비 감사(박스 JSON 또는 인라인 영역)
node {skill_dir}/scripts/layer_pipeline.mjs check-contrast \
  --image ./qa-captures/qa_169_p0_000.png --boxes ./qa-captures/qa_169_p0_000_boxes.json
node {skill_dir}/scripts/layer_pipeline.mjs check-contrast \
  --image ./qa-captures/qa_169_p0_000.png --region "title|#111111|120,80,900,260|64"

# research-visuals: 나노 바나나 3(투명 컷아웃, 2K, 고사고)
python3 {skill_dir}/scripts/nb3.py transparent \
  --prompt "Isolated subject only, zero text, crisp silhouette edges, clean transparent margin." \
  --ratio 3:2 --size 2K --thinking high --out visuals/01_cutout.png

# research-visuals: 차트는 HTML+SVG를 2배 렌더(정확 데이터·폴백 경로)
google-chrome --headless=new --disable-gpu --no-sandbox \
  --force-device-scale-factor=2 --window-size=960,640 --hide-scrollbars \
  --screenshot=visuals/01_chart.png "file://$PWD/visuals/01_chart.html"
```

### D. 연구·실무 활용 포인트

- **"취향의 계약화"를 벤더 스킬에서 보는 표본.** 취향을 금지 목록·수치 상한(폰트 2종, 본문 3크기, 카피 25단어, 대비 4.5:1)으로 바꾸고, 가능한 부분은 스크립트(`check-contrast`)로, 불가능한 부분은 배달 전 체크리스트로 남기는 분업은 다른 디자인·프레젠테이션 스킬에 그대로 이식할 수 있다.
- **픽셀 대비 QA의 구현 레퍼런스.** DOM 텍스트 박스 + `sharp` 픽셀 통계로 중앙값·p15·3×2 하위 셀·하단 30% p20·배경 표준편차를 한 번에 검사하는 코드는 스크립트 743줄 안에 자립해 있어, 다른 이미지 위 텍스트 QA에 떼어 쓰기 좋다.
- **시각 경로 라우팅 규칙.** "표는 네이티브, 정확한 데이터는 HTML/SVG, 컷아웃·해부도는 투명 RGBA + HTML 라벨, 지도·생물은 생성 모델"이라는 배분과, 텍스트 전용 요청에서 **0개**로 멈추는 수량 상한은 연구 보고서·기술 블로그의 시각화 파이프라인 설계에 바로 쓸 수 있는 기준이다.
- **병렬 딥리서치 예산 설계.** 하위 질문 3–5개·서브에이전트당 8–12 스텝·지연 작업자 취소·1회 후속 패스·고위험 검증 서브에이전트라는 조합은, 비용 폭주 없이 커버리지를 넓히는 최소 규칙 세트다.
- **적용 시 주의.** 구글 공식 지원 제품이 아니고 테스트·CI·릴리스가 없으며, 성능 주장은 자체 AI 심사다. 스킬 폴더를 그대로 복사해 쓰되, 매니페스트 6벌은 자신의 호스트에 필요한 것만 고르고, `GEMINI_API_KEY`·이미지 생성 비용·Chromium 의존을 먼저 확인해야 한다.
