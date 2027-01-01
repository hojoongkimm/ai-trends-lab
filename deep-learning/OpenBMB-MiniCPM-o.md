# 🎧 MiniCPM-o (OpenBMB/MiniCPM-o): 실시간 풀듀플렉스 옴니모달 에이전트 모델 — 35B-A3B MoE·TDM 도구 호출(OmniAgent-Flow)·DuFlex·LES 2.0 온디바이스 추론

- **Repository**: [OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) · 모델 가이드 [`docs/minicpm_o5dot5_en.md`](https://github.com/OpenBMB/MiniCPM-o/blob/main/docs/minicpm_o5dot5_en.md) · DuFlex [`docs/DuFlex_en.md`](https://github.com/OpenBMB/MiniCPM-o/blob/main/docs/DuFlex_en.md) · OmniLiveAct [`docs/OmniLiveAct.md`](https://github.com/OpenBMB/MiniCPM-o/blob/main/docs/OmniLiveAct.md) · Transformers 가이드 [`docs/minicpm_o5dot5/transformers.md`](https://github.com/OpenBMB/MiniCPM-o/blob/main/docs/minicpm_o5dot5/transformers.md) · vLLM 가이드 [`docs/minicpm_o5dot5/vllm.md`](https://github.com/OpenBMB/MiniCPM-o/blob/main/docs/minicpm_o5dot5/vllm.md) · llama.cpp-omni SKILL [`docs/minicpm_o5dot5/SKILL_en.md`](https://github.com/OpenBMB/MiniCPM-o/blob/main/docs/minicpm_o5dot5/SKILL_en.md) · 가중치 [openbmb/MiniCPM-o-5_5](https://huggingface.co/openbmb/MiniCPM-o-5_5) · 동반 저장소 [CPM-o-Desktop](https://github.com/OpenBMB/CPM-o-Desktop) · [llama.cpp-omni](https://github.com/openbmb/llama.cpp-omni)
- **Stars**: ⭐ 28,140 (forks 2,215, watchers 169, open issues 87, created 2024-01-29 05:30 UTC, last push 2026-12-31 01:27 UTC, 기본 브랜치 `main`, 저장소 크기 835,457 KB, topics `minicpm`·`minicpm-o`·`minicpm-v`·`multi-modal`), 누적 커밋 **756개**, 기여자 상위 `yiranyyu` 275·`iceflame89` 70·`tc-mb` 60·`YuzaChongyi` 47·`bokesyo` 43·`LDLINGLINGLING` 42, GitHub Release **1개**(태그 `20250527`, "MiniCPM-V & MiniCPM-o", 2025-05-27, 자산 0개), GitHub 언어 Python 1.18 MB·Vue 201 KB·JavaScript 24 KB·Shell 6.8 KB·Less·CSS·Dockerfile·HTML, **Apache-2.0**, 2027-01-01 16:17~16:45 KST `gh api`·트리 API(트리 SHA `7b03afe`, 블롭 458개·606 MB)·Hugging Face API 실측
- **Category**: `Deep Learning` / Full-Duplex Omni-Modal Foundation Model · Omni-Modal Agent · Sparse MoE · On-Device Inference · Streaming Tool Calling
- **Project**: 칭화대 THUNLP와 ModelBest가 함께 만드는 MiniCPM-V/o 계열의 최신 옴니모달 모델 **MiniCPM-o 5.5**(2026-12-29 오픈소스, API는 2026-12-23 공개). 2024-01-29 생성된 저장소는 이제 모델 코드 저장소라기보다 **문서·평가·배포 허브**로, 정적 이미지·비디오·문서 이해에 특화된 자매 모델 MiniCPM-V 4.7(35B-A3B MoE와 1B)과 한 저장소에서 관리된다. 5.5는 **35B-A3B MoE** 위에서 실시간 영상·음성을 계속 처리하면서 말하고, 추론하고, 도구를 호출하는 "네이티브 풀듀플렉스 옴니모달 에이전트 모델"을 표방한다.
- **License / Runtime**: 코드와 모델 가중치 모두 **Apache-2.0**([`LICENSE`](https://github.com/OpenBMB/MiniCPM-o/blob/main/LICENSE), `docs/minicpm_o5dot5_en.md`, `docs/project_en.md` 명시). 단 OmniLiveAct 평가 하네스(`eval_mm/OmniLiveAct/`)는 Apache-2.0이고 공개 데이터셋 `openbmb/OmniLiveAct`는 **CC BY-NC 4.0**(비상업 학술 전용)이며 원본 영상 클립은 Omni-StreamingEval·OmniPro·OmniInteract·Live Slides·EgoExo4D의 업스트림 라이선스를 따른다. 추론: **Transformers >= 5.27.0**(Python 3.12 검증, `minicpmo-utils[all] >= 2.0.5`, 선택 커널 `causal-conv1d`·`flash-linear-attention`), **vLLM / vLLM-Omni**(Linux, Python 3.12, CUDA; 일반 채팅 1×H100 80 GB, 실시간 듀플렉스 2×H100 80 GB), **SGLang-Omni**, **llama.cpp-omni**(MIT, Apple Silicon; Q4_K_M 약 20 GB, 32 GB RAM 권장), 데스크톱 하네스 **CPM-o Desktop**(Apache-2.0, TypeScript).
- **Key Themes**: 초 단위 **1초 유닛**(16 kHz 모노 PCM + 유닛당 정확히 1프레임, 사실상 1 FPS)을 원자적 상호작용 스텝으로 삼는 풀듀플렉스 루프, **OmniAgent-Flow** 시간분할 다중화(TDM)로 영상·음성·발화·추론·도구 호출을 한 타임라인에 인터리브, 유닛마다 `streaming_prefill → streaming_spoken_generate → streaming_non_spoken_generate(0회 이상) → finalize_unit`을 도는 **FC duplex 슬롯 프로토콜**(`listening`/`speak` 결정, 제약 디코딩, `tool_responses` 되먹임), **DuFlex**(컨텍스트 조직·역할/규칙·도구 확장으로 풀듀플렉스 상호작용 자체를 경량 하네스로 커스터마이즈), 전경(5.5 실시간 프런트엔드)과 배경(작업 모델·Codex/Claude Code 같은 외부 에이전트)을 비동기 메시지 버스로 분리한 **CPM-o Desktop/AgentBus**(CUA는 자체 미지원, `LivePilot`으로 macOS 컴퓨터 사용 위임), **Lookahead Expert Scheduling 2.0**(LES 2.0: prefill·decode 모두에서 전문가 가중치 프리페치·스케줄, M4 iPad에서 메모리 42.4 → 7.58 GiB·P95 결정 지연 2.28 s → 0.88 s 주장), **Token2wav** 5-step DiT 플로 매칭 + causal HiFT 보코더(24 kHz 출력), 100문항 **OmniLiveAct** 벤치마크(Task Pass@1·Action Pass@1, ±2초 트리거 타이밍·도구명 정확·인자 의미 4/5), Omni-StreamingEval **76.6**·FDB v1.5 **86.4**·FDB v3 **60.0**·OmniLiveAct **35.0**

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

음성 비서는 오랫동안 "듣기 → 글로 옮기기 → 생각하기 → 말하기"를 차례로 밟는 반이중(half-duplex) 캐스케이드였다. 사용자가 말을 멈추면 VAD가 끝을 선언하고, STT가 전사하고, LLM이 답을 쓰고, TTS가 합성해야 비로소 소리가 난다. 사람은 말하면서 상대 표정을 읽고, 말을 끊고, 도구를 쓰면서도 계속 듣는다. MiniCPM-o 5.5가 겨냥하는 병목은 모델을 "대화 모델"에서 "실시간 행동 모델"로 옮기는 과정에서 드러나는 여섯 가지다.

1. **반이중 캐스케이드는 듣는 동안 말하지 못한다.** 턴이 끝나야 응답이 시작되므로 끼어들기(barge-in)와 동시 청취가 구조적으로 불가능하고, 단계별 지연이 더해진다. MiniCPM-o 5.5는 **네이티브 풀듀플렉스**로, 응답을 생성하는 동안에도 입력 스트림을 계속 처리한다. 스트림은 **1초 유닛**(16 kHz 모노 PCM + 유닛당 1프레임의 영상)이고, 모델은 매 유닛마다 "계속 들을지(listen), 말할지(speak)"를 결정한다.
2. **도구 호출은 스트림을 멈춘다.** 캐스케이드에서 도구가 돌면 그 사이 화면·소리는 처리되지 않고, 사용자의 끼어들기도 늦게 반영된다. 5.5의 **OmniAgent-Flow**는 **시간분할 다중화** (TDM)로 영상·음성·발화·추론·도구 호출 토큰을 한 타임라인에 인터리브한다. 도구가 실행되는 동안에도 계속 보고 대화하며, 사용자의 끼어들기나 의도 변경에 즉시 적응한다. 유닛 루프의 `streaming_non_spoken_generate`가 도구 호출·비발화 출력을 맡고, 다음 유닛의 `streaming_prefill`이 도구 결과(`tool_responses`)를 받아 이어 간다.
3. **실시간 대화와 장기 작업을 한 모델에 모두 지우면 둘 다 느려진다.** 1초마다 결정을 내려야 하는 전경(front-end)과 몇 분 걸리는 컴퓨터 사용(CUA)·장기 과제는 요구 지연이 다르다. 5.5는 실시간 풀듀플렉스 프런트엔드로만 남고, CUA와 장기 과제는 **CPM-o Desktop**의 비동기 메시지 버스와 **AgentBus**를 통해 배경 모델·외부 에이전트(Codex, Claude Code 등)에 위임한다. 대화 중에도 위임·수정·취소가 가능하다.
4. **한 가지 상호작용 설계가 모든 앱에 맞지 않는다.** 음악 연습 파트너는 박자를 놓친 마디를 바로 짚어야 하지만, 회화 튜터는 흐름을 끊지 않고 끝에 피드백을 모아야 한다. **DuFlex**는 무엇을 보고(멀티모달 컨텍스트), 언제 듣고 말하고 침묵하며 행동하고(역할·규칙), 무엇을 어떤 형태로 내놓는지(도구·음성 또는 구조화된 UI)를 경량 하네스 설정으로 바꾸는 패러다임이다.
5. **35B-A3B MoE를 태블릿에서 실시간으로 돌리는 비용.** 35B 총 파라미터의 MoE는 토큰당 3B만 활성화하지만, 전문가 가중치가 메모리를 넘으면 SSD에서 읽어야 하고 로딩과 계산이 겹치지 않으면 느려진다. 5.5는 prefill과 decode 모두에 **LES 2.0**을 적용하고 양자화·온디바이스 메모리 최적화를 더해 M4 iPad 실시간 로컬 추론을 주장한다(메모리 42.4 → 7.58 GiB, P95 결정 지연 2.28 s → 0.88 s).
6. **실시간 행동을 잴 벤치마크가 없다.** 기존 비디오 이해 벤치마크는 재생 후 오프라인 질의응답이고, 도구 사용 벤치마크는 정적 텍스트·단일 이미지이며, 풀듀플렉스 벤치마크는 음성 대화 중심이다. 저장소는 **OmniLiveAct**(스트리밍 시청각 이벤트로 촉발되는 실시간 도구 호출 100과제, 후보 도구 135개)를 공개해 "언제 행동할지·어떤 도구를 부를지·무슨 인자를 줄지"를 측정한다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 모델 코드가 아니라 문서·평가·배포 허브

저장소 트리는 블롭 458개·606 MB이며 그중 **`assets/`가 176파일 598.2 MB**다. 실제 내용은 문서·평가·배포 안내가 중심이고, 5.5의 모델 구현은 Hugging Face의 원격 코드(`trust_remote_code=True`)와 추론 엔진 저장소에 있다.

| 영역 | 파일(블롭) | 크기 | 내용 |
| :--- | ---: | ---: | :--- |
| `assets/` | 176 | 598.2 MB | README·문서 이미지, 5.5/4.7 벤치마크 표 PNG, 기술 보고서 PDF(4.5, 1.87 MB) |
| `docs/` | 51 | 2.6 MB | 모델 가이드(o5.5·o4.5·V 4.7·V 4.6·V 4.5·V 4.0·o2.6·V 2.6·V 2.0), DuFlex, OmniLiveAct, Transformers/vLLM/SKILL 배포 가이드, changelog, `minicpm_o5dot5/` 하위 4편 |
| `eval_mm/` | 106 | 1.0 MB | VLMEvalKit 기반 평가 스크립트, `OmniLiveAct` 하네스(7개 하위 디렉터리) |
| `web_demos/` | 93 | 4.2 MB | 웹 데모(Vue 20파일·JS 18파일 포함) |
| `omnilmm/` | 9 | 0.1 MB | 초기 OmniLMM-12B 시절 모델 코드(`OmniLMMForCausalLM`, `resampler.py`, `conversation.py`) — 레거시 |
| `finetune/` | 10 | 0.1 MB | DeepSpeed 설정·LoRA/SFT 스크립트(`ds_config_zero2/3.json`) |
| 루트 | 7 | 0.1 MB | `README.md`(19,965 B)·`README_zh.md`(19,660 B)·`LICENSE`(11,332 B)·`chat.py`(11,264 B)·`requirements.txt`(701 B)·`requirements_o2.6.txt` |
| `.github/` | 6 | 0.04 MB | 이슈 템플릿(bug·feature·llamacpp·ollama·vllm) |

- **언어 구성(GitHub 바이트)**: Python 1.18 MB, Vue 201 KB, JavaScript 24 KB, Shell 6.8 KB, Less 3.6 KB, CSS 1.8 KB, Dockerfile 770 B, HTML 470 B. Python 파일 118개(1.18 MB), Markdown 59개, PNG 101개, GIF 38개.
- **단일 릴리스·단일 태그**: GitHub Release는 2025-05-27의 `20250527`("MiniCPM-V & MiniCPM-o") 하나뿐이다. **5.5의 공개(2026-12-29)와 API(2026-12-23)는 GitHub Release가 아니라 블로그·가중치·배포 문서로 이뤄졌다.** 같은 날 README·중문 README·DuFlex 설명·CUA 고지가 잇따라 다듬어졌다(최근 커밋 `Update README.md`, `docs: clarify computer use (CUA) setup with CPM-o Desktop`, `docs: balance highlight bolding`, `Add AMD and Calculet to the MiniCPM-o 5.5 Day 0 hardware support list`).

### B. 모델 구조와 1초 유닛 루프 — 35B-A3B MoE, GDN 레이어, 24 kHz Token2wav

5.5 본체의 설정 파일은 저장소에 없고 가중치 저장소에 있다. 저장소 문서에서 확인되는 구조 사실은 다음과 같다.

- **백본**: 35B 총 파라미터·토큰당 3B 활성화의 MoE. Transformers 가이드는 텐서 병렬 예제에서 임베딩·**40개 Transformer 레이어**·`lm_head`를 LLM 백본으로 지칭하고, LLM의 **Gated DeltaNet(GDN) 레이어**에는 선택적 CUDA 커널 `causal_conv1d`(conv 경로)와 `flash-linear-attention`/`fla`(gated delta rule)을 붙일 수 있다고 적는다(없으면 PyTorch 참조 구현으로 폴백).
- **모달 타워**: 비전 `vpm`, 오디오 `apm`, TTS 타워(`init_tts`), 텐서 병렬에서 LLM 백본만 분할되고 `vpm`/`apm`/TTS는 복제된다. `init_vision=False` 또는 `init_audio=False`로 비전 전용·오디오 전용·텍스트 전용 로딩이 가능하다.
- **입출력 계약**: 입력은 16 kHz 모노 PCM(1초 유닛)과 유닛당 정확히 1프레임의 영상(`input_mode="omni"`, `stack_frames=1`). 출력 음성은 24 kHz. GGUF 배포는 `MiniCPM-o-5_5-Q4_K_M.gguf`(약 20 GB) + `audio/…-audio-F16.gguf` + `vision/…-vision-F16.gguf` + `tts/…-tts-F16.gguf` + `tts/…-projector-F16.gguf` + `token2wav-gguf/`(encoder·flow_matching·flow_extra·causal_hift·prompt_cache) 레이아웃이다.
- **보코더 Token2wav**: **5-step DiT**(플로 매칭) + causal HiFT. `prompt_cache.gguf`는 5-step 캐시와 짝이어야 하며 10-step 캐시로는 초기화가 `incompatible prompt cache for 5 DiT steps`로 실패한다. `omni_init` 호출의 `use_tts=true`로 켜고, vLLM-Omni 음성 프로파일은 `minicpmo-utils==2.0.2`의 `token2wav_causal_vocoder` 자산을 요구한다.

**1초 유닛 루프.** 유닛 $t$의 관측을 음성 $a_t$와 프레임 $f_t$, 이전 유닛의 도구 응답을 $r_{t-1}$라 하면 FC 듀플렉스의 한 스텝은 다음 네 단계로 정식화된다.

$$
h_t = \mathrm{Prefill}(h_{t-1}, a_t, f_t, r_{t-1})
$$

$$
(s_t, d_t) = \mathrm{SpokenGen}(h_t), \qquad d_t \in \lbrace \mathrm{listen}, \mathrm{speak} \rbrace
$$

$$
S_t = \mathrm{NonSpokenGen}(h_t) \cup \mathrm{Finalize}(h_t)
$$

$$
r_t = \lbrace \mathrm{Execute}(c) : c \in S_t \cap \mathrm{ToolCall} \rbrace
$$

`streaming_spoken_generate`는 듣기/말하기 결정과 발화 텍스트(그리고 `generate_audio=True`이면 음성)를 내고, `streaming_non_spoken_generate`는 0회 이상 호출되어 도구 호출·비발화 출력을 닫는다(`max_tokens` 25 또는 45, `close_reason="budget_reached"`로 예산 소진 종결). `finalize_unit`은 유닛 경계에서 span을 확정한다. Transformers 가이드의 듀플렉스 예제는 `ls_decision_mode="binary"`, `speak_threshold=0.3`, `max_new_speak_tokens_per_chunk=20`, `decode_mode="sampling"`, `tts_pad_protocol="revised"`를 쓰고, FC 예제는 `decoding_policy="constrained_decoding"`(또는 `"raise_protocol_error"`), `decode_mode="greedy"`를 쓴다 — 말하기 결정 확률이 문턱보다 낮으면 듣기 모드로 남는 구조다.

### C. 풀듀플렉스 도구 호출 프로토콜 — OmniAgent-Flow와 FC duplex

- **슬롯 프로토콜**: `model.as_fc_duplex(generate_audio=..., decode_mode=...)`로 진입하고 `fc.prepare(prefix=..., tools=..., generate_audio=..., input_mode="omni"|"audio")`로 시스템 프롬프트·도구 스키마·참조 음성·언어를 설정한다. 도구는 OpenAI 함수 스키마(`type: function`, `name`, `description`, `parameters`)다. 유닛마다 `fc.streaming_prefill(audio_waveform=pcm, frame_list=[frame], sample_rate=16000, tool_responses=pending)`으로 도구 결과를 되먹인다. 결과는 `{"call_id": "call_N", "content": {"weather": "..."}}` 형태다.
- **제약 디코딩**: `decoding_policy="constrained_decoding"`은 프로토콜 문법을 어기는 토큰을 금지하고, `"raise_protocol_error"`는 위반 시 즉시 오류를 낸다. `tts_pad_protocol`은 `"legacy"`와 `"revised"`(기본) 두 세대가 있다.
- **결정적 오라클 예제**: `assets/example_case/`는 OmniLiveAct 스트리밍 사례 하나(음성 지시 1개, 시각 트리거 2개, `count` 도구와 방해 도구 2개, 16 kHz 오디오, 1 FPS 프레임 30장, `data/case.json`, `example_usage.py`)를 싣고, `LocalToolWorld`라는 결정적 도구 샌드박스로 모델 없이도 루프를 돌려 볼 수 있다. `LocalToolWorld.execute`는 `{"ok", "status", "tool", "result_id", "text", "matched_action_id"}`를 돌려주며, `text`가 모델이 `input_event_slot`으로 돌려받기를 기대하는 정확한 도구 결과다.
- **세션 전환**: `model.as_duplex()`/`model.as_fc_duplex()` → 후속 요청은 `as_simplex(reset_session=True)`로 되돌린다. 반이중은 `model.chat()` 또는 `streaming_prefill()`+`streaming_generate()`다.

### D. DuFlex — 상호작용 자체를 하네스 설정으로

DuFlex는 모델 내부 구조를 바꾸지 않고 개발자가 세 축을 설정해 풀듀플렉스 에이전트의 행동을 조정하는 패러다임이다.

| 축 | 개발자가 정하는 것 | 문서의 예 |
| :--- | :--- | :--- |
| **Context Organization** | 어떤 오디오·비디오 소스를 쓸지, 사용자 이력·선호·기기 데이터·앱 이벤트를 언제 컨텍스트에 넣을지(연속 제공 대 특정 순간 제공) | 피트니스 코치는 근력 운동 땐 카메라로 자세를 보고, 야외 달리기 땐 심박·페이스·경로를 실시간 추적 |
| **Role & Rule Definition** | 시스템 프롬프트로 역할·목표·행동 규칙, 끼어들 때/기다릴 때/사용자가 말을 바꿀 때의 대응 | 발음 교정은 실수 즉시 끊고, 유창성 연습은 끼어들기를 최소화하고 끝에 피드백 |
| **Extending Tools & Actions** | 도구의 정의·파라미터·동작, 작업 중 의도 변경 시 적응과 결과 보고 방식, 음성 대 구조화 UI 출력 | "정보 찾기" 도구가 평소엔 웹 검색 한 번, 전문 연구에선 여러 에이전트 병렬 검색·교차 검증 |

저장소의 `docs/DuFlex_en.md`는 개념 문서다. 실제 실행은 모델의 `as_fc_duplex`/`as_duplex` 인터페이스(컨텍스트·프롬프트·도구·`task`·`language` 인자)와 예고된 **DuFlex Gallery** 개발 프레임워크·동반 Skill로 이뤄진다 — 즉 DuFlex는 "새 알고리즘"이 아니라 **모델의 커스터마이즈 가능성** (역할·규칙·도구·출력 형식)을 개발자에게 넘기는 설계 원칙이다.

### E. 추론 스택 — Transformers, vLLM, vLLM-Omni, SGLang-Omni, llama.cpp-omni

| 경로 | 용도 | 하드웨어·환경 | 핵심 인터페이스 |
| :--- | :--- | :--- | :--- |
| **Transformers** | 오프라인·연구·FC 루프 직접 제어 | NVIDIA GPU, `transformers>=5.27.0`, Python 3.12, FFmpeg(영상 프레임 추출) | `AutoModel.from_pretrained(..., trust_remote_code=True, dtype=bfloat16, init_vision/init_audio/init_tts)`, `model.enable_accel(...)` |
| **vLLM** | 이미지·오디오·비디오 HTTP 채팅 | 1×H100 80 GB, Linux | `POST /v1/chat/completions`, `--mm-processor-kwargs '{"downsample_mode":"4x"}'`, `--max-model-len 4096` |
| **vLLM-Omni** | 실시간 풀듀플렉스·도구 호출·음성 barge-in | 2×H100 80 GB, `pip install vllm-omni` | `WS /v1/realtime?duplex=1`, `DuplexClient`, `create_duplex_session_config(modalities=("text",), extra_body={"realtime_tools": [...]})` |
| **SGLang-Omni** | 대체 고성능 서빙 | 외부 쿡북(`docs/minicpm_o5dot5/sglang.md`는 99 B 스텁) | 별도 저장소 쿡북 |
| **llama.cpp-omni** | Apple Silicon 로컬 추론·프런트엔드 | Apple Silicon Mac(테스트 M5 32 GB), Q4_K_M 약 20 GB | `llama-omni-server`(19095) + `gateway.py`/`worker.py` + `MiniCPM-o-Demo` 프런트엔드(9529) |

- **Transformers 가속(`model.enable_accel`)** 은 `minicpmo-utils>=2.0.3`에서 제공된다. CUDA Graph 캡처(`LLMGraphRunner`, `TTSGraphRunner`), LLM `StaticCache`(`max_cache_len` 기본 32768, TTS 8192), MoE 디코드 구현 `moe_decode="batched_mm"`(1-토큰), prefill용 `moe_prefill="padded_bmm"`(`eager`/`grouped_mm`/`batched_mm`/`padded_bmm`), 청크 prefill 512토큰, `tts_fast=True`(고정 길이 TTS 스텝의 GPU→CPU 동기 제거), 버킷 CUDA Graph `vocoder_graph=False`(DiT). `as_duplex()`/`as_fc_duplex()`의 `StreamDecoder`에 적용되고 `chat()`·반이중 스트리밍에는 적용되지 않는다.
- **병렬화**: `DistributedConfig(tp_size=2)`는 임베딩·40개 레이어·`lm_head`를 분할하고 vpm/apm/TTS는 각 랭크에 복제한다. `DistributedConfig(ep_size=N, tp_plan={})`은 MoE 전문가를 분할하며 `tp_plan={}`가 필수다. EP의 전체-대-전체 디스패치에서는 그래프 캡처가 실패해 eager로 폴백하므로 반환된 `llm_graph_captured` 플래그를 확인하라고 적는다. 세션 길이가 `max_cache_len`을 넘으면 `RuntimeError`이고 `prepare()`/`reset()`이 캐시를 비운다.
- **vLLM-Omni 실시간 클라이언트 계약**: `DuplexClient("ws://127.0.0.1:8099/v1/realtime?duplex=1", model=..., config=create_duplex_session_config(...))`에 16 kHz 모노 PCM16을 `client.append_audio(chunk, is_speech=..., video_frames=[base64 jpeg])`로 1초(=32,000바이트)씩 밀어 넣는다. 서버 이벤트는 `response.text.delta`/`response.output_text.delta`, `response.output_item.done`(항목 `type=function_call`이면 `name`·`arguments`·`call_id`), `response.done`, `input_audio_buffer.processed`(유닛별 `decision`이 `listen`/`speak`/`aborted`/`cancelled`/`timed_out`)다. 도구 결과는 `client.send_function_call_output(call_id, result)`로 같은 `call_id`에 돌려준다. `extra={"clock": "input", "silence_continuation": False}`가 예제 설정이고, 음성 프로파일 클라이언트는 `barge_in_client.py --preset minicpmo_4_5`(클라이언트 프리셋은 4.5, 서버는 5.5)를 쓰며 24 kHz `response_*.wav`를 남긴다.
- **llama.cpp-omni 3계층 배포**: 브라우저 → `MiniCPM-o-Demo` 프런트엔드(o5.5 브랜치, 9529) → 게이트웨이/워커(`gateway.py` 8066/8067, `worker.py` 22465) → `llama-omni-server`(19095). 엔진은 `-m MiniCPM-o-5_5-Q4_K_M.gguf --moe-slot-bank 256 --moe-decode-window 48 -ngl 99 -c 16384 -b 2048 -ub 512 -t 4 --seed 123`으로 띄우고, **`POST /v1/stream/omni_init`을 한 번 호출해야** 추론 컨텍스트가 생긴다(모델 로딩 1~2분). 워커는 `model_id="MiniCPM-o-5.5"`로 등록해야 프런트엔드가 받으며(`capabilities`에 `omni_fc` 유무로 도구 장면 노출이 갈림) 단일 세션만 서빙한다.

### F. 온디바이스 가속 — LES 2.0과 측정된 튜닝 상수

- **Lookahead Expert Scheduling** (LES)의 원리는 전문가 프리페치와 계산 스케줄링의 겹침이다. 레이어 간 라우팅 예측으로 다음 레이어가 쓸 전문가를 미리 읽고, 실제 라우터가 고른 전문가 중 이미 올라온 것을 먼저 계산하며 나머지를 병렬 로딩한다. 예측은 프리페치·스케줄에만 쓰이고 계산은 모델 자신의 토큰별 라우팅을 그대로 따르므로 추가 학습이 필요 없다. 가중치 접근은 정밀한 레이어별 혼합 정밀도 양자화와 전문가 가중치 연속 재배치로 최적화한다.
- **5.5의 주장**: LES 2.0을 **prefill과 decode 모두**에 적용하고 온디바이스 메모리·양자화 최적화를 더해 **M4 iPad에서 실시간 로컬 추론**, 메모리 사용 **82% 절감(42.4 → 7.58 GiB)**, P95 결정 지연 **2.28 s → 0.88 s**. 측정 스크립트와 5.5용 수치는 저장소에 없다.
- **참고 수치(자매 모델 MiniCPM-V 4.7, `llama.cpp-omni/docs/les` 측정)**: iPhone 18 Pro Max(12 GB)에서 SSD 전문가 로딩 기준 3.38 token/s → LES 6.57 → 스케줄·로드 최적화 11.34 → 레이어별 혼합 정밀도 17.16 → LES + DSpark 투기 샘플링 **20.51 token/s**(기준 대비 6.07배). iPad Pro 11형 M4(16 GB)는 2.97 → 9.81 → 14.92 → **17.39 token/s**(5.86배). 5.5의 수치는 이 기법군을 5.5에 확장 적용한 별도 주장이다.
- **llama.cpp-omni 측정 튜닝 상수(5.5 SKILL 문서)**: `OMNI_TTS_RETRY_FIRST=1`로 첫 음성 지연 2.1 s → 0.9 s("끄지 말 것"), `LLAMA_MOE_KEEP_DECODE=1`로 디코드 전문가 교차 프레임 캐시 적중률 77% → 93%, `LLAMA_MOE_LOOKAHEAD_PREFETCH=1`·깊이 8, `LLAMA_MOE_IO_THREADS=8`, `OMNI_O5_WINDOW_MODE=capacity`와 `OMNI_O5_CONTEXT_MAX_TOKENS`/`OMNI_O5_CONTEXT_LOW_TOKENS`(둘 다 0이면 유닛 수 트리거)로 슬라이딩 `kv_surgery`, `OMNI_O5_EAGER_PCM=1`, `OMNI_O5_AUDIO_GRACE_MS=120`, `OMNI_O5_REQUIRE_PROMPT_CACHE=1`.
- **실시간 예산의 실측 경계**: M5 32 GB Mac에서 **FC 세션은 스트림 1초당 약 1.25초의 계산**이 들어 실시간 예산을 25% 초과해 발화가 끊기고, 순수 듀플렉스 경로는 **초당 0.8초**로 매끄럽다. 그래서 이 Mac 안내는 `--disable-fc` 프런트엔드를 강제한다. 같은 32 GB 기기에서 엔진은 한 인스턴스만 돌리고, CoreML/ANE 패키지는 측정상 더 느리고 ANE 컴파일이 실패해 비전은 GGUF+Metal을 쓴다.

### G. 전경/배경 병렬 실행 — CPM-o Desktop과 AgentBus

`OpenBMB/CPM-o-Desktop`(Apache-2.0, TypeScript, 2026-12-14 생성, ⭐341)은 5.5를 위한 오픈소스 에이전트 하네스다. 저장소 README가 밝히는 구조는 단순하다.

- **전경**: MiniCPM-o 5.5가 오디오·비디오·텍스트·이벤트를 계속 처리하며 말하면서 듣고, 끼어들기와 후속 질문에 대응하고, 가벼운 도구를 직접 호출한다.
- **배경**: 별도 언어 모델이 복잡한 작업을 단계로 쪼개고 도구를 조율하며 로컬 서브에이전트에 위임한다. Codex·Claude Code 같은 CLI 에이전트를 ACP로 연결하고, 등록된 워크스페이스나 Git 워크트리에서 격리 실행한다.
- **메시지 버스**: 전경은 `delegate_task`로 요청을 보내고 곧바로 듣기로 돌아간다. 후속 지시·취소는 활성 작업으로 가고, 진행 상황·질문·짧은 음성 요약이 같은 버스로 돌아온다.
- **컴퓨터 사용(CUA)**: 2026-12-30 공개된 **LivePilot**이 macOS에서 Skydive류의 풀듀플렉스 CUA를 제공한다("Open Downloads" 뒤 "Show the two newest PDFs side by side"처럼 말로 작업을 바꾸거나 멈춘다). 모델 자체의 종단 CUA는 아직 미지원이고, 저장소는 **CPM-o Desktop과 배경 모델·에이전트를 짝지으라**고 명시한다.
- **기억·도구·권한**: 대화 안에 압축된 L1 기억 프로파일과 L2 요약 계층을 두고 SQLite 키워드·벡터 검색으로 과거 노트·산출물을 찾는다. Cordis 플러그인·MCP 서버·`tools/dynamic/` 런타임 도구를 붙이고, 도구는 1회/세션 승인 또는 거부하며, 위임부터 음성 응답까지 버스 이벤트·도구 로그·타이밍으로 추적한다.

### H. 평가 체계 — OmniLiveAct, FDB, Omni-StreamingEval, OmniPro, OmniInteract

**OmniLiveAct**는 실시간 스트리밍 시청각 이벤트가 촉발하는 도구 호출 과제 100개(후보 도구 135개)다. 영상은 Omni-StreamingEval·OmniPro·OmniInteract·Live Slides·EgoExo4D에서 가져오며, 각 과제에 사용자 지시·대상 이벤트·기대 트리거 시각·대상 도구·인자가 주석된다.

| 트리거 양상 | 과제 수 | | 과제 유형 | 과제 수 |
| :--- | ---: | :--- | :--- | ---: |
| Visual | 52 | | Single Call | 33 |
| Audio | 26 | | Multiple Calls | 40 |
| Audio-Visual | 22 | | Multiple Condition | 17 |
| | | | Multi-Turn Intent Revision | 10 |

모든 모델은 **1 FPS 영상 + 16 kHz 오디오**를 실시간으로 받고 3회 독립 실행의 산술 평균을 낸다. 주 지표 **Task Pass@1**은 과제의 모든 기대 행동이 한 번의 실행에서 성공해야 그 과제가 성공이고, 보조 지표 **Action Pass@1**은 개별 행동 수준이다. 한 행동은 트리거 시각 오차가 $|t_{\mathrm{call}} - t_{\mathrm{event}}^{*}| \le 2$초 이내, 호출 도구명이 기대 도구명과 정확히 일치, 인자 의미 점수가 5점 만점에 $s_{\mathrm{sem}} \ge 4$의 세 조건을 모두 만족해야 성공이다.

$$
\mathrm{TaskPass@1} = \frac{1}{3} \sum_{r=1}^{3} \frac{1}{100} \sum_{i=1}^{100} \mathbf{1}[o_{i,r}]
$$

여기서 $o_{i,r}$은 실행 $r$에서 과제 $i$의 기대 행동이 모두 성공했음을 뜻하는 지시변수다.

- **전체 평가 축**: 풀듀플렉스 상호작용·에이전트(Omni-StreamingEval, OmniPro, OmniInteract, FDB v1.5, FDB v3, OmniLiveAct)와 기초 능력(시각-언어 MMT-Bench·MMStar·MMMU·MMMU-Pro·MathVista·MathVerse Mini·MATH-Vision, 옴니 QA Daily-Omni·AV-SpeakerBench·WorldSense·AVUT-Human·OmniVideoBench·OmniBench·AV-Odyssey, 오디오 VoiceBench·MMAU·MMSU, 음성 생성 Seed-TTS-Eval). 표는 README의 PNG 이미지로만 제공되고 수치는 이미지에서 읽어야 한다.
- **벤치마크 각주**: FDB v1.5는 4과제 평균, FDB v3와 OmniLiveAct는 pass@1, Gemini 4 Live는 기본 thinking effort로 평가.

### I. 귀납적 편향과 설계 철학

- **시간분할 다중화(TDM)가 핵심 귀납적 편향이다.** 모든 양상(영상·음성·발화·추론·도구 호출)을 초 단위 슬롯 위에 놓고, 슬롯마다 "듣기/말하기"와 "비발화 출력(도구 호출)"을 명시적 결정으로 만든다. 반이중 캐스케이드의 턴 개념을 "유닛별 부분 관측에 대한 온라인 정책"으로 바꾼 것이다.
- **실시간 예산이 1차 제약이다.** 스트림 1초당 계산 1초(실측 0.8~1.25초)라는 예산 아래에서 모델 크기(35B-A3B), 캐시, 전문가 로딩, 보코더 스텝(5-step DiT)이 모두 선택된다.
- **전경은 반응, 배경은 숙고.** 지연 요구가 다른 두 종류의 지능을 한 모델에 욱여넣지 않고, 비동기 버스로 나눈다. 이는 "에이전트가 대화 중에 작업을 위임하고, 대화는 끊기지 않는다"는 설계 원칙이다.
- **커스터마이즈는 하네스에서, 능력은 모델에서.** DuFlex는 모델을 다시 학습하지 않고 컨텍스트·규칙·도구·출력 형식을 바꾼다.
- **행동을 기준으로 평가한다.** 정적 QA가 아니라 "트리거 시각 ±2초·도구명·인자 의미"라는 실행 가능한 조건으로 측정한다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2027-01-01 16:17~16:45 KST, GitHub API + 트리 API + HF API)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 28,140 / 2,215 / 169 | 생성 / 최근 push | 2024-01-29 / 2026-12-31 01:27 UTC |
| Open issues | 87 | 커밋 / 기여자 상위 | 756 / 6명 합계 537 |
| GitHub Release / 태그 | 1 / `20250527`(2025-05-27) | 저장소 크기 | 835,457 KB |
| 트리 블롭 / 전체 크기 | 458 / 606 MB | `assets/` | 176파일 598.2 MB |
| Python 파일 | 118개 1.18 MB | Markdown | 59개 |
| 라이선스 | Apache-2.0 | HF 5.5 모델 | 2026-12-28 생성, 좋아요 982, 다운로드 3,182 |
| HF 5.5 GGUF | 2026-12-31 갱신, 다운로드 247,962, 좋아요 184 | GitHub 언어 | Python·Vue·JavaScript·Shell 등 |

### B. README 주장과 저장소·문서 실측의 대조

| README 문구 | 실측(문서·이미지·API) | 판정 |
| :--- | :--- | :--- |
| "world's first native full-duplex omni-modal agent model" | 최상급 마케팅 표현. 4.5(9B, 2026-02)가 이미 대화형 풀듀플렉스였고 5.5는 여기에 TDM 도구 호출·DuFlex·LES 2.0을 얹은 세대다. 외부 검증 수단 없음 | 검증 불가 |
| "76.6 Omni-StreamingEval, 86.4 FDB v1.5, 60.0 FDB v3, surpassing Doubao (61.5), GPT-Live-1 (80.1), Gemini 4 Live (59.0)" | 나열된 괄호 수치는 **서로 다른 벤치마크의 상대 최고값**이다(Omni-StreamingEval의 Doubao 61.5·Gemini 4 Live 48.9, FDB v1.5의 GPT-Live-1 80.1, FDB v3의 Gemini 4 Live 59.0). 같은 표에서 **OmniInteract는 54.4로 Doubao 65.2에 뒤지고**, OmniPro는 38.5로 절대값이 낮다 | 부분 일치(3개 벤치마크 한정) |
| "SOTA among sub-100B omni-modal models" | 저장소 표의 듀플렉스 비교군은 4개 모델뿐이고 sub-100B 전체 목록·조건이 없다 | 범위 미검증 |
| "cuts memory use by 82% (42.4 → 7.58 GiB) and P95 decision latency from 2.28 s to 0.88 s" | README·모델 문서 주장. 측정 스크립트·로그 없음. `llama.cpp-omni`의 LES 문서 수치는 MiniCPM-V 4.7(iPhone 18 Pro Max 20.51 tok/s·iPad M4 17.39 tok/s)용이다 | 벤더 주장 |
| "Code and model weights are released under Apache-2.0" | `LICENSE` Apache-2.0, `docs/project_en.md`·`docs/minicpm_o5dot5_en.md` 모두 Apache-2.0 명시. HF 모델 API 태그에는 라이선스 태그가 노출되지 않아 모델 카드에서 별도 확인이 필요하다 | 일치(모델 카드 확인 필요) |
| "runs out of the box on vLLM, vLLM-Omni, SGLang-Omni, llama.cpp, and llama.cpp-omni" | vLLM·vLLM-Omni 가이드(12 KB·304줄)와 llama.cpp-omni SKILL(9.5 KB)은 상세하지만, `docs/minicpm_o5dot5/sglang.md`는 99 B, `llama.cpp-omni.md`는 222 B 스텁으로 외부 쿡북만 링크한다 | 문서 깊이 불균일 |
| "35B-A3B MoE" | 저장소에 모델 config가 없다. Transformers 가이드의 TP 설명이 40개 Transformer 레이어·GDN 레이어·임베딩·`lm_head`를 언급하고 GGUF 레이아웃이 20 GB급 LLM 가중치를 전제한다 | 간접 일치 |
| 최신 GitHub Release `20250527`(2025-05-27) | 5.5 공개(12-29)와 API(12-23)는 Release를 만들지 않았다. 릴리스 목록에는 2025-05-27 항목 1개뿐이고 자산도 0개다 | 릴리스 채널과 제품 상태 불일치 |
| "Native full-duplex omni-modal tool calling ... keeps watching and conversing while tools run" | FC duplex 유닛 루프(`prefill → spoken → non-spoken → finalize`)와 `tool_responses` 되먹임으로 문서에 구현 인터페이스가 있다. 다만 FC 세션은 M5 32 GB에서 초당 1.25초 계산으로 실시간 예산을 넘는다고 SKILL 문서가 밝힌다 | 일치(하드웨어 예산 주의) |

### C. 정량 결과(저장소가 공개한 이미지 표에서 전사)

**풀듀플렉스 옴니모달·에이전트 벤치마크**

| 벤치마크 | MiniCPM-o 5.5 | Qwen3.8-Omni-Flash-Realtime | Doubao-Seed-Realtime-1.0 | GPT-Live-1 | Gemini 4 Live |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Omni-StreamingEval | **76.6** | 38.4 | 61.5 | N/A | 48.9 |
| OmniPro | **38.5** | 33.7 | 11.1 | N/A | 7.3 |
| OmniInteract | 54.4 | 29.8 | **65.2** | N/A | 46.9 |
| FDB v1.5 | **86.4** | 39.3 | 61.3 | 80.1 | 49.3 |
| FDB v3 | **60.0** | 56.0 | 56.0 | 45.0 | 59.0 |
| OmniLiveAct(Task Pass@1) | **35.0** | 2.3 | 3.7 | N/A | 6.3 |

**OmniLiveAct 세부 지표(%)**

| 모델 | Task Pass@1 | Action Pass@1 | 트리거 타이밍 정확도 | 도구명 정확도 | 인자 의미 통과율 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **MiniCPM-o 5.5** | **35.0** | **40.2** | **54.6** | **59.8** | **75.0** |
| Doubao-Seed-Realtime-1.0 | 3.7 | 13.7 | 19.6 | 25.8 | 72.7 |
| Gemini 4 Live | 6.3 | 13.2 | 22.0 | 26.8 | 60.9 |
| Qwen3.8-Omni-Flash-Realtime | 2.3 | 13.9 | 19.2 | 22.9 | 70.7 |

**기초 능력(발췌)**

| 과제군 | 벤치마크 | MiniCPM-o 5.5 | 비교 모델 |
| :--- | :--- | ---: | :--- |
| 시각-언어 | MMT-Bench / MMStar / MMMU / MMMU-Pro | 74.6 / **80.9** / **80.3** / **70.6** | MiniCPM-V 4.7 35B-A3B 75.5 / 80.7 / 80.2 / 69.7 |
| 시각-언어 STEM | MathVista / MathVerse Mini / MATH-Vision | 86.6 / 83.7 / **75.4** | MiniCPM-V 4.7 88.0 / 86.5 / 74.2 |
| 옴니 QA | Daily-Omni / AV-Odyssey | **83.2** / **43.2** | Qwen3.5-Omni-Flash 81.8 / 33.9 |
| 옴니 QA(역전) | OmniBench / AVUT-Human | 51.1 / 78.3 | Qwen3.5-Omni-Flash **58.3** / **81.4** |
| 오디오 이해 | VoiceBench / MMAU / MMSU | **88.8** / 79.6 / 71.2 | Qwen3.5-Omni-Flash 87.8 / **80.4** / **72.2** |
| 음성 생성 | Seed-TTS-Eval ZH CER(↓) / ZH SIM / EN WER(↓) | **1.0** / **0.7** / **2.2** | Qwen3.5-Omni-Flash 1.4 / 0.7 / 2.9 |

- **해석**: 5.5의 우위는 *듀플렉스 에이전트 과제*에서 가장 크다(OmniLiveAct 35.0 대 2.3–6.3; Action Pass@1 40.2 대 13.2–13.9). 기초 능력은 자매 V 4.7과 Qwen3.5-Omni-Flash 사이에서 항목별로 오르내린다 — 시각은 대체로 V 4.7에 근접·소폭 우위, 옴니 QA 일부와 오디오 이해 일부는 Qwen에 뒤진다. 도구 호출의 병목은 이름(59.8%)과 타이밍(54.6%)이며 인자 의미(75.0%)가 상대적으로 높다.
- **벤치마크 간 불일치**: OmniLiveAct(35.0)와 OmniInteract(54.4 패배)처럼 "행동" 계열에서도 지표에 따라 순위가 갈린다. OmniPro는 4개 모델 모두 낮은 절대값(7.3~38.5)으로 과제 자체가 어렵다.

### D. 비교 — 풀듀플렉스 옴니모달 모델과 로컬 서빙 지형

| 모델/스택 | 공개 가중치 | 풀듀플렉스 | 옴니 입력 | 스트리밍 도구 호출 | 로컬 실행 | 라이선스 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **MiniCPM-o 5.5** | 예(Apache-2.0) | 예(네이티브) | 영상+오디오+텍스트, 음성 출력 | 예(OmniAgent-Flow, FC duplex) | 예(Transformers·vLLM·llama.cpp-omni, M4 iPad) | Apache-2.0 |
| MiniCPM-o 4.5(9B) | 예 | 예 | 예 | 없음(대화형 풀듀플렉스) | 예 | Apache-2.0 |
| Doubao-Seed-Realtime-1.0 | 아니오(상용 API) | 예 | 예 | OmniLiveAct 3.7 | 아니오 | 상용 |
| GPT-Live-1 | 아니오 | 예 | 예 | FDB v1.5 80.1 | 아니오 | 상용 |
| Gemini 4 Live | 아니오 | 예 | 예 | OmniLiveAct 6.3 | 아니오 | 상용 |
| Qwen3.8-Omni-Flash-Realtime | 아니오(비교표 기준) | 예 | 예 | OmniLiveAct 2.3 | 아니오 | 상용 |
| MiniCPM-V 4.7(35B-A3B·1B) | 예 | 아니오(정적 이해) | 이미지·문서·영상 이해 | 아니오 | 예(LES) | Apache-2.0 |
| 캐스케이드 음성 파이프라인(VAD→STT→LLM→TTS) | 구성에 따름 | 아니오(반이중 턴) | 오디오·텍스트 | LLM 도구 호출로 부분 대응 | 예 | 구성에 따름 |

MiniCPM-o 5.5의 차별점은 ① **모델 자체에 TDM 도구 호출을 넣은 풀듀플렉스**와 ② **DuFlex로 상호작용을 설정으로 바꾸는 개방성**, ③ **전경/배경 분리 하네스(CPM-o Desktop)와 조합한 CUA 위임**, ④ Apache-2.0 가중치와 온디바이스 경로다. 반대로 종단 CUA는 자체 미지원이고, 도구 호출 정확도는 아직 30~40%대 Task Pass@1이며, 상용 API 모델과의 비교는 벤더가 공개한 이미지 표에 한정된다.

### E. 정량적으로 측정되는 것과 아닌 것

- **측정(공개)**: OmniLiveAct 100과제·3회 평균 Task/Action Pass@1과 조건별 정확도, FDB v1.5/v3, Omni-StreamingEval·OmniPro·OmniInteract, 기초 능력 4계열 벤치마크 점수표, 실시간 지연·메모리 주장(M4 iPad 0.88 s·7.58 GiB), llama.cpp-omni 튜닝 상수의 전후 값(첫 음성 2.1→0.9 s, 캐시 적중 77→93%), FC/순수 듀플렉스의 초당 계산 시간(1.25 s/s 대 0.8 s/s, M5 32 GB).
- **측정되지 않음(저장소에 없음)**: 5.5의 파라미터·레이어 구성(config), 학습 데이터·레시피, OmniLiveAct 각 조건의 표준편차·신뢰구간, 5.5의 LES 2.0 메모리·지연 측정 원본 로그, 지연 분포(P50·P99), WER/CER의 언어별 내역, 지속 대화에서의 장기 기억·드리프트, 도구 호출의 오탐(잘못 부른 호출) 비율, CUA 성공률(별도 저장소), 상용 API 모델과 같은 하드웨어에서의 지연 비교. 5.5의 기술 보고서도 아직 인용 목록에 없다(인용은 4.5 보고서 arXiv:2604.27393, V 4.5 arXiv:2509.18154, V arXiv:2408.01800).

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 라이선스·비용·배포

- **코드·가중치 Apache-2.0, 평가 데이터는 비상업.** `openbmb/OmniLiveAct` 데이터셋은 CC BY-NC 4.0이고 원본 클립은 Omni-StreamingEval·OmniPro·OmniInteract·Live Slides·EgoExo4D의 라이선스를 그대로 안는다. 벤치마크 재현이나 데이터 파생물의 상업적 이용은 별도 검토가 필요하다. 모델 문서는 선택적 사용자 설문을 "권장"하고 생성물의 책임을 개발자에게 면책하는 진술을 둔다.
- **가중치 크기.** BF16 35B-A3B는 수십 GB급이고, GGUF 최소 배포 Q4_K_M도 약 20 GB에 보코더·오디오·비전 GGUF가 더해진다. SKILL 문서는 가중치+빌드에 35 GB 이상 디스크, 32 GB RAM(M5 32 GB에서 한 엔진 인스턴스)을 요구한다. Q8_0/BF16 GGUF도 있으나 더 크다.
- **API·클라우드 의존 옵션.** 공식 플랫폼(ModelBest `platform.modelbest.ai`)과 API 가이드가 있으나 폐쇄 서비스이고 가격·한도는 저장소에 없다. 로컬 경로는 무료지만 하드웨어·전력 비용이 든다.

### B. 플랫폼·빌드·하드웨어

- **저장소 자체의 실행 코드가 낡았다.** 루트 `requirements.txt`는 `torch==2.1.2`, `transformers==4.40.0`, `gradio==4.41.0`에 알리바바 OSS 휠을 직접 링크하고, `chat.py`·`omnilmm/`은 OmniLMM-12B 계열 레거시다. 현재 5.5를 돌리려면 HF 원격 코드(`trust_remote_code=True`)와 `transformers>=5.27.0`, `minicpmo-utils`를 써야 한다. **원격 코드 실행은 신뢰 경계다** — vLLM 예제도 `--trust-remote-code`를 켠다.
- **엔진별 플랫폼 제약.** Transformers 가속(CUDA Graph)은 CUDA 전용이고 EP의 전체-대-전체에서는 그래프 캡처가 실패한다. vLLM/vLLM-Omni는 Linux·Python 3.12·CUDA가 전제이며 듀플렉스는 2×H100 80 GB를 예제로 든다. llama.cpp-omni는 Apple Silicon(Xcode CLT, CMake+Ninja, Node >=24, Python 3.12 venv)만 안내하고, CoreML/ANE 패키지는 더 느리거나 컴파일에 실패한다. Windows 네이티브 경로는 문서화되지 않았다.
- **실시간 예산 초과.** M5 32 GB에서 FC 세션은 초당 1.25초 계산으로 25% 초과해 발화가 끊긴다 — 이 기기에서는 `--disable-fc`로 도구 호출을 포기해야 한다. 순수 듀플렉스도 초당 0.8초로 여유가 20%뿐이다. 10-step `prompt_cache`를 쓰면 초기화가 실패해 5-step DiT 캐시를 짝지어야 하고, `omni_init`을 빠뜨리면 엔진이 추론 컨텍스트를 만들지 않는다. 워커는 단일 세션이라 브라우저 탭 하나가 워커를 점유하면 새 세션이 영원히 대기한다.
- **입력 양자화의 고정성.** `input_mode="omni"`는 유닛당 정확히 1프레임을 요구한다. 고프레임 카메라 입력은 별도 샘플링이 필요하고, 16 kHz 모노·24 kHz 출력·PCM16 WAV 변환은 FFmpeg 단계를 요구한다.

### C. 모델·기능의 실패 모드

- **도구 호출 성공률.** OmniLiveAct Task Pass@1 35.0%는 65%의 과제가 한 번에 끝나지 않는다는 뜻이다. 세부 조건 중 도구명 정확도 59.8%와 트리거 타이밍 54.6%가 병목이고, 인자 의미 통과율 75.0%도 4분의 1이 부정확하다. 다중 조건(17개)·다중 호출(40개)·의도 수정(10개) 과제가 모두 이 평균에 섞여 있다.
- **종단 CUA 미지원.** 저장소는 "5.5는 아직 종단 컴퓨터 사용(CUA)을 단독으로 지원하지 않는다"고 명시한다. CPM-o Desktop + 배경 모델/에이전트가 필요하고, LivePilot은 macOS 전용이다. CUA 성공률은 별도 벤치마크가 없다.
- **기초 능력의 역전 항목.** OmniBench 51.1 대 Qwen 58.3, AVUT-Human 78.3 대 81.4, MMAU 79.6 대 80.4, MMSU 71.2 대 72.2, MathVista 86.6 대 V 4.7 88.0처럼 항목에 따라 뒤진다. "strongest sub-100B audio and omni-modal understanding"은 모든 지표에서 참이 아니다.
- **스트리밍 인식의 본질적 한계.** 1 FPS 프레임과 1초 유닛은 그 사이의 빠른 시각 사건(1초 미만의 깜빡임·작은 UI 변화)을 놓칠 수 있다. 저장소에는 프레임 레이트·유닛 길이에 대한 어블레이션이 없다.
- **음성 품질·언어 범위.** Seed-TTS-Eval은 중국어·영어뿐이고 한국어·일본어 등에 대한 공개 수치가 없다. 참조 음성 기반 목소리·화자 특성은 문서화돼 있지 않고 Voice cloning의 동의·오용 문제도 모델 문서가 다루지 않는다.
- **평가 프로토콜 의존.** OmniLiveAct 수치는 1 FPS·16 kHz·3회 평균·특정 의미 판정(4/5)이라는 조건에 종속된다. 다른 프레임 레이트나 스트리밍 구현에서 같은 값이 나온다는 보장이 없고, 평가 하네스는 외부 데이터셋(CC BY-NC·업스트림 라이선스)에 의존한다.

### D. 에이전트·보안 경계의 위험

- **실시간 도구 호출 = 실시간 행동 권한.** 풀듀플렉스 모델은 대화 도중 도구를 부른다. CPM-o Desktop은 도구 1회/세션 승인·거부와 워크트리 격리를 두지만, 5.5 자체나 vLLM-Omni/llama.cpp-omni 서버에는 승인 계층이 없다. `realtime_tools`로 등록된 함수는 클라이언트가 검증·실행해야 하며, 예제 클라이언트는 `call_id`와 인자를 확인하는 코드만 보여 준다.
- **프롬프트 주입 표면.** 입력이 라이브 카메라 영상·화면 공유·마이크·도구 결과다. 화면 속 텍스트나 문서, 웹 검색 결과가 모델의 다음 결정(도구 호출)에 닿을 수 있고, 저장소 문서는 이 위협을 명시적으로 다루지 않는다. DuFlex의 "도구 확장"은 공격면도 넓힌다.
- **서버 노출.** vLLM-Omni 예제는 `127.0.0.1` 바인드이고 인증 계층이 없다. `--host 0.0.0.0`로 열면 같은 망의 누구나 실시간 듀플렉스 세션과 도구 호출을 보낼 수 있다. llama.cpp-omni의 게이트웨이/워커 등록 API(`PUT /internal/workers/...`)도 로컬 신뢰를 전제한다.
- **원격 코드·자산 신뢰.** `trust_remote_code=True`는 HF 저장소의 코드를 실행한다. 커밋/리비전 핀 없이 `openbmb/MiniCPM-o-5_5`를 따라가면 저장소 변경이 곧 로컬 실행 코드 변경이다. vLLM-Omni 음성 프로파일은 PyPI가 아닌 경로(`--target .tts --no-deps minicpmo-utils==2.0.2`)로 보코더 유틸을 따로 설치하도록 안내한다.
- **CUA 위임 연쇄.** 전경 모델의 위임이 Codex/Claude Code 같은 CLI 에이전트로 이어지면 화면·파일·셸 권한이 연쇄된다. CPM-o Desktop은 권한·진단 계층을 두지만, 원격 5.5 서버만 단독으로 쓰는 구성에서는 그 경계가 사라진다.

### E. 유지보수·문서 드리프트·생태계

- **저장소 정체성 혼합.** 한 저장소에 o 5.5·V 4.7·4.6·4.5·4.0·o 2.6·V 2.6·V 2.0·OmniLMM이 모두 살아 있다. `docs/best_practice_summary.md`는 여전히 MiniCPM-V 2.6을 "최신"이라 소개하고, `requirements.txt`는 2024년 스택이다. README의 "Earlier updates"는 2026-10 V 4.7·OCR로 이어지다가 갑자기 5.5가 맨 위에 붙는 구조다.
- **릴리스·버전 추적 공백.** GitHub Release·태그가 2025-05-27 하나뿐이라 5.5를 버전으로 고정할 수단이 없다. HF 저장소의 `lastModified`(2026-12-31)와 커밋 리비전 핀에 의존해야 한다. API(12-23)·가중치(12-29)·README 정비(12-30~31)가 며칠 사이에 몰려 있어 초기 문서가 계속 바뀐다.
- **커밋 집중과 문의 규모.** 커밋 756개 중 상위 6명이 537개이고 1위 `yiranyyu`가 275개(약 36%)다. 열린 이슈 87개, 최근 커밋 대부분이 문서·강조·하드웨어 목록 수정이다. 5.5 공개 직후라 이슈·재현 보고가 누적될 시기다.
- **문서 언어·서식.** README·DuFlex·model guide·SKILL이 2개 언어(영어·중국어)로 이중 관리되고, 벤치마크 표는 이미지 PNG라 검색·인용·차분이 어렵다. 이 문서의 표 수치는 이미지에서 직접 전사한 것이다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경 요약

| 경로 | 요구 사항 |
| :--- | :--- |
| Transformers(연구·FC 루프) | NVIDIA GPU, Python 3.12, `transformers>=5.27.0`, `minicpmo-utils[all]>=2.0.5`, FFmpeg(영상), 선택 `causal-conv1d`·`flash-linear-attention` |
| vLLM(HTTP 채팅) | Linux, Python 3.12, CUDA, `pip install -U 'vllm[audio]'`(PR #76852 포함 릴리스), 1×H100 80 GB 예제 |
| vLLM-Omni(실시간 듀플렉스) | 위 + `vllm-omni`(PR #12930 포함), 2×H100 80 GB, 음성 프로파일은 `minicpmo-utils==2.0.2` token2wav 자산과 `hyperpyyaml`·`librosa>=0.10`·`xxhash` |
| llama.cpp-omni(Apple Silicon) | Apple Silicon Mac(M5 32 GB 테스트), Xcode CLT, CMake+Ninja, Node >=24, Python 3.12 venv, 35 GB 이상 디스크, Q4_K_M 약 20 GB |
| CPM-o Desktop | [OpenBMB/CPM-o-Desktop](https://github.com/OpenBMB/CPM-o-Desktop) 릴리스 설치본, 또는 Q4_K_M 로컬 번들(Apple Silicon 32 GB 권장) |

### B. Transformers 설치·추론

```bash
pip install "transformers>=5.27.0" accelerate torch torchaudio "minicpmo-utils[all]>=2.0.5"
# 선택: GDN CUDA 커널
# pip install causal-conv1d flash-linear-attention
```

```python
import torch
from transformers import AutoModel, AutoProcessor

model = AutoModel.from_pretrained(
    "openbmb/MiniCPM-o-5_5", trust_remote_code=True,
    attn_implementation="sdpa", dtype=torch.bfloat16,
    init_vision=True, init_audio=True, init_tts=True,
).eval().cuda()
processor = AutoProcessor.from_pretrained("openbmb/MiniCPM-o-5_5", trust_remote_code=True)
model.prepare_processor(processor=processor)
model.init_tts()

# 단일 GPU 가속(CUDA Graph + StaticCache + MoE 커널)
info = model.enable_accel(max_cache_len=16384, tts_max_cache_len=4096,
                          moe_decode="batched_mm", moe_prefill="padded_bmm")
fc = model.as_fc_duplex(generate_audio=True, decode_mode="greedy")
fc.prepare(prefix=SYSTEM_PROMPT, tools=TOOLS, generate_audio=True, input_mode="omni")

for unit_idx, pcm in enumerate(iter_audio_units(audio_16k)):
    fc.streaming_prefill(audio_waveform=pcm, frame_list=[frames[unit_idx]],
                         sample_rate=16000, tool_responses=pending)
    spoken = fc.streaming_spoken_generate(max_tokens=24, decode_mode="greedy",
                                          decoding_policy="constrained_decoding")
    non_spoken = fc.streaming_non_spoken_generate(max_tokens=25, decode_mode="greedy")
    spans = non_spoken["closed_spans"] + fc.finalize_unit()["closed_spans"]
    pending = [{"call_id": f"call_{i}", "content": execute(c["tool_call"])}
               for i, s in enumerate(spans) if s["type"] == "tool_call"]
    pending = pending or None

fc.cleanup()
model = fc.as_simplex(reset_session=True)
```

- 데이터 파일 위치는 모델 저장소 루트의 `assets/`(예: `assets/omni_duplex1.mp4`, `assets/ref_audio_en.wav`, `assets/example_case/`)다.
- 텐서 병렬은 `DistributedConfig(tp_size=2)` + `torchrun --nproc_per_node 2`, 전문가 병렬은 `DistributedConfig(ep_size=2, tp_plan={})` + `torchrun`.
- 반이중 대화는 `model.chat(...)` 또는 `streaming_prefill()`+`streaming_generate()`; 목소리 참조는 `ref_audio`(16 kHz), 출력은 24 kHz.

### C. vLLM · vLLM-Omni 실시간 서빙

```bash
# 일반 멀티모달 채팅(1×H100)
CUDA_VISIBLE_DEVICES=0 vllm serve "$MODEL_PATH" --host 127.0.0.1 --port 8000 \
  --served-model-name MiniCPM-o-5_5 --trust-remote-code \
  --tensor-parallel-size 1 --gpu-memory-utilization 0.94 \
  --max-model-len 4096 --max-num-batched-tokens 4096 --max-num-seqs 1 \
  --attention-backend FLASH_ATTN --mm-encoder-attn-backend FLASH_ATTN \
  --moe-backend triton --enforce-eager \
  --mm-processor-kwargs '{"downsample_mode":"4x"}' \
  --limit-mm-per-prompt '{"image":2,"audio":1,"video":1}' \
  --compilation-config '{"pass_config":{"fuse_allreduce_rms":false}}' \
  --default-chat-template-kwargs '{"enable_thinking":false}'

# 실시간 듀플렉스(2×H100)
CUDA_VISIBLE_DEVICES=0,1 vllm serve "$MODEL_PATH" --omni \
  --host 127.0.0.1 --port 8099 --trust-remote-code \
  --stage-init-timeout 1800 --init-timeout 1800 \
  --deploy-config "$DEPLOY/minicpmo_5_5.yaml"
```

```bash
# 듀플렉스 오디오 클라이언트(16 kHz 모노 PCM16)
ffmpeg -i recording.m4a -ac 1 -ar 16000 -c:a pcm_s16le question.wav
python duplex.py question.wav            # 텍스트 응답
python duplex.py hours.wav --tool        # realtime_tools 도구 호출
python duplex.py scene.wav --video       # 1 FPS 프레임 30장 첨부
```

### D. llama.cpp-omni(Apple Silicon) 3계층

```bash
# 1) 엔진 빌드(별도 저장소: OpenBMB/llama.cpp-omni, MIT)
cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build

# 2) 엔진 기동(19095)
export OMNI_TTS_RETRY_FIRST=1 LLAMA_MOE_KEEP_DECODE=1 \
       LLAMA_MOE_LOOKAHEAD_PREFETCH=1 LLAMA_MOE_LOOKAHEAD_PREFETCH_DEPTH=8 \
       LLAMA_MOE_IO_THREADS=8 LLAMA_MOE_F_NOCACHE=0 \
       OMNI_O5_WINDOW_MODE=capacity OMNI_O5_EAGER_PCM=1 \
       OMNI_O5_AUDIO_GRACE_MS=120 OMNI_O5_REQUIRE_PROMPT_CACHE=1
./build/bin/llama-omni-server -m <work>/models/MiniCPM-o-5_5-Q4_K_M.gguf \
  --moe-slot-bank 256 --moe-decode-window 48 -ngl 99 -c 16384 -b 2048 -ub 512 \
  -t 4 --seed 123 --host 127.0.0.1 --port 19095
curl -fsS --max-time 300 -H 'Content-Type: application/json' \
  -d '{"media_type":2,"duplex_mode":true,"use_tts":true,"fc_mode":false,
       "vision_backend":"metal","vision_coreml_model_path":"","output_dir":"<work>/output"}' \
  http://127.0.0.1:19095/v1/stream/omni_init

# 3) 게이트웨이·워커(Python 3.12 venv) → 4) 프런트엔드(o5.5 브랜치)
python gateway.py --host 127.0.0.1 --port 8066 --internal-host 127.0.0.1 --internal-port 8067 --http &
python worker.py  --host 127.0.0.1 --port 22465 --backend-server-url http://127.0.0.1:19095 &
git clone -b o5.5 https://github.com/OpenBMB/MiniCPM-o-Demo.git && cd MiniCPM-o-Demo/app
bash scripts/prepare-gallery.sh && (cd playground && npm ci)
./start.sh local 9529 ws://127.0.0.1:8066/v1/realtime --disable-fc   # 이 Mac은 FC 예산 초과
```

### E. CPM-o Desktop

- [CPM-o-Desktop](https://github.com/OpenBMB/CPM-o-Desktop) 릴리스 설치본 또는 2026-12-30 공개된 [Q4_K_M 로컬 실행 안내](https://github.com/OpenBMB/CPM-o-Desktop/blob/main/docs/local-o55.md)(Apple Silicon 32 GB 권장)를 따른다.
- 전경 5.5 + 배경 작업 모델을 함께 띄우고, Codex·Claude Code는 ACP로, 도구는 Cordis 플러그인·MCP·`tools/dynamic/`으로 연결한다. CUA는 macOS LivePilot 문서를 참고한다.

### F. 연구·실무 활용 포인트

- **TDM 스트리밍 에이전트의 레퍼런스.** "1초 유닛, 유닛마다 듣기/말하기 결정과 비발화(도구) 출력, 다음 유닛 prefill에 도구 결과 되먹임"이라는 루프는 실시간 음성 에이전트·로봇·화면 비서를 만들 때 그대로 비교 기준이 된다. 제약 디코딩으로 프로토콜 위반을 막는 설계도 재사용할 수 있다.
- **평가 설계.** OmniLiveAct의 세 조건(±2초 타이밍·도구명 정확·인자 의미 4/5)과 Task/Action Pass@1 분리는 실시간 행동을 주장하는 모든 모델에 적용할 수 있는 잣대다. "말의 품질"과 "행동의 성공"을 분리한 점이 유용하다.
- **프런트/백엔드 지연 분리.** 실시간 프런트엔드와 숙고형 배경 에이전트를 비동기 버스로 나누는 CPM-o Desktop 구조는 음성 비서·로봇·자동화의 일반 패턴이 됐다.
- **온디바이스 MoE.** LES의 "예측은 프리페치·스케줄에만, 계산은 실제 라우팅대로" 원칙과 레이어별 혼합 정밀도·연속 재배치 아이디어는 35B급 MoE를 소비자 기기에 올리는 실용 지침이다.
- **적용 시 주의.** ① 종단 CUA는 미지원이므로 배경 모델·에이전트를 반드시 짝지어야 하고, ② M5 32 GB 수준에서는 FC 도구 세션이 실시간 예산을 초과하며, ③ `trust_remote_code`와 인증 없는 로컬 서버, ④ OmniLiveAct 데이터의 CC BY-NC와 원본 데이터셋 라이선스, ⑤ GitHub Release·버전 태그 부재로 커밋·HF 리비전 핀이 필요하다는 점을 먼저 점검해야 한다.
