# 📺 youtube-agent-skill (Jakeschincariol/youtube-agent-skill): 유튜브 채널 하나를 돌리는 Claude 스킬 11개와 의존성 없는 Python 도구 6개 — 21개 훅 공식, 훅 점수 패널, 제목·썸네일 쌍 린트, 유지율 이탈 판독

- **Repository**: [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) · 저자 페이지 [opusjake.ai](https://opusjake.ai) · 플러그인 매니페스트 `.claude-plugin/plugin.json`(`youtube-agent`, v1.0.0)
- **Stars**: ⭐ 11,832 (forks 3,069, watchers 226, open issues 179, created **2026-09-16 13:32 UTC**, last push **2026-09-16 13:32 UTC** — 생성 직후 이후 갱신 없음, 기본 브랜치 `main`, 누적 커밋 **1개** `a2feb21`("The YouTube agent skill: eleven skills, six tools", 2026-09-16 13:31 UTC), 기여자 **1명**(`Jakeschincariol`), 릴리스 0·태그 0, GitHub 언어 **Python**(26,010 B), **MIT**(`LICENSE`, 1,073 B), 저장소 크기 32 KB); 2026-12-27 12:55~13:10 KST `gh api`·얕은 클론(`a2feb21`) 실측. 같은 날 07:50 KST 조회 값은 11,801 별·포크 3,065였다(Python daily +193).
- **Category**: `Skills` / Creator Operations Skill Pack · YouTube Channel Workflow · Deterministic Heuristic Tooling · Agent Plugin Marketplace
- **Project**: GitHub 사용자 `Jakeschincariol`(Jake Schincariol)의 **The YouTube agent skill**("Eleven Claude skills that run a YouTube channel. Free, MIT, no signup, no API key, nothing to connect."). 하나의 아이디어를 대본으로 바꾸고(`/yt-script`), 제목과 썸네일을 한 쌍으로 린트하며(`/yt-package`), 자막에서 편집 결정 목록을 뽑고(`/yt-edit`), 댓글을 4갈래로 분류해 답변 초안을 쓰고(`/yt-comment`), 주간 계획(`/yt-plan`)·니치 아웃라이어 순위(`/yt-viral`)·유지율 이탈 판독(`/yt-retention`)·숏츠 후보(`/yt-shorts`)·검색 최적화(`/yt-seo`)·챕터(`/yt-chapters`)·채널 진단(`/yt-audit`)을 맡는다. 핵심은 **프롬프트뿐 아니라 `SKILL.md` 옆에 실행되는 표준 라이브러리 전용 Python 도구 6개**(`hookscore.py`·`title.py`·`deadair.py`·`chapters.py`·`retention.py`·`swipe.py`, 합 535줄)를 두고, 스킬이 눈대중 대신 그 도구를 실행하라고 지시한다는 점이다. **게시(publish)는 하지 않는다** — 모든 스킬이 복사용 블록과 "ship it, or change it?" 질문으로 끝난다.
- **License / Runtime**: **MIT**("Use it, change it, ship it."). Python 3 표준 라이브러리만 사용(의존성 0). 스킬 11개는 `skills/yt-*/SKILL.md`(11파일, 각 36–58줄, 프런트매터는 `name`·`description` 두 필드), 공용 데이터 `skills/yt-script/hooks.json`(267줄), 말투 프로필 템플릿 `templates/voice.md`(33줄). 설치 표면은 ① Claude에 저장소 URL 붙여넣기 ② `cp -r skills/yt-* ~/.claude/skills/` ③ 플러그인 `/plugin marketplace add Jakeschincariol/youtube-agent-skill` → `/plugin install youtube-agent` ④ 프로젝트 `.claude/skills/` ⑤ 단일 `SKILL.md`를 채팅 맨 위에 붙여넣기(Python 도구 6개는 못 씀). 전체 파일 24개·1,492줄.
- **Key Themes**: 11개 스킬(`/yt-script`·`/yt-package`·`/yt-edit`·`/yt-comment`·`/yt-plan`·`/yt-viral`·`/yt-retention`·`/yt-shorts`·`/yt-seo`·`/yt-chapters`·`/yt-audit`), **21개 훅 공식**(`hooks.json` 5규칙·21항목·66개 정규식 패턴), **5속성 훅 점수 패널**(`0.6×평균 + 0.4×최솟값`, STRONG≥72·WORKABLE≥55), 제목·썸네일 **쌍 린트**(데스크톱 60자·모바일 40자·하드 100자, 중복·모호어·전면 배치), 자막 기반 **편집 결정 목록**(`DEAD`·`FILLER`·`REPEAT`), 유지율 CSV의 **HOOK LEAK·CLIFF·SLIDE**, 채널 중앙값 대비 **아웃라이어 배수**(채널당 4개 미만 제외), 챕터 경계 점수(공백 1.6 + 어휘 이동 3.2), 말투 프로필 `~/.claude/youtube/voice.md` 읽기, "숫자를 지어내지 않는다"·"태그는 별로 중요하지 않다"는 명시적 규약

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

유튜브 채널 운영에 대한 조언은 넘쳐나지만, 크리에이터가 실제로 부딪히는 병목은 "무엇을 말할지"보다 **시간코드와 숫자로 측정되는 것**, 곧 대본·제목·유지율처럼 숫자와 시간코드로 확인되는 것이다. `youtube-agent-skill`의 README와 각 `SKILL.md`가 겨냥하는 병목은 일곱이다.

1. **훅(첫 15초)을 눈대중으로 고른다.** 스킬 README는 "첫 15초가 전부"라고 말한다. 훅은 세 가지를 해야 한다: 제목이 약속한 클릭을 확인시키고, 닫을 수 없는 질문을 열고, 보상이 있다는 걸 증명한다. `/yt-script`는 21개 공식에서 **훅 5안**을 만들고 `hookscore.py`로 점수를 매겨 상위 2안을 점수 패널과 함께 보여 준다. "한 안만 내지 말 것"이 규칙이다.
2. **제목과 썸네일을 따로 쓴다.** 가장 흔한 실수는 썸네일이 제목을 그대로 반복해 클릭 표면의 절반이 같은 말을 두 번 하는 것이다. `/yt-package`는 **한 쌍**을 단위로 보고 `title.py`로 잘림(데스크톱 약 60자·모바일 약 40자·하드 100자), 전부 대문자(2개 초과), 모호어, 숫자 부재, 첫 세 단어가 군더더기인지, 썸네일과 제목의 단어 중복, 썸네일 4단어 초과를 검사한다.
3. **자막은 있는데 편집 목록이 없다.** `/yt-edit`는 SRT·VTT·Whisper JSON을 읽어 `DEAD`(말 사이 공백이 문턱보다 큼)·`FILLER`(군더더기만 있는 큐)·`REPEAT`(같은 문장을 다시 시작한 테이크)를 찾아 시간코드가 붙은 **편집 결정 목록(EDL)** 을 낸다. 영상은 자르지 않는다 — 지울 총량과 결과 러닝타임을 알려 주고 편집기에서 적용하게 한다. 재시작 판정은 "직전 언어 큐"가 아니라 **직전의 실제 발화**와 비교해야, 말버릇이 끼어든 재테이크를 놓치지 않는다.
4. **유지율 그래프는 수출(export)할 수 있는데 아무도 안 읽는다.** `/yt-retention`은 YouTube Studio의 관객 유지율 CSV를 읽어 세 가지 다른 문제를 가른다: 첫 30초에 잃은 **HOOK LEAK**, 특정 순간의 급락 **CLIFF**, 중반의 완만한 **SLIDE**(단위당 평균 하강). 자막을 함께 주면 각 급락 지점 ±4초에서 무슨 말을 하고 있었는지 붙여 준다.
5. **조회수는 채널 크기를 줄 세운다.** `/yt-viral`은 원시 조회수가 아니라 **각 채널 자신의 중앙값 대비 배수**로 아웃라이어를 찾는다. 채널당 4개 미만이면 중앙값이 의미 없다고 표시하고 건너뛴다. 공개 목록만 읽고 로그인·자격증명은 건드리지 않는다.
6. **챕터·숏츠·댓글·SEO가 규칙 위반으로 조용히 무효가 된다.** 유튜브 챕터는 00:00에서 시작하고 3개 이상이며 각 10초 이상이어야 렌더된다. `/yt-chapters`는 `chapters.py`로 자막의 멈춤과 어휘 이동에서 경계를 골라 이 규칙을 검사한다. `/yt-shorts`는 "긴 영상 안의 최고의 순간"이 아니라 **주변 없이도 살아남는 20–55초 구간**을 고르게 한다. `/yt-comment`는 댓글을 네 갈래로 분류해 말투로 답하고 고정할 댓글 하나를 고른다. `/yt-seo`는 검색쿼리 세 개를 정하고 태그가 별로 중요하지 않다고 정직하게 말한다.
7. **모델은 숫자를 지어낸다.** 모든 스킬에 같은 규칙이 박혀 있다: "숫자·결과·출처를 지어내지 않는다. 강조할 수치가 없으면 물어보거나 없이 쓴다." `/yt-audit`는 문제 20개를 나열하는 대신 **고칠 것 딱 하나**와 이미 잘하고 있는 세 가지, 아직 하지 말아야 할 것을 낸다.

| 병목 | 스킬 | 실행 도구 | 산출 |
| :--- | :--- | :--- | :--- |
| 훅 선택 | `/yt-script` | `hookscore.py` + `hooks.json` | 훅 5안·점수 패널·대본(`[ON SCREEN: ...]`) |
| 제목·썸네일 | `/yt-package` | `title.py` | 쌍 린트 이슈·점수 |
| 편집 | `/yt-edit` | `deadair.py` | EDL(시간코드·제거 총량·결과 러닝타임) |
| 유지율 | `/yt-retention` | `retention.py` | HOOK LEAK·CLIFF·SLIDE(+ 발화) |
| 아웃라이어 | `/yt-viral` | `swipe.py` | 채널 중앙값 대비 배수 순위·공식 |
| 챕터 | `/yt-chapters` | `chapters.py` | 규칙 검증된 챕터 블록 |
| 나머지 | `/yt-comment`·`/yt-plan`·`/yt-shorts`·`/yt-seo`·`/yt-audit` | — | 분류·답변, 주간 계획, 숏츠 후보, 설명·태그·쿼리, 단일 수정 |

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 파일 24개 1,492줄, Python 6개 535줄, 훅 공식 21항목 66패턴

| 영역 | 규모(실측) | 내용 |
| :--- | ---: | :--- |
| `skills/*/SKILL.md` | 11파일 36–58줄 | `yt-script` 58, `yt-comment` 51, `yt-package` 49, `yt-audit` 48, `yt-seo` 47, `yt-plan` 46, `yt-viral` 45, `yt-retention` 41, `yt-chapters` 39, `yt-edit` 39, `yt-shorts` 36줄. 프런트매터는 `name`·`description`(트리거 문구 포함) 두 필드뿐 |
| `skills/*/*.py` | 6파일 535줄 | `hookscore.py` 129, `retention.py` 90, `deadair.py` 86, `title.py` 81, `chapters.py` 75, `swipe.py` 74줄. import는 `json, os, re, sys, statistics, csv` 등 표준 라이브러리뿐 |
| `skills/yt-script/hooks.json` | 267줄 | `version: "1.0"`, `note`, `rules` 5개, `hooks` **21항목**(`The Statistic`·`Someone Else's Result`·`The Mistake`·`Contrarian Flip`·`The Reveal`·`The Superlative`·`The Clock`·`I Tried It`·`The Question`·`Before and After`·`The Teardown`·`The Stack`·`The Warning`·`The List`·`The Receipt`·`The Insider`·`The Impossible Claim`·`The Comparison`·`The Origin`·`The Deadline`·`The Direct Address`), 항목 필드 `id`·`name`·`shape`·`example`·`fails_when`·`match`(정규식 배열, 총 **66개 패턴**) |
| `templates/voice.md` | 33줄 | 6절: 말하는 대상 1명 / 실제 말투(잘된 영상 자막 3개) / 절대 안 쓰는 말 / 쓰는 말버릇 / 주장하지 않을 것 / 형식(길이·오프닝·인트로·욕설·얼굴·책상). `~/.claude/youtube/voice.md`로 복사해 채운다. 모든 스킬이 읽는다 |
| `.claude-plugin/` | 2파일 | `plugin.json`(`youtube-agent`, v1.0.0, keywords 8, license MIT, author Jake Schincariol) · `marketplace.json`(플러그인 1개, category productivity) |
| 루트 | `README.md` 109줄, `LICENSE`, `.gitignore` | 설치 4방법, 11개 스킬 표, 6개 도구 사용법, "The fine print" 6항목 |
| 테스트·CI·릴리스 | **0** | 테스트 파일·CI 워크플로·태그·릴리스 없음. 커밋 1개, 기여자 1명 |

### B. 스킬 계약 — 공통 전제와 게이트

모든 스킬은 같은 두 전제를 반복한다. ① `~/.claude/youtube/voice.md`가 있으면 읽고, 없으면 **사용자 본인 영상 3개**를 읽거나 받아써서 말투를 추론해 파일을 쓴다("잘못된 말투의 대본은 대본이 없는 것보다 나쁘다. 카메라 앞에서 소리 내어 읽어야 하므로"). ② 숫자·결과·출처를 지어내지 않는다. 도구가 있는 스킬은 눈대중 대신 도구를 실행하라고 명시한다(예: `/yt-script` "두 도구 모두 실제로 실행된다. 쓰라. 훅을 눈대중하지 말라"). 모든 스킬은 같은 **게이트**로 끝난다: 게시하지 않고, 복사용 블록과 "**ship it, or change it?**" 질문으로 닫는다.

### C. 훅 점수 패널 — 5속성, 최약 고리 가중

`hookscore.py`는 훅 문자열 $t$에 대해 다섯 속성 $s_{\mathrm{spec}}, s_{\mathrm{addr}}, s_{\mathrm{stake}}, s_{\mathrm{cur}}, s_{\mathrm{brev}} \in [0, 100]$을 계산하고, 그 평균과 **최솟값**을 섞는다.

$$
V(t) = \mathrm{round}\left(0.6 \cdot \frac{1}{5}\sum_{k} s_k(t) + 0.4 \cdot \min_{k} s_k(t)\right)
$$

최약 고리 가중은 의도적이다: 네 속성이 강하고 하나가 죽은 훅은 그 죽은 지점에서 샌다. 평균만 쓰면 이를 가린다.

| 속성 | 정의(코드) | 바닥 | 가감 |
| :--- | :--- | ---: | :--- |
| `SPECIFICITY` | 구체성 | 34 | 숫자·단위 토큰(정규식 `\b\d[\d,.]*\s?` 뒤에 퍼센트·k·m·x·s·m·h 접미가 붙거나 `$`가 앞에 오는 숫자, 또는 `\d+ second/minute/hour...`) × **+22**, 모호어(`amazing`·`insane`·`secret`·`best` 등 20개) × **−16**, 군더더기(`basically`·`just`·`really`·`guys` 등 17개) × **−5**, 문장 첫 단어를 제외한 대문자 고유명사 × **+6(최대 +18)** |
| `ADDRESS` | 시청자 지칭 | 26 | `you`·`your`·`you're`·`yourself` 등장 × **+20**, 첫 6단어 안에 있으면 **+30** |
| `STAKES` | 잃는 것 | 22 | `lose`·`lost`·`waste`·`quit`·`fail`·`broke`·`risk`·`before`·`stop`·`never`·`die` 등 × **+26**, 숫자 토큰 있으면 **+14** |
| `CURIOSITY` | 열린 질문 | 24 | `why`·`how`·`what`·`which`·`until`·`before`·`but`·`nobody`·`almost`·`except`·`reason`·`actually` × **+17**, `?`로 끝나면 **+18**, `because`·`so that`·`which means`로 스스로 답하면 **−18** |
| `BREVITY` | 길이 | 9–24단어 **100** | 9개 미만이면 30과 100 − 11(9−n) 중 큰 값, 24개 초과면 10과 100 − 7(n−24) 중 큰 값. "~150 wpm으로 10초 안에 말하는 대역" |

각 속성은 $[0,100]$으로 클램프하고, 판정 밴드는 STRONG(72 이상), WORKABLE(55 이상), WEAK(55 미만)이다. 가장 약한 속성 하나를 골라 고정 조언(`FIX`)을 붙인다(예: `ADDRESS` → "첫 여섯 단어 안에 'you'를 말하라"). 여러 훅을 파일로 넘기면 `VERDICT` 내림차순으로 정렬하고 우승자를 출력한다.

**공식 분류**(`classify`): 21개 공식 $f$에 대해 제목·훅이 맞히는 정규식 개수

$$
F(t) = \arg\max_{f \in \mathcal{F}} \lvert \lbrace p \in \mathrm{match}(f) : p \text{ matches } t \rbrace \rvert
$$

가운데 최대가 0이면 `Unclassified`("보통은 훅이 아니라 요약문이라는 뜻")다. `swipe.py`는 같은 분류기를 **제목**에 적용한다.

### D. 제목·썸네일 쌍 린트

`title.py`는 제목 $T$와 선택적 썸네일 $U$를 받아 이슈 $I$와 칭찬 $G$를 모으고

$$
S(T, U) = \mathrm{clamp}\left(100 - 14\lvert I \rvert + 4\lvert G \rvert, 0, 100\right)
$$

로 점수를 낸다. 검사 항목: 길이 $>100$은 하드 실패, $>60$은 데스크톱 검색 잘림, $>40$이면 모바일 피드에서 보이는 머리(40자에서 단어 경계로 자름)를 보여 주고 "주어가 살아남는지 보라"; 3자 초과 전부 대문자 단어가 2개를 넘으면 소음; 모호어 목록(16개) → 숫자·이름·날짜로 바꾸라; 숫자가 없으면 `no-number`; 제목이 `?`로 끝나면 칭찬; 첫 3단어가 전부 불용어면 `front-load`; 썸네일이 있으면 **불용어를 뺀 단어 집합의 교집합**이 비어야 하고(`duplicate`), 썸네일 단어가 4개를 넘으면 `thumb-length`.

### E. 편집 결정 목록 — 공백·군더더기·재테이크

`deadair.py`는 타임스탬프 큐 $c_i = (s_i, e_i, t_i)$를 읽는다(SRT·VTT·Whisper JSON). 문턱 $\phi$는 기본 **0.45초**(`--floor`)다.

- **DEAD**: 연속 큐 사이 공백 $g_i = s_i - e_{i-1} > \phi$이면, 양쪽에 $\phi/2$를 남기고 구간 $e_{i-1} + \phi/2$부터 $s_i - \phi/2$까지를 자른다.
- **FILLER**: 큐 텍스트 전체가 군더더기 정규식(`um|uh|so|okay|yeah|like|anyway|basically|actually|you know|i mean|let me see|hold on` 반복)에만 맞으면 그 큐를 자른다.
- **REPEAT**: 직전의 **실제 발화** 큐(군더더기·공백 큐를 건너뜀)와 현재 큐의 정규화 단어(영소문자·공백) 첫 5개가 같고 길이가 3 이상이면, 앞 테이크를 자른다.

출력은 `cuts[]`, 제거 총량 $\mathrm{removed} = \sum (b_j - a_j)$, 결과 러닝타임 $\mathrm{out} = \mathrm{dur} - \mathrm{removed}$, JSON 옵션. 미디어 파일은 건드리지 않는다. `/yt-edit`는 자막이 없으면 `whisper`·`faster-whisper`·비공개 업로드의 자동 자막을 쓰게 하고, 시간을 추측하지 말라고 한다.

### F. 챕터 — 멈춤과 어휘 이동으로 경계를 고른다

`chapters.py`는 `deadair.py`의 파서를 재사용한다. 각 큐 경계 $i$에 대해 앞 12큐와 뒤 12큐의 키워드 집합 $K_b, K_a$(4자 이상, 불용어 제외)의 Jaccard 거리와 공백으로 점수를 매긴다.

$$
B_i = 1.6 \cdot g_i + 3.2 \cdot \left(1 - \frac{\lvert K_b \cap K_a \rvert}{\lvert K_b \cup K_a \rvert}\right)
$$

점수 내림차순으로 탐욕 선택하되 목표 개수(기본 7)까지, 이미 고른 경계와 10초 이상 떨어지고 끝까지 10초 이상 남은 것만 고른다. 첫 경계는 0.0이고, 각 경계의 제목 초안은 구간 키워드 빈도 상위 3개를 대문자화한 것이다("당신의 단어가 아니라 주제 단어이므로 붙여 넣기 전에 다시 제목을 지어라"). 유효성은 **챕터 3개 이상 ∧ 첫 항목 00:00 ∧ 모든 챕터 10초 이상**이다(유튜브가 조용히 무효화하는 규칙).

### G. 유지율 판독 — 세 가지 다른 문제

`retention.py`는 CSV에서 (위치, 시청률) 쌍 $(x_i, y_i)$을 읽는다(최소 8개 데이터 포인트). 축이 백분율인지($\max x \le 100.5$) 초 단위인지 판별하고, `--duration`을 주면 백분율을 초로 환산한다. 기준선 $y_0$(첫 값, 없으면 100)과 컷오프(초 축이면 30초, 백분율 축이면 `--duration`이 있을 때 30초에 해당하는 %, 없으면 10%)로

$$
H = y_0 - \min\lbrace y_i : x_i \le \mathrm{cutoff} \rbrace, \qquad
r_i = \frac{y_{i-1} - y_i}{x_i - x_{i-1}}
$$

를 계산한다. 상위 5개의 급락 구간 중 낙폭 $y_{i-1} - y_i > 0.8$인 것을 **CLIFF**로, 컷오프 이후 $r_i$의 평균을 **SLIDE**로 보고한다. 판정은 $H < 25$ healthy, $25 \le H < 40$ leaking, $H \ge 40$ severe다. 자막이 있으면 각 급락 시각 $\pm 4$초의 발화를 최대 140자로 붙인다.

### H. 아웃라이어 배수 — 채널 자신의 중앙값 대비

`swipe.py`는 입력 배열(채널·제목·조회수·URL·길이)을 채널로 묶는다. 채널 $C$의 비디오 수가 4 미만이면 "중앙값이 의미 없다"며 건너뛰고 목록에 남긴다. 그 외에는

$$
m(v) = \frac{\mathrm{views}(v)}{M(C(v))}
$$

로 배수를 계산해($M(C)$는 채널 $C$의 조회수 중앙값) $m \ge$ 문턱(기본 1.5, 예시 `--min 2.0`)인 것만 내림차순으로 보여 주고, 각 제목을 21개 공식으로 분류한 이름을 붙인다. "공식은 화면의 단어에 대한 판단이지 왜 퍼졌는지에 대한 주장이 아니다"라고 출력과 스킬 문안이 모두 밝힌다. 입력은 `yt-dlp --flat-playlist -J`·공개 페이지·수동 목록으로 사용자가 모은 JSON이다. 도구 자체는 네트워크를 쓰지 않는다.

### I. 교차 검증 — 저장소가 제공한 21개 예시를 도구로 다시 채점

`hooks.json`의 각 공식에 실린 `example` 21개를 `hookscore.py`로 직접 채점하면 다음과 같다(2026-12-27 실측).

| 지표 | 값 |
| :--- | ---: |
| 판정 분포 | **WEAK 18 · WORKABLE 3 · STRONG 0** |
| `VERDICT` 중앙값 / 평균 | 40 / 42.0 |
| 최고 / 최저 | 65(`The Question`) / 34(`Before and After`·`Contrarian Flip`·`The Superlative`) |
| 공식 자기 분류 일치 | **13/21**(61.9%). 불일치 예: `The Warning`→`The Question`, `The Origin`→`Someone Else's Result`, `The Comparison`→`The Statistic`, `The Direct Address`→`The Superlative`, `The Receipt`→`The Statistic`; `The List`·`The Clock`·`The Mistake`는 `Unclassified` |
| `The Statistic` 예시("97% of the people who start a channel quit before video 30...") | SPECIFICITY 96·ADDRESS 26·STAKES 88·CURIOSITY 58·BREVITY 100 → **55 WORKABLE**, 최약 `ADDRESS`(첫 6단어에 'you' 없음) |

이 결과는 도구의 성격을 정확히 보여 준다. ① 헤드라인 예시들도 자기 기준의 STRONG(72)에 닿지 못한다. 21개 예시는 "공식의 형태"를 보여 주려고 쓴 문장이고, 점수 패널은 "약한 고리를 찾아 고치라"는 진단 도구다. ② 분류기는 단어 패턴 기준이라 21개 중 8개는 다른 공식으로 분류되거나 분류되지 않는다. ③ 같은 이유로 `curiosity`의 "스스로 답하면 −18" 규칙이 "Here is what the other 3% do differently." 같은 예시를 감점한다. README의 "formula classifier is about the words, not the result", "hookscore is a heuristic, not a predictor"가 실측으로 확인된다.

또한 도구는 **영어 단어 목록과 영어 정규식에 고정**돼 있다. 한국어 훅 "구독자 400명에서 20만 명까지 7개월 걸렸어요. 제가 바꾼 건 딱 하나입니다."를 넣으면 단어 추출이 `[a-z0-9'%$.]+`이라 한국어 단어를 세지 못해 SPECIFICITY 34·ADDRESS 26·STAKES 22·CURIOSITY 24·BREVITY 56 → **28 WEAK**, 공식은 `Unclassified`로 나온다. `title.py`도 길이는 문자 수로 세지만 단어 집합은 영문만 잡아 한국어 제목에서는 중복·전면 배치 판정이 사실상 무력하다.

### J. 귀납적 편향(Inductive Bias)과 설계 철학

- **측정 우선·정직한 한계 공개.** "눈대중하지 말고 도구를 실행하라", "점수 높음은 약속이 아니다", "공식은 단어에 대한 판단이다", "태그는 별로 중요하지 않다", "숫자를 지어내지 않는다" — 과장 대신 도구가 무엇을 말할 수 있고 없는지 먼저 적는다.
- **말투가 1급 입력.** `voice.md`는 스킬 11개가 공유하는 단일 프로필이고, 없으면 영상 3개로 추론해 쓰게 한다. "카메라 앞에서 소리 내어 읽어야 한다"는 제약이 프롬프트 설계를 지배한다.
- **다른 공식의 반복.** 21개 공식 각각에 `shape`·`example`·`fails_when`이 붙어 있어, 스킬이 훅을 만들 때 "이 공식은 언제 실패하는가"를 함께 고려하게 한다.
- **한 번에 하나.** `/yt-audit`의 "문제 20개를 나열하는 진단은 중요한 하나를 피하는 방법이다", `/yt-script`의 "닫는 요청은 하나, 셋이 아니다", `/yt-shorts`의 "주변 없이도 살아남는 순간".
- **사람이 게시한다.** 게시 기능은 의도적으로 없다. 모든 산출은 복사용 블록과 "ship or change?" 질문이다. "채널을 무인으로 운영한다고 주장하는 어떤 것도 이 구분을 염두에 두고 읽어야 한다"고 README가 못 박는다.
- **공개 읽기만.** `/yt-viral`은 "읽는다, 긁지 않는다. 공개 목록만, 절대 로그인하지 않고 자격증명을 건드리지 않는다".

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2026-12-27 KST)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 11,832 / 3,069 / 226 | 생성 / 최근 push | 2026-09-16 / 2026-09-16 (갱신 없음) |
| Open issues | 179 | 커밋 / 기여자 | 1 / 1 |
| 릴리스 / 태그 | 0 / 0 | 저장소 크기 | 32 KB |
| 파일 / 줄 | 24 / 1,492 | 스킬 / 도구 | 11 / 6 (535줄) |
| 훅 공식 / 패턴 | 21 / 66 | README | 109줄 |
| 라이선스 | MIT | 테스트·CI | 0 / 0 |
| 창설 후 경과 | 약 102일(갱신 0회) | 예시 21개 자체 채점 | WEAK 18·WORKABLE 3·STRONG 0 (중앙값 40) |

