# 📱 DSH Go (ccch1mneyyy/dsh-Go): 코딩 에이전트를 주머니에 넣는 멀티플랫폼 클라이언트 — Flutter 공유 셸·PRoot/NodeMobile/ArkTS 3단 로컬 런타임·Noise IK 게이트웨이·에이전트 하이브

- **Repository**: [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) · 다운로드 페이지 [go.chimneys.ai](https://go.chimneys.ai/download) · 포럼 [forum.chimneys.ai](https://forum.chimneys.ai) · 자매 프로젝트 [ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI)
- **Stars**: ⭐ 78,164 (forks 3,255, watchers 149, open issues 2,164, created 2026-10-25 08:09 UTC, last push 2026-12-24 19:10 UTC, 기본 브랜치 `main`), GitHub 기여자 목록 4항목(사람은 사실상 단독 메인테이너 `ccch1mneyyy` 5,112+16, 나머지는 `DSH Assistant`·`DSH Coding Agent` 봇), 릴리스 **57**(정식 40·프리릴리스 17, 첫 릴리스 `v1.0.0` 2026-10-30 03:44 UTC, 최신 `v2.3.3` 2026-12-23 10:23 UTC)·태그 58, GitHub 언어 **Dart**(71.1 MB)·JavaScript(17.4 MB)·Kotlin(11.5 MB)·Python(3.84 MB)·HTML(1.48 MB)·Swift(1.44 MB)·TypeScript(1.38 MB)·C(0.93 MB)·ArkTS(0.90 MB)·C++(0.57 MB)·Shell·Rust·CSS·GLSL 등, 저장소 크기 1,216,923 KB, 2026-12-26 14:15~14:45 KST `gh api`·트리 API·원문 문서 실측
- **Category**: `Harness` / Multi-Platform Coding-Agent Client · On-Device Agent Runtime · Remote Agent Control Plane
- **Project**: GitHub 사용자 `ccch1mneyyy`(DSH-TUI 저자)의 커뮤니티 클라이언트 **DSH Go**. DeepSeek Harness(DSH, 업스트림 `deepseek-ai/deepseek-harness` 번들 `0.3.0-rc.2`)를 기본 채팅 엔진으로 두고, Claude Code·Codex·Antigravity·Gemini CLI·OpenCode·Qwen Code·Goose·Pi와 커스텀 ACP 에이전트를 같은 UI에서 골라 쓴다. Android·iOS·HarmonyOS·Windows·macOS·Linux 6개 플랫폼을 같은 Flutter 코드베이스(`app/lib/` Dart 파일 1,696개)로 내고, 3개 모바일 OS는 각기 다른 네이티브 호스트(Kotlin 1,049파일, Swift 73파일, ArkTS 109파일)로 DSH 런타임을 기기 안에서 직접 돌린다. 이름·로고·마스코트(Deepy와 Whale girl)는 AGPL 밖이고 DeepSeek 공식 앱이 아니다.
- **License / Runtime**: 코어 **AGPL-3.0**(`LICENSE`), `sdk/`(플러그인 키트)와 `examples/`는 **MIT**, 브랜드·에셋은 별도 정책(`ASSETS.md`). 호스트 런타임은 Flutter + Dart SDK, Android JDK 17·Kotlin, iOS Swift/SPM + NodeMobile, HarmonyOS OpenHarmony SDK API 26·ArkTS + C++ N-API(`libdsh_host.so`), 데스크톱은 Win32·AppKit·GTK3 + 번들 Node 22.24.0, Android 번들 런타임은 Node 24.22.3, 플러그인 SDK는 Node 22.19+. 외부 서비스는 Cloudflare Worker(`services/share-worker/`, 44소스 파일)와 선택적 자가 중계(`services/gateway-relay/`, Node 22 무의존성 또는 Cloudflare Durable Objects).
- **Key Themes**: Flutter 공유 셸 + `dsh/*` 플랫폼 채널 3단 네이티브 호스트, PRoot(Android)·NodeMobile(iOS)·N-API Node(HarmonyOS)·번들 Node 22(데스크톱) 로컬 DSH 런타임, `/dsh-go/v1/*` 브리지 라우트 12계열, `Noise_IK_25519_ChaChaPoly_SHA256` 게이트웨이와 `dsh-go-relay/1` 간이 영지식 블라인드 중계·STUN/TURN 임시 자격, UDP 47115 LAN 발견, 단계별 흐름 제어(aesteam) 다중화, 5프레임 에이전트 하이브(질문 트리·반쪽 대여·UTF-8 바이트 예산), 크로스 플랫폼 외부 Agent 호스트(Claude·Codex·agy·Pi), SafetyGate를 최종 승인문으로 둔 휴대폰 조작, `phone-device-benchmark-v2` 합성 이벤트 벤치마크 25시나리오, 원시 플러그인 SDK(`sdk/plugin-kit`)와 플러그인 마켓 113항목, 6개 아키텍처 하드 가드레일과 17개 CI 워크플로

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

코딩 에이전트는 노트북·데스크톱에서 터미널·데스크톱 앱으로 도는 것이 기본값이다. 그런데 실제 작업은 회의실·이동 중·침대 위에서 "이 세션 이어서 돌려 줘", "실행 중인 에이전트가 승인을 기다리는데 여기서 눌러 줘"로 이어진다. 기존의 감시(SaaS 관찰)·SSH 앱·웹 UI는 각각 다른 병목이 있다.

1. **기기 안에서 에이전트 런타임을 돌릴 수 없다.** 스마트폰에는 Node.js도, Python도, `git`도 기본으로 없다. Termux류 환경은 앱 밖 전제가 많고, 앱 스토어 빌드에 맞춰 Android·iOS·HarmonyOS 각각의 프로세스·권한·백그라운드 모델을 따로 풀어야 한다. DSH Go는 세 OS에 **각각 다른 방식**을 쓴다: Android는 PRoot 위 Ubuntu rootfs + Node, iOS는 같은 프로세스의 NodeMobile(`--jitless`) + 선택적 iSH 게스트, HarmonyOS는 같은 프로세스의 N-API `libdsh_host.so` → `libnode.so`(`--jitless`) + 가상 프로세스(`runtime/ohos/process/`) + 선택적 TinyEMU Linux.
2. **에이전트 하나가 아니라 에이전트 여럿을 쓴다.** Claude Code·Codex·DSH·Antigravity·Gemini CLI·OpenCode·Qwen Code·Goose·Pi·커스텀 ACP가 서로 다른 API·로그인·권한 모델·도구 스키마를 가진다. 어느 한 에이전트에 묶이지 않고 "지금 있는 에이전트를 같은 화면에서" 써야 하면 앱은 **백엔드 중립 허브**여야 한다.
3. **폰과 컴퓨터가 서로를 찾지 못한다.** NAT 뒤의 데스크톱·서버와 폰이 떨어져 있을 때 표준 SSH는 포트 포워딩·공인 IP·VPN이 필요하다. 중계 서버가 평문을 보면 안 되고, 쌍방이 서로를 어떻게든 찾아야 하며, 재연결·스코어·다중 스트림도 버텨야 한다. DSH Go는 LAN TCP → UDP 47115 발견 → 자가 블라인드 중계 → 중계 위 WebRTC P2P 승격의 4단 경로와 Noise IK 종단 암호화를 둔다.
4. **여러 에이전트가 같은 일을 하려면 서로 말해야 한다.** 폰의 DSH, PC의 Codex, 서버의 Linux 에이전트가 "조사 나눠서 하고 결과 합치기"를 하려면, 질문이 끝나지 않는 대화, 무한 루프, 문맥 폭발, 권한 오남용을 막는 프로토콜이 필요하다. **Agent Hive**는 중심 노드 없이 같은 호스트·다른 호스트의 에이전트를 균등한 좌석으로 두고, 한 줄기가 하나만 쓰는 추가 전용 스트림 5프레임 위에서 질문 트리·대기(최대 150초)·철회·반쪽 대여를 굴린다.
5. **휴대폰 조작을 에이전트에 맡기면 되돌릴 수 없다.** 비밀번호 입력, 결제, 전송·삭제는 실제 계정·파일에 영향을 준다. DSH Go는 Android는 `SafetyGate`(최종 승인문), iOS는 `IOSPhoneTaskConsent`(첫 전경 승인 최대 30분, 오프스크린은 iOS 26 `ContinuedRun`), HarmonyOS는 시스템 작업만(교차 앱 화면 읽기 없음)으로 경계를 OS별로 다르게 긋고, 비밀번호·결제 단계는 기본 차단한다.
6. **거대한 멀티플랫폼 저장소는 조용히 어긋난다.** 같은 기능이 Android·iOS·HarmonyOS·데스크톱·브리지·SDK·마켓에 걸쳐 있어, "한쪽에는 등록됐고 한쪽에는 없는" 채널이나 "손으로 고친 생성물"이 가장 흔한 회귀다. 저장소는 6개 하드 가드레일(상태 소유자·import 방향 래칫·생성물 금지와 생성 순서·3단 분기와 런타임 바이트 불변·프로토콜 쌍방 정합·실기기 검증 경계)로 이 드리프트를 기계적으로 막는다.

빠진 것이 하나 있다면 **정직한 측정**이다. 저장소는 실제 기기 속도·성공률을 주장하지 않고, `docs/phone-eval/benchmark.en.md`에서 합성 픽스처 위 가상 시계의 `phone-device-benchmark-v2` 수치만 내며 "실제 기기 속도나 성공률을 세우지 않는다"고 반복해서 못 박는다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 항목 14,168개, 블롭 12,948개, 535 MB

| 영역 | 규모(실측) | 내용 |
| :--- | ---: | :--- |
| `app/lib/` | Dart 1,696파일 | Flutter 공유 UI·상태·도메인. `ui/`(기능 도메인별), `state/`, `companion/`, `tavern/`, `plugins/`, `speech/`, `whale_island/`, `ui_config/`, `runtime/`, `remote/`, `l10n/parts/`(ARB 690개) |
| `app/android/` · `app/ios/` · `app/ohos/` · `app/windows/` · `app/macos/` · `app/linux/` | Kotlin 1,049 · Swift 73 · ets 109파일 | 3개 모바일 네이티브 호스트와 3개 데스크톱 셸. `DshFlutterEngine.kt`, `AppDelegate.swift`/`DshPlugin.swift`, `EntryAbility.ets`, Win32·AppKit·GTK3 러너 |
| `packages/` | 4개 패키지(1,306파일 약 21 MB) | 순수 Dart `dsh_client`(RPC·Mux·Transcript), `dsh_remote`(SSH·Relay·WebRTC·Noise), `dsh_tavern`(SillyTavern 호환 엔진), `dartssh2` 벤더 SSH |
| `runtime/` | 2,310파일 약 33.6 MB, JS 127파일(브리지)+75파일(agent-host) | `build-runtime.sh`·`locks/`(DSH 0.3.0-rc.2), `patches/` **151개 `.diff`**(`series` + `pins.json`), `bridge/dsh-go-bridge/`(`/dsh-go/v1/*`), `agent-host/`(독립 허브), `media/dsh-media/`, `ios/`, `ohos/` |
| `sdk/plugin-kit/` | 96파일, 테스트 42파일 | 원시 플러그인 SDK: 스키마 5개(`manifest`·`contributions`·`invoke`·`stream`·`view`), 타입 생성, `bin/check.mjs`, `createTestHost()`, `skill/` 템플릿 |
| `examples/plugins/` | 플러그인 11개 | `album`·`files`·`overlay`·`quick`·`readaloud`·`styles`·`toolbox`·`usage`·`weather`·`workbench` 등, 전부 MIT |
| `market/` | 플러그인 JSON 113개 | 공식 마켓 카탈로그 소스·스키마 검증·워크플로 |
| `services/` | `share-worker` 소스 44파일, `gateway-relay` | Cloudflare Worker(호스팅 공유·다운로드/Beta·마켓·동반자 맹상자·고래섬·통계), 중계(Node 22·Cloudflare DO) |
| `tooling/` · `docs/` · `.github/` | 도구 513파일, 문서 169개 md(`docs/design/` 36개), 워크플로 **17개** | 빌드·패키징·문서 위생·휴대폰 평가 도구; 아키텍처 지도 `docs/architecture.md`(80.5 KB), `bridge-contract.md`(79.4 KB), `native-plugins-protocol.md`(73.6 KB) |
| 테스트 | `app/test/` Dart 1,708파일, `runtime/tests/` 1,398파일(`*.test.mjs` 726), SDK 42파일 | CI는 PR에서 변경 경로만, `main`에서 전부 실행하고 `CI OK` 결과를 읽는다. Flutter 테스트는 디렉터리 단위 번들(`app/tool/bundle_tests.py`)로 묶어 컴파일하고 실패 파일만 단독 재실행 |
| 루트 | 18파일 | `README.md`와 6개 언어 README(`ko`·`en`·`zh`·`ja`·`ru`·`es`), `CLAUDE.md`, `AGENTS.md`, `LICENSE`, `ASSETS.md`, `SECURITY.md`, `THIRD_PARTY_NOTICES.md` |

### B. 3단 네이티브 호스트 — 같은 Flutter 앱, 다른 OS 계약

```text
 app/lib (Flutter: ui/ · state/ · companion/ · tavern/ · plugins/ · speech/ · whale_island/ · remote/)
       │  dsh/* MethodChannel·EventChannel (core · phone · speech · companion · files · notify · update …)
       ├──────────────┬──────────────────────────┬───────────────────────────┐
   Android (Kotlin)   iOS (Swift/SPM)             HarmonyOS (ArkTS + C++ N-API)
   DshFlutterEngine   AppDelegate + DshPlugin      EntryAbility + libdsh_host.so
   PRoot/direct/tawcroot  NodeMobile (--jitless)    N-API Node --jitless + 가상 프로세스
        │                    │                            │
        └──── DSH 엔진 런타임 (127.0.0.1 또는 원격 Host, /api/* · WS /api/remote.mux · /dsh-go/v1/*) ────┘
```

| 차원 | Android (Kotlin) | iOS (Swift / SPM) | HarmonyOS (ArkTS / oh-flutter) |
| :--- | :--- | :--- | :--- |
| 호스트 진입점 | `DshFlutterEngine.kt` + `MainActivity.kt` | `AppDelegate.swift` + `DshPlugin.swift` + `EngineChannel.swift` | `EntryAbility.ets` + `entry/src/main/cpp/` |
| 로컬 엔진 | PRoot / direct / tawcroot + Ubuntu rootfs + Node | 같은 프로세스 NodeMobile `--jitless` + 선택적 `DshGuest.framework`(iSH Linux) | 같은 프로세스 N-API `libdsh_host.so` → `libnode.so` `--jitless` + `runtime/ohos/process/` + 선택적 TinyEMU |
| 휴대폰 조작 | `PhoneGuest.kt` → MCP → `PhoneCore`/`SafetyGate` → 접근성+OCR / Shizuku·ADB / shell | `runtime/ios/phone/` → `IOSPhoneBridge`/`IOSPhoneRunner` + `IOSPhoneTaskConsent` → CoreDevice/XCTest | `ets/phone/` 시스템 작업(앱·설정 화면·리마인더·클립보드), 교차 앱 화면 읽기 없음 |
| 시스템 외부 연동 | 오버레이 펫·위젯·알림 감시·APK 자체 업데이트 | WidgetKit·Dynamic Island·Siri Shortcuts·선택적 PiP, 자체 업데이트 없음 | `CompanionFormAbility` 카드·HMS 공유·시스템 스트리밍 자막 |
| 런타임 버전 | Android 번들 DSH `0.3.0-rc.2`, Node 24.22.3 | 동일 DSH lock, NodeMobile `--jitless` | `runtime/ohos/node-version.json` |
| 검증 | `runtime.yml`·`tawcroot-compat.yml`·`release-apk.yml`·`phone-delay-benchmark.yml` | `ios-compile.yml`·`ios-guest.yml`·`ios-ui-tour.yml` | `ohos-compile.yml`·`ohos-hap.yml`·`ohos-release-dispatch.yml` |

데스크톱(Windows x64·macOS 13+·Linux x64)은 같은 Flutter 코드 위에 Win32/AppKit/GTK3 셸만 두고, 앱이 데스크톱을 "호스트"로 취급한다: `runtime/agent-host`를 번들 Node 22.24.0으로 돌리고 `lib/gateway/`가 쌍방을 매칭·인증·암호화한다. `app/lib/desktop/ui/`의 창 제어와 `HostKind.computer`(`this` 또는 공개키 지문) 구분은 같은 HTTP/WS 인터페이스 뒤에 숨는다.

### C. 연결 경로 — LAN · UDP 발견 · 영지식 중계 · WebRTC P2P, 그리고 Noise IK

`packages/dsh_remote`는 같은 `DshCarrier` 추상화로 3가지 전송을 갈아끼운다. 로컬 기기는 `127.0.0.1` 토큰→쿠키(`DshHttpCarrier`), SSH는 벤더 `dartssh2` 로컬 포워딩, 원격은 `Relay WS + WebRTC + Noise IK`(`RemoteTunnelCarrier`)다. 데스크톱 게이트웨이의 바이트 스트림은 `u16` 빅엔디언 길이 + Noise 메시지이고, 핸드셰이크는 **`Noise_IK_25519_ChaChaPoly_SHA256`**(prologue `dsh-go-gateway/1`)이다. 발신자는 호스트 공개키를 미리 알고, 양측 장기 키가 곧 신원이며 계정이 없다.

핸드셰이크 후 각 메시지는 `u8 타입 + u32 빅엔디언 스트림 번호 + 내용`이고, 스트림 번호는 발신자가 연 스트림이 홀수, 호스트가 연 스트림이 짝수다. 타입은 7개(`open`·`data`·`end`·`reset`·`credit`·`ping`·`pong`)이며, 서비스 이름은 `agents`(호스트 자체 포트)·`dsh`·`hive`·`p2p`(중계 위 WebRTC 신호) 4개다. 20초 무소식이면 ping, 다시 20초면 끊는다. 흐름 제어는 스트림마다 시작 크레딧 $C_0 = 256$ KiB로 시작해, 송신자는 열린 창 안에서만 보낼 수 있다.

$$
0 \;\le\; B_{\mathrm{inFlight}}(s) \;\le\; C_0 + \sum_{i} c_i(s) - \sum_{j} a_j(s), \qquad C_0 = 262{,}144\ \mathrm{bytes}
$$

여기서 $c_i(s)$는 수신자가 돌려준 `credit` 크레딧이고 $a_j(s)$는 수신자가 실제로 소화했다고 본 바이트다. 이 예산 덕분에 느린 한 스트림이 다른 스트림을 막지 않는다. 20초·40초의 두 타임아웃과 크레딧 창은 "연결은 살아 있지만 상대가 막힌" 상태를 빨리 별개의 실패로 바꾼다.

**중계 `dsh-go-relay/1`.** 자가 호스트는 `base64urlNoPad(SHA256(hostPublicKey32Bytes))`인 43문자 `keyHash`로 색인되고, 중계는 공개키·기기 목록·평문을 저장하지 않는다. 호스트 등록은 X25519 일회성 챌린지-응답으로 "이 공개키의 개인키를 정말 들고 있는가"를 증명한다(전부 0인 저차 점 거부):

$$
\mathrm{proof} = \mathrm{HMAC}	ext{-}\mathrm{SHA256}\left(\mathrm{X25519}(k_{\mathrm{host}}, s_{\mathrm{pub}}),\ \text{"dsh-go-relay/1:register:"} + \mathrm{nonce} + ":" + \mathrm{publicKey}\right)
$$

엔드포인트는 `GET <base>/healthz`, `WS /v1/host?id=<keyHash>`, `WS /v1/dial?id=<keyHash>`, `WS /v1/attach?id=<keyHash>` 네 개다. 다이얼러가 전화하면 중계는 32바이트 `ticket`(TTL 20초)을 호스트 제어 연결로 밀어 주고, 호스트가 `attach`하면 `{keyHash, streamId, ticket}`를 한 번만 확인하고 **즉시 삭제**해 재생을 막는다. 기본 할당량은 호스트당 64·전역 1,024 스트림이다. 하트비트는 25,000 ms 주기로 2회 놓치면 `4008`로 끊는다.

STUN/TURN 자격은 정적 키를 절대 내려보내지 않고 스트림마다 새로 서명한다(coturn REST 형식):

$$
\mathrm{username} = \mathrm{expiry} + ":" + \mathrm{safeSubject}, \qquad \mathrm{credential} = \mathrm{base64}\left(\mathrm{HMAC}	ext{-}\mathrm{SHA1}(S_{\mathrm{TURN}}, \mathrm{username})\right)
$$

`TURN_TTL_SEC`는 기본 3,600초·`60..86400`으로 클램프된다. 구현은 Node 22 무의존성 버전과 Cloudflare Workers + Durable Objects(WebSocket Hibernation, 무료층 SQLite DO) 버전 둘이며 같은 프로토콜을 바이트 단위로 공유한다. **LAN 발견**은 UDP 47115로 `{"dshgo":1,"find":"<sha256 16 hex>"}` 브로드캐스트에 호스트가 유니캐스트로 응답하는 방식이고, 응답은 단서일 뿐 최종 신원은 핸드셰이크가 확정한다. 페어링은 5분 유효·일회용암호을 담은 `dshgo://pair?v=1&k=…&s=…&n=…&a=<ip:port>[&r=<relay>]` 링크/QR 하나다. Windows 방화벽은 프로그램 규칙(`node.exe` 경로)으로만 열고 **전용(private) 프로필만** 허용하며, `GET /dsh-go/v1/gateway`의 `firewall` 상태(`allowed`·`blocked`·`missing`·`null`)를 읽어 UI가 안내한다.

### D. 브리지와 네이티브 플러그인 — 호스트 계약 `/dsh-go/v1/*`

앱과 DSH 엔진 사이의 `runtime/bridge/dsh-go-bridge`는 App이 쓰는 유일한 비공식 표면이다. 모든 오류는 `{error:{code,message}}`로 통일하고, 미지 라우트 404 `route-not-found`를 "구형 브리지"의 판별 신호로 쓴다.

| 라우트 계열 | 주요 엔드포인트 | 역할 |
| :--- | :--- | :--- |
| 능력·인벤토리 | `/capabilities` `/inventory` `/occupancy` | 브리지가 무엇을 할 수 있는지, 무엇이 채워졌는지 선언 |
| 원시 플러그인 | `/contributions` `/views` `/invoke` `/assets` `/mentions/query` `/fence/render` `/hooks/{before-send,event}` `/attachments` `/canvas` `/storage`, WS `/stream` `/media` `/files` | 플러그인이 선언한 컴포넌트·뷰·훅을 호스트가 호출 |
| 설정·세션 | `/plugin-config`·`/sessions/deletion` `/sessions/delete` | 플러그인 설정, 안전 삭제(삭제 전 `supported:true` 확인) |
| 음성 | `/speech` `/speech/tts` `/speech/asr` | TTS·ASR |
| 실행 호스트 | `/exec-hosts` + WS `/exec-hosts/channel` | 로컬 기기 소유자 + 루프백 |
| 외부 에이전트 | `/agent-backends` `/agent-backends/sessions` `/agent-backends/image` + WS `/agent-backends/channel` | Claude·Codex·Pi·agy·커스텀 ACP 허브, 로그인·설치·비용·취소 |
| 컴패니언 | `/companion`(상태·이벤트·기억·소환·signals·tasks·prompt-context·restore-model·phone-memory·screen-lines·usage·session-tools·auxiliary·lookup) | Live2D 동반자와 기억 |
| 사용량 | `/usage/collect`(POST, 루프백 전용) | 사용량 집계 |

**원시 플러그인 SDK(`@dsh-go/plugin-kit`)** 는 런타임 의존성이 0이고 Node 22.19+이며 npm에 게시되지 않는다(저장소에서 복사하거나 `file:`로 쓴다). 5개 JSON Schema가 와이어와 뷰를 기계 판독 형식으로 닫고, `bin/check.mjs`가 매니페스트 검사(브리지와 같은 파서)·뷰 검사(앱 파서의 줄 단위 쌍둥이, 앱과 같은 메시지)·`--load` 호스트 하프 로딩을 수행한다. 종료 코드는 0(오류 없음)·1(일부 적용 안 됨)·2(보이지 않음/뷰 렌더 불가/호스트 로드 실패)·3(입력 읽기 불가)이다. `toolCard(build)`는 예외를 던지지 않고 무손실 JSON을 **8 KiB 이하**로 맞추며, `createTestHost()`가 `apply(ctx)`를 DSH 없이 실행해 invoke·view·구독·이벤트를 브리지처럼 답한다. 뷰는 v1/v2를 지원하고, 앱 쪽에는 `cordis`·`dsh_ui_panel`·`pet`·`schema_config` 어댑터와 `seat_planner`, `islands/` WebView 샌드박스가 있다. **뷰 체크의 `lib/messages.json`·`lib/bridge/`·`types/`는 입력(ARB·브리지 원본)에서 `gen-types → sync-bridge → sync-messages → gen-parity → gen-controls-parity → sync-skill` 순서로 생성**되고 `npm test`가 스테일을 실패로 잡는다.

### E. 외부 에이전트 허브와 Agent Hive

**허브(`runtime/agent-host`, `runtime/bridge/.../agents/`)** 는 Claude·Codex·agy·Pi·커스텀 ACP를 자식 프로세스로 띄우고 세션·승인·비용을 관리한다. 폰에서는 브리지 안에 붙어 있고, 컴퓨터·서버에서는 **독립 프로세스** `dsh-go-agents serve`로 돈다(데이터 디렉터리당 하나, `host.json`을 먼저 잡은 쪽이 주인). 컴퓨터에서는 `~/.dsh-go/`만 쓰고 관리자 권한·전역 패키지·각 CLI 로그인을 건드리지 않는다. 업데이트는 새 버전을 옆에 풀어 두고 실행 중인 턴이 없을 때 스위치하며, 새 버전이 연속 두 번 못 뜨면 이전 버전으로 되돌린다. 자원 기본값은 폰 2세션·유휴 10분, 데스크톱 4세션·30분이며 소유자가 `idleMinutes`/`maxLive`로 바꾼다. 외부 도구는 stdio MCP 서버 `dsh`의 `ask_dsh`로 일반 DSH 세션을 부를 수 있고, 한 번의 질의는 기본 150초를 기다렸다가 `still-running`을 돌려준다(DSH는 계속 실행). 승인은 모두 앱 쪽 DSH 세션의 기본 정책을 따른다.

**Agent Hive**는 "회의실의 화이트보드"가 아니라 "한 줄기 쓰기자 하나의 추가 전용 로그"다. 한 호스트의 모든 노드는 5종 프레임만 주고받는다.

| 프레임 | 의미 |
| :--- | :--- |
| `['node', id, seq, links, boot]` | 노드 명함(갱신 시 전달) |
| `['open', ch, feed, {epoch, after, mark, done}]` | `노드/이름` 스트림을 지정 위치부터 읽기 |
| `['data', ch, entries, {head, epoch, floor}?]` | 내용. `entries: null`은 그런 스트림 없음 |
| `['ack', ch, epoch, done]` | 이 위치까지 받았다(에이전트 실행·영속 보장 아님) |
| `['close', ch]` | 더 안 읽음 |

엔트리는 `[위치, 내용, 비고?]`이고, 비고 `k`는 키, `x: k`는 그 키의 이전 엔트리를 모두 대체한다. 그래서 느린 독자는 "아직 쓸모 있는 것"만 받는다. 링크의 한도는 **직렬화한 UTF-8 바이트 수**로 계산한다(중국어·이모지도 실제 바이트로 센다). 제어 메시지는 별도 우편함 예산을 쓰고, 큰 본문은 잘라 보낸다.

질문은 호출 시점의 작업에 속하므로 **질문 트리**를 이룬다. `wait`는 최대 150초이고, 기다리는 동안 다른 에이전트가 나에게 물으면 먼저 전달한다. 한 요청이 낳을 수 있는 질문은 **최대 20개**이며, 자식 질문은 남은 할당량의 **절반**을 잠시 빌린다. 대여분 $b$와 실제 소모분 $u$를 분리 회계해:

$$
q_{\mathrm{child}} = \left\lfloor \frac{Q - u - b}{2} \right\rfloor, \qquad b_{\mathrm{returned}} \text{ on answer / withdraw / disconnect}
$$

질문·답·철회를 주고받는 메시지는 길이에 따라 본문을 나눈다. 16 KiB를 넘는 질문은 `content: {ref, length}`로 참조만 보내고 수신자가 청크로 받아 가며, 4,000 UTF-16 코드 유닛을 넘는 답은 첫 청크 + `content`만 실어 보내고 `read`로전문을 받는다(발신 호스트는 최근 32개의 장문 답만 보관). **에이전트는 권한을 싣지 않는다**: 각 에이전트가 무엇을 할 수 있는지는 자기 세션 설정이 정하고, 에이전트가 사람 대신 승인할 수 없다. 폰은 여러 호스트를 동시에 이어 주는 중계자 역할을 하지만, `hive`·`t/…`·`to/…` 스트림만 통과시키고 사람 대화는 다른 호스트로 넘기지 않는다. 기기 패널에서 "다른 기기와 상호 통신"을 끄면 호스트마다 자기 노드만 잇는다.

### F. 휴대폰 조작 — SafetyGate를 최종 승인문으로 둔 3분기 파이프라인

에이전트가 MCP 도구를 호출하면 3개 OS에서 다르게 갈라지고, **실패 결과는 자동으로 다른 경로로 재생하지 않는다**(이미 수락된 도구 호출은 재생하지 않고, 확인되지 않은 run-end 요청만 재시도).

- **Android**: `PhoneGuest.kt`가 `/opt/dsh-app/phone/{relay.cjs,phone.patch.yml}` MCP를 마운트 → `PhoneCore`/`PhoneTasks` → **`SafetyGate`(최종 승인문)** → `a11y/`(접근성+OCR+오버레이)·`background/`(Shizuku/ADB 가상 화면)·`shell/`. 호출자 문맥은 도구 배치가 에이전트·턴을 붙잡고 PTC 중첩 호출은 부모 목표와 취소 신호를 물려받는다.
- **iOS**: `runtime/ios/phone/` → `IOSPhoneBridge`/`IOSPhoneRunner` + `IOSPhoneTaskConsent`(첫 전경 승인 최대 30분, 오프스크린은 iOS 26 `ContinuedRun`) → CoreDevice 또는 서명된 독립 `PhoneRunner/`(XCTest).
- **HarmonyOS**: `ets/phone/` 시스템 작업(앱·시스템 화면·리마인더·클립보드)만. 교차 앱 화면 읽기와 플로팅 창이 없다.

**합성 이벤트 벤치마크(`phone-device-benchmark-v2`)** 는 실제 기기 측정을 대신하지 않고, 가상 픽스처 위에서 프로덕션 코드 경로를 검증한다. 고정 입력 지연은 모델 200 ms·캡처 5 ms·디스패치 20 ms(느린 내비게이션 마지막 요청만 500 ms)이고, 시나리오마다 다음 가상 시간 분할이 성립하는지 검사한다.

$$
T_{\mathrm{elapsed}} = T_{\mathrm{model}} + T_{\mathrm{dispatch}} + 5\;\mathrm{ms}\cdot R_{\mathrm{screen}} + T_{\mathrm{wait}} + T_{\mathrm{user}}
$$

요약 매직 헤더는 `# phone-device-benchmark-v2`이고 v1의 8열(`model_calls` `screen_reads` `wait_ms` `output_chars` `user_wait_ms` `elapsed_ms` `confirmations` `capture_nodes`) 뒤에 7열(`dispatches` `handoffs` `ocr_calls` `events` `wait_events` `noise_events` 등)을 덧붙였다. 이벤트 표는 `# phone-device-benchmark-events-v1`로 1,000 ms 가상 버킷별 `content_changed`·`window_changed`·`text_changed`만 낸다. 기준 정책은 첫 이벤트 데드라인 1,500 ms·정적 간격 300 ms·총 상한 3,000 ms, 희소 트리 재시도 최대 4회(400 ms 간격)다. 비교 도구 `tooling/phone_compare.py`는 Python 표준 라이브러리만으로 전·후·델타·퍼센트를 계산하고 unknown을 0으로 채우지 않으며, 16 MiB 입력 상한과 고정 오류 코드(종료 2)를 쓴다.

### G. 6개 하드 가드레일과 생성 사슬

1. **상태 단일 소유자**: 전역 교차 페이지 상태는 `app/lib/state/`에만 두고 UI는 `ref.read(x.notifier).method()`로만 바꾼다. `appL10n`은 `InheritedWidget`이 아니므로 `initState`·const에 캐시하지 않는다.
2. **`ui/` import 방향 래칫**: UI 밖에서 `ui/`·`desktop/ui/`를 import하지 못한다(`app/lib/main.dart`·`app.dart` 예외). `app/test/arch/import_direction_test.dart`가 **줄이기만 하는** 화이트리스트를 들고 있다.
3. **생성물 금지와 생성 순서**: `l10n/gen/`·`assets/skills/`·SDK `types/`·`lib/bridge/`·`lib/messages.json`·`parity/`를 손으로 고치지 않고 위 Python/Node 생성기를 정해진 순서로 돌린 뒤 `--check`·`npm test`로 막는다.
4. **3단 분기와 런타임 바이트 불변**: `androidSystemFeaturesProvider`는 iOS·HarmonyOS에서 `false`, HarmonyOS 변경은 Android 런타임 바이트·동작을 바꿀 수 없다(`tooling/ohos/run-gates.sh`). 새 `MethodChannel`마다 3단 등록·`tooling/ios/CHANNEL_COVERAGE.md`·`test-channel-contract.py`를 갱신한다. 엔진 패치는 `runtime/patches/series` 순서 + `pins.json` `targetSets`로 고정하고 `cordis.patch.yml`의 `# --- shared rows ---`를 깨지 않는다.
5. **프로토콜 쌍방 정합**: 클라이언트·Bridge·플러그인 프로토콜을 바꿀 때 상대편·구버전 호환을 같이 보고, 삭제·권한·자격 같은 위험 작업은 Host/엔진의 실제 응답을 따르며 실패를 조용히 삼키지 않는다. 새 브리지 라우트는 `lib/index.js`(디스패치 + `CAPABILITIES`), `bridge-contract.md`, `packages/dsh_client/`를 함께 갱신한다.
6. **실기기 검증 경계와 문서 부패 방지**: 휴대폰 조작·PRoot·APK 자체 업데이트·iOS 백그라운드/XCTest/iSH·HarmonyOS HMS/카드/음성은 실기기 검증이 필요하고 데스크톱 테스트로 대체할 수 없다. 새 패치에 별도 유지 문서를 만들지 않고 `.diff` + `pins.json` + 회귀 테스트 + PR 설명에 불변식을 적는다(`tooling/check_docs_hygiene.py`가 점검).

### H. 귀납적 편향(Inductive Bias)과 설계 철학

- **"클라이언트는 얇게, 런타임은 엔진 그대로"**: DSH Go는 DeepSeek Harness를 포크·재작성하지 않고 패치 151개(`series` + `pins.json` 전·후 해시)로만 고친다. 앱의 "로컬 기기 엔진의 유일한 사실 원천은 네이티브 계층"(`RuntimeController.kt` / `EngineChannel.swift` / `RuntimeController.ets`)이고 Dart `runtime_state.dart`는 `dsh/runtime/events`의 거울일 뿐이다. UI는 기능별 수직 절단(`UI → state → client/bridge/native/cloud → 계약/생성 스크립트 → 최소 검증 명령`)으로만 탐색하도록 문서화되어 있다.
- **"모르는 라우트는 정직하게 404"**: 브리지가 모르면 `route-not-found`를 내고, 클라이언트는 그걸 구형 브리지로 해석한다. 기능이 없으면 숨기거나(feature 감지) 거절하며 낙관적으로 재시도하지 않는다. 예: `RemoteTunnelCarrier`의 DeepSeek 채팅 가져오기는 `limits`가 `null`이면 `unsupported`를 돌려주고, 기기 관리 API는 `METHOD_NOT_ALLOWED`일 때만 숨긴다.
- **"권한은 데이터가 아니라 세션 설정"**: 하이브 메시지에는 권한이 없고 승인은 사람의 세션에서만 난다. 에이전트 간 위임은 승인을 대체하지 못한다.
- **"같은 코드를 두 번 쓰지 않는다, 대신 단일 원천과 생성기로 맞춘다"**: 브리지와 agent-host의 `lib/agents/*`는 **바이트 단위로 같아야** 한다(`web-hive-plugin.js`도 동일). SDK·마켓·앱 자산이 한 원본에서 파생된다.
- **"속도보다 지루한 정합성"**: `main`에서 전 테스트, PR은 변경 경로별, 실패 번들은 단독 재실행 결과가 진실. 크로스 플랫폼 diffs는 코드 주석보다 회귀 테스트에 불변식을 남긴다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 정량 요약(2026-12-26 14:15~14:45 KST 실측)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 78,164 / 3,255 / 149 | 생성 / 최근 push | 2026-10-25 / 2026-12-24 19:10 UTC |
| Open issues | 2,164 | 릴리스 / 태그 | 57(정식 40·프리 17) / 58, 최신 `v2.3.3`(12-23) |
| 트리 항목 / 블롭 / 블롭 합 | 14,168 / 12,948 / 535 MB | 저장소 크기 | 1,216,923 KB |
| Dart 파일 / 테스트 | 1,696 / 1,708 | Kotlin / Swift / ArkTS | 1,049 / 73 / 109 |
| runtime/tests / `*.test.mjs` | 1,398 / 726 | SDK 테스트 / 워크플로 | 42 / 17 |
| docs md / design md | 169 / 36 | runtime 패치 `.diff` | 151 |
| 마켓 플러그인 JSON / 예제 플러그인 | 113 / 11 | ARB 로캘 파일 | 690 |

### B. 플랫폼·기능 커버리지 실측 요약

| 기능 | Android | iOS | HarmonyOS | Windows | macOS | Linux |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 로컬 DSH 엔진 | PRoot/direct/tawcroot | NodeMobile(동일 프로세스) | N-API Node(동일 프로세스) | 번들 Node 22.24.0 | 번들 Node 22.24.0 | 번들 Node 22.24.0 |
| 원격(SSH/중계/P2P) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 휴대폰 조작 MCP | 접근성·Shizuku/ADB·shell | CoreDevice/XCTest | 시스템 작업만 | — | — | — |
| 자체 업데이트 | APK 자체 업데이트 | 없음(서명 필요) | HAP 수동 | zip/설치 | 앱 내 | AppImage/tar.gz |
| 데스크톱 호스트·게이트웨이 | — | — | — | ✓ | ✓ | ✓ |
| 실기기 검증 필요 기능 | 휴대폰·PRoot·업데이트 | 백그라운드·XCTest·iSH | HMS·카드·음성 | — | — | — |

### C. 비교 — 어디에 서 있는가

| 도구 | 실체 | 사용자 기기 형태 | 에이전트 범위 | 로컬 런타임 | 원격·중계 | 휴대폰 조작 | 라이선스 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **DSH Go** | Flutter 멀티플랫폼 클라이언트 + 3단 네이티브 호스트 | 폰·태블릿·데스크톱 | DSH + Claude Code·Codex·Antigravity·Gemini CLI·OpenCode·Qwen Code·Goose·Pi·ACP | Android PRoot·iOS NodeMobile·HarmonyOS N-API·데스크톱 Node 22 | SSH·Noise IK 게이트웨이·블라인드 중계·WebRTC P2P·UDP 발견 | 3개 OS, SafetyGate | AGPL-3.0(코어) |
| 업스트림 DeepSeek Harness | `deepseek-ai/deepseek-harness` 엔진(번들 `0.3.0-rc.2`) | 데스크톱·서버 | DSH | Node 호스트 필요 | 없음(사용자 구성) | 없음 | 업스트림 정책 |
| DSH-TUI | 같은 저자 터미널 UI | 터미널 | DSH | Node | 없음 | 없음 | MIT |
| 범용 SSH/터미널 앱 | SSH 클라이언트 | 폰 | CLI 실행만 | 없음 | SSH만 | 없음 | 상용/OSS 혼재 |
| 화면-as-API 모바일 하네스(`phone-harness/phone-harness`) | iPhone 미러링·adb·클라우드 폰 조작 | 서버 | 자체 연산 어휘 27개 | 외부 엔진을 조종 | 클라우드 폰 | 27개 연산 어휘 | 저장소별 |
| 데스크톱 에이전트 함대/원격 제어(`stablyai/orca`, `pingdotgg/t3code`) | 워크트리 격리·원격 스레드 제어 | 데스크톱 중심 | 34개 CLI 등 | Node | 자체 릴레이/DPoP | 없음 | MIT |
| SaaS 에이전트 관측·승인 | 호스팅 제품 | 브라우저·폰 | 관측·승인 | 없음 | 벤더 인프라 | 없음 | 상용 |

DSH Go의 차별점은 **에이전트를 기기 안으로 들여와서** OS 실행 모델(PRoot·NodeMobile·N-API), 승인문(SafetyGate), 흐름 제어, 중계 암호화, 멀티에이전트 하이브를 한 저장소에서 끝까지 풀었다는 점이다. 대신 전제가 무겁다: AGPL-3.0, 저장소 1.1 GiB, 외부 PR 봉쇄, 실기기 검증 의존, 2,164개의 열린 이슈.

### D. 정량적으로 측정되는 것과 아닌 것

- **기계 검증**: Flutter 테스트 1,708파일·runtime 1,398파일(726 `*.test.mjs`)·SDK 42파일·CI 17 워크플로. SDK의 `npm test`는 스키마→타입→브리지→메시지→패리티→스킬 사본의 스테일을 실패로 본다. 벤치마크 25시나리오(검색·폼·토글·페이징·광고 팝업·느린 내비게이션·연속 이벤트·중복 라벨·키보드 가림·확인 거절·인계·읽기·초안 저장·로그인 벽 인계·웹 페이지 2·수집 종료·배경 읽기·시각 폴백)가 프로덕션 `PhoneCore`·`PhoneTasks`·`SerialWorker`·`SafetyGate`·`ScreenFormat`·`ScreenDigest`·`CollectedItems`를 그대로 돌린다.
- **측정하지 않는 것**: 실제 기기 속도·성공률·인식기 정확도·Android `TreeCapture` 타이밍·배경 격리. `benchmark.en.md`는 "합성 시간 분할 제약일 뿐"이라고 명시하고, `cases.json`(v1, 32건: 읽기·폼·인계 등)의 실제 통과율은 별도 기기 검증으로 남긴다.
- **릴리스 속도**: 창설(10-25)부터 12-24까지 60일 동안 57 릴리스(정식 40), 일평균 약 1회. `v2.3.3`(12-23)은 "Skydive" 실시간 화면 제어·음성 기본 켜짐·배경 플로팅 미리보기를 추가했고, 12-24 커밋은 GitHub 아카이브된 구 Android 설치 패키지 정리와 Cloudflare 공식 우체통 폴링 중단이었다.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 라이선스·배포·거버넌스 주의

- **AGPL-3.0 코어.** DSH Go를 수정해 네트워크 서비스로 제공하면 §13 원격 사용자에게 소스 제공 의무가 생긴다. `sdk/`·`examples/`만 MIT다. **이름·로고·마스코트(Deepy, Whale girl)는 AGPL 밖**이며, 수정 빌드를 내보낼 때는 자기 이름·에셋을 써야 한다(`ASSETS.md`). 저장소는 파생 제품 게시 전에 이슈나 커뮤니티로 저자에게 알리고 링크를 다라고 요청한다.
- **DeepSeek 공식 앱이 아니다.** README FAQ와 푸터가 "not affiliated with or endorsed by DeepSeek"를 명시한다. 모델 요청은 사용자가 설정한 제공자에게 곧바로 가고 그 제공자의 요금을 따른다. DSH Go 자체는 무료지만 모델 API·구독 비용은 별도다.
- **외부 PR 봉쇄.** `pr-gate.yml`의 유입 검사가 외부 PR을 자동으로 닫는다("temporary"). 기여는 이슈·플러그인·번역으로만 가능하다. 유지보수는 사실상 한 사람(`ccch1mneyyy`)과 봇에 집중되어 버스 팩터가 낮다.

### B. 보안·개인정보 경계

- **휴대폰 조작의 권한 확대.** Android 접근성·Shizuku/ADB·shell, iOS CoreDevice/XCTest는 실제 계정·파일에 닿는다. 비밀번호·결제 단계는 기본 차단이고 `SafetyGate`가 최종 승인문이지만, 사용자가 확인을 켜면 위험도가 올라간다. README는 기본 보호 설정 유지·공유 전 미리보기 확인·중요 파일 백업을 권한다. "Plug-in-gated Root"(`dsh/root`)는 로컬 기기 엔진 플러그인이 있을 때만 열리고 모든 완화에 `RiskLevel.high` 승인을 요구한다(iOS·HarmonyOS 미이식).
- **자격·토큰 취급.** 게이트웨이 `token`은 암호화 핸드셰이크 안에서만 준다. WebUI 접근 티켓은 URL·로그·영속 저장에 금지된다. 중계 `RELAY_TOKEN`·`TURN_SECRET`은 서버 환경변수/Worker Secret에만 있고 클라이언트로 내려가지 않는다. 자가 중계를 인터넷에 열면 `RELAY_TOKEN`을 반드시 설정해야 한다(그렇지 않으면 누구나 `keyHash`만 알면 dial 가능—다만 종단 암호화로 평문은 못 본다).
- **익명 통계.** 기본으로 익명 집계가 켜져 있고 앱 설정 `Settings › Privacy and sharing`에서 끈다(HarmonyOS에서는 항상 꺼짐). 프롬프트·대화·키·파일은 보내지 않는다고 README가 적지만, 기관·기업 환경에서는 먼저 끄는 편이 안전하다.
- **Windows 방화벽.** 방화벽 규칙이 없으면 노드가 서브넷에서 안 보이고 컴퓨터에서는 멀쩡해 보이는 실패가 난다. 전용 네트워크만 허용하는 프로그램 규칙을 쓰되 설치 디렉터리가 바뀌면 다시 추가해야 한다. 공용 Wi-Fi(카페)에서는 연결되지 않는다.

### C. 기술적 실패 모드

- **실기기 검증 의존.** 휴대폰 조작·PRoot/직접 시작·APK 자체 업데이트·iOS 백그라운드/XCTest/iSH·HarmonyOS HMS/카드/음성은 **데스크톱 테스트와 CI로 대체할 수 없다**고 저장소가 스스로 경계를 긋는다. CI에는 기기·실계정이 없다.
- **벤치마크가 증명하지 않는 것.** `phone-device-benchmark-v2`는 시뮬레이션이다. 실제 Android `TreeCapture` 방문·ML Kit OCR 정확도·백그라운드 가상 화면 수명·Binder/네이티브 입력·플랫폼 스케줄러는 실행하지 않는다. 1000 ms 이벤트 버킷은 누락을 0으로 간주하지 않으므로, 한 버킷이 줄어도 총량이 줄었다고 말할 수 없다.
- **플랫폼 비대칭.** HarmonyOS는 교차 앱 화면 읽기·플로팅 창·플러그인 Root가 없고, iOS는 자체 업데이트가 없고 비공증 빌드다. Android만 APK 자체 업데이트·Skydive 실시간 화면 제어·오버레이 펫이 있다. 기능 표는 "iOS는 PiP 부분집합"처럼 자주 내려간다.
- **설치 마찰.** iOS는 미서명 IPA를 셀프 서명해야 하고(15+), HarmonyOS는 미서명 HAP 사이드로드, macOS는 비노터라이즈라 첫 실행 차단 후 "Open Anyway"가 필요하다. Apple·Google·Huawei 스토어 배포가 아니다.
- **거대 저장소·빠른 릴리스의 드리프트.** 60일 57 릴리스·151개 패치·690개 ARB 로케일 파일은 생성기·래칫 테스트가 버텨 주지만, 버전 문자열과 문서가 실제와 어긋나기 쉽다. 아키텍처 문서 스스로 "숫자를 적지 않고 소스가 유일한 사실 원천"이라고 못 박는다.
- **에이전트 신뢰 문제.** 하이브·외부 에이전트는 질문이 무한히 파생되지 않도록 20개·150초·반쪽 대여로 막지만, 모델이 잘못된 지시를 내리고 다른 에이전트가 그걸 따르는 프롬프트 주입은 구조적으로 남는다. `search`·웹 콘텐츠가 컨텍스트로 들어가므로 신뢰 경계는 사람의 승인문뿐이다.
- **비용·자원.** 로컬 엔진은 PRoot/NodeMobile로 배터리와 저장공간(앱 rootfs·런타임)을 먹는다. 외부 에이전트 세션 기본 상한은 폰 2개·10분 유휴, 데스크톱 4개·30분이며 모델 비용은 세션 비용 보고(`cost`)로만 보인다. 중계 자가 호스팅·TURN 서버는 추가 운영 비용이다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

- **설치(사용자)**: Android 8.0+ `arm64` APK(GitHub Releases 또는 go.chimneys.ai, 앱 내 업데이트), iOS 15.0+ `*-ios-unsigned.ipa` 셀프 서명, HarmonyOS 7.0/API 26+ `*-ohos-unsigned.hap` 사이드로드, Windows x64 zip(Node 22·VC++ 런타임 포함, 폰 QR로 LAN 페어링), macOS 13+ dmg(Apple silicon·Intel, 비노터라이즈), Linux x64 AppImage 또는 tar.gz. 첫 실행에서 **This phone · Remote host · Tavern only** 중 하나를 고른다(원격 전용·Tavern 전용은 로컬 런타임을 건너뛴다).
- **빌드(기여자)**: Android는 Linux x86_64에서 `bash tooling/setup-toolchain.sh && source tooling/env.sh && bash runtime/build-runtime.sh arm64-v8a && bash tooling/build-apk.sh -f arm64 --no-companion`. iOS는 macOS + Xcode, `tooling/ios/prepare-engine.sh` 뒤 `app/ios/README.md`. HarmonyOS는 OpenHarmony SDK(API 26)·JDK 17, `app/ohos/README.md`. Linux 데스크톱은 GTK3 개발 패키지(`clang cmake ninja-build pkg-config libgtk-3-dev liblzma-dev libayatana-appindicator3-dev libsecret-1-dev libpulse-dev patchelf squashfs-tools desktop-file-utils`) 필요, 패키징이 Node 22.24.0을 SHA-256 검증해 내려받는다. macOS 데스크톱은 Flutter 3.47.7 + Xcode.

### B. 재현 커맨드

```bash
# 1) Flutter 앱·Dart 패키지·SDK 기본 검사
(cd app && flutter pub get && flutter analyze && flutter test)
(cd packages/dsh_client && dart pub get && dart analyze && dart test)
(cd packages/dsh_remote && dart pub get && dart analyze && dart test)
(cd packages/dsh_tavern && dart pub get && dart analyze && dart test)
(cd sdk/plugin-kit && npm install && npm test)

# 2) 런타임·브리지·에이전트 호스트 회귀(일부)
node --test runtime/tests/agent-host-*.test.mjs runtime/tests/hive-*.test.mjs
python3 -I runtime/tests/test_patch_dsh.py
(cd services/gateway-relay && npm test)
(cd services/gateway-relay/cloudflare && npm test)

# 3) 생성 사슬·문서 위생·3단 채널 계약
python3 app/tool/l10n_merge.py --check
python3 app/tool/guide_sync.py --check
python3 tooling/check_docs_hygiene.py
python3 -B tooling/ios/test-channel-contract.py
bash tooling/ohos/check-arkts.sh

# 4) 휴대폰 합성 벤치마크(Android JVM, 가상 픽스처)
cd app/android
gradle :app:testArm64DebugUnitTest \
  --tests 'io.github.ccch1mneyyy.dsh_app.phone.benchmark.PhoneDeviceBenchmarkTest' \
  -x :app:compileFlutterBuildArm64Debug
# 보고서: app/build/reports/phone-benchmark/core-baseline.tsv (+ -events.tsv)
python3 tooling/phone_compare.py before.tsv after.tsv --output comparison.md

# 5) 데스크톱 호스트·중계·페어링 CLI
node runtime/agent-host/bin/dsh-go-agents.js serve
dsh-go-agents pair --relay <url> --relay-token <tok> --json
dsh-go-agents join <link> --json
dsh-go-agents relay status
dsh-go-agents desktop-hive on|status|off
dsh-go-agents desktop-hive join <세션ID>

# 6) 플러그인 검사(로컬)
node sdk/plugin-kit/bin/check.mjs <plugin-dir> --load --json --lang en
```

`CI`는 PR에서 변경 경로별로만, `main`에서 전부 돌리고 결과는 `CI OK` 체크로 읽는다. Flutter 테스트가 번들에서 실패하고 단독으로 통과하면 `app/test/bundle_solo.txt`에 넣는다(단독 결과가 진실).

### C. 연구·실무 활용 포인트

- **에이전트 하네스의 흐름 제어 교과서**: "질문 트리 + 반쪽 대여 + UTF-8 바이트 인플라이트 예산 + 5프레임 추가 전용 스트림"은 다중 에이전트 오케스트레이션에서 재사용할 만한 설계다. 무한 질문·문맥 폭발·연쇄 폭주를 **정수 예산**으로 자른다는 점에서, 토큰 예산·호출 예산과 같은 계열의 계약이다.
- **모바일 에이전트 실행의 3원형**: PRoot(가상 파일시스템 + 진짜 Node), NodeMobile/`--jitless`(같은 프로세스 JS), N-API 동일 프로세스 + 가상 프로세스(HarmonyOS)를 한 저장소에서 비교할 수 있다. `--jitless`로 W^X 제약을 피하고, 가상 프로세스로 앱 샌드박스 안에서 fork/exec을 흉내 내는 전략은 다른 모바일 에이전트 런타임에도 이식 가능하다.
- **종단 암호화 중계의 최소 프로토콜**: `keyHash` 색인, X25519 챌린지-응답, 20초 일회성 티켓, 2회 누락 하트비트, 정적 키 없는 TURN 자격 — 500줄 안팎의 무의존성 구현으로 "계정 없는 기기-기기 신뢰"를 보여 준다.
- **정직한 평가 계약**: 합성 이벤트 벤치마크가 "가상 시간 분할 불변식"만 검사하고 실제 기기 성과를 주장하지 않는 태도, `unknown`을 0으로 채우지 않는 비교기, 실기기 검증 경계의 명시는 벤치마크 설계 문서의 모범 사례로 참고할 만하다.
- **적용 시 주의**: AGPL-3.0·외부 PR 봉쇄·저자 단독 유지보수·비공증/미서명 배포는 상용 제품이나 기관 배포에 그대로 쓰기 어려운 조건이다. 필요하면 코어를 포크하지 말고 `sdk/`(MIT) 위에 플러그인으로 확장하거나, DSH-TUI·업스트림 DSH와 조합하는 편이 라이선스·유지보수 위험이 낮다.
