# 🎬 Explainer Video: 바이럴 유튜브 100여 채널의 3D·모션 스타일을 순수 코드로 재현해 1080p MP4를 렌더하는 에이전트 스킬 — 132개 결정론 템플릿·8개 컬렉션·Readcheck QA·−14 LUFS 믹싱

- **Repository**: [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video) · 홈페이지 [doorlessai.github.io/explainer-video](https://doorlessai.github.io/explainer-video/)
- **Stars**: ⭐ 5,855 (forks 929, watchers 30, open issues 2, created 2026-12-06 11:32 UTC, last push 2026-12-24 02:51 UTC, 기본 브랜치 `main`, 누적 커밋 **50개**, GitHub 기여자 3명(`kaomei` 46·`AveryRunsAI` 2·`HEOJUNFO` 1), 릴리스 0·태그 0, GitHub 언어 **HTML**(9.95 MB)·JavaScript(466 KB)·Python(26.6 KB)·Swift(1.7 KB)·Shell(371 B), **MIT**(`LICENSE`, 1,101 B), 저장소 크기 299,385 KB; 트리 API 집계로 1,666개 항목·파일 **1,234개**·약 **227 MB**(`docs/` 216.15 MB, `styles/` 10.59 MB, `core/` 0.52 MB, `skills/` 0.10 MB, 루트·매니페스트 나머지), `package.json`·`plugin.json` 버전 **4.0.0**, 2026-12-24 12:xx KST `gh api`·`raw.githubusercontent.com` 실측. 최근 커밋: 12-24 `2bb84a4`(클론 대상과 패키지 이름 분리), 12-20 `54a75ec`(132예제 썸네일 갤러리 통합), 12-18 `47369c4`(ExplainerStage BGM·나레이션 옵션 유지).
- **Category**: `Skills` / Video Generation and Motion-Graphics Skill (Deterministic Code-Rendered Explainer Video Studio)
- **Project**: doorlessai(저자 Crazy Mei / `@kaomei`, X `@AveryRunsAI`)의 오픈소스 에이전트 스킬·엔진. `skills/explainer-video/SKILL.md`(14,283 B, 참조 6편, 스크립트 4개) 하나와 엔진 `core/`(런타임·렌더러·오디오·MCP 서버·CLI), 스타일 카탈로그 `styles/`(**132개 템플릿, 8개 컬렉션**, 각 `STYLE.md`·`style.json`·`demo/index.html`), 정적 갤러리 `docs/`(60fps 라이브 미리보기·썸네일 132종·데모 미러 132개·24초 트레일러 MP4·9개 언어), 매니페스트(`.claude-plugin/`, `.cursor-plugin/`, 루트 `plugin.json`, `mcp_config.json`)로 구성된다. 클레임은 "AI 영상 모델의 텍스트·수치 환각 없이, 100여 유튜브 채널 스타일 + SaaS 3D 런치·CLI 데모·Shorts용 32종을 순수 Three.js·WebGL·Canvas 코드로 그려 1080p MP4를 로컬에서 렌더, 이미지·영상 API 비용 $0".
- **License / Runtime**: **MIT**. Node.js + `playwright-core` ^1.50.0(헤드리스 Chromium) + `three` ^0.170.0. Python 3 + `numpy`·`scipy`·`Pillow` + 선택적 `edge-tts`. **FFmpeg** 필수(ffprobe·libx264·AAC·loudnorm). 선택적 유료 TTS 파트너로 OpenSpeaker(`core/audio/openspeaker-tts.mjs`, `--allow-network`, 유료 크레딧)가 번들돼 있고, 미지원 스타일용 외부 AI 영상 서비스(Renoise AI)를 소개하는 문구가 SKILL.md에 들어 있다. 현재 스타일 파일의 폰트는 시스템 폰트(Georgia·Times New Roman·Helvetica Neue·Arial 등)이며 저장소에 폰트 바이너리(`.ttf`·`.woff`)는 없다.
- **Key Themes**: 순수 함수 `render(t)`/`window.seekTo(t)` 시간 계약, 헤드리스 Chromium `seekTo(i/fps)` 프레임 캡처 → FFmpeg H.264(CRF 18, yuv420p, faststart) + AAC 192k, 16:9(1920×1080)·9:16(1080×1920) 이중 비율과 안전 영역, 해석적 감쇠 조화 진동자 스프링, Mulberry32 시드 PRNG·2D 밸류 노이즈, `drawText`/`drawChip` 자동 경계 등록, Readcheck QA 게이트(가장자리 14px·텍스트 겹침 32% 초과·밝기 표준편차 4.5 미만·프레임 차 1.2 미만), 절차적 Foley 14종·BGM 6종(48 kHz 스테레오 NumPy/SciPy), `edge-tts` 단어 경계 자막(SRT·JSON)과 macOS `say`/무음 폴백, 사이드체인 더킹 −9 dB, EBU R128 `loudnorm` −14 LUFS·−1.5 dBTP·LRA 11, MCP 도구 3개(`open_explainer_studio`·`list_explainer_styles`·`get_style_spec`)와 Antigravity 스튜디오 사이드 패널, `npx skills add` 설치, 8개 테스트 스위트, SKILL.md에 박힌 제휴 링크(OpenSpeaker 추천 코드·Renoise UTM)

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

AI 영상 생성 모델은 장면을 그럴듯하게 만들지만 설명 영상에서 가장 중요한 **정확한 글자·수치·차트**를 자주 망가뜨린다. 반대로 코드(Remotion·Manim)로 그리면 정확하지만 장면·카메라·전환을 매번 손으로 짜야 한다. Explainer Video가 푸는 문제는 "설명 영상의 미적 스타일 라이브러리"와 "텍스트·수치가 틀리지 않는 결정론적 렌더"를 **에이전트가 한 번의 프롬프트로 쓸 수 있게** 묶는 것이다. README가 직접 꼽는 병목은 일곱이다.

1. **텍스트·수치 정확도와 재렌더 비용**. AI 영상 모델은 글자가 뭉개지고 숫자·차트를 환각하며, 한 단어를 고치려면 다시 굴려야 한다(README 표: 영상당 5–30달러, 재시도 도박). 설명 영상은 제목·수치·자막이 곧 내용이므로, 코드로 그려 같은 입력이면 같은 프레임이 나와야 한다.
2. **스타일 선택이 곧 아트 디렉션 비용이다**. "Vox 같게", "Kurzgesagt 같게" 같은 요구는 색·타입·카메라·리듬의 묶음이다. 채널별로 132개의 재사용 가능한 스타일 명세(`STYLE.md`·`style.json`)가 있으면 에이전트가 매번 미학을 발명하지 않아도 된다.
3. **비결정성은 렌더 파이프라인을 깨뜨린다**. `Math.random()`이나 `Date.now()`가 프레임에 들어가면 프레임 단위 캡처와 재현이 어긋난다. 모든 장면을 시각 `t`의 순수 함수로 제한하면 병렬성·부분 재렌더·검증이 쉬워진다.
4. **16:9와 9:16을 따로 만들면 비용이 두 배다**. 유튜브 롱폼과 Shorts·Reels·TikTok을 같은 소스에서 두 비율로 내려면 안전 영역과 레이아웃 분기를 프레임워크가 기본 제공해야 한다.
5. **눈으로 보지 않고 레이아웃 오류를 잡아야 한다**. 에이전트는 매 프레임을 볼 수 없다. 글자가 화면 밖으로 나갔는지, 두 라벨이 겹쳤는지, 화면이 비었거나 멈췄는지를 기계적으로 검사하는 게이트가 필요하다.
6. **영상 품질의 절반은 소리다**. 나레이션·자막 동기화, 효과음, 배경음, 음성 구간의 배경음 감쇠, 방송 기준 라우드니스(−14 LUFS)가 한 번에 나와야 한다.
7. **에이전트·클라이언트마다 다른 설치·실행 표면**. Claude Code·Codex·Cursor·Antigravity·Gemini CLI에 스킬을 붙이고, 라이브 갤러리와 MCP 도구로 스타일을 탐색하고, CLI로 렌더하는 경로를 하나의 저장소로 제공해야 한다.

응답은 **132개 결정론 템플릿 + 하나의 결정론적 캡처 엔진 + 자동 QA 게이트 + 절차적 오디오 + 스킬·MCP·CLI 포장**이다. 이 문서는 각 층이 무엇을 정식화하고, 무엇을 측정하지 않는지를 정리한다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 1,234파일, 약 227 MB

| 영역 | 규모 | 내용 |
| :--- | :--- | :--- |
| `core/` | 34파일, 0.52 MB | 런타임(`stage.js` 19.8 KB, `primitives.js` 26.3 KB, `cinema.js` 22.2 KB, `physical-world.js` 20.9 KB, `cinema-fx.js` 11.6 KB, `sketch-fx.js` 12.2 KB, `three-helpers.js` 9.2 KB, `motion.js` 7.3 KB, `shaders.js` 4.8 KB, `player.js` 3.7 KB), 렌더(`render-video.mjs` 10.6 KB, `readcheck.mjs` 6.6 KB, `browser.mjs`, `server.mjs`), 오디오(`tts_align.py` 8.8 KB, `synth_audio.py` 11.5 KB, `mix_master.py` 6.4 KB, `openspeaker-tts.mjs` 11.6 KB), 오케스트레이션(`build-film.mjs` 5.4 KB, `cli.mjs` 10.4 KB, `repo-ingest.mjs` 11.0 KB), MCP(`mcp/server.mjs` 9.3 KB + `studio-app.html` 17.3 KB), 생성 스크립트 6개(갤러리 빌더 77 KB, i18n 팩 72.8 KB 등), 테스트(`tests/run-all-tests.mjs` 22.8 KB, `tests/repo-ingest.test.mjs` 2.7 KB), 트레일러 2페이지 |
| `skills/explainer-video/` | 11파일, 약 0.10 MB | `SKILL.md` 14,283 B, `references/` 6편(`style-catalog.md` 38.9 KB, `thumbnails.md` 9.2 KB, `director-playbook.md` 5.6 KB, `audio-tts-guide.md` 3.2 KB, `retention-hooks.md`, `dual-aspect-qa.md`), `scripts/` 4개(`thumbnail.mjs`·`thumbnail.test.mjs`·`thumbnail-jpeg.swift`·`quick-render.sh`) |
| `styles/` | 397파일, 10.59 MB | **132개 스타일 디렉터리**(각 `STYLE.md`·`style.json`·`demo/index.html` 정확히 132개씩)과 `INDEX.md`(176줄, 132행). 데모 HTML은 큰 것 3.4 MB(`finance-diorama-3d`), 1.6 MB(`vox-halftone`) |
| `docs/` | 780파일, 216.15 MB | 정적 갤러리 `index.html` 88.4 KB·`styles-data.js` 944 KB, `cards/` 132 WebP, `demos/` 132개 미러, `thumbnails/` 439파일(아트·레이아웃), `readme/` 39, `i18n/` 번역 README 8개, `vendor/` 6(three.module.js 1.3 MB·JSM 5), `trailer/` 3(24초 MP4 15.5 MB), `ARCHITECTURE.md`·`CHANGELOG.md`·`CONTRIBUTING.md` |
| 매니페스트 | 8파일 | `package.json`(4.0.0), `.claude-plugin/{plugin,marketplace}.json`, `.cursor-plugin/plugin.json`, `plugin.json`, `mcp_config.json`, `AGENTS.md`, `.gitattributes` |

### B. 결정론적 시간 계약 — 장면은 `t`의 순수 함수다

모든 장면은 ES 모듈 HTML이고 `ExplainerStage`를 import한다. 생성자에 `duration`(초), `fps`, `bgm`, `narration`, `chapters`, `captions`, `events`를 넘기고 `stage.start((t, st) => { ... })`에 그리기 함수를 준다. 규칙은 `AGENTS.md`·`SKILL.md`·테스트가 함께 강제한다: **`Math.random()`과 `Date.now()` 금지**, 난수는 `createRng(seed)`(Mulberry32)와 `noise2D(x, y, seed)`를 쓴다. 테스트 [2/8]은 132개 데모 HTML을 정규식으로 훑어 금지 호출이 0건임을 확인한다.

**비율과 안전 영역**(`stage.js`의 `ASPECT_PRESETS`).

| 비율 | 캔버스 | 좌우 안전 마진 `safeX` | 위 `safeTop` | 아래 `safeBottom` |
| :--- | :--- | ---: | ---: | ---: |
| `16:9` | 1920×1080 | 96 | 72 | 92 |
| `9:16` | 1080×1920 | 72 | 140 | 220 |

`st.safe`가 이 사각형을 노출하고 `st.isPortrait`로 분기한다. `useCamera({ zoom, x, y, shake, t }, drawFn)`는 화면을 계속 숨 쉬게 하는 가상 카메라를 적용한다. `drawText`·`drawParagraph`·`drawChip`은 글자를 그리면서 화면 좌표 경계 상자를 `frameTexts`에 자동 등록해 Readcheck가 검사할 수 있게 하며, `decorative: true`인 배경 워터마크는 등록에서 뺄 수 있다. `window.READY = true`가 장면 준비 완료, `window.DUR`가 길이, `window.EXPLAINER_META`가 메타데이터, `window.__EXPLAINER_READCHECK__(t)`가 시각 `t`로 이동해 현재 텍스트 상자·알파·프레임 크기를 돌려주는 계약이다.

**프레임 정식화.** 렌더러는 `f = 0, 1, …, ⌈D·fps⌉ − 1`에 대해 `seekTo(t_f)`로 이동한 뒤 스크린샷을 파이프로 FFmpeg에 넣는다.

$$
t_f = \frac{f}{\mathrm{fps}}, \qquad f = 0, 1, \dots, \lceil D \cdot \mathrm{fps} \rceil - 1
$$

실시간 화면 녹화와 달리 CPU·GPU 부하와 무관하게 같은 `t_f`에서 같은 픽셀이 나오므로, 무거운 Three.js 장면이나 500입자 시뮬레이션도 30·60 fps로 일정하게 캡처된다(ARCHITECTURE.md). 실제 인코딩 설정은 MJPG `image2pipe` → `libx264 -preset fast -crf 18 -pix_fmt yuv420p -movflags +faststart`, 오디오가 있으면 `-c:v copy -c:a aac -b:a 192k -shortest`로 합친다. 스크린샷 JPEG 품질은 영상 92, WebP 프리뷰 88이다. 포스터 기본 시각은 `min(0.42·D, 4.2)`초, 폭 960 px이며 PNG 스크린샷을 PIL로 WebP 품질 88로 바꾼다. 애니메이션 WebP는 기본 15 fps·폭 640·길이 5초(트레일러 모드는 14초 이상 장면에서 3개 샷을 샘플링).

### C. 모션·난수·물리 정식화

`motion.js`는 CSS 근사 대신 **해석적 감쇠 조화 진동자**를 쓴다. 기본값은 강성 `k = 190`, 감쇠 `c = 20`, 질량 `m = 1`, 초기 속도 `v_0 = 0`이다.

$$
\omega_0 = \sqrt{\frac{k}{m}}, \qquad \zeta = \frac{c}{2\sqrt{km}}, \qquad \omega_d = \omega_0\sqrt{1 - \zeta^2}
$$

$$
y(t) = 1 - e^{-\zeta \omega_0 t}\left(\cos(\omega_d t) + b \sin(\omega_d t)\right), \qquad b = \frac{\zeta \omega_0 - v_0}{\omega_d}
$$

$\zeta \ge 1$이면 임계 감쇠 식 $y(t) = 1 - e^{-\omega_0 t}(1 + (\omega_0 - v_0)t)$로 내려간다. `stagger`는 `start + index·step` 뒤 `duration` 동안 `easeOutCubic`을 적용하고, `springStagger`는 같은 오프셋에 스프링을 적용한다. `sceneWindow(t, start, end, fadeIn, fadeOut)`은 활성 구간과 `min(enter, exit)` 알파를 돌려준다.

난수는 정수 또는 문자열 시드를 FNV-1a(오프셋 2166136261, 소수 16777619)로 32비트로 접은 뒤 Mulberry32(`a += 0x6d2b79f5`, `imul` 섞기, 2^32로 나눔)를 돌린다. `noise2D`는 격자점 해시 `imul(ix, 374761393) + imul(iy, 668265263) + seed`를 13·16비트 시프트로 섞어 [−1, 1] 값을 만들고, `u = 3x_f^2 − 2x_f^3`의 smoothstep 보간으로 이중 선형 보간한다. 시드가 같으면 어떤 FPS에서도 같은 값이 나온다.

### D. Readcheck QA 게이트 — 텍스트 경계·충돌·정지 프레임

`readcheck.mjs`는 비율마다 뷰포트를 열고(기본 `deviceScaleFactor` 0.5) 타임라인 전체에서 `S`개 표본을 균등 샘플링한다(기본 `S = 8`, `build-film`과 테스트는 6).

$$
t_k = \frac{k + 0.45}{S} \cdot D, \qquad k = 0, 1, \dots, S - 1
$$

표본마다 `__EXPLAINER_READCHECK__(t_k)`가 돌려준 텍스트 상자에 세 가지 검사를 한다. (1) 알파 0.45 이상인 상자가 가장자리 14 px 안쪽을 침범하면 "Text out of frame bounds". (2) 알파 0.55 이상인 두 상자(단, `role: "stamp"`는 제외)의 겹침 비율이

$$
\mathrm{overlap}(a, b) = \frac{\mathrm{area}(a \cap b)}{\min(\mathrm{area}(a), \mathrm{area}(b))} > 0.32
$$

이면 "Text collision". (3) 표본 중 3장(두 번째, 중간, 마지막)을 캡처해 Python·Pillow·NumPy로 그레이스케일 표준편차 최소값과 이웃 표본 평균 절대차 최대값을 계산한다. `minStd < 4.5`면 빈 화면·거의 균일한 화면, `maxDiff < 1.2`면 멈춘 화면으로 판정한다. 페이지 JS 오류도 이슈로 모은다. `passed: false`면 `build-film`은 렌더를 중단하고, 에이전트는 좌표를 고쳐 **최대 3회** 자동 수리를 돌린 뒤 다시 검사한다. 한계는 분명하다. 검사 대상은 등록된 텍스트 상자뿐이고, 표본 8개뿐이며, 내용의 의미·오탈자·사실성은 보지 않는다.

### E. 오디오 파이프라인 — 나레이션·자막·절차적 Foley·−14 LUFS

`tts_align.py`의 기본은 무료 `edge-tts`다. 기본 음성은 `en`=en-US-ChristopherNeural, `en-female`=en-US-AriaNeural, `zh`=zh-CN-YunxiNeural, `zh-female`=zh-CN-XiaoxiaoNeural이고 `--voice`로 임의로 바꿀 수 있다. `WordBoundary`·`SentenceBoundary` 이벤트의 오프셋·길이를 1e−7초 단위에서 초로 바꿔 단어 타임스탬프를 얻고, 최대 7단어 또는 구두점 뒤(3단어 이상)마다 자막 큐로 묶는다(최소 길이 0.45초). 출력은 48 kHz 스테레오 WAV, `.srt`, `captions.json`이다. 실패하면 오프라인 폴백으로 macOS `say`(Samantha/Tingting) 또는 155 WPM 상당의 **무음 트랙**을 만들고 글자 수 비례로 큐를 배분한다.

`synth_audio.py`는 샘플 팩 없이 NumPy·SciPy로 48 kHz 스테레오를 합성한다. Foley 14종(`paper_flip`, `marker`, `whoosh`, `pop`, `click`, `keystroke`, `riser`, `sub_drop`, `chime`, `radar_ping`, `data_tick`, `glitch`, `shutter`, `stamp`)과 앰비언트 BGM 6종(`editorial_pulse`, `minimal_pad`, `cyber_grid`, `docu_drone`, `bento_warm`, `finance_drive`)을 ADSR 엔벨로프·스테레오 패닝·소프트 클리핑으로 만든다. `mix_master.py`는 음성이 있는 구간을 120 ms 창 절대값 평균으로 감지(문턱 0.015)하고 220 ms 창으로 스무딩해 BGM에 −9 dB 더킹을 건다.

$$
g_{\mathrm{duck}} = 10^{-9/20} \approx 0.355, \qquad \mathrm{env} = 1 - \min(1, 1.25 \cdot \mathrm{smooth}) \cdot (1 - g_{\mathrm{duck}})
$$

마지막으로 FFmpeg `loudnorm=I=-14:TP=-1.5:LRA=11`로 EBU R128 기준 −14 LUFS·트루피크 −1.5 dBTP·LRA 11에 맞춘다. 음성은 0.25초 오프셋에서 0.95 게인으로 올리고, 음성이 길면 전체 길이를 그만큼 늘린다.

### F. 스타일 카탈로그 — 132개 템플릿, 8개 컬렉션

`styles/INDEX.md`와 README의 컬렉션별 행 수를 직접 세면 132개다. README의 컬렉션 이름과 `INDEX.md`의 스테이션 이름은 다르게 표기되지만 구성원 수는 같다.

| # | README 컬렉션명 | `INDEX.md` 스테이션명 | 스타일 수 | 대표 예시 |
| :---: | :--- | :--- | ---: | :--- |
| 01 | Product & Launches | Product & App Showcases | 10 | `macbook-3d-showcase`, `saas-spatial-tour`, `iphone-spatial-reel`, `github-3d-skyline`, `bento-keynote`, `product-hunt-teaser`, `pricing-tier-magnet` |
| 02 | Viral Shorts & Hooks | Viral Shorts & Countdowns | 11 | `kinetic-stomp-drums`, `social-thread-viral`, `year-wrapped-recap`, `satire-punch-explainer`, `quiz-countdown-hook`, `viral-retention-hook` |
| 03 | AI & Dev Workflows | AI Workflows & Tech Reviews | 18 | `agent-swarm-orch`, `llm-transformer-3d`, `cli-terminal-launch`, `system-arch-iso` |
| 04 | Investigations & Crime | Investigations, Scams & True Crime | 14 | `vox-halftone`, `fern-3d-crime-room`, `lemmino-noir-dossier`, `geopolitics-chokepoint`, `spotlight-map-flyover` |
| 05 | Business & Global Maps | Business, Money & Global Maps | 31 | `wealth-scale-skyscraper`, `stat-chart-race`, `pricing-tier-magnet` 계열, `metro-line-growth` |
| 06 | 3D Worlds & Science | How Things Work & 3D Cutaways | 33 | `kurzgesagt-cosmos`, `machine-cutaway-3d`, `exploded-3d`, `blackhole-glsl`, `cellular-bio-3d` |
| 07 | Mindset & Book Essays | Mindset, Psychology & Books | 9 | `mindset-minimal-ink`, `polymatter-vector-econ`, `schooloflife-vintage-collage` |
| 08 | Cinema & Visual Craft | Cinematic Essays & Visual Craft | 6 | `swiss-kinetic`, `billion-dark-cinema`, `liquid-glass-manifesto` |
| | **합계** | | **132** | SKILL.md는 이 중 "100+ 유튜브 3D·애니메이션 스타일 + 개발자 런치·CLI·Shorts용 32종"으로 설명 |

각 스타일의 `style.json`은 `id`, `station`, `order`, `titleEn`/`titleZh`, `taglineEn`/`taglineZh`, 7색 내외의 `palette`, `bgm`, `bestForEn`/`bestForZh`, `demoTitleEn`/`demoTitleZh`, `duration`, `fps`, `supports: ["16:9", "9:16"]`, `tech`(장면 기법 목록), `benchmarkChannel`(예: `{ "name": "Vox", "handle": "@Vox", "subscribers": 12700000, "referenceVideo": "..." }`), `darkHorses`를 가진다. `STYLE.md`는 40–65줄 안팎의 연출 명세로, 초 단위 샷 표(카메라·주제·그래픽 처리), 색·타이포 규칙, 비율별 안전 좌표(예: 16:9는 x 96–1824·y 72–988, 9:16은 x 72–1008·y 140–1700), 재료의 출처·라이선스(예: `vox-halftone`은 Copernicus Sentinel 영상 CC BY 4.0, Mapzen Terrain Tiles, Wikimedia Vancouver Skyline CC BY 2.0, NASA Black Marble 2016)를 적는다. `benchmarkChannel`과 `STYLE.md`의 문구는 "그 채널에서 영감을 받았다(inspired by)"는 뜻이고 **공식 협업·제휴가 아니다**.

### G. 스킬 워크플로·설치·MCP·CLI

`SKILL.md`의 5단계 제작 워크플로는 다음과 같다. (1) 엔진 루트 `$EXPLAINER_ROOT`를 정하고(저장소 클론의 `../../` → `$HOME/.cache/doorlessai/explainer-video`, 없으면 `git clone --depth 1` + `npm install`로 부트스트랩) 132개 중 스타일과 비율을 고른다. (2) 0–3.5초 훅, 3.5–5.0초 초점 전환, `tts_align.py`를 먼저 돌려 정확한 길이·단어 정렬 자막을 얻는 "리텐션 우선" 대본을 쓴다. (3) `stage.js`·`motion.js`·`physical-world.js`·`cinema.js`·`primitives.js` 등으로 `t`의 순수 함수 장면을 짠다. (4) `node core/render/readcheck.mjs <대상> --aspect both`를 **반드시** 통과시킨다. (5) `node core/build-film.mjs`로 믹싱·렌더한 뒤 대표 프레임 2–3장을 추출해 눈으로 확인한다. 썸네일만 따로 원하면 영상 워크플로를 건너뛰고 `references/thumbnails.md`의 5개 헤드라인·3개 레이아웃·편집 가능한 SVG/JPG 내보내기를 쓴다(썸네일 132예제, 22개 구성).

배포 표면은 다섯이다. (a) `npx skills add doorlessai/explainer-video`(skills.sh), (b) `git clone` + `npm install` + `~/.claude/skills`·`~/.codex/skills` 심링크 수동 설치, (c) Antigravity `agy plugin install .`(스킬 + Explainer Studio 사이드 패널 + 디렉터 에이전트), (d) MCP 서버 `core/mcp/server.mjs`(`mcp_config.json`이 `${PLUGIN_ROOT}` 경로로 등록, stdio)가 도구 3개 — `open_explainer_studio`(스테이션·질의·비율 필터, UI 리소스 `ui://`로 스튜디오 열기), `list_explainer_styles`(채널·@핸들·키워드·카테고리 검색), `get_style_spec`(`STYLE.md`·팔레트·사운드 큐·데모 경로 반환) — 를 노출, (e) CLI `core/cli.mjs`(`explainer-video` 빈) — `list`·`render <style> --out`·`studio [--port 4173]`·`trailer`·저장소→런치 영상(`<owner/repo>`, `--style macbook|skyline|cli`, `--aspect both`, `--voice`). Anthropic·Cursor용 매니페스트(`.claude-plugin/`, `.cursor-plugin/`)와 루트 `plugin.json`, `package.json`의 `bin`이 함께 있다.

**테스트 8개 스위트**(`core/tests/run-all-tests.mjs`, 마지막에 "ALL 8/8 TEST SUITES PASSED CLEANLY"): [1/8] 모션·스프링·Mulberry32·2D 노이즈 결정론, [2/8] 132개 `style.json` 스키마·채널 출처·금지 호출(`Math.random`·`Date.now`) 0건 감사, [3/8] MCP 초기화·UI 리소스·`get_style_spec` 핸드셰이크, [4/8] Antigravity·Claude·Cursor 매니페스트·로고 경로·SKILL.md 토큰 예산, [5/8] Foley·오프라인 TTS·SRT·−14 LUFS 믹서, [6/8] 132개 스타일 전부의 16:9·9:16 헤드리스 Readcheck(배치), [7/8] 9개 언어 갤러리·SEO 자산·README 무결성(라벨은 "10-File README"), [8/8] 저장소→영상 CLI·커스텀 페이로드 QA·16:9 트레일러. 별도로 `skills/explainer-video/scripts/thumbnail.test.mjs`(Node test runner)가 있다.

### H. 설치·실행 커맨드

```bash
# 1) 설치(택 1): skills.sh 한 줄, 또는 전체 엔진 클론
npx skills add doorlessai/explainer-video

git clone https://github.com/doorlessai/explainer-video.git
cd explainer-video
npm install                                   # playwright-core, three
# Antigravity: agy plugin install .
# Claude Code: ln -s "$PWD/skills/explainer-video" "$HOME/.claude/skills/explainer-video"
# Codex/Cursor: ln -s "$PWD/skills/explainer-video" "$HOME/.codex/skills/explainer-video"

# 2) 라이브 스튜디오·갤러리(스크럽 바, 16:9↔9:16 전환)
npm run serve                                 # 또는 npx explainer-video studio --port 4173

# 3) 스타일 선택·탐색
npx explainer-video list                      # 132개 템플릿·8개 카테고리
cat styles/INDEX.md                           # 스타일 인덱스 표
cat styles/vox-halftone/STYLE.md              # 연출 명세(샷·색·타입·출처)
# MCP 도구: open_explainer_studio / list_explainer_styles / get_style_spec

# 4) 메타데이터 추출: 나레이션 + 단어 정렬 자막(무료 edge-tts, 실패 시 오프라인 폴백)
python3 core/audio/tts_align.py --script-file narration.txt --lang en \
  --out-wav out/voice.wav --out-json out/captions.json --out-srt out/captions.srt

# 5) 필수 QA 게이트(16:9·9:16 양쪽; 통과해야 렌더)
node core/render/readcheck.mjs vox-halftone --aspect both

# 6) 원커맨드 완성: QA → TTS → Foley/BGM → −14 LUFS 믹싱 → 1080p MP4 + WebP + 포스터
node core/build-film.mjs vox-halftone --aspect 16:9 --fps 30 \
  --out out/vox-demo.mp4 --webp out/vox.webp --poster out/vox-poster.webp
#   변형: --aspect 9:16, --no-voice, --bgm editorial_pulse, --skip-qa

# 7) 저수준 렌더(오디오 없이 또는 별도 WAV와 함께)
npm run render -- vox-halftone --aspect 9:16 --fps 30 --out out/vox-916.mp4 --audio out/mix.wav

# 8) 절차적 사운드 단독 생성
python3 core/audio/synth_audio.py --sfx whoosh --out out/whoosh.wav
python3 core/audio/synth_audio.py --bgm editorial_pulse --duration 12 --out out/bgm.wav

# 9) 전체 테스트(8개 스위트; 132개 스타일 Readcheck 포함)
npm test
node --test skills/explainer-video/scripts/thumbnail.test.mjs
```

SKILL.md는 `--lang` 프리셋이 `en`·`en-female`·`zh`·`zh-female`뿐이므로 한국어 나레이션은 `--voice ko-KR-SunHiNeural` 같은 `edge-tts` 음성 이름을 직접 지정해야 한다(추론: 소스의 프리셋 표에 한국어가 없다).

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 정량 요약(2026-12-24 12:xx KST `gh api`·트리 API 실측)

| 항목 | 값 |
| :--- | :--- |
| 스타 / 포크 / 워처 | 5,855 / 929 / 30 |
| 열린 이슈 / 릴리스 / 태그 | 2 / 0 / 0 |
| 생성 / 최근 push / 커밋 | 2026-12-06 11:32 UTC / 2026-12-24 02:51 UTC / 50개 |
| 기여자 | 3명(`kaomei` 46·`AveryRunsAI` 2·`HEOJUNFO` 1) |
| 라이선스 / 주 언어 | MIT / HTML(9.95 MB) |
| 파일 수 / 스냅숏 크기 | 1,234개 / 약 227 MB |
| 패키지 버전 / 테스트 | 4.0.0 / 8개 스위트 + 썸네일 테스트 1개 |
| 스타일 템플릿 / 컬렉션 | 132개 / 8개 |
| 스타일별 파일 | `STYLE.md` 132, `style.json` 132, `demo/index.html` 132, 카드 WebP 132 |
| 문서 언어 | 9개 언어 README(영어 루트 + `docs/i18n/` 번역 8개: zh-CN·ja·ko·fr·pt-BR·tr·id·es) |
| MCP 도구 / CLI 명령군 | 3개 / `list`·`render`·`studio`·`trailer`·저장소→런치 |
| 노드 의존성 | `playwright-core` ^1.50.0, `three` ^0.170.0 |

### B. 출력·오디오 사양(소스 실측)

| 항목 | 값 | 출처 |
| :--- | :--- | :--- |
| 영상 비율·해상도 | 16:9 = 1920×1080, 9:16 = 1080×1920 | `stage.js`, `render-video.mjs` |
| 기본 FPS | 30 | `render-video.mjs`, `build-film.mjs` |
| 영상 인코딩 | libx264, preset fast, CRF 18, yuv420p, faststart, 스크린샷 JPEG 품질 92 | `render-video.mjs` |
| 오디오 | AAC 192k, 48 kHz 스테레오, 음성 0.25초 오프셋·0.95 게인 | `render-video.mjs`, `mix_master.py` |
| 라우드니스 | −14 LUFS, 트루피크 −1.5 dBTP, LRA 11(`loudnorm`) | `mix_master.py` |
| 더킹 | −9 dB, 감지 120 ms 창·문턱 0.015, 스무딩 220 ms | `mix_master.py` |
| Foley / BGM | 14종 / 6종, 전부 코드 합성 | `synth_audio.py` |
| TTS | `edge-tts` 기본(4개 프리셋), 폴백 macOS `say` 또는 무음 트랙(155 WPM) | `tts_align.py` |
| Readcheck 기본 표본 | 8개(테스트·빌더 6개), 가장자리 14 px, 겹침 0.32, std 4.5, diff 1.2 | `readcheck.mjs` |
| 포스터 / WebP | 기본 시각 min(0.42·D, 4.2)초·폭 960 / 15 fps·폭 640·5초·품질 78 | `render-video.mjs` |
| 스프링 기본값 | k=190, c=20, m=1 | `motion.js` |

### C. README의 포지셔닝 표(저장소 자체 주장)

| 접근 | 텍스트·데이터 정확도 | 영상당 비용 | 노력·스타일 라이브러리 |
| :--- | :--- | :--- | :--- |
| AI 영상 모델(Sora·Runway·Kling) | 글자 뒤섞임, 숫자·차트 환각 | 5–30달러(재시도 포함) | 예측 불가, 단어 하나 고치려면 재생성 |
| 코드로 처음부터(Remotion·Manim) | 선명한 프로그램적 텍스트 | 0달러 | 장면·카메라 뼈대를 몇 시간 손으로 |
| Explainer Video | 선명한 1080p 3D·Canvas + 자동 겹침 QA | 이미지·영상 API 비용 0달러 | 한 프롬프트로 132개 스타일 중 선택 |

이 표는 **벤치마크가 아니라 README의 자기 주장**이다. 저장소는 영상 품질·시청 지속률·제작 시간을 비교한 통제 실험이나 외부 평가를 제공하지 않는다. 실제로 측정 가능한 것은 테스트 8개 스위트와 Readcheck 통과 여부뿐이다.

### D. 같은 영역의 다른 접근과 비교

| 축 | Explainer Video | Scenario Agent Skills(아카이브 91편) | Cinetic Studio(아카이브 79편 계열) | AI 영상 모델 |
| :--- | :--- | :--- | :--- | :--- |
| 생성 원리 | 132개 결정론적 HTML·Canvas·Three.js 템플릿을 `t`의 순수 함수로 렌더 | Scenario MCP로 500+ 이미지·영상·오디오·3D 모델 라우팅, CU dry-run 견적 | 합성 연산 툴박스 + Remotion 키트, 측정 게이트와 블라인드 쌍대 평가 | 확산·자기회귀 생성 |
| 비용 구조 | 이미지·영상 API 0달러, 로컬 연산 + 선택적 유료 TTS | CU 과금 | 로컬 렌더(토큰·시간 비용 큼) | 영상당 과금·재시도 |
| 정확성 장치 | 코드가 텍스트·차트를 직접 그림 + Readcheck(경계·겹침·정지) | Quality Gate, baseline-plus-delta 일관성 | −14±1.5 LUFS·−1 dBTP·루프 이음·스터터·정수 프레임 래치, 블라인드 평가 | 없음(프롬프트 의존) |
| 스타일 자산 | 채널에서 영감을 받은 132개 명세(8컬렉션) | 모델·Expert 팀 카탈로그 | 192편 모션 라이브러리·39 트랙 | 모델 내재 지식 |
| 교정 비용 | 파라미터·좌표를 고쳐 즉시 재렌더 | 모델 재호출·재생성 | 재렌더·재평가 | 다시 굴리기 |
| 한계 | 템플릿 밖 스타일·실사·인물 연기 불가 | 외부 MCP·유료 크레딧 | 비용 3배·평가 범위 한정 | 글자·수치 환각 |

Explainer Video의 차별점은 **스타일을 코드 자산으로 고정하고, 프레임 캡처·레이아웃 QA·오디오 마스터링까지 로컬 파이프라인으로 닫은 것**이다. 대가는 표현 범위다. 실사 영상·AI 진행자·캐릭터 연기·복잡한 제품 광고 같은 것은 이 스킬이 직접 다루지 않고, SKILL.md가 그런 요청이나 미지원 채널에 대해 외부 서비스(Renoise AI)를 소개하는 문구를 넣도록 지시한다.

---

## 4. 한계점 및 실패 모드 (Limitations & Trade-offs)

1. **독립 평가가 없다**. 5,855 별과 "100+ viral styles"는 관심과 마케팅의 지표다. 영상의 시청 지속률·미적 품질·사실 정확도를 통제 비교한 데이터는 없고, 테스트 8개 스위트는 저장소가 스스로 작성해 스스로 채점하는 검사다. "바이럴 스타일"은 각 채널의 **분위기를 흉내 낸 것**이며 해당 채널·제작자와의 공식 협업·승인·제휴가 아니다(`benchmarkChannel`은 참고 채널 메타데이터다).
2. **제3자 자산과 라이선스가 스타일마다 다르다**. 저장소 코드는 MIT이지만 데모와 `STYLE.md`는 지도·위성 영상·사진·야간 조명을 인라인이나 로컬 자산으로 싣고 출처·라이선스를 적는다(예: Copernicus Sentinel 영상 CC BY 4.0, Mapzen Terrain Tiles, Wikimedia Commons 사진 CC BY 2.0, NASA Earth Observatory Black Marble 2016). 데모 HTML 하나가 1.6–3.4 MB인 이유의 상당 부분이 이 자산이다. 렌더 결과를 공개·수익화할 때는 스타일별 출처 고지와 라이선스 조건(CC BY의 저작자 표시 등)을 따라야 하며, 유튜브 수익화 자격(YPP)은 채널 전체·원본 해설 여부에 달려 있다는 것이 README의 단서다.
3. **폰트와 렌더링의 플랫폼 의존**. 저장소에 폰트 파일이 없고 `STYLE.md`는 Georgia·Times New Roman·Helvetica Neue·Arial 같은 시스템 폰트를 지정한다. macOS·Windows·Linux에 따라 글리프 모양·폭·줄바꿈이 달라질 수 있고, Readcheck 수치도 달라질 수 있다(추론). WebGL/Canvas 렌더는 GPU·드라이버·브라우저 버전의 영향을 받을 수 있어 "같은 `t`면 같은 픽셀"은 코드 수준의 결정론이며 플랫폼 간 비트 동일성은 보장되지 않는다. 상업적으로 쓰려면 라이선스가 명확한 폰트로 교체하는 편이 안전하다.
4. **무료 TTS의 조건과 한국어 지원**. 기본 `edge-tts`는 Microsoft Edge의 온라인 신경망 음성 서비스를 비공식 파이썬 패키지로 호출하는 것이라 **네트워크가 필요하고** 서비스 약관·가용성 변경에 취약하다. 프리셋은 `en`·`en-female`·`zh`·`zh-female` 네 개뿐이고 한국어 프리셋이 없다. 오프라인 폴백은 macOS `say`(화자 Samantha/Tingting 고정) 또는 **무음 타이밍 트랙**이어서, macOS가 아니고 네트워크도 없으면 "음성 포함"이라 해도 나레이션 없이 자막 타이밍만 들어간 영상이 나온다.
5. **상업적 추천 문구가 스킬 안에 박혀 있다**. `SKILL.md`는 유료 TTS 파트너 OpenSpeaker(추천 코드 `r=403259`, `$5/1,000,000 크레딧`)와 외부 AI 영상 서비스 Renoise AI(`utm_source=explainer-video-chen-202612`)를 특정 순간에 소개하도록 에이전트에게 지시하고, 테스트 [7/8]은 9개 언어 README 전부에 두 링크와 문구가 정확히 들어 있는지까지 검사한다. 에이전트가 이 스킬을 쓰면 사용자에게 상업적 추천이 자동으로 제안될 수 있다. "API 비용 0달러"는 이미지·영상 생성 API에 한한 말이고, OpenSpeaker는 유료다.
6. **메타데이터·문서 드리프트**. `package.json`·`plugin.json`은 4.0.0인데 `docs/CHANGELOG.md`의 최신 항목은 `[1.0.0] - 2026-12-04`(32개 스타일·8개 스테이션 시절)이고 이후 변경은 "Unreleased"로만 적혀 있다. `.claude-plugin/plugin.json`의 홈페이지·저장소는 `kaomei.github.io/explainer-video`·`kaomei/explainer-video`로 남아 있어 다른 매니페스트의 `doorlessai` 주소와 어긋난다. README 컬렉션 이름과 `INDEX.md` 스테이션 이름, 테스트 라벨("10-File README", 실제 9파일)도 표기가 다르다.
7. **npm 이름 충돌**. `core/cli.mjs`의 사용 예시는 `npx explainer-video ...`인데, npm 레지스트리의 `explainer-video` 패키지(최신 0.4.1, 2026-11-03 생성)는 다른 작성자(`akshayDev17`)의 별개 프로젝트다. 이 저장소는 npm에 게시돼 있지 않으므로 `npx explainer-video`는 엉뚱한 패키지를 받는다. 설치·실행은 `npx skills add doorlessai/explainer-video` 또는 클론 후 `node core/...` 경로를 써야 한다(레지스트리 직접 조회로 확인).
8. **실행 환경 의존성과 무게**. Node·`playwright-core`(Chromium)·Python의 numpy·scipy·Pillow·FFmpeg가 모두 있어야 한다. 저장소가 약 227 MB(그중 `docs/` 216 MB)라 클론·설치가 가볍지 않고, 132개 스타일 Readcheck는 헤드리스 브라우저로 132×2비율×6표본을 캡처하므로 테스트 한 번이 오래 걸린다(README에 소요 시간 표기 없음). 긴 영상의 렌더 시간·메모리도 공개 수치가 없다.
9. **Readcheck는 휴리스틱이다**. 등록된 텍스트 상자만 보고(`drawText`·`drawParagraph`·`drawChip`을 거치지 않은 직접 캔버스 그리기는 검사 밖), 알파 문턱(0.45·0.55) 아래의 텍스트와 `stamp` 역할은 제외되며, 표본 6–8개 사이의 짧은 겹침·깜빡임·잘못된 색 대비·오탈자·차트 데이터 오류·부정확한 수치는 잡지 못한다. `passed: true`는 "치명적 레이아웃 오류가 표본에서 안 보였다"는 뜻일 뿐이다.
10. **표현 범위의 한계**. 132개 템플릿 밖의 스타일, 실사 영상, 사람·AI 진행자, 캐릭터 연기, 복잡한 제품 광고는 순수 코드로 재현하기 어렵다고 SKILL.md가 인정한다. 장면이 세밀할수록 에이전트가 HTML을 직접 수정해야 하고, 템플릿의 데모는 12–24초 짧은 분량이다. 내장 썸네일 생성은 Canvas/SVG 기반이라 사진 같은 이미지가 필요하면 별도 자료가 있어야 한다.
11. **유지보수 구조**. 생성 18일 만에 50커밋·기여자 3명(한 명이 46커밋)이고 릴리스·태그가 없다. 최근 커밋에 제휴·후원 문구 수정(OpenSpeaker·Renoise CTA를 9개 언어 README와 SKILL.md에 반영)이 여러 번 들어가 있어, 기능 개발과 수익화 문구 변경이 같은 빠른 속도로 움직인다. 이슈는 2개(외부 GLB 3D 모델 로더 요청)뿐이다.

---

## 5. 연구 및 실무 활용 포인트 (Research Impact)

- **"스타일을 텍스트 명세 + 결정론 코드로 고정"하는 패턴**. 채널별 미학을 `style.json`(팔레트·BGM·기법·참고 채널)과 40–65줄 `STYLE.md`(초 단위 샷 표·색·타입·안전 좌표·출처)로 분해하고, 데모 HTML을 "시각 품질의 기준선"으로 함께 두는 구조는 디자인 스킬·영상 스킬을 만들 때 바로 복제할 수 있는 최소 계약이다. 특히 `benchmarkChannel`을 데이터로 두어 "영감을 받은 채널"과 "공식 협업"을 구분하고, 출처·라이선스를 스타일 파일에 붙인 점이 재사용에 유리하다.
- **프레임을 `t`의 순수 함수로 제한하는 실행 계약**. `Math.random`·`Date.now` 금지, 시드 PRNG·해석적 스프링·`sceneWindow`, `seekTo(i/fps)` 캡처는 실시간 녹화의 드롭·드리프트를 없애고, 부분 재렌더·병렬 캡처·자동 QA를 가능하게 한다. "생성형 영상의 확률성" 대신 "코드의 결정론과 검증 가능성"을 택하는 접근은 교육 영상·데이터 저널리즘·제품 런치처럼 텍스트·수치 정확도가 중요한 콘텐츠에 특히 맞다.
- **기계가 읽을 수 있는 시각 QA 술어**. 경계 14 px·겹침 32%·밝기 표준편차 4.5·프레임 차 1.2는 단순하지만, 에이전트가 "보지 않고" 레이아웃을 고치는 피드백 루프(최대 3회 자동 수리)를 만든다. 같은 아이디어를 다른 영상·슬라이드·대시보드 생성 스킬에 적용할 때는 문턱을 데이터로 뽑고, 등록되지 않은 그리기 경로를 정적 검사로 잡고, 표본 수를 늘려 시간 축 검사를 보강하는 것이 과제다.
- **절차적 오디오와 라우드니스 계약**. NumPy·SciPy로 14종 Foley·6종 BGM을 합성하고 사이드체인 더킹(−9 dB)과 EBU R128 `loudnorm`(−14 LUFS·−1.5 dBTP·LRA 11)을 코드에 고정한 구성은 외부 라이브러리 없이 "방송 기준에 맞는 사운드트랙"을 재현하는 참고 구현이다. `tts_align.py`의 단어 경계 자막 묶기(최대 7단어·구두점 기준·최소 0.45초)도 에이전트가 장면 타이밍을 자막에서 거꾸로 잡는 유용한 패턴이다.
- **에이전트 배포 표면의 묶음**. SKILL.md + 참조 6편 + 스크립트 + MCP 도구 3개 + CLI + Antigravity/Claude/Cursor 매니페스트 + 정적 갤러리 + 9개 언어 README를 한 저장소가 제공하고, 매니페스트·링크·자산·토큰 예산을 테스트로 고정하는 방식은 "스킬을 제품처럼 배포"하는 사례다. 반대로 제휴 링크와 추천 문구를 테스트로 강제하는 점은 중립성이 요구되는 연구·업무용 스킬에서는 그대로 따르지 말아야 할 부분이다.
- **실무 진입점**. (1) 먼저 `styles/INDEX.md`에서 주제에 맞는 스타일을 고르고 그 `STYLE.md`의 샷 표·안전 좌표·출처를 읽는다, (2) `tts_align.py`로 나레이션 길이와 자막을 먼저 확정하고(한국어는 `--voice`로 음성 지정), (3) `ExplainerStage`와 `drawText`·`useCamera`로 장면을 쓰고, (4) `readcheck --aspect both`를 통과시킨 뒤, (5) `build-film.mjs`로 16:9와 9:16을 각각 렌더하고 대표 프레임을 눈으로 검수한다. 비용·시간은 로컬 자원에만 달려 있고, 외부 서비스는 나레이션 품질이나 실사가 꼭 필요할 때만 선택한다.
- **연구·교육 활용**. 코드 렌더 영상과 생성형 영상을 "텍스트·수치 정확도, 재현성, 단위 비용"으로 비교하는 실험의 한 팔(arm)로 쓰기 좋고, 스타일 명세·결정론적 장면 그래프·시각 QA 술어·절차적 오디오는 교육용 콘텐츠 제작·강의 영상 자동화의 공개 자산이다. 다만 이 문서의 수치·동작은 2026-12-24 조회 시점의 `main`(커밋 `2bb84a4`) 스냅숏 기준이며, 저장소가 빠르게 바뀌므로 인용 시 조회 날짜를 밝혀야 한다. 필자는 132개 스타일을 직접 렌더하거나 테스트 스위트를 실행해 재측정하지 않았고(헤드리스 Chromium·FFmpeg·Python 의존성 필요), README·소스 코드·레지스트리 조회로 확인했다.
