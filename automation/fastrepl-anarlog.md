# 🎙️ anarlog: 봇 없이 기기 오디오로 회의를 적는 로컬 우선 AI 메모장 — 512/128 STFT 2단 ONNX AEC, Silero VAD 청크 정책, 143개 Rust 크레이트와 SQLite·MCP 계약

- **Repository**: [fastrepl/anarlog](https://github.com/fastrepl/anarlog)
- **Stars**: ⭐ 10,610 (forks 888, watchers 36, open issues 21 — 이슈·토론은 닫혀 있어 버그는 Discord로 접수, created 2024-12-09 02:51 UTC, last push 2026-12-19 02:53 UTC, 기본 브랜치 `main`, 릴리스 `desktop_v2.0.20`(2026-12-18)·`desktop_v2.0.19`·`desktop_v2.0.18`, GitHub 언어 Rust, 저장소 트리 5,533개 파일, 크레이트 143개). 홈페이지는 [anarlog.so](https://anarlog.so), 문서는 [docs.anarlog.so](https://docs.anarlog.so)이며 정식 명칭 이력은 Hyprnote → char → anarlog다.
- **Category**: `Automation` / Local-first Meeting Notepad, On-device Audio Capture & Agent Access
- **Project**: Fastrepl(공동 개발 및 엔터프라이즈 지원). 상업 제품 `char`(AI 할 일 메모장)와 별도로 anarlog는 커뮤니티 클라이언트를 MIT로 유지한다. macOS 15 이상(Apple Silicon·Intel), Linux(Debian·Ubuntu APT 저장소, AppImage, `.deb`, Arch PKGBUILD, 베타), Windows x64(설치 파일·Microsoft Store, 베타).
- **License / Runtime**: 커뮤니티 애플리케이션 **MIT**, `enterprise/` 소스 공개·상용 라이선스(`LICENSE.enterprise`). 데스크톱 2.0은 Rust **GPUI** 네이티브 셸(Tauri+시스템 WebView 대체). 로컬 개발은 Node.js 22 이상, pnpm 11.1.1, Rust(`rust-toolchain.toml`), process-compose 1.122.0 이상이며 Apple Silicon은 Xcode Metal Toolchain이 필요하다.
- **Key Themes**: 기기 오디오 직접 캡처(봇 참가 없음), 512/128 STFT 2단 ONNX 음향 에코 제거(AEC), Silero v6.2 VAD(512샘플=32 ms)와 발화 청크 정규화(최소 200 ms·병합 간격 100–250 ms), 온디바이스 Whisper/Soniqo/Apple Speech와 로컬 LLM(Ollama·LM Studio), 로컬 SQLite 저장 및 선택적 E2EE CloudSync, `anarlog` CLI 겸 로컬 MCP 서버 13도구, GPUI 재작성(콜드 런치 4,404.8 → 248.7 ms, 유휴 메모리 985.1 → 52.2 MiB)

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

AI 회의 노트 제품은 세 가지 축에서 서로 다른 선택을 한다. **누가 참석하는가**(전용 봇이 회의에 들어가는가, 아니면 기기 오디오를 직접 캡처하는가), **어디서 처리하는가**(클라우드 전사·요약인가, 온디바이스 모델과 사용자 LLM인가), **어디에 저장하는가**(계정 소유 워크스페이스인가, 로컬 SQLite인가). anarlog는 세 축 모두에서 "기기 우선(local-first)" 쪽을 택한 Granola·Otter의 오픈소스 대안이다.

1. **봇 참가의 사회적·권한 비용**. 회의 참가자 목록에 노트 봇이 보이면 호스트 승인·녹음 동의 절차가 매번 붙고, 봇이 참석하지 못한 통화는 기록되지 않는다. anarlog는 마이크 입력과 시스템 루프백(스피커 출력)을 기기 안에서 동시에 읽어 봇 없이 회의를 잡는다. 대신 같은 기기에서 재생되는 소리가 마이크로 다시 들어오는 **음향 에코**와, 내 발화와 상대 발화가 겹치는 **중첩 발화** (double-talk)를 소프트웨어에서 처리해야 한다.
2. **긴 회의에서의 전사 비용과 경계 품질**. 무음 구간까지 전부 전사기에 넘기면 비용과 지연이 커지고, 짧은 발화를 낱개 청크로 쪼개면 문맥이 깨진다. 발화 구간만 골라내되(에너지가 아니라 VAD 확률 기반), 짧은 청크를 앞뒤와 병합하는 정책이 필요하다.
3. **데이터 주권과 클라우드 경계**. 회의 원문은 개인·조직의 민감 정보이고, 계정 기반 저장은 서비스 지역·보존 정책·암호화 경계가 따라온다. anarlog는 노트·전사를 로컬 SQLite와 로컬 파일로 두고, 클라우드(미국)는 선택 기능으로 분리한다. Pro의 CloudSync는 기본 켜짐이지만 종단간 암호화가 끝난 뒤 시작하고 설정에서 끌 수 있다.
4. **에이전트 접근 표면의 부재**. 회의록을 다른 에이전트가 읽게 하려면 SQLite 파일을 직접 열게 하는 수밖에 없는데, 스키마 호환성을 깨뜨리고 쓰기 범위를 통제할 수 없다. anarlog는 데스크톱 DB를 읽는 **로컬 CLI 겸 MCP 서버**를 제공하고, 쓰기는 "제안(staged proposal) → 사람이 데스크톱에서 적용·거절"의 한 방향 경로만 열어 둔다.

저장소 README의 경쟁 제품 대조(2026-12 벤더 공개 페이지 기준)는 다음과 같다.

| 항목 | anarlog | Granola | Otter |
| :--- | :--- | :--- | :--- |
| 통화 내 봇 | 없음, 기기 오디오 캡처 | 없음, 실시간 전사용 기기 오디오 캡처(녹음 미보관) | 선택(Otter Notetaker 참석), 데스크톱 앱은 봇 없이 녹음 |
| 회의 저장 위치 | 내 컴퓨터의 로컬 SQLite | Granola 계정, 미국 AWS | Otter 워크스페이스, AWS |
| 전사·AI | 온디바이스 모델, 로컬 서버, 내 API 키, 선택적 Anarlog Cloud(미국) 중 선택 | Granola 클라우드, BYOM 불가 | Otter 클라우드, 데스크톱·오프라인 녹음도 업로드 전사 |
| 소스코드 | MIT, GitHub 공개 | 오픈소스 라이선스 없음 | 오픈소스 라이선스 없음 |

README가 직접 인정하는 anarlog의 열위도 분명하다. Otter Notetaker는 사용자가 불참한 통화에 대신 참석할 수 있고, Granola는 공유·AI 강화 노트용 관리형 워크스페이스를 제공하며, 둘 다 SOC 2 Type II 보고서를 갖고 있다. anarlog는 SOC 2·ISO 27001·HIPAA를 주장하지 않고, 선택적 클라우드가 미국에서 돈다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 모노레포 143개 크레이트

저장소는 데스크톱 앱과 호스팅 서비스를 한 트리에 둔다. 파일 수 기준으로 `apps/desktop-gpui` 1,103개, `apps/web` 682개, `apps/mobile` 421개, `crates/db-app` 192개, `supabase/migrations` 183개, `crates/owhisper-client` 134개 순이다.

| 영역 | 경로 | 역할 |
| :--- | :--- | :--- |
| 데스크톱 셸 | `apps/desktop-gpui` | GPUI 네이티브 앱(노트 편집기, 전사·오디오 창, 미팅, 제품 설정). 자체 Cargo 워크스페이스와 `rust-toolchain.toml` |
| 웹 | `apps/web` | anarlog.so 웹사이트·계정 포털·공유 노트 페이지 |
| API | `apps/api` | 선택적 호스팅 서비스(AI, 동기화, 공유, 연동) |
| CLI/MCP | `apps/cli` | `anarlog` 실행 파일 하나가 CLI와 stdio MCP 서버를 겸함(`anarlog mcp`) |
| 모바일·워치 | `apps/mobile`, `apps/watch/apple` | iOS·Android 클라이언트, watchOS 동반 앱 |
| 라이브러리 | `crates/*` (143개) | 오디오 캡처·전사·화자 분리·저장·동기화·서비스 |
| 스킬 | `skills/anarlog` | CLI·MCP 서버용 공개 에이전트 스킬 |
| 엔터프라이즈 | `enterprise/` | 소스 공개·상용 라이선스 컴포넌트 |

### B. 캡처 → 청크 → 전사 → 저장 파이프라인

마이크·루프백 캡처는 `crates/listener-core`의 액터(source → listener → recorder → session)가 맡고, VAD 기반 청킹은 `crates/audio-chunking`, 전사는 `crates/transcribe-*`와 `owhisper-client`(52개 어댑터), 배치 화자 분리는 `crates/listener2-core`·`crates/pyannote-local`(ONNX, CoreML·DirectML 백엔드), 저장은 `crates/db-app`(SQLite 마이그레이션 192개)이 담당한다. 회의 시작·종료는 `crates/detect`가 마이크 사용, 통화 앱(Zoom), 절전, 화면, 언어 같은 신호로 감지한다.

### C. 2단 ONNX 음향 에코 제거 — 512/128 STFT 마스크와 시간영역 재구성

`crates/aec`는 마이크 입력 $x$와 루프백(스피커) 참조 $\ell$을 16 kHz로 받아, 블록 $N = 512$, 홉 $H = 128$(겹침 384샘플, 4배 중첩)로 프레임을 자른다. 두 ONNX 세션(`model_128_1/2.onnx`, 상태 특징 크기 128이 기본, 256·512 빌드 기능)을 순서대로 쓰는 2단 구조다.

첫째 단계는 **STFT 크기 스펙트럼 마스크**다. 현재 마이크 프레임과 루프백 프레임의 FFT 크기를 상태와 함께 Model 1에 넣어 주파수별 마스크 $M_k$와 다음 상태 $s_1^{(k+1)}$를 얻는다.

$$
X_k(f) = \mathcal{F}\lbrace x[kH : kH + N] \rbrace(f), \qquad L_k(f) = \mathcal{F}\lbrace \ell[kH : kH + N] \rbrace(f)
$$

$$
\left( M_k, s_1^{(k+1)} \right) = g_\theta\left( \lvert X_k \rvert, \lvert L_k \rvert, s_1^{(k)} \right)
$$

복소 스펙트럼에 마스크를 곱해 역 FFT한 뒤 $N$으로 나눠 시간영역 추정 블록 $e_k$를 만든다. 둘째 단계는 마이크와 루프백의 **시간영역 파형**을 직접 받아 잔여 에코를 정리한다.

$$
E_k(f) = M_k(f) X_k(f), \qquad e_k = \frac{1}{N} \mathcal{F}^{-1}(E_k)
$$

$$
\left( o_k, s_2^{(k+1)} \right) = g_\psi\left( e_k, \ell[kH : kH + N], s_2^{(k)} \right)
$$

출력 블록은 시프트 버퍼에 겹쳐 더해진다(중첩-가산, overlap-add).

$$
y[n] = \sum_{k} o_k[n - kH]
$$

마지막으로 출력 절댓값 최댓값이 1을 넘으면 $\max \lvert y \rvert > 1$일 때 $y \leftarrow 0.99 y / \max \lvert y \rvert$로 정규화해 클리핑을 막는다. 스트리밍(`process_streaming`)은 상태를 유지하고, 오프라인(`process`)은 앞뒤에 $N - H$ 샘플을 패딩한 뒤 가운데 구간만 잘라 낸다. 단위 테스트는 `fft_size 512, hop_size 128, sample_rate 16000` 설정의 스펙트럼 스냅샷(`spectral_config`/`tolerances`)을 세 입력 파일(자체 회의, 중첩 발화, 별도 화자)에 대해 128·256·512 특징과 배치·스트리밍 모드로 비교한다.

### D. Silero VAD와 발화 청크 정책

VAD는 임베드된 **Silero v6.2 ONNX**(`silero_v6.2.onnx`)를 쓴다. 프레임은 16 kHz에서 512샘플(32 ms), 64샘플 컨텍스트와 128차원 상태를 함께 넘긴다. 프레임을 16 kHz가 아니면 `UnsupportedSampleRate` 오류로 거부하는 엄격한 계약이다. 전사 상태 전이(`SpeechStart`/`SpeechEnd`)에서 발화 구간만 청크로 뽑고, 다음 정규화 정책을 적용한다.

1. **짧은 발화 병합**: 검출된 발화 샘플 수가 200 ms(`MIN_DETECTED_SPEECH_MS`) 미만이면 직후 청크와 합친다.
2. **병합 허용 간격**: 두 청크 사이 간격이 $g_{\max}$ 이하이면 사이 무음을 0으로 채워 이어 붙인다.
3. **간격 상한**: `redemption_time`을 100 ms에서 250 ms 사이로 자른 값을 상한으로 쓴다(`MAX_SHORT_CHUNK_MERGE_GAP_MS = 250`).

$$
g_{\max} = \min\left(250\text{ ms}, \max\left(100\text{ ms}, T_{\text{redemption}}\right)\right)
$$

결과 청크는 시작·끝 샘플 인덱스를 보존하므로 전사 결과를 원본 타임라인에 되돌려 놓을 수 있다. 청크의 `detected_speech_samples`를 따로 들고 다니는 이유는 패딩을 포함한 청크 길이가 아니라 실제 발화 길이로 짧음을 판정하기 위해서다.

### E. 전사와 요약·채팅의 분리 — "전사 엔진과 언어모델을 따로 고른다"

anarlog는 **오디오 → 전사**와 **전사 + 메모 → 요약·제목·채팅**을 두 개의 독립 설정으로 나눈다. 하나를 바꿔도 다른 하나는 그대로다.

| 단계 | 설정 | Anarlog Cloud(선택, 미국) | 로컬 또는 BYOK |
| :--- | :--- | :--- | :--- |
| 오디오 → 전사 | AI → Transcription | 관리형 Pro(Cloud)는 라이브·배치 모두 Soniox 6 선호, Deepgram Nova 3 1차 폴백, 언어·모드에 따라 다른 폴백 | 지원 Apple Silicon Mac의 라이브 Soniqo·Apple Speech, Apple Silicon·Windows·Linux의 배치 Whisper, 선택한 전사 제공자·모델 |
| 전사 + 메모 → 요약·제목·채팅 | AI → Summaries and chat | 관리형 Auto(Pro Cloud 표시)는 OpenRouter 경유 최신 Claude Sonnet 별칭 | 선택한 API, 구독, OpenAI 호환 로컬 서버(Ollama 등), 자격이 되는 Apple Intelligence |

- **라이브 온디바이스 전사**(Soniqo, Apple Speech)는 Apple Silicon Mac 한정이다. x86-64의 내장 Whisper 로컬 엔진은 AVX2·FMA·F16C·BMI2 CPU에서 돌며 라이브가 아니라 **배치**로 전사한다. `whisper-*`·`am-*` 모델은 라이브 지원 판정에서 명시적으로 `false`다.
- `owhisper-client`는 Argmax·Soniox·Fireworks·Deepgram·AssemblyAI·OpenAI·OpenRouter·Gladia·ElevenLabs·DashScope·Mistral·ZoomScribe·Meta·Xai·SmallestAI·WisprFlow·Google Generative AI·Groq·Together·Azure Speech·Aws Transcribe·Cohere·Cartesia 등 52개 어댑터 디렉터리를 갖고, 언어·모델별 라이브·배치 지원 행렬을 코드로 판정한다(테스트 예: `zoom-scribe-multilingual`은 `de-DE`·`ko-KR` 지원, `soniqo-parakeet-batch`는 `fr` 지원·`ko` 미지원).
- 내장 Whisper 로컬 서버는 `ws://.../v1/listen?channels=1&sample_rate=16000` WebSocket과 `POST /v1/listen`(SSE 또는 JSON) 두 경로를 제공하며, 모델 로드 실패는 업그레이드 전 HTTP 500 JSON(`model_load_failed`)으로 돌려준다.

### F. 로컬 데이터 모델과 동기화 경계

핵심 스키마(`20260710223922_canonical_data_model.sql`)는 `organizations`, `humans`, `sessions`, `session_documents`, `transcripts`, `session_participants`, `action_items`, `session_attachments`, `tags`, `session_tags`, `entity_mentions`, `chat_groups`, `chat_messages`, `daily_notes`, `app_settings` 등으로 이뤄지고, 그 위에 FTS 검색 인덱스(문서·트랜스크립트·인물·조직 트리거), E2EE 복제(`e2ee_replica`·`e2ee_dirty_rows`), CloudSync 투영·공유 세션 캐시, 음성지문(voiceprint) 예시·후보 마이그레이션이 얹힌다. 노트·전사는 로컬 SQLite, 녹음은 로컬 파일이고 Markdown 내보내기를 지원한다. Pro의 CloudSync는 종단간 암호화 설정이 끝난 뒤에야 시작하며, 설정 → Notes and sync에서 끌 수 있다.

### G. CLI·MCP 계약 — 읽기는 자유, 쓰기는 제안만

`anarlog` 실행 파일은 대화형 CLI와 로컬 MCP 서버(stdio)를 겸한다. MCP 서버는 포트를 열지 않고 회의 데이터를 anarlog 서버로 보내지 않는다. 도구는 13개다.

| 분류 | 도구 | 계약 |
| :--- | :--- | :--- |
| 읽기 | `list_meetings`, `list_folders`, `get_meeting`, `get_meeting_transcript`, `get_recurring_meeting_history`, `export_meeting` | 로컬 읽기, 멱등, `read_only_hint = true`. 폴더 경로·반복 시리즈 ID로 범위를 좁힘. 전사 페이지는 기본 200단어, 상한 500단어, `next_offset`로 이어 읽기 |
| 쓰기(제안) | `propose_summary_edit`, `propose_memo_edit`, `list_proposals`, `get_proposal`, `decline_proposal` | 요약·메모 전체 교체안을 통합 diff와 함께 보류 상태로 저장. 사람이 데스크톱에서 적용하거나 거절해야 반영됨. 적용된 제안은 거절 불가 |
| 가져오기 | `import_recording`, `get_recording_import` | 로컬 오디오 파일로 회의 생성. 실행 중인 데스크톱 앱과 설정된 제공자(유료 쿼터 가능)를 사용. `request_key` 멱등, `get_recording_import`로 `processing_status`·`summary_status` 폴링 |

CLI 하위 명령은 `auth login|status|logout`, `doctor`, `meetings --source local|cloud`(list·get·transcript·folders·history·export·import·note·delete·capabilities·hold-list·hold-export·pilot-usage 등), `proposals create|list|show|decline`, `mcp`다. `--json doctor`가 준비 상태를 확인하고, 쓰기 명령(`proposals create/decline`, `meetings import`, `mcp`)은 `needs_write`로 표시된다. MCP 참조 문서는 프로토콜 `2026-07-28`을 지원하며 이전 클라이언트와 호환된다. 공개 스킬(`skills/anarlog`)은 SQLite를 직접 질의·수정하지 말고 CLI·MCP만 쓰도록 명시하고, 로컬 데이터가 없을 때만 읽기 전용 Cloud MCP로 넘어가도록 라우팅 규칙을 정한다.

### H. Anarlog 2.0 — Tauri·WebView에서 Rust GPUI로

2.0은 Tauri와 시스템 WebView 셸을 `apps/desktop-gpui`의 네이티브 Rust UI(GPUI, `zed-industries/zed` 커밋 `053d91c` 위에 Fastrepl 코너 스무딩 패치)로 바꿨다. 노트는 같은 로컬 SQLite를 그대로 쓴다. README가 공개한 macOS 비교(1.4.35 대비)는 다음과 같다.

| 측정(macOS) | 1.4.35 | 2.0 |
| :--- | ---: | ---: |
| 콜드 런치(노트 5,000개 목록) | 4,404.8 ms | 248.7 ms |
| 유휴 메모리(창 표시) | 985.1 MiB | 52.2 MiB |

내부 구조는 두 스레드 Tokio 실행기와 별도 코디네이터 스레드, 64항목 FIFO 수용 큐, 페이지당 456행·최대 8페이지·8 MiB 페이로드 예산의 라이브러리 캐시, `PRAGMA data_version` 기반 읽기 전용 연결 무효화, SQLite 커밋 훅 대신 직렬화된 쓰기로 반응형 구독에 전달하는 `db-reactive`로 이뤄진다. 단, 저장소는 "릴리스 준비 완료가 아니며 배포 기본값을 바꾸지 않는다"고 명시하고, 채널 빌드는 서명 리허설을 거치지 않았다고 적는다.

### I. 실행·설치 커맨드(README·문서 기준)

```bash
# macOS 15 이상
brew install --cask anarlog

# 소스에서 CLI 빌드(Mac App Store 빌드에는 CLI가 빠져 있음)
cargo install --locked --path apps/cli
anarlog --version

# MCP 클라이언트(stdio) 연결
# { "mcpServers": { "anarlog": { "command": "anarlog", "args": ["mcp"] } } }
anarlog mcp

# 로컬 개발(저장소 루트)
pnpm install --frozen-lockfile
pnpm dev:desktop
bash scripts/setup-linux.sh   # Debian·Ubuntu 툴체인·시스템 패키지 설치
```

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 처리 위치와 프라이버시 경계의 정량 비교

| 워크플로 단계 | 실행 위치 |
| :--- | :--- |
| 오디오 캡처·녹음 | 내 기기 |
| 전사 | 온디바이스 모델·로컬 서버 또는 사용자가 고른 제공자 |
| 노트·전사 저장 | 로컬 SQLite + 로컬 파일 |
| AI 요약·채팅 | 로컬 모델, 내 API 키, 선택적 Anarlog Cloud(미국) |
| 동기화 | Pro 미사용 시 로컬 전용. Pro는 CloudSync 기본 켜짐, E2EE 뒤 시작, 설정에서 끔 |
| 공유 | 공유할 때만. 노트 공유는 제목·시간·참가자·요약을 보내고 요약을 계속 갱신하며 **Share audio**를 켜야 녹음을 첨부. 폴더 공유는 지시문과 안의 모든 노트(요약 또는 노트 본문)를 녹음 없이 전송 |

웹 검색이 포함된 채팅은 검색 질의만 Anarlog 호스팅 서비스로 나간다는 점이 로컬 경계의 예외다.

### B. 오픈소스 회의 노트 중 이 저장소의 차별점

| 비교 축 | anarlog | 일반 SaaS형 AI 노트 | 로컬 전사 전용 도구 |
| :--- | :--- | :--- | :--- |
| 설치·소스 | MIT, 포크·감사·직접 빌드 가능 | 비공개 | 도구별 라이선스 |
| 봇 유무 | 없음(기기 오디오) | 봇 참석 선택 또는 필수 | 없음 |
| 전사 선택 | 온디바이스(live/batch)·로컬 서버·52개 클라우드 어댑터·관리형 | 벤더 고정 | 엔진 1–2개 |
| 에코 처리 | 2단 ONNX AEC 내장(상태 128/256/512) | 클라이언트 내부 비공개 | 대개 없음 |
| 저장 형식 | SQLite + 로컬 파일 + Markdown 내보내기 | 계정 DB | 파일 |
| 에이전트 접근 | CLI 겸 로컬 MCP 13도구, 쓰기는 제안-승인 | 공개 API 유무에 따름 | CLI만 |
| 엔터프라이즈 | `enterprise/` 별도 상용 라이선스 | 완제품 | 해당 없음 |

### C. 수치로 확인되는 것들

- **2단계 재작성 효과**: 노트 5,000개 목록 콜드 런치 4,404.8 → 248.7 ms(약 17.7배 단축), 유휴 메모리 985.1 → 52.2 MiB(약 18.9배 감소). README는 Linux·Windows 결과와 테스트 픽스처·주의점이 별도 블로그에 있다고 밝힌다.
- **에코 제거 설정 공간**: 블록 512·홉 128(16 kHz), 상태 특징 128/256/512의 3개 빌드, 입력 3종(자체 회의·중첩 발화·별도 화자) × 모드 2종(배치·스트리밍) = 스냅샷 18개가 저장소에 있다.
- **VAD 정책 상수**: 프레임 512샘플(32 ms), 최소 발화 200 ms, 병합 간격 상한 $\min(250, \max(100, T_{\text{redemption}}))$ ms.
- **제공자 폭**: `owhisper-client` 어댑터 디렉터리 52개, MCP 도구 13개(읽기 6·제안 5·가져오기 2), 라이브 지원 제공자 목록 17개·배치 지원 제공자 목록 28개(코드의 `suggest_providers_for_languages_*`).
- **스키마·마이그레이션**: `crates/db-app/migrations` 192개 파일, `supabase/migrations` 183개 파일.
- **커뮤니티 규모**: 스타 10,610·포크 888(조회 2026-12-19). 저장소 크기 962,722 KB(대용량 바이너리·테스트 오디오·모델 포함).

### D. MCP의 안전 계약 — 읽기와 쓰기의 비대칭

MCP 계약 테스트는 13개 도구 이름 집합을 스냅숏으로 고정하고, 쓰기 도구(`import_recording`, `propose_*`, `decline_proposal`)를 빼면 `read_only_hint = true`, `idempotent_hint = true`임을 단언한다. 쓰기조차 DB를 직접 바꾸지 않고 "보류 제안"만 만들며, 적용은 사람이 데스크톱 앱에서 한다. 이는 에이전트 자동화의 범위를 의도적으로 좁히는 대신, 회의록이라는 되돌리기 어려운 데이터에 대한 변경 권한을 사람에게 남기는 설계다.

---

## 4. 한계점 및 실패 모드 (Limitations & Trade-offs)

1. **라이브 온디바이스 전사는 Apple Silicon Mac 전용이다**. Soniqo·Apple Speech 경로는 `cfg!(all(target_os = "macos", target_arch = "aarch64"))` 조건에서만 라이브 지원으로 판정된다. Intel Mac은 로컬 전사 서버나 외부 제공자가 필요하고, Windows·Linux에서는 내장 Whisper가 배치로만 돈다.
2. **x86-64 로컬 Whisper의 전제 조건**. AVX2·FMA·F16C·BMI2가 없는 CPU에서는 내장 Whisper가 요구 사양을 못 맞춘다. 로컬 요약·채팅은 Ollama·LM Studio를 사용자가 따로 띄워야 한다.
3. **클라우드 경계의 예외**. 웹 검색이 포함된 채팅은 검색 질의가 Anarlog 호스팅 서비스로 나가고, 선택적 클라우드는 미국에서 돈다. Pro의 CloudSync는 기본 켜짐이라, 클라우드를 원치 않으면 설정에서 명시적으로 꺼야 한다.
4. **보안·컴플라이언스 인증 부재**. README 스스로 SOC 2·ISO 27001·HIPAA를 주장하지 않는다고 밝힌다. 규제 산업에서의 도입은 별도 검토가 필요하다.
5. **Windows·Linux 베타, GPUI 2.0은 프리뷰**. `apps/desktop-gpui/README.md`는 "릴리스 준비 완료가 아니며 배포 기본값을 바꾸지 않는다", "채널 빌드는 서명 리허설을 거치지 않았으니 배포하지 말라"고 명시한다. 화면 읽기(VoiceOver), Wayland 단축키 포털, 일부 첨부 전송·이미지 크기 조절·멀티라인 줄바꿈이 미완이다.
6. **라이선스 이중 구조**. 커뮤니티 앱은 MIT지만 `enterprise/`는 상용 라이선스이며 소스가 공개돼 있어도 포크·재배포 범위를 구분해야 한다. 이슈·토론이 닫혀 있어 버그 보고가 Discord로만 가능하고 공개 이력이 남지 않는다(open issues 21건은 주로 PR).
7. **녹음 동의·보존 정책은 사용자 책임**. 기기 오디오를 봇 없이 녹음한다는 것은 참가자에게 봇이라는 가시적 신호가 없다는 뜻이기도 하다. 회의 녹음 동의와 보존 기간은 사용자가 정해야 한다.
8. **자동화 경계의 비용**. MCP는 회의 수정을 직접 적용하지 못하고 제안만 남긴다. 가져오기(`import_recording`)는 실행 중인 데스크톱 앱과 유료 제공자 쿼터를 쓸 수 있고, 완료 판정은 `processing_status`·`summary_status` 두 상태를 모두 봐야 한다.
9. **VAD·AEC는 상수 기반 휴리스틱이다**. 16 kHz 표본화만 허용하고, 발화 최소 길이 200 ms·병합 간격 100–250 ms 같은 고정 임계값은 짧은 감탄사·빠른 주고받기·큰 배경음에서 최적이 아닐 수 있다. AEC는 학습된 마스크·시간영역 보정 모델이라 **중첩 발화**에서 내 발화를 일부 손실할 수 있다(스냅샷 테스트는 있을 뿐, 공개된 정량 WER·에코 감쇠비 벤치마크는 저장소에 없다).
10. **모노레포 규모와 빌드 비용**. 143개 크레이트·5,533개 파일·962 MB 저장소이며, GPUI는 업스트림 `zed` 커밋과 Fastrepl 포크에 핀되어 있어 Rust 툴체인·Xcode Metal Toolchain·Linux PipeWire SDK(우분투 24.04 권장) 같은 호스트 전제가 붙는다.
11. **SQLite 직접 접근 금지**. 스킬 문서는 스키마 호환을 위해 SQLite를 직접 질의·수정하지 말고 CLI·MCP를 쓰라고 못 박는다. 데이터를 다른 도구로 옮길 때는 `export_meeting`·CLI 내보내기를 거쳐야 한다.

---

## 5. 연구 및 실무 활용 포인트 (Research Impact)

- **"기기 오디오 + 봇 없음"의 신호 처리 골격**. 같은 기기에서 재생되는 소리를 마이크로 다시 잡는 문제는 화상회의·강의 녹음·음성 비서 전반의 공통 병목이다. anarlog의 2단 ONNX AEC(스펙트럼 마스크 → 시간영역 보정 → 512/128 중첩-가산)는 작은 상태(128차원)로 스트리밍 가능한 참조 구현으로, 에코 제거 파이프라인을 설계할 때 바로 비교 대상이 된다.
- **발화 청크 정책의 재사용성**. "최소 발화 길이 200 ms + 간격 상한 clamp(100–250 ms) + 0 패딩 병합"은 스트리밍 ASR 앞단에서 흔히 빠뜨리는 문맥 절단 문제를 상수 세 개로 정리한 예다. 청크가 원본 타임라인의 샘플 인덱스를 보존한다는 점도 정렬·자막·검색 인덱스에 중요하다.
- **전사 엔진과 언어모델의 직교 분리**. 라이브/배치 × 로컬/클라우드 × 엔진 선택을 능력 행렬로 판정하고, 두 설정을 독립적으로 바꾸게 둔 구조는 어떤 음성 앱에도 그대로 옮겨진다. 제공자별 언어·모드 지원을 테스트로 고정하는 방식도 참고할 만하다.
- **에이전트 접근의 "제안-승인" 계약**. MCP 도구에 `read_only_hint`·`idempotent_hint`를 붙이고, 쓰기는 통합 diff가 붙은 보류 제안으로 제한한 뒤 사람이 데스크톱에서 적용하게 하는 패턴은, 로컬 데이터를 가진 모든 개인 비서·노트 도구에 이식 가능한 사람-루프(human-in-the-loop) 계약이다.
- **로컬 우선의 성능 예산**. Tauri/WebView에서 네이티브 GPUI로 옮긴 뒤 콜드 런치 17.7배·유휴 메모리 18.9배를 기록한 숫자는 "로컬 우선"이 UI 셸 선택에서 결정된다는 것을 보여준다. 대형 로컬 SQLite 라이브러리(5,000노트)를 다루는 데스크톱 앱의 메모리·시작 예산을 잡을 때 기준선으로 쓸 수 있다.
- **진입점**. 개인용으로는 macOS 15 이상에서 `brew install --cask anarlog`가 가장 짧고, 에이전트 연동은 앱 설정 → Integrations → CLI & MCP에서 CLI를 설치한 뒤 `anarlog mcp`를 stdio MCP 클라이언트에 등록하는 순서다. 소스에서 직접 빌드·포크하려면 MIT 경계와 `enterprise/` 라이선스 경계를 먼저 확인해야 한다.
