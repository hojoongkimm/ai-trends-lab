# 🗣️ speech-to-speech (huggingface/speech-to-speech): 로컬 음성 에이전트 파이프라인 — Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS, OpenAI Realtime(WebSocket/WebRTC), 투기적 턴 재개

- **Repository**: [huggingface/speech-to-speech](https://github.com/huggingface/speech-to-speech) · PyPI [`speech-to-speech`](https://pypi.org/project/speech-to-speech/) · YAML 설정 [`docs/configuration.md`](https://github.com/huggingface/speech-to-speech/blob/main/docs/configuration.md) · 에코 취소 [`docs/echo-cancellation.md`](https://github.com/huggingface/speech-to-speech/blob/main/docs/echo-cancellation.md) · 응답 지연 로그 [`docs/response-latency.md`](https://github.com/huggingface/speech-to-speech/blob/main/docs/response-latency.md) · Realtime 엔진 [`src/speech_to_speech/api/openai_realtime/README.md`](https://github.com/huggingface/speech-to-speech/blob/main/src/speech_to_speech/api/openai_realtime/README.md) · 시스템 테스트 [`docs/vibe-checks.md`](https://github.com/huggingface/speech-to-speech/blob/main/docs/vibe-checks.md) · 릴리스 노트 [`docs/releases/v1.1.0.md`](https://github.com/huggingface/speech-to-speech/blob/main/docs/releases/v1.1.0.md) · STT/TTS 가이드 [`STT/README.md`](https://github.com/huggingface/speech-to-speech/blob/main/src/speech_to_speech/STT/README.md) · [`TTS/README.md`](https://github.com/huggingface/speech-to-speech/blob/main/src/speech_to_speech/TTS/README.md)
- **Stars**: ⭐ 14,405 (forks 1,789, watchers 69, open issues 131, created 2024-08-07 15:32 UTC, last push 2026-12-26 22:36 UTC, 기본 브랜치 `main`, 저장소 크기 9,749 KB, topics `ai`·`assistant`·`language-model`·`machine-learning`·`python`·`speech`·`speech-synthesis`·`speech-to-text`·`speech-translation`), 누적 커밋 **2,140개**, 기여자 상위 `andimarafioti` 1,589·`jackboyla` 99·`eustlb` 53·`salignatmoandal` 45·`tavallaie` 35·`A-Mahla` 33, GitHub Release **6개**(태그 16개: `v0.2.0`–`v0.2.12`, `v1.0.0` 2026-09-06, **`v1.1.0`** 2026-10-24) · PyPI `speech-to-speech` **1.1.0**(2026-10-20 업로드, `requires-python >=3.11`), GitHub 언어 Python 4.63 MB·Dockerfile·Shell, **Apache-2.0**, 2027-01-01 16:17~16:35 KST `gh api`·트리 API(트리 SHA `b36689b`, 블롭 480개·6.74 MB)·얕은 클론(`b36689b`)·PyPI JSON 실측
- **Category**: `LLM` / Voice Agent Pipeline · Speech-to-Speech · OpenAI Realtime Protocol · Local Inference · Turn-Taking
- **Project**: Hugging Face의 오픈소스 **로컬 음성 에이전트 파이프라인**. "한 명령으로 대화를 시작한다: API 키도, 클라우드도 없다." 기본 파이프라인은 **Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS**이고 모든 단계가 교체 가능하다. 서버는 **OpenAI Realtime 프로토콜**을 WebSocket과 WebRTC로 말하므로, OpenAI Realtime API용으로 만든 앱의 엔드포인트를 로컬로 돌릴 수 있다. README는 이 파이프라인이 "수천 대의 Reachy Mini 로봇의 프로덕션 대화 백엔드"라고 밝힌다. 2024-08-07 생성 → 2026-12-26 마지막 푸시.
- **License / Runtime**: 저장소 코드 **Apache-2.0**. Python **3.11–3.14**(3.11 권장, CI Linux 3.11–3.14 전체 테스트 + Apple Silicon 설치 스모크, Windows는 매트릭스 밖; 3.10은 2026-10-01 EOL로 제거, 3.15는 ONNX Runtime 휠 부재로 미지원). 의존성: `fastapi>=0.115`·`uvicorn`·`websockets`·`openai==3.48.0`·`onnxruntime>=1.17`·`pydantic>=2`·`torch==2.11.0`/`torchaudio==2.11.0`(Darwin)·`transformers==5.18.0`(Darwin)/`>=5.18,<6`·`mlx 0.32.3`·`mlx-audio 0.4.7`·`mlx-lm 0.31.3`·`nano-parakeet>=0.2.0`(비 Darwin)·`faster-qwen3-tts[ggml]>=0.5.4`(Linux)·`pywebrtc-audio 0.2.x`(AEC)·`lingua-language-detector`·`librosa 0.11.0`·`soxr`, 선택 extras **16개**(kokoro·kitten·pocket·phonon·chattts·omnivoice·supertonic·faster-whisper·whisper-mlx·paraformer·sensevoice·nemo·fireredvad·mlx-lm·webrtc·zerogpu), `uv` 필수 버전 >=0.13.4, CI는 Node 24 + `@openai/agents` **0.21.0** 고정.
- **Key Themes**: 4스레드 캐스케이드(VAD→STT→LLM→TTS)와 큐, 16 kHz 파이프라인·512샘플 청크, **투기적 턴** 상태 기계(`LISTENING`→`SOFT_ENDED`→`ANSWERING`→`CLOSED`)와 **Smart Turn v3.2** 종단 판정, 재개 유예 800 ms·미완결 지연 600 ms·최대 대기 2000 ms, **끼어들기와 "들린 만큼만 남기는" 대화 이력**(재생 추정·`conversation.item.truncate`·기본 말 속도 12자/초), **오탐 끼어들기 복구**(`min_interruption_words`·2000 ms 타임아웃), 장기 실행 도구의 대역 출력·`start-and-notify·function_call_output_pending`, OpenAI Realtime 핵심 이벤트 부분집합(클라이언트→서버 8종·서버→클라이언트 16종)과 `/v1/realtime/capabilities`·viseme 확장·스냅숏 확장, **WebRTC**(SDP 오퍼 `POST /v1/realtime/calls`·Opus 48 kHz RTP 20 ms·`oai-events` 데이터 채널·`output_audio_buffer.clear`), **백엔드 교체**(VAD 2·STT 16·LLM 5·TTS 15, zerogpu 포함), **YAML 파이프라인 설정**, **턴 지연 계측**(`response.metadata["speech_to_speech.turn_latency"]` v2: stt·llm·llm_first_tts·llm_total·llm_rounds·tts_ttfa·e2e·vad_settle·vad_decision·hold), **Big Bench Audio**(1,000문항·40문항 `vibe` 샘플)와 도구 대화 시스템 테스트, `src/` Python 187파일 **41,602줄**·테스트 175파일 **2,545개** 테스트 함수·데모 테스트 21파일

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

음성 에이전트는 "듣고 → 글로 옮기고 → 생각하고 → 말한다"는 네 단계의 실시간 제어 문제다. LLM만 크면 되는 게 아니라, **언제 사용자가 말을 마쳤는지**, **끼어들면 무엇을 되돌릴지**, **도구가 오래 걸릴 때 대화를 어떻게 유지할지**, **어느 단계가 느린지**가 품질을 결정한다. 이 저장소가 겨냥하는 병목은 여섯이다.

1. **턴 종료 판정과 첫 음성 지연.** VAD가 침묵을 감지하면 STT→LLM→TTS를 차례로 거쳐야 첫 소리가 난다. 너무 일찍 끊으면 말이 잘리고, 늦게 끊으면 답이 느리다. 저장소는 VAD가 발화를 확정하면 **바로 STT·LLM·TTS를 투기적으로 돌리되 출력 커밋을 유예**한다. `complete`로 판단된 턴은 지연 없이 처리하고 `--speculative_reopen_ms`(800 ms) 동안 재개를 기다리며, `incomplete`면 `--smart_turn_incomplete_delay_ms`(600 ms, 최대 `--smart_turn_max_wait_ms` 2,000 ms)를 더 기다린다. 유예 안에 사용자가 다시 말하면 기존 턴을 새 리비전으로 **재개**하고 이전 리비전의 작업을 버린다.
2. **끼어들기 뒤 "무엇을 들었는가".** 사용자가 모델 말을 중간에 끊으면, 모델 이력에는 **실제로 사용자에게 전달된 발화만** 남아야 한다. 저장소는 합성됐지만 아직 전송되지 않은 텍스트를 버리고, WebSocket에서는 전송 시각부터의 실시간 재생을 가정해 재생 안 된 구간을 이력에서 지우며, 클라이언트가 재생 위치를 보고하면 `conversation.item.truncate`가 그 추정을 대체한다. 마지막 세그먼트는 측정된 말 속도(없으면 12자/초)로 지속 시간을 추정해 글자 수 비율로 남긴다.
3. **오탐 끼어들기와 재개.** 기침 한 번에 답이 사라지면 안 된다. `--min_interruption_words`는 재생 중 발화가 실제 끼어들기인지 전사 단어 수로 판정하고, `--false_interruption_timeout_ms`(2000 ms)는 발화가 멈춘 뒤 전사가 도착할 때까지 기다린다. `--min_speech_continuation_ms`(192 ms)는 재개 가능한 소프트 종료 턴을 이어 가는 발화의 히스테리시스 문턱이고, `--unanswered_reopen_ms`는 아직 답이 나가지 않은 소프트 종료 턴이 재개될 수 있는 시간 상한이다.
4. **도구 호출과 장기 작업.** 음성 대화에서 도구가 오래 걸리면 턴이 막힌다. 저장소는 진행 중 도구마다 "아직 실행 중"이라는 **대역 출력**을 모델에 보여 주어 요청을 유효하게 유지하고, 결과는 순서와 무관하게 도착하면 받아들이며 스스로 응답을 시작하지는 않는다. 같은 `call_id`의 두 번째 결과는 거절되고, 결과 없이 응답을 요청하면 `function_call_output_pending`으로 막는다. 분 단위 작업에는 **start-and-notify**(즉시 핸들 반환 → 완료 시 `[background event, not said by the user]` 메시지와 `response.create`) 패턴을 권한다.
5. **모델·하드웨어 파편화.** 같은 파이프라인이 Apple Silicon(MLX), NVIDIA/Linux(Transformers·GGML), CPU(느린 대답), 호스팅 LLM에서 돌아야 한다. VAD 2종, STT 16종, LLM 5종, TTS 15종(모두 zerogpu 포함)을 `--vad`·`--stt`·`--llm_backend`·`--tts` 셀렉터와 YAML 블록으로 교체하며, 비활성 백엔드의 알려진 옵션은 호환을 위해 받되 경고 후 무시한다.
6. **프로토콜 호환과 투명성.** OpenAI Realtime용 앱이 엔드포인트만 로컬로 바꿔 붙어야 한다. 서버는 핵심 이벤트 부분집합을 구현하고(전체 동등성은 주장하지 않음) CI가 고정 `@openai/agents` 0.21.0의 표준 WebSocket·WebRTC 전송으로 통합 검증한다. 동시에 모든 응답의 단계별 지연(`stt`·`llm`·`llm_first_tts`·`tts_ttfa`·`e2e`·`vad_decision`·`hold` 등)을 로그와 `response.done` 메타데이터에 남겨 병목을 측정 가능하게 만든다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — Python 384파일 4.70 MB, `src/` 187파일 41,602줄

| 영역 | 파일 | 크기·규모 | 내용 |
| :--- | ---: | :--- | :--- |
| `src/speech_to_speech/` | 187 `.py` | 41,602줄 | `STT/`(17 핸들러), `TTS/`(24 파일), `LLM/`(14 파일 + `tool_call/`), `VAD/`(5), `api/openai_realtime/`(서버·라우터·오디오 클라이언트·방화벽), `pipeline/`(15 모듈: `speculative_turns.py`, `turn_latency.py`, `cancel_scope.py`, `history.py` 등), `arguments_classes/`(40 파일), `STV/`(viseme), `diarization/`, `evals/`(big_bench_audio·tool_conversations), `utils/`(mlx_lock·pcm_resampler·request_tracing), `zerogpu/` |
| `tests/` | 175 `.py` | 테스트 함수 **2,545개** | 단위·프로토콜·턴 순서·스마트 턴·오탐 끼어들기·지연·핸들러 테스트 |
| `demo/` | 56 | 0.6 MB | 브라우저 데모(OpenAI Agents SDK 사용), `demo/tests/` 21파일(Playwright·Node 테스트), LiveKit 예제, Open WebUI 예제, `auth.py`, `limiter.py`, `ws/local-vad.js` 등 |
| `docs/` | 11 | 1.0 MB | configuration·echo-cancellation·response-latency·openai-compatible-stt/tts·nvidia-nim-tts·vibe-checks·releases/v1.0.0·v1.1.0 |
| `archive/` | 10 | — | 폐기 구현(MeloTTS·Parler·Moonshine 등) — CLI에서 분리 |
| `scripts/`·`examples/`·`example_configs/` | 6·4·1 | — | `benchmark_stt.py`·`benchmark_tts.py`·`synthetic_conversation_realtime_client.py`·`prepare_eval_space.py`, Gemma 4 12B macOS 예제, 검색 도구 예제(Serper·You.com), 스트리밍 화자 분리, `mac.yaml` |
| `.github/` | 6 | — | `ci.yml`, `omnivoice.yml`, `publish.yml`, `star-history.yml`, `dependabot.yml`, `star_history.py` |

- **`pyproject.toml`**: `name="speech-to-speech"`, `version="1.1.0"`, `requires-python=">=3.11"`, `license="Apache-2.0"`, 콘솔 스크립트 `speech-to-speech = speech_to_speech.cli:main`, 개발 그룹 `ruff`·`mypy`·`types-PyYAML`·`pytest`·`pytest-asyncio`·`aiortc>=1.17.1,<1.18`, `uv` constraint `wandb>=0.17`(NeMo 리졸버 백트래킹 회피), ruff `line-length=120`.
- **CI 잡**: `ruff`(check·format), `mypy`, `pytest`(Python 3.11·3.12·3.13·3.14 매트릭스, NLTK `punkt_tab` 선다운로드), `agents-sdk-websocket`(브라우저 데모 이미지 빌드 + Node 24 + Playwright Chromium + `test:agents:adapter`·`test:agents:ws`·`test:ui`), `agents-sdk-webrtc`, `package`(`uv build`·`twine check --strict`), `install-smoke`(Linux·macOS arm64 × 4 버전, 30분 타임아웃).
- **빠른 커밋 흐름**: `v1.1.0`(2026-10-24) 이후에도 12-26까지 커밋이 이어진다(Silero를 torch.jit 없이 ONNX로 로드, 종료 시 늦은 입력 건너뛰기, ZeroGPU 정리·`enable_thinking` 지원 등). 즉 PyPI 1.1.0이 마지막 배포이고 `main`은 그보다 앞서 있다.

### B. 파이프라인과 Realtime 엔진 — 4스레드 캐스케이드와 한 큐의 순서 보장

FastAPI/uvicorn 서버가 WebSocket·WebRTC 전송을 노출하고, 세션은 큐 기반 `PipelineUnit`(`RealtimeService`·턴 추적기·취소 상태)을 하나 점유한다. `local` 명령은 이 서버와 패키지된 마이크/스피커 클라이언트를 루프백 WebSocket으로 한 프로세스에 합친다.

1. **입력**: 클라이언트가 `input_audio_buffer.append`로 base64 PCM을 보내면 `RealtimeService`가 디코드·16 kHz 리샘플·**512샘플 청크**로 쪼개 VAD 큐에 넣는다.
2. **발화 감지**: VAD가 `speech_started`/`speech_stopped`를 내고 발화 오디오를 STT로 보낸다.
3. **전사**: STT 출력이 `TranscriptionNotifier`를 거쳐 `transcription.delta`/`transcription.completed`가 되고, `RealtimeService`가 현재 리비전을 대화 상태에 커밋하며 LLM 요청을 만든다.
4. **생성**: LLM이 정렬된 텍스트·도구 파트를 내고 `LMOutputProcessor`가 이벤트·토큰 사용량·TTS 입력을 **한 큐에** 놓아 뒤 파트나 응답 종료가 앞질러 가지 못하게 한다.
5. **출력**: TTS가 PCM 청크와 함께 응답 이벤트를 `send_audio_chunks_queue`로 보내고 라우터의 `_send_loop`가 `response.output_audio.delta`로 인코드·전송한다. 활성화 시 선택 STV(음성→viseme) 단계가 `speech_to_speech.output_audio.visemes`를 붙인다.
6. **세션 설정**: `session.update`는 `RuntimeConfig`(Pydantic)에 깊은 병합되어 VAD(턴 감지 문턱)·LLM(지시·도구)·TTS(목소리)가 처리 시점에 읽는다.

- **오디오 계약**: 파이프라인 내부는 16 kHz, 출력은 16 kHz PCM16 블록이다(네이티브 24 kHz TTS는 리샘플). WebRTC는 Opus 48 kHz RTP(20 ms 프레임)와 상태 있는 리샘플러로 오가고, 유휴 시 침묵 패킷을 보내지 않는다. `local` 클라이언트는 OpenAI 호환 TTS 백엔드에서만 196 ms 재생 버퍼를 기본으로 두고(`--playback-buffer-ms`), 다른 백엔드·`talk`은 즉시 재생한다.
- **동시성**: `--num_pipelines`(기본 1)만큼 격리된 파이프라인 인스턴스를 두고 `/v1/pool` 인덱스로 노출한다. 서버는 기본 `127.0.0.1` 바인드이고 `local`은 항상 루프백이다. `--torch_num_threads`는 프로세스 전체 PyTorch CPU 스레드 수를 정한다(Silero와 CPU STT가 공유).

### C. 턴 상태 기계와 투기적 타이밍 — 상수로 고정된 온라인 정책

`pipeline/speculative_turns.py`의 `SpeculativeTurnTracker`는 `TurnPhase` 4상태(`LISTENING`, `SOFT_ENDED`, `ANSWERING`, `CLOSED`)로 대화 순서를 소유하고, "재개된 발화가 현재 턴을 다시 여는가"를 결정한다. VAD는 발화 경계를, Smart Turn은 타이밍을 공급한다.

| 전환 | 조건 | 결과 |
| :--- | :--- | :--- |
| `LISTENING → SOFT_ENDED` | VAD가 세그먼트를 종결(발화 확정) | STT·LLM·TTS는 투기적으로 시작, 출력은 커밋 게이트에 보류 |
| `SOFT_ENDED → LISTENING` | 유예 안에 발화 재개 | 같은 턴·새 리비전, 누적 오디오 재방출, 이전 리비전 작업 폐기 |
| `SOFT_ENDED → ANSWERING` | 커밋 게이트 통과(유예 만료) | 사용자에게 `speech_stopped`·입력 커밋·최종 전사 1회·어시스턴트 출력이 한 번에 공개 |
| `ANSWERING → CLOSED` | 응답 종료 | 다음 턴 시작 시 이전 작업 정리 |

- **Smart Turn v3.2**(`pipecat-ai/smart-turn-v3`, 기본 활성, `--smart_turn_threshold` 0.5, CPU ONNX 체크포인트)가 Silero 종결을 현재 턴의 내용·운율로 검증한다. **완결·비활성·실패**면 최종 발화 입력 게이트의 추가 지연 0 ms·출력 유예 `--speculative_reopen_ms`(800 ms), **미완결**이면 추가 지연 `--smart_turn_incomplete_delay_ms`(600 ms, `--smart_turn_max_wait_ms` 2000 ms로 상한)·출력 유예 2000 ms다. 두 경우 모두 STT·LLM·TTS 합성이 유예 안에 병렬로 돌 수 있고, 첫 오디오가 일찍 준비되면 커밋 게이트에 붙들렸다가 유예 만료 즉시 나간다. 커밋 전에 재개되면 합성을 깨끗이 중단해 오디오·이벤트를 노출하지 않는다.
- **발화 확정 규칙(Silero)**: 기본은 `--min_speech_ms`(384 ms)의 활성 발화로 새 턴을 연다(청크는 `--thresh`에서 시작, `--thresh` − 0.15에서 지속). 선택적 `--min_confident_speech_ms`는 후보 점수를 매긴다. 활성 시간 $a$, 확신 시간 $c$(순간 확률 ≥ `--confident_thresh` 0.9), 문턱 $\tau_{\mathrm{act}}, \tau_{\mathrm{conf}}$에 대해

$$
\frac{c}{\tau_{\mathrm{conf}}} + \frac{a - c}{\tau_{\mathrm{act}}} \ge 1
$$

  이면 새 턴을 연다. `--idle_after_s` 뒤에는 `--idle_min_speech_ms`·`--idle_min_confident_speech_ms`로 더 엄격해진다(한동안 조용하다가 나는 소음은 문장처럼 보여야 통과). 재개를 잇는 발화는 `--min_speech_continuation_ms`(권장 192 ms), 짧은 세그먼트 병합은 `--short_segment_merge_ms`, 최소 침묵 분할은 `--min_silence_ms`(64 ms)다. 재생 중에는 `--barge_in_ms`·`--barge_in_min_confident_speech_ms`(기본 0 = 정상 값 유지)가 같은 규칙을 대체한다.
- **상한과 시간 축**: `--unanswered_reopen_ms`(스트리밍 오디오 시간 기준)는 아직 응답이 없는 소프트 종료 투기 턴의 재개 상한이며 Smart Turn 활성 시 `--smart_turn_max_wait_ms` 이상으로 클램프된다. 푸시투토크 침묵처럼 오디오가 흐르지 않으면 이 상한은 진행하지 않는다. 처리·출력 보류는 벽시계 마감을 쓴다.
- **응답 귀속**: 각 응답은 생성을 촉발한 입력에 귀속된다(서버가 대화 항목·수용된 도구 호출에 소유권 기록). 도구 후속 응답은 원래 입력의 턴을 유지하고, 사용자 메시지가 뒤따르면 그 메시지의 턴이 되며, 더 새 턴이 답 없이 닫혔으면 늦은 도구 결과도 그 턴으로 옮겨져 말해진다.

### D. 끼어들기·재개와 대화 이력 — "들린 만큼만 남긴다"

- **취소**: `speech_started`가 `interrupt_response`(기본 켜짐)와 함께 오면 서버가 응답을 `cancelled`(사유 `turn_detected`)로 닫고, 클라이언트는 대기 오디오를 버린다. `response.cancel`은 사유 `client_cancelled`다. `--no-interrupt-response`/`local_audio_interrupt_response false`는 답을 끝까지 듣게 한다.
- **이력 절단 규칙**: 취소된 오디오 응답은 **이미 클라이언트에 보낸 오디오의 전사만** 남긴다. 합성되지 않은 텍스트는 버리고, 마지막 세그먼트가 합성 중이었으면 측정된 말 속도(없으면 **12자/초**)로 전체 길이를 추정한다. 보낸 오디오가 없으면 어시스턴트 메시지를 남기지 않는다. 항목은 `incomplete`가 되고 텍스트는 들린 접두사이며, 들린 오디오가 없는 항목은 모델 이력에서 제거되지만 `conversation.item.retrieve`로 빈 전사 `incomplete` 상태로 조회되고 `delete`로 지울 수 있다.
- **WebSocket 추정**: 서버는 보낸 순간부터 클라이언트가 실시간으로 재생한다고 가정해, 놓인 오디오 중 아직 재생 전인 구간을 최신 어시스턴트 항목에서 제거한다. 클라이언트가 계속 재생하면 실제보다 적게 남긴다(들린 말을 잃는다). 클라이언트가 재생 위치를 `conversation.item.truncate`로 보고하면 그 값이 추정을 대체해 지워진 단어를 되살릴 수도 있다. 브라우저 데모·패키지 `local`/`talk`·Agents SDK WebSocket 전송(0.20.0부터)이 truncate를 보낸다.
- **WebRTC**: 서버가 재생을 페이싱하며, barge-in·`response.cancel`·`output_audio_buffer.clear`로 버린 RTP 오디오의 길이를 최신 항목에서 제거한다. `response.cancel`을 `output_audio_buffer.clear`보다 먼저 보내야 활성 응답 이력이 잘린다.
- **전사 의미론**: 내부 부분 전사는 누적 가설이다. 서버는 정규화된 단어 경계에서 연속 가설을 비교해 최신 일치 단어를 붙들고, 이미 커밋한 접두사보다 자란 부분만 `conversation.item.input_audio_transcription.delta`로 내보낸다. 이미 낸 단어를 뒤 가설이 고치면 그 부분은 억제하고, 최종 `completed`가 권위다. 선택 확장 `speech_to_speech.input_audio_transcription.snapshot`은 표시 전용 누적 가설을 매 갱신마다 보낸다.

### E. Realtime 프로토콜 표면 — 핵심 이벤트 부분집합과 두 전송

| 방향 | 이벤트 |
| :--- | :--- |
| 클라이언트 → 서버 | `input_audio_buffer.append`, `session.update`(지시·도구·목소리·턴 감지·오디오 형식·reasoning effort 깊은 병합), `conversation.item.create`(`input_text`/`function_call_output`), `conversation.item.truncate`, `conversation.item.retrieve`, `response.create`(응답별 `instructions`·`tool_choice`·`reasoning` 재정의), `response.cancel` |
| 서버 → 클라이언트 | `session.created`, `session.updated`, `error`(`session_limit_reached`·`unknown_or_invalid_event`·`invalid_session_type`·`conversation_already_has_active_response` 등), `input_audio_buffer.speech_started`/`speech_stopped`, `conversation.item.created`/`retrieved`, `conversation.item.input_audio_transcription.delta`/`completed`, `speech_to_speech.input_audio_transcription.snapshot`(선택), `response.created`, `response.output_audio.delta`/`done`, `response.output_audio_transcript.delta`/`done`, `response.function_call_arguments.done`, `response.done`(`completed`·`cancelled`·`incomplete`·`failed`), 선택 `speech_to_speech.output_audio.visemes` |

- **종료 상태**: 제공자 토큰 한도·콘텐츠 필터는 `incomplete`(`max_output_tokens`·`content_filter`), 제공자 실패는 `failed`(최상위 `error` 동반). 불완전·실패 응답은 이력을 롤백한다. 취소는 `cancelled`+`turn_detected`/`client_cancelled`.
- **WebRTC 트랜스포트**(`webrtc` extra): `POST /v1/realtime/calls`에 SDP 오퍼 → `201`+`Location: /v1/realtime/calls/{call_id}`. 미디어는 RTP(Opus 48 kHz), JSON 이벤트는 `oai-events` 데이터 채널. WebSocket과의 차이: `input_audio_buffer.append`는 `invalid_event_for_transport`로 거절, `output_audio_buffer.clear`는 WebRTC 전용, `session.created`는 데이터 채널이 열릴 때 전송. ICE 서버는 `SPEECH_TO_SPEECH_ICE_SERVERS`(STUN/TURN JSON)로 설정하고 없으면 aiortc 기본값(호스트 후보 + Google STUN)을 쓴다.
- **능력 발견**: `GET /v1/realtime/capabilities`가 파이프라인별 STT·TTS·대화 언어 집합, `supports_language_selection`, `supports_auto`, `session_auto_supported`를 보고한다. 슬롯을 점유하거나 추론·원격 호출을 하지 않고 슬롯이 다 차도 응답한다. 범위 밖 세션 언어 선택은 `invalid_request_error`로 거절되고 업데이트 전체가 적용되지 않으며, `--stt_unsupported_language auto`로 자동 감지 폴백을 허용할 수 있다.
- **Agents SDK 호환 매트릭스(CI 검증, 0.21.0)**: `session.update`(지시·목소리·도구·서버 VAD·PCM 24 kHz), 마이크 입력, 어시스턴트 오디오, 입출력 전사, 명시 취소(`response.cancel`+truncate/`output_audio_buffer.clear`), 서버 VAD barge-in(`turn_detected` 취소), 함수 호출 실행·출력 제출·후속 응답이 WebSocket·WebRTC 양쪽에서 통과한다. 목록 밖 이벤트·호스팅 기능·향후 SDK 동작은 보장하지 않는다.

### F. 도구 호출 설계 — 두 경로, 하나의 와이어 프로토콜

- **로컬 LLM 경로**(`transformers`/`mlx-lm`): `session.update`의 도구 JSON Schema `parameters`를 `signature_from_schema`로 Python `inspect.Signature`로 바꾸고 `to_code_prompt()`가 `def name(...): """docstring"""` 블록을 만든다. Jinja2 템플릿(`tool_prompt.py`)이 모델에 `<code>...</code>` 안에 호출을 감싸라고 지시하고, 생성 뒤 정규식으로 `<code>` 블록을 찾아 `name(kwargs)`를 파싱·등록 도구로 검증한다.
- **OpenAI API 경로**(`responses-api`, `chat-completions`): 도구를 `tools=`로 네이티브 전달하고 구조화 `function_call` 항목을 받는다. `tool_choice` 재정의를 지원한다.
- **공통 출력**: 두 경로 모두 정렬된 `AssistantTextPart`/`AssistantToolCallPart`를 내고 `LMOutputProcessor`가 같은 큐에 이벤트·TTS 입력을 놓는다. 라우터가 `response.output_audio_transcript.delta` → 종료 1회 `done`, `response.function_call_arguments.done`으로 번역한다.
- **결과 흐름**: 클라이언트가 `conversation.item.create`(`function_call_output`)로 결과를 넣으면 서버는 대화 컨텍스트에 붙이고 `conversation.item.created`만 보낸다(생성은 촉발하지 않음). 말할 필요가 있으면 클라이언트가 `response.create`를 보낸다. 로봇 동작처럼 결과를 말하지 않을 도구는 `created`에서 멈춘다.
- **장기 실행 도구**: 실행 중인 호출은 대역 출력과 함께 모델에 보이고, 진행 중에는 사용자가 계속 말하고 `response.create`도 받는다. 결과는 어느 순서로든 받으며, 그 사이 모델이 새 입력에 답했으면 결과가 도착한 자리에 "사용자가 말하지 않은 메시지"로 표시되어 다음 `response.create`가 알린다. 응답을 취소해도 이미 `function_call_arguments.done`을 보낸 호출은 `completed`로 남아 결과를 기다린다(`incomplete` 호출의 결과는 거절). 병렬 호출 뒤 한 결과만 오고 바로 `response.create`하면 `function_call_output_pending`으로 거절해 배치 전체에 답 하나만 나가게 한다.
- **패키지 Python 클라이언트 도구**(`talk`/`local --tool-module`): import 가능한 모듈이 `TOOLS`(평탄화된 Realtime 함수 정의)와 async `execute_tool(name, arguments)`를 제공한다. 반환 `ToolResult(output, create_response=...)`로 응답 생성 여부를 정하고, 모듈 전역 `CREATE_RESPONSE`(기본 `True`)가 기본값이다. 알 수 없는 도구·잘못된 JSON·핸들러 실패는 오류 `function_call_output`과 복구 응답 요청으로 돌아간다. 클라이언트는 자동 생성에 `s2s_tool_followup_call_ids`, 서버는 완료된 `response.done`에 `s2s_tool_input_call_ids`를 메타데이터(값당 512자 제한)로 실어 중복 후속 응답을 억제한다. 포함 예제는 Serper(`SERPER_API_KEY`)와 키 없는 You.com 검색(하루 100회)이다.

### G. 백엔드 — 2 VAD · 16 STT · 5 LLM · 15 TTS(zerogpu 포함)

- **VAD**: `silero`(기본, `VADIterator`), `firered`(스트리밍 `FireRedStreamVad`, 공개 벤치마크 아직 없음, Silero 트리거·침묵 행오버 미사용).
- **STT**: `parakeet-tdt`(기본; macOS는 MLX `mlx-community/parakeet-tdt-0.6b-v3`, CUDA/CPU는 nano-parakeet `nvidia/parakeet-tdt-0.6b-v3`; 유럽 25개 언어), `whisper`(`en·fr·es·zh·ja·ko·hi·de·pt·pl·it·nl` 내부 목록, 밖이면 이전 언어로 폴백), `whisper-mlx`, `mlx-audio-whisper`, `faster-whisper`, `qwen3-asr`(`Qwen/Qwen3-ASR-0.6B-hf` 기본, 1.7B 선택, 30개 언어, `auto`), `parakeet-unified`·`nemotron-streaming`(영어·다국어 3.5·페르시아어)·`orukeet`(NeMo), `paraformer`(FunASR, 중국어 중심), `sense-voice`, `openai`(HTTP `/v1/audio/transcriptions`, 16 kHz 모노 PCM16 WAV, JSON·텍스트 응답, 진행 중 1요청+최신 대기 1, 파이프라인당 최종 8개 상한), `openai-realtime`·`vllm-realtime`(실험, 상태 있는 스트리밍 전사), `none`(STT 건너뛰고 오디오 입력 LLM으로 직행, `chat-completions` 전용).
- **LLM**: `transformers`(비 Apple Silicon 기본), `mlx-lm`(Apple Silicon 기본), `responses-api`(`/v1/responses`), `chat-completions`(`/v1/chat/completions`). 기본 모델은 **Qwen3.5-4B**(Apple Silicon `mlx-community/Qwen3.5-4B-4bit`, MLX LM, 16 GB 통합 메모리; Linux/Windows NVIDIA `Qwen/Qwen3.5-4B` Transformers, 24 GB VRAM; 그 밖 CPU). 호스팅 기본은 `gpt-5.6-terra`·reasoning effort `none`. `llama.cpp` Responses API와 조합할 때 기본 음성 모델 예산은 Mac 24 GB 통합 메모리 또는 NVIDIA 16 GB VRAM(그중 약 8 GB가 음성 파이프라인).
- **TTS**: `qwen3`(기본, `Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice`, 기본 목소리 `Aiden`; Linux GGML·macOS mlx-audio; `--qwen3_tts_backend torch`로 이전 CUDA-graphs 구현 선택), `kokoro`(82M, macOS는 Python 3.11–3.12), `kitten`(영어 ONNX 80M mini 0.8, 목소리 8종), `chatTTS`, `facebookMMS`(언어 코드→MMS 접미사 매핑, 언어 바뀌면 모델 재로드), `pocket`(Kyutai, 프리셋 8목소리, 페르시아어 v2는 별도 포크·G2P 필요), `phonon`(Gradium, Rust `ptts`, CPU 전용, 기본 `gradium/phonon-31m-en` Apache-2.0, 40M 체크포인트는 게이트·CC BY-NC, 영어 목소리 37종), `omnivoice`(600+ 언어, 목소리 복제·디자인, 가중치 CC-BY-NC), `irodori`(일본어, 소스 설치·커밋 고정), `supertonic`(32개 언어), `openai`(HTTP `/v1/audio/speech`), `drama3`(Fish Audio, SGLang Omni GPU 호스트), `minimax`(호스팅 HTTP), `nvidia_nim`(로컬/호스팅 NIM).

### H. 지연 계측과 관측성 — 응답마다 단계별 초를 남긴다

서버는 Realtime 응답이 끝나면 INFO 레코드 한 줄과 `response.done`의 예약 메타데이터 키 `response.metadata["speech_to_speech.turn_latency"]`(압축 JSON, **v2**)를 남긴다.

```text
Turn turn_3 rev=0 latency: stt=0.18s llm=1.24s llm_first_tts=0.42s llm_total=1.24s llm_rounds=1
tts_ttfa=0.12s e2e=2.01s vad_settle=0.61s vad_decision=0.36s hold=0.24s smart_turn_status=complete
status=completed mlx_lock_wait=0.02s[ParakeetSTT-Progressive:0.02s] mlx_lock_hold=0.88s[Qwen3TTS:0.88s]
```

| 필드 | 정의(문서 기준) |
| :--- | :--- |
| `stt` | 최종 전사 처리만. 반복적 HTTP 부분 전사·Realtime 부분 델타 제외. `--stt none`은 값 없음 |
| `llm` / `llm_s` | 이 응답 키의 생성 시간(직렬화부터 제공자 출력 소비까지), 모델 락·제공자 대기 포함. 실패해도 기록 |
| `llm_first_tts` | 같은 생성 시작에서 출력 프로세서가 첫 비어 있지 않은 오디오 활성 텍스트를 TTS로 넘기기 직전까지(문장 배치·재개 게이트·언어 처리 포함). 제공자 첫 토큰 시간도 첫 오디오 시간도 아니다 |
| `llm_total_s`·`llm_rounds` | 초기 요청과 도구 결과 후속의 LLM 생성 시간 합·모델 요청 수(병렬 도구는 1라운드) |
| `tts_ttfa` | 첫 텍스트 세그먼트 합성 시작부터 첫 제공자 오디오 샘플까지. 생성형 백엔드(MMS·OmniVoice·Irodori·Kitten·Supertonic)는 전체 파형이 나온 시점 |
| `e2e` | **추정 발화 종료**부터 TTS가 첫 오디오 블록을 낸 시점까지. VAD 결정·Smart Turn 분석·오디오 강화·보류 시간 포함. 생성된 오디오 기준이지 브라우저 재생이 아니다 |
| `vad_settle` | 최종 STT 입력 게이트의 전체 대기(리비전 안정성+남은 Smart Turn 지연), 0.05 s 초과일 때만 로그 |
| `vad_decision_s` | 추정 유성 오디오 종료부터 VAD 반복자가 최종 세그먼트를 반환할 때까지 |
| `hold` / `hold_s` | Smart Turn 처리 지연·출력 유예에 실제로 막힌 작업자의 경과(겹침은 1회) |
| `smart_status` | `complete`·`incomplete`·`failed`·`disabled` |
| `source` | `speech`(제공된 음성에 대한 첫 응답)·`client`(독립 생성)·`tool`(함수 호출 신원으로 이어진 후속) |
| `mlx_lock_wait`/`mlx_lock_hold` | macOS 터미널 로그 전용, 핸들러별 대기·보유 시간 |

- **메타데이터 경계**: 값당 512자·슬롯 16개 제한 때문에 예약 값이 안 들어가면 생략하고, 클라이언트 메타데이터는 줄여서 자리를 만들지 않는다. 단계는 겹치므로 합으로 `e2e`를 재구성하면 안 된다. 중단된 응답에는 종료 기록이 없다.
- **프라이버시 기본값**: 로그는 기본적으로 내용이 없다 — 전사가 든 레코드는 글자 수만 남기고, `--log_transcripts`를 줘야 전체 전사를 남기며 시작 시 경고한다. 원격 요청 추적은 `X-Speech-Request-Id`와 제한된 JSON 로그(`request_tracing`)로 세션·턴·리비전·응답 키를 잇되, 전사·URL·자격증명은 남기지 않는다.
- **LLM 프록시**(`--enable_llm_proxy`): 원격 LLM 백엔드일 때 `/v1/chat/completions` 또는 `/v1/responses`를 그대로 노출해 요약·제목·백그라운드 에이전트 같은 곁가지 작업을 음성 대화와 동시에 돌린다. 인증·스로틀링이 없어 신뢰망에서만 쓰거나 접근 제어 게이트웨이 뒤에 두라고 명시한다(`s2s-endpoint` 컴퓨트 레플리카가 HF 토큰 게이트웨이 예).

### I. 시스템 평가 — Big Bench Audio와 도구 대화 테스트

- **Big Bench Audio**(`ArtificialAnalysis/big_bench_audio`): Realtime WebSocket으로 VAD·STT·LLM·TTS를 통과한 **발화 질문**을 채점한다. `vibe`는 카테고리·정답별 층화로 **40문항**(카테고리당 10개, 시드 0, `--limit 4`면 네 카테고리 모두 덮음), `full`은 업스트림 메타데이터의 **1,000문항** 전부다. 질문마다 새 세션을 쓰고 보고서에 정답률·오디오 지연·프로토콜 실패를 담는다. 로컬 GPU 실행·Hugging Face Jobs·프라이빗 Docker Space 이미지(`prepare_eval_space.py`)를 지원하고, 선택적 OpenAI 호환 정답 추출 심판이 있다.
- **도구 대화 테스트**(`evals/tool_conversations`): 스크립트 대화를 텍스트로 서버에 돌려 올바른 호출 수, "호출하겠다"고만 말하고 안 부른 응답, 호출 전 발화, 장기 결과 처리를 센다. 가짜 음성 서비스로 어떤 LLM 백엔드든 빠르게 검사한다.
- **회귀 테스트**: `tests/` 2,545개 테스트 함수가 턴 순서·Smart Turn 타이밍·투기 프로토콜·응답 입력 귀속·오탐 끼어들기·제공자 상태 등 CPU에서 도는 계약을 고정한다(`CUDA_VISIBLE_DEVICES='' uv run pytest -q`).

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2027-01-01 16:17~16:35 KST, GitHub API + 트리 API + PyPI)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 14,405 / 1,789 / 69 | 생성 / 최근 push | 2024-08-07 / 2026-12-26 22:36 UTC |
| Open issues | 131 | 커밋 / 최상위 기여자 | 2,140 / `andimarafioti` 1,589 |
| GitHub Release / 태그 | 6 / 16(`v1.1.0` 2026-10-24) | PyPI | 1.1.0(2026-10-20), `requires-python >=3.11` |
| 저장소 크기 / 트리 | 9,749 KB / 480 블롭 6.74 MB | 라이선스 | Apache-2.0 |
| `src/` Python | 187파일 41,602줄 | 테스트 | 175파일, 테스트 함수 2,545개 |
| 백엔드 | VAD 2·STT 16·LLM 5·TTS 15 | extras | 16개(zerogpu 포함) |
| 데모 테스트 | 21파일 | 문서 | 11파일(Markdown 26개 저장소 전체) |

