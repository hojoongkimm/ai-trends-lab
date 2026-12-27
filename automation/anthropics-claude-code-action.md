# 🎫 Claude Code Action (anthropics/claude-code-action): `@claude` 한 번으로 PR·이슈를 처리하는 공식 GitHub Action — 자동 모드 감지, 권한 경계, OIDC 연합 인증, 구조화 출력

- **Repository**: [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action) · 사용법 [docs/usage.md](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md) · 보안 [docs/security.md](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md) · 마이그레이션 [docs/migration-guide.md](https://github.com/anthropics/claude-code-action/blob/main/docs/migration-guide.md) · 설정 [docs/setup.md](https://github.com/anthropics/claude-code-action/blob/main/docs/setup.md) · 솔루션 [docs/solutions.md](https://github.com/anthropics/claude-code-action/blob/main/docs/solutions.md) · 예제 [examples/](https://github.com/anthropics/claude-code-action/tree/main/examples) · [`base-action`](https://github.com/anthropics/claude-code-base-action) · 동반 액션 [agent-approval-check](https://github.com/anthropics/claude-code-action/tree/main/agent-approval-check)
- **Stars**: ⭐ 11,052 (forks 2,422, watchers 69, open issues 1,031, created 2025-05-19 15:26 UTC, last push 2026-12-24 04:04 UTC, 기본 브랜치 `main`, 누적 커밋 **919개**, 기여자 **145명**(상위 `actions-user` 427·`ashwin-ant` 178·`mhegazy` 47·`ltawfik` 30·`km-anthropic` 21), 릴리스 **362개**·태그 약 365개 — GitHub Releases의 "latest" 표시는 이동 태그 `v1`("Claude Code GitHub Action v1.0", 2025-08-26 17:01 UTC)이지만 실제 최신 패치 릴리스는 **`v1.0.298`**(2026-12-12 02:23 UTC)이고 `v1` 태그가 그 커밋(`bbf0250`)을 가리킨다. GitHub 언어 **TypeScript**(1.46 MB)·Python(66.8 KB)·Shell(17.1 KB)·JavaScript(8.8 KB), **MIT**(`LICENSE`, 1,070 B), 저장소 크기 4,257 KB; 2026-12-27 12:55~13:10 KST `gh api`·얕은 클론(`a1c1ca9`, 12-24 04:04 UTC) 실측. 같은 날 07:50 KST 조회 값은 10,997 별·포크 2,420이었다.
- **Category**: `Automation` / CI-Native Coding Agent · GitHub Actions · Permission Boundary · OIDC Workload Identity · Structured Automation
- **Project**: Anthropic의 공식 **Claude Code GitHub Action**("A general-purpose Claude Code action for GitHub PRs and issues"). `.github/workflows/*.yml`에서 `uses: anthropics/claude-code-action@v1`로 불러, ① 댓글·리뷰의 `@claude` 멘션, ② 이슈 할당(`assignee_trigger`), ③ 이슈 라벨(`label_trigger`), ④ `prompt` 입력을 가진 자동화 워크플로에 반응한다. 코드 질문·PR 리뷰·간단한 수정·리팩터링·기능 구현을 하고, 진행 상황 체크박스를 단 **단일 추적 코멘트**를 계속 갱신하며, `--json-schema`로 검증한 JSON을 Action 출력(`structured_output`)으로 넘긴다. 실행은 사용자의 GitHub 러너 안에서 이뤄지고 모델 호출만 선택한 제공자(Anthropic 직접 API·Bedrock·Vertex AI·Microsoft Foundry)로 나간다. `base-action/`은 별도 npm 패키지 `@anthropic-ai/claude-code-base-action`으로도 배포된다.
- **License / Runtime**: **MIT**. 합성(composite) Action으로, Bun **1.4.4**(`oven-sh/setup-bun` v2.2.0을 SHA 고정)를 설치하고 `bun install --production` 뒤 `bun run src/entrypoints/run.ts`로 진입한다. 내부에서 Claude Code CLI를 런타임에 설치하며(`path_to_claude_code_executable`로 대체 가능), SDK는 `@anthropic-ai/claude-agent-sdk ^0.3.358`·`@modelcontextprotocol/sdk ^1.32.0`·`@octokit/rest ^21.1.1`·`zod ^4.6.6` 등. Node 타입 ^20, TypeScript ^5.8.3.
- **Key Themes**: 입력 **41개**·출력 **6개**(`conclusion`·`execution_file`·`branch_name`·`github_token`·`structured_output`·`session_id`), **자동 모드 감지**(`tag`/`agent`), 트리거 판정(정규식 단어 경계·할당·라벨), 쓰기 권한 행위자 검사, **fork PR 기본 건너뜀**(`allow_fork_prs=false`), 신뢰하지 않는 PR 제한(`restrict_untrusted_prs=true`), PR에서 **기본 브랜치 설정 파일 복원**(`.claude/`·`.mcp.json`·`CLAUDE.md`·`AGENTS.md`·`.husky/` 등), **auto 권한 모드** 기본값과 6가지 예외, 3가지 모델 인증 계열 + **GitHub OIDC 워크플로 아이덴티티 연합**, 추적 코멘트·진행 체크박스·인라인 코멘트 버퍼/분류(`classify_inline_comments`), 커밋 서명(GitHub API 또는 SSH 키), MCP 서버 자동 설치, 플러그인·마켓플레이스, 토큰 수명(`always()` 단계에서 회수), `workflow-hardening.yml` CI, 테스트 82파일·**1,424개 테스트 케이스**

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & System Problems)

코딩 에이전트를 CI에 넣는 일은 "봇이 PR에 코멘트를 다는 것"이 아니다. **신뢰할 수 없는 입력(누구나 쓸 수 있는 이슈·PR 본문)과 저장소 쓰기 권한과 과금되는 LLM 키가 같은 잡 안에 공존**한다. `claude-code-action`이 겨냥하는 병목은 일곱이다.

1. **이벤트 자체가 사용자 인터페이스다.** 사용자는 새 CLI를 배우지 않는다. 이슈나 PR 댓글에 `@claude ...`를 쓰고, 이슈를 할당하거나 라벨을 붙인다. 워크플로가 자동화를 원하면 `prompt`를 준다. 다만 "누가 그 텍스트를 썼는가"가 곧 권한이다. docs/security.md는 이렇게 못 박는다: **"트리거가 됐다는 것이 다른 사람의 텍스트를 요청으로 만드는 것은 아니다"**(Text From Other People). 누군가의 이슈에 관리자가 라벨을 붙여도 그 본문의 슬래시 명령은 실행되지 않는다. 누군가의 댓글·리뷰를 편집·삭제해 발생한 이벤트는 프롬프트가 있어도 실행하지 않는다(`isTextFromActor`, `isModeration`).
2. **모드를 사람이 고르면 틀린다.** v0.x는 `mode: tag|agent`를 사람이 지정해야 했다. v1.0은 **워크플로 문맥에서 자동 감지**한다: `prompt`가 있으면 자동화(`agent`), 없고 `@claude`가 잡히면 상호작용(`tag`), 둘 다 아니면 아무것도 하지 않는다. `mode` 입력은 폐기됐다. `track_progress`는 PR·이슈 이벤트에서 강제로 `tag` 모드의 추적 코멘트를 쓴다.
3. **저장소 크레덴셜을 쥔 잡이 신뢰할 수 없는 PR 코드를 만질 수 있다.** 그래서 세 겹의 경계를 둔다. ① **fork PR은 기본 건너뜀**(`allow_fork_prs` 기본 `false`; 열어 둔 사람이 누구든 체크아웃 전에 거른다). ② 쓰기 권한 없는 작성자의 PR에서는 흔히 체크아웃 코드를 실행하는 명령(패키지 매니저·테스트 러너·인터프리터·셸)을 `claude_args`가 허용했어도 기본 거부한다(`restrict_untrusted_prs` 기본 `true`). ③ PR의 `.claude/`·`.mcp.json`·`.claude.json`·`.gitmodules`·`.ripgreprc`·`CLAUDE.md`·`CLAUDE.local.md`·`AGENTS.md`·`.husky/`는 **기본 브랜치 판본으로 복원**하고 PR 판본은 `.claude-pr/`에 읽기 전용으로만 둔다.
4. **장수 비밀 키를 워크플로에 두지 않아도 인증할 수 있어야 한다.** Anthropic 직접 API는 `anthropic_api_key` 또는 `claude_code_oauth_token` 외에, GitHub가 발급한 **OIDC 토큰을 Anthropic 단기 토큰으로 교환하는 워크플로 아이덴티티 연합**(`anthropic_federation_rule_id` + `anthropic_organization_id` [+ `anthropic_service_account_id`·`anthropic_workspace_id`·`anthropic_oidc_audience`], `id-token: write` 필요)을 지원한다. Bedrock·Vertex AI·Microsoft Foundry도 각각 OIDC 인증(`use_bedrock`·`use_vertex`·`use_foundry`)을 쓴다.
5. **에이전트의 산출물이 다음 단계의 입력이 되어야 한다.** 코멘트만 달고 끝나면 자동화가 아니다. `--json-schema`를 주면 Claude의 최종 결과가 스키마로 검증되어 `structured_output` 출력(JSON 문자열)으로 나오고, `if: fromJSON(steps.x.outputs.structured_output || '{}').is_flaky == true` 같은 조건과 후속 스텝이 그 값을 먹는다. 합성 Action은 동적 출력을 노출할 수 없으므로(GitHub 제약) 모든 필드를 **하나의 JSON 문자열**로 묶는다. 실행 상태(`conclusion`), 실행 파일 경로(`execution_file`), 생성 브랜치(`branch_name`), 세션 ID(`session_id`), 사용한 토큰(`github_token`)도 출력이다.
6. **진행 상황이 보이지 않으면 CI는 답답하다.** Claude는 **하나의 코멘트**를 처음 만들고 작업을 진행하며 체크박스를 갱신한다(여러 코멘트를 남기지 않는다). `use_sticky_comment`로 PR 코멘트 하나에 모으고, `track_progress`로 PR·이슈 이벤트에서도 추적 코멘트를 강제한다. 인라인 리뷰 코멘트는 기본적으로 버퍼에 모았다가 세션 종료 뒤 `confirmed: true`가 없는 것을 Haiku가 "진짜 리뷰 vs 테스트/탐침"으로 분류해 게시한다(`classify_inline_comments`).
7. **과금과 남용은 별도 상한이 필요하다.** Action은 구독형이 아니라 **사용량 과금**이고, 기본 권한 모드인 auto 모드의 안전 검토(classifier) 요청도 토큰 사용량에 잡힌다. `--max-turns`(구 `max_turns` 입력 대체)와 워크플로 잡의 `timeout-minutes`가 실질 상한이다. 열린 저장소에서 `allowed_bots: '*'`를 주면 외부 GitHub App이 자기 프롬프트로 이 Action을 부를 수 있다는 경고가 입력 설명에 직접 적혀 있다.

| 병목 | 장치 | 위치 |
| :--- | :--- | :--- |
| 트리거·권한 혼동 | `checkContainsTrigger`·`isTextFromActor`·`checkWritePermissions` | `src/github/validation/trigger.ts`, `permissions.ts`, `actor.ts` |
| 모드 선택 오류 | `detectMode()` 자동 감지 | `src/modes/detector.ts` |
| 신뢰하지 않는 PR 코드 | fork 건너뜀·`restrict_untrusted_prs`·기본 브랜치 설정 복원 | `src/github/validation/fork-pr.ts`, `untrusted-pr.ts`, `operations/restore-config.ts` |
| 장수 키 | OIDC 연합·Bedrock/Vertex/Foundry | `action.yml` 입력, `base-action/src/workload-identity.ts` |
| 다음 단계 계약 | `--json-schema` → `structured_output` | `src/entrypoints/run.ts`, `docs/usage.md` |
| 가시성 | 단일 추적 코멘트·인라인 버퍼 분류 | `src/github/operations/comments/`, `src/mcp/inline-comment-buffer.ts` |
| 과금·남용 | 사용량 상한(`--max-turns`)·권한 최소화·`allowed_bots` 기본 없음 | `docs/security.md`, `docs/usage.md` |

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — TypeScript 63파일 13,706줄 + base-action 16파일 1,890줄, 테스트 82파일 1,424케이스

| 영역 | 규모(실측) | 내용 |
| :--- | ---: | :--- |
| `src/entrypoints/run.ts` | 653줄 | 단일 진입점: 입력 수집 → 모드 감지 → prepare(인증·권한·트리거·브랜치·코멘트) → Claude Code CLI 설치 → `base-action` 함수 직접 호출 → cleanup(추적 코멘트·step summary) |
| `src/modes/` | `detector.ts` 84줄·`permission-mode.ts` 48줄·`tag/index.ts` 265줄·`agent/index.ts` 169줄 | 모드 판정·기본 권한 모드·태그/에이전트 준비 |
| `src/create-prompt/` | `index.ts` 1,066줄·`types.ts` | 태그 모드 프롬프트 조립: GitHub 데이터 수집(`fetcher.ts` 722줄)·마크다운 포맷(`formatter.ts` 170줄)·첨부 이미지 다운로드·HTML→텍스트 |
| `src/github/validation/` | `trigger.ts` 214·`permissions.ts` 256·`untrusted-pr.ts` 223·`actor.ts` 96·`fork-pr.ts` 78줄 | 트리거·권한·행위자·포크·비신뢰 PR 판정 |
| `src/github/operations/` | 16파일 | 브랜치 생성·정리, 코멘트 생성/갱신/브랜치 링크, git 설정, LFS, 설정 복원(`restore-config.ts`·`config-paths.ts`·`config-branch.ts`), 세션 가드 |
| `src/mcp/` | 12파일 | 내장 MCP 서버: `github_comment`(101줄)·`github_actions`(312줄)·`github_file_ops`(591줄)·`github_inline_comment`(249줄)·`install_mcp_server.ts`(248줄) 등 |
| `base-action/` | `src` 16파일 1,890줄 | SDK 실행(`run-claude-sdk.ts`·`run-claude.ts`)·옵션 파싱·프롬프트 준비·플러그인 설치·재시도·취소·워크로드 아이덴티티·env 검증; npm `@anthropic-ai/claude-code-base-action` |
| `action.yml` | 491줄·25,805 B | 입력 41·출력 6, 합성 단계 10여 개(Bun 설치·의존성·서브프로세스 격리 의존성·PATH·실행·정리·토큰 회수·SSH 서명 정리) |
| `docs/` | md 11파일 2,905줄 | `solutions.md` 600, `configuration.md` 406, `migration-guide.md` 359, `usage.md` 355, `security.md` 319, `faq.md` 267, `setup.md` 233, `cloud-providers.md` 141, `custom-automations.md` 126, `experimental.md` 63, `capabilities-and-limitations.md` 36 |
| `examples/` | 11개 YAML | `claude.yml`, `claude-wif.yml`, `pr-review-comprehensive.yml`, `pr-review-filtered-paths.yml`, `pr-review-filtered-authors.yml`, `issue-triage.yml`, `issue-deduplication.yml`, `ci-failure-auto-fix.yml`, `test-failure-analysis.yml`, `manual-code-analysis.yml`, `agent-approval-check.yml` |
| `agent-approval-check/` | Python 1,828줄 + `action.yml` | AI 에이전트 커밋이 있는 PR에 사람 승인 N명을 요구하는 동반 Action(커밋 상태 `agent-approval-check`, `/approve <head-sha>`) |
| 테스트 | **82 `.test.ts` 파일**(테스트 디렉터리 내 파일 91개)·**1,424케이스** | `test/` 68 `.test.ts` + `base-action/test/` 14 `.test.ts` 등; `trigger-validation`·`permissions`·`untrusted-pr`·`fork-pr`·`restore-config`·`sanitizer`·`public-comment-redaction`·`structured-output-interpolation`·`pull-request-target`·`ssh-signing`·`token` 등 |
| `.github/workflows/` | 14개 | `ci.yml`·`ci-all.yml`·`release.yml`·`claude.yml`·`claude-review.yml`·`issue-triage.yml`·`non-write-users-check.yml`·`test-*` 5종·`sync-base-action.yml`·`workflow-hardening.yml` |

### B. 실행 흐름 — 하나의 진입점, 6단계

```text
 GitHub event (issue_comment / pull_request_review_comment / issues / pull_request_review / pull_request / workflow_run ...)
        │
        ▼
 action.yml (composite): Install Bun 1.4.4 → bun install --production → [allowed_non_write_users면 bubblewrap·socat]
        │
        ▼
 src/entrypoints/run.ts
   1) collect inputs (41개) & GitHub context
   2) detectMode()  ── tag | agent ──▶ [트리거·권한·행위자·포크 검사] ──▶ 거절/건너뜀 종료
   3) prepare: GitHub App 토큰 또는 github_token · 브랜치 생성 · 추적 코멘트 생성 · 프롬프트 조립
   4) install Claude Code CLI (또는 path_to_claude_code_executable)
   5) base-action 실행: Agent SDK로 Claude Code 세션 1회 실행 (도구: GitHub MCP 서버 4종 + 파일 작업)
   6) cleanup: 추적 코멘트 최종 갱신 · step summary · (always() 단계) SSH 서명 정리 · 토큰 회수
```

토큰 수명은 별도 `always()` 스텝이 회수한다. `run.ts`가 크래시해도 토큰 회수가 돌아야 하기 때문이다(CLAUDE.md "Things That Will Bite You"). 인증 우선순위는 `github_token` 입력(사용자 제공) > GitHub App OIDC 토큰(기본)이며, `claude_code_oauth_token`·`anthropic_api_key`는 GitHub 토큰이 아니라 Claude API용이다.

### C. 모드 감지 — 문맥에서 모드를 유도한다

`src/modes/detector.ts`의 `detectMode(context)`는 엔티티 문맥(이슈·PR)에서 다음과 같이 결정한다.

| 이벤트 | `prompt` 있음 | `prompt` 없음 |
| :--- | :--- | :--- |
| `issue_comment` / `pull_request_review_comment` / `pull_request_review` (엔티티 문맥) | `agent` | `checkContainsTrigger` 참이면 `tag`, 아니면 기본 `agent`(트리거 없음 → 무동작) |
| `issues` | `agent` | `checkContainsTrigger` 참이면 `tag` |
| `pull_request` (`opened`·`synchronize`·`ready_for_review`·`reopened`) | `agent` | 기본 `agent`(트리거 없음) |
| 그 밖의 이벤트 | `agent` | `agent`(프롬프트 없으면 무동작) |
| `track_progress`가 참이고 엔티티 문맥(PR·이슈·댓글·리뷰) | 강제 `tag` | 강제 `tag` |

`track_progress`는 `pull_request`(opened·synchronize·ready_for_review·reopened·labeled)·`issues`(opened·edited·labeled·assigned)·댓글·리뷰 이벤트에서만 허용되고, 그 밖의 이벤트·액션이면 예외를 던진다. 즉 모드는 설정값이 아니라 **문맥 $c$의 함수** $\mathrm{mode}: c \to \lbrace \mathrm{tag}, \mathrm{agent}, \bot \rbrace$이며, $\bot$은 "아무 일도 하지 않음"이다. 종료 코드 관점에서는 건너뛰어도 스텝이 성공하므로, 필수 상태 검사(required check)가 이 Action뿐이면 **리뷰 없이 통과**할 수 있다는 함정이 docs/security.md에 명시된다.

### D. 트리거 술어 — 단어 경계 있는 멘션, 할당, 라벨, 그리고 프롬프트

`trigger.ts`의 `checkContainsTrigger(context)`는 먼저 `isTextFromActor(context)`로 "그 텍스트가 행위자 본인이 쓴 것인가"를 본다. 삭제된 댓글 이벤트(`eventAction == "deleted"`)나 다른 사람 텍스트의 편집·검토 이벤트는 거짓이다. 그다음 `prompt`가 있으면 트리거 문구 검사는 건너뛰되, 라벨/할당 이벤트에서는 설정된 `label_trigger`·`assignee_trigger`가 여전히 일치해야 한다(그래야 트리아지 라벨 하나로 모든 이슈가 실행되지 않는다). 트리거 문구는 기본 `@claude`이고, 정규식은

$$
\mathrm{mention}(x) \Longleftrightarrow \exists j \in [0, \lvert x \rvert): \mathrm{leftBoundary}(j) \land \mathrm{phrase}(j) \land \mathrm{rightBoundary}(j)
$$

로 표현된다. `leftBoundary`는 $j = 0$이거나 바로 앞이 공백, `rightBoundary`는 문구가 $x$의 끝에 닿거나 다음 문자가 공백·구두점(`. , ! ? ; :`)이라는 뜻이고, 대소문자는 무시한다(정규식 `(^|\\s)phrase([\\s.,!?;:]|$)`). 검사 대상은 이슈 본문·제목, PR 본문·제목, 리뷰 본문(`submitted`·`edited`), 댓글·리뷰 댓글 본문이다. 할당 이벤트는 `assignee_trigger`(로그인 정규화 비교), 라벨 이벤트는 `label_trigger`(기본 `claude`)로 맞춘다.

### E. 권한·행위자 경계 — "쓰기 권한이 있는 사람만, 트리거된 것만, 포크는 기본 거부"

실행 적격성은 다음 결합 술어로 요약된다.

$$
\mathrm{run}(e) \Longleftrightarrow \mathrm{trigger}(e) \land \mathrm{actorOK}(e) \land \left(\neg \mathrm{fork}(e) \lor \mathrm{allowForkPrs}\right) \land \mathrm{eventOK}(e)
$$

- $\mathrm{actorOK}(e)$: 행위자가 저장소 **쓰기 권한**을 가지거나, `allowed_bots` 목록에 든 봇(소문자화·`[bot]` 접미 제거 후 비교, `*`는 전체)이거나, `allowed_non_write_users`에 든 사용자다. `workflow_run` 이벤트는 워크플로 행위자뿐 아니라 **상류 실행을 시작한 행위자**와, 포크에서 온 실행이면 **포크 소유자**까지 검사한다. 쓰기 없는 사용자는 `github_token` 입력을 함께 줬을 때만 허용된다(GitHub App 인증으로는 동작하지 않는다).
- $\mathrm{fork}(e)$: PR의 `head.repo.id != base.repo.id`(삭제된 포크는 `head.repo`가 null이라 포크로 간주), 또는 `workflow_run`의 `head_repository`가 현 저장소와 다름. 댓글 이벤트는 이벤트만으로 판별할 수 없어 GitHub API로 PR을 조회해 판정한다(`isCommentOnRefusedForkPr`, `pull-requests: read` 필요). `forksAllowed()`는 `ALLOW_FORK_PRS`가 정확히 `"true"`일 때만 참이다(빈 값·오타는 거부).
- `restrict_untrusted_prs`(기본 `true`)는 **쓰기 권한 없는 작성자의 PR**에서 `npm install`·`bun test`·`make`·인터프리터·셸 같은 체크아웃 실행 명령을 `claude_args`의 허용보다 우선해 거부한다. 목록은 흔한 명령의 거부 목록이지 **샌드박스가 아니다**(`./scripts/test.sh` 같은 규칙은 통과한다). 거부 우회는 새 명령 표기(`git --no-pager -c` 등)로 가능할 수 있어, docs는 `--disallowedTools`로 직접 막으라고 권한다.
- 설정 복원: PR에서 위 고정 경로를 기본 브랜치에서 되살리고, PR 판본은 `.claude-pr/`에 둔다(`package.json`은 `package.json.txt`로). 복원 중 git filter로 파일이 변형되거나 `.gitattributes`가 인덱스에만 있는 등 이상 상태면 **실행을 멈춘다**. 신뢰하지 않는 작성자의 PR은 PR의 베이스가 아니라 **저장소 기본 브랜치**에서 설정을 가져온다(단일 값 `base_branch` 입력은 PR의 head 브랜치 이름과 같으면 기본 브랜치로 대체).
- 세션 종료 뒤 `GITHUB_ENV`·`GITHUB_PATH`·git 설정(`include.path`/`includeIf` 포함)을 세션 전 상태로 되돌리고, 세션이 쓴 `GITHUB_OUTPUT`은 버린다(결과 전달은 `--json-schema`).

### F. auto 권한 모드의 기본값과 예외

`src/modes/permission-mode.ts`의 `defaultsToAutoMode()`는 세션을 auto 모드로 시작할지 정한다. auto 모드에서는 작업 공간의 읽기·파일 편집이 묻지 않고 진행되고, 허용 규칙이 덮지 않는 다른 도구 호출은 Claude Code의 안전 검토(classifier)가 판정한다.

$$
\mathrm{auto} \Longleftrightarrow \neg\left(\mathrm{ANW} \lor \mathrm{AB} \lor \mathrm{BASE} \lor \mathrm{EXE}\right) \land \left(\mathrm{settings} = \bot \lor \left(\mathrm{baseUrl} = \bot \land \mathrm{mode} \in \lbrace \bot, \mathrm{auto} \rbrace\right)\right)
$$

여기서 ANW=`allowed_non_write_users`, AB=`allowed_bots`, BASE=`ANTHROPIC_BASE_URL`, EXE=`path_to_claude_code_executable`, `settings`는 입력 JSON의 `env.ANTHROPIC_BASE_URL`·`permissions.defaultMode`를 뜻한다.

| 예외 | 이유 | 폴백 동작 |
| :--- | :--- | :--- |
| `allowed_non_write_users` 또는 `allowed_bots` 설정 | 쓰기 검사 없이 남의 텍스트가 들어오므로 검토가 허용한 호출을 통과시킬 수 없다 | 이전 기본값 유지; `claude_args`에 `--permission-mode auto`로 옵트인 |
| `ANTHROPIC_BASE_URL` 설정(환경 또는 `settings` 입력) | 게이트웨이가 무엇을 전달하는지에 따라 안전 검토의 의미가 달라진다 | 이전 기본값 유지 |
| `path_to_claude_code_executable` 설정 | auto 모드 이전 CLI는 플래그를 보고 종료한다 | 이전 기본값 유지 |
| `settings`의 `defaultMode`가 auto가 아님, 또는 `settings`가 **파일 경로** | 워크플로가 고른 모드를 기본값이 덮으면 안 되고, 파일은 PR이 바꿀 수 있다 | 이전 기본값 유지 |
| `--dangerously-skip-permissions` | 어떤 모드보다 우선한다 | 전체 허용(권장하지 않음) |

auto 모드에서는 `Bash(npm test)` 같은 좁은 허용 규칙은 검토를 건너뛰지만 `Bash(*)`·패키지 매니저 실행 같은 넓은 규칙은 **무시**된다. 오래된 `--allowedTools`를 엄격 목록으로 쓰던 워크플로는 `--permission-mode acceptEdits`(멘션) 또는 `default`(프롬프트)로 옵트아웃해야 한다. 제공자 참고: 서버 검토가 세션에 닿지 않으면 Claude Code가 자체 분류기 요청을 보내고 이는 **토큰 사용량에 포함**된다. Bedrock에서는 계정이 분류기 모델에 접근하지 못하면 검토가 필요한 행동이 차단될 수 있다.

### G. 인증 계층과 토큰 수명

| 계층 | 방식 | 입력 |
| :--- | :--- | :--- |
| GitHub 접근 | GitHub App OIDC 토큰(기본) 또는 사용자 제공 `github_token` | App 설치(`/install-github-app` 또는 `github-app-manifest.json`으로 커스텀 App) |
| Claude 직접 API | `anthropic_api_key` 또는 `claude_code_oauth_token` | 저장소 시크릿 |
| Claude 직접 API(키리스) | GitHub OIDC → Anthropic 단기 토큰 교환 | `anthropic_federation_rule_id`·`anthropic_organization_id`·`anthropic_service_account_id`·`anthropic_workspace_id`·`anthropic_oidc_audience`; `permissions: id-token: write` |
| Amazon Bedrock / Google Vertex AI / Microsoft Foundry | 각각 OIDC | `use_bedrock`·`use_vertex`·`use_foundry`; `docs/cloud-providers.md` |

토큰 회수·SSH 서명 정리는 `action.yml`의 `always()` 스텝에 있어 프로세스가 실패해도 실행된다. `allowed_non_write_users`나 `allowed_bots`가 설정되면 git은 `.git/config`에 토큰을 두지 않고 credential helper가 `GH_TOKEN`에서 읽는다(다만 Claude의 환경에는 토큰이 여전히 있다).

### H. 구조화 출력·출력 계약

`claude_args`로 `--json-schema '<JSON Schema>'`를 주면 Claude Code가 최종 결과를 스키마 검증해 JSON으로 돌려주고, Action은 그것을 하나의 출력 문자열로 노출한다.

$$
y = \mathrm{Validate}\left(S, \mathrm{Parse}(\mathrm{sessionResult})\right)
$$

검증된 객체 $y$는 `structured_output` 출력에 JSON 문자열로 실린다.

| 출력 | 값 | 쓰임 |
| :--- | :--- | :--- |
| `conclusion` | `success` 또는 `failure` | 후속 스텝 조건 |
| `execution_file` | Claude Code 실행 출력 파일 경로 | 로그·후분석 |
| `branch_name` | Claude가 만든 브랜치 | PR 생성·후속 작업 |
| `github_token` | Action이 사용한 토큰 | 커스텀 후속 스텝 |
| `structured_output` | 스키마 검증 JSON 문자열. 건너뛴 실행에서는 비어 있다 | `fromJSON`으로 읽고 비면 빈 객체로 폴백 |
| `session_id` | 세션 ID(`--resume`로 이어가기) | 다중 스텝 세션 |

docs/usage.md는 GitHub 표현식 결과를 셸 스크립트에 직접 넣지 말고 `env:`로 넘기라고 경고한다. 표현식 값은 셸이 읽기 전에 스크립트에 치환되므로, Claude의 답에 인용부호나 셸 문법이 있으면 스크립트가 깨지거나 명령으로 실행될 수 있다.

### I. 비용 모델 — 사용량 과금과 상한

실행 하나의 비용은 대략

$$
C_{\mathrm{run}} = \sum_{k=1}^{K} \left( p_{\mathrm{in}} I_k + p_{\mathrm{out}} O_k \right) + C_{\mathrm{classify}}, \qquad K \le K_{\max}
$$

로 적을 수 있다. 제공자·모델별 단가 $p$는 사용자 계정의 과금 기준이고, Action 자체는 별도 요금을 받지 않는다. $K$는 `claude_args: --max-turns N`(구 `max_turns` 입력)과 잡 `timeout-minutes`로 묶는다. auto 모드의 안전 검토 요청이 별도 분류기 토큰을 쓰므로, `--permission-mode acceptEdits`나 좁은 허용 규칙으로 검토 호출을 줄이는 것이 비용에 직접 반영된다.

### J. 귀납적 편향(Inductive Bias)과 설계 철학

- **권한은 신뢰의 단위다.** 행위자의 저장소 쓰기 권한이 트리거 자격의 기본값이고, 다른 사람의 텍스트는 트리거가 아니라 자료다. 봇은 기본 불허, 포크 PR은 기본 불허, 신뢰하지 않는 PR의 코드 실행은 기본 거부 — 모두 "열지 않은 문은 닫혀 있다"는 fail-closed 편향이다.
- **모드는 설정이 아니라 유도값이다.** `mode` 입력을 없애 문맥과 설정이 어긋나는 상태를 구조적으로 제거했다.
- **기계 판독 가능한 계약을 선호한다.** 자유 텍스트 코멘트보다 `--json-schema`와 출력 6종, `conclusion`, step summary가 후속 스텝의 입력이 된다.
- **PR은 신뢰의 차원이 하나 더 있다.** `restrict_untrusted_prs`·기본 브랜치 설정 복원·`.claude-pr/` 격리는 "코드의 출처"와 "워크플로가 실행하는 설정"을 분리하려는 편향이다.
- **최소 권한.** `workflow-hardening.yml`은 Claude를 부르는 잡이 **송신 방화벽 러너**(`ubuntu-24.04-firewall`), 호스트 허용 목록(`.github/egress-firewall.yaml`, `mode: enforce`), `--permission-mode auto` 세 보호를 지키는지 검사하고, 각 워크플로의 `permissions:`를 최소로 유지한다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2026-12-27 KST)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 11,052 / 2,422 / 69 | 생성 / 최근 push | 2025-05-19 / 2026-12-24 04:04 UTC |
| Open issues | 1,031 | 커밋 / 기여자 | 919 / 145 |
| 릴리스 / 태그 | 362 / 약 365 (`v1.0.298` 12-12, 이동 `v1`) | 저장소 크기 | 4,257 KB |
| TypeScript 파일 / 줄 | `src` 63파일 13,706줄, `base-action/src` 16파일 1,890줄 | 테스트 | 82파일·**1,424케이스** |
| `action.yml` | 491줄·25,805 B, 입력 41·출력 6 | 문서 md | 11파일 2,905줄 |
| 예제 워크플로 | 11 | CI 워크플로 | 14 |
| 라이선스 | MIT | 동반 Action | `agent-approval-check`(Python 1,828줄) |

