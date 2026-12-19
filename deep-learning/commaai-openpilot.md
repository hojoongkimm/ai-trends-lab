# 🚗 openpilot: 오픈소스 주행보조 운영체제 v1.0 — 880M 월드 모델 주행 정책, acados SQP-RTI 종방향 MPC, 44개 프로세스와 335개 차종

- **Repository**: [commaai/openpilot](https://github.com/commaai/openpilot)
- **Stars**: ⭐ 65,862 (forks 11,619, watchers 1,327, open issues 231, created 2016-11-24 01:33 UTC, last push 2026-12-18 19:55 UTC, 기본 브랜치 `master`, 최근 커밋 `7b463c9` "Impala model (#39613)"(2026-12-17), 릴리스 `v1.0`(2026-12-15)·`v0.11.2`(2026-10-23)·`v0.11.1`(2026-06-05)·`v0.11.0`(2026-03-17)·`v0.10.3`(2025-12-21)·`v0.10.2`(2025-11-19), GitHub 언어 Python. 트리 1,222개 파일(`.py` 525, `.h` 119, `.cc` 117), 기여자 757명(익명 포함 집계), 서브모듈 6개).
- **Category**: `Deep Learning` / Open-source ADAS & Robotics OS (World-Model Driving Policy, Model-Based Controls, Safety Architecture)
- **Project**: comma.ai. 하드웨어는 comma four(브랜치 `release-mici`), comma 3X(`release-tizi`), 외부 GPU를 붙인 chestnut(`nightly-chestnut`)이며, 차량 하네스와 함께 설치한다. 지원 차종은 `docs/CARS.md`에 **335종**(32개 제조사, README 표기는 325종 이상)이 표로 자동 생성된다.
- **License / Runtime**: **MIT**(일부 컴포넌트는 별도 라이선스). Python `>=3.12.3, <3.13`, SCons 빌드, 의존성은 `pycapnp==2.1.0`, `numpy >=2.0`, `comma-deps-*`(acados·ffmpeg·zstd·json11·raylib·arm-none-eabi 툴체인 등)로 축소 지향. 서브모듈 `panda`(CAN·안전), `opendbc`(차종 포트·안전 코드), `msgq`(IPC), `rednose`(칼만 필터), `teleoprtc`, `tinygrad`(모델 런타임).
- **Key Themes**: v1.0 **Autospeed**(빨간불 정지·초록불 출발, 커브 감속, 주변 차량 흐름에 맞춘 속도, 설정 속도는 상한), 880M 파라미터 big driving model과 외부 GPU, CVPR 논문 "Learning to Drive from a World Model"의 E2E 주행 정책, acados `SQP_RTI` 종방향 MPC(N=12, 10 s 이차 시간 격자, 상태 x·v·a, 제어 저크 j), `selfdrived` 상태 기계(soft disable 3 s), 운전자 모니터링(얼굴·시선·전화·졸음 임계와 1/5/15/30분 락아웃), ISO 26262 관행과 panda C 안전 코드, 44개 프로세스의 capnp 메시지 그래프

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

Level 2 주행보조(ACC + ALC)는 인식 모델 하나로 끝나는 문제가 아니다. 카메라·IMU·GPS·CAN을 20–100 Hz로 읽어 차량 상태를 추정하고, 도로·차선·선행차를 추론해 궤적과 가감속을 계획하고, 그 명령을 차종별 CAN 버스로 내보내되 액추에이터 한계와 운전자 개입 규칙을 지키는 **실시간 운영체제**가 필요하다. openpilot은 2016년부터 이 전체 스택을 MIT로 공개해 왔고, 2026-12-15 `v1.0`에 도달했다.

1. **차종 다형성**. 제조사마다 조향·가속·브레이크 신호의 CAN 주소와 물리 단위, 차선 유지 지원 조건이 다르다. 335개 차종을 지원하려면 차종별 인터페이스·안전 테스트·하네스 부품 목록을 기계가 읽을 형태로 유지해야 한다(`docs/CARS.md`는 `CARS_template.md`에서 자동 생성, `opendbc`의 `opendbc/safety/tests`가 차종별 소프트웨어 인 더 루프 안전 테스트).
2. **임베디드 추론 예산**. 주행 정책이 커지면서(0.11.2의 big model 880M 파라미터) 차량 기기에 올릴 런타임이 문제가 된다. openpilot은 `tinygrad`와 `.pkl` 직렬화 모델(`big_driving_tinygrad.pkl`, warp 해상도 1344×760·1928×1208 변형)을 쓰고, 외부 GPU(chestnut)로 큰 모델을 돌리는 경로를 추가했다.
3. **제어 제약과 승차감**. 급격한 궤적 변화는 운전자가 되받을 시간을 뺏는다. 안전 요구사항은 "운전자가 브레이크·취소로 언제든 즉시 개입할 수 있어야 한다"와 "액추에이터는 합리적 한계 안에서만 움직여야 한다" 두 가지로 요약된다(ISO 11270·15622 관행, 횡방향은 최대 작동 0.9초에 1 m 편차 수준).
4. **학습 기반 정책의 검증**. 데이터로 학습한 주행 정책은 행동 분포가 바뀌면 실패한다. comma는 월드 모델(CVPR "Learning to Drive from a World Model", v0.10.0)과 학습된 시뮬레이터(v0.11.0)로 정책을 학습하고, 공개 저장소에서는 **프로세스 리플레이**(`process_replay`)로 과거 로그를 재생해 제어 스택의 출력 차이를 CI에서 비교한다.

v1.0의 핵심 변화는 **Autospeed**다. 기존 "Experimental mode"로 베타였던 장면 기반 속도 결정이 정식 기능이 되어 항상 켜지고, 운전자가 정한 설정 속도는 초과하지 않는 상한으로 취급된다. 함께 운전 성격(personality)이 더 뚜렷하게 재조정됐고, 항상 켜진 졸음 감지(always-on sleep detection)와 comma four UI 개선, 루마니아어 번역이 들어갔다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 프로세스 그래프 — 44개 프로세스, capnp 메시지와 Vision IPC

`openpilot/system/manager/process_config.py`는 44개 프로세스 정의(`PythonProcess`·`NativeProcess`·`DaemonProcess`)를 조건 함수와 함께 선언한다. 대표 프로세스는 다음과 같다.

| 계층 | 프로세스 | 역할 |
| :--- | :--- | :--- |
| 센서·로그 | `camerad`, `sensord`, `loggerd`, `encoderd`, `micd`, `timed`, `ubloxd`/`qcomgpsd` | 도로·운전자 카메라, IMU·GPS, 인코딩·로깅, 시각 동기 |
| 인지·상태 추정 | `modeld`, `dmonitoringmodeld`, `calibrationd`, `locationd`, `torqued`, `paramsd`, `lagd`, `radard` | 20 Hz 주행 모델, 운전자 모니터링 모델, 카메라 캘리브레이션, 차량 칼만필터(`car_kf`·`pose_kf`), 조향 토크·파라미터·지연 학습, 레이더 |
| 계획·제어 | `plannerd`, `controlsd`, `selfdrived`, `maneuversd`, `lateral_maneuversd` | 종방향 계획(MPC), 횡방향·종방향 제어, 상태 기계·알림, 기동 |
| 차량 경계 | `card`, `pandad`, `_pandad`, `hardwared` | `opendbc` 차량 인터페이스, panda 펌웨어·안전, 하드웨어 감시 |
| UI·연결 | `ui`, `soundd`, `navd`, `mapsd`, `webrtcd`, `uploader`, `updated`, `athenad` | HUD·설정 UI, 알림음, 내비게이션, 원격·업로드·업데이트 |

프로세스 간 통신은 `cereal` capnp 스키마와 `msgq` 공유 메모리 IPC, 카메라 프레임은 `VisionIpcClient`·`VisionBuf`(visionipc)로 흐른다. `modeld`는 `SERVICE_LIST`에서 `modelV2`·`driverMonitoringState` 등을 구독한다.

### B. 주행 모델 출력의 시간 격자와 정식화

`selfdrive/modeld/constants.py`는 모델 출력을 33개 시간 인덱스로 정의한다. 인덱스 함수는 이차다.

$$
t_j = T_{\max} \left( \frac{j}{N} \right)^2, \qquad T_{\max} = 10\text{ s}, \quad N = 32, \quad j = 0, \dots, 32
$$

$$
x_j = X_{\max} \left( \frac{j}{N} \right)^2, \qquad X_{\max} = 192\text{ m}
$$

즉 가까운 시점은 촘촘하고 먼 시점은 넓게 샘플링한다. 모델은 20 Hz(`MODEL_RUN_FREQ = 20`)로 돌며, 계획 출력 `plan`은 15차원(위치 3, 속도 3, 가속도 3, 오일러 각 3, 각속도 3), 차선 4개·도로 가장자리 2개, 선행차 4차원, 의도(desire) 8차원, 메타 출력(2·4·6·8·10초 뒤 가스·브레이크 해제, 조향 오버라이드, 하드 브레이크 확률, 가스·브레이크 압력, 좌우 방향지시등)을 포함한다. 전방 충돌 경고는 5 m/s² 임계 `[.05, .05, .15, .15, .15]`와 3 m/s² 임계 `[.7, .7]` 확률로 판정한다.

모델 출력에서 제어 명령을 뽑는 경로는 두 가지다.

$$
\kappa_{\text{des}} = \frac{a_{\text{lat,model}}}{\max(2.5, v_{\text{ego}})^2} \quad (\text{action 출력이 있을 때}), \qquad \kappa_{\text{des}} = \kappa_{t + \Delta t_{\text{lat}}}\left( \dot{\psi}, v_{\text{ego}} \right) \quad (\text{plan에서 곡률 계산})
$$

종방향 목표 가속도는 계획의 속도·가속도 궤적에서 `get_accel_from_plan`으로 뽑고 0.3 s 저역 평활(`LONG_SMOOTH_SECONDS = 0.3`), 횡방향 곡률은 `LAT_SMOOTH_SECONDS = 0.0`, 최소 횡방향 제어 속도 `MIN_LAT_CONTROL_SPEED = 0.3` m/s를 적용한다. 정지 판정은 `should_stop(v_ego, desired_accel)`이 맡는다.

### C. 종방향 MPC — acados `SQP_RTI`, 12개 노트·10초 이차 격자

`selfdrive/controls/lib/longitudinal_mpc_lib/long_mpc.py`는 상태 $\mathbf{x} = (x_{\text{ego}}, v_{\text{ego}}, a_{\text{ego}})$, 제어 $u = j_{\text{ego}}$(저크)인 이산 최적 제어를 acados로 푼다.

$$
\frac{d x_{\text{ego}}}{dt} = v_{\text{ego}}, \qquad \frac{d v_{\text{ego}}}{dt} = a_{\text{ego}}, \qquad \frac{d a_{\text{ego}}}{dt} = j_{\text{ego}}
$$

$$
\min_{X_{0:N}, U_{0:N-1}} \sum_{k=0}^{N-1} \ell(x_k, u_k, p) \quad \text{s.t.} \quad x_{k+1} = f(x_k, u_k), \quad a_{\min} \le a_k \le a_{\max}, \quad x_k \le x_{\text{obst}} - d_{\text{safe}}(v_k)
$$

- **표기**: 상태 $x_k = (x_{\text{ego}}, v_{\text{ego}}, a_{\text{ego}})$, 제어 $u_k = j_{\text{ego}}$, 파라미터 벡터 $p$.
- **격자**: $N = 12$, $T_{\max} = 10$ s, 노트 시각 $T_i = 10 (i/12)^2$. 파라미터 6개($a_{\min}, a_{\max}, x_{\text{obstacle}}, a_{\text{prev}}, t_{\text{follow}}, \alpha_{\text{danger}}$), 비용 항 5개+1, 구속 4개, 솔버 `SQP_RTI`, 전방충돌경고 인덱스는 5초 미만 구간.
- **비용 가중**: 저크 $J_{\text{ego}} = 5$, 장애물 근접 $X_{\text{ego,obstacle}} = 3$, 가속도 변화 $A_{\text{change}} = 200$, 위험 구역 $100$, 한계 항 $10^6$, 충돌 거리 $0.25$, 선행차 위험 계수 $0.75$.
- **안전 거리**: 편안 제동 $a_{\text{comfort}} = 2.5\ \text{m/s}^2$, 정지 거리 오프셋 $d_0 = 6.0$ m,
- **차간 시간**: relaxed·standard $t_{\text{follow}} = 1.45$ s, aggressive $1.25$ s. 저크 계수는 aggressive에서 0.5배. 정지한 선행차의 "등가 거리"는 $v_{\text{lead}}^2 / (2 a_{\text{comfort}})$.
- **모델·레이더 융합**: 레이더 잔차 감쇠 시간상수 2.0 s(가중치 $e^{-T_i / 2.0}$), 모델 선행차 가속 클립 2.0 m/s², 폴백 2.5–3.5 m.

$$
d_{\text{safe}}(v) = \frac{v^2}{2 a_{\text{comfort}}} + t_{\text{follow}} v + d_0
$$

### D. 횡방향 제어와 상태 추정

`latcontrol_torque`, `latcontrol_curvature`, `latcontrol_angle`, `latcontrol_pid` 네 가지 횡방향 제어기 중 차량 특성에 맞는 것을 쓴다. 토크 제어기는 `torqued`가 학습한 조향 토크 특성과 `lagd`가 학습한 조향 지연을 입력으로 받는다. `locationd`는 `car_kf`(속도·요레이트)와 `pose_kf`(자세) 칼만 필터를 돌리고, `calibrationd`는 도로 카메라의 피치·요를 추정한다. `paramsd`는 차량 파라미터를, `radard`는 레이더 트랙을 모델 선행차와 융합한다.

### E. `selfdrived` 상태 기계 — 3초 soft disable과 오버라이드

`selfdrive/selfdrived/state.py`의 상태는 `disabled`, `preEnabled`, `enabled`, `softDisabling`, `overriding` 다섯 개다. `SOFT_DISABLE_TIME = 3`초(제어 주기 `DT_CTRL` 기준 카운트), `active` 상태는 `enabled`·`softDisabling`·`overriding`이며, `enabled` 판정은 `preEnabled`까지 포함한다.

| 현재 상태 | 사건 | 다음 상태 |
| :--- | :--- | :--- |
| 비활성(idle) 아닌 모든 상태 | `IMMEDIATE_DISABLE` 또는 `USER_DISABLE` | `disabled`(우선순위 최상) |
| `enabled` | `SOFT_DISABLE` | `softDisabling`, 타이머 $\lfloor 3 / \Delta t_{\text{ctrl}} \rfloor$ |
| `enabled` | `OVERRIDE_LATERAL` 또는 `OVERRIDE_LONGITUDINAL` | `overriding` |
| `softDisabling` | `SOFT_DISABLE` 소멸 | `enabled` |
| `softDisabling` | 타이머 ≤ 0 | `disabled` |
| `preEnabled` | `PRE_ENABLE` 소멸 | `enabled` |
| `overriding` | 오버라이드 소멸 | `enabled` |
| `overriding` | `SOFT_DISABLE` | `softDisabling` |
| `disabled` | `ENABLE`이고 `NO_ENTRY` 아님 | `preEnabled`(PRE_ENABLE 있으면) 또는 `overriding`/`enabled` |

알림은 `alertmanager`와 `events.py`가 관리하고, `selfdrived`는 활성 상태에서 `WARNING` 이벤트를 계속 발행한다.

### F. 운전자 모니터링 — 임계값·타임아웃·락아웃

`selfdrive/monitoring/policy.py`의 `DRIVER_MONITOR_SETTINGS`는 EU 규정 문서를 참조해 임계값을 상수로 둔다.

| 항목 | 값 |
| :--- | :--- |
| 경고 시작 속도 | 2.8 m/s(10 km/h) |
| 핸들 터치 정책 알림 타임아웃 | 5 s / 15 s / 25 s (1·2·3단계) |
| 비전 정책 알림 타임아웃 | 5 s / 8 s / 13 s |
| 무응답 타임아웃 | 5 s |
| 락아웃 시간 | 1·5·15·30분 (`_LOCKOUT_TIMES`), 최대 알림3 도달 2회·무응답 1회 |
| 점수 임계값 | 얼굴 0.7, 눈 0.65, 안경 0.9, 눈 깜빡임 0.865, 전화 0.5, 졸음 0.5 |
| 자세 임계값 | 피치 0.3133(완화 0.3237), 요 0.4020(완화 0.5042), 조향 연동 요 오프셋 최대 0.3927 rad |

v1.0은 졸음 감지를 "always-on"으로 바꿨고, `AlwaysOnSleepFilter`가 활성화 여부와 무관하게 운전자 상태를 감시한다. 포크에는 운전자 모니터링·과도 작동 검사(`excessive actuation checks`)를 약화하지 말라는 규칙이 README·SAFETY.md에 명시돼 있고, 위반 시 comma 서버 사용이 차단된다.

### G. 안전 아키텍처 — C 안전 코드와 소프트웨어 경계

`docs/SAFETY.md`는 두 가지 최상위 안전 요구사항을 선언한다. ① 운전자는 브레이크 페달 또는 취소 버튼으로 언제든 즉시 수동 제어를 되찾을 수 있어야 한다. ② 차량의 궤적을 운전자가 반응할 수 없을 만큼 빠르게 바꾸지 않는다(액추에이터 한계, ISO 11270·15622 참고). 구현은 `opendbc/safety/`(차종별 C 안전 코드)와 `panda` 펌웨어에서 이뤄지며, `SAFETY.md`는 ISO 26262 가이드라인과 MISRA C:2012 스타일을 따른다고 적는다. 소프트웨어 인 더 루프 테스트는 모든 커밋에서 돌고, opendbc 안전 테스트·panda 하드웨어 인 더 루프 테스트·기기 내부 HIL(`alfred.toml`)·10대 comma 기기의 연속 리플레이 클로짓이 있다.

### H. 주행 모델의 진화 — 월드 모델에서 v1.0 Autospeed까지

`RELEASES.md`가 기록한 모델·기능 변화는 다음과 같다.

| 릴리스 | 날짜 | 모델·기능 |
| :--- | :--- | :--- |
| v0.10.0 | 2025-08-05 | CVPR "Learning to Drive from a World Model" 아키텍처, Experimental mode에서 종방향 MPC를 월드 모델 E2E 계획으로 대체, 횡방향 MPC 행동을 학습 목표로 대체, 조향 작동 지연 라이브 학습 |
| v0.10.1 | 2025-09-08 | 월드 모델 파라미터 2배·학습 세그먼트 4배, VAE 압축 모델 새 아키텍처, 주행 비전 모델 4배 데이터 |
| v0.10.2 | 2025-11-19 | comma four 지원 |
| v0.10.3 | 2025-12-17 | 시간적 정책(temporal policy) 아키텍처, on-policy 학습 물리 노이즈 모델, 새 운전자 모니터링 모델 |
| v0.11.0 | 2026-03-17 | 학습된 시뮬레이터로 전면 학습, Experimental mode 종방향 개선, comma four 대기 전력 77% 감소(52 mW) |
| v0.11.1 | 2026-05-18 | 새 운전자 모니터링 모델, 운전자 카메라 이미지 파이프라인 개선, comma four 열 정책 |
| v0.11.2 | 2026-10-23 | **880M 파라미터 big 모델**, 외부 GPU에서 big 모델 실행, comma connect 라이브 카메라·대시캠 클립 |
| v1.0 | 2026-12-15 | **Autospeed**(신호등 정지·출발, 커브 감속, 주변 흐름 적응; 설정 속도는 상한), personality 재조정, always-on 졸음 감지, comma four UI 개선 |

### I. 빌드·테스트 커맨드(README·CI 기준)

```bash
# 차량용 설치(comma four 설정에서 커스텀 소프트웨어 URL로 설치)
# openpilot.comma.ai

# 개발 환경
./tools/op.sh setup
tools/op.sh build
tools/op.sh test
scons

# 프로세스 리플레이 회귀(과거 로그를 재생해 프로세스 출력 비교)
openpilot/selfdrive/test/process_replay/test_processes.py -j$(nproc)

# CI 단계(.github/workflows/tests.yaml): release 빌드, macOS 빌드, 정적 분석(lint), 단위 테스트, process replay, diff report 업로드
```

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 지원 차종과 커뮤니티 규모

| 지표 | 값 |
| :--- | ---: |
| 지원 차종(`docs/CARS.md` 헤드라인) | 335종(README: 325종 이상) |
| 제조사 수 | 32개(Hyundai 45, Toyota 45, Kia 40, Volkswagen 38, Honda 37, Ford 26, Lexus 23, Genesis 14, Subaru 11, Acura 9, Škoda 9, Audi 6 등) |
| 스타 / 포크 | 65,862 / 11,619 |
| 기여자 | 757명(익명 포함) |
| 저장소 크기 | 1,645,638 KB |
| 프로세스 정의 | 44개 |
| 열린 이슈 | 231건 |

`docs/CARS.md`는 차종별로 지원 패키지, ACC·ALC 지원 여부, ACC 가속 불가 최저 속도, ALC 불가 최저 속도, 조향 토크·정지 후 재출발 가능 여부(별 아이콘), 필요한 하드웨어 부품 목록(커넥터·OBD-C 케이블·comma four·comma power v3·하네스 박스·마운트), 설정 영상 링크를 자동 생성한다. 예를 들어 Acura ILX 2016-18은 ACC 26 mph·ALC 25 mph 미만 불가이고, CUPRA Born 2021-23은 VW MEB 커넥터로 0 mph부터 동작한다.

### B. 같은 스택 안에서의 비교 — 모델 기반 MPC와 월드 모델 정책

| 축 | 고전 모델 기반 스택(여전히 기본) | 월드 모델 E2E 정책(v0.10.0–, Experimental) | v1.0 Autospeed(정식) |
| :--- | :--- | :--- | :--- |
| 종방향 속도 결정 | 설정 속도 + 선행차 거리 유지 MPC | 월드 모델 계획에서 뽑은 가속 궤적 | 장면 기반 속도 결정(신호등·커브·흐름), 설정 속도는 상한 |
| 계획 시간 범위 | 10 s, 12 노트 이차 격자 | 모델 출력 33 인덱스(10 s) | 동일 인프라 위 정식 기능 |
| 제어 인터페이스 | acados `SQP_RTI` 저크 제어 | plan/action | 제어 스택 유지 |
| 검증 | 프로세스 리플레이, 차종별 안전 테스트 | 리플레이·모델 리플레이(`model_replay.py`) | 릴리스 노트 + CI |

이 표의 핵심은 openpilot이 "학습 정책으로 제어를 통째로 바꾸기"와 "검증된 모델 기반 제어를 유지하기"를 단계적으로 나눴다는 점이다. v0.10.0에서 종방향 MPC를 Experimental mode의 E2E 계획으로 대체했고, v1.0에서 Autospeed가 정식이 되기까지 16개월의 베타 기간과 여러 모델 세대(파라미터 2배, 학습 데이터 4배, learned simulator)를 거쳤다.

### C. 주행보조 제어의 정량 파라미터 요약

| 항목 | 수치 |
| :--- | :--- |
| 모델 실행 주기 | 20 Hz |
| 계획 지평 | 10 s, 33 인덱스(이차 간격), 최대 192 m |
| MPC 격자 | N=12, 10 s, 상태 3(x·v·a), 제어 1(저크) |
| 제어 주기 | `DT_CTRL` 기준(soft disable 카운트 3 s) |
| 차간 시간 | 1.45 s(relaxed·standard) / 1.25 s(aggressive) |
| 편안 제동 | 2.5 m/s², 정지 오프셋 6.0 m |
| 경고 시작 속도 | 10 km/h |
| 락아웃 | 1·5·15·30분 |
| 운전자 감지 임계 | 얼굴 0.70, 눈 0.65, 전화 0.50, 졸음 0.50 |
| comma four 대기 전력 | 52 mW(0.11.0에서 77% 감소) |
| 주행 모델 규모 | big model 880M 파라미터(0.11.2) |

### D. 선행 연구·도구와의 구조 비교

| 비교 대상 | 접근 | openpilot의 차이 |
| :--- | :--- | :--- |
| 양산차 기본 ACC·ALC | 벤더 폐쇄 스택, 차종 고정 | MIT 공개, 335개 차종을 `opendbc` 인터페이스로 확장, 커뮤니티 포트 |
| 연구용 E2E 주행 스택 | 시뮬레이션 중심, 차량 제어·안전 코드 부재 | 실제 차량 CAN·안전(C)·제어(SQP_RTI)·운전자 모니터링까지 한 저장소 |
| 모듈형 ADAS 연구 | 인식·계획·제어를 개별 벤치마크로 평가 | 폐루프 프로세스 리플레이로 제어기 출력 회귀를 CI에서 비교 |
| 월드 모델 기반 학습 | 오프라인 데이터 행동 복제 | CVPR 논문의 월드 모델 + learned simulator 학습, Experimental → v1.0 정식화 |

### E. 안전·검증 체계의 수치

- 소프트웨어 인 더 루프 테스트가 **모든 커밋**에서 실행되고, `.github/workflows/tests.yaml`은 release 빌드, macOS 빌드, 정적 분석, 단위 테스트, 프로세스 리플레이, diff report 업로드의 5개 이상 잡으로 구성된다.
- `opendbc` 안전 테스트가 지원 차종마다 존재하고, panda 하드웨어 인 더 루프 테스트와 `alfred.toml`의 기기 내부 HIL 빌드·테스트가 있다. 10대 comma 기기가 테스트 클로짓에서 경로를 연속 리플레이한다.
- `process_replay`는 `model_replay.py`, `compare_logs.py`, `diff_report.py`, `vision_meta.py`, `test_fuzzy.py`를 함께 갖춰 모델·제어 프로세스의 출력 변화를 커밋 단위로 비교한다.

---

## 4. 한계점 및 실패 모드 (Limitations & Trade-offs)

1. **자율주행이 아니다**. `docs/SAFETY.md`와 README는 openpilot을 "failsafe passive" ACC·ALC로 규정하고, 운전자가 항상 주의하고 언제든 개입해야 한다고 반복한다. "THIS IS ALPHA QUALITY SOFTWARE FOR RESEARCH PURPOSES ONLY. THIS IS NOT A PRODUCT."라는 문구가 MIT 고지와 함께 남아 있다.
2. **하드웨어 전제**. 실제 차량 사용에는 comma four(유료 기기), 차량 하네스, 지원 차종이 필수다. 다른 하드웨어에서도 돌릴 수 있다고 블로그에서 언급하지만 플러그 앤 플레이가 아니다. 일반 PC에서 소프트웨어만으로 바로 쓰는 물건이 아니다.
3. **문서 드리프트**. `docs/LIMITATIONS.md`는 여전히 "traffic signs or stop lights … not detected by openpilot at this time", "posted speed limit을 감지하지 않는다"고 적고 있는데, v1.0 릴리스 노트는 지원 차종에서 Autospeed가 빨간불 정지·초록불 출발을 한다고 발표한다. 같은 저장소 안에서 한계 문서와 릴리스 노트가 서로 다른 상태를 말하므로, 버전을 명시하지 않고 인용하면 어긋난다.
4. **기능적 한계 목록**. `LIMITATIONS.md`는 차선 표시 불명확·합류·분기·램프·회전교차로·노면 미끄럼·터널 진출입·강한 크로스윈드·역광·언덕·좁은 길에서 ALC가 제 기능을 못 할 수 있고, ACC는 급정지 선행차·정지 차량·자전거·오토바이·부분 점유 차량·크로스 트래픽·동물·낙하물을 놓칠 수 있다고 열거한다. 차선 변경 시 사각지대 확인은 하지 않는다.
5. **안전 코드 포크 규칙**. `opendbc/safety/`를 수정한 포크는 openpilot 상표를 쓸 수 없고, 전체 안전 테스트 스위트를 보존해 통과해야 한다. 운전자 모니터링·과도 작동 검사를 약화하면 comma 서버 사용이 차단된다. 이는 안전을 지키는 장치이면서, 동시에 상위 수준 연구 포크의 자유도를 제한한다.
6. **기본 데이터 업로드**. 기본 설정에서 도로 카메라·CAN·GPS·IMU·자기계·온도 센서·충돌·OS 로그를 comma 서버로 업로드한다. 운전자 카메라와 마이크는 명시적 옵트인일 때만 기록한다. 데이터 수집을 끌 수 있지만, 기본값이 수집이라는 점은 프라이버시 검토 대상이다.
7. **소프트웨어 스택의 무게와 핀**. Python 3.12.3–3.13 고정, capnp 2.1.0 고정(2.2 메모리 누수 때문), 6개 서브모듈, 저장소 약 1.6 GB, 빌드에 SCons·arm-none-eabi 툴체인·acados·ffmpeg 등이 필요하다. `pyproject.toml`은 "이 의존성 목록은 내려가기만 한다"고 주석을 달아 외부 의존 최소화를 명시한다.
8. **big 모델·실험 경로의 불안정성**. big driving model은 외부 GPU(chestnut)나 별도 nightly 경로가 필요하고, `nightly`·`nightly-dev`·`nightly-chestnut-devb`는 릴리스 노트 스스로 "bleeding edge, 안정성 보장 없음"이라고 적는다. 0.11.2의 외부 GPU 지원은 실험적 배포 경로다.
9. **학습 정책의 검증 범위**. v1.0 Autospeed는 "지원 차종에서" 동작한다고 명시되지만, 공개 저장소에는 Autospeed의 장면별 정량 벤치마크(신호등 검출 정확도·커브 감속 오차 등) 수치가 없다. 릴리스 노트·블로그가 근거의 전부이므로, 주장의 입증 수준은 커뮤니티 리플레이와 사용자 보고에 의존한다.
10. **알림·경고의 규제 참조**. 운전자 모니터링 임계값은 EU 규정 문서를 참조하지만, 각국 법규·보험·제조사 보증과의 적합성은 사용자 책임이다. README는 "지역 법규 준수는 사용자 책임"이라고 명시한다.
11. **열린 이슈 231건**. 차종 포트 요청·버그·모델 회귀가 상시 쌓이며, 커뮤니티 PR 검토에는 `bounties`가 붙어 있지만 리뷰 속도와 차종별 품질 편차는 분산된 생태계의 구조적 한계다.
12. **프로세스 리플레이의 범위**. 리플레이 CI는 같은 로그에 대한 출력 회귀를 잡지만, 새로운 장면·날씨·차종에서의 일반화나 안전 속성의 형식 증명은 아니다. 안전성은 C 안전 코드의 구속과 HIL·실차 테스트에 의존한다.

---

## 5. 연구 및 실무 활용 포인트 (Research Impact)

- **"학습 정책 + 모델 기반 제어"의 단계적 전환 사례**. v0.10.0에서 월드 모델 E2E 계획을 Experimental mode에 넣고, 안전·검증 인프라를 유지한 채 16개월 뒤 v1.0 Autospeed로 정식화한 경로는, 학습 기반 제어를 실차에 올릴 때 요구되는 검증 단계(리플레이·차종별 안전 테스트·HIL·단계적 기본값 전환)를 보여주는 드문 공개 사례다.
- **이차 시간 격자를 쓰는 종방향 OCP**. $T_i = T_{\max}(i/N)^2$인 12노트·10초 격자와 상태 $(x, v, a)$·제어 저크 $j$·위험 구역 비용·차간 시간의 성격별 파라미터(1.45/1.25 s)는 승차감과 안전 거리를 동시에 다루는 ACC 설계의 재사용 가능한 정식화다. 모델 출력의 33 인덱스 이차 시간 격자도 같은 사상이다.
- **프로세스 리플레이를 CI 게이트로**. 실제 주행 로그를 재생해 각 프로세스의 출력을 이전 커밋과 비교하는 `process_replay`는 로봇·제어 스택에서 회귀를 잡는 현실적인 방법이다. 시뮬레이터 없이도 "같은 입력에 같은 출력"을 커밋 단위로 단언할 수 있다.
- **안전 경계의 언어 분리**. 계획·제어(Python)와 액추에이터 제한(C, `opendbc/safety`, panda)을 분리하고, 차종별 안전 테스트를 별도 저장소·스위트로 두는 구조는, 고수준 코드의 빠른 변경과 안전 필수 코드의 보수적 검증을 동시에 가능하게 한다. `SAFETY.md`가 최상위 안전 요구사항 두 개로 문서를 여는 방식도 참고할 만하다.
- **운전자 모니터링의 파라미터 설계**. 임계값(얼굴·눈·전화·졸음·자세)과 단계별 타임아웃(5/15/25 s, 5/8/13 s), 락아웃(1/5/15/30분), 완화·엄격 임계(피치 0.3133/0.3237, 요 0.4020/0.5042)는 운전자 상태 추정을 규칙 기반 정책으로 설계할 때 참고할 수 있는 값이다.
- **오픈 데이터 루프의 사회적 계약**. 기본 업로드·옵트인 운전자 카메라·포크 안전 규칙(약화 시 서버 차단)은 "오픈소스 안전 시스템"이 코드만으로 성립하지 않고 데이터·정책·커뮤니티 규약의 묶음이라는 점을 보여준다.
- **실무 진입점**. 차량 적용은 comma four + 지원 차종 확인(`docs/CARS.md`) + 하네스 설치 + `openpilot.comma.ai` 설치 URL의 순서다. 소프트웨어 연구로 접근하려면 `./tools/op.sh setup` 뒤 `tools/op.sh build`·`tools/op.sh test`, 그리고 `process_replay`를 돌려 보는 것이 최소 경로이며, `v1.0` 태그와 `release-mici` 브랜치의 관계를 먼저 확인해야 한다.