### B. 비교 — "유튜브 크리에이터 도구·에이전트 스킬" 범주에서의 위치

| 도구 | 정체 | 스킬·도구 수 | 측정 도구 | 게시 | 라이선스 | 최근 갱신 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **youtube-agent-skill** (`Jakeschincariol`) | 채널 운영 Claude 스킬 팩 | 스킬 11 · Python 6 (535줄) | 훅 점수·제목/썸네일 린트·EDL·유지율·챕터·아웃라이어 | 없음(의도적) | MIT | 2026-09-16(커밋 1) |
| `youtube-research-skills` (`TubeLabHQ`) | 유튜브 리서치 스킬 | 스킬 계열(아웃라이어·니치·경쟁·댓글) | 리서치 중심 | 없음 | MIT | 2026-12-16 |
| `social-media-research-skills` (`ScrapeCreators`) | 소셜 리서치 스킬 | 스킬 계열(아웃라이어 포스트·댓글 채굴·경쟁 분석·광고 라이브러리) | 멀티 플랫폼 리서치 | 없음 | MIT | 2026-12-11 |
| `herk-edit-kit` (`nateherkai`) | 영상 편집 스킬 키트 | 스킬 15(Codex·Claude Code) | 편집·전사 | 없음 | NOASSERTION | 2026-10-14 |
| `youtube-automation-agent` (`darkzOGx`) | 셀프호스팅 영상 생성 에이전트 | 자동화 파이프라인 | 주제→나레이션 영상 | 생성(자동화) | MIT | 2026-12-21 |
| `youtube-marketing-skills` (`adityaarsharma`) | 에이전트 무관 성장 툴킷 | AI 명령 21 + 라이브 채널 MCP | 채널 데이터 | — | MIT | 2026-12-14 |
| `explainer-video` (`doorlessai/explainer-video`, 아카이브) | 스타일 결정론 코드 | Three.js·Canvas 템플릿 132 | 렌더·QA | 영상 렌더 | MIT | 2026-12 |
| `ffmpeg-skill` (`kajisho5/ffmpeg-skill`, 아카이브) | 로컬 미디어 편집 스킬 | 도구 42 | 플랫폼 적합성 PASS/WARN/FAIL | 파일 편집 | 저장소 정책 | 2026-12 |
| VidIQ·TubeBuddy 등 상용 SaaS | 구독형 분석·SEO 서비스 | — | 키워드·경쟁·키워드 스코어 | 예약 게시 등 | 사유 | — |
| 일반 "유튜브 프롬프트 팩" | 프롬프트 모음 | — | 없음 | 없음 | 다양 | — |