### B. 버전·릴리스 구조

- GitHub Releases의 "latest"는 2025-08-26의 **`v1`** 표기이지만, 이는 주요 버전 이동 태그이고 실제 최신 패치는 `v1.0.298`(2026-12-12 02:23 UTC)이다. `v1` 태그는 그 커밋 `bbf0250`을 가리킨다. 릴리스 개수 362개·태그 약 365개는 v1.0.x 패치 릴리스가 거의 매일 찍힌 결과다.
- `@v1`처럼 이동 태그를 쓰는 워크플로는 `allow_fork_prs` 기본값 변경, auto 모드 기본화, `restrict_untrusted_prs` 도입 같은 **동작 변화를 아무 수정 없이** 받는다. docs/security.md는 이 점을 "Upgrading" 문단으로 따로 경고한다.
- v0.x → v1.0 마이그레이션은 입력 이름을 크게 바꿨다.

| 폐기(v0.x) 입력 | 대체 |
| :--- | :--- |
| `mode` | 자동 감지(입력 제거) |
| `direct_prompt`·`override_prompt` | `prompt`(+ 템플릿 변수), 시스템 프롬프트는 `claude_args` |
| `custom_instructions` | `claude_args: --append-system-prompt` |
| `max_turns`·`model` | `claude_args: --max-turns`·`--model` |
| `allowed_tools`·`disallowed_tools` | `claude_args: --allowedTools`·`--disallowedTools` |
| `mcp_config` | `claude_args: --mcp-config` |
| `claude_env` | `settings`의 env JSON |
| `timeout_minutes` | 잡 수준 `timeout-minutes` |

