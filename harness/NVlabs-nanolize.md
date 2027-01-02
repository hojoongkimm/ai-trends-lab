# 🧪 nanolize (NVlabs/nanolize): 에이전트가 저장소를 처음부터 다시 쓰게 하는 방화벽 하네스 — 동결 행동 검사·녹아웃 테스트 설계·토큰 45.3% 절감·Slurm Code2Video 하네스

- **Repository**: [NVlabs/nanolize](https://github.com/NVlabs/nanolize) · 프로젝트 페이지 [nvlabs.github.io/nanolize](https://nvlabs.github.io/nanolize/) · 문서 [nvlabs.github.io/nanolize/doc](https://nvlabs.github.io/nanolize/doc) · 논문 [arXiv:2612.10354](https://arxiv.org/abs/2612.10354) · [`nano-code2video/harness/`](https://github.com/NVlabs/nanolize/tree/main/nano-code2video/harness) · [ARCHITECTURE.md](https://github.com/NVlabs/nanolize/blob/main/nano-code2video/harness/docs/ARCHITECTURE.md) · [QUICKSTART.md](https://github.com/NVlabs/nanolize/blob/main/nano-code2video/harness/docs/QUICKSTART.md) · [LIMITATIONS.md](https://github.com/NVlabs/nanolize/blob/main/nano-code2video/harness/docs/LIMITATIONS.md) · [docs/manual.md](https://github.com/NVlabs/nanolize/blob/main/docs/manual.md) · [docs/product-mode.md](https://github.com/NVlabs/nanolize/blob/main/docs/product-mode.md) · [docs/reliable-workflows.md](https://github.com/NVlabs/nanolize/blob/main/docs/reliable-workflows.md) · [nano-skill/SKILL.md](https://github.com/NVlabs/nanolize/blob/main/nano-skill/SKILL.md) · [nano-code2video/skill/SKILL.md](https://github.com/NVlabs/nanolize/blob/main/nano-code2video/skill/SKILL.md)
- **Stars**: ⭐ 4,890 (forks 394, watchers 19, open issues 32, created 2026-12-04 16:03 UTC, last push 2026-12-30 15:52 UTC, 기본 브랜치 `main`, 저장소 크기 1,112,939 KB, topics `ai-agents`·`claude-code`·`code2video`·`codex`·`coding-agents`·`harness-engineering`·`llm`·`mcp`·`token-efficiency`), 누적 커밋 **149개**, 기여자 상위 `ggeeyyi` 58·`rentainhe` 25·`yukang2017` 18·`WeianMao` 12·`qinghuanandejiangshi` 5·`jayjay9191` 5, GitHub Release **0개**(태그 `v1.1` 하나, 커밋 2026-12-18), 브랜치 18개(`main`·`doc`·`project-page`·`feat/iteration2-anti-hacking`·`code2video-*` 14개), GitHub 언어 Python 52.1 MB·JavaScript 3.10 MB·CSS 213 KB·Shell 93.6 KB·Rust 79.7 KB·C++ 64.1 KB·Go 53.3 KB·HTML 22.8 KB·TypeScript 4.6 KB, **Apache-2.0**, 2027-01-02 13:30~13:55 KST `gh api`·트리 API·arXiv 실측
- **Category**: `Harness` / Repository Rewrite Harness · Anti-Hacking Verification Firewall · Code2Video Multi-Agent Harness · Token Efficiency · Coding Agent Tooling
- **Project**: NVIDIA Research Efficient AI Team과 Singapore Lab의 **nanolize** — 논문 「nanolize Code with Agents」(arXiv:2612.10354v1, 2026-12-07, CC BY-SA 4.0)의 구현 저장소다. 핵심 개발자 Yukang Chen·Weian Mao·Yi Ge·Tianhe Ren(공동 기여)과 Wei Huang·Bohan Zhang·Shuai Yang·Zhengqin Li·Shaoteng Liu·Zeming Li·Haotong Lin·Xihui Liu·Xiaojuan Qi·Song Han이 참여한다. 한 저장소에 두 제품이 있다. ① **nanolize** — 코딩 에이전트가 기존 저장소를 행동 명세로부터 새 작업 공간에서 다시 쓰고, 원본에 동결한 행동 검사로 검증하는 CLI·MCP·스킬·플러그인. ② **nano-code2video** — 글 브리프 하나(`apollo_11.md`)에서 Blender 장면 코드를 쓰고 Slurm 클러스터에서 렌더·검수해 영화(`apollo_11.mp4`)를 만드는 멀티에이전트 하네스.
- **License / Runtime**: 코드 **Apache-2.0**([`LICENSE`](https://github.com/NVlabs/nanolize/blob/main/LICENSE)); `nano-code2video/harness/`는 독립 체크아웃용 자체 [`LICENSE`](https://github.com/NVlabs/nanolize/blob/main/nano-code2video/harness/LICENSE)와 제3자 자산 조건을 담은 [`NOTICE`](https://github.com/NVlabs/nanolize/blob/main/nano-code2video/harness/NOTICE)·`THIRD_PARTY_LICENSES.md`를 따로 둔다. nanolize 패키지: Python 3.11+·Git, 의존성 `mcp>=2.3,<3`·`tiktoken==0.12.0`, Linux의 Claude Code·Antigravity 러너는 bubblewrap(`bwrap`) 기본 사용, `product=video` 렌더 전부에 `bwrap` 필요, JavaScript 테스트는 Node.js. Code2Video 하네스: **Linux + Slurm**(`sbatch`·`squeue`·`scancel`), `bwrap`, **Blender 4.5.17 LTS**(Cycles CUDA, H100 80 GB로 검증), `ffmpeg` 정적 빌드, 로그인된 **Codex CLI와 Claude Code**(유료 계정), Python 3.8+.
- **Key Themes**: 반증(anti-hacking) **방화벽**으로 코드 작성과 검사 설계를 분리, 원본에 **동결한 행동 검사**와 기준선, 기능을 하나씩 꺼 보는 **녹아웃(knock-out) 테스트 설계**, 검증 샌드박스의 **센티널 테스트**(필수 통과 1개·필수 실패 1개), 테스트 결과의 **내용 해시 결속**, 능력(capability) 그래프와 **기능 선택 재작성**, 권고 크기 목표 50% 토큰(강제 아님), **Product mode**(`accept=visual`·`accept=exact`·`tolerance`, `sizes=one|all`), **병렬 옵션**(스트리밍 동결·층 넘는 작성·분할/투기적 수리), **nano-coding** 스킬, **Code2Video**의 리드→빌드→룩→샷→픽스→팜→QC→필름 단계, 구성이 아닌 프로그램인 스케줄러, 실행 폴더가 곧 전체 상태, 눈을 가린 **판정단 투표**(영수증·동일 쌍·대조 쌍), 계정 정지 시 **hold**

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

현대 오픈소스 라이브러리는 수년치 옵션 기능·호환 레이어·흩어진 추상화를 쌓아 왔고, 에이전트가 쓰는 코드는 그 증가를 가속한다. bloated 저장소는 에이전트의 인지 부하를 올리고, 그것이 곧 이해·수정·실행에 드는 토큰 비용이 된다. nanolize가 겨냥하는 병목은 여섯 가지다.

1. **줄 수 압축은 구조적 잡동사니를 지우지 못한다.** 기존 파일을 제자리에서 고치는 편집(in-place edit)은 파일 배치와 레거시 추상화를 그대로 남긴다. nanolize는 원본을 고치지 않고 **빈 작업 공간에서 처음부터 다시 쓴다**. 공개 API의 행동 명세를 따르되 내부 파일 배치와 헬퍼 이름은 자유롭게 둔다.
2. **테스트를 보며 쓰면 시험이 게임된다.** 다시 쓰기 직전에 테스트가 보이면 하드코딩·검사 약화·원본 복사가 정직한 단순화보다 쉽다. 그래서 **작성(author)과 검사 설계(test designer) 사이에 방화벽**을 세운다. 테스트 설계자는 새 코드를 영영 보지 못하고, 작성자는 테스트 파일과 커밋 이력을 보지 못하며, 무엇이 통과인지는 모델이 아니라 **결정론적 검증기 코드**가 정한다.
3. **기존 테스트만으로는 전체 재작성을 검증할 수 없다.** 테스트는 불안정(flaky)하거나, 선택한 기능을 덮지 못하거나, 새 구현이 버릴 내부 헬퍼를 import한다. `Freeze checks` 단계가 기존 테스트를 공개 행동으로 옮기고, 부족한 곳에 공개 인터페이스 테스트를 더하며, 기준선을 반복 실행으로 고정하고, **기능을 꺼 보는 녹아웃**으로 검사가 실제로 결함을 잡는지 확인한 뒤 동결한다.
4. **에이전트는 검사를 약화하거나 결과를 위조하거나 검증 없는 편집을 낼 수 있다.** nanolize는 ① 동결 검사를 검증기만 고칠 수 있게 하고, ② 검증 샌드박스에 읽기 전용 파일 시스템·기본 무네트워크·숨은 센티널 테스트를 두며, ③ 모든 통과를 검사한 파일의 **정확한 내용 해시**에 묶는다. 셋 중 하나라도 뚫리면 "재작성이 원본과 같다"는 주장 자체가 성립하지 않는다.
5. **크기 절감은 수단이지 목적이 아니다.** 기능이 먼저다. 초기 재작성은 권고 목표(원본 소스+설정 토큰의 50%)를 겨냥하지만, 행동 수리가 필요하면 국소적 코드 증가를 허용하고, 행동 승인 뒤에는 크기 최적화를 멈춘다. 목표 미달은 투명하게 보고되지만 전달을 막지 않는다.
6. **저장소가 작아져도 에이전트 비용이 줄지 않으면 소용없다.** 그래서 논문은 재작성 뒤 같은 과제(이해·진단·수정·실행)를 원본과 재작성본에서 반복 풀게 해 토큰과 시간을 잰다. Detectron2에서 재작성본은 이해에 36.5%, 종단 실행에 35.1% 더 적은 토큰을 썼다.

**Code2Video 쪽 병목**은 다른 층에 있다. 글 브리프 하나로 영화를 만드는 일은 한 번의 모델 호출로 끝나지 않는다. 카메라·조명·모션·소리·질감을 나눠 맡는 여러 세션이 서로의 결과를 파일로 주고받아야 하고, 여러 후보 중 어느 것이 나은지는 **그림만 보는 새 세션**이 골라야 하며, 마지막에는 프레임 단위 렌더를 클러스터에 나눠야 한다. 대표작 *Apollo 11*(232초)은 에이전트 세션 14,271회·토큰 23,381M·API 비용 `$14,660.39`·GPU 500.43시간을 썼고, 확장판(422초)은 `$15,585.39`·715.43 GPU시간을 썼다. 이 비용 규모 자체가 "싸게, 통제 가능하게, 다시 시작 가능하게"라는 하네스 설계 압력을 만든다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 두 제품이 한 저장소에

저장소는 파일 2,209개·Markdown 216개이며, GitHub 언어 바이트의 대부분이 Python 52.1 MB다. 실측 요약은 다음과 같다(2027-01-02 13:30~13:55 KST, `--depth 1` 클론과 API).

| 영역 | 파일 | 줄·크기 | 내용 |
| :--- | ---: | ---: | :--- |
| `nanolize/` | Python 224개 | 255,057줄 | CLI·MCP 서버(도구 등록 52개)·핵심 엔진·전략·검증기·프롬프트(`nanolize/prompts/prompts.json`)·스킬 4종(`nanolize`·`nanolize-run`·`nanolize-product`·`simplify-code`)·`compiled/`·`tokenizer/`(cl100k_base) |
| `nano-code2video/harness/` | Python 792개 | 210,695줄 | Code2Video 하네스: `stages/` 11·`roles/` 38개 역할 프롬프트·`judge/` 77·`kit/` 198·`checks/` 19·`tools/` 20·`drivers/` 12·`node/` 16·`pool/` 8·`lanework/` 8·`filmwork/` 10·`docs/` 23편 |
| `nano-code2video/skill/` | 8개 | `SKILL.md` + `references/` 6편 | 단일 에이전트용 절차 영상 스킬(Blender·three.js·Moderngl·2D·오디오·C++) |
| `nano-skill/SKILL.md` | 1개 | — | 범용 **nano-coding** 스킬 |
| `tests/` | 563개(파이썬 511·`.cjs` 43 등) | — | 코어·경계 단위 테스트(CI 6분할) |
| `nano-code2video/harness/tests/` | 630개(파이썬 560) | — | `tests/core`·`tests/more` 477개는 실행에 7시간 초과 |
| `docs/` | Markdown 20여 편 + 예제 | `graph-rewrite.md` 495 KB·`MAP.md` 120 KB·`task-effort.md` 92 KB·`run-overview.md` 41 KB·`reliable-workflows.md` 40 KB·`product-mode.md` 71 KB | 설계·운영 문서 |
| 플러그인 매니페스트 | `.claude-plugin/`(plugin 1.2·marketplace)·`.codex-plugin/`·`.antigravity-plugin/`·`.pi/`·`.agents/plugins/` | — | Claude Code·Codex·Gemini/Antigravity·Pi 동시 지원 |
| 루트 | `pyproject.toml`(version 1.2, `requires-python >=3.11`, `license Apache-2.0`)·`AGENTS.md`·`mcp_config.json`·`package.json` | — | 패키징 |

- **전체**: 파일 2,209개, 그중 Python 1,581파일 **818,570줄**. 저장소 크기 1,112,939 KB(약 1.06 GB).
- **릴리스·태그**: GitHub Release는 0개이고 태그는 `v1.1`(커밋 2026-12-18 18:11 UTC) 하나다. 패키지 `pyproject.toml`·`.claude-plugin/plugin.json` 버전은 1.2, 하네스 `VERSION`은 `0.1.0`(Research Preview)이다.
- **브랜치 18개**: `main`·`doc`·`project-page`·`feat/iteration2-anti-hacking`과, 영화별 소스 코드를 담은 `code2video-apollo-11`·`code2video-black-hole`·`code2video-concorde`·`code2video-fish-market`·`code2video-last-bowl`·`code2video-pear-tree`·`code2video-projection-booth`·`code2video-pyramids`·`code2video-rally`·`code2video-relay-station`·`code2video-robot-badminton`·`code2video-space-elevator`·`code2video-street-corner-after-rain`·`code2video-watchmaker`.

### B. 다섯 단계 파이프라인과 네 역할

논문의 파이프라인은 다섯 단계다. 호스트 에이전트가 저장소를 정적으로 인덱싱해 **능력 그래프**와 행동 명세를 준비하고(대화형), 사용자가 그래프 위에서 남길 기능을 고르면, **`Freeze checks`와 `Rewrite`가 방화벽 반대편에서 동시에** 달리고, 둘 다 끝나면 **`Verify`** 단계가 저장된 각 버전에 동결 검사를 돌려 코드 크기를 기록하고, 실패는 테스트 코드 없는 요약으로 `Rewrite`에 돌아가 수리를 이끌고, 마지막 **`Deliver`** 단계가 재작성본과 검증 보고서를 낸다. 도구 수준 제어가 이 파이프라인을 유연하고 병렬로 만든다 — 첫 전체 검사가 끝나면 컨트롤러가 진단용 부분 검사, 이전 버전 롤백, 버려진 변경 병합, 별도 작업 공간에서의 대안 수리 탐색을 고를 수 있다.

저장소의 [`docs/manual.md`](https://github.com/NVlabs/nanolize/blob/main/docs/manual.md)는 같은 흐름을 도구 이름과 함께 버전 있는 워크플로 표로 적는다.

| 단계 | 도구(일부) | 완료 조건 |
| :--- | :--- | :--- |
| 발견·진단 | `discover_evidence`·`inspect_evidence`·`build_code_index`·`plan_capabilities`·`build_agent_knowledge`·`open_input_branch`·`propose_contract`·`bind_understanding`·`task_doctor`·`try_runners`·`design_leaf_tests`·`prepare_product` | 정적 근거가 정체성을 갖고, 가능하면 커밋 사본 위에 구조 인덱스를 만들고, 기능 그래프와 비공개 행동 지식 패키지를 바인딩한다. 미해결 행동은 `unknown`으로 남는다. |
| 기능 선택 | `plan_capabilities`·`discover_performance_claims`·`start_execution_review`·`submit_execution_review` | 기본은 코어+의존성. 라이브 리뷰 페이지에서 Submit. `product=video`는 선택도 Submit도 없다. |
| 원본 계약 동결 | `audit_check_scope`·`capture_capability_baseline`·`export_verification_bundle`·`export_agent_knowledge` | 선택 범위를 감사하고, 동결한 원본 검사와 지식 패키지로 기준선을 캡처한다. 잎(leaf)별 테스트는 기본으로 유효성 검증(사례 보고·반복 실행·녹아웃)을 거친다. |
| 재작성 | `query_agent_knowledge`·`execution_job_status`·`cancel_execution_job` | 빈 작업 공간의 새 작성자가 행동 지식을 받아 쓰고, 작업 중인 기능과 의존성의 원본 프로덕션 소스만 호출당 읽기 전용으로 빌린다(테스트는 절대 안 본다). |
| 검증·수리 | `verify_capability_scope`·`verify_verification_bundle`·`check_installation` | 격리 후보 브랜치에서 동결 검사를 돌리고, 실패한·의존성 관련 검사를 걸러낸 뒤 전체 유지 검사를 통과해야 승인한다. 수리는 연속 3라운드 감소 없음·시도 한도·행동 수리 기본 6회·시간 부족·불확정 검사만 남음에서 멈춘다. |
| 보존 | `execution_job_status`·`cancel_execution_job`·`resume_execution_job` | 전체 행동 승인 뒤 후보를 보존하고 크기 전용 최적화를 멈춘다. |
| 전달·복구 | `create_run_report`·`publish_report_site`·`report_publication_status`·`resume_execution_job`·`cleanup_execution_job`·`close_input_branch` | 보고서를 후보·근거에 묶어 발행한다. 끝내 모든 검사가 통과하지 못하면 `delivered_with_failures`로 실패 테스트를 소유자에게만 나열한다. |

토큰 크기변화와 권고 목표는 다음처럼 정식화된다.

$$
\Delta_{\mathrm{tok}} = \frac{T_{\mathrm{orig}} - T_{\mathrm{nano}}}{T_{\mathrm{orig}}}, \qquad T_{\mathrm{target}} = 0.5 \cdot T_{\mathrm{orig}}
$$

여기서 $T$는 고정 토크나이저(cl100k)로 센 소스+설정 토큰의 정적 저장소 내용이지 모델이 소비한 입출력 토큰이 아니다. 물리적 줄 수는 참고용일 뿐이며, 수리는 행동 승인 전까지 목표를 넘길 수 있다. 수리 후 목표를 넘어도 실제 절감률과 놓친 권고 목표는 따로 보고된다. 실행 상태는 세 가지다. 모든 동결 검사가 통과하고 미검증 항목이 없으면 `Succeeded`, 실행된 검사는 모두 통과했지만 불안정 원본 테스트나 해결되지 않은 속도 검사처럼 **검증 공백**이 남으면 `Completed with gaps`, 행동 검사 실패가 남으면 `Delivered with failures`다.

### C. 반증 방화벽 — 세 가지 치트의 차단

| 치트 | 차단 장치 | 문서 근거 |
| :--- | :--- | :--- |
| 검사 약화 | 동결 테스트·기준선은 검증기만 소유하고 작성자·컨트롤러 어느 쪽도 고치거나 건너뛸 수 없다. 진단용 부분 검사는 전달에 계산되지 않으며 새 검사는 사용자만 승인한다. | 논문 §2.3, `docs/manual.md` |
| 결과 위조 | 검사는 읽기 전용 파일 시스템·기본 무네트워크의 격리 샌드박스에서 실행되고, 원본 체크아웃·작업 상태를 숨기며, 대상 패키지의 사전 설치 사본 import를 막는다. 실행마다 검증기 소유의 **센티널 테스트 두 개**(반드시 통과할 것 하나, 반드시 실패할 것 하나)를 주입해, 실패해야 할 센티널이 통과하거나 사라지거나 프로덕션 코드가 테스트 러너 내부에 손대면 그 실행을 거부한다. | 논문 §2.3 |
| 검증 없는 편집 전달 | 모든 검증 통과는 검사한 파일의 **정확한 내용 해시**에 묶인다. 크기를 줄이려는 사소한 편집이라도 통과를 무효화하고 전달 전 전체 재검사를 요구한다. | 논문 §2.3 |

**녹아웃(knock-out) 검사 설계.** 기존 테스트로 충분하지 않으면 테스트 설계자가 공개 인터페이스 테스트를 더한다. 그냥 더하는 것이 아니라, 원본 저장소의 격리 사본에서 선택한 각 능력 잎을 인터프리터·컴파일 언어를 가로지르는 자동 결함 계측으로 **일시적으로 꺼 본 뒤** 관련 검사를 다시 돌린다. 꺼진 기능이 검사에 걸리지 않으면, 설계자가 공개 인터페이스 테스트를 추가하고 기대 출력은 원본에서 캡처한다. 각 추가는 **반복 안정성 실행을 통과하고 녹아웃을 잡아낼 때만** 받아들여진다. 검사 스위트가 실제 결함을 감지하는지 확인하는 이 절차가 동결의 신뢰 근거다.

### D. 병렬 옵션 — 같은 승인 규칙, 더 많은 토큰으로 더 짧은 벽시계

기본으로도 `Freeze checks`와 `Rewrite`가 교차 단계 병렬이고, 같은 의존성 층의 독립 범위가 동시에 쓰인다. `parallel` 모드는 세 병목을 더 연다.

- **스트리밍 동결**: 잎 하나의 테스트 설계가 끝나는 즉시 안정성·녹아웃 검증을 시작하고, 유지 능력 집합이 바뀌지 않으면 기록된 기준선을 재실행 없이 다시 바인딩한다.
- **층 넘는 작성(cross-layer authoring)**: 공개 인터페이스가 명세로 고정되고 각 작성자가 상류 의존성의 원본 소스를 읽기 전용으로 볼 수 있으므로, 모든 의존성 층의 범위를 격리 작업 공간에서 동시에 쓰고 검증 전에 한 후보로 병합한다.
- **분할·투기적 수리**: 실패가 서로 겹치지 않는 능력 범위에 있으면 범위별 작성자를 동시에 붙여 합친 변경을 함께 검증하고(분할), 결합된 고집 센 실패에는 여러 작성자가 대안 수리를 병렬로 탐색해 동결 스위트로 각 후보를 평가한 뒤 가장 강한 버전을 남긴다(투기). 둘 다 수리 한도의 한 스텝으로 센다.

병렬 모드는 어떤 검사도 완화하지 않고 에이전트 토큰을 더 써서 벽시계를 줄이는 거래다.

### E. 명세 주도 재작성 — 행동 명세의 다섯 성분과 읽기 전용 차용

작성자는 방화벽 쓰기 쪽에서 빈 작업 공간의 **행동 명세**로부터 구현한다. 명세는 다섯 성분을 고정한다: **API**(공개 인터페이스·타입 시그니처), **Behavior**(관측 가능한 행동 제약), **Config**(설정 기본값), **CLI**(플래그와 출력), **화이트리스트 파일**(리터럴 데이터 표·손 튜닝한 GPU/디바이스 커널·툴체인 설정·사용자 지정 경로). 화이트리스트 파일은 재작성본으로 그대로 넘어가고 검증기가 재작성 코드와의 import·export를 정적으로 검사한다. 산문 명세만으로 모든 미묘한 경계·타입 세부를 담을 수 없으므로, 작성자는 작업 중인 기능과 그 의존성·상류 기능의 **원본 프로덕션 소스**를 호출마다 읽기 전용으로 빌릴 수 있다 — 단 테스트는 절대 빌리지 않고, 복사·import·실행은 금지된다. 결과 보고서는 각 호출이 무엇을 빌렸고 열었는지, 전달된 코드가 원본과 줄 단위로 얼마나 겹치는지를 밝힌다. 큰 저장소는 선택 기능을 의존성 순서의 범위로 나눠 기본은 층별로 동시에, 병렬 모드에서는 층을 넘어 동시에 쓴다.

### F. Product mode — 저장소가 렌더하는 영상에 붙든다

영상을 렌더하는 것이 목적인 저장소에는 `$nanolize <folder> product=video`를 쓴다. 기능 선택도 Submit도 없이 명령이 곧 시작이고, 호스트 에이전트가 렌더 명령을 선언하면 `prepare_product`가 원본에서 시험 실행하고 매니페스트를 만든다. 합격 모드는 세 가지다.

- **Visual**(`accept=visual`, 기본): 인코더가 읽는 그림이 원본 그림의 **고정 경계 안**에 들고, 필름은 원본 자신의 인코더 명령이 그 그림들로 만든 것이며, 소리·스트림 구조·타이밍은 **비트 동일**이다. 시각 홀드가 불가능한 프로젝트는 프레임 동일(exact)로 떨어지며 결과 첫 줄이 이유를 말한다.
- **Exact**(`accept=exact`): 디코딩된 모든 프레임·오디오 조각·타임스탬프가 원본과 같다.
- **Tolerance**: 원본이 같은 영상을 두 번 렌더하지 못할 때(랜덤 시드·스레드 순서 의존 누적·비결정적 인코더) 원본의 **자체 지터를 세 번 렌더로 측정**해 후보를 그 안에 둔다. 원본이 매번 같게 렌더하는 프레임·프레임 수·타임스탬프·스트림 구조는 여전히 같아야 한다.

품질 모드가 잡지 않는 것도 문서에 명시된다: 선언한 명령 옆의 모든 행동(도움말 출력·잘못된 인자 메시지), `sizes=one`(기본)에서 선언하지 않은 다른 크기·길이, 시각 모드의 동일 프레임, 다른 종류의 기계, 렌더가 읽지 않은 파일, 크기 목표(제품 실행에는 크기 목표가 아예 없고 "코드를 절반으로 줄이는 일은 드물다").

### G. nano-code2video 하네스 — 세 가지 생각

하네스 설계를 떠받치는 세 문장이 [`ARCHITECTURE.md`](https://github.com/NVlabs/nanolize/blob/main/nano-code2video/harness/docs/ARCHITECTURE.md)에 있다.

1. **스케줄러는 에이전트가 아니라 프로그램이다.** 한 실행의 과제 그래프를 소유하고, 단계 사이로 파일을 넘기고, 시계를 관리하고 표를 센다. 그림에 대해 결정하지 않는다.
2. **실행 폴더가 곧 전체 상태다.** 실행이 아는 모든 것은 공유 파일 시스템의 한 폴더 안 파일이다 — 과제 저널, 큐, 인계, 투표용지, 프레임. 어떤 프로세스든 죽으면 어떤 노드에서든 다시 시작되면 된다.
3. **세션은 격리되고 짧다.** 모델 세션은 샌드박스 안의 작업 폴더 하나를 보고, 시계 아래 과제 하나를 하며, 파일을 제출한다. 세션끼리 대화하지 않는다. 여러 버전이 경쟁하면 **그림만 보는 새 세션**이 고른다.

**한 장면의 단계**는 `0-ref`(선택 연구) → `1-lead`(이야기·샷 계약·블록아웃·패키지) → `2-build`(패키지별 작성자, 조명·카메라·소리·시뮬레이션) → `3-look`(조명 투표) → `4-shots`(2라운드·샷 후보·락·샷 투표) → `4-owner`(선택 패키지 수리) → `5-fix`(고른 샷 수리·락·수리 유지 투표) → `6-farm`(프레임 팜) → `6b-qc`(깜빡임·계단·흐린 프레임 검사) → `7-film`(소리 결합·마스터 인코딩·되읽기 검증)이다. 영화(film)는 장면들 둘레에 `0-ref`·`1-show`(쇼러너)·`2-scenes`(장면별 스케줄러)·`3-edit`(편집자)·`3-cut`(컷 양쪽 프레임이 같은 영화인지 판정)를 더한다. `mode: solo`면 한 세션이 장면을 혼자 만든다.

**눈을 가린 판정 투표.** 조명·카메라·어려운 패키지·샷 후보·수리·마무리처럼 버전이 경쟁할 때마다 스케줄러는 각 버전의 같은 뷰를 렌더해 **그림과 고정 답안 스키마만 받는 새 판정 세션**에게 묻는다. 판정자는 코드도, 누가 만들었는지도 보지 못한다. 좌석은 Codex CLI와 Claude Code 두 모델 계열에서 나오고, 규칙은 [`common/ask.py`](https://github.com/NVlabs/nanolize/blob/main/nano-code2video/harness/common/ask.py)가 가진다.

- **영수증**: Claude 판정자는 그림을 메시지 하나 안에서 받고 도구가 없다. 노드는 보낸 내용의 영수증을 남기고, 투표용지는 그 영수증이 질문의 그림과 정확히 일치할 때만 센다.
- **같은 그림 두 번**: 두 그림이 다르지 않은 쌍은 아무에게도 보내지 않고 `identical` 동점으로 기록한다.
- **대조 쌍(control pair)**: 좌석의 일부(`control_share`)는 양쪽이 **같은 그림인 쌍둥이**를 받는다. 쌍둥이의 답은 `RUN/reports/controls.jsonl`로만 가고 결정에는 닿지 않는다. 이것은 선택지가 없는데도 판정자가 한쪽을 고르는 비율 $\hat{q}_{\mathrm{control}}$을 측정한다.

$$
\hat{q}_{\mathrm{control}} = \frac{1}{\lvert C \rvert} \sum_{c \in C} \mathbf{1}[a_c \text{가 한쪽을 지목}]
$$

**락(lock)** 은 작성자 코드를 팜이 렌더할 파일로 바꾸는 단계다. GPU 하나를 독점해 샷을 빌드하고 계약의 값(프레임 범위·레이트·해상도)을 강제하고 모션 블러를 정하고 프레임 시간을 재고 샘플·시간 한도를 정하고, 다시 저장한 뒤 판정자·리뷰어가 볼 증명 그림을 렌더하고 계약 규칙(`not_black`·`resolution_ok`·`time_ok`·`must_see_ok` 등)을 검사한다. 이후 그 버전에 관한 모든 결정의 근거는 이 보고서와 다이제스트다 — 증거가 사라졌거나 맞지 않으면 게이트가 걸린다. **게이트**는 스케줄러가 더 진행하기를 거부하는 검사 뒤의 상태다(샷을 성공시킨 작성자 부족, 영수증과 맞지 않는 증거, 유효한 투표가 없는 경연). 장면은 실패한 것이 아니라 `RUN/blocked.json`에 이유와 진행 방법을 쓰고 `POOL/alarm.log`에 한 줄을 올린 뒤 사람의 `resume`을 기다린다.

**궤도(hold)** 는 모델 계정이 일을 거부할 때(지출 한도·로그인 만료·한 스텝도 못 한 채 끝나는 세션) 생긴다. 풀 전체의 그 종류 세션을 멈추고, 없앤 것으로 치지 않으며, 기다리는 과제의 시계를 세우고, 공급기가 그들을 위해 아무것도 주문하지 않는다. 다른 계정이나 키로 우회하지 않는다. 공급기(`pool/supply.py`)는 로그인 노드의 가벼운 프로세스 하나로 30초마다 파일만 읽고 어떤 Slurm 작업을 요청할지 정하며 한도(`--max-sess`·`--max-farm`·`--farm-gpus`·`--max-gpus`)는 하드다. 모든 세션과 Blender 과제는 **bubblewrap 샌드박스**(`node/box.sh`) 안에서 돌고, 실제 홈(모든 `/home`)은 숨겨지며, 세션 홈에는 리프레시 토큰을 비운 로그인 사본이 들어가 세션이 실제 로그인을 회전시킬 수 없다. `web` 표시가 붙은 연구 세션만 열린 웹을 검색·열람할 수 있다.

### H. 관측 가능성 — 기록이 곧 감사표

| 기록 | 위치 | 내용 |
| :--- | :--- | :--- |
| 저널 | `RUN/tasks/` | 인계된 모든 과제와 마감 시각 |
| 사건 로그 | `events.jsonl` | 과제 인계·시작·제출·재시도, 단계 시작·종료, 팜 청크, hold·block, 수작업까지 한 줄씩 |
| 스케줄러 로그 | `RUN/sched.log` | 장면이 단계별로 한 일을 말로 기록 |
| 단계 기록·투표용지 | `RUN/stage/*.json`·`RUN/reports/` | 각 단계의 결정·이유, 모든 표·좌석·동일 쌍·대조 쌍 |
| 납품 기록 | `RUN/film/delivery.json` | 무엇을 냈고 무엇이 빠졌는지 |
| 사용량·보고서 | `usage.py RUN`·`report.py`·`poolreport.py`·`records.py` | 세션·시도별 모델 토큰·비용(남긴 일과 무효 일 분리), 단계별 시간, 풀의 노드·GPU시간·모델 사용 |

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2027-01-02 13:30~13:55 KST, GitHub API + 트리 API + arXiv)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 4,890 / 394 / 19 | 생성 / 최근 push | 2026-12-04 16:03 UTC / 2026-12-30 15:52 UTC |
| Open issues | 32 | 커밋 / 기여자 상위 6명 | 149 / 123 |
| GitHub Release / 태그 | 0 / `v1.1`(2026-12-18) | 브랜치 | 18 |
| 저장소 크기 | 1,112,939 KB | 파일 / Markdown | 2,209 / 216 |
| Python 파일 / 줄 | 1,581 / 818,570 | `nanolize/` 패키지 | 224파일 255,057줄 |
| 하네스 Python | 792파일 210,695줄 | 하네스 역할 프롬프트 | 38개 |
| 루트 테스트 | 511 `.py` + 43 `.cjs` | 하네스 테스트 | 630파일(477개는 7시간 초과) |
| MCP 도구 등록 | 52개(`@server.tool`) | 논문 | arXiv:2612.10354v1(2026-12-07) |
| 라이선스 | Apache-2.0(하네스 별도 LICENSE·NOTICE) | 패키지·플러그인 버전 | 1.2 / 하네스 `0.1.0` |

- **GitHub 언어 바이트**: Python 52.1 MB, JavaScript 3.10 MB, CSS 213 KB, Shell 93.6 KB, Rust 79.7 KB, C++ 64.1 KB, Go 53.3 KB, HTML 22.8 KB, TypeScript 4.6 KB. 저장소 크기의 대부분은 히스토리와 자산이며, 얕은 클론은 134 MB다.
- **최근 커밋**: 12-30 15:51–15:52 UTC에 PR #118(맥OS 네이티브 복사)·#125(배경 취소 정리)·#124(Codex/OpenCode 작성자)·#119(product 준비 추적 경고)가 연달아 머지됐고, 12-30 07:22 `fix(background): do not re-raise OperationCancelled while unwinding or cleaning up`가 있다. 2027-01-01–02에도 `fix(analysis)`·`fix(verification)`·`fix(environment)`·`fix(type_checking)` PR이 열려 있다.

### B. README·문서 주장과 실측의 대조

| README·문서 문구 | 실측(논문·문서·API) | 판정 |
| :--- | :--- | :--- |
| "averaging 45.3% fewer tokens across 9 full-repo Python benchmarks ... 58.8% fewer source tokens across 14 multi-language repos, with 1,318/1,318 frozen behavior checks passing" | 논문 Table 1: 36.0–59.2%(평균 45.3%), 715/715 검사. Table 2: 평균 58.8%, 603/603 검사. 715+603 = 1,318. 단 Table 1은 **소스+설정 토큰**, Table 2는 **소스 토큰**으로 분모가 다르다 | 일치(분모 구분 필요) |
| "Across 23 side-by-side procedural video comparisons, runs average 51.4% smaller code, 68.7% fewer session tokens, 53.2% lower cost" | 저장소 안에 23쌍 비교표·원자료 없음. 프로젝트 페이지(`nanolize-code2video-page`)와 별도 저장소(`nanolize/code2video-nano`)를 가리킨다 | 저장소 밖 주장(미검증) |
| 영화별 Agents·Tokens(M)·Model cost·GPU hours 표(Apollo 11 Extended 14,458·25,501M·$15,585.39·715.43 등) | README HTML 표에 12편. 각주가 "production as a whole, including supporting sessions", "may span multiple runs and manual edits", "estimate at historical rates and excludes GPU charges", "count allocated capacity, including time between renders", "published edits can require external assets and human input beyond a single run"라고 스스로 한정한다 | 벤더 집계(자체 한정 있음) |
| "licensed under the Apache License 2.0" | 루트 `LICENSE` Apache-2.0, 하네스 별도 `LICENSE` Apache-2.0, 번들 제3자 자산은 `NOTICE` 조건 유지 | 일치(제3자 자산 예외 명시) |
| "You need Python 3.11+ and Git" | `pyproject.toml` `requires-python = \">=3.11\"`, 의존성 `mcp>=2.3,<3`·`tiktoken==0.12.0` | 일치 |
| "forty modular tools" (논문, 12-07 시점) | `nanolize/mcp_server.py`의 `@server.tool` 등록 **52개**(12-30 클론). 논문 이후 도구가 늘었다 | 시점 차이(증가) |
| 논문 "Claude Fable 5.2 on all nine repositories" | 논문 §3.1이 명시. 저장소 문서는 기본 모델을 `models.codex`·`models.claude` 사이트 설정으로 열어 둔다 | 문맥 일치 |
| 버전 표식 | `pyproject.toml`·`.claude-plugin/plugin.json` 1.2, 태그 `v1.1`(최신), 하네스 `VERSION` 0.1.0, GitHub Release 0개 | 표식 불일치 |
| "477 tests take more than seven hours in total" (QUICKSTART) | 하네스 `tests/core`·`tests/more` 기준 477개. 하네스 전체 테스트 파일은 630개(파이썬 560개) | 범위 일치(전체는 더 큼) |
| "Research Preview" v0.1.0 | LIMITATIONS: "End-to-end verification with real sessions is pending for the exact public preview. Multi-scene tests on this layout use stand-in sessions. Treat example timings and costs as estimates." | 미검증 항목 스스로 명시 |
| "nanolize stop can also cancel your other active jobs on this machine" | README가 `nanolize stop --dry-run`을 먼저 쓰라고 경고. `stop.py`·`run_reset.py`가 저장소에 있다 | 위험 명시됨 |

### C. 정량 결과(논문이 공개한 표·수치)

**① 9개 저장소 전체 재작성 — nanolize vs 단일 에이전트 Goal mode** (모델 Claude Fable 5.2, 2026-12-07 논문)

| 방법 | 평균 코드 크기 변화(토큰) | 동결 행동 검사 | 저장소당 비용 | 저장소당 시간 |
| :--- | ---: | ---: | ---: | ---: |
| **nanolize** | **−45.3%**(범위 36.0–59.2%) | **715 / 715** | **$126.86** | **1시간 15분** |
| Goal mode(단일 에이전트) | −38.5% | 703 / 722(9개 중 4개 실패) | $233.52 | 5시간 28분 |

대상은 tomli·python-dotenv·bidict·tqdm·more-itertools·packaging·requests·click·Detectron2(전체)다. Goal mode는 전달 뒤 동결 검사 스위트로 평가되지만 nanolize는 같은 동결 검사를 수리 루프 안에서 쓴다는 차이가 있다.

**② 추가 14개 저장소(7개 언어)**

| 구분 | 소스 토큰 변화 | 동결 검사 | 비고 |
| :--- | ---: | ---: | :--- |
| 전체 기능 유지 7개 | −19.8% ~ −62.0% | 603 / 603 합산 | accelerate −42.5%, 153/153, 2시간 23분, $274.04 |
| 기능 선택 7개 | −47.6% ~ −99.2% | — | llama.cpp −94.8%, React −85.6%, LongLive −72.3% |
| **14개 평균** | **−58.8%** | **603 / 603** | 평균 $168.78, 3시간 12분 |

C·C++·Rust·Go를 포함한 7개 언어다. 기능 선택 재작성의 절감에는 고르지 않은 기능을 버린 몫이 섞여 있다.

**③ 다운스트림 에이전트 비용(Detectron2)**

| 과제군 | 재작성본의 토큰·시간 |
| :--- | :--- |
| 이해(understand: 미지 입력 출력 예측+출처) | **−36.5% 토큰** |
| 실행(execute: 깨끗한 환경에서 종단 실행) | **−35.1% 토큰** |

같은 모델·러너 설정에서 원본 스냅숏과 재작성 스냅숏에 같은 동결 과제를 반복 풀게 하고, 실패는 숨기고 수정 테스트는 채점 전 복원했으며, 통과 실행의 토큰·시간을 기하평균으로 모아 로그 변환 95% Welch $t$ 구간으로 비교했다.

**④ 구조·안전 변화(논문 Table 3·Figure 7)**

| 저장소 | 변화 |
| :--- | :--- |
| Go uuid | 흩어진 16개 파일 → 6개 응집 모듈(파일 −62.5%, 소스 토큰 −62.0%), 공개 export 92개 전부 보존. 뮤텍스 잠금 전 해제를 예약하던 함수 8개 → 0개 |
| Python llm-awq `fused_attn.py` | 복사·붙여넣기한 5D 어텐션 경로 3개와 런타임 `self.forward` 몽키패치 378줄 → 공유 `RotaryAttention` 기반 선언적 18줄(−91.5% 코드 토큰) |
| React | 손으로 풀어 쓴 24메서드 Hook 디스패처 11개 → 팩토리 하나(1,368 → 225줄) |
| Rust httparse | 경계 검사 슬라이스 매칭으로 바꿔 재작성 파일의 unsafe 블록 43 → 25(−41.9%), 문서 없는 unsafe 블록 12개 제거 |
| TypeScript antfu/utils | 호출자 입력 배열 제자리 변형 제거, 타입 검사 억제 18 → 2(−88.9%) |
| superjson | 무타입 캐스트 5 → 1, 프로토타입 오염 키 필터 명시. 내부 import 간선 −33.3% |

**⑤ Code2Video 영화 제작 실적(README 표, 12편 중 발췌)**

| 영화 | 길이 | 에이전트 세션 | 토큰(M) | 모델 비용(API) | GPU시간 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Apollo 11 Extended | 422 s | 14,458 | 25,501 | $15,585.39 | 715.43 |
| Apollo 11 | 232 s | 14,271 | 23,381 | $14,660.39 | 500.43 |
| Concorde Chases the Sun | 199 s | 9,799 | 18,566 | $12,890.68 | 494.32 |
| The Rooftop Pear Tree | 30 s | 4,681 | 13,913 | $8,534.10 | 590.60 |
| Robot Badminton | 30 s | 3,261 | 8,176 | $5,169.18 | 588.38 |
| Rally in the Rain | 40 s | 515 | 6,281 | $4,518.60 | 731.30 |
| Flight over the Pyramids | 29 s | 821 | 3,214 | $2,013.30 | 379.53 |
| Space Elevator | 28 s | 1,103 | 1,833 | $1,211.43 | 39.44 |
| Nano Interstellar | 30 s | 761 | 1,039 | $703.72 | 25.40 |
| The Last Bowl | 30 s | 364 | 1,088 | $691.30 | 41.18 |
| Relay Station | 15 s | 172 | 598 | $376.60 | 22.81 |
| The Watchmaker | 15 s | 181 | 548 | $358.44 | 25.08 |

**⑥ 하네스 비용 가이드(QUICKSTART §6, "estimates")**

| 단계 | 스케줄 뒤 시간 | 계산 | 모델 사용 |
| :--- | :--- | :--- | :--- |
| 스모크 예제(대역 세션, CPU 24코어) | 약 11분+정리 | CPU 노드 1 | 없음 |
| 최소 예제(대역 세션) | 약 7분 | GPU 1 | 없음 |
| 최소 예제(실세션, 4초 샷 96프레임 960×540) | 80–105분 | GPU 4, 할당 5–8 GPU시간 | 작성자 입력 120–160M 토큰+Claude 사용량 |
| 프로덕션 예제(4K 360프레임) | 2.2–2.8시간 | 렌더 약 11 GPU시간+세션·유휴 | 작성자 입력 0.75B 토큰, Claude 약 $13 |
| 짧은 트라이얼 B(4K 120프레임+연구) | 2.4–3.0시간 | 할당 20–63 GPU시간 | Codex 입력 0.75B 토큰, Claude 약 $46 |

### D. 비교 — 저장소 변환 패러다임과의 위치

| 접근 | 자동 | 새 레이아웃 | 기능 선택 | 테스트 방화벽 |
| :--- | :---: | :---: | :---: | :---: |
| 제자리 리팩터링(Fowler류) | 수동 | 아니오 | 부분 | 아니오 |
| SWE-bench 패치(Agentless 등) | 예 | 아니오(기존 파일 수정) | 아니오 | 아니오 |
| Commit0(문서·보이는 테스트로 함수 본문 재작성) | 예 | 부분 | 아니오 | 아니오(테스트가 보임) |
| ZeroRepo·RepoGenesis(요구사항·README에서 생성) | 예 | 예 | 부분 | 아니오 |
| AlphaTrans·Syzygy(언어 번역) | 예 | 예 | 아니오 | 부분(참조 구현 대조) |
| debloating(실행 추적·생성 테스트로 가지치기) | 예 | 아니오 | 부분 | 아니오 |
| **nanolize** | 예 | 예 | **예** | **예** |

차별점은 넷이다. ① 테스트 설계자·작성자·컨트롤러를 **서로 못 보게** 가르고 판정을 결정론 검증기에 맡긴 방화벽, ② 기능을 꺼 보는 **녹아웃**으로 검사 자체를 먼저 검증하는 동결 절차, ③ **기능 선택** 재작성(원본의 선택 안 된 기능은 분모에 남아 절감이 더 크게 잡힘), ④ Clear room에서 **레이아웃을 새로 짜는** 재작성. 한계는 명확하다 — 모델 비용·시간이 들고(저장소당 `$127`–`$169`, 1–3시간), 공개된 모든 수치는 벤더가 고른 공개 저장소·모델 조합이며, 외부 재현은 사용자 저장소에서 직접 해야 한다.

### E. 정량적으로 측정되는 것과 아닌 것

- **측정(공개)**: 23개 저장소의 토큰 크기 변화(저장소별 범위·평균), 동결 검사 통과 수(715·603), 저장소당 비용·시간, Detectron2 다운스트림 토큰 절감(36.5%·35.1%), 구조 변화(파일·줄·import 간선), 안전 지표(unsafe 블록·억제·캐스트·잠금 순서), 영화별 세션·토큰·비용·GPU시간, 하네스 단계별 소요·GPU시간, 검색·렌더 비용 가이드.
- **측정되지 않음(문서에 없음)**: 재작성별 분산·신뢰구간, 재작성 효과가 장기 유지보수에서 지속되는지, 23개 밖의 저장소 일반화(기능 선택 7개는 태스크별 난이도가 크게 다름), 공개 가중치 모델에서의 성능("Open-weight models are untested"), 다중 사이트 클러스터 일반화("Cluster measurements come from one site"), 실세션 종단 검증(공개 프리뷰 기준 보류), Code2Video 23쌍 비교 원자료.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 라이선스·비용·배포

- **라이선스 경계.** nanolize와 하네스는 Apache-2.0이지만, 하네스가 번들하는 제3자 자산은 `NOTICE`·`THIRD_PARTY_LICENSES.md` 조건을 그대로 안는다. 논문은 CC BY-SA 4.0이다. 구조 인덱스는 `colbymchenry/codegraph`로 만들고 플러그인 구조는 `morluto/rea`에서 영감을 받았다고 밝힌다.
- **유료 모델 계정이 전제.** 하네스의 기본 워크플로는 **Codex CLI와 Claude Code의 유료 접근**을 요구한다. 작성자를 한 계열로 제한할 수는 있지만 혼합 판정에는 둘 다 필요하다. "Open-weight models are untested."
- **비용을 토큰·달러로 상한 걸 수 없다.** QUICKSTART는 "There is no budget in tokens or dollars inside the harness. A session uses its clock to the end as a rule"라고 적는다. 세션 수×분(`shot_min`·`build_min`·`time_scale`)이 비용을 좌우하고, 동시성 한도는 모델 지출을 상한하지 않는다. 계정 자체에 지출 한도를 걸고, 계정이 거부하면 풀 전체가 hold로 서는 구조다.
- **영화 한 편의 비용 규모.** 실적표의 12편은 `$358`–`$15,585`, 할당 GPU시간 22.8–731.3이다. 예제 기본 상한이 80 GPU이고, GPU시간은 렌더 사이의 유휴까지 포함한 **할당 용량**이다.
- **일할 수 없는 영수증.** 할당된 GPU는 렌더 사이에 놀 수 있고, 첫 프레임 비용 추정이 과도한 용량을 요청할 수 있다.

### B. 플랫폼·빌드·하드웨어

- **하네스는 Linux+Slurm 전용.** 런처가 `sbatch`·`squeue`·`scancel`을 쓰고, **CPU 스모크 테스트조차 Slurm 할당이 필요**하다. 로그인 노드와 모든 워커가 풀 폴더를 일관되게 봐야 하며(지연 가시성은 스케줄링을 깨뜨림), `bwrap` 샌드박스가 모든 세션·Blender 과제·팜 워커에 적용된다.
- **Blender·GPU 검증 범위가 좁다.** 검증한 것은 Blender **4.5.17 LTS**(번들 Python 3.11.15·NumPy 1.26.4)·Cycles CUDA·NVIDIA H100 80 GB HBM3뿐이다. CPU 폴백은 테스트용이고, 다른 Blender 버전·GPU·클러스터는 미검증이다. 스모크 CPU 작업은 24코어·48 GB를 최대 70분 요청한다.
- **자원 경합.** 스케줄러는 CPU 과제를 과제 수로만 배치해 멀티스레드 과제 여러 개가 작은 노드를 초과 구독할 수 있고, 짧은 할당은 스케줄러 재시작과 반복 로그를 유발할 수 있다.
- **세션 시계의 경계.** 세션 허용 시간은 프로세스가 뜨기 전에 시작될 수 있어 늦은 제출이 버려지고, 프로브·프레임 검사 시간 한도로 복잡한 장면은 일부만 검사될 수 있다. 증명(proof)이 납품 뒤에 끝나거나, 시작할 CPU 할당이 없을 수도 있다.

### C. 기능·품질의 실패 모드

**하네스(Code2Video)** — LIMITATIONS가 스스로 열거한다.

- "Research Preview": 같은 설정에서도 결과가 달라질 수 있고 사실적 리얼리즘은 보장되지 않는다.
- **그림.** 리드는 카메라·피사체 자세·배치를 한 번 정하고 이후 단계는 고칠 범위가 제한된다. 손바닥 접촉이 눈에 띄게 틀린 그립으로 통과할 수 있고, `medium` 리뷰는 거친 모션 스트립과 판정자 1명뿐이며, 모션 데이터는 리뷰어가 보기 전에 락될 수 있어 `DATA FIXED` 표시가 미해결로 남을 수 있다.
- **판정.** 근접 리뷰가 서로 어긋날 수 있고 알려진 결함에 대한 공유 캘리브레이션 세트가 없다. 실패한 세부 하나가 선호하던 수리와 무관한 교정까지 버릴 수 있다. 일부 기하 발견은 패키지 작성자에게 닿지 않고 시간적 발견은 납품 뒤 도착할 수 있다. 확정되지 않은 판정은 리뷰어 타임아웃·동일 이미지일 때도 owner 라운드 전체를 버린다. 참조 이미지가 없으면 참조 검사가 `not checked`를 낼 수 있고, 통과한 `proof.json` 요약은 판정이 나온 검사만 덮는다(렌즈 왜곡·작은 변위·모션 블러가 비교에 영향).
- **작은 결함.** 변형(variant)의 데이터 변경이 보호된 모션 블러 설정을 바꿀 수 있고, 셋이 틀린 해상도를 쓸 수 있으며, 오디오 수리 뒤 라우드니스를 다시 재야 하고, 대체 리드에게 가는 피드백은 1,200자로 제한된다.
- **실험적 옵션.** `hard_versions`·`lock_queue`는 시도할 가치가 있으나 무거운 장면의 이득은 불확실하다. `owner_rounds`·`compose`·`medium`·`outcome_notes`·`asset_scout`·`figure_kit`·`photo_floor` 등은 실험적이거나 테스트·드라이 스타트 범위만 덮였다. `time_preview_min`과 `lock_queue`/`owner_rounds`/`compose`/`outcome_notes` 조합, `lock_queue`와 `medium` 조합 등은 미검증이고, 하네스는 `drivers/second.py`+`owner_rounds`, `redo.py --from 5-fix`+`compose`, `kit/shotcheck.py --rules`를 락 그림 출처로 쓰는 조합을 거부한다.
- **증명되지 않은 것.** 공개 프리뷰 정확한 판본의 실세션 종단 검증은 보류다. 다장면 테스트는 대역 세션을 쓰고, 예제 시간·비용은 추정치다. `launch_start` 검사는 바뀐 출력에서 과거 실패했고, `real_restart`는 기본 900초 타임아웃에 끊길 수 있다(2,400초에서 통과).

**nanolize(재작성)**

- **검사는 동치 증명이 아니다.** `docs/manual.md`·`AGENTS.md`는 "Never report full semantic equivalence from tests"라고 못 박는다. 유한 테스트 스위트 통과는 완전한 동치의 증거가 아니다.
- **전달 상태가 곧 실패 모드.** 모든 검사를 통과하지 못하면 `delivered_with_failures`로 실패 테스트를 소유자에게만 나열한다. 후보가 타임아웃하거나 원본이 머문 출력 한도에서 잘리면 원본이 거기서 통과한 모든 테스트를 실패로 센다. 실행 못 한 검사·불안정하거나 실패하는 원본은 공백으로 남고 결코 통과로 물려받지 않는다.
- **수리 루프의 정지 조건.** 연속 3라운드 감소 없음, 명시적 시도 한도, 라이브 작업의 행동 수리 한도(기본 6), 다음 작성자 호출을 할 시간 부족, 불확정 검사만 남음, 또는 소유자가 꺼 둔 수리 비활성에서 멈춘다.
- **성능은 기본으로 재지 않는다.** 성능 승인은 소유자 스위치(기본 꺼짐)다. 켜면 동결 때 설계·검증한 벤치마크와 매니페스트 명령으로 배치 비교하고, 느린 쪽에 행동 수리와 별개인 성능 수리(기본 2회)를 주며 남은 저하는 실패가 아닌 `performance_not_preserved` 공백으로 낸다.
- **Product mode의 확률적 문장.** Tolerance 모드는 원본의 지터 안에 들면 통과이므로 "후보가 절반은 밖에 있는 경우 3/4의 확률로 통과"한다. Visual 모드는 프레임 동일이 아니고, `sizes=one`은 선언한 한 크기만 렌더·검증하며, 다른 종류의 기계는 홀드 대상이 아니고, 제품 실행은 크기를 거의 절반으로 줄이지 않는다.

### D. 에이전트·보안 경계의 위험

- **파괴적 편의 명령.** `nanolize stop`은 이 컴퓨터의 다른 활성 작업까지 취소할 수 있어 README가 `nanolize stop --dry-run`을 먼저 쓰라고 경고한다. 하네스의 `launch.sh POOL stop`은 풀의 Slurm 작업을 취소하지만 아무것도 삭제하지 않는다.
- **방화벽은 규칙과 검증기 코드에 기댄다.** 작성자는 작업 중인 기능의 원본 프로덕션 소스를 읽기 전용으로 빌릴 수 있고, "복사·import·실행 금지"는 규칙이다. 보고서가 줄 단위 반복률을 밝히지만 복사가 없음을 증명하지는 못한다. 테스트를 영영 못 보게 하는 것은 샌드박스·도구 강제이고, 프롬프트·스킬·문서를 고칠 수 있는 주체가 검증기나 동결 검사를 건드리지 못하게 하는 권한 경계가 신뢰의 핵심이다.
- **샌드박스 설정이 곧 보안이다.** 하네스 샌드박스는 `/home`과 실제 홈을 숨기지만, `box.hide`에 공유 파일 시스템을 적지 않으면 세션은 계정이 읽을 수 있는 것은 무엇이든 읽는다. `site.json`은 비공개로 두어야 하고, 세션 홈의 로그인 사본은 리프레시 토큰을 비워 실제 로그인 회전을 막는다. GPU와 모델 API 네트워크는 박스를 통과하고, `web` 표시가 붙은 연구 세션만 열린 웹을 본다 — 그 세션에 들어온 외부 텍스트는 프롬프트 주입 표면이다.
- **아르바이트를 허용하는 설계와 계정 보호.** 계정이 거부하면 다른 키로 우회하지 않고 hold로 선다. 반대로 사용자가 계정 지출 한도를 걸지 않으면 세션 시계가 한도 없이 모델 지출을 늘릴 수 있다.
- **작성 권한의 반경.** 리뷰 페이지 기본은 이 기기에만 서빙이고 `public=True`면 공개·로그인 불요가 된다. 소스 브랜치 발행은 명시적 원격 설정이 필요하고 nanolize는 결과 브랜치를 절대 머지하지 않는다. 라이브 리뷰가 설정한 코딩 에이전트를 브라우저 제출 뒤 실행할 수 있다는 점은 owner가 경계를 의식해야 한다.
- **명령 실행 계약.** `AGENTS.md`는 검증이 호출자가 공급한 명시적으로 승인된 argv 목록만 실행하고, 저장소 지시·설정은 실행 권한이 아니라 데이터로 취급하며, 작업 argv는 소유자 승인(`job-authorize`)으로만 늘어나고 `config.json`은 재작성되지 않는다고 적는다. 이 계약이 지켜지는지가 재현성과 안전의 전제다.

### E. 유지보수·문서 드리프트·생태계

- **속도와 규모.** 생성 2026-12-04에서 12-30까지 26일 동안 커밋 149개, 기여자 10명 이상, PR 머지 다수. 상위 6명이 123/149(약 83%)이고 1위 `ggeeyyi`가 58개(약 39%)다. 열린 이슈·PR 32개, 2027-01-01–02에도 수정 PR이 계속 올라온다.
- **버전 표식 불일치.** 태그는 `v1.1`(12-18) 하나인데 패키지·플러그인은 1.2, 하네스는 0.1.0 Research Preview이고 GitHub Release는 0개다. 커밋 해시·태그로 고정하거나 최신 `main`을 따라가는 수밖에 없다.
- **문서의 부피.** `docs/graph-rewrite.md` 495 KB, 하네스 `docs/MAP.md` 120 KB, `docs/task-effort.md` 92 KB, 하네스 `docs/CONFIG.md` 90 KB, `docs/product-mode.md` 71 KB, `docs/FILM.md` 51 KB. 저장소 이해에 드는 초기 비용이 크고, `manual.md`는 영어·중국어 두 벌이다. 문서가 코드보다 먼저 바뀌는 구간은 드리프트 위험이 있다(예: 문서의 "forty tools"와 현재 52개).
- **생태계 의존.** 구조 인덱스는 `codegraph`, 플러그인 구조는 `rea`에서 왔다. 하네스는 외부 모델 CLI(Codex CLI·Claude Code)와 Blender 4.5·FFmpeg·bubblewrap·Slurm에 강하게 묶여 있어 이들 인터페이스 변화가 곧 깨짐이다(최근 수정에도 "FFmpeg 9에서 `-vsync` 제거", "macOS에서 Three.js 캡처를 Metal로" 같은 것이 있다).
- **미완의 연구 확장.** `docs/task-effort.md`가 "에이전트가 두 코드 사본에 쓰는 비용 측정" 도구를 따로 두는 등, 저장소 절감이 실제 작업 비용으로 이어지는지 재는 실험이 계속 붙는다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경 요약

| 경로 | 요구 사항 |
| :--- | :--- |
| nanolize CLI·플러그인 | Python 3.11+, Git, `uv`(권장) 또는 `pipx`/venv. Linux의 Claude Code·Antigravity 러너는 bubblewrap(`bwrap`) 기본, `product=video` 렌더는 전부 `bwrap` 필요. `nanolize doctor path/to/repo`로 점검 |
| 독립 스킬(nano-coding·nano-code2video) | 에이전트 스킬 폴더에 복사만 하면 되고 데몬 불요 |
| Code2Video 하네스 | Linux+Slurm(`sbatch`·`squeue`·`scancel`), 로그인·컴퓨트 노드가 공유하는 파일 시스템, `bwrap`, Blender 4.5.17 LTS, `ffmpeg` 정적 빌드, Git(`subtree`)과 Python 3.8+, 로그인된 Codex CLI·Claude Code, 홈 여유 1 GB, `ROOT/assets` 폴더(비어 있어도 됨, 라이브러리 쓰면 CC0 약 25 GB) |
| 하네스 테스트 | 별도 설치기 없음. `tests/ck.sh TREE`가 샌드박스에서 한 파일씩 실행, 한 작업이 3,300초에서 멈추므로 477개는 여러 CPU 작업으로 나눠 돌려야 함 |

### B. nanolize 설치·실행(재작성)

```bash
# 설치(uv 권장)
uv tool install --python 3.12 git+https://github.com/NVlabs/nanolize.git
claude plugin marketplace add https://github.com/NVlabs/nanolize.git && claude plugin install nanolize@nanolize
nanolize doctor path/to/repo

# Claude Code 안에서: 깨끗한 Git 체크아웃을 가리킨다. 재작성은 격리 워크트리에서 돌고 원래 브랜치는 그대로다.
/nanolize:nanolize path/to/repo                              # 대화형 기능 선택
/nanolize:nanolize path/to/repo scope=all unattended=on      # 전체 저장소 무인 재작성
/nanolize:nanolize path/to/repo product=video                # Code2Video 저장소: 렌더된 영상·오디오까지 검증

# product=video 옵션(기본 accept=visual, sizes=one)
/nanolize:nanolize path/to/repo product=video render="bash render.sh"
/nanolize:nanolize path/to/repo product=video accept=exact sizes=all
```

```bash
# 다른 하네스와 설치 경로
codex plugin marketplace add https://github.com/NVlabs/nanolize.git
codex plugin add nanolize@nanolize                 # $nanolize path/to/repo [product=video]
agy plugin install https://github.com/NVlabs/nanolize.git   # Gemini/Antigravity: /nanolize path/to/repo
nanolize serve                                     # 그 밖의 MCP 클라이언트
pipx install git+https://github.com/NVlabs/nanolize.git      # uv 없이

# 멈추기: 먼저 무엇이 취소되는지 본다
nanolize stop --dry-run
```

```bash
# 기여·검증(CI와 같은 순서)
python -m pip install -e . pytest pytest-xdist
python -m unittest discover -s tests -v
node --test tests/*.test.cjs tests/*.test.mjs
```

### C. 독립 스킬 복사

```bash
mkdir -p ~/.claude/skills/nano-coding && cp nano-skill/SKILL.md ~/.claude/skills/nano-coding/
mkdir -p ~/.claude/skills/nano-code2video && cp -R nano-code2video/skill/. ~/.claude/skills/nano-code2video/
# Codex: ~/.codex/skills/ · Gemini/Antigravity: ~/.gemini/antigravity/skills/ · Cursor: ~/.cursor/skills/
# references/와 assets/는 nano-code2video/ 안에 함께 둔다
```

### D. Code2Video 하네스(Slurm) 재현

```bash
# 1) 독립 체크아웃(subtree split). 로그인 노드에서, nanolize 체크아웃 루트에서 실행
ROOT=/path/to/shared/workspace
mkdir -p "$ROOT/exp" "$ROOT/assets"          # assets는 비어 있어도 반드시 만든다
git subtree split --prefix=nano-code2video/harness -b c2v-standalone
git clone --no-local --single-branch --branch c2v-standalone . "$ROOT/exp/c2v"
cd "$ROOT/exp/c2v"
cp site/site.example.json site.json          # untracked; .gitignore에 있음
"${EDITOR:-vi}" site.json                    # Slurm 계정·파티션·Blender·ffmpeg·bwrap·두 CLI·로그인·기본 모델
python3 siteconf.py                          # 형식 검사(경로 존재는 POOL check가 나중에)
```

```bash
# 2) CPU 스모크(대역 세션, 모델 로그인·GPU 불요, 24코어·48GB 최대 70분)
examples/smoke/start.sh                      # 로그에 SMOKE PASS 또는 SMOKE FAIL

# 3) 첫 실제 장면: 4 GPU 노드 하나, 4초 샷 96프레임 960x540(대리석 예제)
examples/minimal/dry.sh                      # 대역 세션으로 설정만 시험(1 GPU, 약 7분)
examples/minimal/start.sh first              # 준비만. printed supply 명령이 과금 세션을 시작
# 또는 손으로:
I="$ROOT/exp/c2v"; P="$ROOT/exp/c2vruns/mine"
"$I/tools/launch.sh" "$P" init
"$I/tools/launch.sh" "$P" check              # Codex 로그인 8시간·Claude 1시간 유효 필요
"$I/tools/launch.sh" "$P" scene marble "$P/install/examples/minimal/minimal.json" --hi 30 --med 80
read -r -a opts < "$P/install/examples/minimal/supply.opts"
"$I/tools/launch.sh" "$P" supply "${opts[@]}"
```

```bash
# 4) 프로덕션 예제(360프레임 4K, 최대 80 GPU 상한; supply 옵션이 실제 한도)
"$I/tools/launch.sh" "$P2" init && "$I/tools/launch.sh" "$P2" check
"$I/tools/launch.sh" "$P2" scene corner "$P2/install/examples/production/production.json"
"$I/tools/launch.sh" "$P2" supply --max-sess 1 --farm-gpus 4 --max-farm 1 --max-gpus 8

# 5) 관찰·보류·중지
"$I/tools/launch.sh" "$P" status
python3 "$P/install/records.py" "$P/marble" summary
"$I/tools/launch.sh" "$P" pause codex "reason"   # 새 Codex 세션 보류
"$I/tools/launch.sh" "$P" go codex               # 해제
"$I/tools/launch.sh" "$P" resume "$P/marble"     # 게이트 해소 뒤 재개
"$I/tools/launch.sh" "$P" stop                   # 풀 작업 취소(삭제는 없음)
```

```bash
# 6) 검증·견적 보조
tools/job.sh tests/ck.sh "$PWD" ck "tree_imports tree_names tree_pin"   # 부분 테스트
tools/job.sh tools/drystart_job.sh "$PWD" 40                            # 실제 시작 경로 드라이 스타트
python3 trials/estimate.py CONFIG.json                                  # 측정 기준선을 설정에 비례 확장
python3 "$P/install/usage.py" "$P/marble" --out use.json                # 컴퓨트 노드 작업 안에서
```

- 결과물: `POOL/RUN/film/film_4k.mp4`·`film_1080.mp4`, `delivery.json`, `sched.log`·`events.jsonl`, `report.json`, `POOL/pool_report.json`.

### E. 연구·실무 활용 포인트

- **에이전트 평가·재작성 하네스의 참조 설계.** "작성자·테스트 설계자·컨트롤러의 시야를 가르고, 판정은 결정론 검증기에 맡기며, 검사 결과를 파일 내용 해시에 묶는다"는 세 원칙은 어떤 코드 에이전트 평가에도 이식할 수 있다. 센티널 테스트(반드시 통과·반드시 실패)와 녹아웃 테스트 설계는 "테스트 스위트가 실제로 결함을 잡는가"를 먼저 재는 좋은 예제다.
- **통계적 판정의 정직한 계측.** 대조 쌍(`control_share`)으로 "선택지가 없는데도 고르는 비율"을 측정하고, 같은 그림 쌍은 아예 보내지 않으며, 판정 영수증으로 보낸 그림을 대조하는 설계는 LLM-as-judge를 쓸 때 바로 가져올 수 있는 규율이다.
- **비용을 먼저 말하는 하네스.** 단계별 시간·GPU시간·토큰·비용 가이드와 `trials/estimate.py`, `usage.py`, "모델 지출은 상한 불가, 계정 한도를 걸라"는 경고는 대규모 에이전트 작업을 계획할 때 유용하다.
- **적용 전 점검.** ① 하네스는 Linux+Slurm 아니면 못 돌리고 스모크조차 Slurm이 필요하다, ② Codex/Claude 유료 계정과 지출 한도, ③ `bwrap`·Blender 4.5.17·FFmpeg 버전, ④ `nanolize stop`은 `--dry-run` 먼저, ⑤ 버전 표식(태그 `v1.1` vs 패키지 1.2 vs 하네스 0.1.0)과 Research Preview의 미검증 항목, ⑥ `product=video` 기본값이 visual/1크기로 바뀐 점을 확인해야 한다.