차별점은 **"로컬 도구가 판단의 일부를 기계로 내린" 것**이다. 훅 점수 패널(최약 고리 가중)·제목/썸네일 중복 검사·EDL 시간코드·유지율 CSV 파싱·챕터 규칙 검증·채널 중앙값 배수는 프롬프트만으로는 재현하기 어려운 결정론적 계산이다. 반대로 `yt-viral`의 아웃라이어 수집은 사용자(`yt-dlp`)에게 맡기고, 리서치형 경쟁 도구(`TubeLabHQ`, `ScrapeCreators`)처럼 데이터 수집을 자동화하지는 않는다. 편집 실행(`ffmpeg-skill`·`herk-edit-kit`)이나 영상 생성(`youtube-automation-agent`)과도 결이 다르다 — 이 팩은 **결정을 돕고 사람이 게시**한다.

### C. 정량적으로 측정되는 것과 아닌 것

- **직접 실행으로 확인되는 것**: 6개 도구가 표준 라이브러리만으로 실행된다. 이 문서 작성 시 `hookscore.py --hook ...`, `title.py --title ... --thumb ...`, `hooks.json` 21개 예시 일괄 채점(위 I절), 한국어 입력 반응을 직접 실행해 확인했다. 도구의 입출력 계약(JSON 옵션·정렬·판정 밴드)은 코드에 정확히 있다.
- **측정하지 않는 것**: 훅 점수와 실제 클릭률·시청 지속률의 상관. README가 밝힌 보정 표본은 **실제 숏폼 훅 74개**(자동 자막 첫 15초, 5개 채널의 조회수 상위 8개·하위 8개)뿐이고, 그 결과도 "의도적으로 나쁜 훅과 진짜 훅은 잘 가르지만, 같은 크리에이터의 히트작과 미스는 거의 못 가른다"는 자기 보고다. 보정 데이터·코드·재현 스크립트는 저장소에 없다. 테스트도 CI도 없다. 유지율 판정 문턱(25·40), 제목 감점(이슈당 14·칭찬당 4), 챕터 가중(1.6·3.2)의 근거 수치도 저장소에 없다.
- **운영 수치**: 스타 11,832·포크 3,069(포크/별 25.9%)이지만 커밋 1개·릴리스 0·갱신 0회다. 인기는 생성 직후의 확산이지 유지보수 이력이 아니다.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 유지보수·거버넌스