### C. 비교 — "CI 안의 코딩 에이전트" 범주에서의 위치

| 도구 | 정체 | 트리거 | 권한·신뢰 경계 | 인증 | 출력 계약 | 라이선스 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **claude-code-action** | Anthropic 공식 Claude Code Action | `@claude` 멘션·할당·라벨·`prompt`·자동 모드 감지 | 쓰기 권한 행위자, fork 기본 거부, `restrict_untrusted_prs`, 기본 브랜치 설정 복원, auto 모드 검토 | API 키·OAuth·OIDC 연합·Bedrock·Vertex·Foundry | JSON Schema `structured_output`·출력 6종·단일 추적 코멘트 | MIT |
| `claude-code-base-action` | 같은 저장소의 `base-action/` 미러 | 없음(라이브러리) | 호출자 책임 | SDK 옵션 그대로 | 실행 파일·세션 결과 | MIT |
| `run-gemini-cli` (`google-github-actions`) | Gemini CLI를 부르는 GitHub Action | 멘션·`prompt` | Action 자체 정책 | Gemini API·Vertex 등 | 코멘트 중심 | Apache-2.0 |
| `codex-action` (`openai`) | Codex를 GitHub Actions에서 실행 | `prompt`·이벤트 | Action 자체 정책 | OpenAI 키·OIDC | 코멘트·실행 결과 | Apache-2.0 |
| `gh-aw` (`github`) | GitHub Agentic Workflows | 마크다운 워크플로 정의 | GitHub 정책 | GitHub 토큰 중심 | 워크플로 산출물 | MIT |
| 직접 작성한 셸+LLM 스텝 | `curl`/CLI로 API 호출 | 워크플로 `on:` | 직접 구현 | 직접 관리 | 자유 형식 | — |
| 사람 리뷰어 | 사람 | 수동 | 조직 정책 | — | 리뷰·승인 | — |

