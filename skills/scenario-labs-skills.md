# 🎨 Scenario Agent Skills: AI 코딩 에이전트가 Scenario MCP로 이미지·영상·오디오·3D를 만들게 하는 200개 스킬 — 모델 선택·CU 비용 사전 확인·일관성 유지와 DCC·게임 엔진 전문 팀 패밀리

- **Repository**: [scenario-labs/skills](https://github.com/scenario-labs/skills)
- **Stars**: ⭐ 5,769 (forks 545, watchers 20, open issues 62 = 이슈 28 + PR 34, created 2026-08-12 10:08 UTC, last push 2026-12-20 18:02 UTC, 기본 브랜치 `main`, 릴리스 **`skills-v0.64.0`**(2026-12-14 12:52 UTC), 직전 릴리스 `skills-v0.63.2`(12-11)·`v0.63.1`(12-06)·`v0.63.0`(11-22), 공개 릴리스 33개(API 목록 최저 `skills-v0.37.3`, 2026-08-28), `main` 커밋 약 446개(머지 PR 446), 기여자 17명, GitHub 언어 Python, **MIT**(Copyright 2026 Scenario Inc.), 저장소 2,474개 파일·`.git` 제외 약 73 MB(`skills/` 1,969파일 약 35 MB, `tests/` 369파일 약 37 MB); 2026-12-22 12:5x KST `gh api`·로컬 클론 실측. 홈페이지 [skills.sh/scenario-labs/skills](https://www.skills.sh/scenario-labs/skills).
- **Category**: `Skills` / Agent Skills for Media Generation (Scenario MCP Core Skills + DCC/Game-Engine Expert Tools)
- **Project**: Scenario Inc.(scenario.com)의 공개 Agent Skills 저장소. [Agent Skills](https://agentskills.io) 규격(`SKILL.md`)을 따르고 Claude Code·Cursor·Codex·Copilot 등 70여 개 코딩 에이전트에 `npx skills add`로 설치한다. 핵심 87개 스킬은 Scenario MCP 서버(`https://mcp.scenario.com/mcp`, OAuth 또는 API 키)로 500개 이상 모델의 이미지·영상·오디오·3D·커스텀 학습을 오케스트레이션하고, 맨 아래 113개 **Expert tools**는 ZBrush·Blender·Maya·3ds Max·After Effects와 Unreal Engine·Unity·Godot·Roblox Studio를 로컬에서 직접 구동한다. `skills.sh.json` 그룹 25개(코어 16 + Expert 9)가 `.claude-plugin/marketplace.json` 플러그인 25개·`skills-manifest.json`(schemaVersion 1)·README 표의 단일 원천이다.
- **License / Runtime**: 저장소 코드 **MIT**. 스킬 자체는 Scenario MCP 계정·CU(Compute Unit) 과금에 의존하며, Scenario 앱 내장 에이전트용 `scenarioAgent` 플래그는 200개 중 72개(코어 87개 중 15개 제외)만 true다. 저장소 개발 환경은 Node `>=22.18.0`, pnpm 11.21.0, Python 3.11+, uv, ffmpeg(일부 스위트), ruff 0.16.10, prettier, cspell, commitlint, husky, release-please 17.6.0, vitest 5.1.2다. Expert tools는 각각 대상 앱(ZBrush 2026.2, Blender 5.2, Maya 2027, 3ds Max 2027(Windows), After Effects 27.0/2026, Unreal Engine 5.8, Unity 6.3 LTS(6000.3.x), Godot 4.7.2, Roblox Studio 0.743)이 설치돼 있어야 한다.
- **Key Themes**: 200개 `SKILL.md`(Scenario MCP 코어 87 + DCC 61 + 게임 엔진 52), `npx skills add`·커밋 핀 설치, `recommend`/`search` → `model_schema_get` → `dry_run` CU 견적 → `model_run` → `jobs_wait` → `asset_display`/`asset_download` 루프, `team_id`·`project_id` 스코프 우선 규칙, 카탈로그 실행기(`scenario_tools_search`, `scenario_tool_execute_read/write/delete`), 모델 패밀리 라우팅과 폐기·은퇴 모델 처리(`410`, `deprecated:<successor>`), baseline-plus-delta 일관성·스타일 참조·컨트롤 맵, Quality Gate(pass/warn/fail·0–100점), 480p 드래프트→1080p 완성 비용 수학, 본문 1,000단어 목표·2,500단어 상한, 28개 테스트 스위트, 14개 GitHub Actions 워크플로

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

이미지·영상·오디오·3D 생성 모델은 수백 개로 늘었고, 모델마다 파라미터 스키마·해상도·프롬프트 상한·참조 슬롯·가격·폐기 일정이 다르다. 코딩 에이전트가 "제품 이미지", "게임 스프라이트", "런치 필름" 같은 결과물을 직접 만들려면 생성 자체뿐 아니라 **모델 선택, 스키마 준수, 비용 확인, 비동기 작업 대기, 산출물 검수, 자산 정리**라는 여러 계층을 정확히 밟아야 한다. Scenario Agent Skills 저장소의 `docs/decisions.md`와 `AGENTS.md`는 이 저장소가 해결하려는 병목을 실제 실패 사례로 기록한다.

1. **모델 발견·선택의 실패**. `search`에 `query="image edit"`를 넣으면 318건이 돌아와 무엇을 골라야 할지 알 수 없었고, 어떤 스킬은 그 결과의 마케팅 문구만 읽고 멤버를 고르게 됐다. 그래서 능력 선택은 `recommend`(사용자 자신의 말을 `prompt`로 전달), 이름을 이미 아는 경우만 `search`로 분리했다. `recommend`의 견적은 과거 실행의 p50 모델값이라 48.2 CU를 견적하고 55 CU를 청구한 사례가 있어, 실제 금액은 `dry_run`으로만 확인하게 했다.
2. **스키마·계약의 이질성**. 같은 "이미지 생성"이라도 멤버마다 파일 필드 이름(`image`·`referenceImages`·`startImage`·`frontImage`)과 첨부 방식(스칼라 vs 배열), 크기 enum, `max_length`, 프롬프트 확장 플래그가 다르다. 스킬은 `model_schema_get`을 `model_run` 앞에 항상 두고, 상한 초과를 400으로 거부하며, `cost_impact: true` 필드를 가격 변동 지점으로 표시한다. LoRA·컴포지션처럼 `runs_as`가 있는 모델은 자기 id로 실행되지 않고 `run_with.required_arguments`로 기본 모델에 배선해야 한다.
3. **비용·비동기 제어의 실패**. 생성은 즉시 끝나지 않고 `job_id`와 `assetIds`가 분리되며, `jobs_wait` 없이 `job_get`을 반복 호출하는 방식은 금지된다. `dry_run` 누락, `job_cancel`로 대부분의 생성 작업을 취소할 수 없다는 점, 전송 오류 뒤 재실행 시 이중 청구, 429의 서로 다른 세 클래스(`parallel-custom-jobs` 동시 상한, `custom-generation`/쿼터, Relax mode `remainingSeconds`)가 모두 스킬 텍스트의 계약으로 박혀 있다.
4. **일관성·검수의 주관성**. "seed를 고정하면 같은 캐릭터가 나온다"는 통념은 틀리다. 시드는 한 모델의 한 샘플을 재현할 뿐 다른 모델·다른 실행에 전이되지 않는다. 저장소는 기준 이미지→스타일 참조→컨트롤 맵→학습 모델의 내구성 사다리, baseline-plus-delta 프롬프트, 전 클립을 훑는 콘택트 시트 검수를 요구한다. 한 프레임/샷 점검은 10.5초에서 깨끗했지만 11.0초에 나타난 결함을 놓쳤다는 기록이 `docs/decisions.md`에 남아 있다.
5. **전문 애플리케이션 지식의 형식화**. Blender·Maya·ZBrush·Unreal·Unity 같은 DCC·게임 엔진의 실무 절차는 수백 시간의 강의·문서에 흩어져 있고, 모델은 버전마다 API가 바뀐다. Expert tools는 강의 전사·공식 문서를 패밀리별 lead+specialist 스킬로 증류하고, 작성된 계획을 스킬 유무로 블라인드 채점해 효과를 측정한다.
6. **스킬을 '문서'가 아니라 '계약'으로 만드는 유지비**. 200개 스킬이 공존하는 저장소에서 스킬 하나가 2,500단어를 넘으면 에이전트 컨텍스트를 갉아먹고, 설치 명령·README·매니페스트·그룹이 어긋나면 즉시 부패한다. 이 저장소는 워드 예산, 1단계 링크 규칙, 생성된 매니페스트, CI 13검사, 신선한 에이전트를 쓰는 application test, PR 아티팩트 증거 제출을 자동화해 유지한다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 전체 구조 — 두 표면, 세 계층, 200개 스킬

저장소는 **호스팅 MCP 표면**(코어 87)과 **로컬 애플리케이션 표면**(Expert 113)을 같은 Agent Skills 규격 안에 분리해 둔다. 코어 스킬은 Scenario MCP 서버의 500+ 모델을 호출하고, Expert 스킬은 MCP가 아니라 사용자 기기에 설치된 DCC·게임 엔진의 Python·브리지·MCP 서버·CLI를 다룬다. 두 표면은 `scenario-agent.json`의 `excludedFolders`(`skills/dcc`, `skills/game-engines`)와 `excludedSkills`(코어 15개)로 `skills-manifest.json`의 `scenarioAgent` 필드에 반영된다.

| 구분 | 그룹(수) | 스킬 수 | 범위 |
| :--- | :--- | ---: | :--- |
| Scenario 코어 | Getting started 1, Finding a direction 1, Images 10, Game art and 3D 12, Video and audio 15, Socials 6, Consistency and custom models 3, Reviewing and organizing output 5, Formats and placements 1, Workflows and apps 2, Troubleshooting 2, Team administration 3, Image model families 8, Video model families 10, Audio model families 4, 3D model families 4 | 87 | Scenario MCP로 하는 이미지·영상·오디오·3D·학습·검수·형식 변환·팀 관리 |
| DCC Expert | ZBrush 9, Blender 15, Maya 11, 3ds Max 12, After Effects 14 | 61 | 로컬 DCC 앱을 Python·MAXScript·ExtendScript·브리지로 구동 |
| 게임 엔진 Expert | Unreal Engine 10, Unity 14, Godot 14, Roblox Studio 14 | 52 | 로컬 게임 엔진의 에디터·헤드리스·MCP·CLI·빌드 파이프라인 |
| **합계** | **25개 그룹** | **200** | 스킬 폴더 89개(`skills/scenario` + `scenario-*` 86 + `dcc` + `game-engines`), Expert는 9개 패밀리 |

- 스킬 이름은 저장소 전체에서 유일해야 한다(`pnpm skill-files`). 스킬 CLI는 모든 스킬을 이름 기준으로 평평하게 설치하므로 같은 이름 두 개 중 하나를 조용히 버린다.
- 핵심 스킬 19개가 `scripts/`를 싣고 각각 `tests/<name>/`에 전용 스위트를 둔다. 저장소 전체 스크립트 디렉터리는 132개(코어 19 + Expert 113)이고 그 안의 Python 파일은 285개, 비-SKILL·비-README 마크다운 참조는 677개다.
- Expert 113개는 9개 패밀리 각각의 `tests/scenario-<app>-expert/` 스위트로 검증하며, 전문 스킬이 lead 스킬의 `scripts/`를 import하므로 패밀리 전체가 한 세트로 설치된다.

### B. 스킬 파일 계약과 컨텍스트 예산

모든 `SKILL.md`는 `name`(디렉터리명과 동일)·`description`·`license: MIT` 세 프론트매터만 쓴다. `description`은 3인칭 "Use when"으로 시작해 **트리거 조건만** 나열하며 스킬 절차를 요약하지 않는다. 코어는 500자 미만(실측 평균 460자, 최대 499자), Expert는 1,024자 한도(실측 평균 521자, 최대 944자)이고, 본문은 **1,000단어 목표·2,500단어 하드 상한**이다. 본문 구조는 Overview, Quick reference, 잘한 예제 하나, Common mistakes다. 보조 파일은 원칙적으로 `SKILL.md`에서 한 단계 깊이로만 링크하고, 유지보수용 `README.md`는 링크하지 않는다(런타임 에이전트가 유지보수 노트를 지시로 오해한 과거 사례).

워드 예산은 Claude Code의 압축 후 재첨부 규칙에서 유도됐다: 호출된 스킬의 첫 5,000토큰이 스킬 간 공유 25,000토큰 풀에서 다시 붙는다. 저장소 밀도 기준 약 단어당 7자·1.75토큰이므로,

$$
T_{\mathrm{body}} \approx 1.75 N_w, \qquad N_w \le 2500 \quad \Longrightarrow \quad T_{\mathrm{body}} \lesssim 4400
$$

으로 2,500단어가 스킬별 5,000토큰 천장 안에 들어온다. 한 세션에 호출된 스킬 집합 $\mathcal{S}$에 대해서는

$$
\sum_{s \in \mathcal{S}} \min(T_s, 5000) \le 25000
$$

를 넘기면 오래된 스킬부터 통째로 떨어진다. 그래서 `pnpm style`은 상한 100단어 이내 근접·팬아웃(함께 이름 지어지는 형제 스킬 합)·긴 표 셀·40단어 초과 문장을 실패가 아닌 **알림**으로 찍어 작성자가 줄이게 한다.

설치 시 상시 부하는 `name`+`description`뿐이지만 그 양도 작지 않다. 실측 200개 설명 길이 합계는 **98,878자**(코어 40,049자, Expert 58,829자)다. 대략 4자/토큰으로 환산하면 **약 2.5만 토큰**에 달해 "일단 다 설치"가 문맥을 크게 잡아먹는다. 저장소가 `--skill "*"` 설치를 금지하고 Expert를 기본 명령에서 뺀 이유다(결정 기록 당시 Expert 설명 57개만으로도 DCC를 안 쓰는 독자가 57개 설명을 상시 부담했다).

### C. 핵심 생성 루프와 상태 전이 — Scenario MCP 계약

`scenario` 스킬이 모든 코어 스킬의 공통 진입점이다. 엔드포인트는 `https://mcp.scenario.com/mcp`이며 OAuth를 우선하고, 에이전트에게 비밀값을 수집·인코딩·출력하게 하지 않는다. 도구는 **Direct**(루프 도구 + `asset_get`, `job_get`, `jobs_list`, `models_list`)와 **Catalog**(나머지: 컬렉션·태깅·분석·학습·멤버·키) 두 종류이며, Catalog는 `scenario_tools_search`(query, limit)와 `scenario_tool_execute_read/write/delete`(`name`, `parameters`)로만 호출한다. Direct 도구의 scope와 `dry_run`은 최상위에 두고, 절대 실행기로 감싸지 않는다. 실행기는 잘못 놓인 키를 조용히 버리므로(`arguments`를 쓰면 가짜 scope 오류, 최상위 `dry_run`을 parameters에 넣으면 **과금 실행**) 이 구분이 비용 사고를 막는다. 쓰기/읽기 차선은 동사가 아니라 결과의 `permission`이다(`asset_analyze`는 과금 작업을 시작하므로 write-class).

표준 루프는 다음 여덟 단계다.

1. **스코프 해석**: `teams_list` → `projects_list(team_id)`로 `(team_id, project_id)`를 정하고 매 호출에 싣는다. 서버는 후보가 하나뿐인 읽기 전용 도구에만 스코프를 채우므로, 스코프를 생략하면 팀·프로젝트가 둘 이상이 되는 순간 실패한다.
2. **모델 발견**: 능력은 `recommend`(prompt=`사용자 말`, 선택적 capability), 이름은 `search`(target=`models`/`assets`/`workflows`, `public: true`, `exclude_legacy: true`). 팀별 가용 모델이 다르므로 id를 외워 쓰지 않는다.
3. **스키마 확인**: `model_schema_get`으로 필드·타입·필수·기본값·상한·`runs_as`·`cost_impact`를 읽는다.
4. **가격 확인**: 과금 전 `model_run`에 최상위 `dry_run: true`. 생성 작업은 만들지 않고 이 페이로드의 정확한 `creativeUnitsCost`를 돌려준다. `recommend` 견적은 모델값(p50)일 뿐이다.
5. **실행**: `model_run(model_id, parameters, wait=false)`로 배치를 띄우고, 첫 429에서 발사 수를 멈춘다. `parallel-custom-jobs` 거부는 작업을 만들지 않으므로 비행 중 작업 수를 `actionLimit` 이하로 유지하고 `jobs_wait`로 하나씩 회수하며 추가 발사한다. `custom-generation`·쿼터 계열은 `actionLimit`이 기간 CU 허용량(Free 50/일), `actionValue`가 소비량이다. Relax mode는 `remainingSeconds` 안에 재제출하지 않는다.
6. **대기**: `jobs_wait(job_ids=[...], 최대 32개)`가 완료 행마다 `assetIds`와 `cuCost`를 준다. 타임아웃(`in_progress`)이면 `pending_job_ids`를 다시 `job_ids`로 넣어 재호출한다. `jobs_wait`에는 타임아웃 인자가 없고 `job_get` 폴링은 틀린 경로다. 인라인 완료(`status: success`)는 대기할 필요가 없다.
7. **표시·저장**: `asset_display`(inline/viewer/json/markdown) 후 `asset_download`(형식 변환은 이미지·메시지만; 영상·오디오는 형식 인자를 빼야 함)로 파일 URL을 받아 `curl -L`로 저장한다. 서명 URL을 결과물로 붙여 넣지 않고 `app_url`을 마지막 수단으로 쓴다.
8. **정리**: `collection_create`는 `asset_ids`를 조용히 무시하므로 `collection_add_assets`(49개 배치, 중복 건너뜀)로 추가하고, 태그는 `asset_add_tags`(단일 `asset_id` 추가형, 이미 있으면 400 `Duplicated tag`)로 붙인다.

입력 업로드는 `upload_asset` + `upload_asset_complete` 두 단계다. `file_size`(정확한 바이트 수)를 주면 presigned part URL과 지침이 오고, 각 part를 **헤더 없이** PUT한 뒤 모두 200인지 확인하고 완료한다. 체크섬 헤더를 붙이면 저장소가 403을 낸다. 100 KB 미만이고 셸이 없을 때만 인라인 base64를 허용하며, HEIC는 변환하지 않고 그대로 올린다.

예산 게이트는 비교 평가와 공통으로 다음 부등식이다.

$$
B_{\mathrm{committed}} + q_{\mathrm{next}} + \sum_{i \in R} r_i \quad \le \quad B_{\max}
$$

여기서 $q_{\mathrm{next}}$는 다음 유료 호출의 `dry_run` 견적, $R$은 남은 필수 작업의 검증된 예약분, $B_{\max}$는 작업이 명시한 상한이다. `usage`는 소비 CU(`totals.totalCU`)이지 잔액이 아니므로 이 게이트를 증명하지 못한다. 잔액은 `consumption_limit_get`의 `effective_remaining`·`period.end`로 본다. 실패한 작업은 대체로 환불되지만 xAI 생성이 모더레이션으로 중단된 경우는 예외다. `job_cancel`은 대부분의 생성 작업을 거부하므로 배치는 중단 경로 없이 계획한다.

### D. 모델 패밀리 라우팅과 명명 규칙 — 버전은 데이터, 이름은 영속

- 스킬 이름에는 버전을 넣지 않는다(`scenario-seedance`, `scenario-seedance-2-5`가 아님). 버전·세대 키워드는 `description`에 넣어 검색을 살리고, 본문의 멤버 차이는 `model_schema_get`으로 읽는다. 저자 시점 수치는 "at authoring time"으로 헤지한다.
- 한 스킬은 한 출력 타입(이미지/영상/3d/오디오)만 다룬다. 브랜드가 여러 타입을 내면 표면별로 쪼갠다(`scenario-grok-imagine-image`와 `scenario-grok-imagine-video`, `scenario-luma-image`와 `scenario-luma-video`).
- `recommend` 응답의 `next_step.type`은 `no_match`(중단, 부분 후보라도 요구 완화 금지), `ask_user`(사용자 선택), `proceed`(`specialty.model_id` → `caveats`에 deprecated가 없는 첫 `ranked` → `suggested_inputs`로 파라미터 시드) 셋으로 분기한다.
- 은퇴한 모델의 410은 재시도하지 않고 `details.replacementModelId`의 스키마로 페이로드를 다시 빌드해 `dry_run` 후 사용자/과제 승인 범위에서 교체한다. `deprecated:<successor id>` 태그는 기본 미실행이며 후속 모델을 제안한다.
- 결정론적 1차 도구(컴포지터 `model_scenario-compose-video`/`compose-image`, 타임라인 `video-cut`/`split`/`concat`/`video-to-image-seq`/`image-seq-to-video`, 크기 변환 `resize-video`/`resize-image`, 오디오 절단·분리·추출, `grid-maker`, `image-slicer`, `padding-remover`, `postprocessing-*`)만 고정 id를 쓰고, 나머지는 발견을 거친다.
- 모델 패밀리 스킬 26개(이미지 8, 영상 10, 오디오 4, 3D 4)가 멤버 라우팅·캡·가격 사다리·조건화 함정을 담는다. 예를 들면 Seedance의 `draft` 불리언과 무시되는 `resolution`, Wan 3.0으로의 라우팅과 폐기 멤버 회피, Kling V4/V3 멤버 선택, GPT Image의 멤버 라우팅과 품질 단계 가격 사다리다.

### E. 비용 정식화 — 드래프트 경제학

Seedance 드래프트(`scenario-seedance-drafts`)는 480p 미리보기를 7일 안에 1080p로 **재생성 없이** 완성하는 모드다. 시드가 없는 모델이므로 재실행은 다른 테이크를 만들고, 범용 업스케일은 부드러운 사본을 줄 뿐이다. 비용은 저자 시점 가격으로: 15초 편집은 드래프트+완성 2,040 CU vs 직접 1080p 2,024 CU(366+1,674), 4초 참조 숏은 544 CU vs 456 CU(84+460)다. $N$개 테이크를 드래프트할지 직접 렌더할지의 비용은

$$
C_{\mathrm{draft}}(N) = N c_{480} + c_{\mathrm{comp}}, \qquad C_{\mathrm{direct}}(N) = N c_{1080}
$$

이고, $c_{1080} > c_{480}$일 때 손익분기 테이크 수는

$$
N^{*} = \left\lceil \frac{c_{\mathrm{comp}}}{c_{1080} - c_{480}} \right\rceil
$$

다. 15초 편집(366·1,674·2,024 CU)과 4초 참조 숏(84·460·456 CU) 모두 손익분기 테이크 수가 2개로 계산되어, **단일 테이크는 드래프트가 더 비싸고 2개 이상부터 유리**하다. 15초 테이크 5개와 완성 1개는 약 3,500 CU로 직접 1080p 5개(약 10,100 CU)의 3분의 1 수준이었다. 완성은 1–3분, 15초 편집 드래프트는 7–8분이 걸렸다. 완성 결과는 1080 폭·같은 프레임률·같은 길이여야 하고, 샘플 프레임 전부가 드래프트와 일치하는 것으로 재생성이 아님을 증명한다.

### F. 일관성·품질·비평의 정식화

**일관성 사다리.** 내구성이 오르는 순서는 ① 프롬프트 baseline+delta, ② 참조 이미지, ③ 스타일 참조, ④ `asset_detect` 컨트롤 맵, ⑤ 학습 모델이다. baseline은 바뀌면 안 되는 모든 요소(기하·카메라 높이/각도·피사체 크기/위치·조명 방향·명명된 하위 요소·팔레트 이름/헥스·내장 텍스트)를 열거하고, 바뀌는 단 하나의 델타 절을 마지막에 두며, 매 실행 사이에 baseline을 **바이트 단위로 동일**하게 유지한다. 시드는 세트에 쓰지 않는다. `controlStrength`는 기본 0.7, 권장 구간 0.3–0.8(canny/depth/tile 약 0.7, pose/gray/blur 0.8–0.9, 0.9 초과는 경직), `controlEnd` 약 0.65에서 구도를 잠그고 디테일은 프롬프트에 넘긴다. 참조가 확장되지 않는 시점(한 캐릭터가 수백 장에 반복, 4개 이상 정체성이 장면을 공유, 매 실행 같은 렌더 스타일)이면 캐릭터별 하나+스타일 하나의 학습 모델로 넘어간다. 영상 정체성 검증은 `firstFrame`/`lastFrame`으로 부족하므로 `model_scenario-video-to-image-seq`로 약 초당 2프레임을 뽑는다. `frameInterval`은 소스 프레임 개수 단위이므로

$$
I = \mathrm{round}\left(\frac{\mathrm{frameRate}}{2}\right)
$$

(24 fps에서 12)로 계산하고 콘택트 시트는 `fps=2`로 스윕한다. 길이 $\Delta t$ 클립의 시트 프레임 수는 대략

$$
n_{\mathrm{frames}} \approx \lceil 2\Delta t \rceil
$$

이다.

**품질 게이트.** `asset_quality_gate_run`(Catalog write-class, 이미지 전용, Enterprise 애드온)은 `pass`/`warn`/`fail`과 0–100점의 `overallScore`, `aiQualityScore`, `briefComplianceScore`(브리프가 있을 때만), 차원별 `reasons`·`suggestions`를 돌려준다. 저장된 판정이 유효하면 읽기는 무료, 없으면 같은 호출이 조용히 유료 신규 분석(저자 시점 1 CU)으로 승격되고, `rerun: true`는 재과금·덮어쓰기다. 반복은 브리프/민감도 변경 뒤에만 `rerun`을 쓰고, 이미지가 새로 생성되면 평범한 호출이 새로 채점한다. 종료 규칙은 `verdict: pass`(또는 사용자가 지정한 점수 목표가 우선), 라운드 상한 3, 같은 결함 클래스가 같은 점수로 반복되거나 점수가 멈추면 중단이다.

$$
r \ge 3 \quad \text{or} \quad \Delta s_r = 0 \quad \Longrightarrow \quad \text{stop}
$$

게이트는 **미술품 검출기이지 개연성 검사기가 아니다**. 바퀴가 두 종류인 차 패널이 92점 `pass`를 받았고, 12패널 스토리보드가 물리적으로 불가능한 패널을 포함하고도 88점 `pass`를 받았다. 합성물은 구성 요소 평균으로 점수가 희석되므로 `model_scenario-image-slicer`로 쪼개 각각 채점하고 실패만 고쳐 `compose-image`로 재조립한다. 브리프 준수는 텍스트 브리프 기준이라 참조 이미지와의 동일성은 별도로 눈으로 대조해야 한다. 점수는 약신호이므로(고친 패널과 깨진 패널이 둘 다 92점) `reasons` 목록을 다시 읽는다.

**비교 평가(`scenario-model-comparison`).** 하나의 브리프를 후보 3–5개에 대해 바이트 단위로 동일한 프롬프트·참조·출력 개수로 돌리고, 크기 enum·프롬프트 상한·프롬프트 확장 플래그처럼 스키마가 강제하는 차이만 기록한다. 시드는 후보 간 전이되지 않으므로 비우고, LoRA는 기본 모델 경로로 실행하며, 한 패밀리의 튜닝이 필요한 후보는 "기본값/튜닝" 두 행으로 공정하게 비교한다. 유료 호출 전에 통과/실패 기준을 **사전 등록**하고, 비용은 `dry_run` 견적, 지연은 `job_get`의 `createdAt`–`updatedAt` 차이로 잰다(`jobs_wait`의 `cuCost`는 품질 게이트 수수료를 뺄 수 있어 과소평가). 영상은 첫 프레임이 아니라 콘택트 시트로 비교하고, 결과 표에는 모델 id·보낸 파라미터·견적·초·산출 크기·자산 id·강제된 정규화를 남긴다. 영상 편집과 음악 동기화 스킬은 컷이 박에 닿는 클립 내 타임코드를 다음처럼 계산한다.

$$
t_{\mathrm{clip}}^{\mathrm{beat}} = t_{\mathrm{master}}^{\mathrm{beat}} - a_s + \delta_{\mathrm{in}}
$$

여기서 $a_s$는 마스터에서의 샷 시작(`at`), $\delta_{\mathrm{in}}$은 계획된 헤드 트림이다. 계획 없는 트림은 모든 박을 밀므로 금지한다. 마스터 사운드는 `build.py`가 한 번만 깔고 해시로 불변을 증명하며, 가능하면 MP4 스트림 카피로 비트 동일을 보존한다.

### G. Expert tools — lead+specialist 패밀리와 검증 격차

Expert 스킬은 Emmanuel de Maistre의 빌드 프로젝트에서 포팅했다(ZBrush·Maya는 2026-09-24 빌드 v0.1). 패밀리마다 공통 `scripts/`(`bx_*`, `mx_*`, `ue_*`, `ut_*`, `gd_*`, `rbx_*` 등)를 가진 **lead** 스킬 하나(`scenario-<app>-expert`)와 주제별 **specialist**로 구성되고, specialist는 lead의 `scripts/`를 import하므로 패밀리 전체가 함께 설치돼야 한다. 패밀리 `README.md`는 "어떻게 만들었고 어디까지 검증했는지"를 적은 유지보수 문서로 모든 스킬 폴더 밖에 있어 설치에 실리지 않는다. Expert에는 MCP 규칙(도구 표면·`recommend` 발견·모델 id)이 적용되지 않고, 애플리케이션 자체 문서·소스·플러그인 공개 가이드가 근거가 되며, 실행 전 코드 경로에는 `[verify]` 또는 "not yet run in <app>" 표시가 붙는다. `scenario-blender`는 2026-12월에 확장 저장소(`scenario-labs/blender-plugin`)로 옮겨졌고, Scenario 앱 에이전트가 실행하지 않는 스킬 목록(`scenario-agent.json`)에는 Expert 폴더 전체와 코어 15개가 들어간다.

### H. 거버넌스·CI·릴리스 — 스킬을 제품처럼 검증

- **단일 원천과 생성물**: `skills.sh.json`이 그룹·순서의 원천이고, `pnpm manifest`가 `.claude-plugin/marketplace.json`(플러그인 25개)을, `pnpm skills-manifest`가 `skills-manifest.json`(200개 항목·스키마 버전 1)을 생성한다. 둘 중 어긋나면 CI 실패. README의 Skills 표와 설치 명령도 `pnpm readme`가 그룹·순서·행·개수를 대조한다. 릴리스 태그에서 `skills-manifest.json`을 raw URL로 읽어 그 릴리스가 싣는 스킬 목록을 소비자가 얻는다.
- **검증 13단계**: `pnpm validate` = `style`(프론트매터·워드 예산·AGENTS.md 32 KiB 상한·표 셀·문장 길이) → `format:check` → `sync:agent-commands:check` → `skill-files` → `lint:py`(ruff) → `groupings` → `manifest:check` → `skills-manifest:check` → `bugbot:check` → `readme` → `words:check` → `spell`(cspell) → `spec`(skills-ref 검증기, uv 한 번 실행). CI는 이 단계를 각각의 행으로 돌린다.
- **Application test**: 새·변경 스킬마다 대화 이력 없는 신선한 에이전트를 띄워 실제 과제(예: `scenario-3d`에서 "개념 하나로 여섯 다리 생물 배치를 리깅 포함 가격 산정")를 주고, 호출 또는 계획을 **그 자리에서 새로 가져온** `mcp.scenario.com/docs/tools`와 대조한다. 도구 이름 하나라도 지어내면 실패, `model_schema_get`→`model_run`→`jobs_wait(pending_job_ids)` 흐름 이탈도 실패, MCP가 있는데 REST/SDK/CLI로 우회해도 실패다. 신규 스킬마다 스킬 없이 같은 과제를 계획하게 해 어떤 함정을 피했는지 기록한다. 결과는 PR/이슈 아티팩트로 증거(콘택트 시트·짧은 MP4·표)와 함께 올린다.
- **릴리스**: release-please가 `main`의 모든 변경을 다음 릴리스 PR로 모으고, PR 머지가 `skills-vX.Y.Z` 태그·`CHANGELOG.md`·`version.txt`·GitHub Release를 만들고, `publish-changelog.yml`이 `scenario.com/changelog`에 노트를 게시한다. 버전은 2026-08-28 `v0.37.3`에서 2026-12-14 `v0.64.0`까지 3.5개월에 공개 릴리스 33건, `CHANGELOG.md`에 0.38.0–0.64.0 32개 절이 쌓였다.
- **워크플로 14개**: `ci`, `links`, `pr-name`, `release-please`, `publish-changelog`, `codeql`, `scorecard`, `browser`, `kinetic-locks`, `blender`, `blender-core`, `godot`, `unity`, `roblox`. Blender·Godot·Unity·Roblox는 실제 앱의 헤드리스/오프라인 스위트를 조건부로 돌리고, 그 밖의 Expert 패밀리는 오프라인 검사가 CI의 `pnpm test`에 들어간다.

### I. 설치·사용 명령

```bash
# Scenario 코어 전체(Expert 제외, 87개 이름을 나열; README의 기본 명령)
npx skills add scenario-labs/skills --skill scenario scenario-inspiration scenario-image ... scenario-thumbnails

# 설치 메뉴(아무것도 미리 선택돼 있지 않으므로 직접 고른 뒤 Enter)
npx skills add scenario-labs/skills

# 단일 스킬
npx skills add scenario-labs/skills --skill scenario

# 검토한 릴리스로 고정(설치기와 커밋 둘 다 고정)
npx skills@1.7.4 add scenario-labs/skills#<commit> --skill <name>

# Expert 패밀리 예: Blender 15개 한 세트
npx skills add scenario-labs/skills --skill scenario-blender-expert scenario-blender-animation ... scenario-blender-uv-baking

# Scenario MCP 연결(Claude Code)
claude mcp add --transport http scenario https://mcp.scenario.com/mcp

# 저장소 개발·검증
pnpm install
pnpm format && pnpm validate      # CI와 같은 13검사
pnpm test                         # 메타 테스트 + 모든 스킬 스위트
```

CLI의 그룹 선택 플래그는 아직 없어(`vercel-labs/skills#992`) 역할·목표별 설치는 `INSTALL.md`가 제공한다. 역할 10개(2D Artist, 3D Artist, Environment Artist, Art Director, Sound Designer, Video Producer, Marketing Artist, Technical Director, Producer, Game Developer)와 목표 6개(Game art and 3D, Marketing and brand visuals, Video, music video, and audio, Consistent characters and custom models, Images and editing, ChatGPT and Codex pets) 중 Game Developer는 Expert 패밀리 README로 안내하고 나머지 15개 절이 `npx skills add` 명령을 싣는다. `npx skills update`로 갱신한다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 정량 요약(2026-12-22 조회·실측)

| 항목 | 값 |
| :--- | :--- |
| 스타 / 포크 / 워처 | 5,769 / 545 / 20 |
| 열린 이슈 / PR | 28 / 34(합계 open issues 62) |
| 생성 / 최근 push | 2026-08-12 10:08 UTC / 2026-12-20 18:02 UTC |
| 커밋 / 머지 PR / 기여자 | 446 / 446 / 17 |
| 공개 릴리스 / 최신 | 33 / `skills-v0.64.0`(2026-12-14) |
| 라이선스 / 언어 | MIT / Python |
| 파일 수(비 `.git`) | 2,474(`skills/` 1,969, `tests/` 369) |
| `SKILL.md` 수 | 200(코어 87, DCC 61, 게임 엔진 52) |
| 그룹 / 플러그인 / 매니페스트 | 25 / 25 / 200항목(`scenarioAgent` true 72) |
| 테스트 스위트 | 28(코어 스크립트 19 + Expert 패밀리 9) |
| GitHub Actions 워크플로 | 14 |

### B. 본문 워드 예산 실측(프론트매터 제외, 공백 분할)

| 구분 | n | 평균 | 중앙값 | 최소 | 최대 | 2,000단어 초과 | 1,000단어 미만 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Scenario 코어 | 87 | 1,408 | 1,331 | 598 | 2,500 | 13 | 26 |
| Expert tools | 113 | 2,268 | 2,296 | 1,776 | 2,500 | 105 | 0 |
| 전체 | 200 | 1,893 | 2,195 | 598 | 2,500 | 118 | 26 |

코어는 1,000단어 목표에 맞춰 짧게 쓰고, Expert는 1,000단어 목표를 초과해 2,500단어 상한 직전까지 채운다(105/113이 2,000단어 초과). Expert는 애플리케이션별 API 함정·실행 채널·검수 루브릭을 담아야 해 설명(평균 521자, 최대 944자)도 코어(평균 460자, 최대 499자)보다 길다. 이는 1,000단어 목표가 코어 작성용이며 Expert는 작성자 재량으로 더 길게 두었기 때문이다(`docs/expert-tools.md`).

### C. Expert 패밀리 검증 현황 — 같은 방법, 다른 성숙도

| 패밀리 | 스킬 | 축적 소스 | 블라인드 작성 계획(스킬 없음 → 있음) | 실측·검증 상태 |
| :--- | ---: | :--- | :--- | :--- |
| ZBrush | 9 | 영상 150개(61시간), 문서 54쪽 | 43% → 91%(7개 시나리오 모두 개선) | 에이전트 브리지(ZBrush 스크립트 스트로크·대화상자 없는 내보내기)는 실측 증명, 전체 스킬 라이브 테스트는 ZBrush 시작 지연으로 차단 |
| Blender | 15 | 영상 약 200개(Blender Studio·Conference 등) | 스킬 유무 블라인드 7/7 승 | 12개 테스트 스위트가 Blender 5.2.1 헤드리스 통과, 납품 게이트 `bx_audit.deliverable()` 라이브 스위트, 리토폴로지·베이크+머티리얼 실행 테스트 우위, 스컬프팅 동등 이상, 바운싱 볼 동등 |
| Maya | 11 | 영상 123개(65시간), 문서 49쪽 | 61% → 91%(8개 시나리오 모두 개선) | 오프라인 테스트된 `mx_<domain>.py` 모듈; 계획 채점 중심 |
| 3ds Max | 12 | 영상 148개, 문서 130쪽 | 62% → 94%(12개 브리프 모두 개선) | 오프라인 테스트 184개(그중 66개는 시뮬레이션 `pymxs` 대상 lead 툴킷), 문서가 확인 못 한 API는 `[verify]`; 3ds Max 2027 Windows 대상 |
| After Effects | 14 | 영상 200개, 문서·기사 97쪽 | 별도 수치 미기재 | 코드 블록마다 `checked: live 27.0`(macOS 메일박스 브리지) 또는 `checked: doc` 표기; 오프라인 검사(플랜트 결함 탐지·물리 조명 기준 렌더 통과) |
| Unreal Engine | 10 | 영상 115개(77시간), 공식 문서 82쪽 | 51% → 95%(9개 시나리오 모두 개선) | **엔진 실측 0건**: 빌드 당시 엔진 미설치(Epic 로그인 대기). 오프라인 검사 1,534개만 통과(시스템 Python과 가짜 `unreal` 모듈), 모든 API 이름에 "not yet run in Unreal" 표시, C++ 빌드·MCP 툴셋 미검증 |
| Unity | 14 | 영상 203개(84시간), 문서 76쪽 | 63% → 97%(12개 시나리오 모두 개선) | Unity 6000.3.21f1 macOS(Apple Silicon)에서 라이브 테스트·검사 **447개**, macOS/Web/서명 Android AAB/iOS Xcode 익스포트 빌드(Web은 헤드리스 Chrome 로드); 휴대폰 설치·스토어 업로드·Apple 서명·실결제·광고·Safari 등 미실행 |
| Godot | 14 | 영상 216개(약 80시간), 문서 74쪽 | 79%(143/180) → 92%(165/180), 10개 개선·1개 동점·1개 악화(3D world 13 vs 14) | Godot 4.7.2.stable macOS에서 모든 절차 실측(헤드리스 `--script`, `--import`, 윈도우 캡처, GUT·gdUnit4, ENet 클라이언트·서버, macOS/Web/Android APK/iOS Xcode 프로젝트 익스포트); 기준선 에이전트가 설치된 Godot 4.7.2를 탐색할 수 있어 격차가 작음; 셀 C# 검사(L11)·phone installs·스토어 업로드 등 미실행 |
| Roblox Studio | 14 | 영상 214개, 문서·기사 85쪽 | 60%(108/180) → 97%(174/180), 12개 모두 개선 | Roblox Studio 0.743 macOS(Apple Silicon)에서 라이브 테스트(전문가 36, 데이터 26, 성능 25(4 skip), 네트워킹 24(1 skip) 등); 퍼블리싱·Open Cloud 라이브 경험·Marketplace/UGC 업로드·실결제·라이브 DataStore(시뮬레이션으로 대체)·멀티클라이언트·Team Create·휴대폰/콘솔/VR·Windows 미실행 |

블라인드 수치는 모두 작성된 **계획**을 시나리오당 채점자 1명·조건당 답 1개로 채점한 방향성 지표다. 저장소 스스로 "통계가 아니라 방향"이라고 못 박고, 일부는 리팩터링 전에 측정돼 재채점되지 않았다(Godot·Unity). 한 채점자의 주장(OmniLight3D shadow mode)이 라이브 검사에서 틀렸던 사례도 기록돼 있다. 이 표는 "같은 스킬 방법론으로 만든 9개 패밀리의 완성도가 ZBrush·Blender·Unity·Godot·Roblox(실측 풍부)에서 Unreal·Maya·3ds Max·After Effects(계획·오프라인 중심)까지 넓게 갈린다"는 점을 정면으로 보여준다.

### D. 프로세스 비용과 릴리스 속도 — 공개된 운영 데이터

`docs/decisions.md`는 2026-09-01~12-18(UTC)에 열려 12-19까지 머지된 PR 354건 중 191건에 `## Skill validation:` 주석(총 365개)이 달렸고, 이전 보고 절차가 만든 비용을 기록한다: 54건은 GitHub 사용자 첨부, 26건은 별도 호스팅, 75건은 같은 스킬을 여러 보고가 이름 지음, 14건은 본문이 최신 보고 URL을 빠뜨림. 보고 1건 PR 101건의 열림→머지 중앙값은 16.5시간, 보고 여러 건 PR 90건은 49.9시간이었고, 후자는 리뷰 스레드 중앙값도 1개 vs 3개였다. 이 저장소가 Markdown PR 아티팩트로 증거를 일원화하고, 스킬별로 이름을 고정(`validation-<skill>-<mode>`)하고, 신선한 테스터 규칙을 둔 근거다.

### E. 구조 비교 — 스킬 팩·미디어 생성 도구로서의 위치

| 축 | Scenario Agent Skills | Cinetic Studio(아카이브 90편) | 일반 스킬 라이브러리·단발 스킬 팩 | Scenario REST API·SDK 직접 호출 |
| :--- | :--- | :--- | :--- | :--- |
| 단위 | 200개 스킬(코어 87 + Expert 113), 25 그룹 | 휴대용 스킬 1폴더 + Remotion 키트, 측정·합성 Python 도구 | 스킬 폴더·단일 `SKILL.md` | 코드·스크립트 |
| 표면 | Scenario MCP + 로컬 DCC·게임 엔진 | Remotion/렌더러 독립 | 다양 | HTTP |
| 비용 통제 | `recommend` → `dry_run` CU 견적 → 예산 부등식·429 분류·Relax mode | 측정 게이트(LUFS·프레임·루프)와 평가 비용 3배 공개 | 없음 또는 문서 언급 | 사용자가 직접 구현 |
| 검증 | 28개 테스트 스위트 + Application test + PR 아티팩트 + 블라인드 작성 계획 | 7개 브리프·121개 기대치·7라운드 블라인드 쌍대 평가 | 스킬마다 제각각 | 없음(소비자 책임) |
| 일관성 | baseline+delta·참조 이미지·스타일 id·컨트롤 맵·학습 모델·품질 게이트 | 브랜드 보드·하우스 스타일 비교자 | 없음 | 사용자 구현 |
| 유지 거버넌스 | 생성 매니페스트·README 대조·13검사·release-please | CI·카탈로그 정합·평가 스크립트 | 없음 | 없음 |

차별점은 **모델 카탈로그를 고정하지 않고 발견·견적·검증을 스킬 계약으로 캡처한 것**이다. 단발 스킬 팩은 도구 이름·모델 id가 바뀌면 부패하지만, 이 저장소는 "버전은 데이터, 스킬 이름은 영속" 원칙과 베이스·제네릭 도구로 갱신 비용을 낮추려 한다. 다만 그 대가로 상용 외부 서비스와 계정에 결박되고, Expert 113개는 대부분 무료가 아닌 전문 DCC 소프트웨어 라이선스를 요구한다.

---

## 4. 한계점 및 실패 모드 (Limitations & Trade-offs)

1. **상용 Scenario MCP 의존과 CU 과금**. 코어 87개는 Scenario 계정·MCP 연결·CU가 있어야 동작한다. Scenario 공개 지식베이스(2026-12-19 갱신, 2026-12-22 조회) 기준으로 Free는 하루 50 CU(UTC 00:00 리셋), 조직 1개·좌석 1·프로젝트 1, 동시 생성 2개이고, 무료 CU를 받으려면 조직 관리자가 결제 수단을 등록해야 하며(과금 없음), API 키는 Free에서 동작하지 않고, Free 플랜 산출물은 개인·평가용으로 상업 사용이 금지된다(유료 플랜으로 올려도 이전 산출물의 상업 권한이 소급되지 않아 재생성 필요). 유료는 Starter $15/월 1,500 CU, Pro $45/월 5,000 CU(+10% 할인), Max $75/월 10,000 CU(+20% 할인, 좌석 $30/월), Enterprise 커스텀이며, CU는 이월되지 않는다. Pro·Max·Enterprise는 CU가 바닥나면 웹 앱에서 Relax mode(대기 후 생성)로 바뀌지만 API 키 요청은 한도에서 멈춘다. 추가 CU는 12개월 유효. 가격·정책은 변경될 수 있다.
2. **스코프·조직·요금제 게이트**. 모든 호출이 `(team_id, project_id)`를 요구하고, 잘못된 쌍은 다른 프로젝트에 자산을 쓸 수 있어 사용자 확인이 원칙이다. `403`(멤버 아님·잘못된 스코프), `402 payment_method_required`(무료 팀에 카드 없음), 요금제 승격이 필요한 모델(`recommend`가 `requires_plan_upgrade`로 표시), Enterprise 전용 Quality Gate, 팀별 비공개 카탈로그 차이, OAuth 전용 `memory_recall` 등이 실패 모드로 명시돼 있다. 무인 실행(unattended)에서는 작업이 스코프·예산·허용 동작을 주지 않으면 멈추고 보고해야 한다.
3. **모델·도구 표면의 빠른 변동**. 500+ 모델, 3주 만에 v0.63.0→v0.64.0, 3.5개월에 33 릴리스. 저자 시점 가격·기본값·멤버 목록은 "at authoring time"으로 헤지돼 있고, 은퇴 모델 410·`deprecated:<successor>`·폐기 멤버를 다루는 분기는 스킬 본문의 큰 비중을 차지한다. 그럼에도 `mcp.scenario.com/docs/tools`와 팀 카탈로그가 최종 진실이므로, 오래된 스킬을 쓰면 옛 멤버·가격·기본값을 가르칠 수 있다. 커밋 핀 설치가 검토 상태를 고정하는 수단이다.
4. **Expert tools 성숙도 격차와 라이선스·플랫폼 요구**. Unreal Engine 패밀리는 엔진 안에서 한 번도 실행되지 않았고(오프라인 1,534검사뿐), ZBrush는 브리지만 실측돼 전체 라이브 테스트가 막혀 있으며, Maya·3ds Max·After Effects는 블라인드 작성 계획·오프라인 검사가 중심이다. Blender·Unity·Godot·Roblox는 라이브 검증이 풍부하지만 "Not run" 목록(휴대폰 설치·스토어 업로드·실결제·Apple 서명 등)이 각 패밀리 README에 남아 있다. 또한 Blender 5.2, Maya 2027, 3ds Max 2027(Windows), After Effects 27.0, Unity 6.3 LTS(macOS Apple Silicon 테스트), Godot 4.7.2, Roblox Studio 0.743, ZBrush 2026.2 같은 **유료·대형 애플리케이션**이 각각 필요하고, 테스트가 macOS 중심이라 Windows/Linux 동작은 별도 확인이 필요하다. Expert는 `skill_get`으로 받을 수 없고 Scenario 앱 에이전트도 실행하지 않는다.
5. **평가 해상도의 한계(자기 보고)**. Expert 블라인드 수치는 시나리오당 채점자 1명·조건당 답 1개로 측정한 작성 계획 점수이며, 실제 완성 게임·영상 품질이 아니다. Godot은 기준선이 설치된 엔진을 탐색할 수 있었고, 일부는 리팩터링 전 점수다. 한 채점자 주장이 라이브 검사에서 틀린 사례도 있다. 블라인드 비교는 실행 간 분산·채점자 잡음을 통제하지 못하므로 "스킬이 방향을 이끈다"는 근거로만 읽어야 한다.
6. **에이전트 실행·과금 사고 경로**. 실행기에서 최상위 키를 잘못 두면 조용히 무시돼 가짜 scope 오류가 나거나 `dry_run`이 과금 실행이 된다. 품질 게이트 일반 호출은 저장 판정이 없으면 유료 분석으로 승격되고, `rerun: true`는 재과금·덮어쓰기다. 전송 오류 뒤 `jobs_list` 확인 없이 재실행하면 이중 청구될 수 있고, `job_cancel`은 대부분의 생성 작업을 거부해 배치를 중간에 멈추기 어렵다. 429를 이름만 보고 추론하지 말고 `actionLimit`·`actionValue`·`remainingSeconds`를 확인하게 한 이유다. 업로드에서는 체크섬 헤더가 403을 만들고, base64를 다시 타이핑하면 손상된다. `jobs_wait`는 최대 32 job, 타임아웃 인자 없음.
7. **컨텍스트·설치비**. 200개 스킬의 `description` 총량 98,878자(≈2.5만 토큰)가 상시 부하로 들어오고, 200개 중 118개가 2,000단어를 넘는다. README가 `--skill "*"`를 금지하고 Expert를 기본 명령에서 빼는 이유다. 그럼에도 코어 전체를 설치하는 기본 명령이 87개 이름을 나열하는 긴 한 줄이라 CLI 사용성이 거칠다(그룹 플래그는 업스트림 미지원, 설치 메뉴는 미선택 상태로 열림).
8. **라이선스·콘텐츠 책임의 분리**. 저장소 코드·스킬 텍스트는 MIT지만 생성 자산은 Scenario 약관·요금제(Free 비상업)·각 모델 제공자 약관·콘텐츠 모더레이션을 따른다. 스킬은 AI 고지 마크·배지·컴플라이언스 오버레이를 굽지 않고, 배포 컴플라이언스는 전문가(사용자)의 몫으로 남겨 둔다. xAI 모더레이션으로 중단된 생성은 환불되지 않는다. 스킬 텍스트는 공개 표면만 인용하는 규칙(내부 저장소·내부 프로젝트명·실제 자격증명·가격 내부값 금지)에 묶여 있다.
9. **영어 전용과 도구 제약**. 모든 스킬·문서·에러 안내가 영어이고, 설치는 Node 22+ CLI(`npx skills`)를 요구한다. 핵심 스킬의 일부 Python 스크립트는 Python 3.11+, ffmpeg, numpy 같은 로컬 의존성을 가진다. Quality Gate는 이미지 전용이며 영상·3D·오디오 자산은 별도 검수가 필요하다. `scenario-blender`는 이 저장소에서 빠졌고 확장 저장소에서 설치한다.
10. **공개 목록의 범위**. GitHub Releases API는 `skills-v0.37.3`(2026-08-28)부터 33건만 보이지만 `CHANGELOG.md`는 0.38.0–0.64.0의 32개 절을 담는다. 저장소 생성(2026-08-12)부터 첫 GitHub Release까지의 이력은 이 목록 밖이며, 이 문서의 별·커밋·릴리스 수치는 2026-12-22 12:5x KST 스냅숏이다.

---

## 5. 연구 및 실무 활용 포인트 (Research Impact)

- **스킬을 "결정 계약 + 예산 게이트 + 검증 프로토콜"로 닫는 패턴**. 이 저장소에서 가장 이식성이 높은 것은 개별 모델 지식이 아니라 **운영 계약**이다. ① 발견(`recommend`/`search`)과 스키마 확인을 분리하고, ② 가격은 `dry_run` 견적으로 확정하며, ③ 지출 전 예산 부등식과 사용자/과제 상한을 확인하고, ④ 429·410·전송 오류를 클래스별로 다르게 복구하고, ⑤ 산출물은 전 프레임 콘택트 시트와 사전 등록 기준으로 채점하며, ⑥ 증거와 함께 PR 아티팩트로 남긴다. 생성 모델을 쓰는 다른 에이전트 워크플로(비디오 편집, 음성 합성, 문서 생성)에도 그대로 복제할 수 있는 템플릿이다.
- **"버전은 데이터, 이름은 영속"이라는 스킬 수명 설계**. 모델 세대가 몇 달마다 바뀌는 생태계에서 스킬 이름에 버전을 넣지 않고 `description` 키워드로 검색성을 보존하며, 멤버 차이는 `model_schema_get`으로 읽는다는 원칙은 스킬 라이브러리의 유지비를 크게 낮춘다. 동시에 폐기·은퇴 모델 처리 분기(410의 `replacementModelId`, `deprecated:<successor>`, `caveats`)를 표준화한 점도 재사용 가치가 높다.
- **두 표면 분리: 호스팅 MCP와 로컬 DCC/게임 엔진 Expert**. 같은 Agent Skills 규격 안에서 호스팅 도구 오케스트레이션(코어)과 로컬 애플리케이션 지식(Expert)을 폴더·그룹·설치 단위·검증 방식으로 분리하고, `scenarioAgent`·`skill_get` 같은 가시성 술어로 실행 주체별 노출을 제어한다. Expert는 lead `scripts/` 공유, 패밀리 단위 설치, 패밀리 밖 유지보수 README, 오프라인·가짜 모듈 테스트와 조건부 라이브 워크플로라는 패턴으로 "애플리케이션 지식을 스킬로 증류하는 법"을 보여준다.
- **컨텍스트 예산의 공학**. 단어당 약 1.75토큰, 2,500단어≈4,400토큰, 압축 후 25,000토큰 공유 풀·스킬별 5,000토큰 천장이라는 수치에서 1,000단어 목표/2,500단어 상한과 팬아웃 알림을 유도한 과정은 스킬 설계의 참조 구현이다. "상시 로드되는 설명은 name+description뿐이므로 전체 설치를 막는다"는 결정과 설명 총량(≈2.5만 토큰) 실측도 함께 볼 만하다.
- **미디어 제작 실무 진입점**. 게임 아트(스프라이트·타일셋·텍스처·스카이박스·3D·Unreal/Unity/Godot/Roblox), 마케팅(제품 숏·UGC·영상 광고·게임 UA 광고·플레이어블 광고·형식 파생), 영상(뮤직비디오·키네틱 필름·색보정·캡션), 애니메이션(스프라이트·Blender 2D 애니메이션), 소셜(ChatGPT/Codex 펫·팬캠·릴 리캐스트)까지 16개 코어 그룹이 목표별로 묶여 있고, `INSTALL.md`가 역할 10개·목표 6개 절(그중 15개 설치 명령, Game Developer는 Expert 패밀리 README 안내)로 진입점을 제공한다. 실무에서는 `scenario` + `scenario-image` + `scenario-seedance-drafts`(또는 `scenario-video`)로 시작해, 첫 유료 실행 전 `dry_run` 견적과 기준 통과 조건을 적고, 결과를 컬렉션·태그로 정리하며, `scenario-quality-gate`/`scenario-refine-loop`로 3라운드 안에 마감하는 흐름이 가장 빠르다. Expert 패밀리는 대응하는 lead 스킬(예: `scenario-blender-expert`)부터 읽고 패밀리 전체를 설치해야 한다.
- **연구·평가 활용**. `scenario-model-comparison`의 프로토콜(동일 브리프·바이트 동일 프롬프트·후보 3–5개·사전 등록 통과/실패 기준·견적/지연/크기/자산 id 기록·콘택트 시트 증거·컬렉션 정리)은 생성 모델 베이크오프의 재현 가능한 최소 계약이다. `scenario-seedance-drafts`의 드래프트 손익분기식과 7일 창, `scenario-seedance-music-video`의 박 타임코드 식, `scenario-formats`의 파생 사다리(resize → cover crop → expand → generative reframe → native recompose, 파생물의 파생 금지, 리프레임→그레이딩/그레인 순서, 레터링은 마지막)는 미디어 생성 파이프라인을 정량적으로 문서화하는 예시다. 다만 어떤 수치도 모델·가격·카탈로그가 바뀌면 재측정해야 한다.
