# ♻️ Harness²: 열린 세계를 위한 재귀적 에이전트 하네싱 — 정답 없는 대조적 Propose–Probe–Compose, 개선 하네스 라이브러리와 정량 검증, arXiv:2610.14224

- **Repository**: [google-research/harness2](https://github.com/google-research/harness2)
- **Stars**: ⭐ 31,082 (forks 3,088, watchers 137, open issues 233, created 2026-10-06 21:48 UTC, last push **2026-11-02 02:17 UTC**, 기본 브랜치 `main`, 최근 커밋 `6868817` "fix(jobbench): note in the trajectory when a rollout exits non-zero (#122)"(2026-11-02 02:17 UTC), 릴리스·태그 0개, GitHub 언어 Python, Apache-2.0, 저장소 트리 140개 blob·43개 디렉터리·약 8.09 MB, 저장소 전체 72개 `.py`(그중 `harness2` 패키지 39개·약 13,062줄), 테스트 15파일·70개 테스트 함수·2,738줄, 저장소 크기 7,254 KB; 2026-12-21 13:0x KST 조회). 홈페이지는 [harness2.github.io](https://harness2.github.io).
- **Category**: `Harness` / Recursive Agent Harnessing, Test-Time Harness Optimization, Agent Self-Improvement
- **Project**: Google Cloud AI Research와 Northwestern University 공동 연구(Ruiyao Xu, Yanfei Chen, Zhongying CuiZhu, Bhavana Dalvi Mishra, Yifei Ming, Han Yu, Rujun Han, Chen-Yu Lee, Tomas Pfister). 논문 **Harness²: Recursive Agent Harnessing for an Open World**([arXiv:2610.14224](https://arxiv.org/abs/2610.14224), v1 2026-10-09, cs.AI·cs.CL·cs.LG, CC BY 4.0). README는 공식 지원 Google 제품이 아니며 Google OSS Vulnerability Rewards Program 대상이 아니라고 명시한다.
- **License / Runtime**: **Apache-2.0**(코드·문서). `third_party/`의 파생 러너·패치·라이선스 고지는 업스트림을 따르며 JobBench `job-bench-eval` Apache-2.0, Harvey LAB MIT, Tencent `workbuddy-bench` 커스텀 라이선스(EU 지역 사용 제한 포함), `opencode` MIT다. Python `>=3.12,<3.14`(`pyproject.toml` 버전 `0.1.0`), 벤치마크 실행은 Linux 전제. 선택 extras는 `render`(`openpyxl>=3.1,<4`, `python-pptx>=1,<2`), `bridge`(`litellm[proxy]==1.95.0`, `fastapi==0.139.2`, `google-auth==2.56.3`)다. 외부에는 Node.js 20+, Google Cloud CLI(Vertex AI ADC), Docker(WorkBuddy-Bench), Pandoc·Poppler(LAB)가 필요하고, 핀 고정된 Bun 1.3.11(OpenCode)과 Codex `0.144.6`을 쓴다. 업스트림 핀은 `job-bench-eval` `fa03a17f…`, `workbuddy-bench` `b516950b…`, `harvey-labs` `b58a28ae…`, `opencode` `23fb5e05…`다.
- **Key Themes**: 파일로 마운트되는 8개 편집 가능 하네스 컴포넌트, 태스크 수준 재귀(대조적 Propose–Probe–Compose)와 하네싱 수준 재귀(개선 하네스 라이브러리), 병렬·순차 재귀 예산 `k`(모드당 롤아웃 `4k`·개선 스테이지 `3k`), 정답 검증자 없는 행동 대조(behavioral contrast), 불변(invariant)·도메인(domain) 범위 편집자, 익명 산출물을 비교하는 에이전트 선택자, WorkBuddy-Bench·JobBench·LAB 3개 전문직 벤치마크, Gemini 3.5 Flash·GLM-5 실행자 × OpenCode·Codex 하네스 4개 구성, Claude Opus 4.8 편집자

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

LLM 에이전트의 성능은 모델 가중치만이 아니라 **하네스(harness)** — 프롬프트, 도구, 기억, 스킬, 위임, 조율 — 에 좌우된다. 하네스는 $\text{Agent}=\text{Model}+\text{Harness}$로 쓰이며, 모델 가중치를 고정한 채 실행 주변 장치를 최적화하는 일을 하네싱(harnessing)이라 부른다. 같은 모델도 하네스에 따라 성능이 달라지고, 사무·웹·법무 같은 전문직 과제로 확장될수록 수작업 하네스 설계·정비 비용이 커진다.

재귀적 자기개선(RSI)은 시스템이 스스로를 고치는 것을 목표로 하지만, 열린 세계(open world)에 배치하면 두 가지 병목이 생긴다.

1. **정답 검증자의 부재.** 배치 시점에 처음 보는 과제에는 정답·점수·테스트가 없어 하네스 편집을 정답 피드백으로 안내할 수 없다. 프록시 판정이나 가정된 정답, 쌍대 비교 판정에 의존하면 잘못된 편집이 조용히 누적된다.
2. **과제 특화 편집의 일반화 실패.** 한 과제에서 잘 고친 하네스를 다음 과제에 그대로 물려주면 과제 분포가 바뀔 때 오히려 소음이 된다. 그러나 개선 *과정* 자체는 재사용 가능한 경험 — 어떤 약점을 어떻게 진단하고, 무엇을 시험했으며, 실행이 무엇을 보여줬는지 — 을 남긴다.

선행 개방형 방법들은 보통 (i) 현재 과제의 하네스만 재귀적으로 개선하거나(테스트 시점 하네스 진화), (ii) 성공한 실행 하네스를 다음 배치로 넘긴다. 이 논문의 중심 질문은 **"재귀적 자기개선이 현재의 하네스와 미래 하네스의 개선 방식 모두를 함께 개선할 수 있는가"**다. Harness²의 직관은 실행을 **같은 조건의 A/B 대조 실험**으로 바꾸는 것이다.

- 기준 실행(reference)을 먼저 돌려 하네스의 **행동**을 본다(산출물의 정답 여부가 아니라).
- 두 후보 편집을 제안한다. **불변(invariant)** 후보는 계획·도구 사용·컨텍스트 관리·위임처럼 도메인을 넘어 반복되는 에이전트 결함을, **도메인 특화(domain-specific)** 후보는 현재 도메인의 지식·절차·제약을 겨냥한다.
- 두 후보를 동일 모델·환경에서 실행(probe)하고 기준 실행과의 **행동 대조** — 목표 약점이 줄었는지, 변화가 없는지, 회귀가 생겼는지 — 를 증거로 삼는다.
- 대조 증거를 바탕으로 변경을 **선택적으로 합성(compose)** 하고, 결과 하네스를 다시 실행해 결정과 근거를 기록한다.
- 과제가 끝나면 개선 과정 전체를 되돌아보아 채택된 하네스와 실행 대조에 지지된 교훈만 **하네스 개선 라이브러리**에 남기고, 다음 과제의 제안·탐색·합성을 안내한다.

핵심 기여는 세 가지다. ① 실행 하네스와 그것을 개선하는 **개선 하네스**(improvement harness)를 분리해 두 수준의 재귀를 묶는 틀, ② 정답 피드백 없이 동작하는 대조적 Propose–Probe–Compose 단계와 그 확장(병렬·순차 재귀), ③ 3개 벤치마크·4개 실행자-하네스 구성에서 일관된 이득과 동일 모델 편집자에서도 성립하는 이득의 실증이다.

---

## 2. 수학적 정식화·아키텍처·귀납적 편향 (Architecture, Formulation & Inductive Bias)

### A. 설정과 두 수준의 재귀

고정된 모델 $\mathcal{M}$, 편집 가능한 $K$개 컴포넌트로 된 하네스 $\mathcal{H}=(c^{1},\ldots,c^{K})$, 그리고 이를 조합한 에이전트 $\mathcal{A}(\cdot;\mathcal{M},\mathcal{H})$를 둔다. 실행 하네스는 시스템 프롬프트·가드레일·기억·스킬·도구 안내·스크립트·서브에이전트·미들웨어 플러그인의 $K=8$개 파일 컴포넌트이고, 에이전트는 정답·검증 라벨 없이 과제 스트림 $q_{1},\ldots,q_{N}$을 순서대로 처리한다. 각 과제는 공통 초기 실행 하네스 $\mathcal{H}^{(0)}$에서 출발하며, 최종 산출물을 내기 전에 제한된 예산 안에서 현재 과제를 여러 번 다시 실행할 수 있다.

재귀적 에이전트 하네싱은 두 개의 재귀 갱신으로 정의된다.

- **태스크 수준 재귀**는 생성된 하네스와 실행 증거를 써서 현재 **실행 하네스**를 정제한다.
- **하네싱 수준 재귀**는 과제가 끝난 뒤 채택된 하네스와 개선 경험으로 **개선 하네스** $\mathcal{R}$을 갱신해 이후 정제를 안내한다.

개선 하네스는 태스크 수준 재귀 동안 고정되고, 과제 종료 뒤에 그 안의 **하네스 개선 라이브러리**를 통해서만 바뀐다. 실행 하네스는 개선되는 시스템이고, 개선 하네스는 그것을 개선하는 메커니즘이다.

### B. 대조적 개선 단계 — Propose·Probe·Compose

실행 기록을 $e=(\tau,y)$(궤적 $\tau$, 산출물 $y$)라 하면, 개선 연산 $\Phi$는 현재 실행 하네스와 과제 지역 실행·개선 이력을 받아 후속 하네스, 그 실행 기록, 단계 기록을 돌려준다.

$$
\left(\mathcal{H}^{\prime}, e^{\prime}, \xi\right)=\Phi\left(q_{t}, \mathcal{H}, \mathcal{E} ; \mathcal{R}_{t}\right)
$$

모델과 환경은 변하지 않으므로 생략하고, 개선 하네스 $\mathcal{R}$은 과제 내내 고정이다. 단계 기록 $\xi$에는 기준 실행, 후보 하네스와 탐색 실행, 합성 결정, 후속 실행이 담긴다.

- **Propose.** 먼저 기준 실행 $e^{0}\sim\mathcal{A}(q_{t};\mathcal{M},\mathcal{H})$을 얻는다. 이 실행은 하네스가 어떻게 행동하는지를 보여줄 뿐 산출물의 정답 여부는 알려주지 않는다. 과제·현재 하네스·기준 실행·이전 이력·라이브러리에 조건화해 두 후보를 제안한다. 각 후보는 현재 하네스 컴포넌트 파일을 편집해 만든 실행 가능한 하네스다. 라이브러리의 컴포넌트를 재사용·적응할 수 있으나 과제 특화 사실은 현재 과제 증거로 다시 검증해야 한다.
- **Probe.** 두 후보 하네스를 같은 과제에서 동일한 모델·환경 구성으로 실행하고, 궤적과 산출물을 기준 실행과 비교해 **행동 대조**를 얻는다. 이는 편집이 겨냥한 결함을 줄였는지·변화가 없는지·회귀를 만들었는지를 보여주는 증거로, 정답 검증은 아니다. 실행 확률성과 모델 공통 편향 때문에 증거의 신뢰도는 제한적이다.
- **Compose.** 기준 실행, 후보 하네스, 기준 하네스와의 diff, 모든 지역 증거를 읽어 후속 하네스 $\mathcal{H}^{\prime}$을 만든다. 합성은 선택적이어서 지지된 변경의 병합, 충돌 편집의 수정, 한 후보의 채택, 현재 하네스의 보존 중 하나를 고를 수 있다. 모든 결정은 가정된 점수 이득이 아니라 구체적 관찰 하나에 묶이며, 합성된 하네스를 실행해 $e^{\prime}$을 만들고 결정과 근거를 $\xi$에 기록한다.

### C. 병렬·순차 재귀와 최종 선택

예산 $k$는 양의 정수로, 병렬에서는 범위마다 $k$개 후보와 $k$개 합성, 순차에서는 $k$개 연결 단계를 뜻한다. 개선 하네스 $\mathcal{R}$은 태스크 수준 재귀 내내 고정이다.

**병렬 재귀**는 현재 하네스의 기준 실행 $k$개를 모으고, 불변 후보 $k$개와 도메인 특화 후보 $k$개를 각각 제안·탐색한다. 참조 실행 집합을 $\mathcal{B}$, 후보 하네스와 실행 기록의 풀을 $\mathcal{P}$라 할 때, $k$개의 독립 합성 세션이 같은 풀을 받아 후속 하네스를 만든다.

$$
\mathcal{H}^{\prime}_{j}=\mathrm{Compose}_{j}\left(q_{t}, \mathcal{H}, \mathcal{B}, \mathcal{P} ; \mathcal{R}_{t}\right), \quad j=1,\ldots,k
$$

재귀 갱신은 생성된 하네스와 실행 증거를 사용하며, 구현은 한 번의 개체군 갱신을 수행하므로 $k$는 깊이가 아니라 너비를 조절한다.

**순차 재귀**는 실행 하네스에 반복적 자기정제를 적용한다. $\mathcal{H}^{(0)}=\mathcal{H}$에서 출발해, 앞 단계의 하네스와 누적 실행 이력 $\mathcal{E}^{(r-1)}$에 조건화한 대조 단계를 $k$번 연결한다.

$$
\left(\mathcal{H}^{(r)}, e^{(r)}, \xi^{(r)}\right)=\Phi\left(q_{t}, \mathcal{H}^{(r-1)}, \mathcal{E}^{(r-1)} ; \mathcal{R}_{t}\right), \quad r=1,\ldots,k
$$

초기 이력에는 기준 실행 $k$개가 들어 있고, 각 단계 뒤 $\xi^{(r)}$이 누적된다. 따라서 뒤의 단계는 이전 변경을 유지·수정·교정할 수 있다.

**최종 선택.** $k>1$이면 에이전트 선택자가 익명화된 산출물을 과제 요청·원자료와 비교해 기존 산출물 하나를 고른다. 선택자는 출처 하네스를 보지 못하고 새 내용을 합성하지 않는다. 채택된 하네스를 $\mathcal{H}^{\star}$로 표시하는데, 별표는 검증된 최적성이 아니라 **채택**을 뜻한다. 선택은 하네스를 수정하지 않는다. $k=1$이면 두 재귀 형태 모두 기본 대조 단계 하나로 줄어 선택을 건너뛴다.

### D. 하네싱 수준 재귀 — 개선 하네스 갱신과 라이브러리

과제가 끝나면 파이프라인은 기준 실행, 후보와 탐색, 합성 결정, 선택 결과를 포함한 개선 기록 $\mathcal{D}$를 검토하고, 어떤 변경이 무엇을 겨냥해 어떤 조건에서 어떤 결과를 냈는지 교훈을 뽑는다. 교훈은 실행 대조가 지지할 때만 남기며, 산출물 선택만으로는 전이성을 세우지 못한다. 갱신은 다음과 같다.

$$
\mathcal{R}_{t+1}=\mathrm{Update}\left(\mathcal{R}_{t}, \mathcal{H}_{t}^{\star}, \mathcal{D}_{t}\right)
$$

라이브러리 항목은 실행 가능한 하네스 전체 트리와 `EXPERIENCE.md`(적용 상황, 교훈, 뒷받침 증거)로 구성되고 `INDEX.md`가 목록을 제공한다. 각 벤치마크 도메인은 별도 라이브러리 디렉터리를 가지며, 같은 도메인의 과제는 순서대로 실행되어 앞선 항목만 읽는다. 검색은 저장 구조 자체로 이뤄진다(도메인 디렉터리에 같은 도메인 항목만 있다). 다음 과제는 이전 실행 하네스가 아니라 같은 초기 하네스 $\mathcal{H}^{(0)}$에서 출발하지만, 갱신된 $\mathcal{R}^{\prime}$이 제안·탐색·합성을 안내하고 라이브러리 컴포넌트는 Propose에서 선택적으로 재사용·적응된다.

### E. 8개 하네스 컴포넌트와 편집 표면

| 그룹 | 컴포넌트 | 파일 경로 | 활성화 | 정의 |
| :--- | :--- | :--- | :--- | :--- |
| 문맥 구성 | C1 System prompt | `systemprompt.md` | 매 호출 | 모든 과제에서 따르는 페르소나와 최상위 절차 |
| 문맥 구성 | C2 Guardrails | `guardrails.md` | 매 호출 | 과제·도구와 무관하게 지켜야 할 강제 제약 |
| 문맥 구성 | C3 Memory | `LongTermMEMORY.md` | 매 호출 | 도메인 안에서 과제를 넘어 유지되는 사실 |
| 문맥 구성 | C6 Skills | `skills/<n>/SKILL.md`, `skills/<n>/scripts/*` | `skill` 도구 호출 시 | 호출될 때만 문맥에 실리는 전문 절차(필요 없는 과제에서는 비용 0) |
| 도구 인터페이스 | C4 Tool guidance | `tool_descriptions/tool_guidance.md` | 매 호출 | 기존 도구를 언제·어떻게 쓸지에 대한 안내 |
| 도구 인터페이스 | C7 Scripts | `scripts/<name>.py` | bash로 실행 | 토큰으로 추론하지 않고 실행하는 결정론적 능력 |
| 오케스트레이션 | C5 Subagents | `sub_agents/<n>/AGENT.md` | `task` 도구 호출 시 | 자체 문맥에서 일하고 결과만 돌려주는 위임 작업자(유일하게 추론 문맥을 추가) |
| 미들웨어 | C8 Plugin | `plugin/<name>.ts` | 도구 루프 내부 | 도구 호출·턴 경계 주변 훅 — 지시가 아니라 행동을 강제 |

OpenCode에서는 항상 켜지는 파일 4종과, 스킬·서브에이전트·스크립트·TypeScript 플러그인이 편집 표면이다. Codex에서는 항상 켜지는 텍스트가 `AGENTS.md`에 들어가고 나머지 온디맨드 컴포넌트는 같다. 기본 하네스에서 항상 켜지는 파일은 벤치마크 지시문 외에는 비어 있고, 온디맨드 디렉터리에는 컴포넌트 존재를 알려주는 플레이스홀더만 둔다.

### F. 코드 구조와 실행 계약

저장소의 `harness2` 패키지는 39개 `.py`·약 13,062줄이다(저장소 전체 `.py`는 테스트·스크립트 포함 72개). 핵심 모듈은 다음과 같다.

- `harness2/core/`: `recursion.py`(589줄; "각 모드는 공유 기준 실행을 포함해 `4k`개 롤아웃과 `3k`개 개선 스테이지를 예약한다"), `schedule.py`(918), `proposer.py`(527), `context.py`(546), `selection.py`(505), `tree.py`(427), `prompts.py`(1,163), `spec.py`(277), `library.py`(222), `runmark.py`(177), `judge.py`(171), `report.py`(165), `ledger.py`(132).
- `harness2/benchmarks/`: `jobbench.py`(1,184), `workbuddy.py`(1,029), `lab.py`(1,025), `wb_render.py`(577), `jb_opencode_runner.py`(347), `tasks.py`(88).
- `harness2/substrate/`: `codex.py`(480), `opencode.py`(397), `base.py`(83). `harness2/cli/`: `run_sweep.py`(239), `judge.py`(212), `_common.py`(144), `setup.py`(120), `report.py`(114), `bridge.py`(108), `check.py`(49), `demo.py`(58).
- 루트: `config.py`(247; `METHOD_VERSION = 2`, `CODEX_VERSION = "0.144.6"`, `SCRUB_ENV`), `install.py`(319), `demo.py`(165), `preflight.py`(160). `tests/`에는 15개 테스트 파일·70개 테스트 함수가 있다.

`tree.py`의 `SurfaceSpec`은 하네스 표면의 경로, 길이 상한, 스킬 이름 규칙, 프론트매터 규칙, README 시드, 훅 스키마 검증기를 데이터로 갖는다. 편집 계약은 **omitted-is-inherited**로, 제안은 바꾸는 것만 내보낸다. 유효하지 않은 트리(트리거 문장이 없는 스킬, 컴파일되지 않는 스크립트, 스킬이 호출하지만 함께 배포되지 않은 헬퍼)는 검증 메시지와 함께 한 번 재시도하고, 다시 실패하면 그 단계가 출발한 트리를 물려받고 폴백을 기록한다. `RESERVED_SCRIPTS`로 `read_doc.py`, `pack.py`, `unpack.py`를 예약한다.

개선 세션의 편집자와 선택자는 OpenCode 위에서 높은 추론 강도의 Claude Opus 4.8로 돌며, 증거는 프롬프트에 인라인하지 않고 작업 디렉터리의 파일로 전달한다. 가드가 **채점 판정·루브릭·점수가 들어 있는 작업 디렉터리는 넘겨주지 않는다**. 실행 롤아웃은 과제당 최대 200개 모델 턴·3,600초(WorkBuddy-Bench는 벤치마크 기본값의 두 배 컨테이너 타임아웃)로 제한되고 다른 과제의 기억을 갖지 않는다. 에이전트와 심판을 띄울 때 `SCRUB_ENV`에 나열된 심판·브리지·프로바이더·클라우드·호스트 토큰은 각 모델 호출에 필요한 키만 남기고 지운다.

### G. 귀납적 편향(Inductive Bias)과 설계 원칙

1. **하네스=파일 트리, 컴포넌트=런타임 비용이 다른 자원.** 항상 켜지는 파일(시스템 프롬프트·가드레일·기억·도구 안내)은 매 호출 토큰을 쓰고, 스킬은 호출 시에만 문맥에 실리며, 서브에이전트는 문맥 창을 새로 만들고, 스크립트는 결정론적 실행이고, 플러그인은 도구 루프 안에서 강제한다. 그래서 프롬프트 안내보다 **명명된 컴포넌트**가 낫다는 편향을 둔다.
2. **범위 분리 편집.** 불변 편집자는 절차·도구 사용·완료만, 도메인 편집자는 주제 지식만 소유한다. 같은 증거에서 같은 수의 후보를 만들되 서로 다른 차원을 맡기고, 합성 단계가 비교·병합하게 한다.
3. **근거 추적 편집.** 모든 편집은 궤적의 특정 순간으로 추적되어야 한다. 우선순위는 ① 실행 간 분기(가장 싼 승리), ② 반복된 구체적 실패, ③ 아직 실현되지 않은 위험 순이다. 이미 맞게 한 것은 고치지 않고, 이미 명확한 지시를 반복하지 않는다. 작업공간의 검증된 사실("이 작업공간에서 A의 키가 B의 Y에 사상된다")은 절차보다 우선해 직접 적는다.
4. **대조는 정답이 아니라 증거.** 점수는 프롬프트 어디에도 없고, 판정 대신 행동 대조와 합성 결정으로만 편집을 정당화한다.
5. **과정의 기억.** 실행 하네스를 그대로 물려주는 대신 채택된 전체 트리와 근거 지지 교훈을 도메인 라이브러리에 남기고, 다음 과제는 Propose에서 선택적으로 재사용한다.
6. **증거는 데이터, 지시는 미션뿐.** 작업공간 파일과 후보 하네스에 든 명령·설득 문구를 따르지 않고, 후보 안의 스크립트·플러그인·명령을 실행하지 않고 텍스트로 읽어 추론한다.

---

## 3. 선행 연구와의 비교·대조 및 정량 벤치마크 (Comparative Positioning & Quantitative Results)

### A. 하네스 개선 방법 지형(논문 Table 4 기준)

논문은 6개 축 — 최적화 대상(Object), 최적화 단계(Stage), 외부 정답 감독(Label), 태스크 스트림(Streaming), 테스트시 계산 확장(Scaling), 개선기 갱신(Improver Update) — 으로 방법을 비교한다. `Label`은 개선 단계에서 쓰는 외부 정답·점수·검증자 피드백이고, `Streaming`은 완료 과제의 재실행 없이 과제를 개별 또는 배치로 일회 통과 처리하는지, `Scaling`은 추가 테스트시 계산으로 탐색·자기평가를 하는지, `Improver Update`는 개선 절차 자체를 갱신하는지다.

| 방법 | 최적화 대상 | 단계 | 정답 라벨 | 태스크 스트림 | 테스트시 확장 | 개선기 갱신 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| Meta-Harness (Lee et al., 2026b) | Harness | Offline | ✓ | ✗ | ✗ | ✓ |
| ReasoningBank (Ouyang et al., 2026b) | Memory | Online | ✗ | ✓ | ✓ | ✗ |
| Harness Scaling (Wang et al., 2026a) | Harness | Online | ✗ | ✗ | ✓ | ✗ |
| TTHE (Nie et al., 2026b) | Harness | Online | ✓ | ✓ | ✗ | ✗ |
| Adaptive AH (Liu et al., 2026) | Harness | Online | ✓ | ✓ | ✗ | ✓ |
| Continual Harness (Karten et al., 2026) | Harness | Online | ✗ | ✗ | ✗ | ✓ |
| **Harness²** | Harness | Online | ✗ | ✓ | ✓ | ✓ |

실험에 쓰인 기준선의 구현은 다음과 같다.

- **Base harness**: 초기 하네스를 바꾸지 않는다.
- **ReasoningBank**: 하네스는 고정하고, 이전 궤적에서 증류한 전략을 문맥에 검색해 넣는다. 같은 도메인의 가장 비슷한 과제 기억을 최대 3개(`gemini-embedding-001` 임베딩 유사도) 앞에 붙이고, 답 면제 자기심판으로 성공·실패를 라벨링해 성공·실패 증류 프롬프트로 제목–설명–내용 항목을 기억 은행에 넣는다. $k>1$에서는 같은 기억으로 $k$회 롤아웃, 산출물 텍스트 기준 best-of-k 선택, 전체 궤적의 대조 증류를 쓴다.
- **Meta-Harness†**: 오프라인으로 학습·개발 분할에서 하네스를 탐색해 최선의 것을 테스트 스트림에 그대로 배포한다. WorkBuddy-Bench·JobBench는 범주별 학습 절반을 모은 검색 집합에서 10회 반복·반복당 후보 2개·과제당 3회 복제·마진 0.01, LAB은 24과제 개발 집합에서 같은 예산이다.
- **Harness Scaling**: 검증자·점수를 보지 않는 과제별 수정 루프를 Harness²와 같은 편집 컴포넌트에 이식한다. 기준 롤아웃 하나를 증거로, $k$회 반복하며 과제·모든 지금까지의 궤적·현재 트리를 보고 트리를 다시 쓰게 하고, 수정된 트리를 한 번 굴려 다음 반복의 증거로 쓴 뒤 마지막 트리를 배포한다. 범위 분리·집계·라이브러리는 없다.
- **Harness²**: 대조 단계 + 범위 편집자 + 합성 + 도메인 라이브러리. 모든 기준선이 같은 고정 실행자·초기 하네스·테스트 스트림·심판을 쓰고, 수정·성찰에는 같은 Claude Opus 4.8 편집자를 쓴다.

### B. 벤치마크 설계와 평가 프로토콜

| 벤치마크 | 과제 수와 분할 | 심판·지표 | 비고 |
| :--- | :--- | :--- | :--- |
| **WorkBuddy-Bench** | Code 80·Web 70·Office 50 과제를 범주 층화로 반씩 갈라 테스트 40/35/25 | 결정론 검사(숨은 테스트, 파일·구조 검사) + LLM/VLM 심판(필요 시 Gemini 3.5 Flash); 과제 점수 = 통과 검사 비율 | 벤치마크 컨테이너에서 실행, 롤아웃마다 새 컨테이너, 검증자는 기대값을 모델에 노출하지 않음 |
| **JobBench** | 65개 전문직 과제, 7개 직업군, 고정 31/34 분할 → 테스트 34과제 | 가중 루브릭을 Claude Opus 4.8이 채점; 점수 = 총 가중 점수 / 최대 점수 | 루브릭은 실행자·편집자·선택자에게 보이지 않음 |
| **LAB**(Harvey Legal Agent Benchmark) | 1,251개 법무 과제, 24개 실무 영역, 4개 작업 유형(analyse·draft·review·research); 실무 영역 층화 100과제 홀드아웃 테스트(4개 작업 유형과 전체 문맥 범위 포함, 백만 토큰 초과 사안 1건 포함), 24과제 개발 집합은 Meta-Harness 검색에만 사용 | LLM 심판 Claude Sonnet 4.6; 지표 **Partial** = 기준별 통과율 | 실행할 수 있는 검사 없음; 모든 방법이 테스트 100과제를 하나의 스트림으로 처리 |

모든 점수는 무작위 순서로 섞은 독립 스트림 3회의 평균과 표준편차다. `#Steps`는 실행자 세션의 모델 턴 수다. 실행자는 Gemini 3.5 Flash와 GLM-5를 OpenCode·Codex의 기성 하네스에 벤치마크 참조 지시문만 얹어 고정했고, 편집자·선택자는 Claude Opus 4.8(OpenCode, 높은 추론 강도)이다. 본표는 단일 개선 단계 $k=1$, `+ Recursion`은 병렬 태스크 수준 재귀 $k=5$의 평균 변화다.

### C. WorkBuddy-Bench 결과(논문 Table 1)

점수와 표준편차(괄호)는 3회 평균이다. Avg.는 세 도메인 점수의 거시 평균이다.

| 모델 · 초기 하네스 | 방법 | Code | Web | Office | Avg. |
| :--- | :--- | ---: | ---: | ---: | ---: |
| Gemini 3.5 Flash · OpenCode | Base harness | 73.4 (3.6) | 69.9 (4.2) | 74.0 (2.2) | 72.4 (0.9) |
| | ReasoningBank | 72.6 (3.1) | 70.7 (6.9) | 76.8 (2.1) | 73.4 (2.5) |
| | Meta-Harness† | 75.5 (1.7) | 75.1 (0.6) | 78.6 (1.4) | 76.4 (0.7) |
| | Harness Scaling | 74.0 (1.1) | 74.0 (1.9) | 77.9 (1.3) | 75.3 (0.7) |
| | **Harness² (k=1)** | **76.5 (1.3)** | **76.4 (4.5)** | **79.5 (3.1)** | **77.5 (2.5)** |
| | Harness² + Recursion (k=5) | +4.3 | +1.9 | +3.9 | +3.3 |
| Gemini 3.5 Flash · Codex | Base harness | 74.0 (1.7) | 72.5 (1.2) | 77.0 (2.2) | 74.5 (1.6) |
| | ReasoningBank | 73.5 (3.3) | 65.7 (2.2) | 78.4 (0.9) | 72.5 (2.2) |
| | Meta-Harness† | 74.6 (3.3) | 67.8 (1.5) | 77.6 (1.6) | 73.3 (0.8) |
| | Harness Scaling | 75.5 (2.1) | 69.3 (3.8) | 76.7 (3.8) | 73.8 (1.7) |
| | **Harness² (k=1)** | **79.4 (3.6)** | **74.7 (3.8)** | **78.5 (2.4)** | **77.5 (2.0)** |
| | Harness² + Recursion (k=5) | +1.6 | +2.6 | +4.3 | +2.9 |
| GLM-5 · OpenCode | Base harness | 58.4 (5.2) | 59.2 (6.9) | 75.1 (3.2) | 64.2 (1.4) |
| | ReasoningBank | 63.3 (4.3) | 61.4 (4.2) | 72.0 (0.9) | 65.6 (1.2) |
| | Meta-Harness† | 69.0 (1.2) | 61.9 (4.1) | 78.1 (1.3) | 69.7 (0.6) |
| | Harness Scaling | 60.3 (2.6) | 63.4 (2.2) | 79.8 (3.0) | 67.8 (1.3) |
| | **Harness² (k=1)** | **77.1 (2.7)** | **69.1 (3.3)** | **80.8 (2.6)** | **75.7 (2.2)** |
| | Harness² + Recursion (k=5) | +4.8 | +5.3 | +1.7 | +3.9 |
| GLM-5 · Codex | Base harness | 56.8 (2.7) | 59.6 (1.0) | 76.9 (2.4) | 64.4 (1.2) |
| | ReasoningBank | 50.2 (3.8) | 66.3 (2.5) | 75.8 (4.2) | 64.1 (0.9) |
| | Meta-Harness† | 76.8 (1.9) | 67.8 (4.1) | 77.9 (2.8) | 74.2 (1.6) |
| | Harness Scaling | 49.5 (3.9) | 60.9 (1.7) | 78.2 (2.4) | 62.9 (1.3) |
| | **Harness² (k=1)** | **74.9 (1.5)** | **70.0 (4.3)** | **81.1 (2.0)** | **75.3 (1.3)** |
| | Harness² + Recursion (k=5) | +2.3 | +3.3 | +3.2 | +3.0 |

- 단일 대조 단계가 4개 구성 모두에서 기반 하네스를 이긴다. 가장 큰 한 단계 이득은 GLM-5·OpenCode의 **+11.5점**(64.2 → 75.7)이다.
- ReasoningBank는 코딩 과제에서 기반 하네스보다 최대 6.6점 낮아졌고, Harness Scaling은 12개 벤치마크–구성 쌍 중 7개에서 기반선에 미달했다.
- 약한 실행자가 더 큰 이득을 본다. GLM-5는 한 단계로 WorkBuddy-Bench에서 75.7(OpenCode)·75.3(Codex)에 올라 기반 Gemini의 72.4·74.5를 넘어섰다. 반면 JobBench에서는 Gemini가 더 많이 올랐다(OpenCode·Codex에서 Gemini +4.5·+1.4 vs GLM-5 +3.6·+1.2).
- 병렬 재귀 $k=5$는 WorkBuddy-Bench에서 2.9–3.9점, JobBench에서 3.0–4.2점, LAB Partial에서 2.6–6.7%p를 한 단계 위에 더한다.

### D. JobBench·LAB 결과(논문 Table 2)

| 모델 · 초기 하네스 | 방법 | JobBench Score | LAB Partial |
| :--- | :--- | ---: | ---: |
| Gemini 3.5 Flash · OpenCode | Base harness | 31.5 (1.1) | 79.9 (0.6) |
| | ReasoningBank | 30.8 (2.3) | 77.3 (3.1) |
| | Meta-Harness† | 35.8 (1.0) | 81.6 (3.9) |
| | Harness Scaling | 32.9 (3.1) | 78.9 (4.3) |
| | **Harness² (k=1)** | **36.0 (2.3)** | **81.9 (0.6)** |
| | Harness² + Recursion (k=5) | +3.0 | +2.6 |
| Gemini 3.5 Flash · Codex | Base harness | 33.9 (2.6) | 71.6 (1.3) |
| | ReasoningBank | 30.2 (2.7) | 74.8 (0.9) |
| | Meta-Harness† | 34.8 (1.6) | **76.5 (2.1)** |
| | Harness Scaling | 33.6 (0.6) | 67.9 (2.4) |
| | **Harness² (k=1)** | **35.3 (3.5)** | 75.6 (4.5) |
| | Harness² + Recursion (k=5) | +4.2 | +2.9 |
| GLM-5 · OpenCode | Base harness | 20.6 (2.0) | 59.6 (2.7) |
| | ReasoningBank | 20.7 (1.2) | 71.3 (1.3) |
| | Meta-Harness† | 20.9 (2.3) | 60.0 (1.1) |
| | Harness Scaling | 19.3 (2.2) | 67.8 (2.8) |
| | **Harness² (k=1)** | **24.2 (0.9)** | **71.4 (2.9)** |
| | Harness² + Recursion (k=5) | +4.2 | +6.7 |
| GLM-5 · Codex | Base harness | 23.6 (2.3) | 58.1 (2.3) |
| | ReasoningBank | 22.8 (3.9) | 63.8 (3.3) |
| | Meta-Harness† | 23.9 (1.4) | 59.0 (1.4) |
| | Harness Scaling | 17.5 (3.3) | 63.7 (2.8) |
| | **Harness² (k=1)** | **24.8 (0.2)** | **65.9 (2.7)** |
| | Harness² + Recursion (k=5) | +3.1 | +4.8 |

Harness²는 JobBench Score 4개 구성 모두에서 기준선 중 1위이고, LAB Partial에서는 Gemini 3.5 Flash·Codex에서만 Meta-Harness(76.5)가 Harness²(75.6)를 앞선다. 병렬 재귀 뒤에는 OpenCode–Codex 초기 하네스 격차가 JobBench에서 Gemini 2.4→0.5, GLM-5 3.0→0.5로 줄고, WorkBuddy-Bench에서는 Gemini 2.1→0.4이지만 GLM-5는 0.2→1.3으로 늘어난다.

### E. 메커니즘 소거와 재귀의 효과(논문 Table 3·Figure 5·6·7)

Gemini 3.5 Flash·OpenCode 구성에서 $k=1$로 라이브러리·범위 편집자·합성을 각각 제거한 소거 결과다.

| 구성 | WorkBuddy Avg. | JobBench |
| :--- | ---: | ---: |
| Harness² | 77.5 | 36.0 |
| w/o library | 74.4 (−3.1) | 34.2 (−1.8) |
| w/o scoping | 74.6 (−2.9) | 32.3 (−3.7) |
| w/o composition | 75.9 (−1.6) | 34.1 (−1.9) |

- `w/o library`는 라이브러리를 읽거나 쓰지 않고, `w/o scoping`은 불변·도메인 편집자를 일반 편집자 둘로 바꿔 같은 증거·예산에서 후보를 뽑고, `w/o composition`은 두 후보를 탐색한 뒤 합성 없이 증거가 선호하는 하나만 고른다.
- **태스크 수준 재귀**: 병렬 재귀는 $k$가 1에서 5로 늘 때 Code 76.5→80.8, Office 79.5→83.4로 증가한다(Figure 5). 병렬·순차 모두 $k=2$에서 이미 그려진 모든 기준선의 $k=5$보다 높았고, $k=5$에서는 병렬이 순차보다 위였다(Code $k=2$에서는 순차가 더 높음).
- **계산–성능**: Harness² 두 구성 모두 경험적 Pareto 전선에 놓인다(Figure 6). Gemini 3.5 Flash·OpenCode에서 $k$ 1→5 이득은 JobBench 4.5→7.5점, WorkBuddy-Bench 5.1→8.4점이고, Meta-Harness는 Harness² $k=5$보다 더 많은 계산을 쓰고 더 낮은 성능을 냈다.
- **하네싱 수준 재귀**: 기준 실행·후보 탐색·라이브러리 없이 개선 하네스만으로 직접 정제하면 Code 73.4→63.2, Web 69.9→65.0으로 내려간다. $k=1$에서 쌓은 라이브러리는 기반 성능을 회복시키고, $k=5$ 라이브러리는 추가 탐색 없이 Code·Web·Office에 +0.9·+4.4·+5.1점을 준다. JobBench에서 쌓은 라이브러리를 WorkBuddy-Bench로 옮겨도 +0.6·+0.5·+2.9점이 난다(Figure 7). 각 과제 자기 항목만 빼고 다시 돌리는 leave-one-out 재실행은 WorkBuddy 77.5→79.4, JobBench 36.0→37.7이지만, 뒤 과제 항목도 읽을 수 있는 오프라인 재사용 분석이며 반복 실행 효과가 섞여 있다.

### F. 동일 모델 편집자·컴포넌트 기여·도구 신뢰성·프로덕션 하네스 비교

- **동일 모델이 실행자이자 편집자**(OpenCode, $k=2$): GLM-5부터 Claude Opus 5까지 다섯 모델이 모든 벤치마크에서 개선됐다. Opus 5는 WorkBuddy-Bench·JobBench·LAB에서 +3.3·+5.5·+3.0점, GLM-5는 LAB에서 +13.7점을 얻었다. 강한 편집자가 아니어도 하네스 정제가 성립한다는 증거다.
- **개선된 하네스에서 컴포넌트 제거**(논문 Table 6, Gemini 3.5 Flash·OpenCode, 병렬 재귀 $k=5$):

| 구성 | Code | Web | Office | Avg. |
| :--- | ---: | ---: | ---: | ---: |
| Base harness | 73.4 | 69.9 | 74.0 | 72.4 |
| Harness² (full) | 80.8 | 78.3 | 83.4 | 80.8 |
| w/o prompt* | 78.8 | 76.0 | 83.1 | 79.3 |
| w/o skills | 77.2 | 71.4 | 77.9 | 75.5 |
| w/o scripts | 79.3 | 76.0 | 76.0 | 77.1 |

  `Prompt*`는 프롬프트 관련 컴포넌트 묶음이다. 스킬 제거가 Code·Web에서 가장 큰 손실(3.6·6.9점), 스크립트 제거가 Office에서 가장 큰 손실(7.4점)이고, 세 도메인 평균 손실은 스킬 5.3·스크립트 3.7·프롬프트 1.5점이다. 제거한 하네스도 모두 기반 하네스를 웃돈다.
- **도구 사용 신뢰성**(논문 Table 7, Gemini 3.5 Flash·OpenCode, $k=1$):

| 방법 | WorkBuddy-Bench 호출·오류율 | JobBench 호출·오류율 | LAB 호출·오류율 |
| :--- | :--- | :--- | :--- |
| Base harness | 20.0회 · 0.8% | 27.4회 · 14.4% | 20.8회 · 2.0% |
| Harness² | 17.8회(↓11.0%) · 0.5%(↓37.5%) | 32.8회(↑19.7%) · 9.1%(↓36.8%) | 25.2회(↑21.2%) · 1.6%(↓20.0%) |

  세 벤치마크 모두 도구 오류율이 줄었지만, 호출 수는 WorkBuddy-Bench에서 줄고 JobBench·LAB에서 늘어 "적게 불러서 좋아졌다"는 해석은 성립하지 않는다.
- **고정 프로덕션 하네스 비교**(Figure 13, WorkBuddy-Bench, Gemini 3.5 Flash): 고정 하네스는 도메인마다 다르며 Claude Code가 Code·Office에서, Codex가 Web에서 가장 좋다. OpenCode에서 출발한 Harness² $k=5$는 도메인별 최강 고정 하네스보다 +4.6·+5.8·+4.9점, 자기 출발 하네스보다 +7.4·+8.4·+9.4점 높다.
- **교차 모델 전이**(Figure 12): Gemini 3.5 Flash·OpenCode용으로 정제한 하네스를 적응 없이 옮겨도 GLM-5는 Code에서 +17.3점(58.5→75.8), Gemini 3.7 Flash는 Code +0.3·Office +6.4점, Claude Opus 4.8은 +2.6·+1.1점을 얻는다.
- **라이브러리 출처**(Figure 10): 수정 파일의 22%(LAB·WorkBuddy Office), 47%(JobBench)에 라이브러리 항목의 줄이 들어 있었고, 줄의 절반 이상을 라이브러리에서 유지한 파일은 2–10%뿐이다. 수정은 복사보다 적응이 많고, 스킬과 스크립트가 각 벤치마크 수정의 약 절반을 차지한다.
- **정성 사례**(Figure 9): JobBench에서 Gemini 3.5 Flash·OpenCode 기준 실행은 43.1점이었고, 궤적은 지식 부족이 아니라 절차 실패(원자료 간 수치 미대사, 작성 뒤 파일 미재확인)를 보였다. 불변 개입(입력 목록화·수치 출처 추적·검증 스크립트로 파일 재열기)과 도메인 개입(급여·장소·인력·예산 파일 대사 기술, 숫자 형식 도구 안내)을 합성해 다시 실행하자 77.8점이 됐다.

### G. 구조적 비교 — 무엇이 다른가

| 축 | Harness² | 오프라인 하네스 탐색(Meta-Harness) | 추론 기억 검색(ReasoningBank) | 과제별 하네스 수정(Harness Scaling) |
| :--- | :--- | :--- | :--- | :--- |
| 최적화 대상 | 실행 하네스 8컴포넌트 + 개선 하네스 라이브러리 | 하네스 트리(배포 전 고정) | 하네스 고정, 문맥에 과거 전략 주입 | 하네스 트리 |
| 피드백 | 기준·후보 실행의 행동 대조(정답 없음) | 학습 분할 정답·점수 | 자기심판 성공/실패 라벨, 임베딩 검색 | 실행 증거, 점수 없음 |
| 과제 간 상태 | 도메인별 라이브러리(전체 트리 + `EXPERIENCE.md`) | 없음 | 도메인별 기억 은행 | 없음 |
| 탐색 예산 | $k$ 폭(병렬) 또는 깊이(순차) | 오프라인 반복 탐색 | $k$ 롤아웃 | $k$회 수정 |
| 테스트시 확장 | 있음 | 없음 | 있음 | 있음 |
| 4구성 결과 요약 | WorkBuddy Avg.·JobBench Score 모두 1위, LAB Partial 3/4 | WorkBuddy·JobBench 최고 기준선, LAB Partial Gemini Codex 1위 | 코딩 과제에서 기반선보다 최대 6.6점 낮음 | 12쌍 중 7쌍에서 기반선 미달 |

---

## 4. 한계점 및 실패 모드 (Limitations & Failure Modes)

1. **재귀 정제 비용.** Harness²는 기준 실행·후보 탐색·합성을 위해 추가 실행과 편집 세션을 요구하고, $k$가 커지면 추론 비용이 비례해 는다. 병렬 세션은 자원이 허락할 때 지연을 줄일 뿐 계산을 없애지 않는다. 논문은 제한된 예산 범위에서의 절충만 측정했고 보편적 최적 할당을 세우지 않았다.
2. **검증자 없는 실행 피드백의 한계.** 정답 감독이 없으므로 정제는 행동 대조와 모델 판단에 의존한다. 실행 확률성과 공유 모델 편향에 민감하고, 채택한 변경의 정확성이나 다른 과제로의 전이를 보장하지 않는다.
3. **선택 실패 — 더 나쁜 후보를 고를 수 있다.** 논문 Appendix E.6의 회귀 9건 중 첫째 범주는 선택 문제다. WorkBuddy Code에서 55점 산출물이 95점 산출물보다 선택됐고, LAB에서는 좁은 범위의 답이 54점을 26점으로 떨어뜨렸다. 선택자는 점수가 아니라 익명 산출물만 본다.
4. **틀린 전제의 전파.** 문자 그대로의 키 요구나 검증하지 않은 캐시 가정처럼 잘못된 전제가 여러 후보로 퍼지면 2–11점 손실이 난다. 공유 전제를 도전하는 탐색과 범위·정밀도를 함께 보는 선택이 필요하다고 논문은 제안한다.
5. **결과 변동·판정 누락·무관 편집.** 나머지 회귀는 궤적 간 결과 변동, 빠진 심판 판정, 평가 기준과 무관한 편집으로 원인 귀속이 어렵다. 반복 실행으로 편집 효과와 결과 분산을 구분해야 한다.
6. **이득이 균일하지 않다.** Harness²는 WorkBuddy Avg.와 JobBench Score 4개 구성에서 1위지만, LAB Partial에서는 Gemini 3.5 Flash·Codex에서 Meta-Harness에 0.9%p 뒤진다. 재귀가 초기 하네스 격차를 항상 닫지도 않는다(WorkBuddy GLM-5 격차 0.2→1.3). 표준편차는 스트림 3회 기준으로, 더 큰 표본의 유의성 검정은 제시되지 않았다.
7. **LLM 심판 의존.** WorkBuddy-Bench의 LLM/VLM 심판은 Gemini 3.5 Flash, JobBench 루브릭 채점은 Claude Opus 4.8, LAB은 Claude Sonnet 4.6이다. 심판 모델을 바꾸면 측정값이 바뀐다고 문서가 명시한다. 심판은 선택 뒤에만 돌고 루브릭은 파이프라인에 보이지 않지만, 판정 자체는 LLM이다.
8. **벤치마크 정답·루브릭 공개와 네트워크 유출.** 세 벤치마크 모두 공개이고 JobBench는 과제별 `RUBRICS.json`을 Hugging Face에 공개한다. 실행자 네트워크는 제한되지 않고 Codex는 샌드박스를 끄고 돈다. 이 릴리스의 검증 실행에서 Codex 롤아웃이 지시 없이 자기 과제의 루브릭을 내려받았다. 릴리스는 네트워크를 막지 않으므로 `huggingface.co`, `hf.co`, `*.hf.co`, `github.com`, `raw.githubusercontent.com`을 호스트 방화벽·DNS 정책 등 네트워크 수준에서 차단하고 사용한 제한을 결과와 보고해야 한다.
9. **재현성 자산의 한계.** 릴리스·태그가 없고 마지막 push가 2026-11-02로 7주 가까이 멈춰 있다(조회 시점 기준). 문서도 "역사적 논문 실행은 다른 과제·모델·추가 로컬 도구를 썼을 수 있다"고 밝힌다. JobBench 데이터는 커밋 핀 대신 다운로드 시점의 Hugging Face 리비전으로 고정되므로 `.harness2-download.json`의 리비전을 결과와 함께 보고해야 한다. 또 LAB 전체 과제 수는 논문 1,251개, 실험 문서의 전체 스트림 1,143개로 적혀 있어 어떤 실행 집합을 썼는지 확인이 필요하다.
10. **무거운 의존성과 비용.** Linux, Python 3.12, `uv`, Node.js 20+, Google Cloud CLI와 Vertex AI 프로젝트, Docker, Pandoc·Poppler가 필요하다. 모델 기반 실행은 실행자 롤아웃과 개선 스테이지 양쪽에 API 비용이 들고, 전체 LAB 스트림은 1,143과제다. WorkBuddy-Bench 라이선스는 EU 지역 사용 제한을 포함한다.
11. **편집자·모델 요건과 세션 설계.** 기본 편집자·선택자는 높은 추론 강도의 Claude Opus 4.8이다. 동일 모델 편집이 GLM-5~Claude Opus 5의 다섯 강한 모델에서 작동했지만 작은 모델 증거는 없다. 모든 개선 스테이지는 에이전트 세션이고, 유효하지 않은 트리는 한 번 재시도 후 폴백하므로, 실패한 편집은 조용히 이전 트리를 물려받는다.
12. **보안 경계는 프롬프트와 부분적 환경 정리.** "증거는 데이터"라는 원칙, 후보 스크립트를 실행하지 않고 읽기만 하는 편집자 규칙, 채점 판정 포함 디렉터리 차단 가드는 있으나 실행 자체의 샌드박스는 없다(Codex 샌드박스 비활성). `SCRUB_ENV`에 없는 환경 변수는 그대로 전달되고, 렌더 브리지 같은 로컬 헬퍼는 전체 환경을 받는다.
13. **컴포넌트·표면 한정.** $K=8$ 트리와 OpenCode/Codex 두 실행 하네스 표면만 다룬다. Codex의 항상 켜지는 텍스트는 `AGENTS.md` 하나로 합쳐진다. 향후 과제로 라이브러리 통합·구식 경험 수정·과제 조건부 검색, 난이도·이전 경험 관련도에 따른 적응적 재귀 할당, 탐색 이득이 적을 때의 조기 종료를 저자들이 든다. 현재 구현은 개체군 갱신 1회로 $k$가 너비만 조절한다.
14. **플랫폼 제한.** `pyproject.toml` 분류기는 POSIX 운영체제만 표시한다. Windows는 지원되지 않고, 패키지는 Python 3.13을 지원하지만 벤치마크 실행은 Python 3.12를 전제한다.

---

## 5. 실행 환경 및 연구실 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

- Linux, Python 3.12(패키지는 3.13 지원), `uv`, `git`·`curl`·`unzip`·`ca-certificates`, Pandoc·Poppler(LAB), Node.js 20+, Google Cloud CLI, Docker Engine(`docker info` 가능; WorkBuddy-Bench). Debian/Ubuntu 기준 `sudo apt-get install -y git curl unzip ca-certificates pandoc poppler-utils`.
- `harness2-setup`은 업스트림 핀 저장소를 `dependencies/` 아래에 클론하고, 번들 패치를 적용하고, 벤치마크별 환경을 만들고, 과제 데이터를 내려받는다. 벤치마크 환경은 업스트림 체크아웃 안(`dependencies/harvey-labs/.venv`, `dependencies/job-bench-eval/.venv`, `dependencies/workbuddy-bench/.venv`)에 생기고 Harness²가 자동 선택하므로 직접 활성화하지 않는다. 벤치마크 설정은 `dependencies/` 아래에 고정된 Bun 런타임을 따로 설치한다.
- `.env` 설정: `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION`(기본 `global`), `HARNESS2_SOLVER_MODEL`(OpenCode `provider/model` 형식), `HARNESS2_IMPROVER_MODEL`(비우면 실행자), `HARNESS2_JUDGE_MODEL`(베어 모델 ID), `HARNESS2_RUNS_DIR`(기본 `runs/`), Codex용 `HARNESS2_CODEX_BASE_URL`·`HARNESS2_CODEX_CONTAINER_URL`·`HARNESS2_CODEX_API_KEY`·`HARNESS2_CODEX_MODEL`, 별도 심판용 `HARNESS2_JUDGE_BASE_URL`·`HARNESS2_JUDGE_API_KEY`. 셸 환경 변수가 `.env`를 이긴다. 인증은 `gcloud auth application-default login`(또는 서비스 계정 키 `GOOGLE_APPLICATION_CREDENTIALS`, `--impersonate-service-account`, `--no-browser`)이다.

### B. 설치와 자격증명 없는 로컬 데모

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
harness2-demo --output runs/demo --k 2
```

`harness2-demo`는 결정론적 편집자와 실제 Python 실행으로 두 재귀 모드를 모두 돌리는 로컬 데모이며 모델 자격증명이 필요 없다(장부 금액 합산 과제 2개로 Propose–Probe–Compose와 라이브러리 갱신을 연습한다).

### C. 모델 기반 벤치마크 재현

```bash
cp .env.example .env
# .env에 Vertex AI 프로젝트와 모델 ID를 설정
gcloud auth application-default login

# LAB 한 과제로 정제 → 채점 → 보고 전체 파이프라인 확인
harness2-setup lab
harness2-check --bench lab
harness2 --bench lab --k 1 --mode parallel \
  --only-domains antitrust-competition --max-tasks 1
harness2-judge --bench lab --k 1 --mode parallel
harness2-report --bench lab --k 1 --mode parallel
```

- **순차 재귀**: 같은 명령에서 `--mode sequential`. 다른 예산: `--k 3 --mode sequential`.
- **JobBench**: `harness2-setup jb`, `--bench jb`. **WorkBuddy-Bench**: `harness2-setup wb --subset office`(또는 `web`, `code`), `--bench wb --subset office`. 세 명령 모두 같은 `--subset`을 받는다.
- **Codex 실행자**: `uv pip install -e '.[render,bridge]'` 후 별도 세션에서 `harness2-bridge`(WorkBuddy는 `harness2-bridge --host 0.0.0.0`)를 띄우고, 브리지가 출력한 `HARNESS2_CODEX_*` 값을 `.env`에 넣은 뒤 모든 명령에 `--substrate cx`를 붙인다. 브리지는 로컬 LiteLLM 서버로 같은 Application Default Credentials와 `GOOGLE_CLOUD_PROJECT`를 쓴다. 다른 Responses API 엔드포인트는 `HARNESS2_CODEX_BASE_URL`, `HARNESS2_CODEX_API_KEY`, `HARNESS2_CODEX_MODEL`로 지정한다.
- `--dry-run`은 모델 호출 없이 과제 선택·설치 계획을 미리 본다. `harness2-check`는 의존성·자격증명·설정을 점검하지만 모델 가용성은 첫 호출 때 확인된다. `--max-tasks`는 과제 수 상한이 아니라 도메인당 상한이고, `--workers N`은 도메인 간 병렬만 늘린다.
- 반복 실행 스크립트: `bash scripts/run_lab.sh --only-domains antitrust-competition --max-tasks 1`, `SUBSTRATE=cx K=3 MODE=sequential bash scripts/run_jobbench.sh --max-tasks 1`, `SUBSET=web bash scripts/run_workbuddy.sh --max-tasks 1`.
- 도메인 층화 분할: `python scripts/split_tasks.py --bench lab --seed 42 --output splits/lab.json` 후 `harness2 --bench lab --split-file splits/lab.json --split test --mode parallel`. 기본 학습 비율은 0.5이고 기존 파일은 덮어쓰지 않는다.
- 기준 하네스 평가: `harness2-judge --bases`가 실행 네임스페이스의 참조 실행을 채점해 `base_judged.json`을 만든다.

### D. 재현성 체크리스트

- 정제·판정·보고는 벤치마크, 실행자, 부분집합, `--k`, `--mode`, seed를 같게 유지한다. `--seed N`은 과제 스트림 순서만 재현성 있게 섞고 모델 샘플링은 제어하지 않는다.
- 모델·과제 선택을 바꾸면 새 `HARNESS2_RUNS_DIR`를 쓴다(저장된 설정이 호환되지 않는 재개를 막는다). 결과 기본 경로는 `runs/lab/`, `runs/jb/`, `runs/wb/<subset>/`이고 과제 요약·실행 산출물·채택 하네스·성찰 노트·채점 결과가 들어간다.
- 라이브러리는 벤치마크·실행자·모드·예산·seed별로 분리된다. 같은 도메인 안 과제는 순서대로 실행되고, 다른 도메인은 동시에 돌 수 있다.
- JobBench는 다운로드 시점의 Hugging Face 리비전을 `dependencies/job-bench-eval/dataset/main/.harness2-download.json`에 기록하므로 결과와 함께 보고한다.
- 심판·루브릭 유출 방지를 위해 준비 뒤 `huggingface.co`, `hf.co`, `*.hf.co`, `github.com`, `raw.githubusercontent.com`을 실행자 네트워크에서 차단하고 사용한 제한을 결과와 함께 보고한다. Codex는 샌드박스가 꺼져 있으므로 호스트 방화벽·DNS 정책 같은 네트워크 수준에서 적용한다.
- 실패한 평가는 0점이 아니라 미채점으로 남는다. 반복 실행으로 재개할 수 있고, 작업 디렉터리에는 심판 판정·루브릭·점수가 들어가지 않는다.
- 같은 벤치마크를 반복할 때 `harness2-setup <bench> --dry-run`으로 네트워크 접근 호스트(github.com, registry.npmjs.org, huggingface.co와 CDN, Docker 레지스트리, astral.sh)를 먼저 검토한다.

### E. 연구 및 실무 활용 포인트

- **하네스를 자기개선의 단위로 삼는 설계.** 가중치를 고정한 채 8개 파일 컴포넌트로 하네스를 명시하고, 실행 하네스와 개선 하네스를 분리하는 구조는 에이전트 시스템을 연구·평가할 때 "무엇이 개선 대상이고 무엇이 개선 규칙인가"를 분리해 측정하게 한다.
- **정답 없는 대조 평가 레시피.** 같은 조건의 기준·후보 실행을 비교해 행동 수준의 차이를 읽고, 점수 대신 결정–근거 쌍을 기록하는 방식은 정답이 없는 실무 과제에서 프롬프트·도구·스킬 편집을 검증하는 프로토콜로 쓸 수 있다.
- **범위 분리 편집과 선택적 합성.** 불변·도메인 편집자 분리(w/o scoping −2.9/−3.7), 합성(w/o composition −1.6/−1.9), 라이브러리(w/o library −3.1/−1.8)의 소거 이득은 어떤 자동 편집 파이프라인이 어떤 부품에서 값을 내는지 비교하는 기준선이 된다. 컴포넌트 기여 표에서는 스킬·스크립트가 프롬프트 묶음보다 큰 몫(평균 −5.3·−3.7 vs −1.5점)을 냈다.
- **실행 가능한 경험 메모리.** 하네스 전체 트리와 `EXPERIENCE.md`를 도메인별로 쌓고, 다음 과제는 공통 초기 하네스에서 출발해 선택적으로 재사용하는 패턴은 도메인별 에이전트 운영·내부 도구 자동 개선에 이식 가능하다. JobBench→WorkBuddy-Bench 라이브러리 전이(+0.6·+0.5·+2.9점)는 도메인을 넘는 경험 재사용의 조심스러운 상한 근거다.
- **실험 안전 장치.** 채점 판정·루브릭·점수를 작업 디렉터리에서 차단하는 가드, `SCRUB_ENV` 토큰 분리, 증거를 데이터로 취급하는 프롬프트 원칙, 네트워크 차단 체크리스트는 자동 하네스 최적화 실험에서 최소한으로 갖춰야 할 통제 목록이다.
- **진입점.** ① 자격증명 없이 구조를 체험하려면 `harness2-demo --output runs/demo --k 2`, ② 실제 벤치마크는 `.env`와 `gcloud auth application-default login` 뒤 LAB 한 과제부터, ③ Codex 비교가 필요하면 `harness2-bridge`와 `--substrate cx`, ④ 자체 과제 스트림에 붙일 때는 `harness2/benchmarks/`의 어댑터와 `harness2/core/tree.py`의 `SurfaceSpec`, `harness2/core/spec.py`의 `BenchSpec`을 참고한다.