같은 아카이브의 관련 항목과 견주면 위치가 선명하다. `harness/SWE-agent-mini-swe-agent.md`는 **하네스를 통제 변수로 접는** 최소 SWE 하네스(488줄, SWE-bench Verified 76.8%)이고, 이 Action은 그 반대편에서 **이벤트·권한·신뢰 경계·출력 계약을 제품화한 런타임**이다. `harness/github-spec-kit.md`가 프로세스를 아티팩트 계약으로 고정하는 도구라면, 이 Action은 **트리거와 실행 권한을 계약으로 고정**한다. `agent-approval-check`는 에이전트가 만든 PR에 사람 승인 N명을 요구하는 짝으로, "에이전트가 실행하되 사람이 승인한다"는 분업을 CI 상태 검사로 구현한다.

### D. 정량적으로 측정되는 것과 아닌 것

- **기계 검증**: 1,424개 단위 테스트가 트리거 정규식·행위자 필터·쓰기 권한·포크 PR 판정·비신뢰 PR 제한·기본 브랜치 복원·프롬프트 조립·구조화 출력 보간·공개 코멘트 마스킹·토큰 수명·SSH 서명·MCP 설치·`pull_request_target` 경로를 검사한다. `action-metadata.test.ts`는 `action.yml` 계약을, `workflow-hardening.yml`은 워크플로 보호(방화벽 러너·허용 목록·auto 모드)를 검사한다.
- **측정하지 않는 것**: 공개 벤치마크 점수는 없다. "Claude가 연 이슈·PR을 얼마나 잘 해결하는가"의 과제 성공률, 리뷰 품질, 비용 분포, 오탐률은 저장소가 제공하지 않는다. v1.0의 auto 모드·`restrict_untrusted_prs` 같은 안전 기능이 실제 공격(프롬프트 주입)을 얼마나 막는지에 대한 정량 평가도 없다 — docs는 "목록은 샌드박스가 아니다", "best-effort scrub은 주입 위험을 줄일 뿐"이라고 스스로 한계를 적는다.
- **운영 수치**: 생성(2025-05-19)부터 약 19개월, 커밋 919개, 기여자 145명(상위 `actions-user` 427커밋은 봇 자동화), 릴리스 362개, 열린 이슈 1,031개.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 라이선스·비용·문서 상태