- **갱신이 멈춘 저장소.** 생성(2026-09-16) 직후 커밋 1개를 내고 102일 넘게 갱신이 없다. 릴리스·태그·브랜치도 `main` 하나뿐이다. `plugin.json` 버전 1.0.0도 고정이다. 열린 이슈 179개가 그대로 남아 있다.
- **단일 기여자·테스트 부재.** 기여자 1명, 테스트 파일 0, CI 워크플로 0. 도구 6개(535줄)의 회귀를 막는 자동 검사가 없으므로, 로컬 수정이나 포크 시 직접 검증해야 한다.
- **한국어·비영어권 사용의 구조적 한계.** 훅 점수의 속성 정의(단어 목록·정규식), 공식 21개의 `match` 패턴, 제목 린트의 단어 집합이 모두 **영어**다. 한국어 훅은 모든 속성이 바닥값에 가까워 WEAK로 떨어지고 공식 분류는 `Unclassified`가 된다(실측 28 WEAK). 한국어 크리에이터가 쓰려면 단어 목록·패턴을 직접 확장해야 하며, 그 수정본은 검증되지 않는다.
- **도구 6개를 잃는 사용 경로.** "Claude Code 없이 단일 `SKILL.md`를 채팅에 붙여넣기"는 `/yt-script`·`/yt-retention`·`/yt-edit`의 핵심(Python 도구)을 잃는다. README도 "그게 이 팩의 핵심 대부분"이라 인정한다.

