# 🧮 formal-math (anthropics/formal-math): The Statement Is the Trusted Surface — Six Lean 4 Projects, 555 Comparator Statements, and a Proof Chain That Ends at Two Independent Kernels

- **Repository**: [anthropics/formal-math](https://github.com/anthropics/formal-math)
- **Stars**: ⭐ 1,933 (forks 251, watchers 118, created 2026-08-06, last push 2026-12-02, 열린 이슈 38). 누적 커밋 41개, 기여자 10명, 릴리스·태그 0개. 하위 프로젝트 6개에 Lean 파일 6,480개, 1,329,080줄이 들어 있다.
- **Category**: `LLM` / Machine-Verified Mathematics and Research Artifacts
- **License / Runtime**: Apache-2.0(루트 `LICENSE`, 프로젝트별 `NOTICE` 동반). 각 하위 디렉터리는 자체 `lean-toolchain`과 `lake-manifest.json`을 가진 독립 Lake 프로젝트이고, Lean 4.33.0-rc2·4.33.1·4.34.1 세 툴체인에 걸쳐 있다.
- **Key Themes**: 신뢰 표면을 명제 파일로 좁히는 Palomar 레이아웃, 증명은 미신뢰로 두고 독립 커널로 재검증, 허용 공리 3개, 명제 표면과 증명 질량의 분리, AI가 쓴 코드와 사람이 읽은 명제, 재현 가능한 CI 핀

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

증명 보조기는 증명을 검사하지, **명제가 논문이 말하는 것인지**를 검사하지 않는다. 이 구분이 AI가 수학을 쓰기 시작하면서 결정적인 병목이 된다. 모델은 10만 줄의 Lean을 낳을 수 있지만, 그 끝에 있는 정리가 논문의 정리보다 약하면 `sorry` 없는 증명은 아무것도 보증하지 않는다. 이 저장소는 그 비대칭을 제품 구조로 다룬다. **사람이 읽을 표면은 작게, 기계가 검사할 표면은 크게** 나누고, 둘 사이를 Comparator라는 도구로 잇는다.

출발한 병목은 일곱이다.

1. **명제와 증명이 같은 파일에 있으면 둘 다 신뢰해야 한다**: 10만 줄짜리 개발에서 어느 정리가 논문의 주장인지 찾으려면 독자가 전체를 읽어야 한다. 명제만 따로, 짧게, 의존성 없이 읽을 수 있어야 한다.
2. **`sorry`는 거짓을 참으로 만들지 않지만, 독자가 어디까지 봐야 하는지를 흐린다**: 명제 파일의 `sorry`는 설계상 자리표시자이고, 증명 파일에는 없어야 한다. 이 구분이 기계적으로 강제되지 않으면 `sorry` 하나가 조용히 통과한다.
3. **공리가 늘면 정리의 의미가 줄어든다**: `axiom`을 하나 추가하면 무엇이든 증명할 수 있다. 허용 공리 집합을 고정하고, 각 정리의 `#print axioms`를 감사해야 한다.
4. **정의가 논문의 대상을 닮았는지도 문제다**: word RAM, 양자 word RAM, 점근적 `O` 표기, "해결한다"는 술어를 Lean으로 옮기는 순간 해석이 들어간다. 증명이 맞아도 정의가 논문과 다르면 결과는 다르다.
5. **같은 커널로 증명하고 검사하면 독립성이 없다**: Lean 커널이 버그를 가질 가능성은 낮지만 0이 아니다. 별도로 작성된 커널(nanoda)로 다시 검사하면 그 위험이 줄어든다.
6. **툴체인과 Mathlib 핀이 없으면 재현이 안 된다**: Lean과 Mathlib는 빠르게 움직이고, 같은 소스도 핀이 다르면 빌드되지 않는다.
7. **사람 검토가 병목이다**: AI는 코드를 빨리 쓰지만, 명제를 논문과 대조하는 일은 사람이 해야 한다. 검토 대상이 작아야 검토가 가능하다.

응답은 **Palomar 제출 템플릿**이다. `Challenge.lean`이 신뢰되는 명제 표면이고, `Solution.lean`이 미신뢰 증명이며, `comparator.json`이 두 모듈의 어떤 선언을 비교할지 선언한다. 이 문서는 그 사슬이 어디서 끊어질 수 있는지, 그리고 저장소가 그 끊김을 어떻게 기록하는지를 다룬다.

---

## 2. 아키텍처 및 수학적 정식화 (Architecture & Formulation)

### A. 저장소 지형: 6개 프로젝트, 6,480 파일, 132만 줄

| 프로젝트 | 논문 | 명제 수 | Lean 파일 | Lean 줄 | 툴체인 | Comparator 설정 | 사람 검토 |
| :--- | :--- | ---: | ---: | ---: | :--- | ---: | :--- |
| `zeta23` | Alpöge–Furman, arXiv:2608.13637 | 23 (17+6) | 326 | 103,032 | 4.33.0-rc2 | 2 | 저자 확인 |
| `3sum-apsp` | Alman–Vassilevska Williams, arXiv:2610.06783 | 137 (5+132) | 434 | 102,310 | 4.33.1 | 2 | 기록 없음 |
| `eth` | Claude, 3-SAT 2^o(n) | 2 | 1,052 | 152,420 | 4.33.1 | 1 | 기록 없음 |
| `vp-vnp` | Claude, VP ≠ VNP | 5 | 324 | 72,932 | 4.33.1 | 1 | 사람 미확인 |
| `lattices` | Claude, 격자 논문 4편 | 385 (63+185+137) | 4,328 | 894,633 | 4.34.1 | 3 | 기록 없음 |
| `isp-hilbert-spaces` | Claude, 불변 부분공간 반례 | 3 | 16 | 3,753 | 4.34.1 | 1 | 연구자 확인 |
| 합계 | | 555 | 6,480 | 1,329,080 | 3종 | 9 | |

`lattices` 한 프로젝트가 전체 줄의 67.3%를 차지한다. 반대로 `isp-hilbert-spaces`는 16개 파일 3,753줄로, 가장 작은 프로젝트가 가장 최근의 큰 결과를 담는다.

$$
S_{\mathrm{lattices}} = \frac{894{,}633}{1{,}329{,}080} = 0.673
$$

### B. Palomar 레이아웃: 신뢰 표면과 증명 질량의 분리

프로젝트 루트에는 네 개의 계약 파일이 있다.

| 파일 | 신뢰 | 역할 |
| :--- | :--- | :--- |
| `Challenge.lean` | 신뢰 | 논문의 주장을 명제로 옮긴 표면. 증명 대신 `sorry`를 둔다 |
| `Solution.lean` | 미신뢰 | 같은 명제를 라이브러리로 증명한다 |
| `comparator.json` | 신뢰 | 비교할 정리 이름, 허용 공리, nanoda 사용 여부 |
| `formalization.yaml` | 메타데이터 | 초록, 출처, 분류, 자동화 방식, 충실성 차이, 검토 상태 |

`zeta23`의 `Challenge.lean`은 17개 정리를, `Challenge/XiPrime.lean`은 ξ′에 관한 6개 정리를 담는다. `ChallengeDeps.lean`의 정의 15개가 명제가 의존하는 전부이고, 이것이 Mathlib만 import한다. `Solution.lean`은 같은 17개 명제를 `Zeta23` 라이브러리에 위임해 증명한다.

$$
\mathrm{Challenge} \vdash \varphi \quad \text{with} \quad \mathrm{sorry}, \qquad \mathrm{Solution} \vdash \varphi
$$

Comparator는 두 모듈의 선언 타입이 같고 `Solution`이 허용 공리만 쓰는지 확인한다. 여기서 "같다"는 것은 정의적 동등성(definitional equality)이지, 논문과의 의미적 일치가 아니다.

### C. 검증 사슬: 빌드, `sorry` 검사, Comparator, nanoda

프로젝트 $P$와 Comparator 설정 $c$에 대한 수용 조건은 다음과 같다.

$$
\mathrm{accept}(P, c) = \mathrm{build}(P) \land \mathrm{sorryFree}(P \setminus \mathrm{Challenge}(P)) \land \mathrm{comparator}(c)
$$

$\mathrm{sorryFree}$는 `Challenge.lean`과 `Challenge/<Topic>.lean` 밖에서 `sorry`가 없음을 뜻한다. `comparator`는 `leanprover/comparator`가 툴체인에 맞는 `lean4export`로 내보낸 항목을 독립 커널 `nanoda`로 다시 검사하고, `landrun` 샌드박스 안에서 실행한 뒤 "Your solution is okay!"를 출력하는 단계다.

CI 워크플로는 이 사슬을 프로젝트 단위로 나눈다. 변경된 파일이 있는 프로젝트만 검증하고, CI 설정이나 문서만 바뀐 커밋은 아무 프로젝트도 검증하지 않는다. 풀 리퀘스트는 같은 툴체인·매니페스트의 이전 Lake 빌드를 재사용해 바뀐 모듈만 다시 빌드하고, `main` 병합과 수동 실행은 처음부터 빌드한다. `lattices`는 `SPLIT_JOBS=1`로 빌드 한 작업과 Comparator 설정별 작업을 나누고, `MANUAL_ONLY=1`이라 풀 리퀘스트에서는 돌지 않는다. 그 검사는 3–4시간이 걸린다.

### D. 공리 규율: 허용 집합은 세 개

각 프로젝트의 `comparator.json`은 허용 공리를 명시한다.

```json
"permitted_axioms": ["propext", "Quot.sound", "Classical.choice"]
```

정리 $\theta$의 공리 집합은 이 집합의 부분집합이어야 한다.

$$
\mathrm{axioms}(\theta) \subseteq \lbrace \mathrm{propext}, \mathrm{Classical.choice}, \mathrm{Quot.sound} \rbrace
$$

`zeta23`은 여기서 더 나아가 새 `axiom` 선언이 0개임을 감사한다. 감사 기록에 따르면 27개 정리 각각의 `#print axioms`가 정확히 세 공리만 출력하고, `sorryAx`는 나오지 않는다. 이 감사는 `scripts/PrintAxioms*.lean`으로 재현 가능하다.

### E. 명제 표면의 크기가 검토 비용을 결정한다

같은 "논문을 Lean으로 옮겼다"는 주장도 프로젝트마다 검토 표면의 크기가 다르다.

| 프로젝트 | 독자가 읽어야 하는 신뢰 표면 | 그 크기 |
| :--- | :--- | :--- |
| `3sum-apsp` | `EndStatement.lean` — 다섯 주장, import 없음 | 139줄 |
| `isp-hilbert-spaces` | `Statement.lean` — 세 명제, Mathlib만 import | 16개 파일 중 1개 |
| `zeta23` | `Challenge.lean` + `Challenge/XiPrime.lean` | 정리 23개 + 정의 15개 |
| `lattices` | `Challenge/Machine.lean` + `Challenge/Paper1.lean` + `Challenge/Papers2to4.lean` | 정리 385개 |
| `eth` | `MainResults.lean` | 정리 2개 |
| `vp-vnp` | `Statement.lean` | 정리 5개 |

`3sum-apsp`의 설계는 이 저장소에서 가장 명확하다. `EndStatement.lean`은 word RAM을 정의하고, 다섯 문제(Exact Triangle, 3SUM, (min,+)-product, APSP, Zero-Weight k-Clique)를 쓰고, 각 주장을 명제로 적는다. import가 없으므로 Lean 코어만으로 읽힌다. 132개의 추가 명제는 `PaperStatements.lean`에 있고, 독자가 그중 하나를 믿고 싶을 때만 그 부분까지 읽으면 된다.

$$
\mathrm{read}(P) = \mathrm{Challenge}(P), \qquad \mathrm{trust}(P) = \mathrm{read}(P) \cup \mathrm{kernel} \cup \mathrm{comparator}
$$

### F. 복잡도 주장을 어떻게 Lean에 옮기는가

`3sum-apsp`는 "프로그램이 시간 $T$ 안에 문제를 해결한다"를 다음과 같이 정의한다.

```lean
def Problem.SolvedInTime (Q : Problem) (r : Rat) : Prop :=
  ∀ κ : Nat, ∃ (P : List Instr) (b : Nat) (T : Nat → Nat), BigO T r ∧
    ∀ (n : Nat) (x : Q.Instance n), (∀ a ∈ Q.input x, a.natAbs ≤ n ^ κ) → ∀ W ≥ b * (Nat.log2 n + 1),
      Q.SolvedBy x P W (T n)
```

이 정의는 입력 정수가 $n^{\kappa}$ 이하라는 조건과, 워크램의 워드 크기 $W$가 $b(\log_2 n + 1)$ 이상이라는 조건을 명시한다. 즉 "다항 크기 정수"와 "충분히 큰 워드"를 술어 안에 넣는다. 그 위에 다섯 주장이 놓인다.

$$
T_{3\mathrm{SUM}}(n) = O(n^{1.9992}), \qquad T_{\mathrm{APSP}}(n) = O(n^{2.99942})
$$

`eth`는 더 강한 주장을 한다. $k$-CNF의 만족 할당 수를 세는 결정적 튜링 기계가 다음 시간에 돈다는 것이다.

$$
T(n, m) = 2^{O(\min\lbrace k^{2} n \log\log n / \sqrt{\log n}, k m / \sqrt{\log m}\rbrace)}
$$

이것이 지수 시간 가설(ETH)을 반박한다. `lattices`는 양자 word RAM을 약 1,000줄로 정의하고, 그 기계의 스텝 수로 시간을 센다. 그래서 인쇄된 점근 한계와 Lean의 한계가 로그 인자만큼 다를 수 있고, 저장소는 그 차이를 `docs/departures.md`에 적는다.

### G. CI는 변경된 프로젝트만 검증한다

| 조건 | 검증 대상 |
| :--- | :--- |
| 풀 리퀘스트·`main` 푸시 | 변경된 파일이 있는 프로젝트만 |
| `.github/pins/<project>.env` 변경 | 그 프로젝트 |
| CI 설정·README만 변경 | 없음 |
| 수동 실행 `projects=all` | `MANUAL_ONLY=1`이 아닌 모든 프로젝트 |
| `SPLIT_JOBS=1` | 빌드 1작업 + Comparator 설정별 작업 |

이 선택은 비용을 줄이지만, 한 프로젝트의 변경이 다른 프로젝트의 정의에 영향을 주는 경우(공유 라이브러리가 없으므로 드물다)를 놓칠 수 있다. 저장소는 프로젝트들이 서로 독립적이라는 전제 위에 서 있다.

### H. AI가 코드를 쓰고 사람이 명제를 읽는다

`zeta23`의 `formalization.yaml`은 자동화 방식을 다음과 같이 기록한다. Claude가 모든 Lean 코드(정의·명제·증명)를 썼고, 논문 저자들이 목표를 정하고 출력을 검토했으며, 손으로 Lean을 쓴 사람은 없다. `review.status`는 `author-verified`, 검토자는 Ralph Furman이다. `fidelity.divergences`는 liminf를 ε 형식으로 옮긴 것, "nontrivial zero"를 $0 < \mathrm{Re}(\rho) < 1$로 옮긴 것, 5/6 상수를 rank–trace 부등식의 $c=3$에서 얻은 것 등을 항목별로 적는다.

`isp-hilbert-spaces`는 더 짧게 같은 구조를 갖는다. 논문과 Lean 모두 내부 Claude 연구 모델이 썼고, Anthropic 연구자들이 논문의 논증을 읽고 확인했으며, `DEVIATIONS.md`가 논문과 다른 점을 모두 나열한다.

$$
\mathrm{authorship} = \mathrm{Claude}, \qquad \mathrm{accountability} = \mathrm{humanReviewer}
$$

이 분리가 AI 수학 산출물의 실무적인 형태다. 코드의 저자와 결과의 책임자가 다르고, 그 차이가 메타데이터에 기록된다.

### I. 직접 계수한 값

| 값 | 측정 | 출처 |
| :--- | ---: | :--- |
| 하위 프로젝트 | 6 | 루트 디렉터리 |
| Lean 파일 | 6,480 | `find -name '*.lean'` |
| Lean 줄 | 1,329,080 | `wc -l` |
| Comparator 설정 | 9 | `comparator*.json` |
| 명제(Comparator 대상) | 555 | Challenge 선언 계수 |
| `sorry`(주석 제외) | 555 (전부 Challenge 파일) | 정규식, 주석 제거 |
| 새 `axiom` 선언 | 0 | 주석 제거 후 `^axiom` |
| `formalization.yaml` | 1 (`zeta23`만) | 파일 탐색 |
| 누적 커밋 | 41 | GitHub API |
| 기여자 | 10 | GitHub API |

`sorry` 555개는 모두 Challenge 파일 안에 있다. `3sum-apsp` 137개, `lattices` 385개, `zeta23` 23개, `vp-vnp` 5개, `isp-hilbert-spaces` 3개, `eth` 2개다. 이 수는 Comparator 명제 수 555와 정확히 일치한다. 즉 이 저장소에서 `sorry` 토큰은 "증명되지 않은 정리"가 아니라 "신뢰 표면에 의도적으로 둔 자리표시자"이고, 그 수가 곧 검토해야 할 명제의 수다.

### J. 빌드 비용

`eth`의 README는 빌드가 24 가상 CPU에서 약 8분, 최대 프로세스 메모리 약 7 GB였다고 기록한다. `zeta23`의 감사 기록은 `lake build`가 Mathlib 의존 폐포를 포함해 8,890개 작업을 완료했다고 적는다. `lattices`의 Comparator 검사는 3–4시간이고, 그래서 수동 실행으로 제한된다.

$$
3 \le \mathrm{cost}(\mathrm{lattices}) \le 4\ \mathrm{hours}, \qquad \mathrm{cost}(\mathrm{eth}) \approx 8\ \mathrm{minutes}
$$

---

## 3. 귀납적 편향 및 설계 철학 (Inductive Bias & Design Philosophy)

1. **명제가 신뢰 표면이다**: 증명은 미신뢰이고, 명제 파일만 사람이 읽는다. 이 분리가 저장소의 모든 구조를 결정한다.
2. **독립 커널로 다시 검사한다**: 같은 커널로 증명하고 검사하면 독립성이 없다. nanoda는 별도로 작성된 커널이고, Comparator는 두 커널이 같은 결론에 도달하는지 본다.
3. **공리는 닫힌 집합이다**: 새 공리를 추가하지 않고, 각 정리의 `#print axioms`가 세 표준 공리만 출력해야 한다. `sorryAx`가 나오면 실패다.
4. **기계는 증명을, 사람은 명제를 검사한다**: statement fidelity는 기계가 판정할 수 없다. 그래서 명제 파일을 작게 유지하고, 저자가 읽었다는 사실을 메타데이터에 남긴다.
5. **프로젝트마다 독립 핀**: 각 폴더가 자기 `lean-toolchain`과 `lake-manifest.json`을 갖는다. 한 프로젝트의 업그레이드가 다른 프로젝트를 깨지 않는다.
6. **형식이 논문과 다르면 적는다**: `DEVIATIONS.md`, `docs/departures.md`, `fidelity.divergences`가 차이를 항목별로 기록한다. 증명을 논문에 맞추되, 맞추지 못한 부분을 숨기지 않는다.
7. **AI가 쓰고 사람이 책임진다**: `automation.methods`에 모델과 오케스트레이터를 적고, `review`에 검토자와 상태를 적는다. 저자와 책임자를 분리해 기록하는 것이 이 저장소의 윤리적 형식이다.
8. **재현 가능한 핀**: Comparator·nanoda·landrun의 커밋을 `.github`에 고정하고, 프로젝트별로 다른 핀을 허용한다. 검사 도구 자체가 움직이면 결과가 재현되지 않는다.

이 원칙들은 한 지점에서 충돌한다. 2번(독립 커널)과 8번(재현 가능한 핀)은 서로를 제약한다. nanoda의 핀을 올리면 독립성은 좋아지지만 기존 증명이 깨질 수 있고, 핀을 내리면 재현성은 좋아지지만 새 커널의 수정이 반영되지 않는다. 저장소는 프로젝트별 핀 파일로 이 충돌을 분산한다.

---

## 4. 정량 분석 및 타 프레임워크 비교 (Comparative Analysis)

| 기준 | **formal-math** | Mathlib | PrimeNumberTheoremAnd | Lean 자체 | 일반 논문 보충자료 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 성격 | 논문별 검증 산출물 | 범용 수학 라이브러리 | 해석적 수론 형식화 | 커널·툴체인 | 코드·데이터 |
| 단위 | 프로젝트 6 | 라이브러리 | 프로젝트 1 | 언어 | 논문 1 |
| 명제 표면 | Challenge 파일 | 라이브러리 전체 | 라이브러리 | 없음 | 없음 |
| 독립 재검사 | nanoda + Comparator | 없음 | 없음 | 없음 | 없음 |
| 공리 감사 | 정리별 `#print axioms` | 라이브러리 규칙 | 부분 | 커널 규칙 | 없음 |
| 유지보수 | 없음(정적 산출물) | 활발 | 활발 | 활발 | 없음 |

가장 직접적인 비교 대상은 Mathlib다. Mathlib은 사람이 쓰고 사람이 유지하는 범용 라이브러리이고, 정리의 집합이 곧 표면이다. 이 저장소는 라이브러리가 아니라 **논문 한 편당 한 번 쓰이는 산출물**이고, 그래서 `Challenge`/`Solution` 분리와 Comparator가 필요하다. Mathlib에는 "이 정리가 어느 논문의 어느 정리인가"를 기계적으로 확인하는 층이 없다.

`PrimeNumberTheoremAnd`와의 관계는 `zeta23`이 명시한다. `Zeta23/FromPNTPlus/`의 파일들이 그 프로젝트에서 파생됐고, 각 파일에 상류 고지가 붙는다. 즉 이 저장소는 기존 형식화 위에 쌓되, 의존을 `NOTICE`와 `related_formalizations`에 기록한다.

프로젝트 간 비교는 검토 강도에서 갈린다. `zeta23`은 저자 확인(`author-verified`)과 0개의 새 공리를 갖고, `isp-hilbert-spaces`는 연구자 확인과 `DEVIATIONS.md`를 갖는다. 반면 `vp-vnp`는 README에 "no human mathematician has checked the proof"라고 명시한다. 같은 저장소 안에서도 결과의 신뢰 등급이 다르고, 그 등급은 README와 `formalization.yaml`에 적힌다.

수치로 보면 이 저장소의 특징은 **명제 대비 증명의 질량**이다. 555개 명제에 132만 줄이 붙는다. 명제 하나당 평균 2,395줄이고, `zeta23`은 4,480줄, `lattices`는 2,324줄이다.

$$
\bar{D} = \frac{1{,}329{,}080}{555} = 2{,}394.7\ \text{lines per statement}
$$

이 비율이 높다는 것은 그만큼 많은 보조 정리와 정의가 필요하다는 뜻이고, 낮다는 것은 명제 표면이 상대적으로 크다는 뜻이다. `lattices`는 385개 명제를 한 폴더에 담아 비율이 낮고, `zeta23`은 23개 명제에 해석적 수론 전체를 끌어와 비율이 높다.

---

## 5. 한계점 및 실패 모드 (Limitations & Open Questions)

1. **명제 충실성은 기계가 검사하지 않는다**: Comparator는 `Solution`이 `Challenge`와 같은 것을 증명하는지만 본다. `Challenge`가 논문과 같은지는 사람이 읽어야 하고, 저장소도 "no machine checks that Statement.lean says what the paper says"라고 인정한다.
2. **`vp-vnp`는 사람 수학자가 확인하지 않았다**: README가 명시한다. 논문과 형식화 모두 AI가 썼고, 인간 검토가 없다. 이 저장소에서 가장 신뢰 등급이 낮은 결과다.
3. **감사 기록과 현재 파일이 어긋난다**: `zeta23/AUDIT.md`는 `sorry` 27개(`Challenge.lean` 15 + `Challenge/Multiplicity.lean` 12)를 기록하지만, 현재 파일은 `Challenge.lean` 17개와 `Challenge/XiPrime.lean` 6개, 합 23개다. AUDIT 스스로 "경로와 설정 이름은 그 리비전의 것"이라고 밝히지만, 수치를 그대로 인용하면 틀린다.
4. **메타데이터가 한 프로젝트에만 있다**: `formalization.yaml`은 `zeta23`에만 있다. 나머지 5개 프로젝트는 자동화 방식·충실성 차이·검토 상태를 구조화된 형식으로 갖지 않고 README 산문에만 둔다.
5. **`lattices`는 제출되지 않고 수동 검증만 된다**: Palomar 제출이 아니고, CI에서 `MANUAL_ONLY=1`이라 풀 리퀘스트에서는 검증되지 않는다. 3–4시간 검사가 언제 마지막으로 돌았는지가 저장소만으로는 드러나지 않는다.
6. **점근 결과는 실용과 무관하다**: `eth`는 "순수하게 점근적이며 실제 공식 해결에 대해 말하지 않는다"고 명시한다. `lattices`의 알고리즘도 ML-KEM·ML-DSA 매개변수에서는 실용적이지 않다. 벤치마크로 읽으면 오해한다.
7. **빌드 비용이 재현의 문턱이다**: `eth`는 8분·7 GB, `lattices`는 3–4시간이다. Mathlib 캐시가 없으면 빌드가 훨씬 길고, 검토자가 매번 전체를 돌리기는 어렵다.
8. **툴체인이 세 갈래다**: 4.33.0-rc2, 4.33.1, 4.34.1이 섞여 있고 Mathlib 커밋도 다르다. 한 프로젝트의 정의를 다른 프로젝트로 옮기려면 툴체인을 맞춰야 한다.
9. **`sorry`의 위치를 독자가 알아야 한다**: Challenge 파일의 `sorry`는 설계상 허용이고, 그 밖의 `sorry`는 실패다. 이 규칙을 모르는 독자는 `grep sorry` 결과를 오해한다.
10. **정의의 적절성은 검사되지 않는다**: `Problem.SolvedInTime`이 "해결한다"의 올바른 형식화인지, 양자 word RAM이 논문의 기계와 같은지는 증명이 아니라 해석의 문제다. 저장소는 차이를 문서로 적지만, 정의 자체를 반증하는 층은 없다.
11. **정적 산출물이라 낡는다**: 릴리스·태그가 0개이고 "유지보수하지 않으며 기여를 받지 않는다"고 명시한다. Mathlib이 움직이면 이 프로젝트들은 빌드되지 않을 수 있고, 그 사실을 알려 주는 자동 장치가 없다.
12. **이슈가 검토를 대신하지 않는다**: 열린 이슈 38개가 있지만 기여를 받지 않으므로, 발견된 결함이 수정될지는 별개의 문제다.
13. **AI 논문의 독립 검토가 결과마다 다르다**: `zeta23`은 저자 확인, `isp-hilbert-spaces`는 연구자 확인, `vp-vnp`는 없음, `eth`·`lattices`·`3sum-apsp`는 README에 사람 검토 기록이 없다. 같은 저장소의 결과를 같은 신뢰로 읽으면 안 된다.
14. **Comparator의 신뢰도 검사 도구에 의존한다**: Comparator·lean4export·nanoda·landrun의 핀이 고정돼 있지만, 그 도구들의 버그 가능성은 별도로 검증되지 않는다. 신뢰 기반이 Lean 커널 하나에서 네 도구로 넓어진 셈이다.

열린 질문은 다섯이다. (i) 명제 충실성을 사람이 어떻게 감사하고 기록할 것인가. (ii) 정의의 적절성을 반증하는 별도 층을 둘 수 있는가. (iii) `formalization.yaml`을 모든 프로젝트에 의무화할 것인가. (iv) 정적 산출물의 낡음을 감지하는 최소 CI를 유지할 것인가. (v) AI 작성 논문과 AI 작성 형식화의 책임 등급을 어떻게 표준화할 것인가.

---

## 6. 연구 및 실무 활용 포인트 (Research Impact)

- **명제 우선 산출물 설계**: AI가 수학을 쓸 때 가장 재사용할 만한 패턴은 "증명을 작게"가 아니라 "명제 표면을 작게"다. `3sum-apsp`의 139줄 `EndStatement.lean`은 10만 줄 개발에서 사람이 읽어야 할 부분을 0.1%로 줄인다.
- **두 커널 수용 기준**: Comparator + nanoda + landrun의 조합은 "같은 커널로 증명하고 검사하지 않는다"는 원칙을 실행 가능한 CI 단계로 만든다. 다른 형식화 프로젝트에도 그대로 참조할 만한 수용 기준이다.
- **공리 감사**: 정리별 `#print axioms`와 허용 공리 목록은 `sorry` 없는 증명만으로는 부족한 신뢰를 보완한다. `sorryAx`가 나오지 않는다는 사실을 CI에 넣는 것이 핵심이다.
- **메타데이터로서의 `formalization.yaml`**: 자동화 방식, 충실성 차이, 검토 상태를 한 파일에 적는 형식은 AI 산출물의 책임 소재를 기록하는 최소 표준이 된다. `zeta23`의 파일은 그 예시로 읽을 만하다.
- **점근 결과의 정직한 범위 표기**: "순수하게 점근적"이라든가 "ML-KEM 매개변수에는 실용적이지 않다"는 문장은 결과의 과대 해석을 막는다. 형식화 문서에 이 문장을 넣는 관행은 다른 AI 수학 산출물에도 필요하다.
- **후속 측정 방향**: (i) 명제 표면 대비 증명 질량의 비율, (ii) Comparator 재검증에서 발견되는 불일치율, (iii) `#print axioms` 감사의 커버리지, (iv) 프로젝트별 사람 검토 시간, (v) Mathlib 업그레이드 후 재빌드 성공률, (vi) AI 작성 명제의 의미 오류율.
