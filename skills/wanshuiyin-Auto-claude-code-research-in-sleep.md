# 🔬 ARIS (wanshuiyin/Auto-claude-code-research-in-sleep): 자면서 돌리는 자율 연구 하네스 — 88개 마크다운 스킬·교차 모델 적대 리뷰 게이트·3층 증거 감사 체인·영속 연구 위키

- **Repository**: [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) · 소개 페이지 [wanshuiyin.github.io/Auto-claude-code-research-in-sleep/ARIS_INTRO.html](https://wanshuiyin.github.io/Auto-claude-code-research-in-sleep/ARIS_INTRO.html) · 기술 보고서 [arXiv:2605.03042](https://arxiv.org/abs/2605.03042) ("ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration", Ruofeng Yang·Yongcan Li·Shuai Li, 2026-05-04 제출, Hugging Face Daily Paper #1 배지)
- **Stars**: ⭐ 21,318 (forks 1,686, watchers 31, open issues 108, created 2026-03-10 07:31 UTC, last push 2026-12-24 10:10 UTC, 기본 브랜치 `main`, 누적 커밋 **1,406개**, GitHub 기여자 **100명**(상위 `wanshuiyin` 703·`Functionhx` 22·`SiyuanChenToDo` 21·`ly-xxx` 13·`Dennis-Huangm` 12), 릴리스 **46**·태그 46(최신 `v0.4.28`, 2026-09-28 09:38 UTC, 별도 `aris-code` 브랜치의 Rust 독립 CLI **ARIS-Code**; 자산 누적 다운로드 21,051, `v0.4.28` 3,011; `dsh-aris v0.1.1` 2026-09-16), GitHub 언어 **Python**(2.34 MB)·Shell(316 KB)·HTML(187 KB)·PowerShell(95 KB), **MIT**(`LICENSE`, 1,067 B), 저장소 크기 34,975 KB; 트리 API 집계로 항목 1,051개·파일 **788개**·블롭 합 39.42 MB(`skills/` 597항목 7.5 MB, `docs/` 183파일 16 MB, `tests/` 93항목 1.1 MB, `tools/` 57항목 1.0 MB, `mcp-servers/` 41항목 0.5 MB, `templates/` 22, `aris-monitor/` 9, `.github/` 10, 루트 26파일), 루트 `README.md` **1,852줄·247,086 B**(중국어 `README_CN.md` 208,489 B, `AGENT_GUIDE.md` 21,841 B, `SETUP_GUIDE.md` 12,295 B); 2026-12-25 22:44~22:52 KST `gh api`·트리 API·얕은 클론(`d2d7484`, PR #558 "README: add a prominent Arena leaderboard badge", 12-24 10:10 UTC) 실측. 같은 날 07:50 KST 조회 값은 21,296 별·daily +43이었다.
- **Category**: `Skills` / Autonomous Research Workflow Skill Suite & Cross-Model Review Harness
- **Project**: GitHub 사용자 `wanshuiyin`의 오픈소스 연구 하네스 **ARIS**(Auto-Research-In-Sleep, ⚔️🌙). "경량 Markdown 전용 스킬"을 표방하며, 하나의 `SKILL.md` 묶음으로 문헌 조사 → 아이디어 발굴 → GPU 실험 → 자동 리뷰 루프 → 논문 집필 → 반박 → 재투고 → 발표·포스터 → 특허·증명까지 이어 붙인다. 핵심 규약은 **"실행자(executor)는 Claude Code 등이 맡고, 리뷰어는 다른 모델군(기본 Codex MCP의 `gpt-6-astra`, xhigh)**"이라는 교차 모델 적대 협업이다. arXiv 보고서는 3계층(execution·orchestration·assurance) 연구 하네스로 자신을 규정한다.
- **License / Runtime**: **MIT**. 스킬은 전부 Markdown(`skills/<name>/SKILL.md`), 도우미·게이트·설치기는 Python 3(표준 라이브러리 중심, 테스트는 `pytest`·`httpx`)와 Bash/PowerShell. MCP 브리지 12개(`codex-exec`·`claude-review`·`gemini-review`·`antigravity-exec`·`grok-exec`·`cursor-exec`·`llm-chat`·`minimax-chat`·`feishu-bridge`·`manual-review`·`codex-image2`·`model-worker`)가 Python으로 들어 있다. 실행 호스트는 Claude Code(기본)·Codex CLI(별도 미러)·Cursor·Trae·Antigravity·GitHub Copilot CLI·OpenClaw·DeepSeek Harness. 선택 의존성은 LaTeX(`latexmk`·`pdfinfo`), Zotero·Obsidian·Feishu, GPU(원격 SSH·로컬·Vast.ai·Modal). 별도 `aris-code` 브랜치에 Rust(Cargo) 독립 CLI가 있다.
- **Key Themes**: 교차 모델 리뷰 게이트(모델군 독립성 판정·`stop`/`continue`/`escalate`/`review_unavailable` 전이표), `accepted`(교차 모델)·`provisional`(동일 모델군)·`done`(실행 완료)의 상태 분리, 88개 마크다운 스킬·10개 역할군·13개 명명 워크플로, 3층 주장 감사 체인(실험 무결성→결과-주장 사상→논문 수치 감사)+인용·반론·킬 아규먼트, append-only 의무 원장, 결정론 사전검사와 적대 심사단의 2단 게이트, 연구 위키(4노드·8엣지), effort 4단계(`lite`/`balanced`/`max`/`beast`)와 assurance 2단계(`draft`/`submission`), 재개 가능 run-state, 정규식 프롬프트 인젝션 스캐너, self-poisoning 캡처 필터, 내용 해시·작성자·승인자 provenance, `meta-apply` 단일 착륙 게이트, `corpus_write_guard` PreToolUse 훅, `codex-cli 0.154` 제거 대응 자체 `codex exec` 브리지

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

arXiv:2605.03042가 지목하는 장기 자율 연구의 핵심 실패 모드는 겉으로 드러나는 붕괴가 아니라 **"그럴듯하지만 근거가 없는 성공(plausible unsupported success)"**, 즉 증거가 불완전하거나 오보고되거나 실행자 프레이밍을 조용히 물려받은 주장이다. 오래 도는 에이전트는 증거 부족·오보고·실행자 프레이밍의 무의식적 상속을 안고도 "완료"라고 보고한다. README와 `ARIS_INTRO.md`가 직접 꼽는 병목은 일곱이다.

1. **동일 모델 자기 검토의 상관 오류**. 같은 모델 계열이 실행과 리뷰를 같이 맡으면 같은 맹점을 공유해 국소 최소에 갇힌다. ARIS는 실행자와 리뷰어의 **모델군이 달라야** 한다고 못 박는다("Claude executes, GPT reviews"). `ARIS_INTRO.md`는 실제 NeurIPS 실행에서 `codex-reply`로 같은 스레드를 이어 가며 **3/10 → 8/10으로 점수가 부풀려진** 사례를 들며 "리뷰어 독립성"을 규약으로 세웠다. 동일 모델군 리뷰는 기능이 아니라 결함으로 취급된다.
2. **문헌 → 아이디어 → 실험 → 집필 → 반박의 통합 오케스트레이션이 취약하다**. 개별 단계는 AI가 압축할 수 있지만 단계 사이의 인수인계와 상태가 끊긴다. 세션이 끊기면 어느 단계까지 끝났는지 기록도 없다.
3. **주장·수치·인용의 근거 이탈**. 실험 결과가 주장을 지지하는지, 논문이 수치를 정직하게 보고했는지, 인용이 그 주장을 실제로 정립하는지가 서로 다른 검사 대상이다. 하나의 모델이 자기 무결성을 심사하면 안 된다.
4. **무인 야간 실행에서의 정지·방향 상실**. 밤샘 루프는 죽거나 제자리에서 맴돈다. "계속 가라"는 신호는 보낼 수 있어야 하지만 "충분히 좋다"는 판정은 심사단이 내려야 한다.
5. **모델·클라이언트 파편화**. Claude Code·Codex CLI·Cursor·Antigravity·Copilot CLI·OpenClaw·DeepSeek Harness가 서로 다른 도구 스키마와 브리지를 쓰고, 모델 이름도 몇 달 단위로 바뀐다(`gpt-5.6-sol` → `gpt-6-astra`, Claude Opus 5·Fable 5.1 등).
6. **지식 축적 부재**. 문헌 조사·실패한 아이디어·실험 결과가 매번 새 세션에서 다시 파생된다. 실패한 아이디어를 반복 방지 기억으로 남기려면 지속 지식 저장소가 필요하다.
7. **비용·권한·주입**. GPU 시간과 모델 API 쿼터가 실제 비용이고, 야간 자동 승인은 권한을 크게 연다. 웹 논문·연구 위키·커뮤니티 PR 스킬이 모두 에이전트 컨텍스트로 다시 들어오므로 프롬프트 인젝션 통로가 된다.

응답은 **88개 마크다운 스킬 + 하나의 실행 가능한 리뷰 전이표 + 3층 증거 감사 + 지속 연구 위키 + 무인 루프의 결정론적 감시 도구**다. 논문이 초안 시점에 "65개 이상"이라 적었던 스킬은 현재 88개로 늘었고, 워크플로도 5개에서 13개 명명 파이프라인으로 확장됐다. 이 문서는 각 층이 무엇을 정식화하고, 무엇을 기계적으로 검증하지 않는지 정리한다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 항목 1,051개, 파일 788개

| 영역 | 규모 | 내용 |
| :--- | :--- | :--- |
| `skills/` | 597항목, 7.5 MB | 본선 스킬 **88개**(`skills/<name>/SKILL.md`, 88개 존재), Codex CLI 미러 `skills-codex/`에 **88개** SKILL.md, 동결 레거시 오버레이 `skills-codex-claude-review/`(8)와 `skills-codex-gemini-review/`(15), 공용 계약 `shared-references/` 32편, 루트 README 2편. 스킬 디렉터리는 이들을 합쳐 **92개**다. `skills/` 전체 파일 369개·약 3.26 MB 텍스트. 가장 큰 스킬은 `auto-review-loop/SKILL.md`(76,745 B), `proof-checker/SKILL.md`(56,673 B), `paper-writing/SKILL.md`(52,662 B), `research-lit/SKILL.md`(43,880 B) |
| `docs/` | 183파일, 16 MB | `SKILLS_CATALOG.md`(209줄), `ARIS_INTRO.md`(HTML·VALSE 2026 PDF 2.3 MB 포함), `ARIS-Code-README_EN.md`, 모델 조합·리뷰어 라우팅·GPU·플랫폼 적응 가이드(Cursor·Trae·Antigravity·Copilot CLI·OpenClaw·DeepSeek Harness), 통합 가이드(Zotero·Obsidian·Feishu), `hf_daily_paper_1.svg` |
| `tools/` | 57항목, 1.0 MB | 설치·업데이트(`install_aris.sh`·`.ps1`, `install_aris_codex.sh`·`copilot`, `smart_update*.sh|ps1`), 선택 설치 카탈로그 `skill-groups.tsv`(그룹 10·스킬 88), 게이트·감사 도우미(`review_gate.py` 559줄, `forensics_gate.py` 669줄, `evidence_check.py` 212줄, `idea_discovery_gate.py` 256줄, `citation_source_precheck.py` 189줄, `run_state.py` 399줄, `research_wiki.py` 1,754줄, `watchdog.py` 515줄, `iteration_log.py` 143줄, `capture_filter.py`, `threat_scan.py`, `provenance.py`, `reviewer_route.py`, `skill_picker.py` 238줄), `experiment_queue/`, `meta_opt/` |
| `tests/` | 93항목, 1.1 MB | `test_*.py` **88개**, 테스트 함수 **1,041개**. CI는 `ubuntu-latest`·`macos-latest` 매트릭스(macOS 기본 bash 3.2 경로 포함, 20분 제한)로 pytest를 돌린다. 별도 워크플로 5개(스킬 인벤토리·Codex 플러그인·헬퍼 린트·PowerShell 설치·Codex 정책 감사) |
| `mcp-servers/` | 41항목, 0.5 MB | 12개 서버: `codex-exec`(codex-cli 0.154가 `codex mcp-server`를 제거한 뒤 쓰는 자체 브리지), `claude-review`, `gemini-review`, `antigravity-exec`, `grok-exec`, `cursor-exec`, `llm-chat`(OpenAI 호환 HTTP 리뷰어), `minimax-chat`, `feishu-bridge`, `manual-review`, `codex-image2`, `model-worker` |
| `templates/` | 22항목 | `RESEARCH_CONTRACT_TEMPLATE.md`, `EXPERIMENT_PLAN_TEMPLATE.md`, `NARRATIVE_REPORT_TEMPLATE.md`, `PAPER_PLAN_TEMPLATE.md`, 특허·기관 템플릿, `claude-hooks/`(`corpus_write_guard.py` PreToolUse 훅과 `meta_logging.json`) |
| 루트·기타 | 루트 26파일 | `README.md` 1,852줄 247 KB, `README_CN.md`, `AGENT_GUIDE.md`, `SETUP_GUIDE.md`, `CONTRIBUTING*`, `xhs_post.md`, `.claude-plugin/{plugin,marketplace}.json`(이름 `aris`), `.codex-plugin/plugin.json`, `agents/aris-fanout-leaf.{md,toml}`, `commands/setup.md`, `aris-monitor/`(macOS 상시 대기 위젯), `community_papers/UAV-CC.pdf`, `assets/` |

### B. 88개 스킬의 10개 역할군 (`docs/SKILLS_CATALOG.md` 실측)

| 역할군 | 수 | 대표 스킬 |
| :--- | ---: | :--- |
| 🏗️ Workflow Orchestrators | 16 | `research-pipeline`, `idea-discovery`, `idea-discovery-robot`, `experiment-bridge`, `auto-review-loop`(+`-llm`, `-minimax`), `paper-writing`, `rebuttal`, `resubmit-pipeline`, `paper-talk`, `research-refine-pipeline`, `patent-pipeline`, `dse-loop`, `meta-optimize`, `meta-apply` |
| 📚 Literature & Search | 14 | `research-lit`, `arxiv`, `semantic-scholar`, `deepxiv`, `exa-search`, `webrouter-search`, `keenable-search`, `firecrawl-search`, `web-debug-search`, `openalex`, `gemini-search`, `alphaxiv`, `comm-lit-review`, `novelty-check` |
| 💡 Ideation & Method Design | 5 | `idea-creator`, `research-refine`, `experiment-plan`, `ablation-planner`, `formula-derivation` |
| 🧠 Proof Engineering | 2 | `proof-orchestrator`, `lean-formalize` |
| 🧪 Experiments & Infrastructure | 10 | `research-implement-feature`, `run-experiment`, `monitor-experiment`, `analyze-results`, `experiment-queue`, `vast-gpu`, `serverless-modal`, `qzcli`, `training-check`, `system-profile` |
| 🛡️ Review, Audit & Assurance | 9 | `research-review`, `experiment-audit`, `result-to-claim`, `paper-claim-audit`, `citation-audit`, `citation-crosscheck`, `proof-checker`, `kill-argument`, `integrity-forensics` |
| 📝 Paper Writing & Figures | 13 | `paper-plan`, `paper-write`, `paper-figure`, `figure-spec`, `paper-illustration`, `paper-illustration-image2`, `mermaid-diagram`, `pixel-art`, `paper-compile`, `auto-paper-improvement-loop`, `proof-writer`, `writing-systems-papers`, `grant-proposal` |
| 🎤 Talks, Posters & Resubmission | 4 | `paper-slides`, `slides-polish`, `paper-poster-html`, `paper-poster`(퇴역 안내 스텁) |
| 📜 Patents | 9 | `invention-structuring`, `claims-drafting`, `embodiment-description`, `specification-writing`, `figure-description`, `prior-art-search`, `patent-novelty-check`, `patent-review`, `jurisdiction-format` |
| 🧰 Meta, Utilities & Integrations | 6 | `research-wiki`, `wiki-enrich`, `render-html`, `overleaf-sync`, `feishu-notify`, `interview-cheatsheet` |
| **합계** | **88** | 선택 설치는 같은 88개를 10그룹(`lit-search`·`ideation`·`review-loop`·`theory`·`experiments`·`paper-core`·`paper-visuals`·`submission`·`patent`·`meta-utils`)으로 묶는다(`tools/skill-groups.tsv`) |

스킬은 전부 **Markdown 명세**다. YAML 머리말(`name`, `description`, `argument-hint`, `allowed-tools`) 뒤에 상수 블록(`MAX_ROUNDS`, `AUTO_PROCEED`, `CODE_REVIEW` 등), 단계별 Phase, 산출물 경로, 리뷰어 호출 규약이 산문으로 적힌다. 실행 코드는 `tools/`와 `mcp-servers/`의 도우미에만 있고, 스킬은 그 도우미를 **정규 해석 사슬**(`.aris/tools/` → `tools/` → `$ARIS_REPO/tools/` → `$ARIS_REPO/tools` via `~/.aris/repo`)로 찾아 부르도록 강제된다.

### C. 교차 모델 리뷰 게이트 — 규약이 아니라 실행 가능한 전이표다

리뷰 루프의 정지/계속/승격 판단은 산문에만 있지 않고 `tools/review_gate.py`의 `evaluate_transition()`이 소유한다. 한 라운드의 리뷰 결과 `(backend, score, verdict, executor_model, reviewer_model, 완료·범위 플래그)`를 받아 전이를 돌려준다.

**정지 술어.** 점수가 높아도 판정이 "not ready"면 멈추지 않는다. 두 조건을 **모두** 만족해야 양성이다.

$$
\mathrm{STOP}(s_r, v_r) = \mathbf{1}\left[ s_r \ge 6 \quad \land \quad v_r \in \lbrace \mathrm{ready}, \mathrm{almost} \rbrace \right], \qquad r \le R = 4
$$

**모델군 독립성.** 게이트는 모델 이름 문자열에서 계열을 스스로 유도한다(OpenAI·Anthropic·Google·DeepSeek·Moonshot·Qwen·Zhipu·MiniMax·Xiaomi·ByteDance·xAI·Meta·Mistral의 13개 군).

$$
I(r) = \mathbf{1}\left[ \mathrm{fam}(m_{\mathrm{exec}}) \ne \mathrm{fam}(m_{\mathrm{rev}}) \right]
$$

유효한 점수는 유한하고 1 이상 10 이하이며, 판정 어휘는 `{"ready", "almost", "not ready"}`뿐이다. 그 밖의 backend·verdict·점수·증거 불일치는 모두 `review_unavailable`로 닫힌다(fail-closed). 전이 결과는 다음 표로 요약된다.

| 조건 | 전이 | 기록되는 승인 상태 |
| :--- | :--- | :--- |
| `score >= 6` 그리고 `verdict ∈ {ready, almost}` 그리고 `I(r)=1` | `stop` | `accepted` |
| 양성이지만 `I(r)=0`(동일 모델군, 예: Codex-only의 fresh `spawn_agent` 리뷰) | `stop` | `provisional` |
| 양성이 아니고 라운드 예산 남음 | `continue` | — |
| Copilot 호환 구동(`backend=copilot`)이 양성인데 동일 모델군·검증 불가 | `escalate`(codex 또는 manual로 반대 계열 최종 승인) | 최종 승인자는 `accepted` 후보 |
| backend·판정·점수·증거·완료·범위 중 하나라도 불충분 | `review_unavailable` | 없음 |

`done`(실행자가 산출물을 다 씀)·`provisional`(동일 계열 양성)·`accepted`(교차 계열 양성 또는 결정론 검증기 통과)는 `tools/run_state.py`의 상태 열거형이다. `run_state.py`는 단계별 상태를 `.aris/runs/<run_id>.json`에 남기고 `accepted` 전이에는 **판정 id와 리뷰어 기록을 요구**한다. 재개(`— resume <run_id>`)는 첫 비승인 단계부터 다시 시작하며, `done`인데 미승인인 단계는 재심사한다.

**리뷰 품질 축 — `REVIEWER_DIFFICULTY`.**

| 수준 | 리뷰어가 보는 것 | 추가 장치 |
| :--- | :--- | :--- |
| `medium`(기본) | 실행자가 넘긴 컨텍스트 | 표준 MCP 리뷰 |
| `hard` | 같은 것 + 리뷰어 기억 | 라운드 간 리뷰어 의심 메모(`REVIEWER_MEMORY.md`), 반박·판정 토론 프로토콜 |
| `nightmare` | 리뷰어가 저장소를 **직접** 읽음(`codex exec`) | 실행자 필터링 불가, 리뷰어가 코드와 주장 일치를 독자 검증 |

**리뷰어 라우팅.** 기본은 Claude Code 호스트에서 Codex MCP의 `gpt-6-astra`(일반 호출 `xhigh`, 일곱 개 심층 감사 스킬만 `ultra`). `— reviewer:` 인자나 프로젝트 `.aris/reviewer.json`으로 `antigravity`(Gemini)·`grok`·`claude-code`·`copilot-native`(Copilot CLI의 `rubber-duck`, 호스트 이벤트로 실제 모델 id·비동일 계열 검증)·`oracle-pro`(GPT-5.5 Pro)·`llm-chat`(OpenAI 호환 HTTP)·`manual`로 바꿀 수 있다. Claude/OpenAI API가 없어도 Z.ai GLM·Kimi/Qwen/MiniMax·ModelScope 무료 DeepSeek·OpenRouter 등 **11개 대안 경로**가 있다. `copilot-native`처럼 모델 id를 호스트 이벤트에서 증명하는 경로는 선언값이 아니라 **재검증된 증거 아티팩트**로 점수·판정을 대조하며, 다르면 `review_unavailable`이다.

### D. 오케스트레이션 — 13개 명명 파이프라인과 "운전은 하되, 면죄는 못 한다"

README의 Contents가 세는 명명 워크플로는 W1(아이디어 발굴·방법 정련)·W1.5(실험 브리지)·W2(자동 리뷰 루프)·W3(논문 집필)·W4(반박)·W5(재투고)·W6(발표)·W7(증명 오케스트레이터)·Wiki·WM(메타 최적화)에 Effort·Assurance·Oracle을 더한 13개다. `research-pipeline` 하나가 이들을 묶는 전체 사슬이다.

```
/idea-discovery → /experiment-bridge → /result-to-claim (체크포인트)
  → /auto-review-loop → /paper-writing (선택, AUTO_WRITE)
```

`research-pipeline`의 기본 상수는 `MAX_PIVOTS = 1`, `AUTO_PROCEED = true`(체크포인트를 정보성으로 통과), `HUMAN_CHECKPOINT = false`, `REVIEWER_DIFFICULTY = medium`, `CODE_REVIEW = true`, `RESUMABLE = true`다. 단계 승인은 다음과 같이 고정된다.

| 단계 | `accepted`로 만드는 것 | 기록 리뷰어 |
| :--- | :--- | :--- |
| `idea-discovery` | Gate 1 교차 모델 심사단·신규성 검사 통과 | `codex-gpt-6-astra` + 스레드 id |
| `experiment-bridge` | 실험이 실제로 완료(결정론) | `deterministic:experiment-bridge` |
| `auto-review-loop` | 루프 양성 STOP(`score >= 6` 그리고 `ready`/`almost`) | `codex-gpt-6-astra` + 최종 리뷰 추적 id |
| `summary` | `NARRATIVE_REPORT.md` 생성(결정론) | `deterministic:summary` |
| `paper-writing` | 제출 감사 스크립트 `verify_paper_audits.sh` 종료 코드 0 | `deterministic:verify_paper_audits.sh` |

**비승인·감시 촉(heartbeat)의 경계.** 외부 스케줄러(`/loop`, `CronCreate`)는 멈춘 단계를 감지해 "계속 가라"고 재촉할 수만 있고, 작업이 충분하다고 판정할 수는 없다. `auto-review-loop`는 스스로 내부 루프를 돌며 리뷰어 스레드에 라운드 간 기억을 싣기 때문에 외부 타이머로 감싸는 것을 금지한다(타이머가 매번 새 스레드로 처음부터 재진입해 판정을 벽시계에 묶고 토큰만 쓰기 때문). 정체 판정은 `tools/iteration_log.py`가 맡는다. 각 틱의 새 발견 수 `n_t`가 0이면 정체 카운터가 누적된다.

$$
k_t = \mathbf{1}[n_t = 0] \cdot (k_{t-1} + 1)
$$

`k_t >= 2`이면 **구조적 전환**(파라미터가 아니라 구조 제약을 바꾸고 미시도 방향을 고른다), `k_t >= 4`이면 사람 주의로 올린다. 이 신호는 "방향을 바꿔라"일 뿐 "좋다"가 아니다. 서버 쪽 `tools/watchdog.py`는 학습·다운로드·루프 작업을 등록받아 상태 JSON을 주기적으로 내보내 침묵 사망을 `STALE`로 드러낸다(감지 전용, 판정하지 않음).

### E. Assurance 층 — 3층 주장 감사 체인과 결정론 사전검사

`ARIS_INTRO.md`가 "3-layer audit chain"이라 부르는 핵심 불변식은 **"실행자는 자기 무결성을 판단하지 않는다"**, 즉 무결성은 실행자가 아니라 교차 모델 심사단이 판정한다는 뜻이다.

| 층 | 스킬 | 묻는 것 | 시점 |
| :---: | :--- | :--- | :--- |
| 1 | `/experiment-audit` | 평가 코드가 정직한가(가짜 정답·자기 정규화 점수·유령 결과 없음) | 실험 전후 |
| 2 | `/result-to-claim` | 그 주장이 결과에서 과학적으로 따라오는가 | 결과 후, 집필 전 |
| 3 | `/paper-claim-audit` | 논문이 수치를 정직하게 보고했는가(제로 컨텍스트 새 리뷰어) | 제출 전 |
| 4 | `/citation-audit` | 모든 인용이 실재하는가·메타데이터가 맞는가·**그 주장을 실제로 뒷받침하는가** | 제출 전 |
| 5 | `/kill-argument` | 고도로 까다로운 영역위원장이 쓸 최악의 거절 단락을 견디는가 | 제출 전(이론·범위 주장 논문) |

층 4는 `/citation-crosscheck`(로컬 `.bib`과 웹 재조회를 눈먼 두 에이전트가 따로 읽고 결정론 게이트가 필드별 비교)와 `tools/citation_source_precheck.py`(명시된 로컬 소스에서 오프라인 인용 증거 패킷 생성)로 보강된다. `/integrity-forensics`는 Anti-Autoresearch의 적대 스윕을 SHA 고정 얇은 런처로 불러 `tools/forensics_gate.py`의 **타입 있는 게이트 + append-only 의무 원장**으로 바꾼다. 이 원장의 원칙은 세 가지다. 첫째, `CLEAN_GIVEN_EVIDENCE`는 `PASS`가 아니라 `NO_NEW_BLOCKER`로만 사상한다("스윕은 표시를 올릴 수 있어도 면죄는 못 한다"). 둘째, 사라진 발견은 의무를 자동으로 닫지 않는다(`UNRESOLVED_DISAPPEARANCE`로 결정론 기록) — "플래그를 없애라"고 받으면 모델은 숫자를 고치기보다 문장을 빨리 바꿔 쓴다. 셋째, 종결은 `resolve`(타입 있는 수정 + 해시된 증거 파일 + 검증자)나 `waive`(사람 서명)로만 가능하다.

**2단 증거 사전검사.** `tools/evidence_check.py`는 모델을 부르기 전에 주장이 인용한 증거가 실제로 존재하는지 기계적으로 확인한다. 주장 `c`가 파일 `f(c)`의 값 `v(c)`를 인용하면:

$$
\mathrm{pre}(c) = \mathbf{1}\left[ f(c) \in \mathcal{F} \wedge v(c) \in \mathrm{text}(f(c)) \right]
$$

`pre(c)=0`이면 환각 증거로 보고 모델 호출 없이 강등한다(1단계, 결정론·비용 0, 거짓 음성 쪽으로 기움). 2단계인 교차 모델 심사단은 "존재하지만 틀린" 주장만 다룬다. 같은 reconcile 패턴이 `idea_discovery_gate.py`(다섯 단계의 기록된 증거로 아이디어 보고서를 판정), `verify_paper_audits.sh`(제출 감사 종료 코드)에도 있다.

**Assurance 축.** 감사 엄격성을 깊이(depth)와 분리한 두 번째 축이다. `assurance: draft`(기본: 내용 감지기가 걸릴 때만 감사, 조용한 건너뛰기 허용)와 `assurance: submission`(`/proof-checker`·`/paper-claim-audit`·`/citation-audit`를 새 스레드에서 강제 실행하고, `verify_paper_audits.sh`가 비정상 종료하면 최종 보고서를 거부). 모든 필수 감사는 `PASS`/`WARN`/`FAIL`/`NOT_APPLICABLE`/`BLOCKED`/`ERROR` 중 하나의 판정을 반드시 내놓아야 하며 조용한 건너뛰기는 금지된다. 논문이 말하는 "5패스 과학 편집 파이프라인"과 렌더 PDF 시각 검사도 이 층에 속한다.

### F. Research Wiki — 타입 있는 지속 기억 그래프

파일 기반 지식 베이스 `research-wiki/`가 논문·아이디어·실험·주장을 노드로, 관계를 엣지로 누적한다(Karpathy의 LLM Wiki 패턴에서 출발).

$$
G = (V, E, \tau), \quad V = V_{\mathrm{paper}} \cup V_{\mathrm{idea}} \cup V_{\mathrm{exp}} \cup V_{\mathrm{claim}}, \quad |Q| \le 8000
$$

- 노드 4종: `paper:<slug>`, `idea:<id>`, `exp:<id>`, `claim:<id>`(claim은 `/proof-checker`가 태어나게 하고 정직한 PROOF 상태를 가진다).
- 엣지 8종(`graph/edges.jsonl` 단일 저장): `extends`, `contradicts`, `addresses_gap`, `inspired_by`, `tested_by`, `supports`, `invalidates`, `supersedes`. 각 페이지의 `## Connections`는 그래프에서 자동 생성하며 손으로 고치지 않는다.
- `query_pack.md`는 `/idea-creator`에 먹이는 압축 요약으로 **8,000자 상한**이 있다. `gap_map.md`는 안정 id(G1, G2, …)로 분야 공백을 추적한다.
- 하위 명령은 `init|ingest|sync|query|update|lint|stats`이며, 모든 작업이 도우미 `tools/research_wiki.py`(1,754줄)를 정규 사슬로 찾아 부른다. 경로를 하드코딩하면 프로젝트에 `tools/`가 없을 때 조용히 실패해 실제 사용자의 위키가 일주일간 비어 있던 사례가 있었다.
- **자가 중독 방지 캡처 필터**. 아이디어·주장·실험 메모를 영구 노드로 저장하기 전 `tools/capture_filter.py -`가 운영 잡음(환경 실패·일시 오류·부정적 도구 주장)을 걸러낸다. "codex가 X를 못 한다" 같은 문장이 매 영구 세션에 로드돼 오래도록 자신을 반박하는 것을 막으려는 것이다. 반대로 "실패한 아이디어 → 반복 금지 기억"은 좋은 방향으로 남긴다.

### G. Effort·권한·공급망 통제 — 비용과 신뢰의 경계

**Effort 4단계.** 모든 스킬이 `— effort: lite | balanced | max | beast`를 받아 폭·깊이·라운드·시드·감사 깊이를 조절한다. 토큰 비용은 기본값 대비 대략 다음과 같이 움직인다.

$$
C(e) \approx \kappa_e \cdot C_{\mathrm{base}}, \qquad \kappa_{\mathrm{lite}} \approx 0.4, \quad \kappa_{\mathrm{balanced}} = 1, \quad \kappa_{\mathrm{max}} \approx 2.5, \quad \kappa_{\mathrm{beast}} \in [5, 8]
$$

어느 수준에서도 바뀌지 않는 **하드 불변식**이 있다. 리뷰어 추론 강도 하한(일반 `xhigh`, 심층 감사 `ultra`), DBLP/CrossRef 인용 검사 켜짐, 리뷰어 독립성 켜짐, 실험 무결성 켜짐, sanity check 켜짐, 필수 감사 판정 방출은 항상이다. `lite`/`balanced`는 `draft`, `max`/`beast`는 `submission` assurance를 암시하지만 사용자가 독립적으로 덮어쓸 수 있다(과거 `effort: beast`가 내용 감지기의 조용한 건너뛰기로 세 제출 감사를 다 건너뛴 신고가 있었기 때문).

**프롬프트 인젝션·자기 수정 방어.**

- `tools/threat_scan.py`는 문맥으로 재주입되는 내용(MEMORY·위키 노드/엣지·`query_pack`·검색 논문 초록·커뮤니티 PR 스킬)을 정규식으로 먼저 검사한다(1층, 모델 없음, fail-closed). 2층은 교차 모델 심사단이다. "깨끗한 스캔은 안전 면죄가 아니라 알려진 나쁜 문자열의 부재"다.
- `tools/provenance.py`는 자동 작성 산출물에 `{author_model, reviewer_model, verdict_id, content_hash}`를 찍는다. 교차 계열 승인 없는 자동 경영(curation)은 불가능하다. Codex-only 작업은 `stamp_provisional()` 영수증만 남기며 자동 편집 권한을 주지 않는다.
- `/meta-optimize`(읽기 전용 생산자)와 `/meta-apply`(유일한 코퍼스 변이 권한자)를 분리한다. `/meta-apply`는 사람이 승인한 패치만 새 교차 모델 심사단 PASS 뒤에 착륙시킨다. `templates/claude-hooks/corpus_write_guard.py`는 `PreToolUse` 훅으로 Bash 리다이렉션·`sed -i`·`tee`·`cp/mv`에 의한 스킬 코퍼스 쓰기를 거부한다. README는 이 훅을 "정규식 블랙리스트이며 샌드박스가 아니다"라고 명시한다(난독화된 쓰기는 우회 가능, 방어는 provenance와 사람 승인으로 심화).
- 컨텍스트 비대 방지로 `/meta-optimize`가 산출물을 쓰는 동안 다른 단계가 출력 접기·출력 예산을 쓰며, `research-pipeline`은 `RENDER_HTML`·`COMPACT` 같은 비차단 선택지를 둔다.

### H. 설치·실행 커맨드

```bash
# 1) 설치(권장: 프로젝트 지역 flat 심볼릭 링크)
git clone https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep.git
bash Auto-claude-code-research-in-sleep/tools/install_aris.sh ~/your-project
#   선택 설치: --list-groups, --groups review-loop,paper-core, --skills research-pipeline, --exclude X, --all
#   매니페스트 .aris/installed-skills.txt, 새 업스트림 스킬은 개별 확인(--add-new/--skip-new)

# 2) 리뷰어(Codex MCP) 등록 — codex-cli 0.154가 codex mcp-server를 제거해 자체 브리지를 쓴다
npm install -g @openai/codex && codex login
claude mcp add codex -s user -- python3 "$(pwd)/Auto-claude-code-research-in-sleep/mcp-servers/codex-exec/server.py"
#   확인: claude mcp list  →  codex: … ✔ Connected
#   전에 등록해 둔 codex가 있으면: claude mcp remove codex -s user 후 재등록

# 3) 플러그인으로 설치(택 1)
claude plugin marketplace add wanshuiyin/Auto-claude-code-research-in-sleep
claude plugin install aris@aris
#   Claude Code 안에서 /aris:setup 1회 → 번들 codex-exec 브리지 등록 + 헬퍼 해석 지점 연결

# 4) 업데이트
cd Auto-claude-code-research-in-sleep && git pull && bash tools/smart_update.sh --apply
#   Codex 미러 프로젝트: bash tools/install_aris_codex.sh ~/your-codex-project --reconcile

# 5) 사용
/research-pipeline "factorized gap in discrete diffusion LMs"
/research-pipeline "improve method X" — ref paper: https://arxiv.org/abs/2406.04329, base repo: https://github.com/org/project
/research-implement-feature "add KV-cache reuse to the decoder" — base repo: https://github.com/org/project
/rebuttal "paper/ + reviews" — venue: ICML, character limit: 5000
/paper-slides "paper/"        # Beamer PDF + PPTX + 발표 노트 + Q&A 준비
/paper-poster-html "paper/"   # 측정 게이트를 통과한 HTML/CSS 포스터 → 인쇄 PDF
/auto-review-loop "topic" — difficulty: nightmare, reviewer: oracle-pro
#   개별: /research-lit, /idea-creator, /novelty-check, /experiment-bridge, /paper-writing, /research-wiki init
#   야간 무인: /research-pipeline "…" — AUTO_PROCEED: true, human checkpoint: false, effort: balanced

# 6) 검증(저장소 자체)
pytest tests/ -q
```

야간 무인 실행을 위해 README가 제시하는 선택 스니펫은 `.claude/settings.local.json`의 `permissions.allow`에 `mcp__codex__codex`·`mcp__codex__codex-reply`·`Write`·`Edit`·`Skill(auto-review-loop)`를 넣어 **권한 프롬프트를 끄는 것**이다. 편의의 대가로 권한이 넓어지므로, 비용·권한이 통제된 프로젝트에서만 쓰는 것이 맞다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 정량 요약(2026-12-25 22:44~22:52 KST `gh api`·트리 API·얕은 클론 실측)

| 항목 | 값 |
| :--- | :--- |
| 스타 / 포크 / 워처 | 21,318 / 1,686 / 31 |
| 열린 이슈 / 릴리스 / 태그 | 108 / 46 / 46 |
| 생성 / 최근 push / 기본 브랜치 | 2026-03-10 07:31 UTC / 2026-12-24 10:10 UTC / `main` |
| 누적 커밋 / 기여자 | 1,406 / 100명(상위 한 명 703) |
| 라이선스 / 주 언어 | MIT / Python(2.34 MB)·Shell·HTML·PowerShell |
| 저장소 크기 / 파일 수 / 블롭 합 | 34,975 KB / 788개 / 39.42 MB |
| 최신 릴리스 | `v0.4.28`(2026-09-28, ARIS-Code CLI, 자산 다운로드 3,011; 46개 릴리스 합계 21,051) |
| README 분량 | 1,852줄·247,086 B(+중국어판 208,489 B) |
| 본선 스킬 / 스킬 디렉터리 | 88개 SKILL.md / 92개 디렉터리 |
| Codex 미러 / 동결 오버레이 | 88개 SKILL.md / 8·15개 |
| 공용 계약 문서 | 32편(`skills/shared-references/`) |
| MCP 서버 / 선택 설치 그룹 | 12개 / 10그룹(88스킬) |
| 테스트 파일 / 테스트 함수 / CI | 88개 / 1,041개 / Linux+macOS pytest(20분 제한)+워크플로 5개 |
| 논문 | arXiv:2605.03042v1(2026-05-04), HF Daily Paper #1 배지, 3계층(execution·orchestration·assurance) |

### B. 기술 보고서(2026-05)와 현재 저장소(2026-12)의 대조

| 항목 | arXiv:2605.03042(초안) | 현재 `main`(12-24) |
| :--- | :--- | :--- |
| 스킬 수 | "more than 65 reusable Markdown-defined skills" | **88** (README "88 composable", "88+", 카탈로그 88) |
| 엔드투엔드 워크플로 | 5개 | 13개 명명(W1~W7, Wiki, WM + Effort/Assurance/Oracle) |
| 리뷰어 기본 | 다른 모델군 리뷰어 권장 | Codex MCP `gpt-6-astra` xhigh(심층 감사 `ultra`), 11개 대체 경로, `copilot-native` 호스트 증거 검증 |
| 감사 장치 | 3단 증거-주장 감사, 5패스 편집, 수학 증명 검사, PDF 시각 검사 | 위 + `/citation-audit`·`/citation-crosscheck`·`/kill-argument`·`/integrity-forensics`, `evidence_check.py`, append-only 의무 원장, `verify_paper_audits.sh` |
| 자기 개선 | 프로토타입 루프 | `/meta-optimize`(읽기 전용 생산자)·`/meta-apply`(권한 착륙 게이트)·provenance·`corpus_write_guard` 훅 |
| 평가 데이터 | 보고서 본문에 실험 결과 없음 | "Score Progression"(5.0→7.5), 커뮤니티 논문 3편(AI 리뷰 신호), AutoResearch Arena(8프레임워크×5과제, 공동 구축) |

Hugging Face 논문 페이지에서 리뷰어 한 명이 "논문에 실험·결과가 하나도 없다"고 지적했고, 제1저자는 "이 보고서는 주로 동기와 설계를 담았고 결과는 커뮤니티 생성 논문으로 공개된다"고 답했다. 보고서는 arXiv v1 하나뿐인 기술 보고서(cs.SE·cs.AI)이며 동료 심사 벤치마크 논문이 아니다. 이 점은 4절의 평가 한계로 이어진다.

### C. 저장소가 스스로 보고하는 수치와 실제로 측정되는 것

- **점수 궤적(README "Score Progression", 실제 실행 1건)**: 초기 5.0/10 → R1 6.5 → R2 6.8 → R3 7.0 → R4 **7.5/10**, 4라운드 동안 자율로 GPU 실험 20회 이상 수행, 내러티브 재프레이밍, 재현 실패한 주장 폐기. 평균 상승은 라운드당 +0.625점이다.
- **논문 집필 루프**: 4/10 → 8.5/10(2라운드) 사례를 README가 제시한다. `ARIS_INTRO.md`는 같은 실행의 최종본이 8페이지 본문(ICLR 9페이지 상한), overfull `\hbox` 0, ICLR 형식 준수라고 적는다.
- **커뮤니티 쇼케이스 3편**: CS 논문 투고(CSPaper AI 리뷰 8/10 "Top 50% of accepted papers"), AAAI 2026 투고(Stanford Agentic Reviewer 7/10), UAV-CC(IEEE TGRS 심사 중). README는 **"이 점수는 AI 리뷰 신호이지 학회 채택이 아니며, ARIS가 AI 리뷰 루프를 통해 최적화하므로 높은 AI 점수는 예상된 부산물"** 이라고 명시한다.
- **AutoResearch Arena**: 8개 자동 연구 프레임워크(ARIS·AI-Scientist-v2·AI-Researcher·AutoResearchClaw·DeepScientist·Dr. Claw·EvoScientist·VeriLoop)를 도커에서 각자 네이티브 워크플로로 돌려 최종 결과 + 증거 연결 6개 과정 차원(계획 품질·실행 견고성·증거-결론 폐합 등)으로 채점하는 리더보드. "우리도 구축에 참여했다"고 README가 밝히므로 독립 평가로 보기 어렵다.
- **기계적으로 측정되는 것**: 88개 테스트 파일의 1,041개 테스트 함수(Linux·macOS CI), 12개 MCP 브리지의 계약 테스트(호스트 이벤트·모델군 판정·전이표), 스킬 인벤토리·그룹 카탈로그 완전성 검사(모든 `skills/<name>/SKILL.md`가 정확히 한 번 등장), Codex 미러 패리티 검사. 이들 테스트는 **도우미 코드와 문서 계약**을 검증하며, 스킬 산문을 따르는 모델 행동 자체를 측정하지는 않는다.

### D. 같은 영역의 다른 접근과 비교

| 축 | ARIS | Academic Research Skills(`Imbad0202`, 아카이브 92편급·57.9k 별) | PaperOrchestra(`google-research`, 1.5k 별) | AI Scientist / Karpathy autoresearch류 | 일반 단일 에이전트 스킬 팩 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 단위 | 88개 Markdown 스킬, 13개 파이프라인, 플러그인·CLI | 5개 스킬·35개 모드, 10단계 오케스트레이션 | 5개 에이전트 고정 데이터흐름(원고 조립) | 아이디어→실험→논문 단일 루프 | 스킬 묶음(연구 전용 아님) |
| 리뷰 독립성 | **실행자와 다른 모델군을 게이트로 강제**(동일 계열은 `provisional`) | 단계 경계의 무결성 게이트, 인용 실재 게이트 | 리뷰어-인-더-루프 + 자기 평가자 | 주로 동일 모델 자기 개선 | 없음 또는 선택 |
| 근거 감사 | 3층 주장 체인 + 인용·반박·킬 아규먼트 + append-only 의무 원장 + 결정론 사전검사 | M1–M7 실패 체크리스트, 위험 계층 표본, 인용 실재·위치 앵커 감사 | 인용 레지스트리(Semantic Scholar 대조), BibTeX·인용맵 | 아마추어적 자동 심사 | 없음 |
| 지속 기억 | 연구 위키(4노드·8엣지·8,000자 쿼리 팩), 캡처 필터 | 소재 여권·재현 잠금, 프로젝트 내부 파일 | 없음(입력 2문서 중심) | 없음 | 없음 |
| 정지 조건 | 실행 가능한 전이표(score≥6 ∧ ready/almost, 최대 4라운드, `review_unavailable`) | 단계별 사람 확인·게이트 통과 | 평가자 점수 천장 오르기 | 점수·로그 휴리스틱 | 없음 |
| 확장 표면 | 12개 MCP 브리지, 8개 호스트, Rust CLI, 46개 릴리스 | Claude Code 플러그인 중심 | Python·Gemini/OpenAI/Vertex·Streamlit | Python 단일 스크립트 계열 | 호스트별 |
| 라이선스·비용 | MIT, 토큰 0.4×~5–8×·GPU 별도, 리뷰어 유료 API | CC BY-NC 4.0, 모드별 토큰 예산 | Apache-2.0, 모델·API 비용 | MIT 계열, GPU·API 비용 | 다양 |
| 평가 근거 | 보고서에 실험 0, AI 리뷰 점수·커뮤니티 3편·Arena 공동 구축 | 인용·환각 문헌 통계와 자체 스트레스 테스트 인용 | 200편 역설계 자기 벤치마크 | 워크숍 블라인드 리뷰 1건 등 | 없음 |

ARIS의 차별점은 **교차 모델 독립성을 산문이 아니라 실행 가능한 상태 전이로 만들고, 부정적 증거(의무 원장)를 append-only로 붙잡고, 무인 루프의 "운전"과 "면죄"를 분리한 것**이다. 대가로 스킬 수·문서량·설정면이 매우 크고, 평가의 독립성이 약하다.

### E. Effort·assurance 비용표(문서 계약 값)

| effort | 대략 토큰 배수 | 암시 assurance | 필수 감사 |
| :--- | :---: | :--- | :--- |
| `lite` | ~0.4× | `draft` | 내용 감지기 매칭 시에만 |
| `balanced`(기본) | 1× | `draft` | 위와 같음 |
| `max` | ~2.5× | `submission` | 모든 필수 감사가 판정 방출, 최종 보고서는 `verify_paper_audits.sh` 통과 시 |
| `beast` | 5–8× | `submission` | 위 + 최종 보고서 `submission-ready` 태그 |

리뷰어 비용은 effort와 무관하게 고정 하한(`gpt-6-astra` xhigh, 심층 감사 `ultra`)이다. README의 CLI 변경 기록이 밝히는 모델 단가는 Opus 5 $5/$25, Fable/Mythos 계열 $10/$50(Mythos 클래스, 100만 토큰 기준으로 읽힘), `gpt-6-astra` $10/$50(캐시 쓰기 $12.50, 읽기 $1) 수준이다. 하룻밤에 20회 이상 GPU 실험과 여러 라운드의 ultra 감사를 돌리면 토큰·GPU 비용이 선형 이상으로 커진다.

---

## 4. 한계점 및 실패 모드 (Limitations & Trade-offs)

1. **독립 평가가 없다.** arXiv:2605.03042는 실험이나 결과 표가 없는 기술 보고서이고, HF 논문 페이지에서 그 점이 직접 지적됐다. GitHub의 "Score Progression 5.0→7.5"와 "4/10→8.5/10"은 저자가 고른 사례 1건씩이며, 리뷰어는 ARIS가 최적화하는 바로 그 AI다. README 스스로 "AI 점수는 신호이지 채택이 아니며, 높은 AI 점수는 루프의 예상 부산물"이라고 말한다 — **굿하트의 법칙**이다. 커뮤니티 3편은 투고·심사 중이고, AutoResearch Arena는 ARIS 측이 공동 구축했다. 사람 리뷰어·학회 채택·실제 연구 생산성을 비교한 통제 실험은 아직 없다.
2. **리뷰어 독립성은 규약과 부분적 집행이다.** `review_gate.py`는 모델군 비교와 전이만 결정론으로 집행하고, "리뷰어가 실행자의 요약 없이 원문을 읽었는가"는 스킬 산문과 리뷰어의 성실성에 맡긴다. `medium` 난이도에서는 실행자가 리뷰어 컨텍스트를 고를 수 있고, `hard`의 라운드 간 리뷰어 기억(`REVIEWER_MEMORY.md`)은 같은 스레드를 재사용한다. `ARIS_INTRO.md`는 "모든 라운드는 새 codex 스레드를 쓰고 `codex-reply`를 절대 쓰지 않는다"고 적지만, 현재 `auto-review-loop/SKILL.md`는 "리뷰어가 라운드 간 기억을 한 `threadId`(`codex-reply`)에 싣는다"고 적는다. 같은 문서 안에서도 서로 어긋나는 표기다.
3. **게이트 문턱과 라운드 예산이 관대하다.** 양성 문턱은 6/10이고 최대 4라운드이며, 판정은 한 명의 리뷰어가 내린다. "ready/almost"와 6점의 조합은 "제출 가능"이라기보다 "경계선 통과"에 가깝다. 게이트의 종료 코드·전이표는 강제력이 있지만, 오케스트레이터 LLM이 그 도우미를 **실제로 호출하는지**는 호스트·모델 준수에 달려 있고, 테스트 1,041개는 도우미·문서 계약을 검증할 뿐 스킬 산문의 준수율은 측정하지 않는다.
4. **Markdown 전용 스킬과 넓은 Bash 권한.** 상당수 스킬의 `allowed-tools`가 `Bash(*)`를 포함하고, 실험 브리지는 코드 작성·GPU 배포·수집을, 야간 무인 실행은 권한 프롬프트를 끄는 스니펫(`Write`·`Edit`·`mcp__codex__codex` 자동 허용)을 권한다. 스킬 자체는 런타임 샌드박스가 아니므로, 잘못된 지시·오염된 컨텍스트·실행자 실수는 그대로 파일 쓰기·원격 SSH 실행으로 이어질 수 있다. `corpus_write_guard.py` 역시 README가 인정하듯 정규식 블랙리스트이며 샌드박스가 아니다(난독화 우회 가능).
5. **프롬프트 인젝션·공급망 표면이 넓다.** 웹 논문 초록·로컬 PDF·Zotero/Obsidian 노트·연구 위키 노드·커뮤니티 PR이 작성한 `SKILL.md`가 모두 컨텍스트로 재주입된다. `threat_scan.py`는 정규식 1층(의미적 오염은 교차 모델 심사단에 의존)이고, 스킬 설치는 업스트림 `main`을 신뢰한다. 커뮤니티 스킬은 코어 워크플로에 자동 연결되지 않지만, PR이 머지되면 선택 설치·전체 설치 사용자의 코퍼스에 들어간다. 108개 열린 이슈와 주 1~2회 머지되는 속도는 감사 부담을 키운다.
6. **비용이 크고 공개 수치가 없다.** effort `beast`는 기본의 5–8배 토큰, 심층 감사는 `ultra` 추론, 야간 실행은 GPU 실험 20회 이상을 요구한다. GPU는 원격 SSH·로컬·Vast.ai(유료 온디맨드)·Modal(서버리스) 중 선택이며, 리뷰어는 `gpt-6-astra`·GPT-5.5 Pro Oracle 같은 유료 API다. 저장소는 실행당 토큰·GPU 시간·비용의 실측 표를 공개하지 않는다. "무료로 쓸 수 있는 대안 경로 11개"도 모델·브리지마다 쿼터와 인증 부담이 다르다.
7. **외부 모델·CLI 변동에 취약하다.** `codex-cli 0.154`가 `codex mcp-server`를 제거하자 모든 Codex 리뷰 호출이 죽어 자체 `codex-exec` 브리지를 급히 넣어야 했다. 모델 이름은 `gpt-5.6-sol` → `gpt-6-astra`, Opus 4.8 → Opus 5 → Fable 5.1처럼 몇 달 단위로 갈리고, `gpt-6-astra`의 폴백 사슬·`ultra` 등급·가격표를 문서와 테스트가 계속 따라가야 한다. 리뷰어를 쓸 수 없으면 `REVIEW_UNAVAILABLE`로 닫히는 fail-closed 설계는 안전하지만, 그 순간 파이프라인은 멈춘다.
8. **문서 드리프트가 잦다.** README는 스킬 수를 81(7월 변경 기록)·82("all 82 skills unchanged", Codex 공지)·83(`v0.4.25` CLI 번들)·88(현재)로 섞어 쓰고, `ARIS_INTRO.md`의 스킬 표는 합이 82인데 제목은 "The 88 Skills"이며, "모든 리뷰는 새 스레드" 서술은 `auto-review-loop`의 스레드 재사용과 충돌한다. 기술 보고서의 "65+"도 현재와 맞지 않는다. CLI 문서는 `aris-code` 브랜치로 이동해 루트 `docs/ARIS-Code-README_EN.md`는 안내 문구만 남았다. 저장소가 빠르게 변하므로 인용 시 날짜와 커밋을 함께 밝혀야 한다.
9. **유지보수 집중과 범위 한계.** 1,406커밋 가운데 핵심 기여자 한 명이 703, 상위 5명이 대부분을 차지한다(기여자 100명 중 다수는 소규모 PR). 열린 이슈 108개, 릴리스 46개(2026-09-28 이후 새 릴리스 없이 `main`은 계속 전진), 미완·동결 오버레이(`skills-codex-claude-review`·`-gemini-review`는 레거시 동결)와 퇴역 스킬 스텁이 남아 있다. ML/LLM 연구 워크플로에 강하게 최적화돼 있고, 이론·특허·로보틱스(`idea-discovery-robot`·`dse-loop` 등 도메인 어댑터)는 상대적으로 얇다. Windows는 PowerShell 설치기를 따로 두지만 일부 경로는 미확인으로 표시된다(예: Windows 멀티라인 붙여넣기 수정 "pending confirmation").
10. **연구 윤리·책임의 경계.** 논문·리뷰·반박·발표 자료를 에이전트가 대량으로 만들 수 있어 학회·저널의 AI 사용 공개 규정, 인용 정확성, 표절·자기 표절, 데이터·코드 재현성 검토가 사람에게 남는다. 인용 감사(DBLP/CrossRef 대조·실재 게이트)는 환각을 줄이지만 "실재하지만 주장을 뒷받침하지 않는 인용"이나 연구 아이디어의 독창성·중요성을 보증하지 않는다. "submission-ready"는 `verify_paper_audits.sh`를 통과했다는 내부 표시일 뿐, 투고 판단과 책임은 저자의 몫이다.
11. **자기 최적화의 위험.** 메타 루프(`meta-optimize`→`meta-apply`)는 사람 승인과 교차 모델 심사단, append-only 의무 원장, 캡처 필터로 자기 중독을 막으려 하지만, 이는 모두 "규약을 지켰음"을 기록하는 장치다. 장기적으로 스킬 코퍼스가 리뷰어가 좋아하는 형태로 드리프트할 위험(굿하트)은 남아 있으며, 이 위험을 측정한 외부 연구는 아직 없다.

---

## 5. 연구 및 실무 활용 포인트 (Research Impact)

- **"교차 모델 독립성"을 상태 전이표로 만든 패턴.** `review_gate.py`의 `evaluate_transition()`은 점수·판정·모델군·완료·범위·증거를 하나의 결정론 함수로 넣고 `stop`/`continue`/`escalate`/`review_unavailable`을 돌려준다. 같은 아이디어를 다른 자율 루프(코드 리뷰·보안 감사·데이터 라벨링 QA)에 옮길 때는 ① 승인 술어(문턱과 어휘를 AND로 묶기), ② 모델군 유도와 교차성 요구, ③ 동일 계열 양성을 `provisional`로 구분, ④ 미완·불일치는 fail-closed, ⑤ 판정 id·리뷰어·내용 해시 기록을 그대로 복제하면 된다. 규약을 산문이 아니라 테스트 가능한 코드로 두는 것이 핵심이다.
- **"운전(drive)과 면죄(acquit)의 분리".** 루프·하트비트는 방향을 바꾸고 재촉할 수만 있고, 작업이 충분하다고 선언할 수 없다. 정체 카운터(`k>=2` 구조 전환, `k>=4` 사람 호출), 외부 타이머 금지, 교차 모델 심사단만 양성 판정 — 이 분리는 장시간 무인 에이전트를 설계할 때 가장 값싼 안전장치다. "조용한 건너뛰기 금지"와 "감사 판정은 항상 방출"도 함께 가져갈 만하다.
- **부정적 증거를 붙잡는 append-only 원장.** `forensics_gate.py`는 발견이 사라져도 의무를 자동으로 닫지 않고 `UNRESOLVED_DISAPPEARANCE`로 남기며, `CLEAN_GIVEN_EVIDENCE`를 통과가 아니라 "새 차단 요인 없음"으로만 사상한다. 모델이 "플래그를 없애라"는 압력에 문장을 바꿔 대응하는 것을 막는 구조로, 리뷰·감사·평가 파이프라인 전반에 일반화할 수 있다.
- **값싼 결정론 사전검사 + 비싼 교차 모델 판정의 2단 게이트.** `evidence_check.py`처럼 인용 파일 존재·문자열 포함 여부를 모델 없이 먼저 확인해 환각을 거르고, 남은 "존재하지만 틀린" 경우만 심사단에 올린다. 비용을 줄이면서 fail-closed를 유지하는 좋은 분업이고, `idea_discovery_gate.py`·`verify_paper_audits.sh`도 같은 패턴이다.
- **지속 기억을 타입 있는 그래프와 예산으로 닫기.** 4노드·8엣지 위키, 쿼리 팩 8,000자 상한, `capture_filter` 자가 중독 방지, 실패 아이디어의 반복 금지 기억은 연구·프로젝트 메모리를 에이전트에 물릴 때 바로 참고할 수 있는 최소 계약이다. 특히 "운영 잡음(도구 결함 주장·일시 오류)은 영구 노드로 저장하지 않는다"는 규칙은 어떤 메모리 시스템에도 필요하다.
- **비용·권한 통제를 문서 계약으로.** effort 4단계의 토큰 배수, assurance 2축, 리뷰어 등급 하한 불변식, 모델 단가 공개, 야간 자동 승인 스니펫의 권한 목록은 "더 깊게"와 "더 엄격하게"와 "더 많이 권한 주기"를 서로 다른 축으로 분리한 사례다. 무인 실행을 도입할 때 가장 먼저 정해야 할 세 축이기도 하다.
- **실무 진입점(최소 비용 경로 추천).** (1) 88개를 다 설치하지 말고 `--list-groups`로 `lit-search`·`review-loop`부터 고른다, (2) Codex CLI 로그인이 있으면 `codex-exec` 브리지를 등록하고 없으면 ModelScope/무료 계열 리뷰어로 교차성을 만든다, (3) `/research-lit` → `/idea-discovery` → `/experiment-bridge`를 `effort: lite`로 먼저 돌려 워크플로와 산출물을 확인한다, (4) 실제 제출 직전에만 `effort: max`·`assurance: submission`으로 올려 `verify_paper_audits.sh`를 통과시킨다, (5) GPU 비용이 부담되면 실험 단계는 `AUTO_DEPLOY: false`·`HUMAN_CHECKPOINT: true`로 사람 확인을 끼운다.
- **연구·교육 활용.** 교차 모델 리뷰가 동일 모델 자기 개선 대비 오류 검출·점수 보정에 주는 효과, "운전/면죄 분리"가 굿하트와 허위 완료 보고를 얼마나 줄이는지, append-only 원장·결정론 사전검사가 비용과 오탐에 미치는 영향을 측정하는 실험의 좋은 기준선(reference harness)이 된다. 자율 연구 시스템을 비교 평가할 때는 점수 궤적이 아니라 **증거 연결(evidence-conclusion closure), 재현율, 비용, 사람 개입 횟수**를 봐야 한다.
- **조회 기준과 미검증 범위.** 이 문서의 수치·동작은 2026-12-25 22:44~22:52 KST `gh api`·트리 API·`main` 커밋 `d2d7484` 얕은 클론의 README·`docs/SKILLS_CATALOG.md`·`skills/`·`tools/` 소스와 arXiv:2605.03042·HF 논문 페이지로 확인했다. 저장소 테스트 1,041개나 파이프라인을 직접 실행해 재측정하지는 않았다(Codex CLI·LaTeX·GPU·유료 API가 필요하다). 저장소가 매일 바뀌므로 인용 시 날짜를 밝혀야 한다.