- **MIT.** 수정·상업 사용이 자유롭다. 다만 Action은 사용자의 Anthropic API·클라우드 계정으로 **사용량 과금**되며, auto 모드 안전 검토(classifier) 요청도 토큰 사용량에 포함된다. Bedrock에서는 계정이 분류기 모델에 접근하지 못하면 검토가 필요한 호출이 차단될 수 있다.
- **베타 표기.** docs/usage.md는 여전히 "This action is currently in beta. Features and APIs may change"라고 적는다. 입력 41개 중 폐기된 것들이 `Deprecated Inputs` 표에 남아 있고 "미래 버전에서 제거"로 예고돼 있다. 릴리스가 거의 매일 찍히므로 `@v1` 같은 이동 태그는 예고 없이 동작이 바뀔 수 있다. 프로덕션 워크플로는 `@v1.0.298`처럼 패치 태그나 커밋 SHA로 고정하는 편이 안전하다.
- **민감 출력 옵션.** `show_full_output`은 도구 실행 결과까지 로그에 전부 찍는다(시크릿·API 키 포함 가능). `display_report`는 Claude가 쓴 내용을 Step Summary에 출력하므로 신뢰된 입력 전용이다. 둘 다 기본 꺼짐이다.

### B. 설치·마이그레이션 실패 모드

