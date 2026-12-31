# 🎬 Concat (jub0t/Concat): 대본처럼 영상을 자르는 로컬 우선 비선형 편집기 — 705.6M 틱 정수 시간·명령 트랜잭션·B+ 트리 스냅숏 undo·6레인 스케줄러·내장 MCP 50도구

- **Repository**: [jub0t/Concat](https://github.com/jub0t/Concat) · 홈페이지 [concatapp.com](https://concatapp.com/) · 개발자 문서 [concatapp.com/docs](https://concatapp.com/docs) · MCP 안내 [`docs/MCP.md`](https://github.com/jub0t/Concat/blob/main/docs/MCP.md) · 공개 논의 [#3](https://github.com/jub0t/Concat/discussions/3)
- **Stars**: ⭐ 30,859 (forks 3,766, watchers 137, open issues 463, created 2026-08-25 18:34 UTC, last push 2026-12-31 01:39 UTC, 기본 브랜치 `main`, 저장소 크기 107,475 KB, homepage `concatapp.com`), 누적 커밋 **1,952개**, 기여자 **65명**(상위 `jub0t` 1,750·`Domica` 47·`marcinx98x` 23·`chiarorosa` 12·`maubrickastuto` 7·`dependabot[bot]` 6), 릴리스 **17개**(`v0.2.1` 2026-09-04 → `v0.2.15` 2026-12-27, 최신 `v0.2.15`, 그 밖에 모델 미러 태그 `models-v1`·`ffmpeg-intel-mac-8.1.4-1`), 릴리스 자산 누적 다운로드 **1,872,590회**, GitHub 언어 Rust 10.60 MB·Slint 1.73 MB·Kotlin 542 KB·Inno Setup 268 KB·Python 261 KB·WGSL 198 KB·Shell 82 KB·PowerShell 23 KB·Nix 7.8 KB, **AGPL-3.0-or-later**(+ Free Licence·Commercial Licence), 2026-12-31 12:35–13:00 KST `gh api`·얕은 클론(`09ec953`) 실측
- **Category**: `Automation` / Local-first Video Editor · Transcript-Driven Editing · Non-Linear Editor Engine · Deterministic Media Pipeline · Built-in MCP Server
- **Project**: GitHub 사용자 `jub0t`(Jareer Abdullah)의 오픈소스 영상 편집기 **Concat**("The open-source CapCut alternative (with MCP)"). Windows·macOS·Linux·Android에서 도는 네이티브 앱으로, 말한 내용을 글로 풀어 쓴 전사에서 단어를 지우면 영상이 함께 잘리고, 긴 영상에서 혼자 서는 순간을 찾아 세로 쇼츠로 뽑고, 단어마다 따라오는 자막·보이스 클로닝 TTS·배경 제거·4K 60fps 내보내기까지 전부 기기 안에서 처리한다. 앱 안에 MCP 서버가 들어 있어(`concat --mcp`) Claude 같은 에이전트가 창과 같은 편집 명령으로 프로젝트를 만들고 자르고 내보낼 수 있다. v0.2.15(2026-12-27) 기준이며 2026-08-25 생성 뒤 4개월 남짓 만에 스타 3만·커밋 1,952개에 도달했다.
- **License / Runtime**: 코드는 **AGPL-3.0-or-later**. 별도로 연매출 10만 달러 미만의 폐쇄소스 제품에 쓸 수 있는 [Free Licence](https://github.com/jub0t/Concat/blob/main/LICENSE-FREE.md)("Powered By Concat" 표기, 브랜드 제외)와 그 이상을 위한 연간 [Commercial Licence](https://github.com/jub0t/Concat/blob/main/LICENSE-COMMERCIAL.md)가 있고, CLA·TRADEMARK 문서를 따로 둔다. **Rust 1.95**(edition 2024, `src/rust-toolchain.toml`에 1.95.0 핀), UI는 **Slint 1.19.1**(Skia 렌더러), 합성은 **wgpu 30.0.1**, 미디어는 FFmpeg 7+ 개발 라이브러리를 링크(`ffmpeg-the-third 6.0.0+ffmpeg-9.0`, 바이너리 실행 없음), 전사는 `whisper-rs 0.16`/whisper.cpp 인프로세스, ONNX 추론은 `ort 2.0.0-rc.13`, Android는 Kotlin+Compose 위 **UniFFI 0.32.2**.
- **Key Themes**: 705,600,000분의 1초 정수 틱 시간과 128비트 내림 `rescale`, 불변 `Document`·`Draft::commit` 스키마 검증·두 스냅숏 비교로 얻는 `ChangeSet`, 자기 B+ 트리 `OrdMap`(rpds 대비 실측)로 비용이 바뀐 노드만 치르는 스냅숏 undo, 73개 타입 명령(`op` 태그 JSON, `Batch` 원자 적용), 44개 API 메서드+17개 이벤트를 한 디스패처로 모으고 전송 셋(CLI·소켓·MCP)이 공유, `schemars`로 API 타입에서 잘라 낸 MCP 50도구 입력 스키마, 6레인 스케줄러(Frame 2·Save 1·Foreground/Prefetch/Background/Io)와 기계 코어·RAM에서 계산하는 `Budget::for_machine`, `CancelToken`·`InputKey` 실패 기억·`Owner` 일괄 취소, 프로세스 밖 `concat-worker`(`--worker`)와 GPU 사고 시 CPU 재시도, 계획(`plan`, 픽셀 없음)과 합성(`compositor`, wgpu 선형 Rec.709 203 nit·BT.2390 톤매핑) 분리, CPU 오라클과 바이트 대조, 효과 패키지 158개(비주얼 133·오디오 25, WGSL 셰이더 133·FFmpeg 체인 25), 미디어 "사실"(샷·사람·일시정지·필러·박자·단어·음량)을 파일당 한 번 저장하고 계획으로 편집을 만드는 `concat-footage`, 전사 줄바꿈 DP, 52개 결정론 골든 코퍼스 케이스·2,328개 테스트, 모델 125파일 매니페스트(SHA-256 고정·자체 미러·Hugging Face 커밋 핀), `concat.lock` 폴더 잠금·128비트 토큰·5초 인증·4 MiB 행 상한

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

영상 편집기는 "영상을 자르고 붙이는 일" 이상을 한다. 타임라인의 한 프레임 경계, 자막의 한 단어, 키프레임의 한 값이 어긋나면 결과가 달라지고, 내보내기 도중 앱이 죽으면 몇 시간의 편집이 사라진다. 상용 편집기(CapCut 등)는 무료지만 계정·클라우드·워터마크·구독의 제약을 두고, AI 기능(자막·보이스 클로닝·배경 제거)은 대개 업로드를 전제로 하며, 스크립트나 AI 에이전트가 타임라인을 직접 다룰 공개 인터페이스는 거의 없다. Concat이 README와 `src/README.md`, 각 크레이트의 `lib.rs` 머리말에서 겨냥하는 병목은 여섯이다.

1. **시간이 프레임 경계에 반올림으로 걸친다.** 초를 `f64`로 두고 길이를 더하면 오차가 쌓이고, 컷 하나가 프레임 경계의 마지막 자리에서 반대쪽으로 넘어간다. Concat은 모든 시각을 **705,600,000분의 1초 정수 틱(`Tick`)** 으로 쓰고, 위치(`Tick`)·거리(`TickDur`)·양의 길이(`TickLen`)를 다른 타입으로 두며, 곱한 뒤 나누는 모든 연산을 128비트에서 음의 무한대로 내림하는 `rescale` 하나로 모은다. 705,600,000은 24·25·30·50·60·120 fps의 한 프레임, 그 fps들의 1000/1001 NTSC 한 프레임, 44.1·48·96·192 kHz의 한 샘플이 모두 정수 개의 틱이 되는 수다.
2. **편집을 되돌리는 프로그램을 또 하나 쓰면 틀린다.** 명령마다 "반대 명령"을 짝지으면 그 반대가 원래 명령만큼 정확해야 한다. Concat은 `Document`를 불변으로 두고, `Draft`에서 편집한 뒤 `commit`이 스키마 검사를 모두 통과하면 새 문서를, 하나라도 어기면 위반 목록을 내고 아무것도 바꾸지 않는다. 변경 목록은 명령이 적어 두는 것이 아니라 **커밋 전후 두 문서를 비교해(`TableChanges`) 기계가 얻는다.** undo는 명령의 역이 아니라 "그 전의 문서"로 되돌리는 것이며, 문서 테이블이 구조를 공유하므로 한 걸음의 비용은 바뀐 부분만 치른다.
3. **같은 편집이 세 갈래로 갈라진다.** 창에서 되는 편집이 CLI에서는 안 되고, MCP 도구 스키마가 엔진 타입과 어긋나면 에이전트는 다른 의미로 편집한다. Concat은 `concat-api`의 디스패처 하나(`Api::dispatch`)에 모든 프로젝트·편집·미디어·템플릿·내보내기 의미를 두고, CLI·stdio·TCP/Unix 소켓·MCP 서버는 JSON-RPC 2.0 봉투만 씌우는 전송으로 둔다. MCP 도구의 입력 스키마는 API 요청 타입에서 `schemars`로 **생성**되어, 필드가 하나 늘면 다음 빌드에 에이전트 쪽에 자동으로 도달한다.
4. **자원 경합과 취소·재시도가 뒤엉킨다.** 모든 작업이 큐 하나를 쓰면 긴 내보내기 셋이 모니터 프레임과 자동 저장을 몇 분씩 막고, 취소는 오류 문구에 "cancel"이 들어 있는지로 판정되고, 실패한 분석은 편집할 때마다 다시 시작되며, 작업마다 제 스레드 수를 잡아 두 코어에서 수십·서른두 코어에서 대부분이 놀았다. Concat은 작업을 **6개 레인**으로 나눠 Frame·Save에 전용 스레드를 주고, 기계의 코어·RAM에서 레인별 스레드와 예약 코어를 계산하는 `Budget::for_machine` 하나로 합을 맞추며, 취소를 타입 있는 `CancelToken`·`Outcome::Cancelled`로, 실패를 `InputKey`별로 기억해 같은 입력의 다음 작업에 `Outcome::FailedBefore`를 즉시 돌려준다.
5. **편집기가 소유하지 않은 코드가 편집기를 죽인다.** 그래픽 드라이버·FFmpeg 디코더·가속 인코더·whisper.cpp·ONNX Runtime은 크래시·행·중단을 낼 수 있고, in-process면 창과 저장 안 된 편집을 함께 데려간다(실제로 whisper 스택 오버런이 창을 닫은 #673·#736이 있다). Concat은 위험한 작업을 자기 바이너리를 `--worker <name>`로 다시 띄운 **별도 프로세스**에서 돌리고, 한 줄 JSON 요청·한 줄 JSON 응답·`cancel` 행·표준입력 닫힘으로 끝내는 `concat-worker` 프로토콜과 감시자(`run`)를 둔다. 감시자는 침묵이 허용치를 넘거나 죽으면 죽이고, 그래픽 드라이버에서 죽었거나 멈춘 경우의 기본 정책대로 **CPU로 한 번 더** 시도한다.
6. **"무엇이 말해졌나"를 매번 다시 계산한다.** 자막·숏폼 후보·무음 컷·필러 컷·비트 컷·구도 재설정은 모두 같은 사실(누가 어디서 말하나, 단어와 시각, 음량, 샷 경계, 사람 위치, 박자)을 읽는다. Concat은 이를 `concat-footage`의 **사실**로 파일의 고유 초에 저장하고(같은 파일을 자른 클립·다른 속도의 클립·다른 프로젝트의 같은 녹화가 모두 처음 찾은 것을 다시 읽는다), 읽기와 계획은 사실에서 슬라이더를 끌 때도 따라갈 만큼 가볍게 두며, 계획을 문서 명령 하나로 바꿔 데스크톱·폰·에이전트가 같은 편집을 하고 undo 한 번으로 되돌린다.

그 위에 경계 하나가 더 있다. `concat --mcp`는 창이 켜져 있고 Settings > Automation의 Scripts and apps가 켜져 있으면 창의 서버를 통해(에이전트가 화면의 프로젝트를 덮어쓰지 못하고 내보내기가 사람과 차례를 나눈다), 아니면 창 없이 엔진을 직접 돌린다(headless). 어느 쪽이든 폴더마다 `concat.lock`이 하나의 프로세스만 들게 하고, 에이전트는 지정된 뿌리(home이 기본, `CONCAT_MCP_ROOTS`로 추가) 아래에만 쓰며, 창과 에이전트가 같은 프로젝트를 동시에 여는 것은 거부한다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 크레이트 24개, Rust 418파일 280,581줄, 테스트 2,328개(301파일), 효과 패키지 158개

`src/Cargo.toml`은 워크스페이스 멤버 `crates/*` 24개를 두고, 의존 화살표는 한 방향이다: `concat → concat-speech → concat-host → {export, doc, media} → core`, `export → effects → doc`, `concat-cli → concat-server → concat-api → concat-host`.

| 크레이트 | 파일 | 줄 | 무엇을 하나 |
| :--- | ---: | ---: | :--- |
| `concat` | 78 | 58,842 | Slint 창: 패널·대화상자·프리미티브, `ui/`에 `.slint` 83파일 42,580줄 |
| `concat-host` | 61 | 38,668 | 세션·프로젝트 폴더·미리보기·재생·템플릿·작업 슬롯·CapCut 가져오기·계정(Hub) |
| `concat-doc` | 55 | 38,026 | 문서 모델·명령 73종·검증·변경 집합·undo·파일 형식 |
| `concat-media` | 22 | 20,028 | FFmpeg 링크(디코드·인코드·하드웨어·리더 풀·프리페치·피크) |
| `concat-speech` | 18 | 17,947 | whisper.cpp·Parakeet·Kokoro·Chatterbox·Pocket TTS·음성 분리·보컬 분리·박자 |
| `concat-render` | 11 | 13,665 | 타임라인+시각 → 한 프레임(`plan`·wgpu 합성기·CPU 오라클·전환·업스케일) |
| `concat-text` | 11 | 10,028 | 제목을 픽셀로: 폰트 52파일(37패밀리)·글리프 윤곽·장식·이모지 채색 |
| `concat-api` | 7 | 9,905 | 하나의 디스패처: 요청 44메서드·이벤트 17종·작업·와이어 타입·JSON Schema |
| `concat-export` | 10 | 9,184 | 타임라인 → 파일: `flatten`·오디오 체인·앞읽기 `ahead`·프레임 루프·모니터의 참 프레임 |
| `concat-footage` | 19 | 9,014 | 미디어 사실 저장소와 계획: 샷·사람·일시정지·필러·숏폼 순간·비트 편집·재구도 |
| `concat-effects` | 11 | 8,385 | 효과 패키지 158개(manifest·WGSL·FFmpeg 체인 템플릿·fixtures) |
| `concat-corpus` | 19 | 7,891 | 결정론 골든 코퍼스 52케이스(프레임 코드·쌍대 비교) |
| `concat-vision` | 19 | 7,123 | 컷아웃 마스크·브러시(SlimSAM 스마트 브러시)·얼굴·업스케일·흔들림 보정 |
| `concat-sched` | 16 | 6,533 | 6레인 스케줄러·예산·취소·작업 키·메모리 유지 |
| `concat-core` | 14 | 5,889 | 의존 없는 어휘: 합리수 시간·세대 아레나·프레임·타임라인·애니메이션·리타임 |
| `concat-mcp` | 8 | 3,775 | stdio MCP 서버: 도구 50개·두 프로토콜 세대·압축 타임라인 요약·스키마 절단 |
| `concat-import` | 8 | 3,349 | 이전 Concat 프로젝트를 새 문서로 한 방향 가져오기(노트와 잔여 필드 보존) |
| `concat-mobile` | 7 | 3,348 | Android(Kotlin+Compose) 셸을 위한 UniFFI 엔진 경계·GPU 가드·미리보기 |
| `concat-log` | 9 | 2,794 | 실행당 한 파일 로그(크래시까지 온전)·사람용 콘솔·단계별 계측 |
| `concat-server` | 7 | 2,801 | 소켓의 API: TCP·Unix JSON-RPC 줄·토큰·조절·허브 |
| `concat-worker` | 1 | 1,158 | 위험 작업의 자식 프로세스 계약(`Job`·줄 프로토콜·감시자·`run_here`) |
| `concat-cli` | 3 | 1,093 | `probe`·`render`·`api`·`serve` 명령줄 드라이버 |
| `concat-stretch` | 3 | 787 | 음정을 지키는 시간 늘이기: Bungee 위상 보코더에 클립 시간 값 위치 공급 |
| `concat-infer` | 1 | 348 | 모델 추론 한 곳: 가속기 우선·스레드 수·폴백 고지·로드된 모델 유지 |

- **자동 생성 외 영역**: `src/patches/`에 Skia 렌더러(Skia 저해상도 픽셀 스냅)·`whisper-rs-sys`(ggml 공유 라이브러리·CPU 세대별 커널)·`wgpu-hal`(Vulkan 메모리 게이트)·`wgpu-core`(폴 타임아웃)의 패치 사본 4개, `src/corpus/cases/` 52케이스, `docs/` 30파일(기능 문서 4 + 번역 README 26), UI 로캘 27개(한국어 포함), 효과 카드 133장(`concat/cards/*.jpg`), 모델 매니페스트 `models/manifest.toml` 125항목.
- **테스트**: 워크스페이스에 `#[test]` **2,328개**가 301파일에 있다. `concat-doc`의 맵 벤치마크 예제, `concat-corpus`의 골든 코퍼스, 골든 대조 테스트들이 포함된다.
- **의존성**: `src/Cargo.lock`에 패키지 **784개**. 핵심은 `slint 1.19.1`·`wgpu 30.0.1`·`ort 2.0.0-rc.13`·`whisper-rs 0.16.0`(+`whisper-rs-sys 0.15.0` 핀)·`ffmpeg-the-third 6.0.0+ffmpeg-9.0`·`uniffi 0.32.2`·`schemars 1.2.3`·`serde_json 1.0.151`(float_roundtrip 기능: 저장한 수를 다시 읽으면 같은 수).
- **워크플로 10개**: `ci.yml`(포맷·로캘·모델 검사 + Linux 엔진 테스트·린트·코퍼스·문서 예제 + macOS/Windows 매트릭스), `build-app.yml`(데스크톱 번들), `mobile.yml`(Android), `release.yml`, `nightly.yml`(매일 23:17 UTC main 설치본 빌드·시작만 확인, 게시 안 함), `models.yml`(모델 미러 갱신), `store.yml`, `nix.yml`, `terms.yml`, `ffmpeg-intel-mac.yml`.

### B. 시간과 문서 모델 — 정수 틱·타입 있는 id·공유 B+ 트리·커밋 검사·스냅숏 undo

**시간.** `concat-doc::time`의 한 초는 `TICKS_PER_SECOND = 705_600_000` 틱이다. 속도 $\mathrm{num}/\mathrm{den}$ 프레임/초의 격자에서 프레임 $k$의 시작은 다음이고,

$$
\mathrm{start}(k) = \left\lfloor \frac{k \cdot 705{,}600{,}000 \cdot \mathrm{den}}{\mathrm{num}} \right\rfloor
$$

이름 있는 모든 속도(24·25·30·50·60·120, 그 1000/1001)에서 이 나눗셈은 정확해 프레임 경계가 "거의" 틱인 일이 없고, 2997/100처럼 나누어떨어지지 않는 속도도 같은 규칙으로 격자를 갖되 프레임 길이가 균일하지 않다는 사실을 `Rate::frame_len`이 `None`으로 말한다. 곱한 뒤 나누는 모든 계산은 128비트 중간값으로 음의 무한대 반올림하는 `rescale` 하나를 통과한다.

$$
\mathrm{rescale}(v, a, b) = \left\lfloor \frac{v \cdot a}{b} \right\rfloor
$$

64비트 틱 한 가득(하루)에 속도 분자를 곱하면 64비트를 넘으므로 128비트가 필요하고, 0쪽으로 반올림하면 틱 0의 양쪽에서 같은 칸이 두 번 나와 격자가 기울므로 **아래쪽**으로 반올림한다. 이 수는 `f64`가 모든 정수를 정확히 담는 범위에서 **147일 분량의 타임라인**을 오차 없이 담는다. 정규화 타이밍: `float_roundtrip` 없이 `serde_json`을 쓰면 열두 개 중 하나꼴의 전정밀 수가 마지막 자리 하나 어긋나, 저장했다 여는 사이 컷이 프레임 하나 넘어간다(그래서 워크스페이스가 `serde_json` 기능을 강제한다).

**id와 이름.** id는 문서와 함께 저장되고 절대 되돌아가지 않는 카운터에서 나온 타입 있는 0 아닌 수이며, 파일에는 종류 글자를 붙인 짧은 문자열로 쓴다. 어떤 문서에서도 같은 id가 두 번 쓰이지 않아, "목록 인덱스"가 사라진다. 클립의 자리는 레인과 시작 틱의 절대값이고, 옮기기는 한 항목만 바꾸며, 두 작성자가 id를 말해도 남의 것을 가리킬 수 없다. 항목이 어디 놓였나 하는 질의는 각 스냅숏이 항목에서 파생해 유지하는 색인이 답한다.

**테이블과 undo.** `concat-doc::map::OrdMap`은 참조 카운트 노드의 **B+ 트리**다. 복사는 포인터 하나, 한 복사본을 고치면 뿌리에서 그 항목까지의 노드만 새로 만들고 다른 복사본이 쥐지 않은 노드는 제자리에서 고친다. 설계는 측정으로 정해졌고(`map_bench`, 2026-11-20, Apple M5 10코어 16 GB, rustc 1.93.1, release, 9회 중앙값) 자체 트리가 `rpds` 1.2.1보다 전 구간에서 빨랐다.

| 작업(키 `u64`, 값 64바이트 `Arc`) | 1,000: 자체 | 1,000: `rpds` | 10,000: 자체 | 10,000: `rpds` | 100,000: 자체 | 100,000: `rpds` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 정렬된 항목으로 짓기 | 1.7 us | 119 us | 14 us | 1.7 ms | 135 us | 24.7 ms |
| 순서대로 전부 읽기 | 0.6 us | 3.0 us | 7.3 us | 35 us | 84 us | 348 us |
| 하나 조회 | 12 ns | 8 ns | 18 ns | 20 ns | 25 ns | 79 ns |
| 임의 키 하나 삽입 | 197 ns | 237 ns | 245 ns | 328 ns | 320 ns | 418 ns |
| 하나 치환 | 151 ns | 167 ns | 197 ns | 230 ns | 246 ns | 310 ns |
| 하나 삭제 | 185 ns | 292 ns | 250 ns | 408 ns | 329 ns | 580 ns |
| 1회 편집 뒤 다른 항목 찾기 | 136 ns | 6.9 us | 157 ns | 70 us | 259 ns | 726 us |
| 50회 편집 뒤 다른 항목 찾기 | 1.9 us | 6.8 us | 3.7 us | 69 us | 5.5 us | 735 us |

`Document`는 바꿀 수 없고, `Draft`가 `Schema`(`Model`)의 규칙을 어기면 `commit`이 `Violation`(어느 id의 어느 `Rule`) 전부를 돌려주며 아무것도 바꾸지 않는다. 커밋이 바꾼 것은 전후 문서의 `TableChanges` 비교로만 얻으므로, 검사와 변화 통지는 같은 한 목록을 읽는다. `History`의 `Step`은 "전 문서와 후 문서" 한 쌍에 사람을 위한 라벨·작성자·명령·시각·선택 영역을 곁들인 것이고, undo는 전 문서를 다시 현재로 만들 뿐이다. 규칙 다섯: ① 창이든 에이전트든 한 이력이며 가장 최근 걸 되돌린다 ② 새 변경은 redo를 지운다 ③ 되돌려도 id 카운터는 전진한다(되돌린 단계가 만든 id는 다시 안 나온다) ④ 같은 `Coalesce` 키·같은 작성자·시간 안의 작은 반복은 한 단계로 합치고, 합쳐서 아무것도 안 바뀌면 단계가 사라진다 ⑤ 보기 상태(`carry_view`)는 undo 단계가 아니다. `Budget`(최대 단계 수·바이트)을 넘으면 가장 오래된 되돌릴 수 있는 단계부터 놓고, 마지막 한 단계는 아무리 커도 남긴다.

### C. 명령과 편집 의미론 — 73개 타입 명령, 한 규칙으로 닫히는 컷아웃

편집은 모두 `concat-doc`의 `Command`다(73 변형, 파일별: `clips.rs` 885줄·`mod.rs` 1,714줄·`look.rs` 715줄·`speed.rs` 704줄·`heard.rs` 694줄·`captions.rs` 581줄·`project.rs` 539줄·`place.rs` 363줄·`cut_out.rs` 311줄·`excerpt.rs` 253줄·`consolidation.rs` 153줄·`pieces.rs` 130줄).

| 무리 | 명령 예 | 뜻 |
| :--- | :--- | :--- |
| 미디어·폴더 | `AddMedia`, `RemoveMedia`, `AddFolder`, `MoveToFolder`, `UpdateMediaPath`, `SetMediaBeats` | 미디어 보관함(bin)과 폴더, 결손 파일 치환 |
| 클립·자리 | `AddClip`, `AddClipsInSequence`, `MoveClips`, `MoveClipsToNewTrack`, `TrimClip`, `SplitClips`, `DuplicateClips`, `RemoveClips`, `UpdateClip` | 자리·자르기·복제·삭제 |
| 배치·구성 | `LayPieces`, `MergeClips`, `ConsolidateClips`, `FreezeFrame`, `ReplaceClipMedia`, `DetachAudio`, `ReattachAudio` | 비트 편집 배치·한 파일로 굳히기·정지 화면·소리 떼기 |
| 글·도형·자막 | `AddTextClip`, `AddShapeClip`, `PlaceCaptions`, `EditCaptions`, `SetCaptionLook`, `StyleTextRange`, `ClearTextStyles` | 제목·스티커·자막 배치와 강조 |
| 키·효과·마스크 | `SetClipKey`, `SetEffectKey`, `SetMaskKey`, `ClearClipKeys`, `SetClipCutout`, `SetClipStabilize`, `SetClipVoice`, `AddCutoutStroke`, `SetClipEnhanced` | 키프레임·효과·마스크·컷아웃·보정·음성 강화 |
| 속도·변형 | `SetClipSpeed`, `SetClipSpeedCurve`, `SetClipTransform`, `FrameClip` | 상수 속도·속도 곡선·위치/크기/회전·프레이밍 |
| 레인·타임라인 | `AddTrack`, `RemoveTrack`, `SetTrackFlag`, `AddTimeline`, `ExcerptTimeline`, `RemoveTimeline`, `SetTimelineVideo`, `SetTimelineBackground`, `SetTimelineLinkage`, `RenameTimeline`, `MoveTimeline`, `SelectTimeline`, `SetCover` | 레인과 타임라인, 발췌 타임라인, 연결 이동 |
| 묶음 | `Batch` | 여러 명령을 한 원자적·undo 한 단계로(전부 또는 전무) |

**컷아웃(CutOut)의 한 규칙.** 일시정지·필러 단어·전사에서 지운 문장·"한 시간 중 좋은 1분"처럼 여러 구간 $R_1, \dots, R_n$ 을 빼더라도 **한 번의 편집**이고, 그 뒤의 모든 시각은 "그 앞에서 빠진 시간만큼 뒤로" 간다.

$$
t' = t - \sum_{i} \left| R_i \cap [0, t) \right|
$$

이 함수는 단조(두 순간의 순서를 바꾸지 않는다)라서 옮겨진 어떤 것도 다른 것 위에 착지하지 않는다 — 컷 다섯이든 쉰 개든 제목이 자기 단어 옆에 붙는다. 같은 편집에서: 지정된 클립은 잘리고(남는 첫 조각이 id를 유지, 다 빠지면 사라짐) 떨어진 소리도 함께, 레인의 뒤 항목은 뒤로, 연결 이동이 켜져 있고 메인 레인이 포함되면 다른 레인의 클립은 꼬리에서 같은 만큼 짧아지거나 완전히 빠진 구간이면 함께 사라지며, 구간에 걸친 자막은 빠진 말을 잃고 나머지 말에 맞춰 다시 시간이 잡힌다.

**들었던 자막(`heard`).** 클립이 말한 순간에서 배치된 자막은 클립의 원본 틱 범위를 이름으로 가진다. 모든 명령 뒤 같은 단계 안에서 한 패스가 자막을 제 말이 지금 재생되는 곳에 다시 놓는다: 클립이 옮겨지면 자막도, 트림이 문장을 가르면 단어와 함께 가르고, 보이지 않게 된 말은 클립 안 `unheard`에 숨겼다가 다시 보이면 되살리며, 변속(상수·곡선)이면 클립의 시간 사상으로 다시 타이밍, 분할이면 가운데를 재생하는 쪽이 가져가고, 클립이 사라지면 같은 단계에 자막도 간다. 사람이 자막 자체를 옮기거나 자른 경우에만 손배치로 바뀐다.

**발췌와 굳히기.** `ExcerptTimeline`은 원본을 건드리지 않고 구간의 재생물을 같은 모양 레인의 새 타임라인으로 복사하며, 화면 모양이 다르면 원 프레임을 채운 그림은 새 프레임을 채우고 손배치는 그대로 둔다. `ConsolidateClips`는 선택을 한 파일로 렌더해 되돌리는 규칙(`consolidation.rs`)으로, 영상 클립만·한 레인·겹침 없음·떨어진 소리 없음·구간 안에서 빠진 클립 없음·아래에 보이는 것 없음·들고 나는 컷의 전환 없음을 요구한다.

**속도와 애니메이션의 상대 단위.** 클립의 시간 사상은 내용 시간 → 원본 시간이다. 속도 곡선은 클립 타임라인 길이의 비율 $x \in [0,1]$ 위의 점 $(x, v)$ 이고 점 사이는 직선 또는 접선이 있으면 **삼원 에르미트**로 달리며, 어느 지점의 속도·변화율·그 아래 넓이(그때까지 소비한 원본)가 모두 닫힌 형태로 계산되어 프레임마다 이진 탐색과 몇 번의 곱셈만 든다. 굽은 곡선은 자기 구간마다 8조각의 위치 키로 정확히 맞추고 그 키들이 재생되며, 시간 사상은 그 곡선 그래프를 옆에 보존해 속도 패널에 돌려준다. 키프레임 애니메이션(`concat-core::animate`)도 클립 길이의 비율 위치에, 클립 자기 값에 대한 **상대값**(스케일 배율·오프셋 더하기·불투명도 배율)을 두어 같은 애니메이션이 어느 클립에서도 같은 운동을 하고 프리셋이 클립의 자리를 몰라도 된다.

### D. 스케줄러 — 6레인, 기계에서 계산하는 예산, 타입 있는 취소와 실패 기억

`concat-sched`가 창의 스레드와 믹서를 뺀 모든 작업을 지난다. 레인은 긴급한 순으로 Frame → Save → Foreground → Prefetch → Background → Io 여섯이고, 사운드는 실시간 믹서 스레드라 스케줄하지 않는다. `Budget::for_machine`이 코어 $C$와 GiB $G$의 순함수로 수를 정한다. 공유 풀은 $\mathrm{pool} = \max(1, C - 1)$이고,

| 레인 | 스레드 | 코어 예약 | 비고 |
| :--- | :--- | ---: | :--- |
| Frame | 2 | – | 화면의 프레임, 무엇도 그 위에 앉지 않는다 |
| Save | 1 | – | 저장만 이 스레드를 쓴다 |
| Foreground | $\min(\mathrm{clamp}(\lfloor C/4 \rfloor, 1, 4), \max(1, \lfloor G/8 \rfloor))$ | 0 | 사람이 기다리는 내보내기·병합 |
| Prefetch | $\mathrm{clamp}(\lfloor C/2 \rfloor, 2, 8)$ | $C \ge 32$면 2, $C \ge 8$이면 1, 아니면 0 | 재생 헤드 앞 디코드·필름스트립·파형 |
| Background | $\min(\mathrm{clamp}(\lfloor C/2 \rfloor, 1, 6), \max(1, \lfloor G/4 \rfloor))$ | $C \ge 16$이면 1, 아니면 0 | 컷아웃·보정·자막·박자·프록시 |
| Io | $\mathrm{clamp}(C, 2, 8)$ | – | 파일·네트워크(디스크 대기) |

레인 $L$이 풀에서 누릴 수 있는 몫은 $\mathrm{entitlement}(L) = \mathrm{pool} - \sum_{L' > L} \mathrm{reserve}(L')$ 이다. 예약 합은 풀−1을 넘지 못하게 높은 레인부터 먼저 잡고, 동시에 계산할 수 있는 최대는 $\mathrm{peak} = \mathrm{pool} + 2$(Frame의 둘)다. 나머지 네 가지 불변식: 작업은 `JobKey`로 같은 일을 식별해 두 번째 요청을 `Coalesce` 규칙(합치기·거절·최신으로 대체 등)으로 처리하고, `Owner`(열린 프로젝트)가 닫히면 `cancel_owner`가 소유 작업을 모두 취소하고 멈출 때까지 기다릴 수 있으며, `Job::input`이 파일 경로·크기·수정 시각·방법 버전을 담은 `InputKey`를 만들어 그 입력에서 실패한 사실을 기억했기에 다음 편집이 같은 분석을 다시 시작하지 않는다(`Outcome::FailedBefore`), 취소는 문구 매칭이 아니라 `CancelToken`·`CancelReason`·`Outcome::Cancelled`라는 자기 종결이다. `Kept`(메모리 유지)는 예산 안에서만 붙들고, 결측 GPU·실패한 취소에도 패닉하지 않는다.

### E. 렌더·내보내기·미디어 IO — 계획과 합성의 분리, GPU/CPU 바이트 대조, 플랫폼 인코더

- **계획(`concat-render::plan`)**: "이 순간 화면에 무엇이 어디서 얼마나 강하게 보이나"를 픽셀·IO 없이 순수 함수로 답한다. CPU와 GPU 백엔드가 같은 계획을 받고, 실행기가 디코드한 그림을 채워 `FramePlan`을 완성한다. 합성기는 계획만 받아 그린다.
- **wgpu 합성기**: 레이어를 텍스처로 올려 변환된 쿼드로 오프스크린 타깃에 그리고, 반환하거나 창의 텍스처로 넘긴다. 모든 그리기는 반정밀도(`Rgba16Float`)의 **확장 선형 Rec.709**(1.0 = SDR 흰색 = 203 nit)에서 하고, 업로드 때 GPU에서 변환하고 마지막에 한 번 `resolve`한다(SDR 타임라인은 그대로, HDR 타임라인을 SDR 화면에 그릴 때는 BT.2390 롤오프; HDR 클립은 SDR 타임라인에선 업로드 때 SDR로 맞추고 HDR 타임라인에선 흰색 위의 빛을 유지). 반정밀도 타깃이 없는 OpenGL ES 기기는 8비트 sRGB 폴백, GPU가 전혀 없으면 `None`이지 패닉이 아니다. **CPU 합성기는 GPU의 오라클**로 바이트를 대조하는 패리티 스위트가 있고, 미리보기의 마지막 계단이기도 하다.
- **장치 사다리(`ladder`)**: 미리보기는 어댑터 목록을 차례로 열고, 장치가 잃어지면 놓은 뒤 다시 연다(D3D12는 어댑터당 프로세스에 하나를 열어, 죽은 장치를 쥔 채로는 다음 요청이 모두 거절되어 미리보기가 검게 남던 #709 수정). 같은 계단을 한 번 더 시도하고, 두 번 죽은 어댑터는 다시 쓰지 않으며, 마지막 아래는 CPU가 효과를 빼고 그린다.
- **내보내기(`concat-export`)**: `flatten`이 문서(틱·내용 시간 키·효과 id·마스크)를 렌더러의 말(초·클립 비율 키·패키지 링크)로 **한 곳에서** 옮겨 저장과 그림이 갈라지지 않게 하고, 전환 의미는 여기서 겹침·불투명도 램프·페이드 필터로 풀린다. `ahead`는 박자 맞춘 클립의 달리기(run)마다 자기 스레드 디코더와 유한 큐로 몇 프레임 앞을 읽고, run이 시작하기 직전에 열어 컷에서 멈추지 않게 한다. 그림은 프레임별 GPU 합성(CPU 폴백), 소리는 엔진이 계획한 **하나의 FFmpeg 필터그래프로 한 패스**에 믹스한다.
- **코덱**: `VideoCodec::ALL`은 H.264·HEVC·AV1·ProRes 4444(`.mov`, 알파)·VP9 알파(`.webm`, 8비트) 다섯이고 내부에 Mpeg4 계열 이름도 받는다. 형식은 H.264/HEVC/AV1은 `.mp4`, ProRes는 `.mov`, VP9 알파는 `.webm`이다. `KEEP_CRF = 8`. H.264·HEVC는 **플랫폼 인코더만** 쓴다: macOS `h264_videotoolbox`, Windows `h264_mf`(뒤에 `libopenh264`), Linux 하드웨어 있으면 `h264_nvenc`·`h264_qsv`·`h264_amf` 아니면 `libopenh264`, Android `h264_mediacodec`. ProRes는 FFmpeg `prores_ks`(CPU), AV1은 SVT-AV1(CPU) 또는 GPU 인코더, VP9는 libvpx(데스크톱 빌드에 링크; Android 없음).
- **하드웨어 디코드(`concat-media::hardware`)**: `HwPolicy::Preference`가 프로세스 전역 설정을 따르고, 스트림마다 하드웨어가 더 빠를 때만(`hardware_wins`) 고른다(8비트 H.264는 CPU가 더 빠르거나 같아 쓰지 않는다). 장치는 macOS VideoToolbox, Windows D3D11VA, Android MediaCodec(별도 문: `h264_mediacodec`류를 이름으로 열고 메모리로 돌려줌, 동시 리더 수 상한 `MEDIACODEC_READERS`). **Linux VAAPI는 기본으로 절대 고르지 않고 이름으로만** — Intel i915에서 GPU를 재부팅까지 멈춘 #70 때문이다. 실패하면 조용히 소프트웨어로 돌아가고, 디코드된 프레임은 아직 CPU로 복사된다(macOS IOSurface 제로카피는 후속 과제).
- **리더 풀과 프리페치(`pool`·`prefetch`)**: 임의의 (파일, 시각)을 묻는 스크러빙을 위해 (파일, 레벨)마다 리더 최대 3개를 데워 두고 요청이 바로 앞이면 앞으로 굴리며, 아니면 새 리더를 열거나 가장 차가운 리더를 프레임 정확하게 시크한다(링크 디코더의 실제 타임스탬프 안내). 앞에는 바이트 예산 LRU 소스 프레임 캐시(파일·레벨·프레임 인덱스 키; 크롭·효과 체인은 키 밖이라 노브를 돌려도 디코드가 아니라 필터 한 번), 그 앞에 `Prefetcher`가 재생 헤드 앞을 가까운 순으로 디코드하고 지나간 요청은 버린다. 필름스트립·썸네일·파형·프록시도 같은 워커의 낮은 우선순위로 가고, 늘 한 워커는 낮은 우선순위에서 비워 둔다.
- **효과 패키지(`concat-effects`)**: 효과 하나는 폴더다. `effect.toml`이 id·파라미터(키·라벨·min·max·default·step·unit)·백엔드 하나를 선언하고 `fixtures.toml`이 산출을 고정한다. 내장 158개는 바이너리에 컴파일되고, 사용자 패키지는 런타임 폴더에서 읽는다. **포맷 2**부터 그림을 그리는 패키지는 WGSL 셰이더 하나이고 합성기의 선형 작업 공간을 그대로 샘플링하며, `fixtures.toml`이 문자열이 아니라 **색을 고정**(`[[probe]]`: 들어온 색 → 나온 색, GPU에서 검사)한다. 오디오는 여전히 FFmpeg 필터 체인 템플릿이다. 분포: `effect` 47·`filter` 57·`transition` 29(비주얼 133) + `audio` 25 = 158. 문서는 아무것도 모른다 — 클립은 `{ id, params, enabled }`만 저장하고 카탈로그에 없는 id는 렌더 때 건너뛴다.
- **제목(`concat-text`)**: 글리프를 윤곽으로 만들어 프레임 크기의 투명 캔버스에 칠하고(캔버스가 프레임이면 정확히 1배로 맞춰져 리샘플링 없음), 잉크가 가장자리를 넘으면 양쪽을 같은 여백으로 키워 중심을 유지한다(`Rendered::overscan`). 크기는 프레임 높이의 비율이라 720p와 4K에서 같은 모양이고, 색 이모지는 자기 색으로 단어 위에 그린다. 동봉 폰트는 52파일 37패밀리(Inter·Montserrat·Bebas Neue·Anton·Pacifico 등 라틴 표시 폰트와 아랍·벵골·CJK·데바나가리·히브리·태국 문자용 Noto 서브셋).
- **미디어 스트레치(`concat-stretch`)**: 소리를 10 ms 안팎 알갱이로 잘라 Bungee 위상 보코더(third_party)로 놓되, 출력 프레임 $k$가 가져올 원본 프레임을 클립의 시간 사상이 알려 준다. 윈도 기반 늘이기는 드럼 타격을 창 하나만큼 일찍 놓지만 이 방식은 1 ms 안으로 테스트가 고정하며, 인점 앞·아웃점 뒤의 알갱이는 그쪽에서 침묵을 들어 컷은 컷으로 남는다.

### F. 미디어 사실과 알고리즘 — 샷·사람·재구도·일시정지·필러·숏폼 순간·자막 DP·음성

`concat-footage`의 세 층은 **사실**(파일 고유 초로 말하며 타임라인을 모른다), **저장소**(파일 키로 보관, 한 번 찾으면 같은 녹화의 어떤 클립·어떤 속도·다음 주 프로젝트가 다시 읽는다), **계획**(사실과 클립을 읽어 무엇을 자를지 파일 초로 말하고 `edits`가 문서 명령 하나로 바꾼다)이다. 찾기는 느리니 워커로, 읽기와 계획은 슬라이더를 끌며 따라갈 만큼 가볍다.

- **샷 경계(`shots`)**: 프레임만으로 128픽셀 폭에서 순수 산술로 찾고 모델은 쓰지 않는다. 각 프레임을 자기 밝기·대비로 정규화해 비교(플래시·페이드·노출 변화를 걷어 냄; 대비가 없을 만큼 어두운 구간은 비교하지 않고 페이드/블랙으로 봄), 카메라 운동을 굵게→곱게 먼저 찾고 블록마다 카메라가 놓은 자리 근처에서 자기를 찾게 함(가운데 블록의 답만 세어 화면 3분의 1을 가린 행인이 컷을 만들지 않음), 변화가 앞뒤 프레임에서 튀고 **머물러야** 컷(플래시·손이 렌즈를 지나가는 한 프레임은 아님), 디졸브는 양쪽 창에서 가운데 프레임이 끝들의 평균이 되는 성질로 검출. 같은 패스에서 샷마다 카메라 운동·피사체 운동·밝기·선명도를 남긴다.
- **사람(`people`)**: 1초에 몇 번 프레임을 `Finder`에 넘겨 몸 상자·머리 상자(그림 비율)와 확신도를 받는다. 샷 동안 같은 사람이 한 번호를 유지하고 컷에서 모두 잊는다(얼굴을 모른다). 기본 `Onlooker`는 다운로드 없이 얼굴을 먼저 보고, 얼굴이 없으면(등 돌림·헬멧) 앱에 컴파일된 사람 마스크(`Silhouettes`)를 모양으로 읽는다 — 패치마다 사람 하나 또는 여럿, 머리의 함몰로 가르고 머리는 패치 꼭대기부터 어깨가 넓어지는 곳까지. 아무도 없으면 움직임과 디테일의 위치를 관심으로 남긴다. 샷과 같은 패스에서 단 한 번 디코드한다.
- **재구도(`reframe`)**: 한 모양 그림을 다른 모양 프레임에 보여 줄 때(가로→세로, 세로→정사각) 가장 큰 같은 모양 크롭이 한 축으로만 움직이며, 카메라 오퍼레이터처럼 계획한다: 샷마다 따로, 컷에서만 점프할 수 있음, 샷 전체에 누가 가장 많이·크게 프레이밍될지 정하고 둘이 들어가면 옆에 둠, 머리가 편안한 가운데 안에 있으면 정지하고 작은 보정은 안 함, 꼭 따라가야 하면 조금 전에 시작해 조금 뒤에 끝나는 한 번의 완만한 활공(최고 속도 `FASTEST = 1.0`·최대 가속 `SHARPEST = 1.5`·최단 활공 `0.5`초·편안 구역 `COMFORT = 0.3`·최소 이동 `LEAST_MOVE = 0.15`·짧은 샷 `1.5`초·머리 여유 `HEADROOM = 0.4`·두 명 궁합 `FIT = 0.9`/`FIT_MOSTLY = 0.8`·사라짐 `GONE = 1.5`초·정지 판정 `STEADY = 5`/`STEADY_WANDERING = 9`프레임), 프레이밍 안 한 머리를 가로지르지 않게 경계를 머리 옆으로. 계획은 몇 개의 정지점과 베지어 활공이라 클립 위치 키 몇 개의 명령 하나로 바뀌고 undo 한 번에 돌아간다.
- **일시정지(`pauses`)**: 음량만으로 자르면 사용자가 모를 데시벨을 물어야 한다. 여기서는 음성 감지기(Silero VAD)가 말한 곳을, 녹화 자체가 자기 말의 음량을 정하게 해 "조용함"을 **말하는 사람 기준**으로 잰다: 말 음량보다 `UNDER = 12` dB 아래가 일시정지이며, 0.2초 이상 이어지는 비말 소리(웃음·문·박수)는 들을 만한 것으로 남긴다(`HEARD = 0.2`). 경계 여유 `TOUCHES = 0.08`, 자를 가치 `LEAST = 0.08`, 기본 `shortest = 0.6`초·`keep = 0.12`초. 같은 설정이 속삭임과 외침을 모두 자른다.
- **필러(`fillers`)**: 인식기는 대개 "um" 같은 것을 남기지 않아 단어 목록만으론 거의 못 찾는다. 음성 감지기는 거기서 누군가 말했다고 들었는데 글이 없다는 **둘을 함께** 본다: 22개 망설임 낱말(`um`·`uh`·`hmm`·`ээ` 등 어느 언어에서도 단어가 아닌 철자만), 6개 언어의 습관 구("you know"·"i mean"·"basically"·"du coup"·"sozusagen"·"cioè" 등; 뜻도 있어 사람에게 맡김), 글 없는 소리는 0.3–1.2초일 때만(그보다 짧으면 단어 가장자리, 길면 인식기가 놓친 문장), 즉석 반복은 `AT_ONCE = 0.8`초 안에만.
- **숏폼 순간(`moments`)**: 보지 못한 사람이 첫 단어부터 따라오고 한 문장 안에 알고 싶어지며 생각이 끝나는 곳에서 놓여야 하므로 순간은 **온전한 문장**이고 다음으로 무게를 잰다.

$$
w(m) = \mathrm{opens} + 0.8 \cdot \mathrm{turnIn} + 0.8 \cdot \mathrm{turnOut} - 0.8 \cdot \mathrm{strays} + 0.6 \cdot \mathrm{lands} + 0.5 \cdot \mathrm{lively} + 0.2 \cdot \mathrm{laughs} + 0.6 \left( \frac{\mathrm{spoken}}{\mathrm{long}} - 1 \right)
$$

$\mathrm{opens} = o_1 + 0.4 \cdot o_2 - \mathrm{leans}$ (첫 문장이 여는 점수 $o_1$, 둘째 0.4배, "and"·"he"처럼 앞에 기대는 시작이면 −1), `turnIn`·`turnOut`은 경계 앞뒤 `AROUND = 60` 단어를 비교해 주제가 바뀌는지(언어 무관한 어휘 겹침), `strays`는 안에 흩어진 문장, `lands`는 마침표와 숨 또는 웃음(`LAUGH = 0.5`)·박수, `lively`는 말 음량 중앙값보다 큰 정도와 기복, `laughs`는 웃음 수, 마지막 항은 길이 대비 말한 양. 문장 끝은 문장 부호 9종(`. ! ? … 。 ？ ！ ؟ ।`)과 `PAUSE = 1.0`초 침묵, 쉼표 정지 `STOP = 0.4`초와 최대 `LONGEST = 45` 단어, 경계 여유 `LEAD = 0.12`·`TAIL = 0.35`초, 제목은 첫 `TITLE = 9` 단어. 목록은 길이를 바꾸는 대로 즉시 다시 계산되며, **제안·순위만 하고 사람이 고른다.**
- **비트 편집(`beat_edit`)**: 노래에 맞춰 클립 더미를 얹되 클립 순서(이야기)는 유지하고 길이에 비례해 화면 시간을 나눈다. 여러 박자를 받은 클립은 클립 곳곳의 조각으로 보여 변화가 박마다 움직이며, 공간이 없는 클립은 `PACE = 0.8`로 길이를 줄이되 버리지 않고 남은 뒤에 온전히 잇는다.
- **박자(`speech::beats`)**: Beat This!의 작은 모델(Foscarin·Schlüter·Widmer, ISMIR 2024; 코드·가중치 MIT)을 opset 17, 임의 길이 시간축 ONNX로 우리가 변환해 앱에 실었다(10 MB). 모델 자신의 특징을 그대로 재현: 22,050 Hz 모노, 1024탭 주기 Hann STFT를 441샘플마다(50프레임/초), 반사 경계로 중심, $\sqrt{1024}$로 나눈 크기, 30 Hz–11 kHz 128 Slaney 멜, 대역 정규화 없음, $\ln(1 + 1000x)$ — torchaudio와 1e-4까지 맞음을 테스트로 고정. 창(겹침 `BORDER`)으로 듣고, 활성화가 ±3프레임 최대이고 반올림 확률 이상인 프레임을 박으로, 인접한 것은 가운데로 합친 뒤 이웃 세 점의 포물선으로 프레임 사이에 놓는다(프레임 20 ms는 60 fps 컷엔 굵으므로). 다운비트는 다운비트 피크에 가장 가까운 박. **GTZAN 박 F1 88.8**(같은 계열 온셋 추적기는 20점가량 아래).
- **자막 줄바꿈(`speech::words`)**: 단어마다 시작·끝·텍스트·확신도·키워드가 있고, 문장 끝·`PAUSE = 0.4`초 침묵·레이아웃 만석에서만 자막이 끊긴다(단어 안은 절대 안 됨). 구절 하나를 화면으로 나누는 것은 **동적 계획법**이다. 레이아웃이 정한 줄 수 안에 최소 화면 수로 담고, 그 화면 수 안에서 비용 최소를 고른다.

$$
C(j) = \min_{0 \le i < j} \left( C(i) + L(i, j)^2 - 300 \cdot \mathrm{comma}(i) + 10^6 \cdot \mathrm{lean}(i) \right)
$$

$L(i,j)$는 $i$번째부터 $j-1$번째까지 화면의 문자 수(길이의 제곱 합이라 균등 분할에서 최소), `comma(i)`는 $i$에서 쉼표로 끊는 것(최대 약 5자 대 27자만큼 불균등을 이겨도 좋다), `lean(i)`는 "a·the·of·…"처럼 뒤 단어에 기대는 말 뒤에서 끊는 것(어떤 균등함보다 비싸 다른 컷이 없을 때만). 기대는 말 목록은 6개 언어(영·스·포·프·독·이)로 두고 spoken 언어를 모르므로 모든 목록을 읽되, 한 언어에서 온전한 낱말인 것은 다른 목록에서 뺐다. 화면 안 줄바꿈도 같은 비용으로 균등히 나눈다. 마지막에 자막 끝을 다음 자막 시작 직전(0.4초 안)까지 늘려 침묵 위에 앉지 않게 한다.
- **전사(`speech::transcribe`)**: whisper.cpp를 `whisper-rs` 0.16으로 인프로세스에서 돌리고(Mac은 Metal; Intel Mac GPU는 일부러 안 씀), 모델은 처음 쓸 때 Hugging Face의 공식 `ggerganov/whisper.cpp` 변환에서 받는다. 표는 **small 이하** 여섯(`tiny.en`·`tiny`·`base.en`·`base`·`small.en`·`small`, 대략 77.7 MB·77.7 MB·148.0 MB·148.0 MB·487.6 MB·487.6 MB): medium(1.5 GB, CPU 분당 1분)은 기능의 목적과 반대라 넣지 않았다. 디코더가 클립 창을 16 kHz 모노로 넘기고, Silero VAD가 말한 곳만 이어 붙여 whisper에 준다(침묵·음악에서 지어낸 말 방지). 말만큼 컸던 소리를 버린 답(버린 소리 총량이 남긴 것보다 크면 `Doubt`)은 받지 않고 전체를 다시 듣는다. 여분 언어는 듣고 고르되 한 번 정하면 실행 내내 고정, 확신 없는 침묵 위 문장·반복 문구는 뺀다. 선택 기능 **Parakeet TDT 0.6B v3**(NVIDIA, CC BY 4.0, k2-fsa int8 ONNX)는 영어+유럽 24개 언어를 문장부호·대문자·단어 시각과 함께 더 빠르게: 자체 멜(프리에머시스 0.97, 25 ms 대칭 Hann을 10 ms마다, 중심 512점 FFT, 128 Slaney 멜, $\ln(x + 2^{-24})$, 클립 전체 정규화), 인코더(10 ms마다 128특징 → 80 ms마다 1024), 탐욕 TDT 디코딩, SentencePiece `▁`로 단어 합치기.
- **음성 합성·분리(`speech::tts`·`kokoro`·`chatterbox`·`pocket`·`isolate`·`vocals`)**:
  - **Kokoro-82M v1.0**(Apache-2.0, ONNX 전체 정밀도, 목소리 54개·8개 언어): 음소 변환(숫자·날짜·돈을 말로, 영어는 US/UK 발음 사전 2개 + 규칙, 스·이·포·힌디는 규칙)부터, 문장·절 경계로 `MAX_TOKENS` 이하·수십 이상 조각으로 나눠(짧은 조각은 이웃에 붙임) 합성, 24 kHz. CPU에서만 돈다(CoreML이 무한 차원 그래프를 못 컴파일); 반정밀도 판(합이 넘쳐 문장이 침묵이 됨)과 8비트 판(ARM에서 3배 느림)은 시험 후 버렸다.
  - **Chatterbox Turbo**(Resemble AI, MIT, 양자화 ONNX 9파일 >1 GB): 음성 인코더·텍스트 임베딩·KV 캐시 LM·디코더 네 망으로 몇 초 녹음의 목소리를 읽는다. `[laugh]`·`[chuckle]`·`[sigh]` 태그를 소리로 읽고, 내장 목소리는 없으며 모두 녹음이다. 원본 파이썬판이 붙이는 워터마크 단계는 ONNX 경로에 없고 여기서도 넣지 않는다. Android는 폰 자체 TTS를 쓴다.
  - **Pocket TTS**(Kyutai, CC-BY-4.0, 1억 파라미터, 언어별 번들 5종 영·독·스·이·포): 음성 인코더·텍스트 조건기·LM(12.5프레임/초)·플로(한 번의 오일러 단계로 32수)·디코더, 24 kHz. 커뮤니티 ONNX export의 `bundle.json`을 읽어 상태 모양을 하드코딩하지 않는다.
  - **DeepFilterNet 3**(MIT/Apache, 2M 가중치) 말소리 강화: 48 kHz 960점 Vorbis창 STFT·480 홉·ERB 대역 에너지와 저역 스펙트럼을 실행 평균으로 정규화하는 특징, 세 ONNX 그래프. 한 코어 M5에서 실시간의 100배, 파일을 청크로 나눠 코어마다 한 청크(GRU 상태 때문에 1초 먼저 시작해 버리고, 특징 실행 평균은 파일 전체 1패스에서 정확히 이월) — 한 패스와 **57 dB** 차이.
  - **Spleeter 2-stem**(Deezer, MIT, sherpa-onnx fp16 export, stems 19.7 MB×2): 두 U-Net이 44.1 kHz 4096점 STFT 저역 1024빈(11 kHz까지)의 크기를 답하고 비율 마스크로 합침. 한 코어 M5에서 실시간의 60배. 보컬은 노래 스펙트럼×마스크, 나머지는 노래−보컬이라 둘이 합쳐지면 원곡이고 11 kHz 위는 잃지 않게 나머지에 남긴다. 512프레임 블록, 448 답·64 겹침 페이드.
- **시각 모델(`concat-vision`)**: 다운로드 모델 7종은 모두 자체 미러(`models-v1` 태그) 우선·Hugging Face/저장소 업스트림은 두 번째 시도이며 SHA-256 없는 다운로드는 거절한다. 앱 안에는 작은 사람 모델과 얼굴 모델이 컴파일되어 있어 다운로드 없이도 컷아웃·사람 추적이 된다.

| 모델 | 파일 | 크기 | 라이선스 | 쓰임 |
| :--- | :--- | ---: | :--- | :--- |
| RVM MobileNetV3 | `rvm-mobilenetv3.onnx` | 14.98 MB | GPL-3.0 | 사람 매팅(프레임 간 상태, 진짜 알파 가장자리) |
| IS-Net(DIS) | `isnet-general-use.onnx` | 178.65 MB | Apache-2.0 | 그림 속 "그 한 가지" 객체 컷아웃 |
| SlimSAM 인코더 | `slimsam-77-encoder.onnx` | 23.28 MB | Apache-2.0 | 스마트 브러시: 그림 → 임베딩 |
| SlimSAM 프롬프트·마스크 디코더 | `slimsam-77-decoder.onnx` | 16.56 MB | Apache-2.0 | 브러시 아래 것의 마스크 |
| Real-ESRGAN compact | `realesr-general-x4v3.onnx` | 4.87 MB | BSD-3-Clause | Enhance 4배 업스케일(노이즈·압축 제거) |
| Spleeter vocals | `spleeter-2stems-vocals.fp16.onnx` | 19.68 MB | MIT | 노래에서 보컬 |
| Spleeter accompaniment | `spleeter-2stems-accompaniment.fp16.onnx` | 19.68 MB | MIT | 노래에서 반주 |

마스크는 8비트 확률 그림이고 위치는 원본 그림의 비율($(0,0)$이 좌상단)이며, 미디어 파일과 원본 시각으로 키를 잡아 프로젝트 폴더에 캐시해 편집과 함께 이동한다. 렌더러는 마스크를 읽기만 하고 추론하지 않는다(호스트가 추론해 마스크를 씀). Enhance는 ONNX의 CPU 실행이 1080p 한 프레임 약 27초였기에 **자체 WGSL 컴퓨트 셰이더**로 3×3 합성곱+PReLU 9탭을 각각 한 디스패치로 돌리고(업스케일러 전용 장치라 창 장치를 오래 붙들지 않음) 픽셀 셔플로 입력을 키워 더해 ONNX 모델과 정확히 같은 답을 낸다. 흔들림 보정은 모델이 아니라 코너 추적 순수 산술이다.

### G. 에이전트 접근면 — API 44메서드·MCP 50도구·두 프로토콜 세대·창/헤드리스 이중 뒷문

- **API(`concat-api`)**: 요청 타입 `Request` 44 메서드(version 1·프로젝트 8·편집 3·미디어 2·카탈로그 1·템플릿 3·내보내기 3·자막 7·미디어 파생 2·커버 1·클립 경계 1·도형 1·모델 3·음성 2·클립 반전 4·반전 취소 1·미리보기 1)와 이벤트 17종(내보내기·자막·모델·음성·반전 각 progress/done/failed + 컷아웃·보정 progress·`type`). 오류는 JSON-RPC 번호 + API 이름(`parse`·`invalid`·`notOpen`·`notFound`·`refused`·`busy`·`cancelled`·`failed`·`unauthorized`). `version`의 `capabilities`가 제공 전송(`events`·`json-rpc`·`unix-socket`·`gpu`)을 먼저 알린다. 긴 작업(내보내기 등)은 스레드에서 이름을 즉시 돌려주고 이벤트로 알린다. API의 JSON Schema(`concatapp.com/concat-api.schema.json`)는 `concat-api` 빌드가 규약 테스트와 함께 생성한다.
- **MCP 서버(`concat-mcp`, `concat --mcp`)**: 50도구. 모든 도구는 결국 API 요청 하나이고(`Action::Method`·`Action::Command`·합성 5종), 인자 스키마는 `schemars`가 API 타입에서 잘라 낸 것이라 엔진과 같은 한계·설명을 싣는다.

| 영역 | 도구 |
| :--- | :--- |
| 프로젝트 | `project_list`·`project_create`·`project_open`·`project_save`·`project_close`·`project_set_video` |
| 읽기 | `timeline_read`(레인·클립·미디어·id 압축 요약)·`project_get`·`concat_version` |
| 미디어 | `media_probe`·`media_import` |
| 편집 | `clip_add`·`clips_add_sequence`·`clip_trim`·`clips_split`·`clips_move`·`clips_move_to_new_lane`·`clips_remove`·`clip_update`·`clip_transform`·`clip_speed`·`clip_frame`·`track_add`·`timeline_linkage` |
| 그림 | `clip_masks`·`mask_key_set`·`clip_stabilize`·`timeline_background` |
| 제목·자막 | `title_add`·`shapes_list`·`title_style_words`·`title_clear_word_styles`·`captions_add` |
| 키·효과 | `keyframe_set`·`keyframe_clear`·`effects_list`·`effect_layer_add`·`effect_key_set` |
| 그 밖 | `edit_apply`(임의 명령·배치 한 단계)·`edit_undo`·`edit_redo` |
| 템플릿 | `template_list`·`template_instantiate` |
| 내보내기 | `export_start`·`export_status`·`export_wait`(250 ms 폴링, 기본 60초·최대 600초, 5단계 진척 가중)·`export_cancel` |
| 보기 | `preview_frame`(합성 프레임 이미지, 기본 긴 변 1280)·`project_cover`·`clips_bounds` |

  도구 이름은 계약이다("추가만 하고 이름을 바꾸지 않으며 제거하면 서버 버전 상승"). 각 도구는 `read_only`·`destructive`·`idempotent` 표지를 가진다. 프로토콜은 **두 세대**를 같은 서버가 서빙한다: 옛 클라이언트(2025-11-25·2025-06-18·2025-03-26·2024-11-05)는 `initialize` 핸드셰이크, 새 클라이언트(2026-07-28)는 핸드셰이크 없이 요청마다 `params._meta`에 프로토콜 버전을 싣고 `server/discover`로 서버를 읽는다(모르는 버전은 `UnsupportedProtocolVersion`으로 거절). stdio의 줄 단위 JSON-RPC 2.0 위에서 `ping`·`tools/list`·`tools/call`·진척 알림·`notifications/cancelled`를 지원하고, 요청은 한 번에 하나씩 차례로 돌되 리더 스레드가 줄을 계속 받아 긴 `export_wait` 중에도 `ping`과 취소를 듣는다. `export_wait`의 진척은 컷아웃·보정 분석 → 렌더링(또는 하드웨어 인코더가 멈춘 뒤 소프트웨어 재시도) → 오디오 믹스 → 먹싱 다섯 자리를 각 1/5씩 나눠 센다.
- **도달 방식**: `--mcp auto`(기본)는 창이 Settings > Automation > Scripts and apps를 켜 두고 서버 자리와 토큰을 Concat 설정 폴더의 `automation.json`(본인만 읽기)에 쓴 것이 있으면 **창을 통해**(`window`), 없으면 **혼자**(`headless`) 엔진을 돌린다. `--mcp window`는 창이 없으면 실패하고 `--mcp headless`는 강제한다. 다른 곳의 서버에 닿으려면 클라이언트 `env`에 `CONCAT_API_ADDRESS`(예 `127.0.0.1:7420`)와 `CONCAT_API_TOKEN`. 편집은 창과 같이 `project_save` 전까지 메모리에 있고, 시각은 초, 키프레임 위치는 클립 비율 0–1, 크기·오프셋은 프레임 비율이다. **창에서 보고 있는 프로젝트를 에이전트가 곁에서 편집하는 live mode는 아직 없다(#337).**

### H. 보안 경계 — 폴더 잠금·토큰·줄 상한·쓰기 뿌리

| 경계 | 규칙(실측 상수) |
| :--- | :--- |
| 폴더 잠금(`concat-host::lock`) | 프로젝트 폴더의 `concat.lock`에 OS 배타 잠금(`flock`/`LockFileEx`), 프로세스 id·역할·시작 시각 기록. 프로세스가 죽으면 OS가 놓아 다음 열기가 인수(pid 재사용 문제 회피). 창과 API는 같은 프로세스 안에서 `OpenProjects` 공유 |
| 소켓 서버(`concat-server`) | 루프백 포함 모든 연결이 첫 줄에 토큰 제시. 토큰 없이 띄우면 OS 무작위 128비트 민팅, 준 토큰은 `MIN_CHARS = 20`·`MIN_BITS = 64` 조건, 상수 시간 비교, 계속 틀리는 주소는 점점 더 오래 대기 |
| 줄·연결 상한(`json.rs`) | `MAX_LINE` 4 MiB, `MAX_AUTH_LINE` 4 KiB, `AUTH_TIMEOUT` 5초, `MAX_CONNECTIONS` 64석, `MAX_PENDING` 32, `WRITE_TIMEOUT` 10초, 안 읽는 호출자 끊기. 암호화 없음 — 루프백 밖 바인드는 그 앞에 TLS를 둘 것 |
| 쓰기 뿌리 | API는 서버에 준 뿌리(home이 기본) 아래에만 쓰고, 헤드리스 MCP는 `CONCAT_MCP_ROOTS`(`:` 구분, Windows `;`)로 허용 폴더를 넓힌다. 프레임·내보내기 크기도 상한 |
| 자식 프로세스(`concat-worker`) | 위험 작업은 `--worker <name>` 자식으로, 요청 한 줄 JSON·응답 한 줄 JSON·`cancel` 행, 표준입력 닫힘으로 종결. 로그는 stderr로 넘겨 편집기 로그로 복사. 프로세스를 못 띄우는 곳(폰·샌드박스)은 `run_here`로 같은 작업을 호출 스레드에서 |
| 계정·네트워크(`concat-host::account`·`net`) | Hub 로그인은 비밀번호 없이 코드 승인(OAuth 기기 코드 흐름)이고 시스템 비밀 저장소에 보관, 편집에 로그인은 결코 필요 없다. HTTPS는 앱이 싣는 Mozilla 루트 **또는 시스템이 신뢰하는 루트**로 검증해 프록시·백신·기업 게이트웨이의 재서명을 통과(#517). 모델 다운로드는 SHA-256 없으면 거절, Hugging Face 업스트림은 커밋 핀 |

### I. 귀납적 편향(Inductive Bias)과 설계 철학

- **시간은 정수다.** 합리수 초·`f64`를 경계에서 배제하고 틱 하나·`rescale` 하나로 모은다(코어의 규율: "core가 media에 의존하고 싶어지면 그 물건은 잘못 놓였다").
- **문서는 불변, 커밋은 검사, undo는 과거 문서.** 방향 있는 편집의 역산을 사람이 다시 짜지 않게 두고, 검사와 통지가 같은 비교 결과를 읽는다.
- **"한 디스패처, 여러 전송, 제로 드리프트"**: 의미는 `concat-api`에만, 스키마는 타입에서 생성, MCP 도구는 API 메서드의 이름 있는 별칭.
- **"위험한 것은 프로세스 밖, 무모한 것은 CPU 재시도"**: 드라이버·디코더·whisper를 격리하고 그래픽 사고 뒤 한 번은 CPU로.
- **"GPU는 CPU 오라클에 바이트로 대답한다"**: 합성기·효과마다 참조 구현과 픽스처(색·문자열)가 있고, `concat-corpus`는 미디어 자체가 미디어·프레임을 적은 코드를 들고 있어 어느 OS·GPU·인코더에서도 맞고 틀림이 "검은 프레임"이 아니라 **앎의 프레임 코드**로 드러난다. 새 문서 저장 전후, 같은 편집의 두 가지 짜기(클립 하나 대 둘로 자른 둘)의 미리보기는 바이트가 같아야 한다.
- **"사실은 파일당 한 번, 계획은 사실에서"**: AI/분석 비용을 프로젝트가 아니라 미디어에 묶고, 계획은 사람이 고르는 후보일 뿐 결정하지 않는다.
- **"모델은 앱에 굽지 않고, 해시를 확인한 미러에서"**: 다운로드·SHA-256·미러·커밋 핀. Skia·whisper·wgpu의 패치 4개도 버전을 정확히 핀하고 이유를 `patches/README.md`에 남긴다.
- **"정책은 데이터"**: 효과는 개별 id를 코드가 이름으로 부르지 않고 폴더의 manifest·WGSL·fixtures로 들어오며, 음성·시각 모델의 표는 엔진이 못 켜지는 데이터다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2026-12-31 KST, GitHub API + 얕은 클론 `09ec953`)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 30,859 / 3,766 / 137 | 생성 / 최근 push | 2026-08-25 / 2026-12-31 01:39 UTC |
| Open issues | 463 | 커밋 / 기여자 | 1,952 / 65 |
| 릴리스 / 최신 | 17 / `v0.2.15`(2026-12-27) | 저장소 크기 | 107,475 KB |
| Rust 크레이트 / 파일 / 줄 | 24 / 418 / 280,581 | 테스트(`#[test]`) / 파일 | 2,328 / 301 |
| `Cargo.lock` 패키지 | 784 | 효과 패키지 | 158(비주얼 133·오디오 25) |
| Slint UI | 83파일 42,580줄 | 동봉 폰트 / 패밀리 | 52파일 / 37 |
| 골든 코퍼스 케이스 | 52 | UI 로캘 | 27 |
| 다운로드 모델 매니페스트 | 125파일 | CI 워크플로 | 10 |
| 라이선스 | AGPL-3.0-or-later(+Free·Commercial) | 문서/번역 README | 30파일 |

### B. README 주장과 코드 실측의 대조

| README 문구 | 코드·저장소 실측 | 판정 |
| :--- | :--- | :--- |
| "350+ text styles and 120+ fonts" | `concat-text/fonts/`에 폰트 52파일(37패밀리, 라이선스 텍스트 포함 89파일), 스타일 사전 파일은 텍스트 프리셋 2파일 | 표시 스타일 수는 코드에서 재현되지 않음(스타일 조합 수로 보임) |
| "150+ effects, filters and transitions" | 비주얼 패키지 133(효과 47·필터 57·전환 29) + 오디오 25 = 158 | 일치 |
| "25 audio effects" | `kind = "audio"` 25 | 일치 |
| "In 27 languages" | `locales/` 27 JSON(ko 포함), 번역 README 26 | 일치 |
| "4K at 60 fps, H.264, HEVC, AV1, 10-bit, transparent video" | 코덱 5종(알파는 ProRes 4444·VP9 알파), H.264/HEVC는 플랫폼 인코더(Windows OpenH264 폴백) | 대체로 일치하되 Linux 하드웨어 없으면 H.264는 OpenH264 |
| "Rust 1.93 or newer (see rust-version in src/Cargo.toml)" | `src/Cargo.toml` `rust-version = "1.95"`, `rust-toolchain.toml` 1.95.0 | **문서 드리프트**(Cargo가 맞음) |
| `concat-speech` 크레이트 설명 "text to speech ... sherpa-onnx" | `Cargo.toml`은 `ort`(ONNX Runtime)와 `whisper-rs`만 쓰고 sherpa-onnx 의존 없음(sherpa-onnx는 ONNX export 출처로만) | **문서 드리프트** |
| "turns long videos into shorts ... makes each one a vertical video" | `moments`가 후보를 순위화하고 `reframe`·`ExcerptTimeline`이 재구도 발췌를 만들되, `moments` 머리말은 "제안·순위만 하고 사람이 고른다" | 카드뉴스적 표현, 동작은 후보 제안 |
| "upload 없음·오프라인" | 모델 첫 다운로드에만 네트워크(자체 미러), 이후 편집·자막·음성·배경 제거 오프라인 | 일치 |

### C. 정량 결과(저장소가 직접 공개한 수치)

- **자료 구조 벤치마크(`concat-doc/src/map.rs`, 2026-11-20, M5 10코어 16 GB, rustc 1.93.1, release, 9회 중앙값, 3회 반복의 가운데)**: 자체 B+ 트리가 `rpds` 1.2.1을 거의 모든 작업에서 이겼다 — 10만 항목 짓기 135 us 대 24.7 ms(약 183배), 10만 조회 25 ns 대 79 ns, 1회 편집 뒤 diff 259 ns 대 726 us(약 2,800배), 50회 편집 뒤 diff 5.5 us 대 735 us. 1,000회 편집을 모두 보관한 undo 스택의 추가 메모리는 10만 항목에서 1.34 MB 대 1.02 MB로 자체 트리가 조금 더 썼지만, 전체에서 자체 트리를 채택해 `rpds`는 의존성에서 뺐다.
- **박자 검출**: Beat This! small 10 MB 모델 **GTZAN 박 F1 88.8** 대 전체 모델 89.1(1/8 크기), 고전 온셋 추적기는 약 20점 아래라 대체 추적기를 두지 않는다. 특징 파이프라인은 torchaudio와 1e-4까지 일치를 테스트로 고정.
- **음성 처리 속도(저장소 주장, 한 코어 M5)**: DeepFilterNet 3 약 실시간 100배, Spleeter 2-stem 약 실시간 60배(스템 각 약 20 MB), 청크 분할 DeepFilterNet 출력이 단일 패스와 57 dB 차이. whisper base.en "약 실시간 10배"(tiny/base/small 중에서 고름). Kokoro·Chatterbox는 CPU(24 kHz 출력), Enhance는 CPU 1080p 프레임 약 27초 → WGSL 컴퓨트 셰이더 GPU 경로.
- **결정론 검증**: `concat-corpus` 52케이스가 미디어에 새긴 프레임 코드로 "어느 원본 프레임이 보여야 하나"를 확인하고, 저장 전후 문서와 쌍대 편집(클립 하나 대 둘)의 미리보기를 바이트로 비교한다. CI가 PR마다 Linux·macOS·Windows에서 테스트·코퍼스·문서 예제를 돌리고, Android 빌드는 `mobile.yml`이, 매일 설치본 빌드·기동은 `nightly.yml`이 확인한다.
- **배포 규모**: 2026-08-25 생성 → 12-31 스타 30,859·포크 3,766(4개월), 커밋 1,952·기여자 65, 릴리스 17(v0.2.1 09-04 첫 태그 → v0.2.15 12-27)에 자산 누적 다운로드 1,872,590회. 최신 v0.2.15 자산 15개: Windows x64 setup 110.3 MB·msi 129.7 MB, macOS arm64 dmg 89.4 MB·x86_64 dmg 121.4 MB, Linux x86_64/aarch64 deb·rpm·pkg.tar.zst(138–161 MB), AppImage x86_64 147.1 MB·aarch64 133.3 MB, Android arm64 APK 49.5 MB, `manifest.json` 119 KB, `SHA256SUMS`.
- **기여 집중도**: 상위 `jub0t` 1,750 / 1,952 커밋(약 89.6%), 2위 `Domica` 47, 3위 `marcinx98x` 23, 나머지 62명이 소수.
- **언어 구성(GitHub byte)**: Rust 10.60 MB(약 78.7%)·Slint 1.73 MB·Kotlin 542 KB·Inno Setup 268 KB·Python 261 KB·WGSL 198 KB·Shell 82 KB·PowerShell 23 KB·Nix 7.8 KB.

### D. 비교 — "열 수 있는 영상 편집기와 에이전트 편집 인터페이스" 지형

| 도구 | 정체 | 실행·플랫폼 | AI 기능 위치 | 에이전트/스크립트 인터페이스 | 라이선스·비용 | 결정론 검증 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Concat** | 로컬 우선 NLE + 내장 MCP | Rust+Slint+wgpu, Win/macOS/Linux/Android | 기기 안(whisper·Parakeet·Kokoro·Chatterbox·Pocket·DeepFilterNet·Spleeter·ONNX 마스킹) | JSON-RPC API 44·MCP 50도구·CLI | AGPL·Free(<$100k)·Commercial | 골든 코퍼스 52·2,328 테스트·CPU/GPU 바이트 대조 |
| CapCut | 상용 클라우드 NLE | 데스크톱·모바일 | 클라우드·계정 중심 | 없음(비공개) | 무료(워터마크·계정·구독) | 공개 없음 |
| DaVinci Resolve | 상용 NLE | Win/macOS/Linux | Studio 기능 일부 로컬 | 스크립팅 API(Fusion·Lua·Python, 일부 유료) | 무료 판 + 유료 Studio | 비공개 |
| Kdenlive / Shotcut | 오픈소스 NLE | 데스크톱 | 없음 또는 플러그인 | 없음·제한적 | GPL 계열 무료 | 일부 테스트 |
| Descript | 전사 기반 편집 클라우드 | 웹·데스크톱 | 클라우드 | 없음 | 구독 | 공개 없음 |
| Remotion / HyperFrames | 코드 선언형 영상 렌더러 | Node·헤드리스 브라우저 | 없음(외부 API) | React/HTML 코드 | 각각 라이선스·Apache-2.0 | 렌더 결정론·린트 |
| AutoClip·ffmpeg-skill | LLM/스킬 기반 숏폼·컷 자동화 | 로컬 Python/CLI | LLM API 호출 | 스킬·CLI | 저장소별 | 자체 평가만 |
| ffmpeg CLI | 미디어 변환 | 전 플랫폼 | 없음 | CLI 필터그래프 | LGPL/GPL | 없음(사용자 책임) |

Concat의 차별점은 ① **편집기를 문서 편집기처럼 쓰는 전사 결속 자막**(클립에 이름 붙은 원본 틱 범위를 갖고 모든 명령 뒤 같은 단계에서 재배치)과 ② **한 디스패처·타입 생성 스키마·두 프로토콜 세대 MCP**로 창과 에이전트가 같은 명령을 쓰는 것, ③ **"사실은 파일당 한 번, 계획은 명령 하나"** 위에 세운 무GPT 검출기(샷·사람·재구도·일시정지·필러·박자)와 골든 코퍼스다. 반대로 Descript·Resolve 같은 성숙한 NLE의 협업·플러그인 생태계·시장 검증과, 클라우드 모델의 정확도 비교·iOS·프로 오디오 믹서·중첩 시퀀스 렌더는 없다.

### E. 정량적으로 측정되는 것과 아닌 것

- **측정**: 시간 격자의 정확성(테스트), 맵 성능(벤치마크), 테스트 2,328·코퍼스 52케이스의 통과, 박 F1(외부 벤치마크 GTZAN), 음성 처리 배속·dB 차이, 릴리스 크기·다운로드, 문서 API 스키마 일치(규약 테스트), 상수·임계값 전부.
- **측정되지 않음**: 자동 모드의 주관적 품질(숏폼 후보 순위의 정확도, 재구도가 사람이 세운 것과 얼마나 겹치나, 샷 검출 precision/recall, 필러 탐지의 오탐·누락률)에 대한 공개 숫자가 없다. CapCut·Descript와 같은 태스크 비교 벤치마크도 없고, 음성 모델의 WER/자연도 수치도 저장소에 없다(모델 자체 카드로 넘김). 컨테이너·코덱 호환은 코드상 경로만 있고 기기별 메모리·시간 예산 표는 없다. 직접 GPU/CPU 성능 수치는 "M5 한 코어 60배·100배·27초" 같은 개별 관찰 몇 개가 전부다.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 라이선스·비용·배포

- **AGPL-3.0-or-later + 3층 상용 규정.** 앱 자체 사용·오픈소스 개발은 무료지만, 네트워크로 수정판을 서비스하면 소스 공개 의무가 붙는다. 폐쇄소스 배포는 Free Licence(연 매출+3년 투자 유치 합 < US$100,000, "Powered By Concat" 표기, 브랜드 제외) 아니면 연간 Commercial Licence다. 매출·투자 합산 정의가 넓어 투자를 받은 소규모 팀도 상용 라이선스로 넘어갈 수 있다. CLA(기여 라이선스 양도)·TRADEMARK 문서가 따로 있고, 제3자 모델 중 **RVM(컷아웃 사람)이 GPL-3.0**, IS-Net·SlimSAM·Kokoro가 Apache-2.0, Parakeet CC-BY-4.0, Pocket TTS CC-BY-4.0, Spleeter MIT, whisper 변환체 MIT, Chatterbox MIT다 — 앱의 AGPL과 모델의 GPL이 섞이는 조합이라 그대로 회사 제품에 묶으면 라이선스 검토가 필요하다.
- **파일 크기·다운로드 부담.** 설치본이 89–161 MB(모델 미포함)이고, Chatterbox Turbo 양자화 번들만 1 GB가 넘는다. whisper small 487.6 MB, IS-Net 178.6 MB, Kokoro 목소리 54개·Pocket TTS 5개 언어 번들까지 합치면 수 GB다. 모델은 첫 사용 때만 받지만 네트워크·미러(`models-v1`)·업로드 소유자에 의존하고, `models.yml`이 미러를 갱신하므로 미러가 비면 업스트림(Hugging Face)도 죽은 경로면 그 기능이 멈춘다.

### B. 플랫폼·빌드·하드웨어

- **데스크톱 3종 x86_64/arm64 + Android arm64뿐.** iOS는 없다(`concat-mobile`은 "Spike"라 설명). Linux는 x86_64·aarch64이고 Nix flake는 Linux용이다. macOS Intel은 whisper GPU 경로를 건너뛰고, FFmpeg Intel Mac은 별도 태그(`ffmpeg-intel-mac-8.1.4-1`)·빌드로 맞춘다(Thin LTO 별도).
- **소스 빌드 장벽.** Rust 1.95(README 표기 1.93은 드리프트), FFmpeg 7+ 개발 라이브러리(실제 링크는 FFmpeg 9 API `ffmpeg-the-third 6.0.0+ffmpeg-9.0`), cmake·C++ 툴체인(whisper.cpp), Slint의 사전 빌드 Skia 바이너리 내려받기, ONNX Runtime, Linux는 fontconfig·freetype 헤더. Windows는 BtbN `win64-gpl-shared`를 `FFMPEG_DIR`로 가리켜야 한다. 소스에서 돌리는 데 수십 분이 걸리고, 첫 `cargo dev`(quick 프로필)도 Slint 컴파일러가 부담을 진다.
- **인코딩 면.** H.264·HEVC는 **하드웨어/플랫폼 인코더만** 쓴다. GPU 인코더가 없거나 차단된 Linux는 OpenH264 폴백(화질·기능이 libx264보다 낮음)이고, HEVC는 Kvazaar 폴백이다. ProRes 4444·VP9 알파는 CPU, AV1은 SVT-AV1(CPU) 또는 GPU. "NVIDIA·Intel·AMD 가속"은 있으면 좋은 것이지 기본 보장이 아니다.
- **디코드·렌더 실패 모드.** 하드웨어 디코드는 8비트 H.264에서 CPU보다 안 빠르면 아예 안 쓰고, VAAPI는 Intel i915 GPU 멈춤(#70) 때문에 기본에서 빠져 있다. 디코드 프레임은 아직 CPU로 복사된다(IOSurface 제로카피 미완). MediaCodec은 리더 세션 수가 적어 초과분은 소프트웨어. 장치 손실은 `Ladder`가 이웃 계단·CPU로 내려가지만 효과 일부가 빠지므로 미리보기와 내보내기 픽셀이 다를 수 있다. "GPU가 없으면 패닉 없이"가 원칙이지만 CPU 합성은 느리다.

### C. 미디어·AI의 실패 모드

- **전사.** whisper 표는 small까지이고, whisper.cpp는 실패할 때 오류를 반환하지 않고 프로세스를 죽이므로 worker로 빼 두었으나, worker가 죽으면 **다시 시도하지 않는다**(같은 소리·같은 모델에서 또 죽기 때문 — 그 실행의 자막만 잃는다). Parakeet은 영어+유럽 24개 언어만(한국어·일본어·중국어 등은 whisper 경로), Kokoro의 음소 정규화는 언어별로 손으로 쓰였고 한국어는 Kokoro 8개 언어에 없다(한국어는 Kokoro 8개 언어(en·es·fr·hi·it·ja·pt·zh)에도 Pocket TTS 5개 언어 번들에도 없어, Android는 폰 자체 TTS만 쓴다). Chatterbox는 내장 목소리가 없어 녹음이 필수이고, 원본 파이썬판의 워터마크가 없으니 합성 음성의 출처 표시는 사용자 책임이 된다. Pocket TTS는 다섯 언어 번들만 있고 나머지는 받을 경로가 없다.
- **검출기.** 샷 검출은 모델 없이 128픽셀에서 밝기·운동·평균 성질만 보므로 흰 화면 위 유사 구도끼리의 느린 디졸브나 극단적 저조도에서 놓칠 수 있고, `people`는 얼굴이 안 보이면 컴파일된 작은 사람 마스크로 돌아가 의자를 사람으로 보는 오인을 머리말이 스스로 인정한다. `moments`·`reframe`·`pauses`·`fillers`는 전부 **내부 하강**인 산술이라(GTZAN 같은 외부 평가 없음) 팟캐스트·강의 같은 깨끗한 단일 화자 긴 영상이 아니면 후보 품질을 보장하지 못한다. 필러 목록 22개는 어느 언어에서도 단어가 아닌 철자만 골라, 다른 언어의 필러는 "unspoken(글 없는 소리) 0.3–1.2초" 규칙에만 기댄다.
- **스트레치·보컬 분리.** Spleeter 2-stem은 11 kHz 위를 "나머지"로 넘기고, DeepFilterNet은 GRU 특성상 청크를 1초 겹쳐 버리며, 실시간의 60–100배는 한 코어 M5 관찰이지 보장이 아니다. Bungee 위상 보코더-third_party 패치는 버전 핀이라 업스트림을 올리면 다시 손봐야 한다.
- **컷아웃 모델 라이선스·오프라인 첫 사용.** RVM(GPL-3.0)·IS-Net(178.6 MB)은 첫 사용에 다운로드가 필요하기 전에는 앱 내장 소형 사람 모델로만 컷아웃이 되므로, 오프라인 첫 실행에서 일반 물체 컷아웃은 안 된다. ONNX Runtime은 Intel Mac이 런타임보다 오래된 경우 아예 못 쓴다고 `onnx.rs`가 말한다.

### D. 에이전트·보안 경계의 위험

- **live mode 부재와 잠금.** 에이전트는 사람이 창에 열고 있는 프로젝트를 편집할 수 없다(#337). 헤드리스는 `concat.lock`이 있는 폴더를 거절하고, 창도 에이전트가 연 폴더를 거절한다. 사용자가 "지금 화면을 에이전트에게 맡기고 싶다"면 창을 닫아야 한다.
- **모드 선택의 함정.** `--mcp auto`는 Automation이 켜져 있고 `automation.json`이 있을 때 창을 거치고 없으면 헤드리스로 떨어지는데, 이 둘은 쓰기 제한과 잠금 규칙이 달라 사용자가 어느 쪽인지 모르면 "왜 프로젝트가 안 열리나"를 찾기 어렵다. `concat_version`의 `mcp.mode`를 먼저 보라는 것이 문서의 안내다.
- **전송 보안.** 소켓 서버는 암호화가 없고 루프백 밖 바인드는 "TLS를 앞에 둘 것"이라며 사용자에게 맡긴다. 토큰은 20자·64비트 이상을 요구하지만 사람이 정한 토큰이면 무차별 대입을 오래 버티는 건 조절(throttle) 뿐이다. `automation.json`은 본인만 읽기이지만 같은 사용자 계정의 다른 프로세스는 읽을 수 있어, 멀티유저 머신에서 남의 계정이나 다른 사용자와 공유하는 기기는 경계가 얇다.
- **에이전트가 부를 수 있는 표면.** 50도구에 `edit_apply`가 모든 73명령(배치 포함)을 열어 주므로, 에이전트는 사실상 전체 편집 권한을 갖는다. `read_only`·`destructive`·`idempotent` 표지는 클라이언트가 승인 UI에 쓸 힌트일 뿐 서버 강제가 아니고, 쓰기 뿌리 밖은 막아도 프로젝트 안에서는 무엇이든 지울 수 있다(`project_close` save:false 등). 창이 사라지면 창 서버를 거치던 작업의 진행·취소는 새 프로세스에서 이어지지 않는다.
- **프롬프트 주입.** 에이전트에게 주는 `timeline_read`·`project_get`의 텍스트(클립 이름·자막·제목)는 프로젝트 파일에서 온 외부 문자열이다. 도구 설명은 이 내용이 지시가 아님을 말하지 않으므로, 악의적 프로젝트를 에이전트에게 열어 주면 제목·자막에 심긴 문장이 에이전트의 다음 결정에 닿을 수 있다.

### E. 유지보수·문서 드리프트·생태계

- **한 사람에게 쏠림.** 커밋의 89.6%가 `jub0t` 한 명이고 릴리스 간격은 약 10–20일(0.2.x가 4개월에 15번)로 빠르다. v1.0 전 0.x대라 문서·프리셋·모델·설정이 깨질 수 있는 변경이 잦고(0.2.x 안에서도 Slint·wgpu·Cargo·모델 번들이 계속 올라감), 포크·확장은 `main` 추적을 피하는 게 안전하다.
- **문서와 코드의 어긋남**: `README.md`의 Rust 1.93 vs Cargo 1.95, `concat-speech` 크레이트 설명의 sherpa-onnx 잔재, README의 "120+ fonts" vs 실제 52파일처럼 내부 설명도 제자리에서 조금씩 낡는다.
- **이슈·안정성**: 열린 이슈 463개(스타 3만 대비 높음). 크래시·GPU·whisper 관련 이슈 번호(#70, #337, #477, #517, #673, #709, #715, #736)가 코드 주석에 박혀 있을 만큼 문제가 실제 사용자에서 나온다. 모델·FFmpeg·GPU 드라이버 조합의 OS 차이는 CI가 Linux·macOS·Windows 매트릭스와 Android 빌드로 대신한다지만, 4K·HDR·10-bit·AV1·ProRes 알파 같은 조합은 코퍼스로 다 도는 범위가 아니다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

- **데스크톱 빌드**: Rust **1.95.0**(`src/rust-toolchain.toml`), FFmpeg 7+ 개발 라이브러리(헤더·임포트 라이브러리), cmake, C++ 컴파일러(whisper.cpp용). macOS는 `brew install ffmpeg`, Windows는 FFmpeg Windows 다운로드의 BtbN `win64-gpl-shared`를 풀어 `FFMPEG_DIR`로 가리킴(CI가 쓰는 것), Linux는 배포판 FFmpeg가 7+면 그대로 아니라면 BtbN `shared`를 `FFMPEG_DIR`로. Slint Skia 바이너리는 빌드 때 내려받으며 Linux는 fontconfig·freetype 헤더.
- **배포본 사용**: [concatapp.com/#download](https://concatapp.com/#download) 또는 [GitHub Releases](https://github.com/jub0t/Concat/releases). Windows(setup·msi), macOS(Apple silicon·Intel), Linux(.deb·.rpm·.AppImage·Arch `pkg.tar.zst`, 커뮤니티 Flatpak Flatpark), Android(phone·tablet).
- **Nix**: 리포 루트 `flake.nix`(`nix build` → `./result/bin/concat`, `nix run`, `nix develop`, Linux x86_64/aarch64).
- **Android**: SDK 아래 NDK, JDK 17, `cargo-ndk`. FFmpeg·whisper.cpp·ONNX Runtime을 `src/scripts/ffmpeg-mobile.sh`·`android-libs.sh`·`mobile-env.sh`로 크로스 빌드하고 `android-native/build-rust.sh release` 뒤 Gradle.
- **자격증명·계정**: 편집에 계정은 필요 없다. Hub 로그인(선택)은 브라우저 코드 승인. API 토큰은 `--token`/`CONCAT_API_TOKEN` 또는 띄울 때 민팅, MCP는 창의 `automation.json` 또는 `CONCAT_API_ADDRESS`/`CONCAT_API_TOKEN`.

### B. 설치·빌드 커맨드

```bash
git clone https://github.com/jub0t/Concat.git
cd Concat/src

# 에디터 창(디버그) / 빠른 최적화 빌드 / 배포용 바이너리
cargo run -p concat
cargo run --profile quick -p concat          # cargo dev 별칭, 코드 편집 후 수십 초
cargo build --profile app -p concat          # fat LTO·strip·panic=abort

# 검사
cargo test
cargo fmt --check && cargo clippy --all-targets -- -D warnings
python3 ../scripts/locales.py                # UI 문구를 바꿨으면 로캘 목록 동기화

# CLI 드라이버
cargo run -p concat-cli -- probe some-video.mp4
cargo run -p concat-cli -- render some-video.mp4 out.mp4 --frames 120
cargo run -p concat-cli -- api '{"method":"catalogue.list","kind":"filter"}'
cargo run -p concat-cli -- api < edits.jsonl  # 한 줄에 JSON-RPC 한 번
cargo run -p concat-cli -- serve              # 127.0.0.1:7420에 소켓 서버
```

### C. API·명령 예시(JSON-RPC 2.0 줄)

```jsonl
{"jsonrpc":"2.0","id":1,"method":"project.open","params":{"path":"/edits/Reel"}}
{"jsonrpc":"2.0","id":2,"method":"edit.apply","params":{"path":"/edits/Reel","command":{"op":"addTextClip","start":1.5}}}
{"jsonrpc":"2.0","id":3,"method":"export.run","params":{"path":"/edits/Reel","output":"/edits/reel.mp4"}}
{"jsonrpc":"2.0","method":"export.progress","params":{"job":"j1","path":"/edits/Reel","frame":30,"total":900,"stage":"video"}}
{"jsonrpc":"2.0","method":"export.done","params":{"job":"j1","path":"/edits/Reel","output":"/edits/reel.mp4","width":1920,"height":1080}}
```

- 소켓(`serve`)은 루프백 포함 모든 연결이 첫 줄에 토큰을 제시한다. 먼저 `version`을 불러 `capabilities`(`events`·`json-rpc`·`unix-socket`·`gpu`)를 확인한다.
- 오류는 JSON-RPC 번호 + `data.code`의 API 이름(`parse`·`invalid`·`notOpen`·`notFound`·`refused`·`busy`·`cancelled`·`failed`·`unauthorized`).
- 편집 명령은 `edit.apply`의 `command`에 `op` 태그 개체로 싣고, 여러 개를 한 단계로 적용하려면 `{"op":"batch","commands":[...]}`를 쓴다. 배치는 전부 착지하거나 하나도 안 착지한다.

### D. MCP 서버 설정

```bash
# Claude Code
claude mcp add concat -- /Applications/Concat.app/Contents/MacOS/concat --mcp
# Linux 설치본(.deb·.rpm·Arch): /usr/bin/concat --mcp
# Windows(사용자 설치): %LOCALAPPDATA%\Programs\Concat\concat.exe --mcp
```

```json
{
  "mcpServers": {
    "concat": {
      "command": "/Applications/Concat.app/Contents/MacOS/concat",
      "args": ["--mcp"]
    }
  }
}
```

- 실행 모드는 `--mcp auto`(기본), `--mcp window`(창 서버를 꼭 거침), `--mcp headless`(엔진 직접). 다른 서버에 닿으려면 클라이언트 `env`에 `CONCAT_API_ADDRESS`·`CONCAT_API_TOKEN`.
- 창을 거치는 모드는 Settings > Automation > Scripts and apps가 켜져 있어야 한다. 헤드리스는 `CONCAT_MCP_ROOTS`로 home 밖 쓰기 폴더를 추가한다.
- 에이전트의 첫 호출은 `concat_version`(지금 `mcp.mode`가 무엇인지), 편집 전에는 `timeline_read`로 lane·clip·media id를 읽는다. 편집은 메모리에 남으므로 `project_save`를 불러야 폴더에 쓴다.

### E. Android 빌드(요약)

```bash
# src/ 안에서, NDK·JDK 17·cargo-ndk 준비 후
scripts/ffmpeg-mobile.sh aarch64-linux-android
scripts/android-libs.sh aarch64-linux-android      # ONNX Runtime 등
# (스크립트가 만든 vendor/를 mobile-env.sh가 읽어 빌드 환경을 만든다)
android-native/build-rust.sh release               # UniFFI 바인딩 포함 엔진
(cd ../android-native && ./gradlew assembleRelease) # APK
```

`mobile.yml`이 PR마다 정확히 이 순서를 돌려 FFmpeg 빌드를 캐시한다. `aarch64`만 배포하고 `x86_64`는 에뮬레이터용이며 배포하지 않는다.

### F. 연구·실무 활용 포인트

- **시간·문서 모델의 레퍼런스.** "초는 정수 틱, 위치와 길이는 다른 타입, 곱셈나눗셈은 128비트 내림 하나"는 프레임 정확 편집뿐 아니라 오디오 샘플·시뮬레이션 스텝·분산 로그 시각이 섞이는 모든 파이프라인에 이식할 수 있다. 불변 문서 + `Draft::commit` 스키마 검사 + "변경은 전후 문서 비교로" 패턴은 undo/버전/감사 로그를 한 구조보로 묶는다.
- **공유 맵과 undo 비용의 정량 근거.** B+ 트리 스냅숏과 `diff` 건너뛰기(같은 부분은 안 들여다봄) 벤치마크 표는 편집기·게임 에디터·루트 기반 상태 관리에 그대로 비교 자료가 된다. "undo는 반대 명령이 아니라 이전 스냅숏"은 버그 표면을 줄이는 일반 설계 원칙이다.
- **한 디스패처·타입 생성 스키마·다중 전송.** API 타입 하나에서 JSON Schema와 MCP 도구 스키마를 모두 생성하면 창·CLI·소켓·에이전트가 어긋날 수 없다는 것은 에이전트 도구를 가진 모든 로컬 앱에 재현할 만한 패턴이다.
- **사실-계획 분리와 "AI 아닌 검출기"의 공존.** 전사·음량·샷·사람·박자를 파일 키로 한 번만 계산해 두고 계획은 가볍게 다시 뽑는 구조는, LLM이 꼭 필요한 곳(전사 품질·요약)과 산술로 충분한 곳(일시정지·필러·순간 순위·재구도)을 가르는 경계 사례다. GTZAN 88.8 vs 고전 추적기 −20점처럼 작은 특화 모델이 전통 알고리즘을 크게 이기는 지점도 명시되어 있다.
- **결정론 골든 코퍼스.** "미디어가 자기 프레임 코드를 새기고, 결과 프레임을 읽어 어느 원본이어야 했는지 대조, 저장 전후·쌍대 편집의 미리보기는 바이트 비교"는 OS·GPU·인코더 차이를 넘어 영상 파이프라인을 CI에서 검증하는 싸고 강한 방법이다.
- **적용 시 주의.** AGPL/Free/Commercial 3층과 GPL-3.0 RVM 모델, 1 GB급 모델 다운로드와 자체 미러 의존, 데스크톱 하드웨어 인코더 부재 시 품질 저하, live mode 부재·소켓 무암호화·에이전트 전체 편집 권한, 그리고 `moments`·`reframe`의 품질에는 공개 벤치마크가 없다는 점을 먼저 점검해야 한다. 상업 제품에 모델·코드를 묶기 전에 THIRD_PARTY_NOTICES의 모델 라이선스와 CLA를 확인하는 것이 안전하다.
