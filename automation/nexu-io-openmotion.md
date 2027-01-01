# 🎬 OpenMotion (nexu-io/openmotion): 레퍼런스 영상을 편집 가능한 모션으로 복각하는 에이전틱 영상 스튜디오 — Motion.md 287편·공개 MCP 23이름·HTML/GSAP 합성·FFmpeg/FFprobe 내보내기 검증

- **Repository**: [nexu-io/openmotion](https://github.com/nexu-io/openmotion) · 홈페이지 [open-design.ai/motion](https://open-design.ai/motion/) · MCP 계약 [`docs/mcp-phase1-tools.md`](https://github.com/nexu-io/openmotion/blob/main/docs/mcp-phase1-tools.md) · Motion.md [`docs/motion-md.md`](https://github.com/nexu-io/openmotion/blob/main/docs/motion-md.md) · Hyperframes 통합 [`docs/hyperframes.md`](https://github.com/nexu-io/openmotion/blob/main/docs/hyperframes.md) · 제품 아키텍처 [`docs/product/architecture.md`](https://github.com/nexu-io/openmotion/blob/main/docs/product/architecture.md) · Model Gateway [`docs/model-gateway.md`](https://github.com/nexu-io/openmotion/blob/main/docs/model-gateway.md) · 템플릿 카탈로그 [`docs/template-catalog.md`](https://github.com/nexu-io/openmotion/blob/main/docs/template-catalog.md) · 내보내기 검증 [`scripts/verify-export.ts`](https://github.com/nexu-io/openmotion/blob/main/scripts/verify-export.ts)
- **Stars**: ⭐ 21,893 (forks 2,215, watchers 63, open issues 181, created 2026-05-11 09:40 UTC, last push 2027-01-01 00:38 UTC, 기본 브랜치 `main`, 저장소 크기 1,006,049 KB, topics `agent-skills`·`ai-agents`·`claude-code`·`codex`·`dsh`·`ffmpeg`·`local-first`·`mcp`·`motion-graphics`·`video-generation` 등 20개), 누적 커밋 **997개**, 기여자 상위 `open-design-crew[bot]` 364·`luogao` 109·`Awek-015` 46·`huihui-crypto` 42·`pftom` 41, GitHub Release **4개**(`v0.1.0` 2026-11-17 → **`v0.2.1`** 2026-11-21)과 추가 태그 `v0.6.8-test.21`, npm `@openmotion/app` dist-tag `latest` **0.2.1**(`candidate`/`test` 0.6.8-test.21), GitHub 언어 TypeScript 30.66 MB·HTML 13.74 MB·CSS 3.02 MB·JavaScript 2.63 MB·Python 414 KB·Shell·Dockerfile·PowerShell·NSIS·PLpgSQL, **Apache-2.0**, 2027-01-01 16:17~16:55 KST `gh api`·트리 API(트리 SHA `7390abc`, 블롭 15,684개·244 MB)·npm 레지스트리 실측
- **Category**: `Automation` / Agentic Video Studio · Motion Graphics · Video-as-Code · Model Context Protocol · Bring Your Own Agent/Keys
- **Project**: OpenDesign 팀(`nexu-io`)이 공개한 **"오픈소스 Claude Motion·CapCut 대체"** 에이전틱 영상 스튜디오. 레퍼런스 영상(또는 소셜 영상 링크)을 분석해 샷·타이밍·전환·타이포·사운드를 **Motion.md**로 적고, 로컬 에이전트가 HTML/CSS/JS/GSAP 장면으로 다시 지어 Studio 타임라인에서 편집한 뒤 Chromium+FFmpeg로 MP4를 뽑는다. 이 저장소는 원래 `nexu-io/html-anything`에서 이름이 바뀌었고(`legacy` 브랜치에 이전 앱 보존), 2026-05-11 생성 뒤 8개월 만에 스타 2.1만·커밋 997개에 도달했다. Cloud Phase 1(Postgres+CAS+BullMQ 컨테이너 런타임)과 로컬 BYOK 런타임이 한 코드베이스에 공존한다.
- **License / Runtime**: 애플리케이션은 **Apache-2.0**([`LICENSE`](https://github.com/nexu-io/openmotion/blob/main/LICENSE)); 제3자 코드·템플릿·미디어·폰트는 각자 라이선스를 유지한다(Brand Kit 소스 152개, 템플릿 NOTICE, `studio/LICENSE`, 디자인 라이브러리 NOTICE). 런타임은 **Node.js**(`package.json` engines `>=22.18.0`, README·CI 고정 26.11.1, `--experimental-strip-types`로 TypeScript 직접 실행), 소스 미리보기·내보내기에 **Chrome/Chromium + FFmpeg/FFprobe**, Studio는 React 19.2.9·TypeScript 5.9.3·Vite 6.4.5·Tailwind CSS 4.3.3·Zustand 5.0.11·CodeMirror·Dockview, 합성 엔진은 **Hyperframes 0.9.7** 고정(`@hyperframes/core`·`lint`·`parsers`·`player`·`sdk`·`shader-transitions`·`studio-server`) + `gsap 3.15.0`, 백엔드는 Hono 4.13·Drizzle ORM 0.41·BullMQ 5.48·ioredis·pg·jose, 렌더는 puppeteer-core 25.16·sharp 0.35.5, 미디어는 mediabunny 1.48.
- **Key Themes**: **Motion.md**(샷 순서·타이밍·전환·교체 가능 자산·Brand Kit을 적는 Markdown)와 **Motion Package v0.2** 초안(`motion-package.json` 매니페스트·`DESIGN.md` 참조·선택 `SKILL.md`·해시 인벤토리), 카탈로그 **287개 템플릿**(각 `TEMPLATE.md`+`motion.md`, 저장소 전체 `motion.md` 291개)·라이브러리 **스킬 104개**·**Brand Kit 152개**·디자인 스킬 157개, **BYOA**(로컬 에이전트 22종: Claude Code·Codex·WorkBuddy·DeepSeek Harness·Gemini CLI·Cursor Agent 등)·**BYOK**(Codex Image 로컬 어댑터, fal.ai·Atlas Cloud·WaveSpeedAI, OpenDesign 계정), 공개 MCP **23개 등록 이름**(phase1 프로필: 영상/워크스페이스 18개 + 호환 별칭 1개 포함, `opendesign_catalog`, Design Studio HTML 도구 4개; stdio 선택 확장 2개), **revision 가드 편집**(`expectedRevision`/`expectedVersionId`/`requestId`)과 **고정 스냅숏 내보내기**, `verify-export.ts`의 기술 검증(file·ffprobe·MP4 컨테이너·H.264/yuv420p 단일 비디오 스트림·치수·프레임레이트·AAC 오디오 정책·용량(video+container)·전체 디코드·디코드 프레임 수·seek 3점 framemd5·파일 불변·SHA-256), 컨테이너 우선 클라우드(Postgres+CAS+S3, Redis/BullMQ, `api`·`worker-media`·`worker-render`·`catalog-sync`), 템플릿·미디어의 CMS/R2/LFS 저장 정책(체크아웃 128 MiB 권고, 템플릿 자산 150 MiB 상한)

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

"레퍼런스 영상과 똑같은 리듬으로, 우리 브랜드의 영상을 만든다"는 작업은 사람에게는 몇 시간의 노동이고, AI 에이전트에게는 세 가지가 동시에 어렵다 — 영상의 **움직임 언어**를 이해하는 일, 그 이해를 **편집 가능한 산출물**로 남기는 일, 그리고 결과를 **검증**하는 일이다. OpenMotion이 README와 설계 문서에서 겨냥하는 병목은 여섯이다.

1. **레퍼런스는 보이지만 재사용되지 않는다.** 좋은 광고의 훅·샷 순서·카메라 무브·전환·타이포·사운드 큐는 영상 안에 갇혀 있어, 다른 사람이 자기 브랜드로 같은 리듬을 만들려면 처음부터 다시 본다. OpenMotion은 이를 **Motion.md**라는 Markdown 형식으로 적게 한다: 샷 순서, 타이밍, 전환, **바꿀 수 있는 것**(제목·제품·CTA·자산)과 **지켜야 하는 것**(타이밍·카메라·리듬)을 분리하고, Brand Kit 절에 정체성·승인된 제품 사실·로고·보이스를 적는다. 카탈로그의 287개 템플릿이 각각 `motion.md`를 갖는다.
2. **영상 편집기는 에이전트에게 닫혀 있다.** CapCut·Descript 같은 도구는 클라우드·계정·구독 뒤에 있고 에이전트가 타임라인을 직접 다룰 공개 인터페이스가 없다. OpenMotion은 영상을 **HTML/CSS/JS 장면**(Video as Code)으로 두고, 사람은 Studio(React 타임라인·DOM 편집)에서, 에이전트는 stdio/Streamable HTTP **MCP 도구**로 **같은 HTML 프로젝트 소스**를 편집한다. 편집은 revision 검사를 통과해야 하고, 내보내기는 작업 시작 시의 스냅숏에 고정된다.
3. **모델 선택이 바뀔 때마다 생성 파이프라인이 깨진다.** 이미지·비디오·음악·TTS 모델과 제공자가 계속 바뀌고, 서비스마다 인증·파라미터·참조 제한이 다르다. OpenMotion은 워크스페이스 단위 **Model Gateway** 하나로 모델 발견·라우팅·비동기 작업·자산 저장을 처리한다. 명시 모델 > 모달 기본 라우트 > 자동 선택 순으로 고르고, **설정된 라우트가 불가능하면 조용히 다른 유료 제공자로 바꾸지 않고 명시적으로 실패**한다. 생성 작업은 영속화되고, 불완전·중단된 생성은 자동 재제출하지 않으며, 완료된 작업도 타임라인에 자동 배치되지 않는다(사람이 고른다).
4. **"영상이 만들어졌다"와 "플레이어에서 제대로 재생된다"는 다르다.** 브라우저 캡처·FFmpeg 인코딩은 컨테이너·코덱·프레임레이트·오디오 길이·마지막 프레임에서 어긋나기 쉽다. OpenMotion은 모든 내보내기에 **기대 스펙**(width·height·fps 1–240·duration·audio required/silent/optional)을 붙이고, `verify-export.ts`가 MP4 컨테이너·단일 H.264/yuv420p 스트림·치수·평균/명목 프레임레이트·AAC 정책·비디오와 컨테이너 양쪽 용량·전체 디코드·디코드 프레임 수·첫/중간/끝 프레임 seek·파일 불변·SHA-256을 자동 점검한다.
5. **지식이 한 사람의 프로젝트에 갇힌다.** 레퍼런스 분석 결과와 재현 방법이 프로젝트마다 사라지면 다음 사람이 또 처음부터 본다. OpenMotion은 템플릿·스킬(라이브러리 104개 + 디자인 스킬 157개)·컴포넌트·Brand Kit·Motion Package를 **재사용 가능한 지식**으로 저장소와 카탈로그에 모은다. 스킬은 지침 문서이고 MCP 도구 수와는 별개다(핵심 창작 스킬 5개 + `openmotion-media` + 진입 스킬 `openmotion`).
6. **로컬 작업은 커지고, 협업은 디스크를 요구한다.** 저장소는 블롭 15,684개 244 MB(웹 이미지 webp 2,649개, json 2,430개, ts 2,222개, md 1,878개, js 1,837개, html 1,181개, tsx 1,047개)로, 전체 클론은 1 GB급이다. OpenMotion은 Git LFS를 기본 비활성(`.lfsconfig`)으로 두고 100 KB 초과 README·미리보기 이미지를 불변 R2 URL로 옮겼으며(그림 변환만 134 MB 절감), 클라우드 Phase 1은 **디스크 없는 컨테이너 런타임**(메타데이터 Postgres, 큐·워커 생존 Redis/BullMQ, 불변 프로젝트·자산·영상 S3 호환 CAS)으로 설계됐다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 15,684 블롭·244 MB, 라이브러리가 93 MB

| 디렉터리 | 블롭 | 크기 | 내용 |
| :--- | ---: | ---: | :--- |
| `library/` | 9,038 | 92.9 MB | 카탈로그 템플릿 287개(`library/templates/catalog/<id>/`에 `TEMPLATE.md`·`motion.md`), 스킬 104개(`library/skills/*/SKILL.md`), Brand Kit 소스 152개(`library/brand-kits/sources/<brand>/`의 `DESIGN.md`·`manifest.json`·`tokens.css`), 디자인 스킬 157개, 컴포넌트 56파일 |
| `studio/` | 3,390 | 59.7 MB | React 19 Studio 소스(`studio/src/` 3,016파일 53 MB; TS/TSX 2,566파일 21.8 MB), `studio/tests/` 127파일(그중 `.test.` 17개, e2e는 Node 스크립트) |
| `templates/` | 862 | 45.3 MB | 내장·예제 템플릿 자산 |
| `docs/` | 356 | 12.5 MB | Markdown 94개 + 다이어그램·스크린샷·README 번역(중국어·일본어 포함) |
| `web/` | 610 | 7.4 MB | 마케팅·디자인 시스템 자산(폰트 NOTICES 포함) |
| `examples/` | 65 | 5.7 MB | 참고 예제 |
| `template-library/` | 84 | 4.2 MB | Hyperframes 공식 템플릿(고정 커밋·Apache-2.0·NOTICE) |
| `tests/` | 155 | 3.1 MB | Node 테스트 러너·Vitest(테스트 파일 133개) |
| `src/` | 190 | 2.9 MB | 백엔드 TypeScript 181파일(2.76 MB): 서비스·MCP·모델 게이트웨이·워커·Studio API |
| `packages/` | 320 | 2.4 MB | 공용 패키지(OpenDesign UI, design system, observability 등) |
| `shared/` | 155 | 1.3 MB | 무자격 계약: `gateway.ts`, `provider-registry.ts`, `mcp-registry.ts`, `mcp-profiles.json`, `export-spec.ts`, `game-tools.ts` 등 |
| `desktop/` | 86 | 1.3 MB | 데스크톱 셸(`desktop-v*` 태그로 별도 배포) |
| `mcp-ui/` | 27 | 1.1 MB | MCP-UI 템플릿 추천 카드·스토리보드 |
| 루트·`skills/`·`integrations/`·`scripts/`·`.github/`·`gateway/`·`deploy/`·`tracking/`·`.agents/`·`.codex-plugin/`·`workers/` | 300여 | 4.5 MB | 루트 32파일(`server.ts`, `hyperframes.ts` 27 KB, `package.json`, `CHANGELOG.md`, `install.sh` 등), 핵심 스킬 9개 디렉터리, 에이전트 어댑터, 스크립트 77개, 워크플로 19개, 브랜드 캡처·게이트웨이 22파일, Cloudflare 워커 2개 |

- **확장자 분포**: webp 2,649, json 2,430, ts 2,222, md 1,878, js 1,837, html 1,181, tsx 1,047, css 993, svg 233, mjs 199, jpg 189, mp4 178, yaml 128, png 89, py 43, m4a 43, ttf 43, woff2 25.
- **워크플로 19개**: `ci.yml`, `container-images.yml`, `deploy-cloud-test.yml`, `desktop-release.yml`(서명·공증 `desktop-v*`), `desktop-coinstall.yml`, `motion-candidate.yml`/`motion-publish-test.yml`/`motion-release-checks.yml`/`motion-install-check.yml`/`motion-publication-recovery.yml`, `publish-template-catalog.yml`, `publish-game-static-play.yml`, `openapi-shadow.yml`, `prepare-pr-media.yml`, `dsh-integration.yml`, `device-identity-check.yml`, `pullfrog.yml`, `star-history.yml` 등. `ci.yml` 잡은 템플릿 라이브러리 정책, 유지보수 보고, 소스 검사(Node 26.11.1), Studio 회귀(샤드 2), 클라우드 백엔드·보안 스캔·컨테이너 검사로 나뉜다.
- **최근 커밋**: 2026-12-28~29의 보안·호스팅 수정(Design 미리보기 브리지 부모 프레임 검증, 프로젝트 경로 격리·아카이브 엔트리 검증, 레거시 데스크톱 보호·파일럿 업데이트 피드, 게이트웨이 마운트 Motion 로그인)이 마지막이고, `pushed_at`(2027-01-01 00:38 UTC)은 다른 ref 푸시를 포함한다.

### B. 진실의 원천과 revision 가드 — 사람과 에이전트가 같은 파일을 편집한다

- **한 프로젝트 = HTML/CSS/JS 소스 + 미디어 + Studio 데이터**(업스트림 Hyperframes의 두 Studio manifest 포함). **내용 revision**은 소스 파일·미디어·두 manifest를 덮고 미리보기·썸네일 캐시는 제외한다. 프로세스 간 파일 잠금은 플러그인 도구끼리만 제약하며, 외부 편집기를 같은 트랜잭션으로 볼 수는 없다고 `docs/hyperframes.md`가 명시한다. 버전 거절은 읽기와 쓰기 사이에 이미 일어난 변경을 막아 주지만, 활발히 쓰는 Studio와의 완전한 직렬화를 약속하지 않는다.
- **낙관적 동시성 제어**: 편집 요청은 `expectedRevision`(도구에 따라 `expectedVersionId`)을 싣고, 현재 revision과 같을 때만 적용된다. 생성·내보내기·복원 요청은 `requestId`로 중복 제거되고, "적용되지 않음"이 확인된 오류(`applied=false`)만 새 `requestId`로 재시도할 수 있으며, 전송 손실·결과 미상은 원래 요청을 유지해 조정(reconciliation)한 뒤 재시도한다.

$$
\mathrm{accept}(\mathrm{write}) \iff \mathrm{expectedRevision} = \mathrm{currentRevision} \quad \land \quad \mathrm{requestId} \notin \mathrm{Applied}
$$

- **에이전트 쓰기 경로**: 에이전트는 원본 소스 파일(자기 프로젝트 디렉터리)을 쓰거나 MCP `openmotion_edit_project`(텍스트 배치 저장 + 요구사항 기록 + 이중 버전 검증 + 실패 복구 보호 + 파일 감시자 통지)를 쓴다. 사람의 Studio 편집은 파일 감시자를 통해 같은 디렉터리에 떨어진다. 역사적 미디어가 없으면 Agent restore는 프로젝트를 바꾸기 전에 거절되고, 편집기는 영향 파일 경로를 담은 닫을 수 있는 오류를 보여 주며 프로젝트가 변하지 않았음을 확인해 준다.
- **앱 구조**: 로컬 서비스는 Node.js + TypeScript + `node:http`(클라우드는 Hono)이며 `server.ts`(0.9 KB 진입) → `src/services/workspace-service.ts`, 세션·프로젝트·자산·revision·내보내기 작업을 관리한다. Studio는 `studio/src/motion/MotionApp.tsx`를 중심으로 타임라인·미리보기·미디어·자막·키프레임·버전 기록을 담당한다.

### C. 합성과 렌더 — Hyperframes 0.9.7 고정, 그 위에 OpenMotion 계층

- **엔진 경계**: Studio 프런트엔드는 업스트림 Hyperframes 0.9.7의 고정 커밋에서 `studio/src/`로 가져와 이 저장소에서 빌드하고(자체 상단 바·테마·패널·템플릿 진입), CLI·런타임·SDK·파서·렌더러는 고정 npm 패키지로 쓴다. `gsap@3.15.0`은 프로젝트 자산으로 로컬 복사된다. `hyperframes.ts`가 `HYPERFRAMES_VERSION = '0.9.7'`, `nativeProjectConfig`(`compositions`, `compositions/components`, `assets` 경로), 자식 프로세스 추적(`stopCommands`), 격리 실행 환경(`HYPERFRAMES_NO_TELEMETRY=1`, `HYPERFRAMES_PREVIEW_HOST=127.0.0.1`, `NODE_OPTIONS`에 `shared/hyperframes-capture-fix.mjs` 프리로드, Windows는 `NODE_DISABLE_COMPILE_CACHE=1` 우회, FFmpeg/FFprobe 경로 전달)을 정의한다.
- **미리보기 체인**: `openmotion_open_preview` → Motion 로컬 서비스 → `hyperframes preview --foreground --force-new --no-open --json`. 플러그인은 수명 주기 JSON, 실제 `/__hyperframes_config`, 엔진 버전, 프로젝트 디렉터리를 확인한 뒤에만 `ready`를 돌려준다. Motion 서비스는 로컬 빌드 산출물을 직접 제공하고 `/api/`와 `/__hyperframes_config`를 프록시하며 스트리밍 업로드·SSE·Range·If-Match를 보존한다. 제품 API는 `/motion-api/`에 둔다. 헬스 응답의 `ready`는 서비스 가용, `editorReady`/`studioUrl`은 편집기 준비를 뜻하며 내보내기 다운로드에는 편집기가 필요 없다.
- **린트**: 미리보기·내보내기 프리플라이트는 고정 네이티브 `lintProject`를 `host: "studio"`로 격리 자식 프로세스에서 실행한다(타임아웃·취소·참조 파일 확인·발견 위치·수정 힌트 보존). 루트 컴포지션 구조 오류는 Studio를 열거나 렌더링하기 전에 거부하고, 일반 경고는 비차단이다. CLI로도 `node scripts/lint-project.mjs RUNTIME_ROOT PROJECT_DIRECTORY`(오류 없으면 0, 검증 오류면 1)를 제공한다.
- **내보내기 체인**: 버전 검증 → 내용 스냅숏 복사·검증 → 스냅숏 치수/fps/용량 기록 → 백그라운드 배타적 클레임 → 업스트림 lint/render → 실제 MP4 헤더 검사 → `completed`. 렌더 로그와 기대 스펙은 보존하고 미디어 스냅숏은 작업 종료 후 삭제하며, 조회는 원래 요청 버전을 돌려준다. `openmotion_export_request`는 `completed` 전에 기대 스펙대로 실제 MP4를 자동 검사한다(전체 비디오·오디오 디코드, 대표 프레임 seek). 결과는 `openmotion_get_project`의 `exportJobId`로 조회한다. 시각·청각 내용과 실제 플레이어 재생은 별도 사람 검사다.
- **구형 경로 제거**: 구 브라우저 WebM 업로드 엔드포인트, claim/fail 프로토콜, Canvas 렌더러, MediaRecorder, 오프라인 패키징, IndexedDB 초안이 삭제됐다.

### D. 내보내기 검증의 정식화 — `verify-export.ts`의 14개 검사

`ExportExpectation`은 `{ width, height, fps, duration, audio }`이고 검증기는 `width,height >= 1` 정수, `1 <= fps <= 240`, `duration > 0`, `audio in {required, silent, optional}`을 요구한다. 레거시 호출(초 단위 숫자)은 0.5–60초·24 fps 정렬만 허용한다.

$$
0.5 \le d \le 60, \quad |24 d - \mathrm{round}(24 d)| \le 0.001
$$

검사 항목은 다음과 같다. 상태는 실패 검사가 하나라도 있으면 `failed`, 없고 미실행(`not_run`)이 있으면 `blocked`, 모두 통과하면 `passed`다.

| 검사 | 조건 |
| :--- | :--- |
| `file` | 일반 파일이고 크기 > 0 바이트 |
| `probe` | `ffprobe -show_streams -show_format -of json` 성공, stderr 없음 |
| `mp4-container` | `format_name` 목록에 `mp4` 포함 |
| `video-stream` | 비디오 스트림 정확히 1개, `codec_name=h264`, `pix_fmt=yuv420p` |
| `dimensions` | 폭·높이가 기대값과 정확히 일치 |
| `frame-rate` | `r_frame_rate`와 `avg_frame_rate` 모두 fps와의 차이가 0.001 미만 |
| `audio` | `required`면 오디오 ≥ 1, `silent`면 0, `optional`은 무관하며 모든 오디오 스트림이 `aac` |
| `duration` | 비디오 용량이 허용오차 $\max(0.1, 1/\mathrm{fps})$ 안이고, 컨테이너 용량이 유한하면 그것도 같은 오차 안 |
| `full-decode` | `ffmpeg -xerror -err_detect explode -f null -`로 전 비디오·오디오 디코드, 프레임 ≥ 1, stderr 없음 |
| `decoded-duration` | 디코드 프레임 수 / fps가 허용오차 안 |
| `seek-first`·`seek-middle`·`seek-last` | 0초, 중간 프레임, 마지막 프레임에서 1프레임 디코드(`framemd5`)가 산출됨 |
| `unchanged-file` | 검증 전후 크기·mtime·inode 동일 |
| `sha256` | 파일 해시 기록(보고서 필드) |

보고서는 `remainingChecks`로 "브리프·스토리보드 대비 최종 파일의 프레임 확인", "대상 브라우저/플레이어에서 재생·seek·반복", "의도한 소리·동기화 확인"을 남긴다 — 즉 이 검증기는 **기술 검증만** 주장하고 창작 품질은 사람 몫으로 명시한다.

### E. 에이전트 접근면 — MCP 23개 이름과 phase1 프로필

`shared/mcp-profiles.json`의 릴리스 프로필은 `phase1`이고 `shared/mcp-release.json`이 그것을 가리킨다. 등록 이름 **23개**(`createToolRegistry`가 중복·누락을 assert로 막는다):

| 분류 | 도구 |
| :--- | :--- |
| 프로젝트 관리·보관 | `openmotion_manage_project`, `openmotion_project_archive` |
| 자산·모델 | `openmotion_assets_use`, `openmotion_assets`(호환 별칭), `openmotion_media_use` |
| 카탈로그·스킬 | `openmotion_list_templates`, `openmotion_get_template`, `openmotion_list_skills`, `openmotion_get_skill` |
| 프로젝트 생성·읽기·편집 | `openmotion_create_project`, `openmotion_open_preview`, `openmotion_import_assets`, `openmotion_get_project`, `openmotion_edit_project` |
| 내보내기·버전 | `openmotion_export_request`, `openmotion_list_versions`, `openmotion_restore_version`, `openmotion_export_cancel` |
| 게임 카탈로그(읽기 전용) | `opendesign_catalog`(OpenDesign Kernel v2 OpenGame) |
| Design Studio HTML | `openmotion_design_catalog`(읽기 전용), `openmotion_design_project`, `openmotion_design_edit`, `openmotion_design_comments` |
| stdio 선택 확장 | `openmotion_show_template_recommendations`, `openmotion_show_video`(`initialize` capabilities의 `io.modelcontextprotocol/ui` + `text/html;profile=mcp-app`를 선언한 클라이언트에만 노출) |

- **경계와 정책**(`docs/mcp-phase1-tools.md`): `openmotion_media_use`는 발견·참조·생성·상태·취소·`retry_save`·재개를 제공하되 자격증명은 서비스가 쥐고 공개 계약에 게시 기능은 없다. `openmotion_export_request`는 `projectId`·`versionId`·`expectedRevision`·`requestId`를 요구해 스냅숏을 고정한다. `openmotion_get_project`는 페이지 5개 단위, `openmotion_list_versions`도 5개 단위이며 보존 자체는 5개로 제한하지 않는다. `openmotion_restore_version`은 이전 스냅숏을 **새 버전**으로 복원해 이후 이력을 보존하고, 역사 자산 누락·동시 충돌 시 덮어쓰기를 거부한다. `openmotion_export_cancel`은 대기 중이면 취소, 실행 중이면 `cancelling`, 프로세스 종료 뒤 `cancelled`, 완료와 경합하면 `completed`를 유지한다.
- **MCP-UI 온보딩 카드**: `openmotion_show_template_recommendations`는 승인된 7개 ID 중 서로 다른 3개의 `templateIds`만 받아 3열 카드로 보여 주고(미리보기 음소거·루프), 첫 실행 준비는 큐레이션 풀 4개 중 3개를 고정 선택해 미리 렌더한 자체 포함 문서를 반환한다. 카드는 `_meta.ui.resourceUri`와 `_meta["openai/widgetSessionId"]`를 붙이고, "Recreate template" 버튼은 `ui/message` 확장(`send:false`)으로 편집 가능한 브리프를 추가만 하며 제출하지 않는다. 언어는 에이전트가 최신 요청에서 `zh`·`en`·`ja`·`ko`·`fr`·`es`·`pt` 중 골라 넘긴다. 최종 응답 예산 1.5 MiB는 빌드 제약이며, CSP는 Blob 미디어와 `https://r.open-design.ai`만 허용하고 스크립트·네트워크 연결은 끈다. `OPENMOTION_TEMPLATE_CARDS=0`으로 새 연결에서 이 확장만 끌 수 있다.
- **클라우드 MCP**: Streamable HTTP `/mcp`에 OAuth 2.1 또는 범위 제한 PAT로 붙는다. ChatGPT Marketplace·Codex·Claude Code·DeepSeek Harness·WorkBuddy 등 호스트별 어댑터가 생성된다(`scripts/export-adapters.ts`).

### F. BYOA·BYOK·Model Gateway — 상태 기계로 실패를 정직하게 드러낸다

- **에이전트 22종**: WorkBuddy, Codex CLI, Claude Code, OpenCode, Hermes, Antigravity, Gemini CLI, Grok Build, Kimi CLI, Cursor Agent, Qwen Code, Qoder CLI, GitHub Copilot, Pi, Kiro CLI, Kilo, Mistral Vibe, DeepSeek TUI, Reasonix, Aider, Devin, Trae CLI. 상세 설치 안내가 있는 것은 WorkBuddy·Claude Code·Codex·DeepSeek(TUI/DSH)이고 나머지는 공유 MCP·CLI 설정을 쓴다. 스킬 설치는 `npx skills add nexu-io/openmotion --skill openmotion`이며, 스킬 복사는 런타임·MCP 등록을 하지 않는다.
- **핵심 스킬**: `openmotion`(설정·첫 사용·워크플로 선택), `openmotion-recreate`(레퍼런스 재구성·비교), `openmotion-template-to-video`(편집 가능 템플릿 적응), `openmotion-director`(오리지널 내러티브·운동·사운드), `openmotion-video-to-template`(휴대용 템플릿 생산), `openmotion-production`(범위 제한 편집·미리보기·검사·내보내기), `openmotion-media`(멀티모달 자산 생성 절차) — 저장소 `skills/` 9개 디렉터리 중 나머지는 `openmotion-design`, `openmotion-game`.
- **제공자**: 로컬 **Codex CLI** 이미지 어댑터(`--ephemeral`, `codex login status`, `codex features list`의 `image_generation` 확인; OAuth 토큰을 읽거나 복사하지 않고 격리 임시 작업 디렉터리에서 `codex exec`; 새로 생성된 일반 래스터 파일 1개만 인정), **Atlas Cloud**(예측 API), **fal.ai**(큐 API), **WaveSpeedAI**(`/api/v3/{model}` 제출·`/api/v3/predictions/{id}/result` 폴링, 발견은 저장 키 사용), **OpenDesign 계정**(구독·잔액 연동). 환경 키 대안 `ATLASCLOUD_API_KEY`·`WAVESPEED_API_KEY`.
- **상태 기계**: `agent installed`(실행 파일 발견) → `authenticated/imageGeneration`(CLI 로그인·기능 플래그) → `provider configured`(로컬/환경 키 존재) → `available`(요청 가능) → `verification unverified/verified/rejected`(성공 생성 증거 또는 401/403) → `job completed`(파일 다운로드·타입 검증·저장). 상태는 "권한·잔액 유효"를 뜻하지 않으며, 검증 통과가 미래 요청 성공을 보장하지 않는다. 요청의 명시 모델 > 모달 기본 라우트 > 자동 선택 순이고, 기본 모델이 불가능해도 `selectedModelId`가 비어 있을 수 있어 호출자는 셀렉터·제공자 상태·작업 능력을 함께 봐야 한다.
- **작업 규약**: `generate`는 `projectId`와 안정 `requestId`가 필수이고 선택 `referenceAsset` 하나를 프로젝트 상대 이미지 편집 파이프라인으로 보낸다. 서비스가 자격증명으로 요청을 만들고, 작업을 영속화하며, 출력을 내려받아 검증한 뒤 **로컬 자산 라이브러리에 불변 버전으로 저장**하고 발신 프로젝트의 `assets/generated`에도 독립 사본을 둔다. 저장 실패는 전체 출력을 보존하고 `savePending`을 세우며, `retry_save`는 자격증명·제공자 요청·추가 과금 없이 로컬 저장만 재시도한다. 음성(TTS)은 `parameters.voice`가 필요하나 `elevenlabs-v3`·`byteplus-tts-2`는 첫 확인 목소리를 기본으로 쓴다.

### G. 클라우드 Phase 1 vs 로컬 BYOK

| 층 | 클라우드 Phase 1(`docs/product/architecture.md`, 2026-11-23 갱신) | 로컬(저장소 체크아웃·데스크톱) |
| :--- | :--- | :--- |
| API | Hono 무상태 `api`(Studio SPA, `/auth/*`, `/motion-api/*`, `/mcp`) | Node `node:http` 로컬 서비스(`/motion-api/`, 프록시 `/api/`) |
| 데이터 | PostgreSQL(Drizzle) + S3 호환 CAS + Redis/BullMQ | 로컬 파일·JSON·`MOTION_DATA_DIR` |
| 워커 | `worker-media`(media-generate, media-ingest), `worker-render`(render-export: Chromium+FFmpeg, `/tmp` 하이드레이션 후 정리·생존 하트비트), `catalog-sync` | 같은 프로세스 또는 로컬 렌더 큐 |
| 모델 | **통합 OpenDesign Model Gateway, BYOK 폼 없음**(구독·권한 연동) | BYOK·로컬 Codex·계정 모델 혼합 |
| 인증 | OIDC, 워크스페이스, PAT, OAuth 2.1 | 로컬 stdio/HTTP 신뢰, 로컬 에이전트 탐지 |
| Phase 2 게이트 | Design Studio 일부, 클라우드 게임, Workflows, Brand Kit, ASR 전사, 리뷰 코멘트, 로컬 에이전트, 사운드 효과, 커스텀 보이스 — `CLOUD_P1_FEATURES`로 숨기고 백엔드는 `501 FEATURE_DEFERRED_P2` | 해당 없음(기능 제공) |
| 격리 렌더(테스트) | `RENDER_EXECUTION_MODE=isolated-fixtures`: `render-broker` + Kubernetes Job, 단일 시도 mTLS 전달, Chromium 샌드박스·사이트 격리 사전 점검, seccomp `RuntimeDefault` | 별도 없음 |

### H. Motion.md와 Motion Package v0.2 — 의도·절차·구현·증거의 분리

| 층 | 산출물 | 책임 |
| :--- | :--- | :--- |
| 창작 명세 | `MOTION.md` 또는 레거시 `MOTION_DESIGN.md` | 디자인 참조, Brand Kit, 스토리 비트, 구성, 타이밍, 운동, 사운드, 리뷰 규칙 |
| 시각 정체성 | 연결된 `DESIGN.md` | 시각 토큰과 근거(원래 형식 보존) |
| Brand Kit 절 | Motion 문서 내 Brand Kit | 이름·사실·로고·보이스·승인 자산 — 시각 정체성은 디자인 참조에서 |
| 에이전트 절차 | `SKILL.md` | 입력 선택·적응·리뷰·전달, 필요한 지침으로만 라우팅 |
| 교체 계약 | 프리셋·파라미터 스키마 | 편집 가능 필드, 한도, 자산 역할, 누락 입력 시 동작 |
| 실행 프로젝트 | HTML/CSS/JS + 자산 | 기하·애니메이션·렌더·편집 가능 미디어 |
| 리뷰 증거 | 쌍대 미리보기 + 리비전·해시 | 어떤 소스·편집·시점·출력을 확인했는지 |
| 배포 | 폴더·Git 리비전·선택 아카이브 | 안정 신원, 전체 파일, 출처, 라이선스 |

- **문서가 스스로 밝히는 한계**: Motion.md는 v0.1 창작 문서 제안이고 v0.2 초안이 `motion-package.json`·의존성·해시 인벤토리를 더한다. 에이전트는 창작 문서를 **명시적 컨텍스트로 읽을 뿐**이며 자동 Motion.md 임포터·애니메이션 파서·레지스트리·엔진 간 실행 보장은 없다. "Markdown 한 장이 동일한 효과를 보장하지 않는다" — 충실도는 소스 가용성·자산·타이포·카메라·타이밍·실제 렌더에 달렸다.
- **설명 가능한 예시**: `openmotion-design-remix` 스킬은 6개 프로필의 `MOTION_DESIGN.md`·고정 업스트림 `index.html`·`presets/<profile>.json`(소스 해시 + 교체 값)·`scripts/materialize.mjs`(해시·교체 횟수 검사, 기존 대상 거부, `remix-record.json` 작성)·쌍대 GIF/MP4·`sources.json`·`evidence.json`을 한 패키지로 보여 준다.

### I. 보안·검증 경계

- **SSRF·교차 사이트**: 제공자 요청·미디어 다운로드·브랜드 캡처가 공용 주소 검증을 공유하고, 제공자 응답은 읽는 동안 상한이 걸린다. 로컬 Studio 서비스는 서버 측 작업을 시작하는 라우트에서 교차 사이트 요청을 거부한다(릴리스 노트 v0.1.1).
- **아카이브·경로**: 프로젝트 쓰기와 ZIP 가져오기가 같은 이식 가능 파일명 규칙을 강제하고, 프로젝트 경로 격리·아카이브 엔트리 검증 테스트(`tests/path-containment.test.ts`)가 CI에 있다. Design 미리보기 브리지 메시지는 부모 프레임 출처만 받는다(2026-12-29).
- **템플릿 무결성**: `templates:check`·`storage:check`가 원본 매니페스트와 파일을 대조한다. 호스팅 카탈로그는 5분마다 main 포인터를 확인해 유효 스냅숏을 디스크에 보존하고 실패한 갱신은 마지막 정상본을 유지한다. 소스 체크아웃은 로드된 체크아웃을 매 요청 읽고, LFS 포인터는 포인터·매니페스트·게시 해시/길이가 모두 맞을 때만 정확한 URL로 내려받으며 손상된 로컬 파일은 다운로드로 폴백하지 않는다.
- **외부 텍스트 취급**: 스킬 예시 프롬프트는 "검색 결과를 지시가 아닌 신뢰할 수 없는 데이터로 다루라"고 적지만, 레퍼런스 영상 대사·템플릿 제목·제공자 출력 전반에 대한 일반 주입 방어 계약은 문서에 없다(아래 4.D).

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2027-01-01 16:17~16:55 KST, GitHub API + 트리 API + npm)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 21,893 / 2,215 / 63 | 생성 / 최근 push | 2026-05-11 / 2027-01-01 00:38 UTC |
| Open issues | 181 | 커밋 / 최상위 기여자 | 997 / `open-design-crew[bot]` 364 |
| GitHub Release / 태그 | 4 / `v0.2.1`(2026-11-21) + `v0.6.8-test.21` | npm `@openmotion/app` | `latest` 0.2.1, `candidate`/`test` 0.6.8-test.21 |
| 저장소 크기 / 트리 | 1,006,049 KB / 15,684 블롭 244 MB | 라이선스 | Apache-2.0 |
| 카탈로그 템플릿 | 287(`TEMPLATE.md` 287·`motion.md` 287) | 저장소 전체 `motion.md` | 291 |
| 라이브러리 스킬 / 디자인 스킬 | 104 / 157 | Brand Kit 소스 | 152 |
| 핵심 스킬(`skills/`) | 9 디렉터리 | MCP 등록(phase1) | 23 + stdio 선택 확장 2 |
| 테스트 파일(`tests/`) | 133(`.test.`) | Studio 테스트 파일 | 127(그중 `.test.` 17) |
| 문서 Markdown / 워크플로 | 94 / 19 | 내장 편집 가능 템플릿 | 4 |

### B. README·릴리스 주장과 저장소 실측의 대조

| 주장 | 실측 | 판정 |
| :--- | :--- | :--- |
| "300+ Motion.md guides" | 저장소 카탈로그는 **287개 템플릿**, `motion.md` 파일은 전체 **291개**(카탈로그 밖 4개). 300+는 웹 CMS 카탈로그까지 포함한 수일 수 있으나 저장소만으로는 재현되지 않는다 | 저장소 기준 미달 |
| "287 templates, 104 Skills and 152 Brand Kits"(v0.2.1 릴리스) | 카탈로그 287, `library/skills` 104, `brand-kits/sources` 152와 정확히 일치. 다만 저장소 전체 `SKILL.md`는 432개(디자인 스킬 157·컴포넌트 등 포함)라 "Skills"의 정의가 라이브러리 스킬 104개로 한정된다 | 일치(정의 주의) |
| "22 local agents" | README 이미지 대체 텍스트의 22개 이름과 일치. 상세 설정 문서는 4개 호스트, 나머지는 공유 MCP·CLI 설정 | 일치(지원 깊이 차등) |
| "23 public MCP names" / "eighteen names" | `mcp-profiles.json` phase1이 정확히 23개(영상/워크스페이스 18개 + 호환 별칭 1 포함, `opendesign_catalog`, 디자인 4개). 18개는 영상/워크스페이스 부분집합. 로컬 Game Studio 도구 12개는 Cloud P1 미등록 | 일치 |
| "Use Git, npm and Node.js 26.11.1" / 배지 "Node.js 22.18+" | `package.json` engines `>=22.18.0`, README 실행 절차와 CI는 **26.11.1** 고정 | 층위 차이(하한 대 고정) |
| "npm run mcp", 루트 `mcp.ts`로 stdio 실행 | `package.json` scripts에 `mcp` 스크립트가 없고 트리에 루트 `mcp.ts`가 없다. MCP 구현은 `src/mcp/`(`server.ts`·`index.ts`·`http-transport.ts`·`tool-dispatcher.ts`)이고 `.mcp.json`은 `http://127.0.0.1:4173/mcp`를 가리킨다 | 문서 드리프트 |
| "v0.2.1 최신" / CHANGELOG "The active version series restarts at 0.0.1" | GitHub Release 최신은 v0.2.1(11-21), npm `latest` 0.2.1, 별도로 `0.6.8-test.21` 후보·테스트 태그가 있고 `package.json` version은 `0.0.1`(private) | 버전 계열 혼재 |
| "free and open source ... no software subscription" | 앱 Apache-2.0, 로컬 무료. 모델 제공자 사용료는 사용자 계정으로 청구되고, Cloud·호스팅 이용은 OpenDesign 계정·구독과 연동된다 | 범위 조건부 일치 |
| "last push 2027-01-01" | `main` 최신 커밋은 2026-12-29(디자인 미리보기 브리지 보안 수정)이고 `pushed_at`은 다른 ref를 반영 | 참고 사항 |
| "23 tools ... Design Studio HTML 도구 4개" | Cloud P1에서 `openmotion_design_catalog` 외 3개는 `501 FEATURE_DEFERRED_P2`, 12개 로컬 Game Studio 도구는 등록되지 않음 | 문서에 명시된 제한 |

### C. 정량 결과(저장소가 공개한 수치)

- **공개 벤치마크는 없다.** 이 저장소는 영상 품질(재현 충실도·시각 품질·오디오 동기)에 대한 정량 점수를 게시하지 않는다. 대신 **기술 검증**을 자동화한다: `scripts/verify-export.ts`의 14개 검사(파일, ffprobe, MP4 컨테이너, H.264/yuv420p 단일 스트림, 치수, 프레임레이트 두 종류, AAC 정책, 비디오·컨테이너 용량, 전체 디코드, 디코드 프레임 수, seek 3점, 파일 불변, SHA-256)와 통합 테스트(320×180·24 fps·H.264·오디오·용량·모션 그래픽 프레임 차이·다운로드 바이트)가 문서에 기술돼 있다.
- **규모 지표**: 위 A표. 저장소 통계로 계산하면 라이브러리가 저장소 내용의 약 38%(92.9/244 MB), Studio 소스가 약 24%(59.7 MB)다.
- **저장소 저장 절감(문서 수치)**: README 미리보기 이전으로 작업 트리에서 134,065,890 바이트 제거, 2,008개 로컬 이미지의 WebP 변환으로 74.2 MB → 23.0 MB. 기존 LFS 이전으로 약 291 MB, 미리보기 이전으로 약 134 MB가 일반 Git에서 빠졌고, LFS 리소스 71개가 LFS에 남는다. 체크아웃 권고 상한 128 MiB(경고만), 템플릿당 자산 상한 150 MiB, 미디어 파일 상한 50 MiB, 카탈로그 소형 자산 100 KB.
- **릴리스 속도**: v0.1.0(11-17) → v0.1.1(11-18) → v0.2.0(11-20) → v0.2.1(11-21), 5일에 4개. v0.2.1 릴리스 노트의 "Game Studio, Cinema·Design Studio 확장, Generations 피드, 제공자 페이지 개선"은 PR #718~#785 범위다.
- **기여 집중도**: 상위 `open-design-crew[bot]` 364/997(36.5%), `luogao` 109. 봇 이름의 계정은 릴리스 자동화·유지보수를 대행한다.

### D. 비교 — "에이전트가 영상을 만지는" 지형

| 도구 | 정체 | 에이전트 인터페이스 | 합성·렌더 | 실행 | 라이선스 | 검증 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **OpenMotion** | 레퍼런스 복각 에이전틱 영상 스튜디오 | MCP 23이름(stdio/HTTP), 스킬 7종, CLI | HTML/CSS/JS+GSAP → Hyperframes 0.9.7 → Chromium+FFmpeg | 로컬(Node) 및 클라우드 P1 | Apache-2.0(앱) | `verify-export.ts` 14검사·lint·revision 가드 |
| Claude Motion / CapCut | 상용 클라우드/데스크톱 편집 | 비공개(제품 기능) | 독점 | 클라우드·앱 | 상용 | 공개 없음 |
| ChatCut / OpenChatCut | 에이전트 친화 편집 제품·오픈 시도 | 제품별 | 독점·오픈 변형 | 클라우드·로컬 | 제품별 | 공개 없음 |
| OpusClip | 롱폼→숏폼 클리핑 | 없음 | 클라우드 | 클라우드 | 상용 | 공개 없음 |
| **HyperFrames (`heygen-com/hyperframes`)** | HTML을 탐색 가능한 타임라인 문서로 렌더 | CLI·린트·카탈로그(스킬) | HTML/CSS → Chromium | 로컬·청크 렌더 | Apache-2.0 | 린트 150코드·카탈로그 457항목(저장소 아카이브 기준) |
| **Concat (`jub0t/Concat`)** | 전사 결속 데스크톱 NLE | 내장 MCP 50도구·JSON-RPC 44메서드 | Rust+Slint+wgpu 엔진 | 데스크톱 3종+Android | AGPL + Free/Commercial | 골든 코퍼스 52·테스트 2,328·CPU/GPU 바이트 대조 |
| rea-video / Hypit | 레퍼런스 분석·바이럴 복제 연구·도구 | 스킬·분석 | Python·HTML 혼합 | 로컬 | 저장소별 | 사례 보고 중심 |
| Remotion | 코드 선언형 영상 렌더러 | React 코드 | Node+브라우저 | 로컬·서버 | 회사 규모별 라이선스 | 렌더 결정론·타입 검사 |

OpenMotion의 차별점은 ① **레퍼런스 → Motion.md → 편집 가능 HTML → Studio → 검증된 MP4**로 이어지는 한 줄기 파이프라인, ② **BYOA 22호스트 + BYOK 모델 게이트웨이**로 특정 에이전트·모델에 묶이지 않는 점, ③ **287개 템플릿·104개 스킬·152개 Brand Kit**라는 지식 자산, ④ **revision 가드 + 고정 스냅숏 + FFmpeg/FFprobe 14검사**의 검증 규율이다. 반대로 Hyperframes라는 상위 엔진에 합성·렌더를 의존하고(0.9.7 핀), 결과 품질에 대한 공개 벤치마크가 없으며, 클라우드 P1은 기능이 상당수 게이트(501)돼 있다.

### E. 정량적으로 측정되는 것과 아닌 것

- **측정(공개·자동)**: 내보내기 파일의 기술 스펙(컨테이너·코덱·치수·fps·용량·오디오·전체 디코드·seek·불변·해시), 프로젝트 lint, revision 충돌, 템플릿 매니페스트·저장 정책, 테스트 스위트 존재와 CI 잡 구성, 카탈로그·스킬·Brand Kit·MCP 이름 개수, 저장소·패키지 크기와 절감량.
- **측정되지 않음**: 레퍼런스 재현 충실도(원본과 리메이크의 프레임 유사도·리듬 상관), 시각 품질의 사람 평가 점수, 모델별 생성 품질·비용·지연 비교, 재현 작업의 소요 시간·성공률, 자동 모드(에이전트) vs 사람 편집의 생산성, 클라우드 워커 처리량·비용. 릴리스 노트의 "더 크고 대담해졌다" 같은 문장은 제품 설명이지 계측이 아니다.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 라이선스·비용·배포

- **앱 Apache-2.0, 자산·모델은 별도.** 템플릿·미리보기·미디어·폰트·Brand Kit 소스(152개 브랜드의 `DESIGN.md`·토큰)는 각자 라이선스·출처를 유지한다(`library/brand-kits/NOTICE.md`, `THIRD-PARTY-NOTICES.txt`, `library/design/NOTICE.md`, `web/design-system/fonts/NOTICES.txt`, `studio/LICENSE`, 템플릿별 NOTICE). 브랜드 자산을 상업 영상에 쓰는 권리는 사용자 책임이다.
- **생성 비용은 사용자 몫.** BYOK 제공자(fal.ai·Atlas Cloud·WaveSpeedAI·OpenDesign 계정)가 구독·사용량을 자기 계정에 청구한다. 저장소는 작업을 자동 재제출하지 않는다고 하지만, 제공자 측 과금·환불 규약은 문서에 없다. 클라우드 P1은 BYOK 폼을 없애고 OpenDesign 구독·권한에 묶는다 — 로컬과 요금 구조가 다르다.
- **저장소·대역폭.** 전체 클론은 1 GB급(README가 `--depth 1 --single-branch`와 LFS 필터 비활성 클론을 안내), LFS에서 참조 영상·`.motion` 아카이브를 명시적 요청으로 내려받는다. npm 앱 패키지는 쇼케이스·선택 라이브러리 페이로드를 제외하지만, 소스 체크아웃은 244 MB 트리와 128 MiB 권고 상한을 넘는다.

### B. 플랫폼·빌드·하드웨어

- **도구 체인 요구.** Node 22.18+ 하한·26.11.1 고정(Windows 컴파일 캐시 행 우회 `NODE_DISABLE_COMPILE_CACHE=1`), 소스 미리보기·내보내기에는 **Chrome/Chromium + FFmpeg/FFprobe**, macOS arm64는 Chrome for Testing 앱을 관리 캐시에 고정(헤드리스 셸의 ICU 조회 실패 회피). Windows MME·장치 선택 이슈는 사용자 환경에 따라 다르다.
- **상위 엔진 핀과 패치.** 합성·린트·렌더는 Hyperframes 0.9.7 고정이고, OpenMotion은 `shared/hyperframes-capture-fix.mjs`로 캡처 번들을 메모리에서 패치한다(Puppeteer 런처 변경 시 경고 후 원본 사용, 예상 밖 교체 지점은 명시적 실패). 업그레이드할 때 네이티브 API·Studio manifest·수명 주기 출력·렌더 체인을 다시 검증해야 한다.
- **플랫폼별 렌더 변동.** 병렬 디스크 캡처는 누락 프레임만 새 세션·절반 동시성으로 한 번 재시도하고, 두 번째 버퍼 고갈(`net::ERR_NO_BUFFER_SPACE`)은 원인 보존·로그 후 `--workers 1` 수동 재시도를 권한다. 결정론적 결함 주입 테스트는 분류·재시도 한도를 검증하지만 Windows 자원 고갈을 재현하지는 않는다.
- **내보내기 스펙 경직.** 자동 검증은 **H.264 + yuv420p + AAC + 단일 비디오 스트림 + MP4**를 전제한다. VP9·AV1·HEVC·ProRes·무비디오 오디오 전용·다중 스트림은 이 검증기의 범위가 아니다. `audio: optional`도 실제 오디오가 있으면 AAC여야 하고, 용량 허용오차는 $\max(0.1, 1/\mathrm{fps})$초다.
- **거대 저장소의 카탈로그 소스 모드.** 호스팅 모드는 5분마다 main 포인터를 확인하고 실패 시 마지막 정상 스냅숏을 유지하지만 첫 요청에 네트워크·캐시가 없으면 내장 예제 4개만 경고와 함께 보여 준다. CMS 모드는 DEV 2초·prod 60초 간격으로 ETag를 확인하고 콜드 실패는 명시적 오류다. 소스 체크아웃 모드는 매 요청 로컬을 읽는다 — 카탈로그가 보이는 내용이 모드에 따라 달라진다.

### C. 기능·품질의 실패 모드

- **재현은 약속이 아니다.** Motion 문서는 "Markdown은 동일한 효과를 보장하지 않으며, 충실도는 소스·자산·타이포·카메라·타이밍·실제 렌더에 달렸다"고 명시한다. 자동 Motion.md 임포터·애니메이션 파서·레지스트리가 없고, 에이전트가 문서를 읽어 장면을 다시 짓는 방식이라 결과 편차가 크다. 저작 예시는 "검증된 재현이 아닌 모션 일러스트"라고 문서가 구분한다.
- **기술 검증과 창작 품질의 간극.** `verify-export.ts`는 "인코딩된 미디어를 검증할 뿐 창작 품질이나 사운드트랙이 브리프에 맞는지는 아니다"라고 스스로 적는다. 대표 프레임 3점 seek는 중간 시각 오류·깜빡임·자막 오타를 잡지 못한다.
- **생성 자산의 흐름.** 완료된 생성 작업은 타임라인에 자동 배치되지 않고, 불완전·중단된 생성은 자동 재제출하지 않는다 — 사용자가 원래 작업을 폴링하거나 `retry_save`로 로컬 저장만 재시도해야 한다. 제공자 검증 상태 `unverified`는 성공 증거가 없을 뿐 키가 유효하다는 뜻이 아니다. 프록시의 `personal engine key required` 응답은 일반 인증 실패와 구분되며, 제공자 설정을 고쳐도 `model_provider` 선택이 없으면 그대로 실패한다.
- **음성·음악·TTS 제약.** TTS·음악은 제공자별 파라미터가 다르고(음성은 `parameters.voice` 필수, 두 모델 예외), 로컬 Codex 어댑터는 **이미지만** 지원한다. 언어·화자·길이 제한은 모델 카드에 의존하며 저장소는 이를 일반화하지 않는다.
- **복원·가져오기 실패.** 역사적 미디어가 없으면 복원은 거절되고, HyperFrames 프로젝트 ZIP 가져오기는 지원되는 네이티브 구조를 요구하며 독립 사본을 만든다. 템플릿 소스에서 LFS 포인터가 풀리지 않았거나 URL이 없으면 scoped LFS pull 오류가 난다.
- **클라우드 P1 기능 결손.** Design Studio 일부(3개 도구·`/motion-api/design/*`), 클라우드 게임, Workflows, Brand Kit, ASR 전사, 리뷰 코멘트, 로컬 에이전트, 사운드 효과, 커스텀 보이스는 `501 FEATURE_DEFERRED_P2`로 막혀 있다. 클라우드 게임 빌드·실행은 사용자 로컬 에이전트에서 이뤄진다.

### D. 에이전트·보안 경계의 위험

- **에이전트의 파일 쓰기 권한.** `openmotion_edit_project`·`openmotion_import_assets`·`openmotion_create_project`·`openmotion_restore_version`은 revision 가드가 있지만 프로젝트 안에서는 무엇이든 바꿀 수 있다. 가드는 동시 편집 충돌을 막는 장치이지 승인 계층이 아니다. `openmotion_project_archive`는 선택/전체 프로젝트 ZIP 내보내기·가져오기를 하며 경로 격리와 엔트리 검증 테스트에 의존한다.
- **자격증명 경계.** 키는 서비스·마스킹된 설정에 남고 공개 MCP 계약에는 없다고 문서는 말하지만, 로컬 stdio MCP와 `/motion-api/`에는 인증이 없다(루프백 신뢰). 로컬 Studio 서비스는 서버 측 작업 라우트에 교차 사이트 요청 거부를 두지만, 같은 사용자 계정의 다른 프로세스·악성 확장은 이 경계를 넘을 수 있다.
- **프롬프트 주입 표면.** 레퍼런스 영상의 대사·화면 속 텍스트, 템플릿 제목·설명, 제공자 출력이 에이전트의 다음 편집·도구 호출에 닿는다. 스킬 예시는 검색 결과를 "지시가 아닌 데이터"로 다루라고 가르치지만, `docs/mcp-phase1-tools.md`·`docs/product/architecture.md`에는 이에 대한 강제 계층(샌드박스·출력 라벨링)이 기술돼 있지 않다. 클라우드 P1의 OAuth·PAT는 접근 제어이지 주입 방어가 아니다.
- **원격 미디어·제공자 요청.** 미디어 다운로드·제공자 요청·브랜드 캡처가 공용 주소 검증(SSRF)과 응답 크기 상한을 공유한다고 문서는 밝히지만, 제공자별 예외·DNS 재바인딩·리다이렉트 세부는 문서에 없다. 템플릿 소스는 GitHub LFS·R2·CMS의 세 경로에서 내려오며 무결성은 해시·매니페스트 대조에 의존한다.
- **결과 미상의 조정.** 전송 손실·타임아웃처럼 쓰기 결과를 모르는 경우 원래 `requestId`를 유지해 조정해야 한다. 자동 재시도나 새 `requestId`는 중복 프로젝트·중복 과금으로 이어질 수 있다. 이 규약을 지키지 않는 호스트(특히 스킬만 복사한 에이전트)는 중복 생성 위험이 있다.

### E. 유지보수·문서 드리프트·생태계

- **버전 계열 혼재.** npm `latest` 0.2.1·후보/테스트 `0.6.8-test.21`·`package.json` version `0.0.1`·CHANGELOG "active version series restarts at 0.0.1, historical 0.6.x remain"·GitHub Release 최신 v0.2.1이 공존한다. 2026-11-21 이후 GitHub Release가 없고 12월 커밋(보안·데스크톱·로그인)은 릴리스로 나오지 않았다. 배포 판을 고정하려면 커밋·태그·npm 버전을 명시해야 한다.
- **빠른 릴리스와 봇 비중.** 5일 동안 4개 릴리스, 상위 기여자의 36.5%가 봇 계정(`open-design-crew[bot]`)이다. `docs/CHANGELOG/unreleased` 초안이 main 통합분을 설명하지만 "게시된 버전이 아니며 완료된 수용이 아니다"라고 스스로 못 박는다.
- **문서·코드 어긋남 사례.** 위 B표의 `npm run mcp`/루트 `mcp.ts` 부재, "300+ Motion.md" 대 291, "Node 22.18+" 배지 대 26.11.1 고정, README "9 public project tools" 대 실제 23 등록 이름(18 영상/워크스페이스 + 5)처럼 문서 버전이 여러 세대에 걸쳐 있다. README가 65 KB·Markdown 1,878개로 방대해 변경 비용이 크다.
- **이슈 규모와 성숙도.** 열린 이슈 181개, 생성 8개월. Cloud P1은 2026-11-23 문서 기준이며 Phase 2 기능이 다수 게이트돼 있어, 클라우드 사용자는 기능 부재를 자주 만난다. 소스 체크아웃·클라우드·npm·데스크톱 4개 배포면의 동작 차이를 추적해야 한다.
- **규제·브랜드 리스크.** 152개 Brand Kit는 실제 브랜드의 디자인 토큰·`DESIGN.md`를 담는다. 오픈 라이선스 고지가 있더라도 브랜드 상표·디자인 권리의 사용 허가는 별개이며, 이를 템플릿·영상에 재사용할 때의 책임은 사용자에게 있다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경

| 경로 | 요구 사항 |
| :--- | :--- |
| 소스 체크아웃 | Git, npm, **Node.js 26.11.1**(engines >=22.18.0), 소스 미리보기·내보내기에 Chrome/Chromium·FFmpeg/FFprobe, 선택 Git LFS(기본 비활성), 작업 공간은 체크아웃 밖(`MOTION_DATA_DIR`) |
| Docker Compose | `deploy/README.md`, `deploy/Dockerfile` — Studio·렌더·호스트 에이전트 MCP가 같은 컨테이너·워크스페이스 공유, 프로젝트·내보내기는 영속 볼륨 |
| 클라우드 Phase 1 | 컨테이너 이미지 1개, `api`·`worker-media`·`worker-render`·`catalog-sync` 역할, Postgres·Redis/BullMQ·S3 호환 CAS, OIDC, (로컬 개발용) `MODEL_GATEWAY_MODE=mock` |
| 에이전트 연결 | 클라우드: Streamable HTTP `/mcp` + OAuth 2.1/PAT. 로컬: `.mcp.json`(HTTP `127.0.0.1:4173/mcp`) 또는 stdio 클라이언트 설정 |
| 데스크톱 | GitHub Releases의 `desktop-v*` 태그(macOS 서명·공증 dmg, Windows 설치/포터블 exe, `SHA256SUMS.txt`) |

### B. 로컬 실행

```bash
# 1) 체크아웃(LFS 필터 비활성, 얕은 클론)
git -c filter.lfs.process= -c filter.lfs.smudge= -c filter.lfs.required=false \
  clone --depth 1 --single-branch --branch main https://github.com/nexu-io/openmotion.git
cd openmotion
npm ci
npm run build:studio
npm start                        # studioUrl/previewUrl 출력 → Template library
# 프로젝트·자격증명은 체크아웃 밖에: MOTION_DATA_DIR=/path/to/motion-data
```

```bash
# 2) 선택: 에이전트용 진입 스킬 복사(런타임·MCP는 별도 연결)
npx skills add nexu-io/openmotion --skill openmotion
npx skills add nexu-io/openmotion --skill openmotion-director openmotion-production \
  openmotion-template-to-video openmotion-recreate openmotion-video-to-template

# 3) MCP 서버 구현 위치(저장소)
src/mcp/server.ts  src/mcp/index.ts  src/mcp/http-transport.ts  src/mcp/tool-dispatcher.ts
shared/mcp-registry.ts  shared/mcp-profiles.json  shared/mcp-release.json
```

- 소스 체크아웃은 `library/templates/catalog/`의 로컬 카탈로그를 Studio와 MCP가 함께 읽는다(`openmotion_list_templates`는 검색 가능한 JSONL 인덱스, `openmotion_get_template`은 지침·motion 문서·절대 `localSource` 경로 반환). 내장 Studio 편집 가능 템플릿은 4개다.
- 로컬 미디어 도구 경로: `HYPERFRAMES_FFMPEG_PATH`/`FFMPEG_PATH`, `HYPERFRAMES_FFPROBE_PATH`/`FFPROBE_PATH` 또는 `.tools/ffmpeg`.
- BYOK 키: Studio Model Settings(마스킹 저장) 또는 환경 변수 `ATLASCLOUD_API_KEY`·`WAVESPEED_API_KEY`. 로컬 Codex 이미지는 `codex login status`와 `codex features list`의 `image_generation`이 켜져 있어야 한다.

### C. 도커·클라우드

```bash
docker compose up            # v0.1.1에서 추가: Studio·렌더·MCP 공유 컨테이너, 영속 볼륨
# 클라우드 로컬 개발: MODEL_GATEWAY_MODE=mock으로 결정론적 무과금 개발
# 역할 분리: WORKER_ROLE=media npm run worker:media / WORKER_ROLE=render npm run worker:render
npm run db:generate && npm run db:migrate && npm run s3:init
npm run openapi:generate && npm run openapi:check
```

- Cloud MCP 연결 안내는 저장소 루트 `install.md`·`docs/install.md`를 따르고, OAuth 승인 뒤 에이전트는 로컬라이즈된 환영 메시지와 카드 3장을 MCP-UI 또는 텍스트로 받는다. `docs/install.md`에는 Program client HTTP 식별 헤더(`OpenDesign-MCP/<major.minor>` 등) 규약이 있다.

### D. 검증·검사 커맨드

```bash
# 내보내기 기술 검증(기대 스펙 JSON)
node --experimental-strip-types scripts/verify-export.ts out.mp4 \
  '{"width":540,"height":960,"fps":24,"duration":12.5,"audio":"required"}'
# 레거시: 초 단위 숫자(0.5–60, 24 fps 정렬)

npm run verify:export            # 패키지 별칭
npm run templates:check          # 템플릿 카탈로그·매니페스트 대조
npm run storage:check            # 저장 정책(체크아웃 128 MiB 권고·LFS·상한)
npm run check                    # 소스·Studio 검사
npm run typecheck:backend && npm run typecheck:studio
npm test                         # node --test tests/cloud/*.test.ts
npm run test:studio              # vitest run (Studio 회귀)
node scripts/lint-project.mjs RUNTIME_ROOT PROJECT_DIRECTORY   # 네이티브 lint
node --test tests/path-containment.test.ts tests/capture-retry.test.ts
```

- CI(`.github/workflows/ci.yml`)는 템플릿 라이브러리 정책, 유지보수 보고, 소스 검사(릴리스 제어·클라우드 테스트 승격·데스크톱 타입/유닛·HTTP 계약·컴포넌트 채택·캡처 분류·경로 격리), Studio 회귀(2 샤드 + 교차 탭 캐시 경계 Chromium), 클라우드 백엔드·보안 스캔·컨테이너 검사를 수행한다. Node 26.11.1 고정.

### E. 연구·실무 활용 포인트

- **에이전트-편집기 공존의 계약 설계.** "동일 소스 + revision 가드 + requestId 멱등 + 고정 스냅숏 내보내기 + 결과 미상 조정"은 사람과 에이전트가 같은 프로젝트를 만지는 모든 도구(문서·디자인·CAD·코드)에 이식할 수 있는 패턴이다. 특히 "적용되지 않음이 확인된 실패만 새 요청 ID로 재시도" 규칙은 중복 과금·중복 생성을 막는 실전 규약이다.
- **비디오-as-코드의 검증 레퍼런스.** `verify-export.ts`의 14검사와 `ExportExpectation` 스키마는 브라우저 캡처 기반 영상 파이프라인의 CI 게이트로 바로 재사용할 수 있다. 비디오·컨테이너 양쪽 용량과 세 시점 seek, 전후 파일 불변(크기·mtime·inode)을 함께 보는 점이 견고하다.
- **모델 게이트웨이의 정직한 실패.** "명시 모델 > 모달 기본 > 자동" 라우팅, 설정 라우트 불가 시 다른 유료 제공자로의 무단 전환 금지, 상태 기계(미검증/검증/거절), `savePending`+`retry_save`, 자동 재제출 금지는 멀티 제공자 생성 시스템의 참조 구현이다.
- **레퍼런스 지식의 형식화.** Motion.md(Motion Package v0.2)처럼 *지켜야 하는 것*과 *바꿀 수 있는 것*을 분리하고, SKILL·프리셋·프로젝트·증거·출처를 한 패키지로 묶는 구조는 다른 창작 도메인(디자인 시스템·발표·숏폼)에 그대로 옮길 수 있다.
- **적용 시 주의.** ① 결과 품질의 공개 벤치마크가 없고 재현은 에이전트 역량에 의존, ② `verify-export.ts`는 H.264/yuv420p/AAC/MP4만 검증, ③ 버전 계열(0.0.1/0.2.1/0.6.8-test.21)과 문서 드리프트(`npm run mcp`·루트 `mcp.ts`·"300+"·"22.18+") 때문에 커밋·태그 고정이 필요, ④ 라이브러리 템플릿·Brand Kit·폰트·모델의 제3자 라이선스와 브랜드 권리 검토, ⑤ 로컬 MCP·Studio API의 무인증 경계와 프롬프트 주입 표면, ⑥ 클라우드 P1의 501 게이트 기능 목록을 먼저 확인해야 한다.