### B. 휴리스틱의 실패 모드

- **점수는 예측기가 아니다.** README가 명시한다: "`hookscore.py`는 휴리스틱이지 예측기가 아니다. 낮은 점수는 다시 볼 이유이고, 높은 점수는 약속이 아니다." 보정 표본 74개·5채널은 작고, 같은 크리에이터의 히트작과 미스를 거의 가르지 못한다.
- **자기 예시도 STRONG을 못 넘는다.** 21개 공식 예시 중 STRONG 0개·WORKABLE 3개·WEAK 18개(중앙값 40)다. 패널은 "약한 고리 찾기"에는 유용하지만, 72점 이상이 아니면 훅이 나쁘다는 식으로 읽으면 예시 문장 대부분이 탈락한다. 문턱·가중치의 타당성은 어디에도 검증돼 있지 않다.
- **분류기 오분류.** 21개 예시 중 8개가 다른 공식으로 분류되거나 미분류다. `match` 패턴은 단어 기반이고, 제목·훅의 의도나 논증 구조를 보지 않는다. `swipe.py`가 붙이는 공식 이름도 같은 한계를 물려받는다.
- **속성 간 간섭.** `SPECIFICITY`는 문장 첫 단어를 제외한 대문자 단어에 +6을 주므로, 약어·브랜드명·영어가 아닌 대문자 표기에 민감하다. `CURIOSITY`의 "because/so that/which means가 있으면 −18"은 좋은 훅이 이유를 한 줄 붙이는 경우를 벌점한다. `BREVITY`는 단어 수로만 재어 다국어·자막 없는 경우 오판한다.
- **제목 린트의 단순함.** 감점과 칭찬을 단순 합산(이슈당 −14, 칭찬당 +4)해 100점이 쉽게 나온다. 예로 든 한국어 제목 28자는 "숫자 3개" 칭찬으로 100/100을 받았다. 썸네일 중복 검사는 불용어를 뺀 단어 집합 교집합이라 동의어·형태 변화를 못 잡고, 번역·다국어에서는 단어 집합이 비어 무력하다.
- **시간 문턱의 한계.** `deadair.py`의 공백 문턱 0.45초, `chapters.py`의 10초 간격·12큐 창, `retention.py`의 30초 컷오프와 급락 임계 0.8은 경험값이다. Whisper JSON의 `segments` 형식을 가정하고, 자막이 없으면 아무것도 못 한다.
- **유지율 파싱의 전제.** CSV의 첫 번째 숫자 열을 위치, 두 번째를 시청률로 읽는 단순 파서다. YouTube Studio 내보내기 열 순서·헤더가 바뀌거나 위치가 시간(초) 아닌 다른 단위면 오독한다. 데이터 포인트가 8개 미만이면 실행을 거부한다.
- **아웃라이어의 표본 조건.** 채널당 4개 미만은 건너뛰지만, 4개로 계산한 중앙값도 안정적이지 않다. `swipe.py`는 수집을 하지 않으므로 입력 품질(채널별 표본 수·기간·조회수 시점)이 결과를 좌우한다.
- **`voice.md` 의존.** 모든 스킬이 `~/.claude/youtube/voice.md`를 읽는다. 파일이 없으면 영상 3개를 요구하고, 사용자가 채우지 않으면 스킬이 임의로 말투를 추정한다. "잘못된 말투의 대본은 없는 것보다 나쁘다"는 전제상, 이 파일이 품질의 단일 실패점이다.