- **설치 권한.** `/install-github-app` 빠른 설정은 **저장소 관리자**가 필요하고 **직접 Anthropic API 사용자 전용**이다. Bedrock·Vertex·Foundry는 수동 설정(`docs/cloud-providers.md`)이며, 커스텀 GitHub App은 `github-app-manifest.json` 또는 수동 등록(`docs/setup.md`)이 필요하다.
- **워크플로 `if:` 의존.** 예제 `claude.yml`의 `if:`는 `contains(..., '@claude')`로 잡 자체를 거르지만, Action 내부도 정규식으로 다시 검사한다. 두 술어가 다르므로(예: `contains`는 부분 문자열, 내부는 단어 경계) 한쪽만 통과하는 이벤트가 생길 수 있다.
- **`track_progress` 이벤트 제한.** `track_progress`를 지원하지 않는 이벤트·액션에 붙이면 예외로 실행이 실패한다. PR `labeled` 액션은 `track_progress`에서만 허용된다.
- **포크 건너뜀의 부작용.** 포크 PR은 건너뛰면서 스텝은 **성공**으로 끝난다. 필수 상태 검사가 이 Action뿐이면 리뷰 없이 통과한다. 후속 스텝이 출력을 기대하면 빈 출력을 처리해야 한다(그래서 예제가 `|| '{}'`를 쓴다).
- **설정 복원 실패로 실행 중단.** PR에서 기본 브랜치 설정 파일에 git filter가 걸리거나 PR의 `.gitattributes`가 이를 바꾸면 실행이 멈춘다. PR이 base 브랜치에 없는 `.gitattributes`를 넣으면 복원이 실패해 중단된다. 의도된 안전 동작이지만 원인을 찾기 어렵다.
- **자가 호스팅 러너.** Bun을 설치·실행할 수 있어야 하고, `allowed_non_write_users`의 서브프로세스 격리(bubblewrap·socat)는 Linux·apt·sudo가 있을 때만 시도된다. Windows에선 private env 파이프 옵션이 꺼진다.

