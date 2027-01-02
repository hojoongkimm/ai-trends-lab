# 🎞️ Claude Animation Skills (artemnovitckii/claude-animation-skills): 한 줄 스킬로 세로 릴스를 만드는 16개 스킬 — HyperFrames 0.8.34 고정·3D는 Playwright 헤드리스 WebGL·Kokoro/Parakeet 음성 타이밍

- **Repository**: [artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) · [README](https://github.com/artemnovitckii/claude-animation-skills/blob/main/README.md) · [install.sh](https://github.com/artemnovitckii/claude-animation-skills/blob/main/install.sh) · [kit/anim.py](https://github.com/artemnovitckii/claude-animation-skills/blob/main/kit/anim.py) · [kit/setup.sh](https://github.com/artemnovitckii/claude-animation-skills/blob/main/kit/setup.sh) · [kit/words.py](https://github.com/artemnovitckii/claude-animation-skills/blob/main/kit/words.py) · [.claude-plugin/plugin.json](https://github.com/artemnovitckii/claude-animation-skills/blob/main/.claude-plugin/plugin.json) · [skills/graph/SKILL.md](https://github.com/artemnovitckii/claude-animation-skills/blob/main/skills/graph/SKILL.md) · [skills/ps2/SKILL.md](https://github.com/artemnovitckii/claude-animation-skills/blob/main/skills/ps2/SKILL.md) · [skills/stick-figure/SKILL.md](https://github.com/artemnovitckii/claude-animation-skills/blob/main/skills/stick-figure/SKILL.md) · [skills/zach-d-films/SKILL.md](https://github.com/artemnovitckii/claude-animation-skills/blob/main/skills/zach-d-films/SKILL.md) · 모든 스타일 미리보기 [docs/all-styles.gif](https://github.com/artemnovitckii/claude-animation-skills/blob/main/docs/all-styles.gif) · 홈페이지 [novitckii.com/resources/animation-skills](https://novitckii.com/resources/animation-skills/)
- **Stars**: ⭐ 5,069 (forks 781, watchers 39, open issues 18, created 2026-11-01 02:53 UTC, last push 2026-12-14 01:59 UTC, 기본 브랜치 `main`, 저장소 크기 11,547 KB, topics `animation`·`claude-code`·`claude-skills`·`hyperframes`·`low-poly`·`motion-graphics`·`reels`·`threejs`·`voxel`), 누적 커밋 **17개**, 기여자 `artemnovitckii` 11·`Artem Novitckii` 2(=같은 저자) + `Alif Tazaka`·`lazaak7-arch`·`guilinleolee`·`lukedale7776-web` 각 1, GitHub Release **0개**·태그 0개, 브랜치 `main` 1개, GitHub 언어 **HTML 565.4 KB**·JavaScript 160.8 KB·Python 50.0 KB·Shell 10.4 KB·PowerShell 3.75 KB, **MIT**, 플러그인 버전 1.2.0, 2027-01-02 13:30~14:00 KST `gh api`·`--depth 1` 클론·이슈 API 실측
- **Category**: `Skills` / Claude Code Animation Skills · Short-Form Vertical Video · Motion Graphics · Procedural Browser Rendering · Voice-Timed Captions
- **Project**: **Artem Novitckii**(novitckii.com)가 만든 Claude Code용 애니메이션 스킬 모음이다. `Type /ps2 grandma outruns the cops in Claude Code and get a finished vertical animation. No footage, no editing app, and everything renders on your own computer.` 퀵 스킬 13개(`/ps2`·`/sims`·`/roblox`·`/anthropic`·`/vox`·`/low-poly`·`/minecraft`·`/kurzgesagt`·`/dan-koe`·`/map-route`·`/breakdown`·`/graph`·`/minimalistic-graphics`)는 스타일별 '부품 키트'에서 장면을 골라 `spec.json`을 채워 렌더하고, `/stick-figure`와 `/zach-d-films`(`/zach-3d-films`는 같은 스킬의 다른 이름)는 목소리·단어 타이밍까지 있는 **풀 설명 릴**이다. 빠른 스킬 렌더는 HyperFrames(HeyGen), 3D는 three.js, 2D 모션은 GSAP, 엔진 렌더의 헤드리스 Chrome은 Playwright가 맡는다.
- **License / Runtime**: **MIT**(저장소 코드). 번들 폰트는 SIL OFL 1.1(`kit/fonts/OFL-*.txt` 8개, `stick-figure/.../fonts/OFL-*.txt` 2개). 지도는 Natural Earth 해안선과 NOAA ETOPO1 지형(퍼블릭 도메인). 실행: **macOS·Linux**에 `ffmpeg`·Node.js 18+·Python 3.9+; 목소리·단어 정렬(`--voice`)은 Python 3.10~3.13과 약 1 GB 모델(Kokoro v1.0 ONNX·Parakeet TDT 0.6b v2 int8). 의존 패키지는 저장소에 없고 설정 때 설치: `three 0.169.0`·`playwright 1.49.1`·`@fontsource/montserrat 5.1.0`(`kit/package.json`), GSAP 3.12.5(cdnjs에서 다운로드), **`hyperframes@0.8.34`**(`kit/anim.py`에 고정, npx로 당겨 실행). Windows는 `/zach-d-films`만 PowerShell 설정(`kit/setup.ps1`), 나머지는 macOS·Linux에서만 시험했다고 README가 한정한다.
- **Key Themes**: 스킬 하나 = 폴더 하나(`SKILL.md`·`build.py`·`template.html`), `spec.json → template.html(__SPEC__·__DURATION__ 치환) → HyperFrames render → MP4`(1080×1920·30 fps·무음), **인스타그램 안전 영역**(상단 220 px·하단 420 px 가림)이 빨간 상자로 찍힌 **콘택트 시트**, 2D 약 10초·3D 1.5~2.5분 렌더, 스타일별 **부품 키트 + 취향 규칙**(`## Taste`, `## Style`), `--snap` 미리 프레임, **stick-figure 2D 캔버스 엔진**(whip 전환·캐릭터 리그·코드 합성 음악·효과음), **zach-d-films three.js 엔진**(절차적 사람·소품·DOF·블룸·느린 충격·빨간 힘 리플), **단어 타이밍**(Parakeet→`words.json`)과 **TTS**(Kokoro 로컬 무료 또는 ElevenLabs), −14 LUFS 마스터, `install.sh`의 심링크 설치와 `/plugin` 마켓 설치

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

세로 릴은 촬영 소재·편집 앱·음원 없이도 만들 수 있다 — 장면이 전부 코드(HTML·SVG·canvas·three.js)로 정의되고 브라우저가 프레임을 그리며 `ffmpeg`가 MP4로 묶기 때문이다. 이 저장소가 겨냥하는 병목은 여섯이다.

1. **소재·촬영·편집이라는 진입 장벽.** 보통 릴은 카메라, 소재, 편집 앱, 목소리를 모두 구해야 한다. 여기서는 `Type a skill's name with your idea` 한 줄이면 스타일 템플릿이 장면을 코드로 짓고 **내 컴퓨터에서** 렌더한다. 소재 없이, 편집 앱 없이, 계정·워터마크 없이 끝난다.
2. **"느낌"은 일반 프롬프트로 안 나온다.** PS2-era 게임 화면(저해상도 3D·네온 젖은 거리·HUD 레이더·원티드 별·MISSION PASSED), 2004년 생활 시뮬(단면 집·수정·욕구 막대), 복셀 건설, 종이 콜라주 설명, 플랫 벡터 우주, 한 점에서 자라나는 선화는 각각 자기 규칙이 있다. 그래서 스킬마다 `template.html`에 스타일 키트를, `SKILL.md`에 **취향·금기 규칙**을 따로 둔다.
3. **세로 화면의 안전 영역.** 인스타그램은 위 약 220 px·아래 약 420 px를 가린다. 렌더 상수는 **상단 220·하단 1500·좌우 100**(1080×1920 기준, 안전 영역 880×1280)이고, 콘택트 시트에는 그 경계를 빨간 상자로 그려 사람이 확인하게 한다.
4. **설명 릴은 목소리와 단어 타이밍이 핵심이다.** 자막이 말과 어긋나면 릴이 무너진다. 그래서 로컬 TTS(Kokoro)와 로컬 단어 정렬(Parakeet, sherpa-onnx)로 **API 키 없이** 단어별 시각을 얻고, 컷과 자막을 그 시각에 붙인다. 목소리를 새로 녹음해도 단어가 같으면 기존 컷을 새 테이크에 워프한다.
5. **스타일이 늘면 코드가 늘어난다.** 16개 스킬 폴더(고유 15종)를 각각 따로 관리하면 설치·업데이트가 번거롭다. 그래서 공통 `kit/`(렌더·시트·스냅숏·단어 타이밍·설정)을 두고 `install.sh`가 모든 스킬을 `~/.claude/skills/`로 심링크한다.
6. **빠르게 끝나야 릴이 나온다.** 2D 템플릿은 약 10초, 3D는 1.5~2.5분이면 렌더된다. `--snap`으로 전체 렌더 전에 시간대별 PNG를 먼저 보고 고친다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 파일 109개, 스킬 폴더 16개, 템플릿 13장

| 영역 | 규모 | 내용 |
| :--- | ---: | :--- |
| `.claude-plugin/` | 2파일 | `marketplace.json`·`plugin.json`(name `animation-skills`, version `1.2.0`, 16개 스킬 설명, `source: "./"`) |
| `install.sh` | 639 B | `skills/*/`를 `~/.claude/skills/`로 심링크(기존 실폴더는 건너뜀), 이어서 `kit/setup.sh` 실행 |
| `kit/` | `anim.py` 167줄·`words.py` 115줄·`setup.sh` 129줄·`setup.ps1` 66줄·`package.json`·`package-lock.json`·폰트 13 woff2+OFL 8 | 공통 빌드·시트·단어 타이밍·설정 |
| 퀵 스킬 13개 | 폴더마다 `SKILL.md`·`build.py`(총 418줄)·`template.html`(총 **5,426줄**) | anthropic 911·roblox 702·ps2 639·sims 560·low-poly 533·vox 512·minecraft 508·map-route 303·breakdown 263·kurzgesagt 163·graph 115·minimalistic-graphics 113·dan-koe 104줄 |
| `/stick-figure/engine/` | `make.sh` 59·`template/audio.py` 236·`web/` `shots.js` 398·`env.js` 257·`chars.js` 232·`lib.js` 108·`main.js` 72·`warp.js`·`words.js`·`index.html`·`tools/` `align.py` 63·`render.js` 51·`tts_kokoro.py` 41·`tts_elevenlabs.py` 43 | 2D 캔버스 설명 릴 엔진 + 완성 예시("해적 안대" 37초) |
| `/zach-d-films/engine/` | `render.mjs` 67·`captions.py` 44·`index.html`·`src/` `shots.js` 468·`human.js` 379·`props.js` 293·`main.js` 158·`textures.js` 150·`anim.js` 74·`materials.js` 42 — 9파일 **1,675줄** | three.js 3D 설명 릴 엔진 + 완성 예시(29.5초·9샷 "고대 갑옷이 총알을 막을까") |
| `/zach-3d-films/` | `SKILL.md` 16줄 | `/zach-d-films`의 별칭 — 실제 폴더를 가리키고 그 SKILL.md를 따르게 한다 |
| `SKILL.md` 16개 | 합계 **1,191줄** | 최대 sims 150·ps2 124·vox 122·roblox 122줄 |
| `docs/` | `all-styles.gif` 8.7 MB | 열다섯 스타일이 루프하는 미리보기 |

- **파일 확장자**: Python 20·Markdown 17·JavaScript 15·HTML 15·woff2 13·txt 10·JSON 8·sh 3·ttf 2·wav 1·ps1 1·mjs 1·gif 1 — 총 **109파일**.
- **스킬 16폴더 vs 고유 15종**: 폴더는 16개지만 `zach-3d-films`는 `zach-d-films`의 별칭이라 고유한 스타일은 15종이다(README 표도 15행). 플러그인 설명은 "Sixteen skills"라고 센다.
- **워크플로 시험 없음**: `.github/` CI·테스트 폴더가 없다. 각 `SKILL.md`의 "Check the sheet"가 사람이 콘택트 시트를 눈으로 검사하는 단계다.

### B. 공통 빌드 경로 — `kit/anim.py` 167줄

퀵 스킬의 `build.py`(26~41줄)는 `DEFAULTS`·`check(spec)`·`duration`만 정의하고 `anim.build(template, defaults, duration=..., three=..., check=...)`를 부른다. 공통 흐름은 다음과 같다.

1. **명세 읽기.** `spec.json`에 `DEFAULTS`를 채우고(`setdefault`), `DEFAULTS`·`out`·`hold`·`template` 밖의 모르는 필드는 "note: ignoring unknown spec fields"로 알린다.
2. **길이.** 최종 길이 = `duration(spec) + hold`(초). 템플릿의 `__DURATION__` 자리에 `f'{dur:.3f}'`로 들어간다.
3. **준비(`prepare`).** `.work/<stem>/index.html`에 `__SPEC__`(JSON, `</` 이스케이프)과 `__DURATION__`을 치환해 쓰고, `kit/fonts/*.woff2`와 `vendor/gsap.min.js`를 하드링크(실패 시 복사)한다. `three=True`면 `three.module.js`와 애드온(`RoomEnvironment.js`·`RoundedBoxGeometry.js`·`BufferGeometryUtils.js`)까지 링크한다.
4. **렌더.** `npx --yes hyperframes@0.8.34 render <work> -o <out.mp4> --fps 30 -q high`. 출력이 없으면 stdout/stderr 끝 3,000자를 잘라 오류로 낸다. **HyperFrames 버전은 0.8.34로 고정**돼 있다.
5. **콘택트 시트.** 완성 MP4에서 `ffmpeg`의 `fps=n/duration, scale=270:480, drawbox(빨간 안전 상자), tile=n×1`로 한 장 `*.sheet.jpg`를 만든다. 빨간 상자 좌표는 $k = 270/1080 = 0.25$로 축소한 `x=100k, y=220k, w=880k, h=1280k`, 두께 2, `red@0.8`이다.
6. **미리 프레임.** `--snap 1.5,3.2`를 주면 렌더 대신 `hyperframes snapshot --at`으로 그 시각들의 `frame-*.png`를 `*.snaps/`에 쓴다.

$$
W, H, \text{FPS} = 1080,\ 1920,\ 30, \qquad \text{safe} = [100, 220] \times [980, 1500]
$$

**설정 점검.** `check_setup(three)`가 `kit/vendor/gsap.min.js`(없으면 GSAP)와 `three=True`일 때 `kit/node_modules/three/build/three.module.js`(없으면 three.js)를 확인하고, 없으면 `bash kit/setup.sh`를 한 번 돌리라고 종료한다. `template` 필드가 있으면 명세 옆의 사용자 템플릿 사본을 쓴다(스타일 키트를 유지한 채 장면만 바꾸는 경로).

### C. 스타일 카탈로그 — 16폴더·15스타일

| 스킬 | 만드는 것 | 예시 프롬프트 | 유형 |
| :--- | :--- | :--- | :--- |
| `/ps2` **(신규)** | 레이더·원티드 별·MISSION PASSED가 있는 PS2-era 게임 장면 | `grandma outruns the cops` | 퀵 3D(약 2분) |
| `/sims` **(신규)** | 2004년 생활 시뮬: 단면 집·떠 있는 수정·욕구 막대 | `my Sim tries to make toast` | 퀵 3D |
| `/roblox` **(신규)** | 블록 게임 세계 이야기, 한 단어 자막 | `the floor is lava, at school` | 퀵 3D |
| `/anthropic` **(신규)** | 조용한 런치 필름: 하나의 고정 지평선, 그 둘레로 세계가 잘림 | `every horizon humans have crossed` | 퀵 |
| `/vox` **(신규)** | 종이 콜라주 설명: 팝업 지도·빨간 실·형광펜 | `why planes avoid Tibet` | 퀵 |
| `/low-poly` | PS1-era 3D, 거친 픽셀과 흔들리는 가장자리 | `the dog who waited at the station for 10 years` | 퀵 3D |
| `/minecraft` | 블록이 하나씩 쌓여 완성되는 복셀 건축 | `build a tiny cottage block by block` | 퀵 3D |
| `/zach-3d-films` (`/zach-d-films`) | 목소리에 맞춘 3D 카툰 "what if" 설명 | `could ancient armour stop an arrow?` | 풀 릴(three.js 엔진) |
| `/kurzgesagt` | 발광 행성·라벨 태그가 있는 플랫 벡터 우주 | `do all the planets fit between Earth and the Moon?` | 퀵 3D |
| `/dan-koe` | 흑백 선화: 한 점이 나무로 자란다 | `one choice, then the next` | 퀵 2D |
| `/stick-figure` | 음악·효과음이 있는 막대인간 설명 릴 | `why did pirates wear eye patches?` | 풀 릴(2D 캔버스 엔진) |
| `/map-route` | 스스로 그려지는 경로의 3D 도시 지도 | `home to the gym, 2.8 km` | 퀵 3D |
| `/breakdown` | 부품마다 라벨이 붙는 분해되는 휴대폰 | `my phone, every part labelled` | 퀵 3D |
| `/graph` | 선 하나와 카운트업하는 큰 숫자 하나 | `0 to 100K followers in 9 months` | 퀵 2D(약 10초) |
| `/minimalistic-graphics` | 머리카락 선 계단과 흰 점 하나 | `every step feels small until you look back` | 퀵 2D |

"신규 다섯"(`/ps2`·`/sims`·`/roblox`·`/anthropic`·`/vox`)은 2026-12-14 커밋(`e225238`)에서 들어왔다. 이 다섯은 사람·자동차·방·세계·종이 같은 **부품 키트**를 `SKILL.md`에 나열하고, 문구 변경은 빠르지만 새 이야기는 Claude가 키트를 유지한 채 장면을 새로 쓰므로 몇 라운드를 잡아야 한다. 각 퀵 스킬의 `SKILL.md`는 ① 첫 사용(키트 준비 명령) ② 단계(명세 작성 → 빌드 → 시트 확인 → 전달) ③ `spec` 필드 설명 ④ 취향·금기(Taste/Style)로 구성된다.

### D. 2D 엔진 — `/stick-figure` (캔버스·워드 타이밍·코드 합성 사운드)

릴 하나는 폴더 하나다. `script.json`(한 문장씩 목소리), `captions.json`(선택: 자막 글자 치환 예 `{"twenty five":"25"}`), `web/shots.js`(샷 목록), `web/lib.js`(이징·키프레임 `kf`·도형·텍스트), `web/chars.js`(막대 리그 `drawStick`·모자·얼굴·팔 IK·안대), `web/env.js`(하늘·구름·바다·배·갑판·통·대포·랜턴·아래 갑판), `web/main.js`(휩 블러·비네트·그레인·자막), `audio.py`(음악·효과음 전부 코드 합성, 목소리 초에 배치).

- **샷의 계약.** `SHOTS.push({start, end, tr, draw(ctx, lt, t)})` — `start`·`end`는 목소리 초, `lt`는 샷 안 시간, `tr`은 나가는 전환(`'whip'` 또는 `'cut'`). 샷 하나하나가 `t`만의 함수로 그려야 병렬 렌더가 가능하다.
- **타이밍 참조.** `audio/words_ref.json`은 샷이 시각을 맞춘 기준 목소리다. 목소리를 바꿔도 단어가 같으면 `make.sh`가 샷을 새 테이크에 워프한다. 대본이 바뀌면 `words_ref.json`을 지워 다음 테이크가 기준이 되고 `shots.js`를 다시 맞춘다.
- **`make.sh` 파이프라인.** ① 목소리(`keep`·`kokoro`·`elevenlabs`·파일 경로) → ② 로컬 `silenceremove` −45 dB로 앞뒤 무음을 잘라 훅이 1프레임에 오게 함 → ③ `align.py`로 단어 시각 → ④ `audio.py`가 음악·SFX 믹스 → ⑤ 샷을 `WORKERS`(기본 4) 워커로 `render.js segments` 병렬 렌더 후 `ffmpeg concat` → ⑥ 최종 머스: `alimiter=limit=0.8:attack=2:release=60,loudnorm=I=-14:TP=-1.5:LRA=9`, AAC 192k·48 kHz·`faststart`. `AUDIO_ONLY=1`은 그림 재사용 리믹스.
- **작성 규모.** 대본 약 110–120단어(38–40초), 샷 10–12개(대부분 2–4초, 기계 설명 샷은 길게), 훅은 1프레임부터 동작 중. 얼굴·핵심 소품은 자막 띠(y 약 1250–1420)와 안전 영역(x 100–980, y 220–1500) 밖에 둔다.
- **스타일 규칙.** 자막은 Poppins Bold 흰 글자+어두운 외곽선, 1~2단어 소문자·문장부호 없음(`capText()`가 처리, 숫자·`%`는 유지), 화면에 긴 줄표(em dash) 금지. 밝은 채도·잉크 외곽선(`#221c22`)·접촉 그림자·느린 푸시인+핸드헬드 드리프트·모션 블러 휩 전환. SFX는 목소리 아래(게인 약 0.38), 음악은 조용한 플럭 언더스코어이고 말 시작에 시끄러운 루프를 두지 않는다.

### E. 3D 엔진 — `/zach-d-films` (three.js·헤드리스 WebGL·DOF·블룸)

`engine/`은 그 자체로 완성된 29.5초 쇼트 "Could ancient armour stop a bullet?"(9샷: 총격, 조끼에서 납작해지는 느린 총알, 사슬갑옷에 검, 판금에 철퇴+빨간 리플, 궁수, 화살과 비명, 두 표적을 뚫는 총알)이다. 목소리 없이 배포하므로 사용자가 음성을 넣는다.

| 파일 | 내용 |
| :--- | :--- |
| `src/shots.js` (468줄) | **편집본**: `CAPTIONS`(`[start, text, end?]`), `FADES`(검게 디핑), `DURATION`, 샷마다 함수 하나, `SHOTS` 목록(`{start, end, build}`). `build({makeStage})`는 `{scene, camera, update(t)}`를 돌려주고 `update`는 샷 안 시간을 받아 선택적으로 `{dof, bloom, exposure}`를 반환 |
| `src/human.js` (379줄) | `makeHuman(outfit)` — 포즈 가능한 카툰 사람(`'vest'`·`'chainmail'`·`'plate'`·`'knight'`·`'archer'`), `setPose({관절:[x,y,z]})`(pelvis·spine·chest·neck·head·lSh·lEl·lWr·rSh·rEl·rWr·lHip·lKn·lAn·rHip·rKn·rAn+`drop`), `setMouth(0..1)`, `lerpPose(a,b,t)`, `standArmor(kind)` |
| `src/props.js` (293줄) | `pistol`·`gunArm`·`bullet`(납작해짐 모프)·`sword`·`shield`·`mace`·`arrow`·`bow`·`stand`·`glowSprite`·`sparks`·`streak`·`rippleOverlay`(빨간 힘 리플) |
| `src/anim.js` (74줄) | `kf` 키프레임·이징·`range`·`cam(fov)`·`place(camera,pos,look)`·`shake`·`ikArm`(2본 팔 IK) |
| `src/textures.js`·`materials.js` | 캔버스로 만드는 강철 긁힘·사슬 고리·나무·천·피부와 재질 |
| `src/main.js` (158줄) | 렌더러·하늘·조명·DOF·블룸·그레이드·`window.renderAt(t)` |
| `render.mjs`·`captions.py` | Playwright 헤드리스 Chrome으로 `stills`·`video` 렌더(30 fps), 단어 파일에서 `CAPTIONS`·`DURATION` 출력 |

- **렌더.** WebGL 헤드리스 Chrome에서 프레임당 약 0.2~0.5초(맥), 몇 분이면 쇼트 하나. GPU가 없는 기계는 `GL=swiftshader`(훨씬 느림). 최종 머스는 `ffmpeg`로 목소리를 붙이고 `scale=1080:1920:flags=lanczos`, `-crf 17`, `apad,loudnorm=I=-14:TP=-1.5`로 맞춘다.
- **단계.** ① 대본: "If you…" 훅 → "some people think…" → "But" 반전 → 쌓이는 예시 → 메커니즘 → 훅에 답하는 페이오프, 초당 약 2.5단어(30초에 70–90단어), 사실 확인. ② 엔진 복사+`node_modules` 심링크, `script.json`을 문장 목록으로. ③ 목소리: 사용자 녹음 또는 Kokoro(`am_michael 1.12` 기본, `af_heart`·`am_adam`·`bm_george` 등). ④ `kit/words.py audio/vo.wav script.json` → `vo.words.json` → `captions.py`로 `CAPTIONS`·`DURATION`을 받아 `shots.js`에 붙여 넣기. ⑤ 샷: 2–4초마다(30초에 8–10개, 10초에 3개), 자막 비트에 컷. ⑥ `node render.mjs stills`로 모든 샷을 먼저 본다. ⑦ 전체 렌더 후 머스.
- **카메라·구도 상수.** 9:16·`fov 34`에서 프레임은 폭 약 19°뿐이라 발사체를 화면에 두려면 뒤를 따라가야 한다. 얼굴·핵심 소품은 자막 띠(y 약 950~1030 of 1280)와 가장자리를 피한다. `update(t)`는 **`t`에만 의존**해야 한다(렌더가 샷 중간에서 시작할 수 있음) — 예시 샷 7은 프레임 사이 상태를 유지해 "우회가 필요하니 이 패턴을 복사하지 말라"고 SKILL.md가 스스로 경고한다.

### F. 목소리·단어 타이밍 — `kit/words.py`, `kit/setup.sh --voice`

- **단어 정렬.** `words.py`는 `sherpa_onnx`의 오프라인 변환기로 **Parakeet**(`sherpa-onnx-nemo-parakeet-tdt-0.6b-v2-int8`)를 로드해 목소리를 인식하고, `follow_script(heard, script)`로 들린 단어를 대본에 맞춰 단어별 시각을 낸다. 전부 컴퓨터 안에서 돌고 API 키가 없다.
- **TTS.** 로컬 무료는 **Kokoro**(`kokoro-onnx`, 모델 `kokoro-v1.0.onnx`·`voices-v1.0.bin`); 유료 대안은 **ElevenLabs**(`ELEVENLABS_API_KEY`가 있을 때만 `tts_elevenlabs.py`). 기본 목소리는 `am_michael`, 속도 1.12다.
- **설치(`--voice`).** `kit/.venv`를 Python 3.10~3.13으로 만들고 `numpy scipy soundfile kokoro-onnx sherpa-onnx`를 설치한 뒤 GitHub Releases에서 모델 묶음(약 1 GB)을 받는다. macOS의 시스템 `python3`가 3.9라 `brew install python@3.12` 또는 `uv python install 3.12`를 안내한다.

### G. 설치·설정의 세부

- **`install.sh`.** `CLAUDE_SKILLS_DIR`(기본 `~/.claude/skills`)에 `skills/*/`를 `ln -sfn`으로 심링크한다. 대상에 이미 심링크 아닌 실폴더가 있으면 "skip: already exists and is not a link"로 건너뛴다. 그 뒤 `bash kit/setup.sh "$@"`를 실행한다.
- **`kit/setup.sh`.** ① `ffmpeg`·`npm`·`python3 3.9+` 확인(첫 `ffmpeg -version`은 macOS 스캔이 길어 미리 한 번 깨워 둔다) ② IPv6가 느리게 끊기면 작은 파일로 탐지해 모든 다운로드를 IPv4로 전환(`ANIM_IPV4=1`로 강제; pip에는 `sitecustomize.py`로 AF_INET만 묻게 함) ③ `npm install`(three·Playwright·폰트) ④ Playwright Chromium은 설치기 자체가 새 Node에서 압축 해제에 멈추는 일이 있어 `playwright install --dry-run`이 알려 주는 URL을 직접 받아 풀고 `INSTALLATION_COMPLETE` 표식을 쓴 뒤 설치기에 넘김 ⑤ GSAP 3.12.5를 cdnjs에서 `kit/vendor/gsap.min.js`로 받음 ⑥ `npx --yes hyperframes@0.8.34 --version`으로 예열 ⑦ `--voice`면 위의 음성 환경 구축.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2027-01-02 13:30~14:00 KST, GitHub API + 클론 + 이슈 API)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 5,069 / 781 / 39 | 생성 / 최근 push | 2026-11-01 02:53 UTC / 2026-12-14 01:59 UTC |
| Open issues | 18 (#26~#32 등) | 커밋 / 기여 계정 | 17 / 6(저자 본인 계정 2개 합 13) |
| GitHub Release / 태그 | 0 / 0 | 브랜치 | 1(`main`) |
| 저장소 크기 | 11,547 KB | 파일 | 109 |
| 스킬 폴더 / 고유 스타일 | 16 / 15 | 퀵 템플릿 | 13장 5,426줄 |
| SKILL.md | 16개 1,191줄 | 엔진 | stick-figure(캔버스)·zach-d-films(three.js, 9파일 1,675줄) |
| 플러그인 버전 | 1.2.0 | GitHub 언어 | HTML 565.4 KB·JS 160.8 KB·Python 50.0 KB·Shell 10.4 KB·PowerShell 3.75 KB |
| 라이선스 | MIT(폰트 OFL 1.1) | CI·테스트 | 없음 |

- **최근 커밋**: 2026-12-14 01:58 UTC `e225238` "Five new styles: ps2, sims, roblox, anthropic, vox; one looping preview of every style …"가 마지막 push다. 그 전에는 12-06 `53f914f`(README에 커뮤니티 애드온 castfig 링크), `92ed86b`(LICENSE를 GitHub이 MIT로 인식하도록 평문 MIT로 교체), `b29c051`(PR #6: Node 26·IPv6·Python 처리 수정), `e73adb5`(zach-d-films 렌더를 `ANIM_BROWSER` 우선·번들 Chromium 폴백) 등이 있다.
- **열린 이슈 18개**: #32 "hi", #31 "Feat/jon gembus ai director", #30 "Main", #29 "Rename README.mde to README.md", #27 "Juski Jamil", #26 "Buatkansayaide"처럼 스팸·제목 없는 요청이 다수이고, #28 "Files are showing harmful and not installing."(2026-12-27)처럼 설치 문제 보고도 있다.

### B. README 주장과 코드·실측의 대조

| README·문구 | 실측(코드·상수·이슈) | 판정 |
| :--- | :--- | :--- |
| "Sixteen Claude Code skills" | `skills/` 폴더 16개. 다만 `zach-3d-films/SKILL.md`(16줄)는 "This is `/zach-d-films` under another name"이라 고유 스타일은 15종이고 README 표도 15행 | 일치(폴더 16·고유 15) |
| "You get an mp4 (1080x1920, 30 fps, no sound) and a contact sheet with Instagram's safe area marked. The 2D ones render in about 10 seconds, the 3D ones in about 1.5 to 2.5 minutes" | `kit/anim.py` `W, H, FPS = 1080, 1920, 30`, `sheet()`가 ffmpeg로 시트 생성, `SAFE_TOP, SAFE_BOTTOM, SAFE_SIDE = 220, 1500, 100`. 시간은 README 추정이며 `/graph` SKILL은 "about 10 seconds", `/ps2`는 "about 2 minutes (WebGL in headless Chrome)"라고 적는다 | 일치(시간은 추정) |
| "The new five come with a kit of parts … Changing the words is quick. For your own story, Claude keeps the kit and writes a new scene, so plan on a few rounds." | `/ps2` SKILL "Make another scene": `template.html`의 `END OF THE STYLE KIT` 위는 유지, `SCENE` 아래를 교체, `"template": "my-scene.html"`. 다른 신규 스킬도 같은 구조 | 일치 |
| "`/stick-figure` and `/zach-3d-films` are full explainer reels with a script, a voiceover and timed captions. Plan on a working session, not one command." | 두 엔진과 `SKILL.md` 8~9단계, `make.sh`·`render.mjs`·`words.py`·`captions.py` 존재 | 일치 |
| "You need macOS or Linux with ffmpeg, Node.js 18+ and Python 3.9+" | `setup.sh`가 `ffmpeg`·`npm`·`python3>=3.9`를 검사한다. Node 18 하한은 코드가 아니라 README 문구다 | 부분 일치(버전 하한은 문서) |
| "Run ./install.sh --voice once (about 1 GB). It needs Python 3.10 to 3.13; macOS's own python3 is 3.9" | `setup.sh` `voice_ok()`가 `(3,10) <= version <= (3,13)`을 검사, 모델은 kokoro 2파일+Parakeet tar.bz2 약 1 GB | 일치 |
| "Windows: /zach-d-films has its own PowerShell setup … older quick skills have been run from Git Bash. The rest is only tested on macOS and Linux." | `kit/setup.ps1` 66줄, `zach-d-films/SKILL.md`의 PowerShell 절차 존재. 다른 스킬에 Windows 절차 없음 | 일치(자체 한정) |
| "As a plugin: … The names get a prefix (/animation-skills:graph). The git clone above is the route tested end to end." | `.claude-plugin/marketplace.json`·`plugin.json` 존재. 플러그인 설명은 16개 스킬을 나열 | 일치(자체 한정) |
| "HyperFrames … renders the quick skills. three.js draws the 3D, GSAP drives the 2D animation and Playwright runs the engines' headless Chrome. They are installed at setup, not included here." | `kit/anim.py` `HYPERFRAMES = 'hyperframes@0.8.34'`(npx), `kit/package.json` `three 0.169.0`·`playwright 1.49.1`, `setup.sh`가 GSAP 3.12.5를 cdnjs에서 받음 | 일치 |
| "The fonts are Inter, Inter Tight, Poppins, JetBrains Mono, Montserrat, Pixelify Sans, Newsreader, Archivo Black and Lora" | `kit/fonts`에 woff2 13개(9패밀리)+OFL 8개, `stick-figure/engine/template/web/fonts`에 Lora·Poppins ttf+OFL 2개 | 일치 |
| "MIT licensed" | `LICENSE` 평문 MIT(12-06 커밋 `92ed86b`). `plugin.json` license MIT | 일치 |
| "The skills are named after the looks they make. They aren't affiliated with or endorsed by Sony, Electronic Arts, Roblox Corporation, Anthropic, Vox Media, Mojang, Kurzgesagt, Dan Koe or Zack D. Films" | README 면책. 이름·상표 사용은 라이선스 면책이 아니라 홍보·상업 사용 시 별도 위험 | 면책은 있음(위험은 잔존) |

### C. 정량 결과(저장소가 직접 말하는 수치)

| 무엇 | 수치 | 어디서 |
| :--- | :--- | :--- |
| 캔버스·프레임레이트 | 1080×1920, 30 fps, 무음 | `kit/anim.py` |
| 인스타그램 안전 영역 | 상단 220·하단 1500·좌우 100(880×1280) | `kit/anim.py` |
| 콘택트 시트 | 270×480 타일 6장(기본), 빨간 상자 `x=25·y=55·w=220·h=320`·두께 2 | `sheet()`의 $k=0.25$ |
| HyperFrames 고정 버전 | `hyperframes@0.8.34`(npx) | `kit/anim.py` |
| 의존 패키지 | three 0.169.0·Playwright 1.49.1·@fontsource/montserrat 5.1.0·GSAP 3.12.5 | `kit/package.json`, `setup.sh` |
| 렌더 시간 | 2D 약 10초, 3D 1.5–2.5분(ps2 약 2분, zach 0.2–0.5초/프레임) | README·SKILL |
| 퀵 템플릿 | 13장 5,426줄(최대 anthropic 911·roblox 702·ps2 639) | 클론 `wc -l` |
| 2D 엔진 예시 | 37초 "해적 안대" 릴, 대본 110–120단어(38–40초), 샷 10–12개 | `stick-figure/SKILL.md` |
| 3D 엔진 예시 | 29.5초·9샷 "고대 갑옷", 30초에 70~90단어(2.5단어/초), `fov 34`에서 폭 약 19° | `zach-d-films/SKILL.md` |
| 음성 모델 | Kokoro v1.0 ONNX·Parakeet TDT 0.6b v2 int8, 약 1 GB, Python 3.10~3.13 | `setup.sh` |
| 라우드니스 | 목표 −14 LUFS, TP −1.5(스틱 `LRA=9`·리미터 0.8) | `make.sh`·SKILL |
| 첫 공개 후 성장 | 2026-11-01 생성 → 12-14, 17커밋에 ⭐5,069·포크 781(포크/스타 15.4%) | GitHub API |

**자동 품질 평가는 없다.** "렌더가 빠르다·프레임이 몇 초에 나온다"는 시간 수치뿐이고, 스타일 충실도·자막 안전 영역 준수·소품 가시성 같은 품질은 각 `SKILL.md`의 "Check the sheet"(예: `/ps2`는 "그녀가 앞유리 너머로 보이는가, 두 경찰차가 충돌 안에 있는가, 제목이 빨간 프레임 안에 있는가"; `/graph`는 "숫자가 한 줄에 들어가는가, 마지막 프레임이 최종값을 보여 주는가")를 **사람이 콘택트 시트로 눈으로** 확인한다.

### D. 비교 — 세로 영상 제작 지형에서의 위치

| 접근 | 소재·촬영 | 렌더 위치 | 스타일 범위 | 렌더 비용(시간) | 음성·자막 | 코드/라이선스 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 일반 AI 영상 생성 서비스 | 카메라 영상·프롬프트 | 클라우드 GPU | 범용(스타일 제어 약함) | 분~십분, 과금 | 별도 | 독점·계정 |
| 촬영+편집 앱(CapCut 등) | 촬영 필수 | 기기 | 자유 | 편집 시간 | 앱 기능 | 일부 과금·워터마크 |
| HyperFrames(heygen-com, ⭐95.5k+로 아카이빙, v0.10.12) | HTML/CSS 클립 | 결정론적 HTML→영상 파이프라인 | 하위 렌더 엔진 | 빠름 | 없음(엔진) | Apache-2.0 엔진 |
| OpenMotion(nexu-io, Hyperframes 0.9.7 고정) | 레퍼런스 영상 복각 | 로컬 Chromium+FFmpeg | 에이전틱 모션 스튜디오 | 분 | 선택 | Apache-2.0 |
| Remotion류 코드 영상 | 코드 | 로컬 Node | 개발자 프레임워크 | 수 분 | 별도 | 상업 조건 있음 |
| **Claude Animation Skills** | **불필요** | **로컬 컴퓨터**(HyperFrames·Playwright WebGL) | **15가지 고정 스타일+부품 키트** | **10초~2.5분** | **로컬 Kokoro+Parakeet(무료)** | **MIT, 스킬 16개** |

차별점은 ① 소재·계정·클라우드 없이 **한 줄 스킬 호출**로 세로 릴이 나오는 점, ② 스타일별로 취향 규칙과 부품 키트를 스킬 문서에 박아 둔 점, ③ 목소리·단어 정렬을 **로컬 무료 모델**로 해결해 API 키 없이 풀 릴까지 가는 점, ④ 1080×1920·30 fps·안전 영역이라는 릴 포맷을 상수로 고정한 점이다. 반대로 새 이야기는 몇 라운드의 대화가 필요하고, 스타일은 15종에 갇혀 있으며, 품질 검사는 사람의 눈뿐이다.

### E. 정량적으로 측정되는 것과 아닌 것

- **측정(코드·문서)**: 프레임 상수·안전 영역, 렌더 시간 추정, 파일·줄 규모, 예시 대본 단어 수와 길이, 슬러그·장면 수, 모델 크기(약 1 GB), 라우드니스 목표, 첫 공개 후 스타·포크.
- **측정되지 않음(저장소에 없음)**: 스타일 충실도·자막 오탈자율·안전 영역 위반율 같은 자동 품질 지표, 여러 기계에서의 렌더 시간 분포(GPU 유무), 비영어 대본의 단어 정렬 정확도, 테스트·CI, 여러 사람의 사용성 연구. 렌더 시간 수치는 README·SKILL의 어림값이다.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 라이선스·비용·배포

- **MIT지만 전부 무료는 아니다.** 저장소 코드는 MIT, 폰트는 OFL 1.1이다. GSAP 3.12.5는 저장소에 없고 설정 때 cdnjs에서 당겨지므로 GSAP 라이선스 조건을, HyperFrames·Playwright·three.js는 npm에서 당겨지므로 각 라이선스를 사용 전에 확인해야 한다.
- **상표·브랜드 위험.** 스킬 이름은 Sony의 PlayStation 2, Electronic Arts의 The Sims, Roblox, Anthropic, Vox Media, Mojang의 Minecraft, Kurzgesagt, Dan Koe, Zack D. Films의 "look"을 딴 것이다. README는 제휴·보증이 없고 게임 파일·로고·영상을 포함하지 않는다고 면책하지만, 상업 게시·브랜드 캠페인에서 이름과 외형을 그대로 쓰는 것은 별도의 법적 검토 대상이다.
- **API 비용.** 퀵 스킬과 로컬 음성(Kokoro·Parakeet)은 API 비용이 없다. ElevenLabs는 `ELEVENLABS_API_KEY`를 둘 때만 쓰이며 과금된다. Claude Code 자체의 사용량은 별개다.

### B. 플랫폼·빌드·하드웨어

- **macOS·Linux만 시험.** README는 "The rest is only tested on macOS and Linux"라고 적고, Windows는 `/zach-d-films`의 PowerShell 설정(`kit/setup.ps1`)과 "older quick skills have been run from Git Bash"만 인정한다. Windows 네이티브에서 `install.sh`·심링크·`python3` 스텁 문제는 사용자 몫이다.
- **설정이 무겁고 네트워크에 민감하다.** `kit/setup.sh`는 ffmpeg·Node·Python 검사 뒤 npm 설치, Playwright Chromium 직접 다운로드·압축 해제(설치기 행 방지), GSAP 다운로드, `npx --yes hyperframes@0.8.34` 예열, `--voice`면 약 1 GB 모델을 GitHub Releases에서 받는다. IPv6가 끊기는 망을 위한 IPv4 폴백과 pip용 `sitecustomize.py`까지 들어 있다. 오프라인 설치는 지원하지 않는다.
- **다운로드 무결성.** `setup.sh`의 `fetch()`는 여러 URL을 차례로 시도해 받을 뿐 체크섬·서명 검증이 없다. npm·cdnjs·GitHub Releases·Playwright CDN에 의존한다.
- **GPU 없는 기계.** 3D 엔진은 헤드리스 Chrome WebGL로 렌더하고 GPU가 없으면 `GL=swiftshader`(훨씬 느림)로 떨어진다. ps2 SKILL은 "about 2 minutes (WebGL in headless Chrome)"라고 적지만 기계에 따라 다르다.
- **HyperFrames 버전 고정과 생태계 격차.** `kit/anim.py`가 `hyperframes@0.8.34`를 고정한다. 같은 생태계의 다른 프로젝트(HyperFrames 자체 0.10.12, OpenMotion 0.9.7)에 비해 낡은 버전이라, npx가 실패하거나 출력 옵션이 바뀌면 퀵 스킬 전부가 함께 멈춘다.

### C. 기능·품질의 실패 모드

- **새 이야기는 한 번에 안 나온다.** README가 "For your own story, Claude keeps the kit and writes a new scene, so plan on a few rounds"라고 밝힌다. 문구 변경은 빠르지만 새 장면은 여러 라운드가 든다. 풀 릴(`/stick-figure`·`/zach-d-films`)은 "a working session, not one command"다.
- **사람의 시트 검사가 유일한 품질 관문.** "Check the sheet" 단계는 안전 영역·소품 가시성·숫자 한 줄·제목 위치를 눈으로 보라고 한다. 자동 검사·테스트·CI가 없어 회귀(예: 글자 넘침, 얼굴이 자막 띠에 겹침)를 막는 장치가 없다.
- **장면 코드의 상태 의존.** `/zach-d-films` SKILL은 `update(t)`가 `t`에만 의존해야 한다고 요구하면서, 예시 샷 7은 프레임 사이 상태를 유지해 "우회가 필요하니 이 패턴을 복사하지 말라"고 스스로 경고한다. 예시를 그대로 복사하면 병렬·중간 시작 렌더에서 그림이 어긋날 수 있다.
- **대본·사실 검증은 사람 몫.** `/stick-figure`는 "Check every claim with sources. Hedge theories", `/zach-d-films`는 "Check the facts", `/graph`는 "Never invent data; if they only give a start and an end, ask for the points in between or say the curve is illustrative"라고 요구한다. 모델이 그 규칙을 어기면 사실 오류가 릴에 그대로 나간다.
- **자막 규칙 위반 가능.** 스틱 엔진은 자막을 1~2단어 소문자 무문장부호·긴 줄표 금지로 제한하지만(`capText()`), 사용자가 대본을 그대로 넘기면 화면에 긴 문장이 들어갈 수 있어 시트 확인이 필요하다.
- **언어 범위.** 예시 대본·음성·자막은 모두 영어이고, 저장소는 지원 언어를 명시하지 않는다. 단어 정렬(`kit/words.py`)은 Parakeet 모델의 인식 결과를 대본에 맞추는 방식이라 비영어 대본의 정확도는 문서화돼 있지 않다.
- **오디오 품질·시간.** `make.sh`는 목소리 앞뒤를 −45 dB로 자르고 음악·SFX를 코드로 합성한다. 기본 Kokoro 목소리는 `am_michael` 등 영문 보이스이고, ElevenLabs를 쓰려면 유료 키가 필요하다. `words_ref.json`을 지우지 않고 대본을 바꾸면 샷 타이밍이 어긋난다.
- **공개 이슈의 품질.** 18개 열린 이슈에 스팸·의미 없는 제목이 섞여 있고 "Files are showing harmful and not installing." 같은 설치 보고가 있다. 이슈만으로는 실제 결함의 범위를 알 수 없다.

### D. 에이전트·보안 경계의 위험

- **설치가 곧 코드 실행.** `install.sh`는 `~/.claude/skills/`에 심링크를 만들고 `npx --yes hyperframes@0.8.34`를 내려 실행하며, `setup.sh`는 CDN과 GitHub Releases에서 바이너리·모델·GSAP를 받아 실행한다. 무결성 검증이 없으므로 신뢰하는 네트워크·버전 핀을 확인해야 한다.
- **네트워크 의존성의 공급망.** Playwright Chromium, HyperFrames npm, cdnjs의 GSAP, GitHub Releases의 Kokoro·Parakeet. 각 원본이 바뀌면 빌드가 바뀐다(GSAP URL은 3.12.5로 고정, HyperFrames는 0.8.34로 고정, three·Playwright는 `kit/package.json` 버전 고정).
- **스킬 프롬프트가 파일·명령을 실행한다.** `SKILL.md`는 Claude에게 `python3 build.py`·`node render.mjs`·`bash make.sh`를 실행하고 `$HOME/.claude`에 심링크를 만들라고 지시한다. 스킬 파일을 수정·복제한 제3자 변형을 설치하면 같은 권한을 넘긴다.
- **사용자 자료의 외부 전송.** 로컬 경로(TTS·정렬·렌더)는 자료가 기계를 떠나지 않는다. 단 사용자가 ElevenLabs를 택하면 대본·음성이 외부로 가고, Claude Code가 대화에 넣은 입력(스크린샷 등)은 Claude Code 쪽 정책을 따른다.
- **커뮤니티 애드온.** README가 소개하는 [castfig](https://github.com/BarakBurger/castfig)는 `/stick-figure`의 `chars.js` 뒤에 로드되는 제3자 코드다. 설치 전에 코드를 검토해야 한다.
- **품질·안전 기준 없음.** 생성 결과물의 부적절한 내용·오정보·상표 침해를 막는 안전 장치가 저장소에 없다. 공개 게시 전에 사람이 최종 검수해야 한다.

### E. 유지보수·문서 드리프트·생태계

- **갱신이 멈춰 있다.** 마지막 push가 2026-12-14 01:59 UTC로, 2027-01-02 기준 약 2.5주 새 커밋이 없다. 열린 이슈 18개(스팸 다수)가 쌓여 있다.
- **1인 프로젝트.** 커밋 17개 중 저자 본인의 두 계정이 13개, 나머지 4명이 1개씩(PR #6 등). GitHub Release·태그·CHANGELOG가 없어 버전은 `plugin.json`의 1.2.0뿐이다.
- **두 세대 코드.** 초기 "older quick skills"(단순 템플릿·build.py)와 12-14에 들어온 "신규 다섯"(부품 키트·장면 교체 지침)이 문서 표현에서도 나뉜다. 신규 스킬의 `SKILL.md`는 122–150줄로, 초기 스킬(47–60줄)보다 길다.
- **생태계 의존과 버전 격차.** HyperFrames 0.8.34 고정, 셰어드 kit 1개에 16개 스킬이 의존한다. kit의 인터페이스가 바뀌면 모든 빌드가 깨질 수 있다. `.claude-plugin` 규격과 Playwright·Node 버전 변동(PR #6이 Node 26 관련 수리)에도 취약하다.
- **포크·스타 비율.** ⭐5,069·포크 781(15.4%)은 저장소를 복제해 쓰는 사람이 많다는 뜻이고, 개인 설정으로 고쳐 쓰는 포크가 다수일 수 있다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경 요약

| 항목 | 요구 사항 |
| :--- | :--- |
| 운영체제 | macOS·Linux(시험됨). Windows는 `/zach-d-films` PowerShell(`kit/setup.ps1`)·구 스킬 Git Bash만 안내 |
| 기본 프로그램 | `ffmpeg`, Node.js 18+, Python 3.9+, `npx` |
| 음성(`--voice`) | Python 3.10~3.13(`brew install python@3.12` 또는 `uv python install 3.12`), 약 1 GB 모델(Kokoro·Parakeet), 선택 ElevenLabs 키 |
| 설정이 설치하는 것 | `kit/node_modules`: three 0.169.0·Playwright 1.49.1·@fontsource/montserrat 5.1.0, Playwright Chromium, `kit/vendor/gsap.min.js`(3.12.5), `npx hyperframes@0.8.34`, `kit/.venv`(목소리) |
| 스킬 위치 | `~/.claude/skills/<name>`(심링크), `CLAUDE_SKILLS_DIR`로 변경 가능 |
| 산출물 | `<name>.mp4`(1080×1920·30 fps·퀵은 무음), `<name>.sheet.jpg`(안전 영역 빨간 상자) |

### B. 설치

```bash
brew install ffmpeg node                               # ffmpeg·node가 없으면
git clone https://github.com/artemnovitckii/claude-animation-skills.git ~/claude-animation-skills
cd ~/claude-animation-skills && ./install.sh           # 심링크 + kit/setup.sh
./install.sh --voice                                   # 목소리·단어 정렬 모델 약 1 GB(1회)
git pull && ./install.sh                               # 업데이트

# 플러그인 경로(이름에 /animation-skills: 접두사가 붙음, git clone 경로만 종단 시험됨)
# /plugin marketplace add artemnovitckii/claude-animation-skills
# /plugin install animation-skills@claude-animation-skills
```

환경 변수: `ANIM_IPV4=1`(IPv4 강제), `CLAUDE_SKILLS_DIR`(설치 위치), `CHROME`(경로가 붙지 않아 Chromium이 자동으로 못 찾을 때), `GL=swiftshader`(GPU 없는 기계), `WORKERS=8`(스틱 병렬 렌더), `AUDIO_ONLY=1`(스틱 리믹스), `ELEVENLABS_API_KEY`(선택), `ANIM_BROWSER`(zach 렌더 브라우저).

### C. 퀵 스킬 한 번 돌려 보기(`/graph`)

`reel.graph.json`:

```json
{
  "label": "Followers",
  "values": [1.2, 2.1, 3.4, 5, 9, 24, 51, 78, 100],
  "labels": ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep"],
  "final": 100000,
  "prefix": "", "suffix": "", "decimals": 0,
  "dark": false
}
```

```bash
python3 skills/graph/build.py reel.graph.json            # 약 10초 → reel.graph.mp4 + reel.graph.sheet.jpg
python3 skills/graph/build.py reel.graph.json --snap 3.5 # 전체 렌더 전 PNG 미리보기
python3 kit/anim.py sheet reel.graph.mp4 reel.sheet.jpg 6   # 시트만 다시(기본 6장, 빨간 안전 상자)
python3 kit/anim.py still reel.graph.mp4 2.0 still.jpg      # 특정 시각 프레임
```

Claude Code 안에서는 `Type /graph 0 to 100K followers in 9 months`처럼 스킬 이름과 아이디어를 함께 쓴다. 스킬은 ① 숫자를 사용자에게서 받기 ② `spec.json` 쓰기 ③ `build.py` 실행 ④ 시트 확인(숫자가 한 줄, 마지막 프레임이 최종값) ⑤ mp4 경로 전달 순이다.

### D. 풀 설명 릴 — `/stick-figure`

```bash
KIT=$PWD/kit; ENGINE=$PWD/skills/stick-figure/engine; PY="$KIT/.venv/bin/python"
cp -r "$ENGINE/template" ~/reels/pirate && cd ~/reels/pirate
rm -f audio/vo.wav audio/words_ref.json        # 새 릴이면 템플릿의 목소리 기준 제거
$EDITOR script.json captions.json                # 한 문장씩 대본(110~120단어=38~40초), 자막 치환
"$PY" "$ENGINE/tools/tts_kokoro.py" [voice] [speed]   # 기본 am_michael 1.12 → audio/vo_kokoro.wav
cp audio/vo_kokoro.wav audio/vo.wav              # 또는 사용자 녹음: ffmpeg -i take -ac 1 -ar 44100 audio/vo.wav
"$PY" "$ENGINE/tools/align.py" audio/vo.wav       # → audio/words_new.json
# web/shots.js의 SHOTS.push({start, end, tr, draw(ctx, lt, t)})를 단어 시각에 맞춰 다시 씀
node "$ENGINE/tools/render.js" stills 1.5,4.2,9.0                 # stills/ 먼저 확인
$EDITOR audio.py                                                  # 효과음·음악 큐를 단어 시각에 배치
WORKERS=8 bash "$ENGINE/make.sh" ~/reels/pirate                   # → ~/reels/pirate/pirate.mp4
AUDIO_ONLY=1 bash "$ENGINE/make.sh" ~/reels/pirate                # 그림 재사용, 소리만 리믹스
```

### E. 풀 설명 릴 — `/zach-d-films`

```bash
KIT=$PWD/kit; ENGINE=$PWD/skills/zach-d-films/engine
cp -R "$ENGINE" ~/reels/armour && ln -s "$KIT/node_modules" ~/reels/armour/node_modules
cd ~/reels/armour
$EDITOR script.json                                    # 문장 목록(30초면 70~90단어)
$KIT/.venv/bin/python ../stick-figure/engine/tools/tts_kokoro.py   # 또는 사용자 녹음 → audio/vo.wav
$KIT/.venv/bin/python "$KIT/words.py" audio/vo.wav script.json     # → audio/vo.words.json
python3 captions.py audio/vo.words.json                # CAPTIONS·DURATION 출력 → src/shots.js에 반영
node render.mjs stills 1.5,6.8,14 stills               # 모든 샷 확인
node render.mjs video silent.mp4 30                    # 프레임당 0.2~0.5초(맥)
ffmpeg -i silent.mp4 -i audio/vo.wav -map 0:v -map 1:a -vf scale=1080:1920:flags=lanczos \
  -c:v libx264 -crf 17 -pix_fmt yuv420p -af "apad,loudnorm=I=-14:TP=-1.5" \
  -c:a aac -b:a 192k -shortest armour.mp4
```

미리보기는 프로젝트에서 `python3 -m http.server 8000`을 띄워 `index.html`(클릭 재생, `audio.m4a` 필요) 또는 `index.html?t=14.5`(한 프레임)로 본다. Windows는 PowerShell에서 `kit\setup.ps1`·`kit\setup.ps1 -Voice` 후 `node_modules`를 정션(`New-Item -ItemType Junction`)으로 연결한다.

### F. 연구·실무 활용 포인트

- **"스타일을 스킬 문서+템플릿 키트로 고정한다"는 패턴.** 프롬프트 한 줄에 스타일의 재현성을 맡기지 않고, `SKILL.md`의 취향·금기 규칙과 `template.html`의 부품 키트로 고정한 뒤 `spec.json`만 바꾸게 하는 구조는 다른 생성 미디어 스킬(카드뉴스·썸네일·인포그래픽)에도 이식할 수 있다.
- **안전 영역을 상수와 시트로.** 1080×1920·30 fps·안전 영역 `[100,220]–[980,1500]`을 코드 상수로 두고 콘택트 시트에 빨간 상자로 찍어 사람이 확인하게 하는 방식은 세로 영상 제작 파이프라인의 최소 규율이다.
- **로컬 음성·단어 타이밍.** Kokoro(무료 TTS)와 Parakeet(sherpa-onnx)로 목소리와 단어 시각을 API 키 없이 얻고, 단어 시각을 샷·자막·효과음 큐의 기준으로 삼는 설계는 릴 자동화의 핵심 부품이다. `words_ref.json`으로 목소리 교체 시 샷을 워프하는 아이디어도 재사용할 만하다.
- **결과물의 한계를 먼저 보여 준다.** 각 `SKILL.md`가 "Check the sheet"와 예시 확인 항목을 제시하고 README가 "a few rounds"·"a working session"을 솔직히 말한다. 자동 품질 평가가 없으므로 실제 도입 시에는 해상도·자막 안전 영역·사실 검증을 사람 검수 단계로 남겨야 한다.
- **적용 전 점검.** ① 상표·브랜드(PS2·Sims·Roblox·Anthropic·Vox·Minecraft·Kurzgesagt 등)와 외부 패키지(GSAP·HyperFrames 등) 라이선스, ② `setup.sh` 다운로드에 체크섬 검증이 없다는 점, ③ 마지막 push가 12-14로 멈춘 유지보수 상태와 스팸 이슈, ④ Windows·GPU 없는 기계의 제약, ⑤ `update(t)` 상태 의존 예시 샷 7 같은 코드 함정, ⑥ 비영어 대본·자막의 검증 부재, ⑦ `hyperframes@0.8.34` 고정과 생태계 버전 격차.