### C. 범위·기대의 실패 모드

- **게시·예약·분석 자동화는 없다.** 게시는 유튜브 Data API로 가능하지만 의도적으로 만들지 않았다. 스케줄 업로드, 댓글 자동 답글, 조회수 수집, 유지율 다운로드도 자동이 아니다(유지율 CSV는 사용자가 Studio에서 내려받아야 한다). "채널을 무인으로 운영"이라는 기대와 어긋난다.
- **스킬 이름과 실제 기능의 차이.** `/yt-seo`는 태그가 거의 무의미하다고 말하고 검색쿼리·설명에 집중하라고 한다. `/yt-viral`은 공개 목록만 읽고 로그인하지 않는다. `/yt-shorts`는 자동 렌더·자막 합성까지 하지 않고 후보와 첫 문장을 제안한다. 이름만 보고 기대하면 실망한다.
- **영상 수집 도구 의존.** `/yt-viral`은 `yt-dlp --flat-playlist -J`를 예시로 권하지만, 도구를 번들하지 않으며 수집 명령·표본 설계는 사용자 몫이다. 유튜브 측 제한·약관·차단은 사용자가 감수한다.
- **창작 판단의 외주화 위험.** 훅 점수·제목 점수·유지율 판정이 모두 단일 숫자 밴드로 요약되므로, 크리에이터가 점수를 최적화하다 자기 목소리(`voice.md`)와 다른 방향으로 갈 수 있다. README의 "낮은 점수는 다시 볼 이유, 높은 점수는 약속 아님"이 그 방어선이다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

