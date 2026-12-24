# 🔧 Rattle (anthropics/rattle): 계약과 증명을 MIR 위에서 x86-64 실행 파일 바이트까지 내리는 연구 프리뷰 언어 — AnTT 큐비컬 타입 이론·검증된 백엔드·x86 리눅스 형식 모델

- **Repository**: [anthropics/rattle](https://github.com/anthropics/rattle)
- **Stars**: ⭐ 32,477 (forks 2,715, watchers 236, open issues 695, created 2026-12-17 15:10 UTC, last push 2026-12-17 18:59 UTC, 기본 브랜치 `main`, 커밋 **1개** `3237c14` "Initial release"(2026-12-17 18:59 UTC), GitHub 기여자 1명, 릴리스 0·태그 0, GitHub 언어 **Rust**, **Apache-2.0**(Copyright 2026 Anthropic PBC), 저장소 크기 151,161 KB; 트리 API 집계로 파일 **59,151개**·약 **685 MB** — `rattle/` 33,727파일 210.4 MB, `antt/` 24,030파일 463.3 MB, `x86-model/` 1,384파일 11.1 MB, `skills/` 5파일 0.1 MB, 루트 5파일; 확장자별 `.rt` 8,002개 42.6 MB(전부 `rattle/`), `.antt` 41,355개(`antt/` 19,978, `rattle/` 20,744, `x86-model/` 633), `.rs` 1,618개 53.1 MB(`antt/`), `.lean` 689개(`x86-model/` 639, `antt/` 49, `rattle/` 1); 2026-12-24 12:xx KST `gh api`·`raw.githubusercontent.com` 실측. 루트 README에 **"Research preview. Not maintained and not accepting contributions."**
- **Category**: `LLM` / Formal Verification Language, Proof Assistant and Machine-Verified Systems Programming
- **Project**: Anthropic PBC의 연구 프리뷰. 한 저장소에 네 산출물이 들어 있다 — `rattle/`(Rattle 언어: 컴파일러·프로그램 논리·표준 라이브러리·예제), `antt/`(AnTT: 의존 타입 이론과 증명 보조기, 커널 두 개와 클래시컬 Mathlib 번역), `x86-model/`(x86 프로세서와 Linux 프로세스의 형식 모델, Lean과 AnTT 두 판본), `skills/`(Agent Skills 2개: `rattle`·`antt`). 목표는 "LLM이 코드 대부분을 쓰는 시대"의 정확성·보안을 위해 범용 프로그램을 실행 파일 바이트까지 종단 간 검증하는 것이다.
- **License / Runtime**: 저장소 코드·스킬 **Apache-2.0**(루트 `LICENSE`, Copyright 2026 Anthropic PBC; `NOTICE`가 `rattle/NOTICE`, `antt/NOTICE.md`, `antt/mathlib/NOTICE.md`, `x86-model/x86/NOTICE`(Intel XED·Lean 4·Cephes), `x86-model/x86-user/NOTICE`(Linux), `x86-model/x86-run/NOTICE`(SplitMix64)를 안내). 빌드 환경은 **x86-64 Linux + AVX2, 16 GiB RAM, 약 10 GB 디스크, 네트워크, gcc, Bazelisk**(`bazel` 명령). 컴파일러 부트스트랩은 rustup과 32 GiB RAM으로 12코어에서 **4–6시간**, 기존 컴파일러로 재빌드는 약 45분. 테스트는 약 90분·45분, 32 GiB RAM·100 GB 디스크 권장. AnTT는 Rust 1.99 nightly(`rust-toolchain.toml`)와 C 컴파일러, 약 15분·9 GiB. 지원 대상은 **x86-64 Linux, glibc 없음**뿐이다.
- **Key Themes**: `requires`/`ensures` 계약(AnTT 명제) → MIR 의미론 위 증명 의무 → AnTT 검사 → 검증된 백엔드 정리 → x86-64 실행 파일, 표면 언어→MIR 프런트엔드는 trusted, 차용 검사기·증명 생성기는 미신뢰(AnTT가 출력을 검사), AnTT의 predicative Cartesian cubical type theory·HIT·계산하는 univalence·기본 불투명·병렬 선언 단위 캐시·작은 커널(주 커널 17,238줄 + 배선 8,233줄 trusted), 커널 두 개(주 커널, Aeneas 경유 Lean 이식 커널), AnTT로부터의 자기 호스팅 부트스트랩(4회 자기 재빌드, 마지막 두 O3 빌드 바이트 일치), x86-TSO 메모리 모델과 Linux 부팅이 되는 x86 형식 모델, 검증된 zlib(3개 구현·인라인 AVX-512·참고 디코더 약 500줄)·검증된 레이트레이서·검증된 식 언어 컴파일러, Mathlib 230,940개 정리 중 88개 제외 전부 번역·GRH 1.4 GB 증명 항, 위협 모델의 known holes 목록, Agent Skills 2개

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

README는 Rattle의 동기를 한 문장으로 밝힌다. "우리는 프로그램의 형식 검증이, LLM이 코드 대부분을 작성할 때 소프트웨어를 올바르고 안전하게 개발하게 하는 핵심 기술이라고 믿는다." 타입 검사와 테스트는 흔한 실수를 줄이지만 **모든 입력과 모든 스레드 스케줄에 대한 무정의 동작 부재**를 보증하지 못하고, 코드를 쓰는 비용이 0에 가까워질수록 검토·증명의 비용이 병목이 된다. Rattle이 겨냥한 병목은 일곱 가지다.

1. **증명이 소스에 머무르면 실행 파일은 여전히 미지의 코드다**. 흔한 형식 검증은 소스 수준의 모델에 대해 참을 보여 주고, 코드 생성기·링커·런타임은 신뢰로 남긴다. 실행 파일 바이트까지 보증하려면 의미론이 정의된 중간 표현(MIR) 위에서 계약을 증명 의무로 바꾸고, 백엔드가 그 의미를 보존한다는 정리를 함께 내려야 한다.
2. **표면 언어의 의미론이 없으면 프런트엔드가 신뢰 기반이 된다**. Rattle은 "표면 언어가 아직 정의된 의미론을 갖지 않으므로 소스→MIR 컴파일은 trusted"라고 명시하고, 대신 MIR 의미론과 프로그램 논리·백엔드 정리를 정확히 적는다. 이 비대칭을 숨기지 않는 것이 이 설계의 출발점이다.
3. **기존 증명 보조기는 대규모 에이전트 작성 증명에 맞춰져 있지 않다**. AnTT는 "주로 에이전트가 작성한 코드로 이루어진 대규모 검증 프로젝트"를 목표로, 추론과 인스턴스 해소에서 예측 가능한 알고리즘을 택하고 사용자가 주석을 더 쓰게 하며, 정의를 기본 불투명으로 두어 캐시가 깨지지 않게 하고, 선언 단위 병렬 캐시로 규모를 낸다.
4. **신뢰 기반이 커지면 검증의 가치가 줄어든다**. 작은 커널이 엘라보레이터·전술이 낸 항을 다시 검사해야 한다. AnTT는 주 커널과 별도로 Aeneas로 Lean에 옮긴 커널을 두고, Mathlib 번역과 같은 큰 대상도 `antt-core --show`로 다시 검사하게 한다.
5. **안전한 코드 대부분은 사람이 증명하지 않아도 된다**. Rattle은 Rust 방언(`#![dialect(Rust)]`, `.rs`)에서 계약 없이도 차용 검사기가 대부분의 메모리 안전 의무를 풀어 주게 하여, 기존 Rust 코드에서 점진적으로 들어오는 경로를 만든다.
6. **형식 모델이 실제 기계와 맞는지는 시험으로만 확인된다**. 증명은 x86와 Linux의 **모델**에서 끝난다. 모델이 실제 커널과 응용을 돌릴 만큼 완전하지 않으면 증명은 공허하고, 너무 단순하면 실제와의 괴리가 커진다. `x86-model/`은 Linux·GCC·Java JIT·nginx·Doom·Lean을 모델 위에서 실행해 이 간극을 시험한다.
7. **에이전트에게 증명 작업의 절차를 줘야 한다**. 저장소는 `skills/rattle`과 `skills/antt` 두 Agent Skills를 싣고, 열린 목표(open goal)를 하나씩 닫는 루프·"계약을 약화하거나 `proved = False`를 쓰지 말라"는 가드레일·문서 검색 규칙을 적어 둔다.

응답은 하나의 언어가 아니라 **네 층의 결합**이다. Rattle(계약이 붙은 시스템 언어) + AnTT(증명 체커) + 검증된 백엔드와 부트스트랩 + x86/Linux 형식 모델. 이 문서는 그 사슬이 어디까지 보증하고 어디서 신뢰로 바뀌는지를 중심으로 정리한다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 저장소 지형 — 네 폴더, 59,151파일, 약 685 MB

| 폴더 | 파일 수 | 크기 | 내용(README·폴더 README 기준) |
| :--- | ---: | ---: | :--- |
| `rattle/` | 33,727 | 210.4 MB | Rattle 언어: `compiler/` 21,603파일 144.6 MB, `tests/` 3,946파일 4.8 MB, `library/` 3,726파일 28.0 MB, `logic/` 2,148파일 18.7 MB(MIR 의미론·프로그램 논리), `examples/` 808파일 6.1 MB, `third_party/` 622파일, `reference/` 437파일, `bootstrap/` 254파일, `tools/` 134파일. `.rt` 8,002개 42.6 MB |
| `antt/` | 24,030 | 463.3 MB | AnTT: `mathlib/` 11,491파일 380.3 MB, `fixtures/` 8,124파일, `crates/` 1,740파일 51.3 MB(`antt-elab` 612, `antt` 343, `antt-matches` 206, `antt-tactics` 191, `antt-refiner` 90, `antt-core` 22 등 20개 크레이트), `port/` 633, `tools/` 605, `lib/` 302파일, `docs/` 229파일, `kernels/` 126, `bench/` 60. `.antt` 19,978개 352.5 MB, `.rs` 1,618개 53.1 MB |
| `x86-model/` | 1,384 | 11.1 MB | `x86`(명령어·메모리 순서·페이징·인터럽트·VM), `x86-user`(Linux 아래 프로세스), `x86-run`(실행기·Linux 부팅), `x86-examples`(Linux·Doom·GCC·nginx·Java·CPython·Lean·KVM 스크립트), `x86-demo`(검증된 식 언어 컴파일러). `.lean` 639개, `.antt` 633개 |
| `skills/` | 5 | 0.1 MB | `rattle/SKILL.md`(15,928 B) + `references/{errors,large,lemmas}.md`(11,836·3,397·12,692 B), `antt/SKILL.md`(15,793 B). 모두 Apache-2.0 |
| 루트 | 5 | 0.02 MB | `README.md`(11,658 B), `AGENTS.md`(642 B), `CLAUDE.md`(11 B), `LICENSE`, `NOTICE` |

### B. 검증 파이프라인 — 계약은 MIR 위 증명 의무가 된다

함수 하나에는 AnTT로 쓴 계약 `requires`와 `ensures`가 붙는다. 컴파일러는 그 함수를 MIR로 내린 뒤, 차용 검사기가 일상적인 의무를 풀고 나머지를 **목표(goal)** 로 남긴다. README의 `Vec::at` 예시는 경계 검사 없이 인덱싱하는데, 호출자가 범위 안을 증명하기 때문이다.

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

정식화하면 함수 `f`의 계약은 전제 `R_f`와 보장 `E_f`의 쌍이고, 컴파일러가 요구하는 것은 다음 하나다. AnTT는 `needs.f-needs`라는 레코드 타입을 만들고, 하나의 `if` 분기마다 필드를 하나씩 두어 증명을 "구조체 채우기"로 만든다.

$$
\mathrm{contract}(f) = (R_f, E_f), \qquad \mathrm{obligation}(f) = \forall x. \quad R_f(x) \to E_f(x, f(x))
$$

계약 조항은 다섯이다(가이드 표). 계약이 없는 함수는 무정의 동작이 없고 인자·정적 변수를 통한 IO만 하며, 패닉하거나 끝나지 않을 수 있다.

| 문법 | 의미 |
| :--- | :--- |
| 계약 없음 | 무정의 동작 없음, 인자·static을 통한 IO 외 없음, 패닉·비종료 가능 |
| `requires { P }` | 검증된 모든 호출자가 `P`를 증명해야 함. 런타임 검사 없음 |
| `ensures { Q }` | 함수가 반환하면 `Q` 성립(반환값은 `result`, `&mut`은 `x.old`/`x.new`, `&`은 `x.now`) |
| `#[never_panics]` | 패닉하지 않음 |
| `#[total]` | 패닉하지 않고, 스레드 기아가 없으면 종료. 시스템 호출이 막힐 수 있어 IO를 하지 않음 |
| `#[unconfined]` | 종료·임의 IO(`println!` 등) 허용. `main`이 출력을 쓰면 unconfined여야 함 |

**런타임 검사를 증명 의무로 바꾸는 연산자.** Rattle은 정수 오버플로와 경계 검사를 런타임에 하지 않는다. 대신 연산자마다 표를 대신할 의무가 생긴다.

| 작성 | 증명할 것 |
| :--- | :--- |
| `a + b`, `a - b`, `a * b`, `-a` | 오버플로하지 않음 |
| `a / b`, `a % b` | `b`가 0이 아니고 몫이 오버플로하지 않음 |
| `a << n`, `a >> n` | `n ≥ 0`이고 `a`의 비트 수보다 작음 |
| `a[i]` | `i`가 범위 안 |
| `&a[i..j]` | 범위가 유효하고, 문자열이면 문자 경계에 맞음 |
| `n as u8` | 수가 넣을 수 있는 범위(`#![targets("x86_64-linux")]`가 없으면 `usize`는 32비트일 수 있음) |
| `f32`/`f64` 산술 | 결과가 NaN이 아님(`mul_add`·`hypot` 같은 메서드는 예외) |

**타입 규율과 동시성.** 타입은 기본이 선형(linear)이고, 정확히 한 번 소비해야 한다. `Drop`을 파생하면 Rust처럼 affine이 되어 스코프 이탈 시 소멸자가 돌고, `Copy`는 자유롭게 복제된다. 패닉은 언와인딩 없이 `SIGILL`로 프로세스를 죽이고(스택 오버플로는 `SIGTRAP`), 소멸자는 돌지 않는다. 제네릭은 단형화가 선택 사항이라 런타임에 크기·메서드를 넘기는 Swift식 컴파일과 Rust식 특화 중 무엇이든 가능하며, 타입 중첩 깊이 기본 한도는 128(`--//bazel:max_type_depth`). `str`·`[T]`·`dyn Trait`은 타입이 아니고 `&[T]`·`Box<dyn Trait>` 같은 두 워드 구조체다. `Mutex<T, Leveled>`는 잠금에 숫자 레벨을 붙여 상위→하위 순서와 가드 해제를 증명하게 하며, 데드락 부재는 `main`이 `#[total]`일 때만(즉 IO가 없을 때만) 증명된다. `async`는 `&pin mut`로 폴링되고, `Simd<T, N>`(N은 64 이하 2의 거듭제곱)은 정수 레인이 감싸고 실수 레인은 NaN이 될 수 있다. `unsafe` 블록과 `asm fn` 인라인 어셈블리도 같은 논리로 검증 대상이다.

### C. AnTT — predicative Cartesian cubical type theory 위의 작은 커널

AnTT(발음 "ant")는 Agda·cooltt에서 가장 직접 영향을 받은 증명 보조기다. 핵심 성질은 README·`antt/docs/overview.md`에 적혀 있다.

- **타입 이론**: Π, n항 레코드(η 포함), prenex 레벨, `𝕀`·`𝔽` 위의 path와 extension type, `coe`·`hcom`·`com`, 계산하는 univalence, 정확한 `J`. indexed type과 higher inductive type을 지원하고, LEM·선택 같은 클래식 공리는 프로젝트 단위로 opt-in이다. `Bag` 예시는 순서를 바꾸는 path 생성자 `swap : x ∷ y ∷ xs ≡ y ∷ x ∷ xs` 위에서 `sum swap = add_left_comm ... i`로 계산이 맞아떨어짐을 보여 준다.
- **전술(tactics)은 항이다**: `rw`, `simp`, `omega`, `cc`, `grind`, `grind_qf`, `grw`, `search`, `first_of`가 증명이 필요한 자리에 서는 항이며, Lean처럼 변하는 목표 상태가 없다. `omega`와 `grind`는 `nat` 네이티브 확장이 필요하다.
- **불투명과 제어된 전개**: 정의는 기본 불투명이고, `unfolding`으로 명시할 때만 정규화기가 본다. Gratzer 등의 controlled unfolding을 써서 Lean의 `opaque`나 `@[irreducible]` 같은 애드혹을 피한다. 선언 단위 병렬 캐시는 피호출자의 전개 여부까지 키에 넣는다.
- **커널**: 주 커널(`kernels/judge`)이 `antt check`의 판정을 내고, Aeneas로 Lean에 옮긴 느린 커널(`kernels/proved`)이 `antt-core`에서 완성 파일을 다시 검사한다. 후자는 "공리 없는 정의 집합이 모델을 갖는다"는 미공개 정리를 동반하는데, 그 정리는 자기 규칙에 대한 것이고 AnTT 규칙 전체의 일관성을 말하지 않는다. 둘 다 **2026년 12월에 쓰였다**.

**신뢰 줄 수(저장소 자체 계수, `antt/docs/overview.md`, 2026-12-16 기준)**: 주 커널 17,238줄 + 항 전달 배선 8,233줄이 "이 항이 이 타입을 갖는다"는 판정의 신뢰 기반이고, 전체 코드는 501,743줄이다. 표준 라이브러리 `lib`은 146,871줄. "Rattle의 논리 52,000개 선언이 빈 캐시에서 8작업으로 1분 미만에 검사됐다"는 수치는 이전 미공개 판본 기준이라고 명시돼 있다.

**규모 주장.** AnTT는 거의 전체 Mathlib 번역을 16코어 콜드 런에서 약 6분에 검사한다(예비 수치). `antt/mathlib/README.md`는 Mathlib의 tactics·deprecated 이름 바깥 정리 **230,940개 중 88개를 뺀 전부**를 AnTT 라이브러리로 옮겼고, Dirichlet L-함수에 대한 기존 Lean 증명(Levent Alpöge, Claude 작성)을 번역해 **1.4 GB 증명 항**으로 AnTT에서 검사했다고 적는다(번역은 사용자 기기에서 생성; 16코어 약 10분, 26 GiB, 9 GB 디스크; Lean 증명 빌드 약 1시간). "새 수학은 아니며" 이 증명은 **동료평가 전**이다. 번역된 Mathlib 명제가 Lean의 명제와 같은 뜻이라는 보장은 없고(`antt/mathlib/TRUST.md`에 알려진 차이), GRH는 `lem`과 자체 선택 함수 두 공리에 의존한다.

### D. 신뢰 기반과 위협 모델 — "증명은 읽지 않아도 계약·정의는 읽어야 한다"

`rattle/docs/THREAT_MODEL.md`는 "신뢰 기반이 올바르면, 저자가 부주의하거나 지름길을 찾더라도 증명을 읽지 않고 프로그램을 신뢰할 수 있게 설계했다. 증명은 구멍을 품거나 자기 공리를 더할 수 없고, 명세는 `proofs/`에 의존할 수 없다"고 말한다. 대신 신뢰하는 것을 빠짐없이 나열한다.

| 신뢰 대상 | 이유 |
| :--- | :--- |
| AnTT 커널·엘라보레이터·캐시와의 인터페이스 | 커널과 엘라보레이터는 새것이고, "커널을 줄 단위로 읽은 사람은 아무도 없다" |
| 프런트엔드(소스→MIR·계약 읽기) | 증명은 MIR에 대한 것이라 프런트엔드 버그는 **다른 프로그램**을 검증하게 만든다 |
| 정의(명세) | MIR 의미론, 프로그램 논리 정의, 정리 문장(백엔드 정리 포함), 표준 라이브러리 계약(힙 오버플로·use-after-free·이중 해제를 배제) |
| 기계 모델 | x86·Linux 모델. Lean 판본은 시험되지만 실제 시스템과 같다는 증명은 없다 |
| 드라이버 | AnTT를 호출하고 답을 받아 실행 파일을 쓰는 코드 |
| `rattle` 실행 파일 | 백엔드 소스는 검증됐지만 실행 파일은 AnTT·musl을 정적 링크하고 검사 없이 빌드된다. 부트스트랩과 링크 라이브러리도 신뢰 |
| 빌드 | Bazel, 빌드 규칙, 캐시, SHA-256. 미리 검사된 증명을 받으면 그 생산자까지 신뢰 |

차용 검사기와 증명 생성기는 신뢰하지 않는다(AnTT가 출력을 검사). 위협 모델은 기계 가정도 나열한다: x86-64-v3 프로세서, Linux 6.18이 의도한 대로 동작, 디버거 없음, 다른 프로세스가 메모리·레지스터를 쓰지 않음, `/proc` 같은 특수 파일을 열지 않음, fd 0·1·2가 열린 채 시작, seccomp가 런타임 호출을 막지 않음, 허용된 신호만 받음. **런타임에 검사하는 것은 없다.**

**검증된 실행 파일의 보장**(신뢰 기반이 맞다는 전제): 모든 입력과 모든 스레드 스케줄에 대해 (1) 무정의 동작이 없고, (2) 계약이 말하면 패닉하지 않으며 `main` 계약을 만족하고, (3) `main`이 total이고 스레드 기아가 없고 Linux가 런타임 호출에 답하면 종료한다. 스택·힙·스레드 고갈로 중단될 수 있고, **백엔드 정리는 어느 호출에서든 스택 오버플로를 허용**하므로 스택을 넘기면 어떤 계약도 즉시 만족한다. 시간·메모리 사용량·부채널은 보증하지 않으며, IO 계약은 디스크에 남는 것이 아니라 시스템 호출을 기술한다.

**알려진 구멍(요약)**: 오래된 AnTT 캐시(허용 공리가 바뀐 뒤 옛 파일 재사용), 사용자 공리 안에서 AnTT가 채워 넣는 부분(전술·인스턴스·암시 인자·`unfold`)이 라이브러리 빌드 순서에 따라 공리의 뜻을 바꿀 수 있음, 빌드 중 파일 편집, 겉보기보다 약한 계약(`Some LIMIT` 패턴은 새 변수를 묶어 아무 `Some`이나 맞음), 링크되지 않은 라이브러리의 미증명 모듈. 프런트엔드에는 "조용히 잘못 컴파일하는" 알려진 버그가 있고, AI 에이전트 감사가 프런트엔드·외부 코드 지원·계약에서 수십 개 버그를 찾았다(일부 미해결, 목록에 없는 것도 있을 수 있음). 백엔드는 외부 코드 없는 프로그램에서 오컴파일이 발견되지 않았다.

### E. 부트스트랩 — AnTT가 Rattle 컴파일러를 낳고, 컴파일러가 자신을 네 번 다시 빌드한다

1. **AnTT 빌드**: Cargo가 AnTT를 만든다. 이 단계는 Rust 프로덕션 구현을 신뢰한다.
2. **첫 컴파일러**: AnTT가 **AnTT로 쓰인 작은 Rattle 컴파일러**(참조 프런트엔드 + 단순한 검증 백엔드)를 실행해 실제 컴파일러 소스를 컴파일한다.
3. **자기 호스팅**: 실제 컴파일러가 자신을 여러 번 다시 빌드하고, 마지막 두 O3 빌드가 **바이트 단위로 일치**해야 한다.
4. **재검사**: 최종 `rattle` 실행 파일은 AnTT·musl을 링크하고 검사 없이 빌드되므로 미검증이다. 백엔드 정리를 컴파일러 자신에게 검사시키지 않도록 `bootstrap/recheck/`가 AnTT만으로 백엔드 증명을 다시 검사한다.

### F. x86 형식 모델 — Linux가 모델 위에서 부팅한다

`x86-model/`은 x86 명령어 집합을 Intel·AMD 매뉴얼대로, 그리고 매뉴얼에서 벗어난 것으로 관측된 일부 칩 계열은 그 관측에 맞춰 특수화해 모델링한다. 메모리 모델은 x86-TSO다. `x86-user`는 그 위에 Linux 아래 프로세스(`UserMachine`)를 올리고, `x86-run`은 바이너리를 의미론 위에서 실행하며, `x86-demo`는 식 언어용 검증된 컴파일러다. 실행 예시와 소요 시간(README): nginx TLS 서버 3분, Linux 부팅+셸 5분, OpenJDK JIT 11분, GCC로 레이트레이서 컴파일·실행 14분, Doom 70프레임 15분, Linux 안의 VM에서 Linux 부팅 15분, CPython+NumPy 17분, x86-model 자신에 대한 증명을 Lean으로 실행 50분. 모델은 Claude의 집중 레드팀과 실제 하드웨어 퍼징을 거쳤지만, "실제 시스템이 모델대로 동작함은 시험된 것이지 증명된 것이 아니다." 실행기는 보안 샌드박스가 아니어서 신뢰할 수 없는 프로그램은 VM에서 돌리라고 경고한다.

### G. 검증 사례 — zlib, 레이트레이서, 식 언어 컴파일러, Mathlib, GRH

| 대상 | 무엇을 증명했나 | 공개된 성능·규모(대부분 예비 수치) | 주의 |
| :--- | :--- | :--- | :--- |
| **zlib**(`rattle/examples/zlib`, lean-zip 실험의 Rattle 판) | RFC 1950/1951 압축·해제. 약 500줄 참고 디코더(`twin`)를 명세로 사용. 3개 구현(lean-zip 번역·더 빠른 알고리즘·수제 인라인 AVX-512 어셈블리)이 **같은 정리**를 증명. 크레이트 `#![total]`이라 종료·무패닉도 증명 | README: "전체 파일 해제가 libdeflate보다 약 1.5배 빠름"(예비 벤치마크). 비교 대상은 lean-zip, zlib, zlib-ng, zlib-rs, miniz_oxide, libdeflate, ISA-L. **AMD EPYC 9R45(Zen 5) 한 프로세서에서 튜닝**, 튜닝에 쓰지 않은 공개 파일 42개로 홀드아웃 보고. 스트리밍·프리셋 사전 미지원 | "더 나은 zlib를 출시하려는 목적이 아니라 가능성을 보이는 것"이며, 결과는 단일 프로세서·일부 기능 한정 |
| **레이트레이서**(`rattle/examples/ray_tracer`) | 실수·부동소수점·SIMD·스레드까지 물리에서 출발해 렌더링 방정식으로 수렴함을 명세하고 구현이 산업용 레이트레이서와 경쟁함을 보임 | Embree 4.4 기반 C++ 경로 추적기와 비교: 수백만 구·상자가 있는 큰 장면에서 **0.9–1.0배 시간**(Embree는 AVX-512), 작은 장면 1.2–1.6배. BVH 구축만 4–5배 오래 걸림. 1280×720·12 vCPU Ice Lake·3회 이상 중앙값 | **예비**, 이전 컴파일러 판본 측정, **벤치마크는 저장소에 없음** |
| **식 언어 컴파일러**(`rattle/examples/exprc`) | 명세가 인터프리터 하나이고 정리가 한 줄: "Linux가 내놓은 바이트를 실행하면 인터프리터가 돌려준 값을 출력한다" | — | 교육·설명용 소형 사례 |
| **Mathlib 번역**(`antt/mathlib`) | Mathlib 정리 230,940개 중 88개 제외 전부를 AnTT로 옮겨 검사 | 16코어 콜드 런 약 6분(예비) | 번역된 명제가 Lean 명제와 동치임은 증명되지 않음 |
| **GRH**(`antt/mathlib`) | Alpöge+Claude의 기존 Lean 증명을 1.4 GB 증명 항으로 번역·검사 | 16코어 약 10분·26 GiB·9 GB(Lean 빌드 약 1시간 별도) | 새 수학 아님, **동료평가 전**, `lem`·선택 공리 의존, 번역·검사 스크립트 신뢰 |

### H. Agent Skills — 증명 루프를 절차로 고정

`skills/rattle/SKILL.md`는 "Rattle은 Rust처럼 보이지만 계약과 증명은 AnTT(Agda류)로 쓴다. 먼저 `rattle/docs/GUIDE.md`를 한 번 읽고(5,000 토큰), 긴 문서는 제목으로 찾고 통째로 읽지 말라"로 시작한다. 루프는 (1) 명세·코드·계약을 쓰고 `proofs/Lib.antt`에 기본 전술을 지정, (2) `bazel run //PACKAGE:NAME.dev -- --only PREFIX`로 작은 크레이트는 몇 초 만에 재검사, (3) 출력이 열린 목표마다 사용 가능한 사실과 붙여 넣을 텍스트를 주며 **이름을 추측하지 말고 복사**, (4) 모든 루프에 불변식을 먼저 주고, (5) 남은 목표가 참인지 사실에서 묻고 거짓이면 불변식이나 호출자의 `ensures`를 강화, (6) `bazel build` 종료 코드 0이면 끝. "보통 스무 번 이상 실행한다"고 예상하고, "계약을 약화하거나 `requires`를 강화하거나 `proved = False`·`unproved`·`axioms`를 쓰지 말라(요청받지 않았다면)"는 **가드레일**을 둔다. `skills/antt/SKILL.md`는 AnTT의 `antt-project.json`, `antt check --allow-holes`, `antt info`·`type`·`nf`·`fmt`, 종료 코드 0/1/2/3, 캐시를 신뢰하므로 남의 텍스트에는 `--no-cache`를 쓰라는 규칙을 담는다. 루트 `AGENTS.md`는 `.rt`를 쓰기 전 `skills/rattle`을, `.antt`를 쓰기 전 `skills/antt`를 읽으라며, 컴파일러를 소스에서 몇 시간 걸려 먼저 빌드할지 `rattle/build/rattle`이 있는지 확인하라고 안내한다.

### I. 설치·실행 커맨드

```bash
# 0) 준비: x86-64 Linux(AVX2), 16 GiB RAM, ~10 GB 디스크, gcc, Bazelisk(bazel), 네트워크
#    부트스트랩에는 rustup과 32 GiB RAM

# 1) AnTT 빌드(Rust 1.99 nightly, 약 15분·9 GiB)
cd antt
cargo build --release -p antt -p antt-core

# 2) Rattle 컴파일러 부트스트랩(12코어·32 GiB에서 4–6시간; 마지막 두 빌드 바이트 일치 확인)
cd ../rattle
rustup target add x86_64-unknown-linux-musl   # ../antt에서 실행
./bootstrap.sh                                 # 결과: build/rattle
./bootstrap.sh build/rattle                    # 기존 컴파일러로 재빌드(약 45분)

# 3) 검증된 프로그램 실행과 테스트
echo hello | bazel run //tests/programs/cat   # 입력을 복사하는 프로그램을 증명하고 실행
bazel test //tests/runner/stack:stack_test    # 크레이트의 #[test] 함수 실행
bazel test --define checked=off //...         # 테스트 + 논리·라이브러리·예제 증명(약 90분)
bazel test //compiler:proved //compiler:verdicts   # 컴파일러 자신의 증명(약 45분)

# 4) 증명 없이 빠르게 반복(보장 없음, 안전한 코드도 메모리를 망가뜨릴 수 있음)
bazel build --output_groups=code //library/{core,os,access,heap,global,alloc,std}
build/rattle build --unproved --crate-name bank --output build/bank \
    --library-crates core,os,access,heap,global,alloc,std \
    $(for c in core os access heap global alloc std; do echo $c=bazel-bin/library/$c/$c.rti; done) \
    bank=tests/first_programs/bank/src/main.rt,core,std
build/bank

# 5) AnTT 단독 사용
antt check src                                  # exit 0이면 구멍·오류 없음
antt check --allow-holes src/Foo.antt           # 작업 중 목표·오류 출력
antt info src/Foo.antt:12:7                     # 구멍 목표·이름 타입·정의 위치
ANTT_CACHE_DIR=$(mktemp -d) antt check src && antt-core --show NAME $ANTT_CACHE_DIR   # 느린 커널 재검사
```

크레이트는 `src/`(코드·계약, `.rt`/Rust 방언 `.rs`), `specs/`(계약이 쓰는 AnTT 정의), `proofs/`(증명), `lemmas/`(다른 크레이트가 가져오는 증명), `BUILD.bazel`로 나뉜다. 빌드가 곧 검증이고, 빌드 파일이 unproved로 표시하지 않은 모듈은 모두 증명이 통과해야 한다. `o3 = True`면 최적화 실행 파일을 낸다. 클래식 수학이 필요하면 `rattle_library(name = "shapes", axioms = ["Prim.Axiom.lem", "Prim.Axiom.ac"])`처럼 크레이트 단위로 공리를 허용하고, 그 크레이트에 의존하는 모든 크레이트가 같은 공리를 나열해야 한다. 검증 실행은 공리의 이름과 타입을 출력한다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 저장소 정량 요약(2026-12-24 12:xx KST `gh api`·트리 API 실측)

| 항목 | 값 |
| :--- | :--- |
| 스타 / 포크 / 워처 | 32,477 / 2,715 / 236 |
| 열린 이슈 / 릴리스 / 태그 | 695 / 0 / 0 |
| 생성 / 최근 push / 커밋 | 2026-12-17 15:10 UTC / 2026-12-17 18:59 UTC / **1개**("Initial release") |
| GitHub 기여자 | 1명(GitHub API 기준) |
| 라이선스 / 주 언어 | Apache-2.0 / Rust(저장소 언어 비중은 `.rt`·`.antt` 다수) |
| 파일 수(트리 API) / 크기 | 59,151개 / 약 685 MB |
| `.rt` 파일 / `.antt` 파일 / `.rs` 파일 / `.lean` 파일 | 8,002 / 41,355(세 폴더 합) / 1,618 / 689 |
| AnTT 신뢰 커널 + 배선 | 17,238줄 + 8,233줄(저장소 자체 계수, 전체 501,743줄) |
| AnTT `lib` 코드 줄 | 146,871줄 |
| Mathlib 번역 정리 | 230,940개 중 88개 제외 |
| GRH 증명 항 | 1.4 GB |
| Agent Skills | 2개(`rattle` 15,928 B + 참조 3편, `antt` 15,793 B) |

### B. 한 주(약 6.5일)의 성장 — 별 수와 이슈 수

생성(12-17 15:10 UTC)에서 이 조회(12-24 12:xx KST)까지 **약 6.5일**에 별 32,477개, 포크 2,715개, 이슈 695개가 열렸다. 같은 기간 커밋은 "Initial release" 하나이고 릴리스·태그는 없다. 별 수는 관심의 크기를, 이슈 수는 첫 주에 사람들이 빌드·이식·제한·문서 질문을 쏟아냈다는 것을 보여 준다(상위 이슈에 WSL 빌드 보고, Windows 빌드 부재, `rattle-json` 같은 외부 프로젝트, 크래시 보고가 보인다). **이 수치는 유지보수 활동이나 검증 성숙도의 지표가 아니다** — 오히려 저장소가 스스로 "유지보수하지 않고 기여를 받지 않는다"고 못 박은 상태다.

### C. AnTT가 스스로 공개한 다른 시스템과의 비교(저장소 자체 보고)

`antt/docs/overview.md`의 "Beside other systems" 표는 프로젝트마다 표기를 달리하므로 **순위가 아니라고** 단서한다. 인용하면 다음과 같다.

| 시스템 | 시작 | 커널 / 전체(코드 줄) | 공개된 건전성 기록(자체 보고) | 재검사 수단 |
| :--- | :--- | :--- | :--- | :--- |
| **AnTT** | 2026 | 17,238 / 501,743 | 8월 31일 이후 "거짓 문장이 검사된" 사례 31건(주 커널 4건 중 ⊥ 증명 2건은 코어 텍스트, 2건은 32비트 래핑·수십 GiB; 구 커널 1; 엘라보레이터 5; 캐시 경유 21), 열린 것 8건. "잘못된 yes" 591건은 하한 | 자기 규칙에 대해 일관성을 증명한 커널(증명 미공개) |
| Lean | 2013 | 5,850(런타임 포함 20,000) / 219,000 | 2026년 8·9월 릴리스에 이름이 붙은 건전성 수정 8건 | 다른 체커 25개, Mathlib 경유 14개, 증명 동반 2개 |
| Agda | 1999 | 커널 없음, 타입 체커 52,925 / 104,000 | 2.9.0에서 닫은 일관성 이슈 21건 | 사용 중인 것 없음 |
| Verus | 2021 | 커널 없음, 115,471(Z3·rustc 포함) | `soundness` 라벨 이슈 97건 이상 | 찾지 못함 |

같은 문서는 반대 근거도 적는다. "AnTT는 세 달 됐고 두 커널과 엘라보레이터 코어는 며칠 됐다. 주 커널 말고는 독립적으로 쓰인 체커가 없고, 한 모델 계열이 쓰고 공격했으며 외부 감사는 없다. 캐시가 가장 약하고, V·합성 타입 규칙의 결정 가능성·정규성, 빈 타입에서의 η, 부분들의 결합은 발표된 정리 밖이라 전체의 일관성을 말하는 정리는 없다." 이 자기 비판을 함께 읽어야 표가 공정해진다.

### D. 검증 사례별 주장과 검증 수준

| 주장 | 출처 | 검증 수준 |
| :--- | :--- | :--- |
| "검증된 zlib가 libdeflate보다 약 1.5배 빠름" | 루트 README | **예비**, Zen 5 단일 프로세서 튜닝, 홀드아웃 42파일, 스트리밍·사전 미지원. 저장소의 벤치마크 스크립트로 재현 가능 |
| "레이트레이서가 Embree와 경쟁" | 루트 README·`examples/ray_tracer/README.md` | **예비**, 이전 컴파일러 판본, 벤치마크 저장소 밖 |
| "Mathlib 230,940개 정리 중 88개 제외 검사" | `antt/mathlib/README.md` | 번역 명제와 Lean 명제의 동치는 미증명 |
| "GRH Lean 증명을 1.4 GB AnTT 항으로 검사" | `antt/mathlib/README.md` | 동료평가 전, 두 공리 의존, 번역·스크립트 신뢰 |
| "Linux가 모델 위에서 4개 프로세서로 부팅" | `x86-model/README.md` | 모델과 실제 동작의 일치는 시험, 증명 아님 |
| "AnTT가 Mathlib을 16코어 6분에 검사" | `antt/README.md` | 예비 |
| "디버그 빌드가 Rust보다 10배 빠름, 증분 편집→바이너리 100 ms 미만" | 루트 README의 **목표** | 목표 서술이며 측정치 제시 없음 |

### E. 기존 연구와의 관계(저장소가 밝힌 계보)

Rattle·AnTT는 수십 년의 프로그래밍 언어 연구 위에 서 있다고 공개한다. 언어·타입·MIR·표준 라이브러리는 Rust를 따르고 차용 검사기는 Polonius, pinning은 withoutboats의 Pinned Places(2024)를 따른다. 프로그램 논리는 Iris(Jung et al., JFP 2018), RustBelt(POPL 2018), RustBelt Meets Relaxed Memory(POPL 2020), RustHornBelt(PLDI 2022), RefinedRust(PLDI 2024)와 후속(OOPSLA 2026), Nola(PLDI 2025)를 토대로 한다. MIR 의미론은 MiniRust, Miri(POPL 2026), Interaction Trees(POPL 2020), Choice Trees(POPL 2023), VIP(POPL 2022)를, 종료·데드락 자유는 Deadlock-Free Channels and Locks(ESOP 2010), Modular Termination Verification(ECOOP 2015), Ghost Signals(CAV 2021)를, 검증 컴파일은 CompCert(CACM 2009), Concurrent CompCert, Sequential Reasoning for Optimizing Compilers under Weak Memory Concurrency(PLDI 2022)를, 타입 이론은 Cartesian cubical type theory(Angiuli et al., MSCS 2021)와 HIT(Cavallo et al., POPL 2019), cooltt·redtt·Agda·cctt·smalltt를 따른다. 프로세서 모델은 Intel·AMD 매뉴얼과 Stratified Synthesis(PLDI 2016)식 합성, x86-TSO(Sewell et al., CACM 2010)에 기댄다.

이 계보에서 Rattle의 차별점은 새 논리가 아니라 **결합과 표면**이다. (1) 표면 언어부터 실행 파일까지 한 저장소에서 내려가고, (2) 차용 검사기 출력을 미신뢰로 두고 별도 증명 체커가 다시 검사하며, (3) 컴파일러 자체를 자기 언어로 쓰고 AnTT로 부트스트랩해 4회 자기 재빌드의 바이트 일치를 요구하고, (4) Mathlib·GRH 같은 기존 Lean 자산을 번역해 체커의 확장성을 보이고, (5) 증명 보조기 자체를 에이전트 작성 코드에 맞춰 설계하며, (6) 두 Agent Skills로 에이전트의 증명 루프를 문서화한다. Verus·Creusot·Kani 같은 Rust 검증 도구나 Lean 4·Coq·Isabelle 같은 범용 보조기, CompCert식 검증 컴파일러와 겹치는 지점이 많지만, **한 저장소에서 네 층을 모두 공개했다는 점**과 **trusted 프런트엔드를 명시한 채 공격 기록과 known holes를 함께 공개한다는 점**이 구별된다.

---

## 4. 한계점 및 실패 모드 (Limitations & Trade-offs)

1. **연구 프리뷰, 유지보수·기여 미개방, 보안 감사 없음**. 루트와 AnTT README 첫머리가 "Research preview. Not maintained and not accepting contributions."이고, 루트 README는 "Rattle은 보안 감사되지 않았으므로 신뢰할 수 없거나 악의적인 코드의 배포·검증에 쓰면 안 된다"고 경고한다. 커밋 1개·릴리스 0·태그 0이며, 첫 주에 695개 이슈가 열렸지만 유지보수를 약속하지 않는다. 실사용·운영 채택 대상이 아니라 연구·평가 대상으로 읽어야 한다.
2. **프런트엔드가 신뢰 기반이다**. 표면 언어의 의미론이 정의돼 있지 않아 소스→MIR 컴파일러를 신뢰한다. 위협 모델은 프런트엔드가 "일부 프로그램을 조용히 잘못 컴파일한다"고 적고, 감사가 프런트엔드·외부 코드·계약에서 수십 개 버그를 찾았으며 일부는 아직 열려 있다. 증명은 **당신이 읽은 소스가 아니라 프런트엔드가 만든 MIR**에 대한 것이다.
3. **커널·캐시·공리의 구멍**. 주 커널과 엘라보레이터 코어는 2026년 12월에 쓰였고 "줄 단위로 읽은 사람은 없다". AnTT 스스로 8월 31일 이후 거짓 문장이 검사된 사례 31건(열린 것 8건), 캐시가 낡은 yes를 준 84건(열린 것 21건)을 공개한다. 위협 모델의 알려진 구멍(낡은 캐시, 사용자 공리 내부의 암시적 채움, 빌드 중 편집, 겉보기보다 약한 계약, 링크 안 된 라이브러리)은 문서로 막을 수 있지만 기계적으로 막히지 않는다. `lem`·`ac`의 일관성은 "기대하지만 증명되지 않았다."
4. **x86/Linux 모델은 시험된 것이지 증명된 것이 아니다**. 증명은 형식 모델에서 끝나고, 모델과 실제 시스템의 일치는 시험·퍼징으로만 뒷받침된다. 모델은 드문 실행을 놓친다고 인정되며, 가정(디버거 없음, `/proc` 미사용, fd 0–2 열림, seccomp 없음, 정해진 신호만)은 런타임에 검사되지 않고 프로그램 자신이 깨뜨릴 수 있다.
5. **자원 고갈은 계약으로 막히지 않는다**. 백엔드 정리가 어느 호출에서든 스택 오버플로를 허용하므로 스택 오버플로는 어떤 계약도 즉시 만족한다. 힙은 표준 라이브러리 계약으로 배제되지만 스택·스레드 고갈은 남고, "진행함을 알려면 여전히 실행해 봐야 한다." 종료 보장은 total·스레드 기아 없음·시스템 호출 응답에 조건부다. 시간·메모리·타이밍·부채널 속성은 보증하지 않는다.
6. **좁은 대상**. **x86-64 Linux, glibc 없음**만 지원하고, `static mut`, `union`, `repr(packed)`, 열거형 `repr(C)`, `asm!`, `core::arch`, `include_bytes!`, 절차적 매크로, 빌드 스크립트, 패키지 관리자가 없다. 표준 라이브러리는 일반 타입 대부분을 갖췄지만 드문 메서드가 없고 프로세스를 시작하지 못하며 `os::linux`는 일부 시스템 호출만( `mmap`·`io_uring` 없음). 대부분의 라이브러리 모듈은 안전을 증명했지만 기능 계약은 아직 없는 것이 많다. 제네릭 타입의 컴파일 타임 검사가 완전하지 않아 검증된 프로그램에서도 너무 큰 타입·깊은 중첩·자기 포함 타입이 런타임 중단을 일으킬 수 있다.
7. **증명 자동화의 빈틈**. 컴파일러는 일부 안전한 코드의 증명을 생성하지 못하고, 일부 타당한 함수에서는 검사되지 않는 증명을 낸다. 큰 함수·크레이트는 AnTT의 단계 한도를 넘을 수 있다. 원시 포인터와 일부 안전 코드는 분리 논리 수기 증명(`BY_HAND.md`)이 필요하다.
8. **외부 코드(FFI)의 공리**. C 호출은 선언한 계약을 공리로 받아들이고, **하나의 거짓 공리가 메모리 안전을 포함한 모든 보장을 무효화**한다. 외부 코드가 있는 프로그램은 MIR까지만 검증되며 링커·libc·실행 파일의 나머지를 신뢰한다.
9. **비용**. 컴파일러 부트스트랩 4–6시간(12코어·32 GiB), 재빌드 45분, 테스트 90분·45분(32 GiB·100 GB), 빌드에 Bazel 모노레포 전제. "Rust보다 10배 빠른 디버그 빌드"·"100 ms 증분"은 목표 서술이고 측정 표는 없다. 패키지 레지스트리가 없어 기존 Rust 크레이트 그래프에 점진적으로 넣는 일도 열린 문제다.
10. **성능·수학 주장의 조건부성**. zlib 1.5배는 Zen 5 단일 CPU·튜닝 데이터·기능 일부 제외 조건의 예비 벤치마크이고, 레이트레이서 수치는 이전 컴파일러 판본이며 벤치마크가 저장소에 없다. Mathlib 번역은 명제의 의미 동치가 증명되지 않았고, GRH는 동료평가 전이며 `lem`·선택 공리 두 개에 의존하며, 번역기와 검사 스크립트도 신뢰 대상이다. 이 문서의 수치 대부분은 저장소 README·`docs/overview.md`의 **자체 보고**이고, 필자는 컴파일러를 빌드·실행해 재측정하지 않았다(빌드에 4–6시간·32 GiB가 필요).
11. **라이선스·제3자 자산**. Apache-2.0이지만 `third_party/`와 각 `NOTICE`에 Lean Mathlib·Intel XED·Lean 4·Cephes·Linux·SplitMix64 등 제3자 고지가 다수 있고, `antt/mathlib` 번역물은 Mathlib의 라이선스·출처를 따른다. 내용물을 재배포·재사용할 때는 루트 `NOTICE`와 각 폴더 `NOTICE`·`LICENSE`를 함께 확인해야 한다.

---

## 5. 연구 및 실무 활용 포인트 (Research Impact)

- **"명제·정의 표면은 사람이, 증명 질량은 기계가"라는 검토 단위**. THREAT_MODEL은 검증된 프로그램을 신뢰하기 위해 읽어야 하는 것을 계약·`specs/`·그것이 가져오는 정의·Bazel 파일로 좁힌다. `Bazel build`가 통과하면 증명은 읽지 않아도 된다는 계약은, AI가 코드와 증명을 대량 생산하는 환경에서 **사람 검토의 대상과 분량을 규정하는 문서화된 규약**으로 이식할 수 있다.
- **프런트엔드를 trusted로 두고 끝까지 내려가는 비대칭 설계**. 표면 의미론이 없을 때 무엇을 신뢰하고 무엇을 증명할지 나눠 적고, 차용 검사기·증명 생성기를 미신뢰로 두며, 컴파일러 자체의 부트스트랩과 재빌드 바이트 일치를 요구하는 구성은 "LLM이 쓴 코드를 어디까지 믿을 것인가"를 설계할 때 참고할 수 있는 신뢰 기반 분해의 사례다.
- **에이전트용 증명 보조기 설계**. 예측 가능한 추론·인스턴스 해소, 기본 불투명, 선언 단위 병렬 캐시, 변하는 목표 상태 없는 항 전술, 열린 목표마다 사실과 붙여 넣을 텍스트를 출력하는 진단은 에이전트가 긴 증명을 조금씩 닫게 만드는 인터페이스 설계다. 두 Agent Skills의 "계약 약화·`proved = False` 금지" 가드레일과 `bazel run //PACKAGE:NAME.dev`의 빠른 검사 루프는 다른 형식 도구의 스킬 문서에 곧바로 참고할 형태다.
- **건전성 기록을 공개하는 연구 문화**. 커널·엘라보레이터·캐시·전술 층별로 "잘못된 yes"를 계수하고, 열린 것과 외부 감사 부재, 다른 시스템과의 비교가 순위가 아님을 함께 적는 방식은 형식 도구의 주장을 읽는 기준을 제공한다. 새 체커·정리 프루버를 평가할 때 "커널 줄 수, 신뢰 기반, 공개된 반례 이력, 재검사 수단"을 묻는 체크리스트로 쓸 수 있다.
- **검증된 코드의 성능 가능성**. zlib(같은 정리를 증명하는 3개 구현, 인라인 AVX-512까지 검증)과 레이트레이서는 "검증된 코드는 느리다"는 통념에 대한 예비 반례다. 단, 조건(프로세서 1종 튜닝, 기능 일부 제외, 이전 컴파일러)을 함께 읽어야 하며, 이 수치를 인용할 때는 **예비 수치**임을 밝혀야 한다.
- **실무 진입점**. (1) 먼저 `docs/THREAT_MODEL.md`와 `rattle/README.md`의 "Limitations"를 읽어 보장 범위를 확인하고, (2) Rust 방언으로 안전한 코드부터 통과시켜 차용 검사기가 자동으로 푸는 범위를 보고, (3) `#[total]`·`ensures`로 기능 계약을 더하며, (4) `skills/rattle`과 `skills/antt`를 에이전트에 주고 `.dev` 루프를 돌린다. 운영 코드가 아니라 학습·연구·내부 평가에만 쓰고, 외부 코드가 들어가는 순간 그 계약이 공리가 됨을 기억해야 한다.
- **연구·교육 활용**. MIR 의미론·프로그램 논리·검증 컴파일·x86-TSO·큐비컬 타입 이론·대규모 Mathlib 번역·GRH 번역이 한 저장소에 공개돼 있어, 형식 방법·프로그래밍 언어·신뢰할 수 있는 AI 코드 생성 강의의 사례 연구로 쓸 만하다. 다만 모든 수치와 보장은 2026-12-24 조회 시점의 `main` 스냅숏(단일 커밋 `3237c14`)이며, 저장소가 유지보수되지 않으므로 인용 시 조회 날짜와 "research preview" 상태를 함께 적어야 한다.
