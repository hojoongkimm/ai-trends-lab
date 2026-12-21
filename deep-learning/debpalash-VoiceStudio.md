# 🎙️ VoiceStudio: 내 기기에서 돌아가는 오픈소스 음성 스튜디오 — 646개 언어 OmniVoice 확산 언어 모델 TTS·제로샷 복제·더빙·MCP 음성 계층, AGPL-3.0

- **Repository**: [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)
- **Stars**: ⭐ 131,751 (forks 14,831, watchers 435, open issues 71, created 2026-04-09 21:40 UTC, last push **2026-12-20 16:29 UTC**, 기본 브랜치 `main`, 최근 커밋 `9a4bdeb` "Merge pull request #4886 from debpalash/polish/automation-design"(2026-12-20 03:24 UTC), `main` 커밋 약 9,094개, 릴리스 72개(안정 `v0.6.1` 2026-12-12, 최신 프리릴리스 `v0.6.2-beta.1` 2026-12-19), GitHub 언어 Python 17.94 MB·TypeScript 9.57 MB·Kotlin 1.81 MB·Swift 1.80 MB·JavaScript 1.75 MB·Rust 0.16 MB·CSS·Shell·Nix·PowerShell·C·HTML·Dockerfile·C++·CMake, AGPL-3.0, 저장소 트리 5,284개 blob·437개 디렉터리·5,722개 항목·비압축 약 115.7 MB, 저장소 크기 240,561 KB; 2026-12-21 13:0x KST 조회). 홈페이지는 [voicestudio.sh](https://voicestudio.sh).
- **Category**: `Deep Learning` / Local Speech Foundation Model Serving, Zero-shot TTS, Voice Cloning, Dubbing & Transcription
- **Project**: Palash Debnath(제작자·코어 팀)와 Shimul Debnath(코어 팀). 기본 TTS 엔진 **OmniVoice**는 k2-fsa/OmniVoice(Xiaomi Corp., Han Zhu 등, [arXiv:2604.00688](https://arxiv.org/abs/2604.00688), v3 2026-04-21)로, VoiceStudio가 `omnivoice/` 패키지로 저장소 안에 포함한다. Pro(폐쇄소스 상용 빌드)와 Cloud(출시 예정) 유료 상품이 붙어 있다.
- **License / Runtime**: 앱은 **AGPL-3.0-only**(상업 이용은 AGPL 조건 안에서 가능, 폐쇄소스 상용은 Pro 라이선스). 저장소 내 `omnivoice/` 모델 코드는 업스트림 Apache-2.0이고, **모델 가중치는 모델별 라이선스**다 — 기본 OmniVoice 가중치는 CC-BY-NC(비상업). `backend/config/model_licenses.json`은 설정된 모델 저장소 63개와 미해결 자산 계열 7개를 기록하며 `commercial_use: true`로 정리된 레코드는 없다. Python `>=3.11`(`pyproject.toml` 버전 `0.6.2-beta.1`, `uv.lock`), Bun 1.4.2 모노레포(Electron + React 19 + FastAPI, 기본 포트 3900, Alembic 마이그레이션 21개). 설치 대상은 macOS 13.3+(Apple Silicon MPS)·Windows 10/11 x64(CUDA, AMD ROCm 선택적, CPU)·Linux x64(CUDA/CPU, GGUF 엔진 Vulkan)·Docker(CPU/CUDA/ROCm)·Android 10+·iOS/iPadOS 17+다.
- **Key Themes**: 646개 언어·581k시간 OmniVoice 확산 언어 모델 방식의 이산 비자기회귀(NAR) TTS, 8코드북 Higgs-Audio-v2 토큰·Qwen3-0.6B 초기화·32스텝 반복 unmasking·CFG 2.0·layer penalty 5.0, 24 kHz 모노·약 6 GB VRAM 하한, TTS 엔진 22종+효과음 1종·ASR 엔진 12종의 어댑터 카탈로그, 화자 분리(pyannote+WhisperX) 다중 화자 더빙, 19개 도구 MCP 서버·6개 리소스·3개 프롬프트, OpenAI·ElevenLabs 호환 로컬 음성 플랫폼(`/.well-known/voicestudio-speech`), 50개 인터페이스 언어

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

음성 AI의 주류 경로는 클라우드 API다. ElevenLabs·MiniMax 같은 서비스는 품질이 높지만 데이터가 기기 밖으로 나가고, 요금·계정·네트워크에 묶이며, 로컬 자동화(받아쓰기 단축키, 에이전트 음성 도구, 더빙 파이프라인)에 직접 붙이기 어렵다. 반대로 오픈소스 로컬 TTS는 대개 **단일 엔진 데모**(노트북·스크립트 한 벌)에 머문다. 엔진마다 파이썬 의존성이 충돌하고, 보이스 클로닝·보이스 디자인·더빙·화자 분리·오디오북·받아쓰기를 하나의 앱으로 묶지 못하며, 엔진별 가중치 라이선스를 사용자에게 투명하게 보여주지 않는다.

VoiceStudio의 설계 직관은 **모델 품질·서빙 평면·스튜디오 UX·에이전트 인터페이스를 분리하는 것**이다.

- **모델 계층**: 기본 엔진 OmniVoice가 646개 언어 제로샷 음성 복제와 보이스 디자인을 맡는다. 텍스트→의미 토큰→음향 토큰의 2단계 대신 텍스트를 8코드북 음향 토큰으로 **직접** 사상하는 확산 언어 모델 방식의 비자기회귀 구조라 파이프라인이 짧고 빠르다. 모델은 Qwen3-0.6B 사전학습 언어 모델로 초기화해 명료성을 얻는다.
- **서빙 계층**: FastAPI 백엔드가 `:3900`에서 HTTP·WebSocket·MCP를 제공한다. 엔진은 어댑터 계약 뒤에 두고, **엔진 능력(언어·모드·인라인 태그·플랫폼·VRAM 안내)을 데이터로 선언**해 클라이언트가 `GET /v1/audio/capabilities`와 `GET /.well-known/voicestudio-speech`로 발견하게 한다. 의존성이 무거운 엔진은 자체 가상환경의 서브프로세스(sidecar)로 격리하고, 기본적으로 한 번에 한 TTS 엔진만 상주시킨다.
- **스튜디오 계층**: Electron + React 19 데스크톱/웹 UI가 보이스 클로닝, 말로 목소리를 묘사하는 보이스 디자인, 영상 더빙, 받아쓰기 위젯, 전사, 화자 분리, 보컬 분리, 오디오북·스토리, 배치 큐를 제공한다.
- **에이전트 계층**: 실행 중인 백엔드에 `/mcp`로 마운트되는 MCP 서버(19개 도구)가 에이전트가 대신 말하고, 복제하고, 전사하게 한다. 번역 도구는 의도적으로 MCP에 두지 않는데, 백엔드 번역 기본 경로가 온라인 프로바이더라서 로컬 우선 원칙이 깨지기 때문이다.

음성 합성 자체는 OmniVoice의 정확한 확률 모델에 의존한다. 581k시간·646개 언어 데이터로 학습된 확산 언어 모델은 ① 마스킹된 모든 코드북 위치를 한 번에 학습하는 **전 코드북 랜덤 마스킹**, ② 사전학습 LLM 초기화, ③ 낮은 SNR부터 채우는 시간 이동(shifted) unmasking 일정과 분류기-자유 가이던스(CFG), ④ 코드북 층 페널티라는 네 가지 장치로 명료성과 속도를 맞춘다. VoiceStudio는 이 모델 위에 22개 TTS 어댑터·12개 ASR 어댑터·더빙 오케스트레이션·라이선스 고지 레지스트리·로컬 API·MCP 계약을 얹는다.

---

## 2. 수학적 정식화·아키텍처·귀납적 편향 (Architecture, Formulation & Inductive Bias)

### A. OmniVoice 확산 언어 모델 TTS의 정식화

**토큰화와 네트워크.** 텍스트 $X$와 선택적 음성 프롬프트 $Y$(보이스 클로닝 참조 음성의 토큰·전사)를 조건으로, Higgs-Audio-v2 토크나이저가 음성을 $C=8$개 코드북, 코드북당 어휘 $V=1{,}025$(마스크 ID `1024` 포함)의 이산 토큰 $x_{t,c}$로 인코딩한다. 역방향(bidirectional) Transformer 골격은 Qwen3-0.6B 사전학습 가중치로 초기화되고, 입력 임베딩은 $C \times V$ 크기(8×1,025)의 오디오 임베딩 표와 선형 출력 헤드 $\mathrm{hidden}\to C\times V$로 텍스트·오디오 토큰을 같은 시퀀스에 넣는다(`omnivoice/models/omnivoice.py`의 `OmniVoice`: `audio_embeddings`, `codebook_layer_offsets`, `audio_heads`).

**학습 목표 — 전 코드북 랜덤 마스킹.** 임의의 마스킹된 위치 집합 $\mathcal{M}$(위치 $t$와 코드북 $c$의 쌍)에 대해, 마스킹된 **모든 코드북**의 로그확률을 동시에 최대화한다.

$$
\mathcal{L}=-\sum_{(t,c)\in\mathcal{M}}\log P\left(x_{t,c}\mid X,Y;\theta\right)
$$

이 손실은 코드북별 평균 교차엔트로피를 가중치로 합치는 구현과 같다. `OmniVoiceConfig`의 기본 코드북 가중치는 `[8, 8, 6, 6, 4, 4, 2, 2]`(합 40으로 정규화)이고, `forward()`는 각 코드북의 유효 위치 평균 손실을 구해 정규화 가중치로 가중합한다. 논문 Table 5는 이 전 코드북 랜덤 마스킹이 SoundStorm·MaskGCT식 단일 코드북 마스킹과 단일 코드북 손실 계산보다 좋다고 보인다(LibriSpeech-PC WER 1.57 vs 2.04·3.00). 다국어 데이터 불균형은 언어별 반복 인자

$$
r_{i}=\max\left(1,\ \mathrm{round}\left(\left(\frac{D_{\max}}{D_{i}}\right)^{1-\beta}\right)\right)
$$

로 완화하며, 논문 구현은 $\beta=0.8$이다(1.0이면 자연 장꼬리, 0.0이면 균일 분포). 학습은 AdamW, 피크 학습률 $10^{-4}$, 3% 워밍업의 코사인 스케줄, BF16, GPU당 8,192 토큰 패킹으로 8×H800에서 수행해 다국어 변형 2M 업데이트 9.66일, Emilia 이중언어 변형 300k 업데이트 1.33일이 걸렸다.

**추론 — 목표 길이 추정과 32스텝 반복 unmasking.** 출력 길이는 참조/프롬프트 오디오 길이와 문자별 스크립트 기층 가중치 $w(c)$의 총합 비율로 정한다.

$$
D_{\mathrm{target}}=D_{\mathrm{prompt}}\cdot\frac{W_{\mathrm{target}}}{W_{\mathrm{prompt}}},\quad W=\sum_{c\in\text{text}}w(c)
$$

누적 unmasking 비율 $r_{n}$은 $N=32$스텝에 대해 $\tau=0.1$의 시간 이동 일정을 따르고, $n$번째 스텝에서 새로 unmask할 토큰-코드북 칸 수는 $k_{n}=r_{n}-r_{n-1}$이다.

$$
r_{n}=\frac{\tau (n/N)}{1+(\tau-1)(n/N)},\quad \tau=0.1,\quad N=32
$$

스텝마다 모델을 조건(cond) 입력과 무조건(uncond) 입력 두 번 포워드해 로그확률을 얻고, **로그-소프트맥스 공간 CFG**(가이던스 스케일 $s=2.0$)로

$$
\log\tilde{p}(a)=\log p_{c}(a)+s\left(\log p_{c}(a)-\log p_{u}(a)\right)
$$

를 만든다(마스크 토큰 확률은 $-\infty$ 처리). 각 (코드북, 위치) 칸의 신뢰도는 $\max_{a}\log\tilde{p}(a)$이고, 여기서 **코드북 층 페널티**(`layer_penalty_factor=5.0` × 코드북 인덱스)를 빼 낮은 코드북부터 unmask되게 편향을 주고, 위치 선택에는 **Gumbel 노이즈**를 온도 `position_temperature=5.0`으로 더해 국소 최적을 피한다. 상위 $k_{n}$개 마스킹 칸을 골라 토큰 ID는 `argmax`(기본 `class_temperature=0`, 탐욕적)로 채우고, 마지막 스텝에서 남은 칸을 모두 채운다. 구현 기본값은 `OmniVoiceGenerationConfig(num_step=32, guidance_scale=2.0, t_shift=0.1, layer_penalty_factor=5.0, position_temperature=5.0, class_temperature=0.0, denoise=True, audio_chunk_duration=15.0, audio_chunk_threshold=30.0)`이며, 30초를 넘는 긴 목표는 15초 청크로 나눠 이어 붙이고, 출력은 24 kHz 모노(고역통과+컴프레서 마스터링 체인 자동 적용)다.

**학습 변형과 조건.** 프롬프트 잡음 제거 과제는 참조 오디오에 합성 잡음·잔향을 넣고 `<|denoise|>` 조건 토큰으로 걸은 뒤 깨끗한 음성을 학습하는데, 논문 Table 7에서 UTMOS 4.23→4.32로 오르고 SIM-o는 0.697→0.668로 살짝 내린다(깨진 프롬프트에서 더 깨끗한 음성을 만드는 대가). 보이스 디자인은 성별·나이·음높이·스타일·억양을 `instruct` 문자열로 조건화하고, 비언어 태그(`[laughter]`, `[sigh]` 등)와 병음·CMU 음소 발음 덮어쓰기를 텍스트에 섞어 학습한다.

### B. VoiceStudio 모노레포 구조

| 계층 | 위치 | 규모·구성 | 역할 |
| :--- | :--- | :--- | :--- |
| 모델 패키지 | `omnivoice/` | `models/omnivoice.py` 2,227줄(+`omnivoice_flashinfer.py`), `data/`, `training/`, `eval/`, `utils/`, `cli/` | OmniVoice 학습·평가·추론, CLI(`omnivoice-infer` 등) |
| 백엔드 | `backend/` | FastAPI, 라우터 49개(파일 53개, `setup/` 포함), 서비스 155모듈(파일 177개), 엔진 어댑터 파일 74개, Alembic 마이그레이션 21개, `mcp_shim/`, `speech_client/`, Pydantic 스키마, 플러그인 SDK | HTTP/WS 평면, 작업 큐, 엔진 선택·적재 소유권, 모델 관리 |
| 데스크톱·웹 UI | `electron/` | 파일 2,266개, main/preload/renderer(React 19)·shared, Vite 웹 빌드, i18n 로케일 | 스튜디오 UI, 백엔드 감독, 업데이터, 네이티브 IPC |
| 네이티브·모바일 | `native/desktop-bridge/`, `mobile/` | Rust 헬퍼 1개, 모바일 파일 632개(Kotlin·Swift) | 데스크톱 브리지, Android/iOS 온디바이스 미리보기 |
| 테스트 | `tests/`, `backend/tests/`, `electron/**/*.test.ts(x)` | Python 테스트 파일 1,122개 + 70개, UI 테스트 652개 | pytest 기본 수집, 격리된 백엔드 세션, Vitest/jsdom 세 러너 |
| 배포·문서 | `deploy/`, `scripts/`, `docs/`, `bin/`, `store/` | Dockerfile/compose·보안 하한, 스크립트 100개, 문서 파일 283개, README 번역 19개, 사전 빌드 `omnivoice-tts` 사이드카 | 패키징·CI 워크플로 11종·번역·F-Droid/Obtainium |

- **엔진 어댑터 계약**: 새 TTS/ASR 엔진은 `backend/engines/<engine>/`에 붙는다. `backend/config/models.yaml`이 운영 카탈로그이고 `backend/config/model_licenses.json`이 라이선스 인벤토리다. 엔진 목록과 설치 여부는 `GET /engines/tts`, `GET /engines`가 실시간 상태로 돌려주고, 선언 메타데이터는 `/.well-known/voicestudio-speech`·`/v1/audio/capabilities`에 실린다.
- **엔진 범위**: TTS 어댑터 22행(기본 VoiceStudio(OmniVoice), OmniVoice GGUF, OmniVoice subprocess, VoxCPM2, IndexTTS 2.5, CosyVoice 3, CosyVoice 3 GGUF, Qwen3-TTS Base/VoiceDesign/CustomVoice, dots.tts(2B), MOSS-TTS-v1.5(8B), MOSS-TTS-Nano, Confucius4-TTS, Ming-3.0-tts(0.5B), PocketTTS, KittenTTS, Supertonic-3, MLX-Audio(Kokoro·CSM·Dia 등), GPT-SoVITS, Sherpa-ONNX, audio.cpp Breeze-TTS-2, audio.cpp dots.tts SOAR), 효과음 1종(MOSS-SoundEffect v2.0), ASR 12행(WhisperX 기본, Faster-Whisper·격리 모드, MLX Whisper, PyTorch Whisper, whisper.cpp, Parakeet TDT NeMo/MLX, Moonshine, FunASR SenseVoice, Sherpa-ONNX 받아쓰기, OpenAI 호환 엔드포인트).

### C. 서빙 계약 — 능력 선언, 격리, 자원 관리

- **능력 선언을 데이터로**: `tts_engines.<id>`는 `languages`(ISO 코드, `["multi"]`, 또는 모델 의존 시 `null`), `modes`(clone, design, instruct, emotion, preset_voices, voice_conversion), `emotion`(graded, direction, preset, none), `inline_tags`(pause, 허용 span 태그 `markup`, `reactions`, `semantics`, `unknown: "spoken"`), `platforms`(cuda, rocm, mps, vulkan, cpu 등), `min_vram_gb`(권고값, 강제 안 함), `isolation`(in-process 또는 subprocess), `docs_url`을 갖는다. 지원하지 않는 언어가 선택되면 잘못된 언어로 말하지 않고 엔진 이름과 지원 목록을 붙여 합성을 중단한다.
- **격리와 적재**: 기본 OmniVoice는 in-process(CUDA·ROCm fp16+`torch.compile`, Apple Silicon은 MPS, Intel Arc XPU는 bfloat16, CPU는 float32)이고, 의존성이 큰 엔진은 자체 가상환경의 서브프로세스다. `OMNIVOICE_SINGLE_ENGINE_RESIDENT=1`(기본)이 한 번에 한 TTS 엔진만 상주시키며, 유휴 900초(사이드카 300초) 뒤 언로드한다. 다중 GPU 호스트는 `CUDA_VISIBLE_DEVICES`를 UI에서 GPU UUID로 고정한다.
- **자원·시간 예산**: `OMNIVOICE_GPU_WORKERS`는 자유 VRAM 기준 자동(5 GB당 1개, 최대 4, MPS/CPU는 1)이고, 생성 시간 예산은 가속 호스트 300초(1,200자 초과 시 40자당 +1초), CPU 호스트는 기본 600초에 4초/문자로 늘어나 최대 2시간이다. 엔진의 VRAM 하한보다 VRAM이 적은 CUDA·ROCm 카드, 또는 메모리 몫이 하한보다 작은 Apple Silicon Mac은 CPU 등급 예산을 받는다. OmniVoice는 이 저장소에서 **측정된 VRAM 하한이 있는 유일한 엔진**으로 6 GB(4 GB 카드에서 시스템 RAM 페이징으로 수 분 지연)다. GPU 큐 대기 상한은 1,800초, 생성 후 선택적 RAM 오프로드(`OMNIVOICE_OFFLOAD_AFTER_GENERATION=1`, 유휴 유예 3초)와 통합 메모리 헤드룸 6 GB 규칙이 있다.
- **가속**: CUDA에서 Triton을 가져올 수 있고 GPU 구조가 지원되면 `torch.compile`을 시도한다(Ampere sm_80 이상은 CUDA 그래프를 쓰는 `reduce-overhead`, Turing·Volta(T4)는 `default`). `OMNIVOICE_FLASHINFER=1`은 FlashInfer 커널(packed CFG 어텐션, 융합 RMSNorm/RoPE/GEMM)로 약 2배를 노리고 CUDA 그래프 모드는 `graph`, 실패하면 표준 경로로 폴백한다. 저VRAM에는 OmniVoice GGUF(Q8_0 약 945 MB, Q4_K_M 약 659 MB, CUDA·Vulkan·Metal·CPU)가 자동 양자화 선택으로 쓰인다.

### D. 더빙·전사·보이스 디자인 파이프라인

**더빙 단계.** ① 오디오 추출(선택적 음성/배경 분리, 자막 다운로드) → ② 전사(기본 WhisperX: 단어 타임스탬프+화자 분리) → ③ 번역(LLM 프로바이더 동시 요청 6개, Argos·NLLB-200 오프라인 2종, Google·DeepL·Microsoft·MyMemory 온라인, 붙여넣기 번역은 타임스탬프·번호·줄 순서 3형식 자동 감지) → ④ 세그먼트별 합성 → ⑤ 믹싱·내보내기(SRT/VTT 화자 라벨, 타임라인, 바뀐 큐만 증분 재렌더).

**화자 분리.** 기본 스택은 pyannote다. `pyannote/speaker-diarization-3.1`과 `pyannote/segmentation-3.0`은 Hugging Face **게이트 모델**이라 토큰뿐 아니라 같은 계정으로 라이선스 동의가 필요하다. 화자마다 목소리를 복제하고, 두 화자에 걸친 줄은 화자 변경 지점에서 쪼개며, 깨끗한 발화가 약 3초 미만인 화자만 기본 목소리로 대체한다(다른 화자의 클론을 섞지 않음). 겹치는 줄에는 줄별 참조를 주지 않는다. 모델이 없거나 로드가 안 되면 **무음 간격 휴리스틱**으로 폴백해 더빙은 끝까지 마치되, 비슷한 음높이의 빠른 대화는 합쳐질 수 있다고 경고한다. FunASR은 `cam++` 화자 모델로 인라인 분리를 하고, Sortformer는 `audio.cpp` 런타임이 따로 필요하다.

**받아쓰기·스트리밍.** 로컬 음성 플랫폼은 OpenAI 호환 `POST /v1/audio/transcriptions`, ElevenLabs 호환 `POST /elevenlabs/v1/speech-to-text`, WebSocket `/v1/audio/transcriptions/stream`(기본 WebM/Opus 바이너리 프레임, `?pcm=1&sr=16000`으로 16 kHz 모노 PCM), `GET /v1/audio/capabilities`, `GET /.well-known/voicestudio-speech`(프로토콜 `voicestudio.speech.v1`)를 제공한다. 전사 파일 입력은 경로·용량 상한을 두고 업로드 파일명은 베이스 이름으로 줄여 multipart 헤더에 넣는다. 받아쓰기 위젯은 백엔드가 ASR 모델을 따뜻하게 유지하는 것을 전제로 전역 단축키와 포커스 프롬프트 삽입을 맡는다.

**표현과 텍스트 계약.** 모든 엔진이 `[pause]`, `[pause 500ms]`, `[slow]`/`[/slow]`, `[fast]`/`[/fast]`, `[emphasis]`/`[/emphasis]`, `[spell]`/`[/spell]`을 처리하고, 문단 간 무음은 `paragraph_gap_ms`(0–5,000 ms)로 준다. `[laughter]`/`[sigh]`는 기본 엔진(OmniVoice 계열)이, `[laughter]`는 CosyVoice 3도 지원하고, `[breath]`는 CosyVoice 3만 지원한다. 감정은 IndexTTS 2.5의 등급형(graded) 슬라이더, CosyVoice 3·VoxCPM2의 서술형 지시(direction), Qwen3-TTS CustomVoice가 다룬다. **인식하지 못한 태그는 지우지 않고 그대로 엔진에 전달**하므로 지원하지 않는 태그는 소리 내어 읽힌다. 이를 안전하게 하려고 텍스트 정규화(`backend/services/text_normalization.py`)는 모든 `[…]` 구간을 건너뛰고, 장문 청커(`backend/services/chunked_tts.py`)는 괄호 태그 안에서 자르지 않으며, 숫자 범위·줄임말·마크다운 강조만 정규화한다.

### E. MCP 서버와 로컬 API 계약

- **마운트**: MCP 서버는 실행 중인 백엔드의 `/mcp`에 마운트된다(Streamable HTTP `http://localhost:3900/mcp/`). stdio 전용 클라이언트는 `python -m backend.mcp_shim`을 쓴다.
- **도구 19개**: `generate_speech`, `clone_voice`, `describe_voice`, `design_voice`, `transcribe`, `list_voices`, `list_personalities`, `list_languages`, `check_health`, `list_engines`, `search_gallery_voices`, `list_projects`, `get_project`, `list_history`, `get_generation`, `list_dub_history`, `start_dub_prep`, `list_jobs`, `get_job_status`. 모든 도구가 MCP 애노테이션(`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint: false`)과 제목을 갖고, 파괴적 도구는 없다.
- **리소스 6개·프롬프트 3개**: `voice://{profile_id}`, `voices://all`, `languages://popular`, `engines://installed`, `projects://recent`, `history://recent`와 `narrate_script`, `dub_video`, `clone_voice_from_sample`. 라이브러리에서 오는 도구 결과는 백엔드 오류와 같은 비밀·홈 경로 정리기를 거친다.
- **출력 모드와 경계**: `OMNIVOICE_MCP_OUTPUT_MODE`(`resources` 기본·`files`·`both`)로 WAV base64를 대화에서 빼고 `audio_url`·`output_path`로 디스크에 둘 수 있다. `OMNIVOICE_MCP_BASE_PATH`는 파일 인자의 **보안 경계**로, `transcribe(audio_path=…)`, `clone_voice(ref_audio_path=…)`, `start_dub_prep(media_path=…)`는 그 안에서만 읽고(상대 경로는 기준 경로로 해석, 절대 경로는 이미 안에 있어야 하고, 심볼릭 링크는 검사 전 해석), 기준 경로가 없으면 경로 인자를 거부한다. 입력 파일은 경로 검증 뒤 confined no-follow 디스크립터로 연다. `format="ogg"`/`"opus"`는 Opus-in-Ogg를 만들고 ffmpeg가 필요하며, 변환 실패를 WAV로 거짓 성공 표시하지 않는다.
- **로컬 우선·인증**: 루프백 클라이언트는 자격증명이 필요 없고, 원격 네이티브 WebSocket 클라이언트는 설정된 베어러 키를 보낸다. 원격 MCP는 `OMNIVOICE_MCP_REQUIRE_API_KEY=1`로 API 키를 강제할 수 있고(기본 꺼짐), Tailscale Serve 공유에서는 `OMNIVOICE_MCP_OVER_TAILSCALE=1`로 421 Invalid Host를 피한다. 기록·생성 이력·On/Off 같은 관리 권한과 소비 도구 권한은 분리된다.

### F. 라이선스 거버넌스를 데이터로

`backend/config/model_licenses.json`(스키마 v2)은 설정된 모델 저장소 63개와 미해결 자산 계열 7개를 기록하고, 각 레코드에 업스트림 라이선스 라벨, 상업 이용 검토 플래그, 출처·증거 링크, 검토 노트, 검사한 모델 카드 리비전을 둔다. `commercial_use: true`는 검토자·날짜·리비전·범위가 있어야만 붙일 수 있는데 현재 그런 레코드는 없다. `false`는 비상업 조건(`noncommercial`)과 미완료 검토(`unreviewed`) 둘 다를 뜻한다. 네 개의 비상업 레코드는 OmniVoice·OmniVoice-GGUF·NLLB·Llama-OuteTTS 출처를 인용한다. CI는 `scripts/check_model_licenses.py`와 `pytest tests/test_model_licenses.py`로 카탈로그 누락·중첩 의존성·하드코딩 기본 저장소·불완전·중복 레코드·상업 플래그 불일치를 실패 처리한다. 다만 정적 스캔은 SDK 내부 사상·외부 서버·사용자 파일을 해결하지 못하므로 미해결로 남긴다고 문서가 명시한다. `GET /models`는 기존 카탈로그 행에 `license_info`를 붙이고 Model Manager가 같은 고지를 보여준다.

### G. 귀납적 편향(Inductive Bias)과 설계 원칙

1. **로컬 우선이 기본값.** 계정 없이 자기 하드웨어에서 돌고, 계정·클라우드가 필요한 것은 선택 상품(Pro·Cloud)뿐이다. 모델 다운로드는 앱이 먼저 묻고, 게이트 모델(pyannote)은 토큰+동의 없이는 받지 않는다.
2. **엔진 불가지론적 어댑터 + 데이터 선언.** 엔진 능력은 코드 분기 대신 선언 데이터로 노출하고, 불일치(지원하지 않는 언어·엔진)는 조용히 넘기지 않고 멈춘다. 새 엔진은 어댑터 디렉터리 하나로 추가되고, 무거운 엔진은 프로세스 경계로 격리해 버전 충돌을 차단한다.
3. **자원을 먼저 보여주고 예산으로 묶는다.** VRAM 하한·현재 장치·라우팅 사유·예상 시간을 생성 전에 보여주고, 실제 하드웨어 등급에 맞춰 시간 예산을 다르게 준다. 측정값(warm RTF, VRAM)은 하네스(`scripts/bench_pipeline.py`)로만 기록하고 추정값을 표에 올리지 않는다.
4. **원문 보존 텍스트 계약.** 입력 텍스트는 괄호 태그·제로폭 조이너·말머리표 등을 보존한 채 엔진에 그대로 보내고, 정규화는 안전한 숫자·약어·마크다운만 건드린다. 모르는 태그는 벗기지 않는다.
5. **고지는 허가가 아니다.** 라이선스 레지스트리는 업스트림 라벨·근거 리비전·런타임 리비전·검토 상태를 분리해 보여주되, 빠진 카드나 게이트 모델을 허가로 해석하지 않는다. 앱 라이선스(AGPL-3.0)는 모델·보이스·생성물의 조건을 대신하지 않는다.
6. **에이전트에게는 최소 경계만 연다.** 파일 인자는 기준 경로 안으로 가두고, 파괴적 도구를 두지 않으며, 번역처럼 온라인 기본값이 있는 기능은 MCP에서 뺀다. 기록·설치·삭제는 관리자 권한으로 분리한다.

---

## 3. 구조적 비교 및 정량 벤치마크 (Comparative Positioning & Quantitative Results)

### A. 기본 엔진 OmniVoice의 정량 결과(arXiv:2604.00688)

**영어·중국어 제로샷 TTS(논문 Table 1).** SIM-o(화자 유사도, 높을수록 좋음), WER/CER(낮을수록 좋음), UTMOS(예측 자연스러움, 높을수록 좋음)이며 파라미터 수는 논문 표기대로 음성 복제 TTS 시스템 전체(토크나이저·보코더 포함)다. Hugging Face 모델 카드는 safetensors 기준 0.6B로 표시한다.

| 모델 | 파라미터 | 학습 데이터 | LibriSpeech-PC SIM-o / WER / UTMOS | Seed-TTS en SIM-o / WER / UTMOS | Seed-TTS zh SIM-o / WER / UTMOS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Ground-truth | - | - | 0.690 / 1.87 / 4.10 | 0.734 / 2.14 / 3.52 | 0.755 / 1.25 / 2.78 |
| IndexTTS2 (AR) | 1.7B | 55k 다국어 | 0.700 / 2.35 / 4.06 | 0.706 / 2.33 / 3.65 | 0.764 / 1.05 / 3.00 |
| CosyVoice3 (AR) | 1.1B | 1,000k 다국어 | 0.694 / 1.59 / 4.28 | 0.696 / 2.17 / 3.96 | 0.778 / 1.14 / 3.32 |
| VoxCPM (AR) | 0.7B | 1,800k 다국어 | 0.717 / 1.74 / 4.18 | 0.731 / 1.92 / 3.77 | 0.772 / 0.99 / 2.94 |
| Qwen3-TTS (AR) | 1.1B | 5,000k 다국어 | 0.704 / 1.60 / 4.41 | 0.708 / 1.54 / 4.16 | 0.766 / 1.15 / 3.46 |
| F5-TTS (NAR) | 0.4B | 100k Emilia | 0.655 / 1.89 / 3.89 | 0.664 / 1.85 / 3.72 | 0.750 / 1.53 / 2.93 |
| ZipVoice (NAR) | 0.1B | 100k Emilia | 0.668 / 1.64 / 3.98 | 0.697 / 1.70 / 3.82 | 0.751 / 1.40 / 3.15 |
| MaskGCT (NAR) | 2.2B | 100k Emilia | 0.691 / 2.26 / 3.91 | 0.713 / 2.88 / 3.55 | 0.773 / 2.40 / 2.63 |
| OmniVoice-Emilia (NAR) | 0.8B | 100k Emilia | 0.697 / 1.57 / 4.23 | 0.717 / 1.72 / 3.88 | 0.765 / 0.89 / 3.05 |
| **OmniVoice (NAR)** | 0.8B | 581k 다국어 | **0.729 / 1.30** / 4.28 | **0.741** / 1.60 / 3.91 | 0.777 / **0.84** / 3.11 |

- OmniVoice는 LibriSpeech-PC에서 SIM-o 0.729·WER 1.30으로 두 지표 모두 최고이고, UTMOS 4.28은 Qwen3-TTS(4.41)보다 낮다. Seed-TTS test-en은 SIM-o 최고(0.741)지만 WER 1.60은 Qwen3-TTS(1.54)에, UTMOS 3.91은 Qwen3-TTS(4.16)와 CosyVoice3(3.96)에 밀린다. Seed-TTS test-zh는 WER 0.84로 최고, SIM-o 0.777은 CosyVoice3(0.778)과 사실상 동률이다. 같은 Emilia 데이터로 학습한 NAR 기준선(F5-TTS·ZipVoice·MaskGCT)보다 모든 지표에서 앞선다.
- **주관 평가(논문 Table 2)**: CMOS 0.44±0.16, SMOS 3.80±0.17로 Qwen3-TTS(0.40±0.16, 3.65±0.18), OmniVoice-Emilia(0.42±0.15, 3.58±0.18), ZipVoice(-0.30±0.16, 3.35±0.19), MaskGCT(-0.38±0.17, 3.20±0.18)보다 높다(Ground-truth CMOS 0.00, SMOS 3.02±0.20).

**다국어 결과(논문 Table 3·4).** MiniMax-Multilingual-24(24개 언어) 평균에서 OmniVoice는 WER 2.850·SIM-o 0.830으로 MiniMax-Speech(3.774·0.766)와 ElevenLabs Multilingual v2(10.950·0.655)를 앞선다. 다만 언어별로는 차이가 있다. 한국어는 OmniVoice WER 2.651·SIM-o 0.828, MiniMax 1.747·0.776, ElevenLabs 1.865·0.700으로, OmniVoice가 화자 유사도는 높지만 WER은 두 상용 시스템보다 높다. 광둥어 WER 17.709는 Whisper 평가 한계로 설명되며 SenseVoice-Small 평가에서는 2.273%로 내려간다. FLEURS-Multilingual-102에서는 평균 SIM-o 0.788·CER 4.00으로 Ground-truth(CER 5.11)와 비슷한 수준이고, CER 5% 이하 언어 82개, 10% 이하 95개다(Ground-truth 75개·92개).

**핵심 설계 소거(논문 Table 5·6·7).**

| 실험 | 구성 | LibriSpeech-PC SIM-o / WER / UTMOS |
| :--- | :--- | :--- |
| 마스킹 전략(Table 5) | SoundStorm식 마스크 | 0.661 / 3.00 / 4.12 |
| | MaskGCT식 마스크 | 0.660 / 2.04 / 4.17 |
| | **전 코드북 랜덤 마스크** | **0.697 / 1.57 / 4.23** |
| | 단일 코드북만 손실 계산 | 0.648 / 2.85 / 4.22 |
| 프롬프트 잡음 제거(Table 7) | w/o prompt denoise | 0.697 / 1.57 / 4.23 |
| | w/ prompt denoise | 0.668 / 1.56 / 4.32 |

LLM 초기화(Table 6)는 학습률을 바꿔 봐도 WER이 일관되게 낮다. LLM 초기화(1e-4)는 Libri·Seed-en·Seed-zh 1.57·1.72·0.89이고, 무작위 초기화는 학습률을 바꿔 봐도 열별 최선이 2.52·2.07·1.01이다.

**추론 속도(논문 Table 8).** H20 GPU·PyTorch·3초 프롬프트로 10초 음성을 만들 때의 RTF다.

| 추론 스텝 | 배치 1 | 배치 2 | 배치 4 | 배치 8 |
| :--- | ---: | ---: | ---: | ---: |
| 16 | 0.0319 | 0.0263 | 0.0235 | 0.0224 |
| 32 | 0.0598 | 0.0486 | 0.0436 | 0.0414 |

16스텝·배치 1의 RTF 0.0319는 같은 조건 ZipVoice(0.0557)보다 빠르고, 배치 8에서는 0.0224까지 내려간다. Hugging Face 카드는 "RTF as low as 0.025(실시간 대비 약 40배)"라고 소개한다. VoiceStudio 앱 기본값은 품질 우선 32스텝(슬라이더 8–64스텝)이다.

### B. VoiceStudio 엔지니어링 규모와 자산

| 항목 | 실측값 |
| :--- | :--- |
| 언어·학습 데이터 | 646개 언어, 총 581k시간(OmniVoice 모델 기준; 다른 엔진은 자체 언어 집합) |
| TTS·효과음·ASR 엔진 | TTS 22행(기본 OmniVoice 포함) + MOSS-SoundEffect v2.0 + ASR 12행 |
| 백엔드 표면 | 라우터 49개(파일 53개), 서비스 모듈 155개(파일 177개), 엔진 어댑터 파일 74개, Alembic 마이그레이션 21개 |
| MCP·플랫폼 | MCP 도구 19개·리소스 6개·프롬프트 3개; OpenAI 호환 전사, ElevenLabs 호환 STT, WebSocket 스트리밍, `/.well-known/voicestudio-speech`, `/v1/audio/capabilities` |
| 테스트·CI | Python 테스트 파일 1,122개(`tests/`) + 70개(`backend/tests/`), UI 테스트 652개; GitHub Actions 워크플로 11종(ci, electron-build, electron-release, docker, security, docs-drift, install-smoke, build-omnivoice-tts, cla, commit-identity, cosyvoice-dependencies) |
| 인터페이스·문서 | UI 언어 50개(v0.6.1), README 번역 19개, 문서 파일 283개 |
| 라이선스 인벤토리 | 설정 모델 저장소 63개, 미해결 자산 계열 7개, `commercial_use: true` 레코드 0개 |
| 릴리스·커뮤니티 | 릴리스 72개(안정 v0.6.1, 프리릴리스 v0.6.2-beta.1), `main` 커밋 약 9,094개, 스타 131,751·포크 14,831, 열린 이슈 71개, 생성 2026-04-09 |

### C. 구조적 비교 — 클라우드 API·단일 엔진 스택과의 차이

| 축 | VoiceStudio | 클라우드 음성 플랫폼(ElevenLabs·MiniMax 등) | 단일 엔진 로컬 TTS 데모 | 엔진 라이브러리(OmniVoice·CosyVoice3·IndexTTS2 등) |
| :--- | :--- | :--- | :--- | :--- |
| 실행 위치 | 내 기기(CPU/GPU), 오프라인 동작 | 원격 API | 내 기기 | 내 기기 |
| 계정·요금 | 무계정 무료(Pro·Cloud 선택) | 계정·구독·종량 과금 | 없음 | 없음 |
| 기능 범위 | 복제·디자인·더빙·전사·화자 분리·받아쓰기·오디오북·배치 | API·SDK 중심 | 보통 합성 하나 | 합성 하나(자체 데모 UI) |
| 엔진 교체 | 22개 TTS·12개 ASR 어댑터, 능력 선언·서브프로세스 격리 | 제공 모델 고정 | 단일 모델 | 단일 모델 |
| 에이전트·프로그램 인터페이스 | MCP 19도구, OpenAI·ElevenLabs 호환, WebSocket, 로컬 API | HTTP API·SDK | CLI 스크립트 | 라이브러리·CLI |
| 다국어(벤치 기준) | 646개 언어(OmniVoice) | MiniMax-24 평균 WER 3.774, ElevenLabs 10.950(논문 Table 3) | 모델 의존 | 모델 의존(IndexTTS2·CosyVoice3·Qwen3-TTS·VoxCPM 등) |
| 라이선스 투명성 | 모델별 라이선스 인벤토리·CI 게이트, 앱 AGPL-3.0 | 서비스 약관 | 모델 카드 의존 | Apache·MIT·비상업 혼재, 고지 산재 |
| 수치 공개 | 무음 간격 폴백, 측정 하네스 존재(`bench_pipeline.py`), 검증 표는 아직 빈 상태 | 통상 비공개 | 거의 없음 | 논문 벤치 위주 |

VoiceStudio의 차별점은 모델 성능 자체보다 **서빙·스튜디오·거버넌스의 통합**에 있다. 기본 엔진은 OmniVoice 논문 수치를 그대로 물려받지만, 다른 엔진(VoxCPM2·IndexTTS 2.5·CosyVoice3·Qwen3-TTS 등)도 논문 기준선으로 비교 가능한 선택지로 나란히 제공한다.

---

## 4. 한계점 및 실패 모드 (Limitations & Failures Modes)

1. **AGPL-3.0과 모델 가중치 비상업의 이중 제약.** 앱 코드는 AGPL-3.0-only로 소스 공개·네트워크 제공 시 소스 제공 의무가 붙고, 폐쇄소스 상용은 별도 Pro 라이선스가 필요하다. 더구나 기본 OmniVoice 가중치는 CC-BY-NC(비상업)이고, 인벤토리의 63개 레코드 중 `commercial_use: true`로 정리된 것은 없다. 상용 작업 전에는 엔진별 모델 관리자의 라이선스를 확인해야 한다. 업스트림 토크나이저(Higgs Audio 2/Boson AI/Meta Llama 3)는 정확한 "Built with…" 고지 문구와 약관 링크를 요구하며, Model credits 문서는 UI 고지만으로 모든 재배포 조항이 충족되지는 않는다고 인정한다.
2. **음성 복제의 동의·오용 위험.** README는 무단 음성 복제·사칭·사기를 금지하고 소유자 허가가 있는 목소리만 복제하라고 명시하지만, 복제 결과물의 진위를 기술적으로 막는 장치는 없다. 앱의 "AI Watermark" 기능과 출처 메타데이터는 보조 수단이지 강제 인증이 아니다.
3. **게이트 화자 분리의 진입 장벽.** pyannote 모델은 Hugging Face 토큰과 두 저장소의 라이선스 동의가 모두 필요하다. 없으면 무음 간격 휴리스틱으로 폴백하는데 비슷한 음높이의 빠른 대화에서 화자가 합쳐진다. Sortformer는 `audio.cpp` 런타임이 따로 있어야 하는데 없으면 "Unavailable"로 남는다.
4. **하드웨어 요구와 폴백 성능 저하.** 기본 OmniVoice는 측정된 VRAM 하한 6 GB(4 GB 카드에서 수 분 지연 사례). CPU 합성은 GPU보다 10–50배 느리고, Windows PyTorch 가속은 NVIDIA CUDA 전용이라 AMD·Intel GPU는 CPU로 떨어지거나 Vulkan을 쓰는 audio.cpp 엔진으로 가야 한다. Windows ROCm은 RDNA2 RX 6000(gfx1030·gfx1031·gfx1032) 선택 카드만 실험 지원하고 RX 6500 XT(gfx1034)는 제외된다. Intel Mac은 UI만 로컬이고 백엔드는 다른 컴퓨터에 연결해야 한다.
5. **자체 성능 표가 비어 있다.** `docs/benchmarks.md`의 RTF·Peak VRAM 표는 "No verified rows yet"로 비어 있고 커뮤니티 기여를 기다린다. `docs/performance.md`의 측정값은 16 GB Apple Silicon M2의 비율 참고치이며, H20 논문 수치·HF 카드의 0.025 RTF와 기기·스텝(논문 16스텝 vs 앱 기본 32스텝)이 달라 그대로 비교할 수 없다.
6. **자동 지표의 한계.** WER·SIM-o·UTMOS는 자동 지표로, 평가용 ASR 모델에 따라 값이 달라진다(광둥어 17.709 vs 2.273). 논문의 파라미터 표기(0.8B, 토크나이저·보코더 포함)와 Hugging Face 모델 카드(0.6B)도 다르므로 수치 인용 시 출처를 구분해야 한다.
7. **언어 커버리지의 범위.** 646개 언어는 OmniVoice 모델의 카탈로그이고, 다른 엔진은 자체 언어 집합이 더 작다. 지원하지 않는 언어가 선택되면 합성은 멈추지만, 다국어 수치(MiniMax-24·FLEURS-102)는 102개 언어까지만 측정됐다. 포르투갈어 브라질·유럽 변형은 같은 모델을 공유해 억양은 참조 목소리를 따른다.
8. **텍스트 계약의 양날.** 모르는 태그를 벗기지 않고 그대로 보내므로 ElevenLabs식 태그(`[excited]` 등)를 넣으면 엔진이 말로 읽는다. 숫자 정규화·청킹이 태그 구간을 건너뛰는 대신, 사용자는 지원 태그 표를 직접 지켜야 한다. 기본 엔진 보이스 디자인의 스타일은 `whisper` 하나뿐이고 감정 태그는 기본 모델 분류에 없다.
9. **MCP·원격 노출의 기본값.** 파일 인자는 `OMNIVOICE_MCP_BASE_PATH`를 설정하지 않으면 거부되고, `resources` 출력 모드는 WAV base64로 에이전트 문맥을 크게 소비한다. 원격 MCP의 API 키 강제는 기본 꺼짐이고, Tailscale Serve 뒤에서는 환경 변수를 따로 켜야 한다. 번역은 MCP에서 제공되지 않는다.
10. **설치 패키지의 서명 편차.** macOS DMG는 Developer ID 서명·노타라이즈, Android APK는 서명 검증되지만 Windows x64/ARM64 설치 프로그램은 미서명(SmartScreen 경고), Linux 패키지는 미서명, iOS IPA는 미서명(직접 서명 사이드로드)이다. Windows ARM64는 x64 Python 백엔드를 에뮬레이션에서 돌리는 실험 상태다.
11. **빠른 변경 속도와 베타.** 8.5개월 만에 커밋 약 9,094개·릴리스 72개로 매우 빠르게 바뀌며, 최신 릴리스 `v0.6.2-beta.1`은 프리릴리스다(안정은 `v0.6.1`). 열린 이슈가 71개이고, 0.6.1 릴리스 노트만 봐도 CosyVoice 보이스 디자인 제거·생성 타임아웃 정지·저VRAM 오프로드 크래시 등이 수정됐다. 운영 배포에는 안정 태그 핀과 회귀 테스트가 필요하다.
12. **의존성 무게.** 저장소 크기 약 240 MB, Python `>=3.11`+uv, Bun 1.4.2+Electron, 엔진별 가상환경과 대형 가중치 다운로드(첫 OmniVoice 사용 시 약 2.3 GB), Docker 이미지·GPU 드라이버 조합이 필요하다. 모든 엔진을 한 환경에 넣지 않고 격리하기 때문에 설치 공간도 엔진 수만큼 늘어난다.
13. **라이선스 레지스트리는 공시일 뿐.** CI가 누락·불일치를 막지만 SDK 내부 사상·외부 서버·사용자 파일은 미해결 계열로 남는다. 문서도 정적 스캔이 모든 것을 해결하지 못한다고 밝힌다.
14. **위험 표면 — 에이전트·자동화.** 워크플로 실행은 직렬·체크포인트 기반이지만, MCP·로컬 API로 외부 에이전트가 음성을 생성·전사할 수 있으므로 기준 경로 밖 파일 접근 제어와 API 키 설정이 운영 필수다. MCP 도구 중 `generate_speech`·`clone_voice`·`design_voice`·`start_dub_prep`는 데이터를 만들며 읽기 전용이 아니다.

---

## 5. 실행 환경 및 연구실 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 설치와 실행 환경

- **macOS(Apple Silicon, 13.3+ MPS)**: `brew tap debpalash/tap && brew trust --cask debpalash/tap/voicestudio && brew install --cask debpalash/tap/voicestudio`(또는 DMG·`curl -fsSL https://voicestudio.sh/install | sh`). Intel Mac은 원격 백엔드 연결만.
- **Windows 10/11 x64(CUDA·ROCm 선택·CPU)**: `irm https://voicestudio.sh/install.ps1 | iex` 또는 릴리스 EXE. ROCm은 선택 RX 6000 카드.
- **Linux x64**: `curl -fsSL https://voicestudio.sh/install | sh`, AppImage, `.deb`, Snap(`sudo snap install voicestudio`, 마이크를 위해 `sudo snap connect voicestudio:audio-record`), AUR `voicestudio-bin`, Nix.
- **Docker(CPU)**: 아래를 실행하면 `http://localhost:3900`에서 웹 UI와 API가 뜨고, 새 `OMNIVOICE_API_KEY`로 인증한다.

```sh
export OMNIVOICE_API_KEY="$(openssl rand -hex 32)"
docker run -d --name omnivoice \
  -p 127.0.0.1:3900:3900 \
  -e OMNIVOICE_API_KEY \
  -e OMNIVOICE_DATA_DIR=/app/omnivoice_data \
  -v omnivoice-data:/app/omnivoice_data \
  ghcr.io/debpalash/voicestudio:stable
```

- **소스에서 실행**: `git clone https://github.com/debpalash/VoiceStudio.git && cd VoiceStudio && bun run dev`(JS 의존성과 지원 로컬 백엔드의 Python 의존성을 설치한 뒤 Electron 기동). Python 환경만 다시 만들려면 `bun run setup:api`. Nix FHS 셸은 `nix develop .#fhs && bun run dev`.

### B. OmniVoice Python API 재현

```python
import soundfile as sf
import torch
from omnivoice import OmniVoice

model = OmniVoice.from_pretrained(
    "k2-fsa/OmniVoice",
    device_map="cuda:0",
    dtype=torch.float16,
)

# 제로샷 보이스 클로닝
audio = model.generate(
    text="This is a test of zero-shot voice cloning.",
    ref_audio="ref.wav",
    ref_text="Transcription of the reference audio.",
)
sf.write("out.wav", audio[0], 24000)

# 보이스 디자인(참조 오디오 없이 속성 묘사)
audio = model.generate(
    text="This is a test for voice design.",
    instruct="female, young adult, high pitch, british accent",
)
sf.write("design.wav", audio[0], 24000)
```

참조 클립은 5–15초 깨끗한 음성이 권장값이고 앱 업로드 상한은 75초다. OmniVoice는 최대 20초까지 쓰며 말이 가장 많은 15초 구간(`best_window`)을 골라 그 구간만 전사한다. VoxCPM2는 앞 30초(`head`)를 쓴다. 스텝 수는 `num_step`(기본 32, 앱 슬라이더 8–64), CFG는 `guidance_scale`(2.0) 등 `OmniVoiceGenerationConfig` 필드로 제어한다.

### C. 평가 하네스와 벤치마크 파이프라인

```bash
pip install "omnivoice[eval]"          # 또는 uv sync --extra eval
cd examples && bash run_eval.sh        # 데이터·모델 다운로드 후 테스트셋별 추론·평가
```

지원 테스트셋은 LibriSpeech-PC(영어, HuBERT WER), Seed-TTS en/zh(Whisper/Paraformer WER), FLEURS-Multilingual-102(Omnilingual-ASR WER, 언어별+거시 평균), MiniMax-Multilingual-24다. 지표는 WER/CER(낮을수록 좋음), ECAPA-TDNN+WavLM 화자 임베딩 코사인 유사도 SIM-o(높을수록 좋음), UTMOS(높을수록 좋음)다. 앱의 실측 표는 `scripts/bench_pipeline.py`가 단계별 프로파일로 만들며 앱을 끄고 실행한다.

```bash
uv run python scripts/bench_pipeline.py tts
```

### D. 로컬 음성 플랫폼·MCP 사용

```bash
# 능력 문서와 엔진 목록(백엔드가 :3900에서 실행 중일 때)
curl http://127.0.0.1:3900/.well-known/voicestudio-speech
curl http://127.0.0.1:3900/v1/audio/capabilities

# 의존성 없는 Python 브리지
python -m backend.speech_client capabilities
python -m backend.speech_client transcribe recording.wav

# stdio MCP 클라이언트(Claude Code·Codex 등)
python -m backend.mcp_shim
```

Streamable HTTP MCP 클라이언트는 `http://localhost:3900/mcp/`에 붙는다. 오디오를 파일로 돌려받으려면 `OMNIVOICE_MCP_OUTPUT_MODE=files`와 `OMNIVOICE_MCP_BASE_PATH=/공유/디렉터리`를 백엔드 환경에 두고, 원격 노출 시 `OMNIVOICE_MCP_REQUIRE_API_KEY=1`, Tailscale Serve 뒤에서는 `OMNIVOICE_MCP_OVER_TAILSCALE=1`을 설정한다.

### E. 테스트·게이트와 주요 환경 변수

```bash
pytest tests/                      # 기본 Python 테스트(임시 데이터 루트로 리다이렉트)
pytest backend/tests/              # 백엔드 격리 세션
bun run test                       # Electron/React Vitest/jsdom
bun run check:electron             # 타입체크·UI 테스트·빌드·패키징 계약
python scripts/check_model_licenses.py   # 모델 라이선스 인벤토리 게이트
```

| 환경 변수 | 기본값 | 의미 |
| :--- | :--- | :--- |
| `OMNIVOICE_DEVICE` | `auto` | 계산 장치 고정(cuda/rocm/xpu/mps/cpu), UI 설정보다 환경 변수가 우선 |
| `OMNIVOICE_TTS_BACKEND` / `OMNIVOICE_ASR_BACKEND` | `omnivoice` / `whisperx` | 엔진 고정 |
| `OMNIVOICE_FLASHINFER` | `0` | CUDA FlashInfer 가속(`1` 또는 CUDA 그래프 `graph`), 추가 VRAM 필요 |
| `OMNIVOICE_IDLE_TIMEOUT_S` | `900` | 유휴 시 TTS 모델 언로드까지(사이드카 `OMNIVOICE_SIDECAR_IDLE_TIMEOUT_S=300`) |
| `OMNIVOICE_GPU_WORKERS` | auto | GPU 동시 생성 수(5 GB당 1, 최대 4; MPS/CPU는 1) |
| `OMNIVOICE_SINGLE_ENGINE_RESIDENT` | `1` | 한 번에 한 TTS 엔진만 상주 |
| `OMNIVOICE_GENERATE_TIMEOUT_S` / `OMNIVOICE_CPU_GENERATE_TIMEOUT_S` | `300` / `600` | 생성 시간 예산(가속·CPU, 길이 비례 증가) |
| `OMNIVOICE_OFFLOAD_AFTER_GENERATION` | off | 생성 뒤 TTS 모델을 시스템 RAM으로 이동(유예 3초) |
| `OMNIVOICE_LLM_CONCURRENCY` | `6` | 더빙 번역 LLM 동시 요청 수 |
| `OMNIVOICE_MCP_OUTPUT_MODE` | `resources` | `resources`(WAV base64) / `files` / `both` |
| `OMNIVOICE_MCP_BASE_PATH` | 없음 | MCP 파일 인자·출력의 보안 경계(없으면 경로 인자 거부) |
| `OMNIVOICE_MCP_REQUIRE_API_KEY` | off | 원격 MCP API 키 강제 |
| `OMNIVOICE_API_KEY` / `OMNIVOICE_PORT` / `OMNIVOICE_DATA_DIR` | 없음 / `3900` / 앱 데이터 | 인증 키·포트·데이터 루트 |

### F. 연구 및 실무 활용 포인트

- **확산 언어 모델 TTS의 최소 정식화.** 텍스트를 8코드북 음향 토큰으로 직접 사상하고, 전 코드북 랜덤 마스킹 손실과 시간 이동 unmasking·CFG·코드북 층 페널티로 디코딩하는 설계는 비자기회귀 TTS를 재현·확장할 때 읽을 수 있는 완결된 레시피다. 특히 "낮은 코드북부터 채우기"(layer penalty)와 위치 선택의 Gumbel 노이즈가 명료성과 다양성에 미치는 영향은 다른 마스크 생성 모델에도 옮길 수 있다.
- **엔진 능력을 데이터로 하고, 충돌은 프로세스 경계로.** 22개 TTS·12개 ASR을 한 앱에 넣는 데 어댑터 디렉터리·능력 선언 JSON/필드·서브프로세스 격리를 쓴 구조는 여러 GPU 백엔드를 한 서비스에서 운영할 때 참고할 만한 패턴이다. 지원하지 않는 언어를 조용히 다른 언어로 말하지 않고 멈추는 것도 품질 계약으로 유용하다.
- **자원·시간 예산의 계층화.** VRAM 하한·유휴 언로드·오프로드 헤드룸·GPU 워커 수·길이 비례 시간 예산을 하드웨어 등급별로 나눈 설계는 소비자 GPU에서 장문 합성·동시 요청을 안정적으로 처리하는 운영 노하우를 코드와 문서로 보여준다.
- **에이전트 음성 인터페이스 설계.** MCP 19도구의 애노테이션·비파괴성, 파일 인자 기준 경로 경계(심볼릭 링크 해석·no-follow 열기), 출력 모드(`resources`/`files`/`both`)로 문맥 비용을 줄이는 선택, 온라인 기능을 MCP에서 빼는 결정은 에이전트에 음성 I/O를 붙이는 안전 계약으로 재사용할 수 있다.
- **라이선스 인벤토리를 CI로 강제.** 모델 카탈로그와 라이선스 레지스트리를 한 소스로 묶고, 누락·중복·상업 플래그 불일치를 CI에서 실패시키며, "고지는 허가가 아니다"를 문서와 UI에 일관되게 유지하는 방식은 다중 오픈소스 모델을 조합하는 제품의 거버넌스 기준이 된다.
- **진입점.** ① 앱으로 바로 쓰려면 macOS `brew install --cask debpalash/tap/voicestudio` 또는 Docker 한 줄, ② 모델만 쓰려면 `pip install omnivoice` 뒤 `OmniVoice.from_pretrained("k2-fsa/OmniVoice")`, ③ 에이전트에 붙이려면 `http://localhost:3900/mcp/`와 `OMNIVOICE_MCP_BASE_PATH` 설정, ④ 성능을 측정하려면 앱을 끄고 `uv run python scripts/bench_pipeline.py tts`로 warm RTF·Peak VRAM을 재고 `docs/benchmarks.md` 표에 기여한다. 상용 작업 전에는 엔진별 가중치 라이선스와 화자 동의를 먼저 확인해야 한다.