- **에이전트**: Claude Code(스킬 폴더·플러그인·마켓플레이스), 또는 Claude 호스트(저장소 URL 붙여넣기·단일 `SKILL.md`). 플러그인 설치 시 `/plugin marketplace add Jakeschincariol/youtube-agent-skill` → `/plugin install youtube-agent`.
- **런타임**: Python 3(표준 라이브러리만), `git`. 네트워크 호출 없음(도구는 로컬 파일만 읽음). 외부 키·가입·계정 연결 없음.
- **사용자 파일 3종**: `~/.claude/youtube/voice.md`(필수 권장), `transcript.srt`/`.vtt`/Whisper `.json`(편집·챕터·유지율 발화), `retention.csv`(Studio → Analytics → Engagement → 관객 유지율 → 다운로드), `collected.json`(`/yt-viral` 입력).
- **스킬 파일 위치**: 전역 `~/.claude/skills/yt-*`, 또는 프로젝트 `.claude/skills/yt-*`.

### B. 설치·실행 커맨드

```bash
# 1) Claude에 붙여넣기: 저장소 URL + "Install this skill, then confirm /yt-script works."

# 2) 수동 복사(전역)
git clone https://github.com/Jakeschincariol/youtube-agent-skill.git
cp -r youtube-agent-skill/skills/yt-* ~/.claude/skills/

# 3) 플러그인으로 설치 (Claude Code 안에서)
#   /plugin marketplace add Jakeschincariol/youtube-agent-skill
#   /plugin install youtube-agent

# 4) 말투 프로필 준비(모든 스킬이 읽는다)
mkdir -p "$HOME/.claude/youtube"
cp youtube-agent-skill/templates/voice.md "$HOME/.claude/youtube/voice.md"
#   또는 잘된 본인 영상 3개를 보여 주고 "write my voice.md from these"
```