### C. 보안 경계의 잔여 위험

- **`allowed_bots: '*'`의 공개 저장소 위험.** 허용된 봇은 저장소 권한을 검사하지 않는다. 공개 저장소에서 누구나 만든 GitHub App이 이슈·코멘트·리뷰 이벤트를 일으키면, `'*'` 설정 하에서 **자기가 통제하는 프롬프트로 Action을 부를 수 있다**. docs는 명시 목록을 선호하고 `'*'`을 쓰면 워크플로 `permissions:`를 최소로 줄이라고 경고한다.
- **`allowed_non_write_users`는 위험 등급.** 쓰기 권한 검사를 우회하는 옵션으로 `github_token` 입력과 함께만 동작한다. 설정 시 Claude는 Anthropic·클라우드·GitHub Actions 시크릿을 서브프로세스 환경에서 best-effort로 지우고, Linux에서 bubblewrap이 있으면 PID 네임스페이스 격리를 추가하지만 **주입 위험을 제거하지 못한다**. PAT 대신 `secrets.GITHUB_TOKEN`을 쓰라고 권하며, `CLAUDE_CODE_SCRIPT_CAPS`로 스크립트 호출 횟수를 제한할 수 있다. 이 옵션이나 `allowed_bots`를 켜면 auto 모드 기본값이 꺼진다.
- **PR 코드 실행의 경계.** `restrict_untrusted_prs`는 흔한 명령 목록일 뿐 샌드박스가 아니다. `Bash(./scripts/test.sh)` 같은 허용 규칙은 통과하고, `git --no-pager -c` 같은 다른 표기는 목록을 피할 수 있다. 신뢰는 PR **작성자**를 따라가므로, 쓰기 권한자가 남의 브랜치로 PR을 열거나 남의 커밋을 푸시하면 그 코드가 신뢰된 것으로 취급된다. `allow_fork_prs: true`에서 tag 모드는 포크 PR의 열린 PR에 `pr-N` 브랜치로 푸시하고, 그 브랜치는 포크 커밋과 Claude 커밋을 함께 담아 `pr-*`를 제외하지 않은 시크릿 보유 CI에서 공격면이 된다.
- **텍스트는 여전히 모델을 조종할 수 있다.** 쓰기 권한자의 이슈·PR에서는 `npm test` 같은 명령이 허용되므로, 외부 기여자의 텍스트가 Claude를 설득해 파일을 편집하고 실행하게 할 수 있다. `docs/security.md`의 "Running code from pull requests" 절은 `Write`·`Bash(git:*)` 같은 넓은 규칙을 피하고, `actions: read`로 읽는 잡 로그·스텝 이름도 PR이 통제하는 텍스트라고 못 박는다.
- **토큰·환경 잔류.** `allowed_bots`·`allowed_non_write_users`에서 토큰은 `.git/config`에 없지만 Claude의 환경에는 있다. 작업 중 띄운 명령은 `GH_TOKEN`·워크플로 아이덴티티 토큰·checkout 자격증명에 접근할 수 있다. `persist-credentials: false`는 checkout 자격증명을 남기지 않는 선택지다.
- **세션 잔여물.** 세션은 `GITHUB_ENV`/`GITHUB_PATH`/git 설정을 바꿀 수 없게 복원되고 `GITHUB_OUTPUT`도 버려지지만, `GITHUB_STEP_SUMMARY`는(파일을 링크로 바꾸지 않는 한) 남는다. 세션이 쓴 파일은 작업 트리에 남을 수 있다.
- **에이전트의 권한 한계.** Claude는 공식 PR 리뷰 제출·PR 승인·다른 브랜치 푸시·다수 코멘트·브랜치 병합/리베이스를 할 수 없도록 도구가 제한돼 있다. 그래서 "자동 승인까지"는 `agent-approval-check` 같은 별도 게이트가 맡는다.

### D. 유지보수·거버넌스

- **이슈 적체.** 커밋 919개에 열린 이슈 **1,031개**로, 이슈 수가 커밋 수를 넘는다. 베타 표기와 함께 생각하면 질문·버그 리포트가 빨리 처리되지 않을 수 있다.
- **문서 드리프트.** docs/usage.md 입력 표에는 `classify_inline_comments`·`include_fix_links`·`plugins` 등이 있고 `action.yml`과 대부분 맞지만, 문서 곳곳에 v0.x 시절 문구("mode를 자동 감지", "experimental")와 최신 안전 장치 설명이 섞여 있다. `ROADMAP.md`도 "v1.0까지의 길"을 적어 두고 있어 v1.0 이후의 현재와 어긋난다(교차 빈칸 지원·워크플로 파일 수정·커스텀 베이스 프롬프트 등 미완 항목).
- **합성 Action의 구조적 제약.** 동적 출력을 노출할 수 없어 `structured_output`에 모든 필드를 JSON 문자열로 묶는다. 후속 스텝은 `fromJSON`과 `|| '{}'`로 읽어야 하고, 스키마 필드가 빠지면 JavaScript에서 `false`·`undefined`와 같아지는 함정이 있다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

- **러너**: GitHub 호스팅 `ubuntu-latest` 등. Action은 합성 단계로 Bun 1.4.4를 설치하고(캐시 비활성화), `bun install --production` 뒤 `run.ts`를 실행한다. Claude Code CLI는 런타임에 설치된다.
- **워크플로 권한**(예제 기준): `contents: write`, `pull-requests: write`, `issues: write`, `id-token: write`, `actions: read`(PR의 CI 결과를 읽으려면). 실제로는 필요한 최소로 줄인다.
- **저장소 준비**: `/install-github-app`(관리자, 직접 API 사용자) 또는 수동으로 GitHub App·시크릿(`ANTHROPIC_API_KEY` 또는 `CLAUDE_CODE_OAUTH_TOKEN`) 설치. OIDC 연합은 Anthropic Console에서 발급자·서비스 계정·연합 규칙을 한 번 설정한다(`docs/setup.md#workload-identity-federation`).
- **로컬 개발**: Bun, `bun install`(또는 `bun install --production`), `bun test`, `bun run typecheck`, `bun run format:check`.

### B. 설치·실행 커맨드

