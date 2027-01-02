# 🖋️ PaperDraw (xzx34/PaperDraw): 논문 그림·표를 네 작가가 각각 그리고 저자가 고르는 에이전트 하네스 — 4인 병렬 Figure 1·PyMuPDF 인쇄 검사·숫자 교정·LaTeX 설치까지

- **Repository**: [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) · [INSTALL.md](https://github.com/xzx34/PaperDraw/blob/main/INSTALL.md) · [ORGANIZER.md](https://github.com/xzx34/PaperDraw/blob/main/ORGANIZER.md) · [STANDARDS.md](https://github.com/xzx34/PaperDraw/blob/main/STANDARDS.md) · [SKILL.md](https://github.com/xzx34/PaperDraw/blob/main/SKILL.md) · [kinds/first-figure/guide.md](https://github.com/xzx34/PaperDraw/blob/main/kinds/first-figure/guide.md) · [roles/proofreader.md](https://github.com/xzx34/PaperDraw/blob/main/roles/proofreader.md) · [scripts/figcheck.py](https://github.com/xzx34/PaperDraw/blob/main/scripts/figcheck.py) · [scripts/round.py](https://github.com/xzx34/PaperDraw/blob/main/scripts/round.py) · 예시 [Attention Figure 1](https://github.com/xzx34/PaperDraw/blob/main/docs/attention-figure-1.png) · [JevOut](https://xzx34.github.io/jevout/) · [State Tracking in Multimodal LLMs (ICLR 2027)](https://xzx34.github.io/state-tracking-mllm/) · 저자 [Zixiang Xu](https://xzx34.github.io/)
- **Stars**: ⭐ 1,367 (forks 74, watchers 2, open issues 3, created 2026-12-16 21:50 UTC, last push 2027-01-01 22:41 UTC, 기본 브랜치 `main`, 저장소 크기 3,304 KB, topics `academic-writing`·`ai-agents`·`claude-code`·`codex`·`data-visualization`·`figure-generation`·`latex`·`llm`·`paper-figures`·`paper-writing`·`research-paper`·`scientific-figures`·`scientific-visualization`), 누적 커밋 **9개**, 기여자 `xzx34` 8·`Ychris12138` 1, GitHub Release **1개**(`v1.1`, "PaperDraw v1.1", 2026-12-23, 자산 0), 태그 `v1.0`·`v1.1`, 브랜치 `main` 1개, GitHub 언어 **Python 86,693 B**(단일 언어), **Apache-2.0**, 2027-01-02 13:30~14:00 KST `gh api`·`--depth 1` 클론·이슈 API 실측
- **Category**: `Skills` / Paper Figure & Table Harness · Claude Code·Codex Skill · Academic Writing Tooling · Figure Proofreading · LaTeX Layout
- **Project**: **Zixiang Xu**가 만든, Claude Code·Codex 같은 에이전트가 조작하는 **논문 그림·표 하네스**다. LaTeX 논문의 Figure 1(핵심 그림), 설명 그림, 실험 그림, 실험 표, 부록까지 다룬다. 여러 모델의 '작가'가 같은 그림을 **독립적으로** 그리고 사람이 하나를 고르면, 고른 것이 다듬어지고(Refine), 교정되고(Proofread), 논문에 설치(Install)된다. 예시로 *Attention Is All You Need*의 Figure 1을 LaTeX 원문에서 다시 그렸고(4개의 첫 버전 중 선택, 교정 1회·작은 수정 1회), JevOut(Figures 1–6)과 ICLR 2027 논문 「Understanding State Tracking in Multimodal LLMs」(Table 1, Figures 2–5)의 그림을 이 하네스로 그렸다고 밝힌다.
- **License / Runtime**: **Apache-2.0**([`LICENSE`](https://github.com/xzx34/PaperDraw/blob/main/LICENSE)). 참조 그림 1점은 TrustGen 프로젝트 Figure 5(**CC BY 4.0**, arXiv:2502.14296), 번들 폰트 Lexend(3개)·Roboto Serif(4개)는 **SIL Open Font License 1.1**, 의존성 **PyMuPDF는 AGPL**이다(README가 명시). 실행: macOS·Linux·WSL, Python 3.10+, Chrome/Chromium, `tectonic` 또는 `latexmk`; `requirements.txt` 5개(pymupdf·fonttools·pillow·numpy·matplotlib).
- **Key Themes**: **여덟 단계 워크플로**, **네 작가 병렬 Figure 1**과 사람의 Pick, 호출마다 **린(lean) 컨텍스트**, 참조 그림(reference figure)으로 밀도·세련도 전달, 미적 취향의 평문 계약(`STANDARDS.md`·`kinds/`·`roles/planner.md`), 본문 전체를 한 세트로 계획(`display-plan.md`), 다듬기 3강조(색·층·디테일), **교정 2모델+스크립트**(`round.py proof`), PyMuPDF 기반 인쇄 결함 검사(`figcheck`), **숫자 교정기**(`strays`), LaTeX 설치·레이아웃 검수(`onpage.py`·`sheet.py`), 부록 일괄, 스튜디오 상태 `draft→picked→installed→accepted`

---

## 1. 직관적 원리 및 시스템 병목 (Intuitive Principle & Systems Problem)

논문의 첫인상은 Figure 1이 만든다. 그런데 그림은 (1) 텍스트가 많은 산문보다 모델이 훨씬 잘 못 그리고, (2) 한 장을 고치면 색·서체·밀도가 논문 전체에 번지며, (3) 인쇄 크기에서 글자가 뭉개지거나 겹치는 일은 글로 보면 드러나지 않고, (4) 데이터를 잘못 옮긴 숫자 하나가 교정 없이 남는다. PaperDraw가 겨냥하는 병목은 일곱 가지다.

1. **한 대화에서 다 그리면 컨텍스트가 무너진다.** 논문 그림은 여러 차례 수정을 거친다. 주 대화가 직접 그리면 긴 라운드 동안 저자의 요구를 정확히 이해하기 어려워진다. PaperDraw는 **주 대화(organizer)는 조직만** 하고 그리기는 다른 호출에 맡긴다. organizer는 그림을 직접 그리거나 고치지 않고, 원고·데이터·작가의 계획·교정 보고서를 읽지 않으며, 데이터를 검증하지도 않는다.
2. **한 번에 한 작가만 그리면 첫 버전이 좁다.** Figure 1은 **네 작가가 병렬로** 그리고 각자 내용·구성·색을 정한다. 작가는 서로 다른 모델 계열에서 나올 수 있어 첫 버전의 다양성이 커진다.
3. **취향은 숫자로 번역되지 않는다.** 밀도와 세련도는 말로 전하기 어렵고, **참조 그림**이 직접 기준을 전한다. 작가는 참조에서 기준과 기법을 배우되 자기 구성과 색을 설계한다. 실험 그림과 표는 참조 없이 결론과 데이터에서 자유롭게 설계한다.
4. **선택은 사람의 것이다.** organizer는 첫 버전을 모두 보여 주고 나란히 비교한 뒤 어느 것을 이어 갈지 저자가 정하게 한다. "어느 것이 제일 좋아 보인다"고 추천하지 않는다.
5. **그림은 서로 색·서체를 공유해야 한다.** Figure 1의 설계와 색이 먼저 정해지고, 그러고 나서 나머지 전시물(display)을 **한 세트로 계획**한다. 각 전시물은 결론 하나를 제시하고, 데이터가 적은 내용은 표로 바꾸며, 같은 차트 종류가 본문에 반복되지 않게 차트 종류와 폭을 함께 정한다.
6. **교정은 사실과 기술 오류만 본다.** 고른 그림도 논문·데이터와 어긋날 수 있다. **두 모델과 스크립트**가 교정하고 원 작가가 확정된 오류만 고친다. 스크립트는 PDF에서 인쇄 결함(글꼴 미임베드, Type 3, 7 pt 미만 글자, 겹친 글자, 0.4 pt 미만 선)과 원문·기록에 없는 숫자를 찾는다.
7. **설치가 LaTeX를 깨뜨린다.** 그림 본체·캡션·재빌드 명령을 논문에 넣고 컴파일 사본에서 `undefined reference`가 없고 다른 전시물이 그대로인지 확인해야 한다. 논문의 흐름을 고치고 Figure 1이 2쪽 위에 서는지도 본다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 작은 규칙과 스크립트의 집합

저장소는 파일 **52개**로 작고, 모델 인터페이스만 로컬 환경에 맞게 한 번 써 넣는 구조다.

| 영역 | 파일 | 줄 | 내용 |
| :--- | ---: | ---: | :--- |
| `scripts/` | 10개 | **1,511** | `artist.py` 373·`figkit.py` 262·`ask.py` 161·`round.py` 159·`printpage.py` 147·`figcheck.py` 115·`models.py` 112·`onpage.py` 89·`sheet.py` 57·`illustrate.py` 36 |
| `interface/` | 3개 | 110 | `claude_code.py` 36·`codex.py` 66·`installed.example.py` 8 |
| `roles/` | 3개 | 147 | `artist.md` 83·`planner.md` 52·`proofreader.md` 12 — 역할별 프롬프트 |
| `kinds/` | 5개 가이드+색 | 153 | `first-figure` 52·`experiment` 40·`table` 32·`explanatory` 8·`appendix` 21, `first-figure/colours.md` 19, 참조 그림 1점(`pool/trustgen-f1.png`) |
| `references/` | 2개 | 73 | `plots.md` 37·`tables.md` 36 — 차트·표 참고 |
| 루트 문서 | 8개 | 694 | `ORGANIZER.md` 262·`README.md` 194·`INSTALL.md` 82·`STANDARDS.md` 37·`README.zh-CN.md`·`SKILL.md` 19·`AGENTS.md` 1(`CLAUDE.md`는 심볼릭 링크) |
| `fonts/` | 7개 | — | Lexend Regular/SemiBold/Bold, Roboto Serif Regular/Italic/Bold/SemiBold + OFL 2개 |
| `tests/` | 1개 | 49 | `test_proof_numbers.py` — 숫자 교정기 단위 시험 8개 메서드·17 단언 |
| `docs/` | 4개 | — | `attention-figure-1.png`(424 KB)·`jevout-figure-1.png`(576 KB)·로고 2개 |

- **버전·릴리스**: 태그 `v1.0`·`v1.1`, GitHub Release는 `v1.1`(2026-12-23 01:38 UTC, 자산 0개) 하나다. 커밋 9개 중 12-23 커밋(`a35dad3`)이 "Revise the guides, the workflow and the README, and correct the interfaces", 2027-01-01 22:41 UTC 마지막 커밋(`5dce17e`)이 "Show papers whose figures were drawn with PaperDraw"다.
- **언어·테스트**: GitHub 언어는 Python 하나(86,693 B)다. `.github/` CI 워크플로는 없고, 테스트는 숫자 교정기 하나만 덮는다.
- **열린 이슈 3개**: #6 "Add an interface for Pi"(2026-12-23), #7 "Proofreader drops the minus sign, so a flipped sign in a figure passes"(2027-01-01), #8 "fix(round): read the minus sign when proofreading numbers"(2027-01-01, PR).

### B. 역할 분리 — organizer는 조직만, helper는 잡일만

| 역할 | 하는 일 | 하지 않는 일 |
| :--- | :--- | :--- |
| **organizer**(주 대화, SKILL.md를 읽은 세션) | 작가 의뢰, 그림을 저자에게 보여 주기, 저자 말 전달, 고른 그림 설치. 그림이 보이거나 결정할 일이 있을 때만 저자 언어로 짧게 메시지 | 직접 그리기·고치기, 원고·데이터·작가 계획·교정 보고 읽기, 데이터 검증·재계산, 그림 내용 결정, 검사 스크립트 작성, 검사·출처·기술 진행을 저자에게 보고 |
| **artist**(작가 세션) | 그림 하나를 대화 하나로 책임. 웹 페이지(`picture.html`, SVG/canvas/HTML) 또는 matplotlib 스크립트(`picture.py`)로 인쇄 크기에 그려 인쇄 결과를 보며 반복 수정 | 테스트 파일 보기(프롬프트 구성이 차단), 다른 작가와 대화 |
| **helper**(`ask.py work`) | 준비·계획·설치를 한 편의 브리프로 수행. 디스크 전체를 읽고 어떤 명령이든 실행하되 쓰기는 지정 폴더에만 | 그림에 대한 미적 판단 |
| **planner** | Figure 1이 확정된 뒤 본문 모든 전시물을 한 세트로 계획(종류·결론 하나·데이터·span·높이 제안·위치) | 승인받기(계획은 저자 승인이 필요 없다) |
| **proofreader / script** | 고른 그림 하나를 논문·데이터·캡션과 대조해 **사실·기술 오류만** 보고. 스크립트는 `figcheck`로 인쇄 결함과 `strays`로 원문·기록 밖 숫자를 보고 | 취향·강조·색·추가·대안 디자인 평가, 해법 제안 |

organizer가 저자에게 하는 메시지는 짧고 그림에 관한 것이며 파일 이름·저장소 라벨·내부 단계 이름을 넣지 않는다. 작업이 도는 동안에는 명령이 한 줄을 찍거나 끝날 때까지 기다리고 다른 일로 시간을 메우지 않는다. 파일(브리프·메모·기록한 저자 말)은 영어로 쓴다. 컨텍스트가 압축되면 `ORGANIZER.md`와 논문의 `figures/README.md`를 다시 읽는다.

### C. 여덟 단계 워크플로

| 단계 | 무엇을 하는가 | 스크립트·명령 |
| :---: | :--- | :--- |
| **1 Draw Figure 1** | 네 작가가 본문을 읽고 내용·구성을 정해 인쇄 크기에 그리고, 인쇄 결과에 대고 반복 수정. 각자 다른 참조 그림과 아직 안 쓴 색 쌍을 배정받고 부록은 보지 못한다 | `round.py draw $S 4` |
| **2 Pick** | 저자가 네 그림을 나란히 보고 하나를 고른다. organizer는 추천하지 않는다 | `sheet.py grid ...`, `onpage.py ...` |
| **3 Plan** | Figure 1의 설계·색이 확정되면 본문 나머지 전시물의 결론·데이터·차트 종류·폭·높이·위치를 한 세트로 정한다 | `ask.py work ...plan.md --write $P/figures` |
| **4 Draw the rest** | 전시물마다 두 작가. 실험 그림·표는 계획이 제안한 두 형태 중 하나씩에서 출발하고 참조 그림 없이 자유 설계. 설명 그림은 Figure 1의 요구·참조를 따른다. 부록은 작가 하나 | `round.py draw $S 2`, `round.py draw $S 1` |
| **5 Refine** | 저자 말을 `author.md`에 정확한 영어로 날짜·그림과 함께 append. 특정 요청은 그 그림의 작가만(`say`), 전체 개선은 그 작가+세 강조의 세 작가, 색 거부는 네 작가가 새 색 배정, 무언가 아쉬우면 `propose`로 최대 6개 개선안, 이전 상태는 `--back`, 원본은 `--from original` | `artist.py say $S 3 --words FILE`, `round.py draw $S 3 --from $S/shown/1-4/3`, `round.py draw $S 4 --from 3 --colours` |
| **6 Proofread** | 고른 그림만 논문에 설치하기 전에 한 번 교정. 두 모델과 스크립트가 병렬로 보고, 원 작가가 확정 오류를 고치고, 바뀌면 `before-after.png`를 저자에게 보인다 | `round.py proof $S 3` |
| **7 Install** | 그림 소스·이미지·데이터·폰트를 `figures/tools/`에 재빌드 명령 하나와 함께 넣고, 캡션을 삽입하고 float에 span·위치를 주고(Figure 1은 2쪽 위), 컴파일 사본에서 미정의 참조 0·다른 전시물 불변을 확인하고 컴파일된 쪽 이미지를 저자에게 보인다. 본문 전체가 설치되면 레이아웃을 한 번 통째로 본다 | `ask.py work ...install.md --write $P/figures $P/manuscript` |
| **8 Appendix** | 본문이 수용된 뒤 부록을 한 배치로. 단순·정확한 것은 유지, 아닌 것은 `"appendix": true` 스튜디오로 만들어 작가 하나가 한 번에 그리고 곧바로 교정, 함께 설치. 결론을 떠받치지 않는 부수 결과는 뺀다 | `round.py draw $S 1`, `round.py proof $S 3` |

스튜디오의 상태는 **draft → picked → installed → accepted** 네 가지다. Pick이나 설치는 수용이 아니다. `accepted`는 저자의 말과 날짜가 있을 때만 기록한다. 수용된 전시물은 저자의 말 없이는 다시 열지 않는다.

### D. 작가 호출의 계약 — 인쇄 크기의 웹 페이지 한 장

작가 호출 하나는 대화 하나이고, 받는 자료는 자기 과제에 필요한 것만이다. Figure 1의 작가는 논문 본문 전체, Figure 1 가이드, 참조 그림, 저자의 그 그림에 대한 말만 받는다. 실험 그림의 작가는 계획, 두 형태 중 하나, 데이터 기록, 저자 말을 받는다.

- **그림의 실체.** `picture.html` 한 장에 `@page { size: Wpt Hpt; margin: 0 }`를 걸고 SVG·canvas·HTML로 그린다. 실험 그림(plot)은 대신 matplotlib 스크립트 `picture.py`가 그 폭의 `picture.pdf`를 쓰게 할 수 있다(번들 `figkit` 사용 가능).
- **보는 방법.** 작가는 자기 폴더 안에서 `python scripts/printpage.py picture.html`을 실행해 Chrome으로 인쇄하고, 인쇄 크기의 **세 배**로 렌더된 `picture.png`를 열어 본다. 작가의 셸은 `python`으로 시작하는 단일 명령만 허용한다(`cd`·파이프·리다이렉션·다른 프로그램 거부). `PRINTS=False` 계열에서는 폴더를 감시하는 외부 프린터가 약 10초 뒤 `picture.pdf`·`picture.png`를 갱신한다.
- **그림이 필요한 경우.** `illustrate.py NAME.png "보이는 것"`으로 삽화를 만든다(약 45초, 대기 중이면 더 길다, `--like EARLIER.png`로 캐릭터·스타일 유지).
- **불완전 판정.** `artist.incomplete()`는 `picture.pdf`·`picture.png`·`caption.tex` 중 빠진 것을 문장으로 돌려주거나, PDF가 두 쪽이면 "그림이 자기 종이를 넘었다"고 알려 작가를 다시 보낸다. 그림이 없거나 너무 넓거나 종이를 넘은 작가도 되돌린다.
- **상태와 이력.** 스튜디오 `$S`에는 `studio.json`, `author.md`, `given/`(저자 말이 가리키는 그림), `runs.tsv`(시간·토큰), `shown/`(버전별 렌더·비교 시트), 번호 폴더 하나당 작가 하나(`states/TURN`에 턴별 그림·캡션, `note-N.md`, `plan.md`, `family`)가 선다.
- **저자 말의 보존.** 저자 말은 뜻을 바꾸지 않고 아무것도 더하지 않으며 날짜와 그림 이름과 함께 정확한 영어로 옮긴다. 말을 숫자나 고정 규칙으로 바꾸지 않는다 — 그것은 작가의 설계를 제한한다. 논문 전체에 걸친 말(색·서체)은 `figures/author.md`로 모든 작가·planner에게 간다.

### E. 인쇄 결함의 결정론적 검사 — `figcheck`

`figcheck.py`는 PDF를 직접 읽어(Chrome이 인쇄한 페이지든 matplotlib가 쓴 그림이든) **보다는 판단하지 않고** 인쇄에서 드러나는 결함만 찾는다. 검사 규칙은 다음과 같다.

| 검사 | 규칙 | 등급 |
| :--- | :--- | :--- |
| 쪽 폭 | 그림 폭이 들어갈 슬롯 폭과 **0.75 pt 이내**로 같아야 한다(기본 `--width 468.0` = 6.5 in) | ERROR |
| 쪽 수 | 1쪽이어야 한다("내용이 두 번째 쪽으로 넘침") | ERROR |
| 글꼴 | 모든 얼굴이 임베드돼야 한다(`ext == n/a`이면 ERROR). Type 3 글리프 프로그램은 따로 센다 | ERROR / WARN |
| 글자 크기 | `--floor`(기본 `MIN_TYPE = 7.0 pt`) 미만 금지 | ERROR |
| 글자 겹침 | 서로 다른 줄의 텍스트 상자(상·하행 여유를 뺀 **잉크 상자**)가 0.5 pt² 넘게 겹치면 ERROR(한 텍스트가 다른 텍스트에 포함된 헤일로는 제외) | ERROR |
| 쪽 밖 텍스트 | 잉크 상자가 쪽 가장자리 밖(−0.2 pt 초과)이면 ERROR | ERROR |
| 작은 표식 위 글자 | 1.5–12 pt 사각 채움 위에 글자가 0.3 pt² 넘게 겹치면 WARN | WARN |
| 글자 관통 선 | 선분이 글자 핵 상자를 지나면 WARN(Liang–Barsky 교차 검사, 기울인 라벨은 오탐 가능) | WARN |
| 선 굵기 | 가장 얇은 선이 0.4 pt 미만이면 인쇄에서 흐려짐 WARN | WARN |

$$
|W_{\mathrm{pdf}} - W_{\mathrm{slot}}| \le 0.75, \qquad s_{\min} \ge 7.0, \qquad A(a \cap b) \le 0.5
$$

(폭·글자 크기 단위는 pt, 교차 면적 단위는 pt².) `figcheck`는 ERROR가 있으면 종료 코드 1을 낸다. 폭·쪽·글꼴·글자 크기·겹침이라는 기하·글꼴 사실은 모델이 아니라 PDF 객체에서 직접 계산한 것이다.

### F. 숫자 교정기 — `strays`의 십진 산술

교정 스크립트의 숫자 검사는 그림 PDF에서 뽑은 인쇄 숫자 집합이 논문 본문(설치된 float와 `\ref` 포인터는 지우고)과 스튜디오의 `records/` 파일(`.tex`·`.json`·`.jsonl`·`.csv`·`.md`·`.txt`) 어디에도 없으면 "원문에도 기록에도 없는 숫자"로 보고한다. 비교는 `Decimal`로 하고, 반올림과 퍼센트를 허용한다.

$$
\mathrm{tol}(v) = 0.5001 \times 10^{e(v)}
$$

인쇄값 $x$와 소스값 $v$는 $|x - v| \le \mathrm{tol}(v)$이거나 $|100x - v| \le \mathrm{tol}(v)$이면 일치로 본다. 여기서 $e(v)$는 인쇄된 값 $v$의 마지막 인쇄 자리(지수)다. 소수점이나 지수가 없는 20 미만 정수는 라벨 번호·패널 번호로 보고 건너뛴다. 예를 들어 인쇄 `0.00123`은 소스 `1.23e-3`·`42,1.23e-3,7`과 일치하고, `1.23` 대 `1.23e-3`은 `1.23`을 정직하게 잡아낸다. `tests/test_proof_numbers.py`가 이 규칙 8가지를 고정해 두었다(소스 지수의 값 포함, CSV 첫 열이 가수 일부를 먹는 경우, 런 ID와 지수 모양 충돌, 잃은 지수, 마지막 인쇄 자리 반올림, 정수 가수와 PDF 마이너스 부호 U+2212, 소수 퍼센트, 작은 라벨). 2026-12-19 커밋(`504cf1f`)이 "Check the exponent when proofreading numbers in figures and tables"로 이 지수 처리를 고쳤다.

### G. 교정·설치·레이아웃의 게이트

- **교정(`round.py proof`)** 은 고른 그림 하나에만 한 번 돈다. `proofreader.md` 프롬프트로 ① 논문 대조(그려진·표시된·순서·이름·번호가 논문·기록과 다른 것, 화살표·표식·강조 항목을 논문 절차대로 따라가기) ② 종이 위(읽기 어렵거나 겹치거나 잘린 글자, 한 사물에 두 이름, 잘못된 제목 아래 내용)만 묻는다. 세 보고는 병렬이다 — `models.NAMES[0]`, `models.NAMES[-1]`, 그리고 `script`. 보고를 모아 원 작가가 `correct`로 확정 오류만 고치고, 전후 PNG를 시트로 붙여 `PNG changed`/`PNG unchanged`를 출력한다.
- **설치**는 helper가 한다. 그림 소스·이미지·데이터·폰트를 `figures/tools/`로, 재빌드 명령 하나와 함께 옮기고 **재빌드 결과가 고른 그림과 같아야** 한다. 표는 고른 `picture.tex`로 들어가고 캡션 `caption.tex`를 삽입한다. float는 `display-plan.md`의 span·위치를 받고 Figure 1은 2쪽 위에 선다. 컴파일 사본에서 미정의 참조가 없고 다른 전시물이 변하지 않아야 하며, 더 이상 맞지 않는 논문 문장을 `figures/handover.md`에 나열한다. 컴파일된 쪽 이미지를 저자에게 보여 준다.
- **본문 전체 레이아웃**은 모든 전시물 설치 뒤 helper가 한 번에 본다: Figure 1이 2쪽 위, 나머지가 논의 문단 가까이, 강한 그림이 앞뒤 페이지에 분산, 전시물 없는 연속 쪽·과밀 쪽 회피. 안 맞으면 float를 움직이지 전시물·본문은 바꾸지 않는다. 긴 캡션은 줄인다.
- **상시 규칙.** 익명 심사 학회면 전시물에 저자를 드러내는 이름·링크·버전을 넣지 않는다. 커밋·푸시·영구 삭제는 매번 저자의 말이 필요하다. 캡션 밖 논문 본문 텍스트는 바꾸지 않는다. 저자는 첫 호출 전에 설치된 모델 서비스 목록(`scripts/models.py`가 나열)과 원고·데이터를 보내도 되는지 허락하고 날짜와 함께 `figures/README.md`에 기록한다. 그 허락은 커밋·푸시·삭제를 덮지 않는다.

### H. 모델 인터페이스와 장애 전환

`interface/installed.py`가 `FAMILIES` 사전을 제공하고, 나머지 저장소는 모두 `models.turn()`을 부른다. 인터페이스 모듈은 `PROGRAM`·`MODEL`·`PLACES`(동시 대화 수)·`PRINTS`(작가가 인쇄 명령을 직접 실행 가능한지)·`IMAGES`(이미지 생성 도구 유무)와 `turn(text, folder, system, session, images, read, write, commands, helper, effort, timeout, log)`를 제공한다. Claude Code(36줄)·Codex(66줄) 인터페이스가 내장이고, 다른 에이전트 프로그램이나 API 키만 있으면 같은 형식의 모듈을 쓴다. `MODEL`에는 **계정이 제공하는 가장 강한 모델**을 두라고 적는다 — "그림의 품질은 여기에 무엇보다 달려 있다."

- **자리(slot)와 재시도.** `models.slot(family, short)`가 임시 폴더의 파일 잠금(`fcntl.flock`)으로 계열별 `PLACES` 자리를 공유한다. 짧은 호출은 자리 두 개를 따로 쓴다. `turn()`은 실패한 호출을 10초·60초 뒤 다시 하고 타임아웃은 한 번 다시 한다. `BLOCKED` 정규식이 사용량 한도·로그인·키·크레딧 소진을 만나면 `Unavailable`을 올리고, 호출자(`round.draw`·`artist.work`)는 **다른 계열로 넘어간다**. 계열이 하나뿐이면 같은 계열의 새 대화다.
- **작가 배분.** `share(count)`가 네 작가를 계열 사이에 나눈다(예: 둘은 둘로). `main_references`와 `schemes`가 새 작가에게 서로 다른 주 참조 그림과 스튜디오가 아직 안 쓴 색 쌍을 배정한다.
- **설치 자가진단.** `models.py check`는 설치한 계열마다 짧은 턴 두 번으로 ① `AGENTS.md`가 있는 임시 저장소 안에서 시작 ② 파일 쓰기 ③ 그림(빨간 타원) 보기 ④ 대화 이어가기("juniper") ⑤ 인쇄(`page.pdf`) ⑥ 자기 스크립트 실행(`own.txt`의 42)을 검사해 모두 `yes`여야 통과다. 하나라도 `NO`면 진행하지 말라고 적는다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 실측 요약(2027-01-02 13:30~14:00 KST, GitHub API + 클론 + 이슈 API)

| 항목 | 값 | 항목 | 값 |
| :--- | ---: | :--- | ---: |
| Stars / Forks / Watchers | 1,367 / 74 / 2 | 생성 / 최근 push | 2026-12-16 21:50 UTC / 2027-01-01 22:41 UTC |
| Open issues | 3 (#6, #7, #8) | 커밋 / 기여자 | 9 / 2명(8·1) |
| GitHub Release / 태그 | 1(`v1.1`, 12-23, 자산 0) / `v1.0`·`v1.1` | 브랜치 | 1(`main`) |
| 저장소 크기 | 3,304 KB | 파일 / 언어 | 52 / Python 86,693 B |
| 스크립트 | 10개 1,511줄 | 인터페이스 | 3개 110줄 |
| 역할·가이드·참고 프롬프트 | roles 147줄·kinds 153줄·references 73줄 | 테스트 | 1파일 49줄(8 메서드·17 단언) |
| 번들 폰트 | Lexend 3·Roboto Serif 4(OFL 1.1) | 참조 그림 | TrustGen Figure 5(CC BY 4.0) |
| 라이선스 | Apache-2.0(PyMuPDF AGPL) | CI | 없음 |

### B. README·문서 주장과 코드·실측의 대조

| README·문서 문구 | 실측(코드·문서·이슈) | 판정 |
| :--- | :--- | :--- |
| "Four artists draw Figure 1 in parallel, and each decides content, composition and colours." | `round.py draw $S 4`: 새 작가를 1번부터 배정, `first-figure`는 `artist.main_references`로 주 참조를, `artist.schemes`로 스튜디오가 안 쓴 색 쌍을 배정, `ask.together`로 병렬 실행 | 일치 |
| "Two artists draw each display ... each starts from one of the two planned chart types" | 실험 그림·표의 새 작가는 계획의 `first`·`second` 형태를 번갈아 배정받는다(참조 없음). 설명 그림은 Figure 1 가이드의 뒤 절반과 참조를 합쳐 받는다 | 일치 |
| "Two models and a script check the picture against the paper and the data" | `proof()`가 `[(1, NAMES[0]), (2, NAMES[-1]), (3, "script")]`를 병렬 실행. 단 **계열이 하나만 설치되면 `NAMES[0] == NAMES[-1]`이라 "두 모델"이 같은 계열 두 대화가 된다**(models.other의 한 계열 동작) | 조건부 일치 |
| "The four first versions of the example took 4 to 20 minutes each, with about 200,000 output tokens and 8.7 million input tokens in total" | README 문구뿐. `runs.tsv`·로그는 저장소에 없다 | 벤더 추정(미검증) |
| "Example: Figure 1 of Attention Is All You Need, redrawn from its LaTeX source ... picked from four first versions and received one proofreading and one small revision." | `docs/attention-figure-1.png`(424 KB) 존재. 앞의 두 문장(네 첫 버전·교정 1회·작은 수정 1회)은 이미지·README로만 확인되고 실행 기록은 없다 | 이미지 확인, 이력 미검증 |
| "Papers ... JevOut Figures 1 to 6 · State Tracking in Multimodal LLMs (ICLR 2027) Table 1, Figures 2 to 5" | README와 외부 링크만 존재. 저장소에 재현 스크립트 없음 | 외부 주장 |
| "One model family is sufficient. Two are recommended for greater variety" | `share()`·`other()`가 한 계열을 처리하지만 교정의 "두 모델"은 한 계열로 접힌다 | 부분 일치 |
| "The dependency PyMuPDF is under the AGPL." | README가 자발적으로 명시. `requirements.txt`의 5개 중 PyMuPDF가 AGPL, 나머지(fonttools·pillow·numpy·matplotlib)는 BSD/PSF 계열 | 일치(AGPL 주의) |
| "macOS, Linux or WSL; Python 3.10 or later; Chrome or Chromium; tectonic or latexmk" | INSTALL·README 배지. CI가 없어 세 OS 조합은 자동 검증되지 않는다 | 문서 기준(자동 검증 없음) |
| "Python 3.10+" 배지 | `requires-python` 표기가 아니라 배지·README 문구다. 코드는 표준 라이브러리+의존성 | 문서 기준 |
| Release `v1.1`(2026-12-23) | 그 뒤 2027-01-01 커밋(`5dce17e`)이 README에 논문 2편을 추가했다. 릴리스 자산은 0개, 설치는 `git clone`만 안내 | 일치(설치 채널은 git) |
| "The scripts ... repeat a failed call, change to the other model family if one cannot answer, and send an artist back whose picture is missing, too wide or running over its sheet" | `models.turn`의 10/60초 재시도·`Unavailable`→`other()` 전환, `artist.incomplete()`의 누락·두 쪽 판정과 `round.draw`의 예외 시 `N failed` 출력이 구현 | 일치 |

### C. 정량 결과(저장소가 직접 말하는 수치)

| 무엇 | 수치 | 어디서 |
| :--- | :--- | :--- |
| 스크립트 규모 | 10개 1,511줄(최대 `artist.py` 373줄) | 클론 `wc -l` |
| 인쇄 폭 기준 | 468.0 pt(6.5 in), 슬롯과 ±0.75 pt | `figkit.TEXT_WIDTH`, `figcheck` |
| 글자 하한·선 하한 | 7.0 pt(기본 `MIN_TYPE`)·0.4 pt | `figkit.MIN_TYPE`, `figcheck` |
| 팔레트 상수 | 잉크 `#000000`·회색 `#5a5a5a`·리더 `#3c3c3c`·선 `#9a9a9a`·옅은 표식 `#d9d9d9`·파랑 `#2166ac`·주황 `#d97a1e`(L* 26 차이)·순위 앵커 4색 | `figkit.py` |
| 표식·선 상수 | 점 표식 4.5 pt(이름 있는 표식 5.4), 틴트 0.55·셰이드 0.35, 눈금 3.0, 축 오프셋 5.0, 선 굵기 0.5–1.4 | `figkit.py` |
| 예시 소비 | 첫 버전 4장 각 4–20분, 출력 약 200,000·입력 약 8,700,000 토큰 | README(추정) |
| 그림 수확 | Figure 1에 작가 4명, 전시물마다 2명(부록 1명), 전체 개선 때 +3명, 교정은 고른 그림 1회 | `round.py`·ORGANIZER |
| 숫자 교정 시험 | 8 테스트 메서드·17 단언 | `tests/test_proof_numbers.py` |
| 첫 공개 후 성장 | 생성 12-16 → 1-2 17일 사이 ⭐1,367·포크 74 | GitHub API |

정성 결과로 README는 *Attention* Figure 1을 "네 첫 버전 중 선택, 교정 1회, 작은 수정 1회"로, JevOut은 Figures 1–6을, ICLR 2027 논문은 Table 1·Figures 2–5를 이 하네스로 그렸다고 밝힌다. 그러나 **그림 품질을 재는 자동 지표·기준선 비교·사용자 연구는 저장소에 없다.** 품질에 관한 모든 진술은 저자·사용자의 눈 판단에 기댄다.

### D. 비교 — 논문 그림 도구 지형에서의 위치

| 도구·접근 | 그림을 만드는 주체 | 병렬 첫 버전 | 사람의 선택 | 사실·숫자 교정 | 인쇄 결함 검사 | LaTeX 설치 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| 일반 이미지 생성 모델 | 모델 1회 생성 | 아니오 | 아니오 | 아니오 | 아니오 | 아니오 |
| matplotlib·TikZ 직접 작성 | 사람 | 아니오 | 사람 | 사람 | 사람 | 사람 |
| diagram-design(51 도식 타입 디자인 스킬) | 에이전트 1 | 아니오 | 아니오 | 기하·대비 린트 중심 | 부분(Chromium 렌더 린트) | 아니오 |
| 논문 작성 스킬 스위트(Academic Research Skills 등) | 글·검토 중심 | — | — | 인용 검증 중심 | — | — |
| **PaperDraw** | 모델 작가 4명(Figure 1)·2명(나머지) | **예** | **예(저자 필수)** | **예(2모델+숫자 스크립트)** | **예(PyMuPDF)** | **예(재빌드·캡션·컴파일 검증)** |

차별점은 ① 여러 모델 계열의 작가를 **병렬로 붙여 첫 버전의 다양성**을 만들고 선택을 사람에게 남기는 점, ② 인쇄 크기에서 인쇄 결과를 보고 고치는 루프, ③ PyMuPDF로 PDF 객체를 직접 읽는 **결정론적 인쇄 검사**와 십진 산술 숫자 교정, ④ LaTeX float·캡션·재빌드 명령·페이지 레이아웃까지 닫는 설치 단계다. 반대로 평가·벤치마크·CI는 없고, 품질은 모델과 사람의 눈에 달려 있다.

### E. 정량적으로 측정되는 것과 아닌 것

- **측정(코드·문서)**: 파일·줄 규모, 인쇄 기준 상수와 임계값, 검사 규칙과 오류 등급, 숫자 교정의 8개 시험 사례, 예시 한 건의 토큰·시간(README), 첫 공개 후 스타·포크 증가.
- **측정되지 않음(저장소에 없음)**: 그림 품질 점수·인간 선호 비교·기준선 대비 우열, 여러 논문에서의 성공률, 교정이 잡아낸 오류율·오탐률, 설치가 깨진 빈도, 모델별(계열별) 품질·비용, 스튜디오별 실제 토큰·시간 분포(예시 하나뿐), Windows 네이티브·다른 LaTeX 배포판 검증.

---

## 4. 한계점 및 실패 모드 (Limitations, Trade-offs & Risks)

### A. 라이선스·비용·배포

- **PyMuPDF AGPL.** 코드·문서는 Apache-2.0이지만 의존성 PyMuPDF가 AGPL이라, 이 하네스를 재배포하거나 네트워크 서비스로 제공할 때 AGPL 의무가 전파될 수 있다. README가 직접 경고하지만 사용 안내에는 완화책이 없다.
- **참조 그림·폰트 라이선스.** 번들 참조 그림은 TrustGen Figure 5(CC BY 4.0, 출처 표기·재배포 허용)이고, 사용자가 `kinds/first-figure/pool/`에 다른 논문 그림을 추가할 때는 그 그림의 라이선스를 따로 확인해야 한다. 폰트 7개는 OFL 1.1이다.
- **토큰 비용이 앞단에 크다.** 예시 한 건의 첫 버전 4장에 입력 약 870만·출력 약 20만 토큰이 들었다고 README가 밝힌다. Figure 1에 네 작가가 4~20분씩 대화를 돌리고, 다듬기·교정·설치가 더해진다. 저장소 어디에도 토큰·비용 상한이나 예산 계기가 없다.
- **구독·API 키 모두 가능하지만 요금 통제는 사용자 몫.** INSTALL은 "유료 사용(subscription) 또는 API 키"를 허용하고, 사용량 한도·리셋 시각을 organizer가 읽어 기다리라고만 한다. 배포는 `git clone`뿐이고 PyPI 패키지·pip 설치 경로가 없다.

### B. 플랫폼·빌드·하드웨어

- **macOS·Linux·WSL 전용, CI 없음.** INSTALL은 세 환경에서 돈다고 적지만 `.github/` 워크플로가 없고 테스트도 숫자 교정기 하나라 플랫폼·모델 인터페이스 회귀는 수동으로만 잡힌다.
- **외부 도구 사슬.** Chrome/Chromium이 그림을 인쇄하고 `tectonic` 또는 `latexmk`가 표·쪽 보기를 맡는다. `figcheck`의 폰트·인쇄 검사는 Chrome 인쇄 결과를 전제로 하고, LaTeX가 없으면 설치·레이아웃 게이트를 돌릴 수 없다.
- **모델 CLI 옵션 변동.** INSTALL은 "The programs' options change. If a call fails because of an option, read the program's `--help` and correct the module"라고 적는다. Claude Code·Codex CLI의 인자·출력 스키마가 바뀌면 사용자가 인터페이스 36~66줄 모듈을 직접 고쳐야 한다.
- **작가의 셸 제약.** 작가는 `python`으로 시작하는 단일 명령만 실행할 수 있다. 복잡한 렌더 파이프라인(파이프·리다이렉션)은 스스로 못 하고, `PRINTS=False` 계열은 외부 프린터 감시에 의존한다.

### C. 기능·품질의 실패 모드

- **숫자 교정기가 부호를 못 본다(열린 결함).** 이슈 #7(2027-01-01): `NUMBER` 패턴에 선행 마이너스가 없어 인쇄 `−4.52`와 소스 `4.52`가 일치로, 인쇄 `4.52`와 소스 `−4.52`도 일치로 나온다. 즉 **부호 반전이 이 교정기가 잡지 못하는 오류**다. 수리 PR #8은 2027-01-02 기준 열려 있다. 커밋 `504cf1f`(12-19)로 지수 처리는 고쳤지만 이 결함은 남아 있다.
- **숫자 교정기의 사각지대.** 20 미만의 정수(소수점·지수 없음)는 라벨로 보고 건너뛴다. 인쇄 숫자가 논문 본문과 `records/`에만 대조되므로, 캡션 안 숫자·그림 주석을 원문에 연결하는 일부 경로는 설계상 세부 확인이 필요하다. 기울어진 라벨·작은 표식 위 글자는 `figcheck`가 WARN으로 남긴다(오탐·미탐 가능).
- **교정은 "취향"을 보지 못한다.** proofreader는 사실·기술 오류만 보고, 해법을 제안하지 않으며, 취향·강조·색·추가·대안 디자인은 임무 밖이다. 읽기 어려운 그림이라도 사실이 맞으면 통과하고, 미적 결함은 오직 사람의 Pick과 Refine에서만 걸러진다.
- **교정자 간 불일치.** 두 모델이 다른 결함을 보고할 수 있고, 합의 규칙은 없다. organizer는 확정된 오류만 고치라 하고 `before-after.png`로 저자에게 보여 준다. 교정이 그림을 바꿨는지 여부는 PNG 바이트 비교(`PNG changed`)로만 알린다.
- **설치 뒤의 걸림.** 명령은 컴파일에 성공하고 미정의 참조가 없어야 한다. float 위치·캡션 길이·논문 흐름에서 어긋난 문장은 `handover.md`로 사람에게 넘어간다(자동 수정 없음). 부록의 어느 전시물을 남길지는 helper의 판단이다.
- **시작 시점 제약.** README는 "방법과 주요 결과가 거의 끝난 뒤에 시작하라"고 적는다. 논문의 주장·데이터가 아직 바뀌는 중에는 교정의 기준 자체가 흔들린다.
- **재현성과 이력의 공백.** README 예시의 토큰·시간·"네 버전 중 선택" 같은 이력은 저장소에 로그·`runs.tsv` 없이 문장으로만 남는다. 다른 팀이 같은 품질을 재현할 수 있는 공개 사례·벤치마크가 없다.

### D. 에이전트·보안 경계의 위험

- **helper는 사실상 전권이다.** `ask.py work`는 `helper=True`로 호출돼 **디스크 전체를 읽고 어떤 명령이든 실행**할 수 있으며, 쓰기만 `--write`로 준 폴더로 제한된다. 준비·계획·설치 브리프가 틀리면 넓은 반경을 갖는다.
- **원고·데이터의 외부 전송.** 작가는 원고와 데이터 기록을 모델 서비스로 보낸다. INSTALL·ORGANIZER는 첫 호출 전에 설치된 서비스 목록을 저자에게 알리고 **허락을 받아 날짜와 함께 기록**하라고 요구한다. 이 허락은 커밋·푸시·삭제를 덮지 않으며, 민감한 미발표 원고·개인정보 표 데이터를 다룰 때는 서비스 약관·데이터 보존 정책을 사람이 따로 확인해야 한다.
- **자격증명 위생.** INSTALL은 "Never read, print or store a credential; a key stays in the variable where the program looks for it"라고 요구한다. 다만 API 키를 환경 변수로 두는 이상, helper의 광범위한 읽기·실행 권한과 같은 프로세스 환경에 키가 있는 구성은 격리가 아니다.
- **프롬프트 주입 표면.** 작가·교정자·helper는 원고(LaTeX·데이터 파일·저자 메모)를 읽는다. 원고나 `records/` 안에 지시문이 섞여 있으면 모델이 데이터로 취급해야 할지 규정한 문구가 저장소 문서에 보이지 않는다. organizer가 "원고·데이터를 읽지 않는다"는 규칙도 주 대화가 스킬 파일을 신뢰한다는 전제 위에 있다.
- **심사 익명성.** "익명 심사 학회면 전시물에 저자를 드러내는 이름·링크·버전을 넣지 않는다"는 규칙이 ORGANIZER에 있지만 이를 자동으로 검사하는 장치는 보이지 않는다.
- **되돌릴 수 없는 행동의 경계.** 커밋·푸시·영구 삭제는 매번 저자의 말이 필요하다고 규칙에 적혀 있지만, helper는 `--write $P/figures $P/manuscript`로 논문 소스를 직접 고칠 수 있으므로 "working manuscript"라는 전제(원본은 버전 관리 아래)가 위험 경계다.

### E. 유지보수·문서 드리프트·생태계

- **1인 프로젝트의 속도.** 설립자의 12-16 생성 이후 9커밋, 기여자 2명, 17일 만에 스타 1,367. 이슈 3개(그중 하나가 위의 부호 결함)와 빠른 성장은 트리아지·수리 속도의 위험을 뜻한다.
- **테스트·CI 공백.** `tests/`에는 `test_proof_numbers.py` 49줄뿐이고 `figcheck`·`round.proof`·`artist`·설치 경로를 덮는 자동 시험이 없다. PR이 들어올 때 회귀를 잡을 장치가 숫자 교정기에만 있다.
- **버전·릴리스 표식.** 태그 `v1.0`·`v1.1`은 있으나 릴리스 자산이 0개이고, v1.1 뒤 커밋이 README를 바꿨다. `git pull` 뒤 `models.py check`로 인터페이스를 시험하라고 안내한다.
- **문서의 이중 언어.** `README.md`와 `README.zh-CN.md`가 따로 있고, ORGANIZER·STANDARDS·kinds 가이드가 서로를 인용하는 구조라 한 곳을 고치면 다른 곳의 문장이 낡을 수 있다.
- **인접 생태계.** 참조 그림(TrustGen)과 인용한 논문 2편·예시는 외부 자산이고, `Pi`용 인터페이스(#6) 요청처럼 다른 에이전트 호스트로의 확장은 아직 없다.

---

## 5. 실행 환경 및 재현 커맨드 (Execution Environment, Reproduction & Research Implications)

### A. 실행 환경 요약

| 항목 | 요구 사항 |
| :--- | :--- |
| 운영체제 | macOS, Linux, WSL의 Windows |
| Python | 3.10 이상, `.venv` 권장. `pip install -r requirements.txt`(pymupdf·fonttools·pillow·numpy·matplotlib) |
| 인쇄·조판 | Chrome 또는 Chromium(자동으로 못 찾으면 `CHROME` 환경 변수), `tectonic` 또는 `latexmk` |
| 모델 | Claude Code / Codex(구독 로그인 또는 API 키). 둘 다면 `interface/installed.example.py`를 복사, 하나면 한 계열만. 다른 에이전트·API 키는 같은 형식의 모듈 작성 |
| 설정 | `interface/installed.py`의 `MODEL`(가장 강한 모델)·`PROGRAM`(경로, 필요 시)·`PLACES`(동시 대화 수)·`PRINTS`·`IMAGES` |
| 점검 | `.venv/bin/python scripts/models.py`(목록)·`.venv/bin/python scripts/models.py check`(전 계열 `yes`) |
| 연결 | `~/.claude/skills/paperdraw` 또는 `~/.codex/skills/paperdraw`로 폴더 링크 |

### B. 설치

```bash
git clone https://github.com/xzx34/PaperDraw
cd PaperDraw
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cp interface/installed.example.py interface/installed.py
# installed.py에서 계정의 가장 강한 MODEL, 필요 시 PROGRAM, 동시 대화 수 PLACES를 적는다
.venv/bin/python scripts/models.py check         # 전 항목 yes가 되어야 진행
ln -s "$(pwd)" ~/.claude/skills/paperdraw         # Codex는 ~/.codex/skills/paperdraw
```

에이전트에게는 두 문장이면 된다.

```text
Read INSTALL.md in PaperDraw and complete the installation.
Use PaperDraw to draw Figure 1 for the paper in /path/to/paper.
```

### C. organizer가 실제로 부르는 명령

```bash
cd /path/to/PaperDraw
PY=.venv/bin/python
P=/absolute/path/to/paper     # manuscript/(LaTeX 원문)와 figures/(organizer가 만든다)를 가진 폴더
S=$P/figures/fig1             # 스튜디오: 전시물 하나의 폴더

# 1) 준비(helper 브리프)
$PY scripts/ask.py work $P/figures/jobs/prepare $P/figures/jobs/prepare.md --write $P/figures

# 2) Figure 1 네 작가 병렬
$PY scripts/round.py draw $S 4

# 3) 보여 주기: 쪽 위 배치, 비교 시트
$PY scripts/onpage.py $S $S/shown/1-4/3/picture.pdf $S/shown/1-4/page-3.png
$PY scripts/sheet.py grid $S/shown/compare.png 3=$S/3/picture.png 5=$S/5/picture.png

# 4) 나머지 전시물 계획(helper) → 두 작가씩
$PY scripts/ask.py work $P/figures/jobs/plan $P/figures/jobs/plan.md --write $P/figures
$PY scripts/round.py draw $S 2

# 5) 다듬기
$PY scripts/artist.py say $S 3 --words FILE                       # 특정 요청·작은 조정
$PY scripts/round.py draw $S 3 --from $S/shown/1-4/3             # 전체 개선: 원작가+3강조
$PY scripts/round.py draw $S 4 --from 3 --colours                # 색 거부: 새 색 4안
$PY scripts/artist.py propose $S 3                               # 요청 없음: 개선안 최대 6개
$PY scripts/artist.py say $S 3 --words FILE --back 2             # 이전 상태로 되돌린 뒤 말

# 6) 교정(두 모델+스크립트) → 원작가 수정
$PY scripts/round.py proof $S 3

# 7) 설치(helper)
$PY scripts/ask.py work $P/figures/jobs/install $P/figures/jobs/install.md --write $P/figures $P/manuscript
```

### D. 스튜디오 설정 예시(`studio.json`)

```json
{
  "kind": "experiment",
  "what": "Figure 4, accuracy by number of training examples, for each method",
  "width": 234.88,
  "height": 150,
  "manuscript": "../../manuscript",
  "slot": "figures/fig4.pdf",
  "label": "fig:data-efficiency",
  "before": ["sections/experiments.tex", "\\textbf{Fewer examples.}"],
  "records": {"records/accuracy.json": "accuracy by method, seed and number of examples"}
}
```

`kind`는 `first-figure`·`explanatory`·`experiment`·`table`, `width`·`height`는 pt(단/양단 폭은 `\the\columnwidth`·`\the\textwidth`로 잰다), `records`는 그림의 데이터 파일과 설명, `look`·`typefaces`는 고른 Figure 1의 PNG와 서체 목록, `fonts`는 선택적 폰트 폴더, `appendix: true`는 부록이다.

### E. 검증·점검 커맨드

```bash
# 설치한 모델 계열 자가진단(파일 쓰기·그림 보기·대화 이어가기·인쇄·스크립트 실행)
.venv/bin/python scripts/models.py check

# 그림 PDF 단독 인쇄 검사(슬롯 폭 468 pt 기준, 7 pt 하한)
.venv/bin/python scripts/figcheck.py $S/3/picture.pdf --width 468

# 숫자 교정기 단위 시험(저장소 루트에서)
.venv/bin/python -m unittest discover -s tests -v

# 인쇄·쪽·시트 보조
$PY scripts/printpage.py $S/3/picture.html       # 인쇄 → picture.pdf·picture.png(3x)
$PY scripts/sheet.py pages PAPER.pdf figures/jobs/layout.png --per-row 4 --pages 1 2 3 4
```

### F. 연구·실무 활용 포인트

- **"인쇄 크기에서 인쇄 결과로 검사한다"는 원칙.** 웹 페이지나 matplotlib 스크립트로 그린 그림을 슬롯 폭 그대로 PDF로 인쇄하고 PDF 객체에서 폭·쪽·글꼴 임베드·글자 크기·겹침·선 굵기를 재는 방식은 어떤 논문 그림 파이프라인에도 이식할 수 있다. `figcheck.py` 115줄이 자기완결적 참조 구현이다.
- **사람의 선택을 파이프라인의 정식 단계로.** 네 작가 병렬 → 저자 Pick → 계획 → 두 작가 → 다듬기 → 교정 → 설치는 "생성은 모델, 선택은 사람"을 단계 이름으로 박아 둔 좋은 예다. 다만 취향을 숫자 규칙으로 바꾸지 말라는 경고(§5 Frequent mistakes)는 자동 평가를 붙이려는 시도와 긴장 관계에 있다.
- **숫자·사실 교정을 스크립트로.** 인쇄 숫자를 원문 본문과 `records/`에 대조하고 반올림·퍼센트를 십진 산술로 허용하는 아이디어는 곧바로 재사용할 수 있다. 단 **부호(이슈 #7)와 20 미만 정수 무시**라는 알려진 구멍을 먼저 보완해야 한다.
- **린 컨텍스트와 기록.** organizer가 원고·데이터를 읽지 않고 그림과 저자 말만 다루는 규율, 호출마다 필요한 자료만 주는 규율은 긴 반복 작업의 컨텍스트 비용을 줄이는 일반 패턴이다.
- **적용 전 점검.** ① PyMuPDF AGPL 전파, ② 원고·데이터 외부 전송 허락과 보안 정책, ③ helper의 광범위한 읽기·실행 권한, ④ 숫자 교정기의 부호 결함(#7)과 이를 얹은 세부 점검, ⑤ 모델 CLI 옵션 변화 시 인터페이스 수정, ⑥ CI·자동 회귀 테스트 부재와 1인 유지보수 속도, ⑦ 방법·결과가 거의 끝난 뒤에 시작하라는 시점 제약.