### B. README·릴리스 주장과 코드 실측의 대조

| 주장 | 실측 | 판정 |
| :--- | :--- | :--- |
| "runs entirely on your computer. One command starts a conversation: no API key, no cloud service." | 기본 `speech-to-speech local`이 로컬 모델로 돈다. 단 첫 실행은 모델 다운로드로 네트워크가 필요하고, 완전 오프라인은 캐시 후 `HF_HUB_OFFLINE=1`이다. 호스팅 LLM/STT/TTS 백엔드·LLM 프록시는 선택 시 텍스트·오디오가 밖으로 나간다 | 조건부 일치 |
| "The default pipeline is Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS" | `backend_registry.py` 기본값 stt `parakeet-tdt`·tts `qwen3`, macOS `mlx-lm`·비 macOS `transformers`, 기본 모델 Qwen3.5-4B(v1.1.0에서 Qwen3-4B-Instruct-2507에서 변경) | 일치 |
| "runs in production as the conversation backend for thousands of Reachy Mini robots" | HF 블로그 링크만 있고 저장소에서 검증 불가한 진술 | 검증 불가 |
| "speaks the OpenAI Realtime protocol over WebSocket and WebRTC" | 핵심 이벤트 부분집합. README 스스로 "tested core subset, not a claim of full OpenAI Realtime API equivalence"라고 명시. CI가 Agents SDK 0.21.0 표준 전송 2종으로 검증 | 일치(부분집합 명시) |
| "The default installation has the following CI coverage: Linux 3.11–3.14 full test suite and installed package smoke test; Apple Silicon macOS 3.11–3.14 installed package smoke test" | `ci.yml`의 pytest 매트릭스 3.11–3.14(ubuntu-latest)와 `install-smoke`(ubuntu-latest·macos-latest × 3.11–3.14). Windows 없음 | 일치 |
| "Use CPython 3.11–3.14 (3.11 recommended)" | `requires-python=">=3.11"`, classifiers 3.11–3.14, CI 4버전. 3.15는 ONNX Runtime 휠 부재로 미지원 | 일치 |
| "every stage is swappable" | VAD 2·STT 16·LLM 5·TTS 15(zerogpu 포함). 단 비활성 백엔드 옵션은 무시, 일부 백엔드는 전용 extra·별도 포크·소스 설치 필요, `--stt none`은 `chat-completions` 전용 | 대체로 일치(조건 다수) |
| "The default checkpoint is `gradium/phonon-31m-en`, a public English model under Apache-2.0" | 코드(`phonon_tts_arguments.py`)·TTS README·메인 README는 31m-en이 기본이라 하지만 `docs/releases/v1.1.0.md`는 "The default checkpoint, `gradium/phonon-40m-en`, is gated ... CC BY-NC 4.0"이라고 적는다 | 릴리스 노트 드리프트(코드가 맞음) |
| v1.1.0 릴리스 노트 "The `webrtc` extra now requires `aiortc<1.16`" | `pyproject.toml`은 `aiortc>=1.17.1,<1.18`(cryptography 51/OpenSSL 4.1 DTLS 핸드셰이크 수정 aiortc#1525 반영) | 릴리스 노트 드리프트(코드가 맞음) |
| "Big Bench Audio: 40-question pin or all 1,000 questions ... per-category accuracy, audio latency, protocol failures" | `docs/vibe-checks.md`·`evals/big_bench_audio/` 모듈과 일치. 저장소에 특정 점수 표는 없다 | 도구 일치·점수 미공개 |
| "Python 3.10 is no longer supported following its end of life on October 1, 2026" | pyproject `>=3.11`, 릴리스 노트 v1.1.0에 3.10 제거 명시 | 일치 |
| "last push 2026-12-26" vs PyPI 1.1.0(10-24) | `main`은 10-24 이후에도 커밋이 계속돼(Silero ONNX 로드·ZeroGPU 정리 등) 배포본과 main이 다르다 | 배포 지연 |

### C. 정량 결과(저장소에 공개된 수치와 코드 상수)

- **공개 벤치마크 점수는 저장소에 없다.** Big Bench Audio 평가 하네스·리포트 형식·Docker/Jobs 실행법은 있으나 특정 STT/LLM/TTS 조합의 정답률·지연 표는 싣지 않는다. 수치로 남는 것은 코드 상수와 문서 예시다.
- **지연 로그 예시(문서, 특정 하드웨어 아님)**: `stt=0.18s llm=1.24s llm_first_tts=0.42s tts_ttfa=0.12s e2e=2.01s vad_settle=0.61s vad_decision=0.36s hold=0.24s`.
- **타이밍 상수(기본값)**: `min_speech_ms 384`, `min_silence_ms 64`, `min_speech_continuation_ms 192`(권장 쌍), `speculative_reopen_ms 800`, `smart_turn_incomplete_delay_ms 600`, `smart_turn_max_wait_ms 2000`, `smart_turn_threshold 0.5`, `false_interruption_timeout_ms 2000`, `min_interruption_words 0`(비활성), `barge_in_ms 0`, `confident_thresh 0.9`, `playback_buffer_ms`(OpenAI 호환 TTS 기본 196 ms), 기본 말 속도 추정 12자/초, 메타데이터 값 512자·16슬롯.
- **튜닝·보정**: TTS 레벨러 `--tts_level_target_db`(−50~−1 dBFS, 기본 끔)·`--tts_level_max_gain_db` 9 dB 상한·attack/release 100 ms·250 ms RMS 미터·최대 2 dB 감쇠, 리미터는 16 kHz 샘플 피크 −1 dBFS 고정. AEC `--echo-cancellation`은 WebRTC AEC3(`pywebrtc-audio`), 잡음 억제·이득 제어 끔, 고역 통과 필터 켬, 송수신 레이트가 같아야(16k/16k 또는 24k/24k).
- **소프트웨어 규모**: `src/` 41,602줄, 테스트 함수 2,545개, 백엔드 38종(VAD 2+STT 16+LLM 5+TTS 15), extras 16개, 워크플로 4개.

### D. 비교 — 로컬 음성 에이전트 스택 지형

| 스택 | 실행 위치 | 프로토콜 | 턴 제어 | 백엔드 교체 | 라이선스 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **speech-to-speech** | 완전 로컬 기본(MLX/Transformers/GGML), 호스팅 옵션 | OpenAI Realtime 핵심 서브셋(WS·WebRTC) + Agents SDK 호환 | VAD+Smart Turn 투기 턴·재개·오탐 복구·이력 절단 | VAD 2·STT 16·LLM 5·TTS 15 | Apache-2.0 |
| OpenAI Realtime API | 클라우드 | 원본 프로토콜 | 서버 VAD·호스팅 | 없음(모델 고정) | 상용 |
| Pipecat / LiveKit Agents | 로컬·클라우드 프레임워크 | 자사 프레임워크(+LiveKit WebRTC) | 프레임워크별 파이프라인 | 어댑터 생태계 | 각각 Apache-2.0 등 |
| Kyutai Moshi | 로컬 GPU | 자체 | 풀듀플렉스 음성 대 음성 모델 | 모델 종속 | 연구용 라이선스 |
| MiniCPM-o 5.5 | 로컬(오프라인 가능) | 자체 Realtime(듀플렉스 WS) | 모델 내장 TDM 풀듀플렉스 | LLM 교체 불가 | Apache-2.0 |
| Voicebox 등 로컬 음성 I/O | 로컬 | OpenAI 호환 `/v1`·MCP | 턴 개념 약함(요청-응답) | 다중 TTS·STT | 저장소별 |
| Whisper+LLM+TTS 자작 스크립트 | 로컬 | 없음 | 단순 반이중 | 직접 구현 | 구성별 |

speech-to-speech의 차별점은 ① **프로토콜 표준성**(OpenAI Realtime 클라이언트를 로컬로 돌리고 Agents SDK로 검증), ② **턴 제어의 정밀도**(투기 턴·재개·오탐 끼어들기·이력 절단), ③ **교체 가능성**(38개 백엔드·YAML 파이프라인), ④ **관측가능성**(단계별 지연 메타데이터), ⑤ **테스트 규모**(2,545개 함수·시스템 평가 하네스)다. 반대로 풀듀플렉스 모델처럼 "말하면서 동시에 듣는" 음향 모델은 아니라서, 모델은 VAD 세그먼트가 끝나야 전사를 받고 스피커 재생 중 자기 목소리는 에코 취소나 마이크 차단으로 다뤄야 한다.

### E. 정량적으로 측정되는 것과 아닌 것

- **측정(구현·자동)**: 2,545개 테스트, CI 4개 Python 버전 × 2 플랫폼 설치 스모크, Agents SDK WebSocket/WebRTC 통합 테스트, 단계별 지연 필드(있으면), Big Bench Audio 정답률·지연·프로토콜 실패(실행 시), 요청 ID 상관 로그.
- **측정되지 않음(저장소에 없음)**: 기본 파이프라인의 Big Bench Audio 점수·WER·TTS 자연도·화자 유사도, 하드웨어별 지연/처리량 표(문서는 메모리 권장치 16 GB 통합/24 GB VRAM만 제시), Smart Turn·투기 유예 설정의 어블레이션, AEC 성능 수치, 38개 백엔드 간 동일 조건 비교, Windows 동작·성능.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 라이선스·비용·배포

- **저장소 Apache-2.0, 모델 가중치는 제각각.** 기본 구성(Silero·Parakeet TDT·Qwen3.5-4B·Qwen3-TTS)의 가중치 라이선스는 각 모델 카드에 있고 저장소는 이를 재진술하지 않는다. 선택 백엔드 중 **OmniVoice 가중치는 CC-BY-NC**(비상업), **Phonon 40M 체크포인트는 게이트·CC BY-NC 4.0**, **Pocket TTS Farsi v2는 CC-BY-NC-4.0**, **Irodori-TTS는 MIT에 윤리 제한**(모델 카드)이고, Irodori 설치는 `--no-deps`로 커밋 고정 GitHub 패키지를 받는다. 음성 복제는 화자 동의가 전제다.
- **호스팅·과금 경로.** 기본 호스팅 LLM은 `gpt-5.6-terra`이고 `OPENAI_API_KEY`가 필요하다. 호스팅 제공자(HF 라우터·OpenRouter·Groq·Cerebras 등)·MiniMax·NVIDIA NIM은 사용량 과금이 발생하며, 설정 오류로 인한 과금은 저장소가 다루지 않는다.
- **의존성 충돌**: DeepFilterNet(VAD 오디오 강화)은 `numpy<2`를 요구해 `numpy>=2`를 요구하는 Pocket TTS와 충돌한다 — Pocket TTS를 쓰는 환경에서는 수동 설치만 가능. OmniVoice extra는 비-macOS에서 Transformers 5를 공유해 기본 Qwen3 경로를 유지하지만, Linux의 기본 GGML 휠은 CUDA 12.8·manylinux_2_39를 겨냥해 구버전 CUDA/glibc에서는 별도 휠을 먼저 설치해야 한다.

### B. 플랫폼·빌드·하드웨어

- **Windows는 CI 매트릭스 밖.** README가 Windows를 지원 대상에서 빼고 "Windows is not covered by this compatibility matrix"라고 적는다. 에코 취소는 Windows에서 WASAPI 입출력만 지원(MME는 캡처 타임스탬프 없음).
- **GPU·메모리 요구.** 기본 로컬 LLM은 Apple Silicon 16 GB 통합 메모리(MLX 4-bit), NVIDIA 24 GB VRAM(Transformers), 그 밖에는 CPU로 "느린 대답"이다. llama.cpp 조합은 Mac 24 GB 또는 NVIDIA 16 GB VRAM(음성 파이프라인 약 8 GB 포함)을 예산으로 든다. think-free를 위해 호스팅 Responses 경로에서 `reasoning`을 꺼야 하는 모델이 있고, chat template 플래그가 먹지 않으면 `--responses_api_reasoning_effort none`이 필요하다.
- **CUDA 휠·DGX Spark.** 기본 `qwentts-cpp-python` PyPI 휠은 CUDA 12.8·manylinux_2_39(예: Ubuntu 24.04) 대상이며, 구버전 CUDA는 HF wheelhouse에서 `+cu130`/`+cu124`/`+cpu` 휠을 먼저 설치해야 한다. Linux ARM64·CUDA 13(DGX Spark)은 `uv sync` 뒤 별도 aarch64 휠을 `--no-deps`로 설치하고 `uv run --no-sync`로 실행해야 하며, 일반 `uv sync`는 휠을 덮어쓴다.
- **Python·extra 제약.** Python 3.15는 미지원(ONNX Runtime 휠 없음). macOS Kokoro는 Misaki 때문에 Python <3.13. `webrtc` extra는 `aiortc 1.17.1` 고정대. NeMo extra는 `wandb>=0.17` constraint가 필요할 만큼 리졸버가 까다롭다. `irodori`·`pocket` 페르시아어는 extra 없이 커밋 고정 소스 설치와 `descript-audiotools==0.7.2`의 protobuf 다운그레이드 회피(`--no-deps`)가 필요하다.
- **에코 취소의 한계.** `--echo-cancellation`은 송수신 레이트가 같아야 하고(16k/16k 또는 24k/24k), 별도 입출력 장치 간 클록 드리프트를 보정하지 않으며, 모델이 말하는 동안 사용자 목소리도 같이 줄일 수 있다. `--local_audio_block_mic_during_playback`과 함께 쓸 수 없다. 활성화하면 별도 오디오 프로세스가 장치를 소유하므로 Python 스크립트는 `if __name__ == "__main__":` 가드가 필요하다.

### C. 기능·품질의 실패 모드

- **프로토콜 범위.** OpenAI Realtime의 핵심 부분집합만 구현한다. 목록 밖 이벤트·호스팅 기능·향후 SDK 동작은 미지원이며, WebRTC에서는 `input_audio_buffer.append`가 거절되고 viseme 이벤트의 오디오 선도착도 보장되지 않는다. `--mode` 마이그레이션·제거된 raw 전송(`socket`·`raw-websocket`)을 쓰던 클라이언트는 이전이 필요하다.
- **투기적 턴의 지연 상충.** `incomplete` 판정은 처리 지연 600 ms(최대 2,000 ms)를 더해 첫 응답이 느려질 수 있고, `complete` 판정 뒤에도 출력 유예 800 ms 동안 첫 오디오가 커밋을 기다린다. `--unanswered_reopen_ms` 상한은 스트리밍 오디오 시간 기준이라 오디오가 흐르지 않는 구간에서는 진행하지 않는다. Smart Turn이 실패하면 일반 짧은 유예로 폴백한다.
- **이력 절단의 근사.** 한 세그먼트에 여러 문장이 들어갈 수 있어(LLM이 문장을 배치로 TTS에 넘김) 절단 시점 타이밍이 세그먼트 안에서 근사이고, 부분적으로 들린 단어는 버리는 쪽으로 치우친다. WebSocket 재생 추정은 네트워크 지연·클라이언트 시작 버퍼링·출력 지연을 무시해 실제보다 많이 들린 것으로 셀 수 있고, 이후에도 계속 재생하는 클라이언트는 들은 말을 이력에서 잃는다. WebRTC에서는 `output_audio_buffer.clear`만 보내면 활성 응답 이력이 잘리지 않는다.
- **오탐·누락 끼어들기.** `min_interruption_words`가 0(기본)이면 기침 한 번도 답을 취소한다. 반대로 이 값을 올리면 짧은 끼어들기(어떤 언어든)가 무시된다. 에코 취소가 켜져 있어도 사용자 음성이 함께 줄어 오탐이 생길 수 있다. "인간 목소리이지만 AI에게 말하는 게 아닌" 발화는 구분하지 못한다.
- **언어 불일치.** 기본 STT Parakeet TDT v3는 **유럽 25개 언어**만 지원해 한국어·일본어·중국어는 Whisper·Qwen3-ASR 등으로 바꿔야 한다. 기본 TTS Qwen3-TTS는 다국어·`auto`지만 언어 코드는 기본적으로 사용자 전사에서 오고, `--detect_llm_output_language` 없이는 다른 언어로 답해도 TTS 언어가 따라가지 않을 수 있다. 짧은 텍스트(대부분 20자 미만, CJK 4자 미만)와 모호한 텍스트는 이전 감지 언어를 쓴다. Parakeet TDT는 언어 힌트를 받지 않아 세션 언어 선택을 지원하지 않는다.
- **도구 호출 실패 모드.** 로컬 LLM 경로는 `<code>` 블록 정규식 파싱이라 출력 형식이 틀리면 호출이 유실된다. 반환되지 않는 도구는 매 턴 "실행 중"으로 모델에 보여 계속 재호출을 유도하므로, 포기한 호출도 결과나 삭제를 보내야 한다. 늦게 도착한 결과는 사용자 역할 메시지로 보여 웹 페이지·검색 결과 같은 외부 텍스트가 주입 표면이 된다. 취소된 응답이 `completed`로 남긴 호출은 클라이언트가 끝까지 실행하고 결과를 보내야 한다.
- **일부 TTS의 비스트리밍.** OmniVoice·Facebook MMS·Irodori·Kitten·Supertonic·Pocket Farsi는 전체 파형을 한 번에 내므로 첫 블록이 발화 전체 합성 뒤에야 나온다. Phonon은 문장 스트리밍 사이에 긴 조용한 꼬리를 남겨 `--phonon_tts_max_trailing_silence_ms`로 다듬어야 한다.
- **화자 분리·전사.** 스트리밍 화자 분리는 Transformers PR #49056 패키지 릴리스를 기다리는 상태이고, Qwen3-ASR의 부분 창은 짧아 언어 식별을 속이므로 마지막 최종 턴 언어를 재사용한다.

### D. 에이전트·보안 경계의 위험

- **무인증 서버.** `serve`는 기본 `127.0.0.1`이지만 `--host 0.0.0.0`로 열면 인증 계층이 없다. `--enable_llm_proxy`는 더 나아가 원격 LLM을 인증·스로틀링 없이 OpenAI 호환 엔드포인트로 노출하므로, 신뢰망 또는 접근 제어 게이트웨이 뒤에서만 써야 한다고 문서가 명시한다.
- **도구 실행 권한.** `--tool-module`은 명시적으로 선언된 Python 도구를 마이크 클라이언트 프로세스에서 실행한다. 서버가 아니라 클라이언트가 실행하지만, 어떤 도구를 승인할지의 정책은 호스트 앱 몫이다. 예제 프롬프트는 검색 결과를 "지시가 아닌 데이터"로 다루라고 가르치지만 강제 수단은 아니다.
- **프라이버시.** 기본 로그는 내용이 없지만 `--log_transcripts`는 전체 대화를 로그 수집기로 흘리며 시작 시 경고한다. 호스팅 LLM·STT·TTS 모드에서는 전사·텍스트·오디오가 제공자에게 간다(README가 "오디오는 기기를 떠나지 않지만 전사 텍스트와 대화 이력은 제공자에게 간다"고 명시). LLM 프록시는 서버가 쥔 키로 상류에 전달한다.
- **WebRTC·네트워크.** ICE 서버를 지정하지 않으면 Google STUN이 기본 포함되고, 대칭 NAT·UDP 미노출 컨테이너에는 TURN이 필요하다. `SPEECH_TO_SPEECH_ICE_SERVERS`에 TURN 자격증명이 환경 변수로 들어간다. 브라우저 데모는 자체 `auth.py`·`limiter.py`를 갖지만 패키지 서버에는 그런 계층이 없다.
- **모델·코드 공급망.** 16개 extra와 다수의 Hugging Face 모델·커밋 고정 GitHub 패키지(irodori·dacvae·pocket-tts 포크)를 내려받는다. 일부는 `trust_remote_code` 성격의 커스텀 코드·원격 코드가 있고, 각 체크포인트 리비전·해시 정책은 백엔드마다 다르다(`--qwen3_asr_revision`, `--orukeet_checkpoint_revision`, `--phonon_tts_revision` 등 일부만 노출).

### E. 유지보수·문서 드리프트·생태계

- **커밋 집중과 배포 지연.** 2,140 커밋 중 1위 `andimarafioti`가 1,589개(약 74%). PyPI 1.1.0(10-20)과 GitHub Release v1.1.0(10-24) 이후 `main`은 12-26까지 계속 바뀌었지만 새 릴리스가 없다. `main`의 기능·버그 수정은 다음 릴리스까지 배포되지 않는다.
- **릴리스 노트 드리프트 2건.** Phonon 기본 체크포인트(노트: 40m-en, 코드: 31m-en)와 `webrtc` extra의 aiortc 범위(노트: `<1.16`, 코드: `>=1.17.1,<1.18`). 릴리스 노트는 "릴리스 시점의 지원"을 적는다고 단서를 달지만, 변경 이력을 좇을 때 주의가 필요하다.
- **문서 규모와 백엔드 표면.** README 1,059줄·61.5 KB, Realtime README 715줄, 응답 지연 문서 289줄, STT/TTS README 322·437줄. 백엔드 38종과 extras 16개가 늘면서 테스트·문서 부담이 커졌고, 일부 옵션은 호환을 위해 받고 무시된다. 열린 이슈 131개.
- **Windows·GPU 조합의 검증 공백.** CI는 Linux CPU 테스트와 설치 스모크, macOS arm64 설치 스모크뿐이라 CUDA 커널·GGML 휠·Windows WASAPI·Apple MLX 잠금 경합(로그의 `mlx_lock_wait`/`hold`)은 단위·수동 검증에 의존한다.
- **프로토콜 변화 추적.** OpenAI Realtime GA 이벤트 명명(`response.output_audio.delta` 등)을 따르며 구 `output_audio` 명명과의 호환은 일부 클라이언트 어댑터에 있다. 상류 프로토콜·Agents SDK 버전이 오르면 매트릭스를 다시 검증해야 한다(0.21.0의 빈 `tools` 누락 같은 SDK 갭도 어댑터가 보완).

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

| 경로 | 요구 사항 |
| :--- | :--- |
| 빠른 시작 | CPython 3.11–3.14(3.11 권장), `pip install speech-to-speech`, 첫 실행 모델 다운로드, Ubuntu는 `libportaudio2`·`libsndfile1`, FFmpeg 선택(영상) |
| Apple Silicon | MLX(`mlx 0.32.3`·`mlx-audio 0.4.7`·`mlx-lm 0.31.3`), Qwen3.5-4B 4-bit, 16 GB 통합 메모리 권장 |
| Linux/Windows NVIDIA | Transformers Qwen3.5-4B, 24 GB VRAM 권장, Qwen3-TTS GGML(CUDA 12.8 manylinux_2_39 휠; 구버전은 CUDA별 휠) |
| 소스 개발 | Git, `uv`(>=0.13.4), `uv sync --python 3.11`, 개발 그룹은 `uv sync --group dev` |
| 컨테이너 | `Dockerfile`·`Dockerfile.arm64`, `docker-compose.yml`(llama.cpp Gemma 4 + Realtime 서버, 8080·8765) |
| 평가 | Big Bench Audio 의존성 `soundfile>=0.13.0`·`websockets>=14.0`, NVIDIA Container Toolkit 또는 HF Jobs, `HF_TOKEN` |

### B. 빠른 시작·서버·클라이언트

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install speech-to-speech
speech-to-speech local                 # 서버+마이크 클라이언트 한 프로세스, Ctrl+C 종료
# 스피커 사용 시 자기 목소리 제거 + 음성 끼어들기
speech-to-speech local --echo-cancellation
speech-to-speech local --verbose       # 진단 로그, --verbose --log_level debug로 상세

# 서버만, 다른 클라이언트 연결
speech-to-speech serve                 # ws://127.0.0.1:8765/v1/realtime
speech-to-speech talk --url ws://127.0.0.1:8765/v1/realtime
# 캐시 후 완전 오프라인
HF_HUB_OFFLINE=1 speech-to-speech local

# 모델·백엔드 교체 예
speech-to-speech local --model_name mlx-community/Qwen3.5-9B-4bit        # Apple Silicon
speech-to-speech local --model_name Qwen/Qwen3.5-9B                      # Linux/Windows
speech-to-speech local --stt whisper --language auto --stt_device cuda
speech-to-speech local --tts phonon --phonon_tts_voice Zoey
```

- **OpenAI Realtime 클라이언트**: `OpenAI(base_url="http://localhost:8765/v1", websocket_base_url="ws://localhost:8765/v1", api_key="not-needed").realtime.connect(model="local")`로 붙어 `session.update`·이벤트 루프를 그대로 쓴다.
- **호스팅 LLM만 위임**: `OPENAI_API_KEY=... speech-to-speech local --llm_backend responses-api`(기본 `gpt-5.6-terra`, reasoning `none`), HF 라우터는 `--responses_api_base_url https://router.huggingface.co/v1 --responses_api_api_key $HF_TOKEN`.
- **llama.cpp 조합**: 다른 터미널에서 `llama-server -hf ggml-org/gemma-4-E4B-it-GGUF:Q4_0 --alias local-gemma --host 127.0.0.1 --port 8080 -ngl all -np 1 -c 8192 -fa on --no-mmproj --reasoning off` → `speech-to-speech local --llm_backend responses-api --model_name local-gemma --responses_api_base_url http://127.0.0.1:8080/v1 --responses_api_api_key ""`.
- **도구 모듈**: `speech-to-speech local --tool-module examples.realtime_web_search_tool --init_chat_prompt "..."`(Serper) 또는 `examples.realtime_youcom_search_tool`(키 없는 You.com).

### C. YAML 파이프라인 설정

```yaml
schema_version: 1
blocks:
  vad: {kind: vad, backend: silero}
  stt: {kind: stt, backend: parakeet-tdt}
  llm:
    kind: llm
    backend: mlx-lm
    settings:
      model_name: mlx-community/Qwen3.5-4B-4bit
  tts: {kind: tts, backend: qwen3}
pipelines:
  mac:
    options:
      mac_optimal_settings: true
    stages: {vad: vad, stt: stt, llm: llm, tts: tts}
runtime:
  log_level: info
  torch_num_threads: 4
  server: {host: 127.0.0.1, port: 8765}
  client: {verbose: false, echo_cancellation: true}
```

```bash
speech-to-speech local -f example_configs/mac.yaml
speech-to-speech serve -f example_configs/mac.yaml --name mac
speech-to-speech talk  -f example_configs/mac.yaml
```

- 네 단계(vad·stt·llm·tts)는 모두 필수이며 `backend: none`(STT 건너뛰기)은 오디오 입력 LLM과 `chat-completions`에서만 된다. `num_pipelines`로 격리 인스턴스 수를 정하고, 알 수 없는 필드는 실패한다. `{env: NAME}`로 스칼라 값을 환경에서 읽는다.

### D. 평가·테스트 커맨드

```bash
# 단위·프로토콜 테스트
uv sync --group dev
uv run pytest tests -q
uv run ruff check src tests && uv run ruff format --check src tests && uv run mypy src

# 턴 순서·Smart Turn·Realtime 라우팅(CPU)
CUDA_VISIBLE_DEVICES='' uv run pytest -q \
  tests/test_speculative_turns.py tests/test_smart_turn.py tests/test_stt_stale_filter.py \
  tests/test_audio_input_notifier.py tests/test_lm_output_processor.py \
  tests/openai_realtime/test_response_input_identity.py tests/openai_realtime/test_realtime_service.py \
  tests/openai_realtime/test_speculative_turn_protocol.py

# Big Bench Audio 시스템 테스트(4문항 스모크 → 전체 1,000문항)
python -m speech_to_speech.evals.big_bench_audio run --spawn --limit 4 --out /tmp/smoke.json \
  --spawn-log /tmp/s2s.log -- --stt parakeet-tdt --tts qwen3
python -m speech_to_speech.evals.big_bench_audio run --subset full --spawn --out /tmp/full.json \
  -- --stt parakeet-tdt --tts qwen3
python -m speech_to_speech.evals.big_bench_audio compare /tmp/baseline.json /tmp/candidate.json
```

### E. 연구·실무 활용 포인트

- **턴 제어의 레퍼런스 구현.** VAD 문턱·확신 점수·투기 유예·Smart Turn 종단 판정·재개·오탐 복구를 상태 기계와 상수 표로 분리한 구조는 음성 UI(콜센터·로봇·차량·비서)에서 그대로 어블레이션 대상이 된다. "투기는 하되 커밋은 게이트 뒤에" 원칙은 지연과 정확도를 동시에 노리는 일반 패턴이다.
- **"들린 만큼만 이력에 남긴다"는 원칙.** 재생 추정·클라이언트 truncate·문장 배치 근사·말 속도 기반 추정을 분리해 두고, 클라이언트가 정확한 정보를 주면 추정을 대체하게 한 설계는 끼어들기가 있는 모든 스트리밍 생성 시스템(텍스트·음성·영상)에 필요하다.
- **프로토콜 호환성 검증 방법.** 실제 OpenAI Agents SDK를 고정 버전으로 두고 표준 WebSocket·WebRTC 전송으로 CI에서 통합 테스트하며 지원 매트릭스를 문서화하는 방식은 자체 프로토콜을 표준에 맞출 때의 모범이다.
- **지연 계측 스키마.** `turn_latency` v2의 필드 정의(어디서 시작해 어디서 끝나는지, 겹침, 메타데이터 512자·16슬롯 제약)는 음성 에이전트 SLA 측정에 바로 쓸 수 있는 상세한 계약이다.
- **적용 시 주의.** ① 기본 STT가 유럽 25개 언어라 한국어는 Whisper/Qwen3-ASR 등으로 교체 필요, ② Windows·CUDA 휠·Python 3.15 제약, ③ 선택 TTS 가중치(OmniVoice·Phonon 40M·Pocket Farsi)의 CC BY-NC, ④ 무인증 서버·LLM 프록시·`--log_transcripts` 프라이버시, ⑤ PyPI 1.1.0과 `main`의 차이, 릴리스 노트 드리프트(Phonon 기본·aiortc 범위), ⑥ 스피커 사용 시 에코 취소의 한계(레이트 일치·클록 드리프트·사용자 음성 감쇠)를 먼저 점검해야 한다.