```bash
# 1) 빠른 설치: 터미널의 Claude Code에서 (저장소 관리자, 직접 Anthropic API 사용자)
claude
#   /install-github-app

# 2) 수동 워크플로: .github/workflows/claude.yml
```

```yaml
name: Claude Assistant
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  issues:
    types: [opened, assigned, labeled]
  pull_request_review:
    types: [submitted]

jobs:
  claude-response:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
      actions: read
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 1
      - uses: anthropics/claude-code-action@v1
        id: claude
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          # claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
          # prompt: "Review this PR for security issues"   # 자동화 모드
          # claude_args: |
          #   --max-turns 10
          #   --model claude-4-0-sonnet-20250805
          #   --allowedTools "Bash(npm test),Read,Edit"
          # track_progress: "true"
          # use_sticky_comment: "true"
          # allowed_bots: "dependabot[bot],renovate[bot]"
```

```yaml
# 3) OIDC 워크플로 아이덴티티 연합: 키리스 인증(examples/claude-wif.yml)
- uses: anthropics/claude-code-action@v1
  with:
    anthropic_federation_rule_id: fdrl_xxxxxxxxxxxx
    anthropic_organization_id: 00000000-0000-0000-0000-000000000000
    anthropic_service_account_id: svac_xxxxxxxxxxxx
    # anthropic_workspace_id: wrkspc_xxxxxxxxxxxx   # 규칙이 여러 워크스페이스 대상일 때
```

```yaml
# 4) 구조화 출력으로 다음 스텝에 계약을 넘기기
- name: Detect flaky tests
  id: analyze
  uses: anthropics/claude-code-action@v1
  with:
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
    prompt: |
      Check the CI logs and determine if this is a flaky test.
      Return: is_flaky (boolean), confidence (0-1), summary (string)
    claude_args: |
      --json-schema '{"type":"object","properties":{"is_flaky":{"type":"boolean"},"confidence":{"type":"number"},"summary":{"type":"string"}},"required":["is_flaky"]}'

- name: Retry if flaky
  if: fromJSON(steps.analyze.outputs.structured_output || '{}').is_flaky == true
  run: gh workflow run CI
```

### C. 주요 입력·인자 요약

| 입력 / 인자 | 기본 | 의미 |
| :--- | :--- | :--- |
| `trigger_phrase` | `@claude` | 멘션 트리거 문구(단어 경계 정규식) |
| `assignee_trigger` / `label_trigger` | — / `claude` | 이슈 할당·라벨 트리거 |
| `prompt` | 빈 값 | 주면 자동화(`agent`) 모드로 즉시 실행 |
| `claude_args` | 빈 값 | `--max-turns`·`--model`·`--allowedTools`·`--disallowedTools`·`--permission-mode`·`--json-schema`·`--mcp-config`·`--append-system-prompt` 등 |
| `settings` | 빈 값 | Claude Code settings JSON 문자열(파일 경로는 auto 모드를 끈다) |
| `anthropic_api_key` / `claude_code_oauth_token` | — | 직접 API 인증 |
| `anthropic_federation_rule_id`·`anthropic_organization_id`·`anthropic_service_account_id`·`anthropic_workspace_id`·`anthropic_oidc_audience` | — | OIDC 연합(기본 audience `https://api.anthropic.com`) |
| `use_bedrock`·`use_vertex`·`use_foundry` | `false` | 클라우드 제공자 OIDC |
| `github_token` | — | 커스텀 App용 또는 `allowed_non_write_users`와 함께 |
| `track_progress` | `false` | PR·이슈 이벤트에서 강제 tag 모드·추적 코멘트 |
| `use_sticky_comment` | `false` | PR 코멘트 하나로 모으기(PR 이벤트) |
| `classify_inline_comments` | `true` | 인라인 코멘트 버퍼 후 Haiku로 진짜 리뷰/탐침 분류 |
| `use_commit_signing` / `ssh_signing_key` | `false` / — | GitHub API 커밋 서명 또는 SSH 서명(후자가 우선) |
| `allowed_bots` | 빈 값(없음) | 허용 봇 목록(`*` 경고) |
| `allowed_non_write_users` | 빈 값 | 쓰기 권한 검사 우회(위험; `github_token` 필요) |
| `allow_fork_prs` | `false` | 포크 PR·포크 `workflow_run` 허용 |
| `restrict_untrusted_prs` | `true` | 비신뢰 PR에서 체크아웃 코드 실행 명령 거부 |
| `additional_permissions` | 빈 값 | 예: `actions: read`(PR의 CI 결과 읽기) |
| `plugins` / `plugin_marketplaces` | 빈 값 | Claude Code 플러그인·마켓플레이스 설치 |
| `display_report` / `show_full_output` | `false` | Step Summary 출력 / 전체 JSON 로그(시크릿 노출 위험) |

### D. 검증·개발 커맨드

```bash
# 저장소 클론 후 (Bun 필요)
git clone --depth 1 https://github.com/anthropics/claude-code-action.git
cd claude-code-action
bun install
bun test                 # 82 테스트 파일 1,424케이스
bun run typecheck        # tsc --noEmit (noUnusedLocals·noUnusedParameters)
bun run format:check     # prettier 검사

# base-action 공개 API 단위 테스트
cd base-action && bun install && bun test

# 동반 액션: AI 커밋이 있는 PR에 사람 승인 N명 요구(examples/agent-approval-check.yml 참고)
```

### E. 연구·실무 활용 포인트

- **신뢰 경계의 레퍼런스.** "트리거 텍스트의 작성자 = 행위자", "설정은 기본 브랜치에서 복원", "fork는 기본 거부", "쓰기 없는 PR은 체크아웃 실행 명령 거부"는 LLM 에이전트를 CI에 붙일 때 그대로 베낄 만한 최소 계약이다. 특히 **PR이 바꿀 수 있는 설정 파일**과 **워크플로가 실행하는 설정**을 분리하는 패턴은 다른 에이전트 CI에도 적용된다.
- **권한 모드의 기본값 설계.** "안전 검토가 가능한 문맥일 때만 auto, 남의 텍스트가 들어오거나 게이트웨이가 끼면 이전의 엄격한 기본값"이라는 조건부 기본값은 안전 기능의 점진 도입에 좋은 예시다.
- **계약으로서의 출력.** 합성 Action의 동적 출력 제약을 JSON 스키마 하나로 접는 방식은 후속 자동화(재시도·라벨링·차단)와 LLM 출력 검증을 결합하는 표준 패턴이 됐다. 사용할 때는 `|| '{}'` 폴백, `env:` 경유 전달, `true` 비교 같은 문서의 함정을 지켜야 한다.
- **적용 시 주의.** 사용량 과금·auto 모드 분류기 토큰, 공개 저장소의 `allowed_bots: '*'`·`allowed_non_write_users` 위험, `allow_fork_prs`·`restrict_untrusted_prs` 기본값 변화, `@v1` 이동 태그의 자동 동작 변경, `show_full_output`의 시크릿 노출을 먼저 점검해야 한다.