```bash
# 도구 6개 직접 실행 (표준 라이브러리 전용 Python 3)
python3 skills/yt-script/hookscore.py --hook "one line"          # 훅 하나 점수 패널
python3 skills/yt-script/hookscore.py hooks.txt --json          # 여러 개 정렬·JSON
python3 skills/yt-package/title.py --title "..." --thumb "..."   # 제목+썸네일 쌍 린트
python3 skills/yt-edit/deadair.py transcript.srt --floor 0.35 --json
python3 skills/yt-chapters/chapters.py transcript.srt --target 8
python3 skills/yt-retention/retention.py retention.csv --duration 600 --transcript transcript.srt
python3 skills/yt-viral/swipe.py collected.json --min 2.0
```

```json
[
  {"channel": "Some Channel", "title": "...", "views": 412000, "url": "https://...", "duration": 613}
]
```

```text
# collected.json 예시 수집 명령(도구가 번들하지 않음; 공개 목록만)
yt-dlp --flat-playlist -J "https://www.youtube.com/@somechannel/videos" > raw.json
```

### C. 스킬별 입출력 요약

| 스킬 | 입력 | 출력 |
| :--- | :--- | :--- |
| `/yt-script` | 아이디어 1개, `voice.md` | 훅 5안 → `hookscore.py` → 상위 2안 패널 + `[ON SCREEN: ...]` 비트별 대본 + 150 wpm 러닝타임 |
| `/yt-package` | 제목 후보·썸네일 문구 | `title.py` 이슈·점수, 쌍으로 고친 제목·썸네일 |
| `/yt-edit` | SRT/VTT/Whisper JSON | EDL(`DEAD`/`FILLER`/`REPEAT`, 시간코드), 제거 총량·결과 러닝타임 |
| `/yt-comment` | 댓글 스레드 | 4갈래 분류·`voice.md` 말투 답변 초안·고정할 댓글 1개 |
| `/yt-plan` | 가용 시간, 반쯤 만든 작업 | 앵커 1 + 저렴한 것 1 + 숏츠 3의 주간 계획 |
| `/yt-viral` | `collected.json`(채널당 4개 이상) | 배수 상위 5·공식·공통 구조 1개·이번 주에 만들 수 있는 것 |
| `/yt-retention` | `retention.csv`(±자막) | HOOK LEAK·CLIFF 5·SLIDE, 급락 시각 발화, 판정(healthy/leaking/severe) |
| `/yt-shorts` | 자막 | 20–55초 자립 구간 후보 + 각각의 새 첫 줄 |
| `/yt-seo` | 제목·주제 | 설명문·가치 있는 태그·이겨야 할 검색쿼리 3개 |
| `/yt-chapters` | 자막 | 규칙 검증된 챕터 블록(초안 제목은 다시 짓기) |
| `/yt-audit` | 채널(최근 제목 10개·썸네일·최근 3편 첫 15초·업로드 리듬·유지율) | 고칠 것 하나·이미 잘하는 세 가지·아직 하지 말 것 |

### D. 검증·연구 활용 포인트

- **재현 가능한 실험의 출발점.** `hooks.json` 21개 예시를 `hookscore.py`로 다시 채점(이 문서 I절)하면 도구의 판정 분포와 분류기 일치율을 즉시 재현할 수 있다. 한국어·다국어 훅으로 확장한 뒤 속성별 분포를 비교하면, 영어 단어 목록 편향의 크기를 정량화할 수 있다.
- **판단을 도구로 내리는 스킬 설계.** "스킬이 반드시 로컬 도구를 실행한다"는 계약(`SKILL.md` 안의 실행 명령·"눈대중하지 말라")은 프롬프트-단독 스킬의 약점(같은 입력에 다른 점수)을 줄이는 패턴이다. 다만 도구의 가중치·문턱이 검증되지 않았으므로, 점수는 결정론적 **진단 신호**로만 쓰고 최종 판단은 사람이 해야 한다.
- **비용·안전.** API 키·계정 연결·게시 기능이 없어 실패 시 잃을 것이 적다. 유일한 외부 접근은 `/yt-viral`의 공개 목록 수집(사용자가 실행)이다. 로컬 파일(자막·유지율 CSV)에는 채널·시청자 정보가 들어갈 수 있으므로 저장 위치를 관리해야 한다.
- **적용 시 주의.** 갱신이 멈춘 저장소·테스트 없음·영어 전용 휴리스틱·`voice.md` 필수·게시 미지원·"점수는 예측이 아님"을 먼저 확인해야 한다. 한국어 채널에 그대로 쓰면 점수 패널이 WEAK/Unclassified로 떨어지므로, 도구의 단어 목록과 정규식을 자기 언어에 맞게 확장한 사본을 별도로 관리하는 편이 낫다.
