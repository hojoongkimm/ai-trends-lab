# 🌊 NVIDIA PhysicsNeMo: 물리 기반 SciML 파이토치 프레임워크 v2.3 — FNO·MeshGraphNet·Transolver·확산·ShardTensor와 physicsnemo.sym, 5,135파일·596 테스트

- **Repository**: [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo)
- **Stars**: ⭐ 3,848 (forks 894, watchers 64, open issues 156, created 2023-01-26 20:34 UTC, last push 2026-12-19 01:01 UTC, 기본 브랜치 `main`, 최근 커밋 `c341084`, 릴리스 `v2.3.0`(2026-11-21)·`v2.2.2`(2026-09-11)·`v2.2.1`·`v2.2.0`(2026-08-27)·`v2.1.1`·`v2.1.0`·`v2.0.0`(2026-03-10), GitHub 언어 Python. 저장소 트리 5,135개 파일, `physicsnemo/` 아래 14개 하위 패키지, `models/` 27개 디렉터리, `examples/` 약 70개 레시피 디렉터리, `test/` 아래 `test_*.py` 596개).
- **Category**: `Deep Learning` / Physics-AI & Scientific Machine Learning (Neural Operators, GNN Surrogates, Generative Diffusion, Domain Parallelism)
- **Project**: NVIDIA PhysicsNeMo Team. 생태계는 데이터 준비 `PhysicsNeMo Curator`, 추론·설계 `PhysicsNeMo CFD`, 날씨·기후 `Earth2Studio`, 원자 시뮬레이션 `NVIDIA ALCHEMI Toolkit`으로 분리된다. 문서는 [docs.nvidia.com/physicsnemo](https://docs.nvidia.com/physicsnemo/latest/), 예제 카탈로그는 `examples/README.md`, pretrained 모델·데이터는 NGC·Hugging Face에 있다.
- **License / Runtime**: **Apache-2.0**(제3자 코드는 `THIRD_PARTY_NOTICES.md`). Python `>=3.11, <3.15`, `torch>=2.13.0`, `warp-lang>=1.17.0`, `tensordict[zarr]>=0.15.3`, `hydra-core`, `physicsnemo-ops`(Git 커밋 핀). CUDA 13은 `nvidia-physicsnemo[cu13]`, CUDA 12는 `[cu12]` + PyTorch cu129 인덱스(Linux 전용), 개발은 `uv sync --extra cu13`.
- **Key Themes**: 1–4차원 FNO(스펙트럴 합성곱, 기본 모드 16·잠재 채널 32·4층), MeshGraphNet·VFGN·Transolver·GeoTransolver·FLARE++·DoMINO·FIGConvNet·GLOBE, 날씨 모델(AFNO·GraphCast·Pangu·FengWu·DLWP·StormCast·StormScope·CorrDiff), 확산·플로 매칭 스케줄러와 샘플러(EDM·VE·VP·IDDPM·rectified flow), `ShardTensor` 도메인 병렬(배치 크기 1 미만의 공간 분할), `PhysicsNeMo-Mesh` GPU 네이티브 메시, `physicsnemo.sym` PINN(SymPy PDE 잔차·자동 미분·PhysicsInformer), `physicsnemo.experimental`의 UQ·가드레일·LoRA, 에이전트 스킬 2종(`physicsnemo-discover`, `physicsnemo-shard-tensor`)

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

편미분방정식(PDE) 기반 과학·공학 시뮬레이션은 정확하지만 비싸다. CFD·구조 해석·날씨 예측은 한 번의 해석에 수천에서 수만 코어 시간이 들고, 설계 최적화·역문제·실시간 제어에는 쓸 수 없다. Physics-AI(SciML)는 이 병목을 데이터·물리 제약으로 학습한 대리 모델(surrogate)과 생성 모델로 우회한다. PhysicsNeMo는 이 분야의 도구가 **표현(격자·메시·점·그래프)·물리(잔차·경계 조건)·병렬(샘플 내부 분할)** 마다 제각각인 상황에서, PyTorch 네이티브의 재사용 가능한 계층·모델·레시피를 한 곳에 모으려는 NVIDIA의 프레임워크다.

1. **표현의 이질성**. 같은 유체 문제도 정규 격자(FNO), 비정형 메시(GNN·MeshGraphNet), 점 구름(Transolver·GeoTransolver), 표면+체적 필드(DoMINO)로 다르게 표현된다. 각 표현마다 입력 텐서 형태·이웃 구조·연산자가 달라 모델 간 비교가 어렵다.
2. **물리의 부재와 일반화**. 순수 데이터 기반 모델은 학습 분포 밖의 레이놀즈 수·형상·경계 조건에서 물리 법칙을 어긴다. PDE 잔차를 손실로 넣는 PINN(PDE 잔차 최소화), 물리 제약이 있는 데이터 학습(PINO·물리 정보 미세조정), 경계 조건을 명시적 사양으로 갖는 메시 케이스가 이를 보완한다.
3. **해상도가 배치보다 큰 문제**. 고해상도 기상·CFD 샘플 하나가 GPU 메모리를 넘으면 통상적인 데이터 병렬(DDP·FSDP)은 도움이 되지 않는다. "배치 크기 1 미만"에서 **샘플 자체를 공간으로 쪼개는 도메인 병렬**이 필요하다(ShardTensor, arXiv:2605.11111).
4. **전처리·I/O 병목**. 시뮬레이션 샘플은 포워드 연산에 비해 매우 커서 GPU가 I/O를 기다린다. 전처리를 큐레이션 단계 한 번으로 고정하면 새 모델·워크플로마다 다시 해야 하고, 등변(equivariant) 아키텍처가 쓰는 기하 정보는 큐레이션에서 버려진다. PhysicsNeMo-Mesh는 GPU 네이티브 메시 연산으로 "사용 시점 전처리"를 가능하게 한다.
5. **생성 모델에서의 불확실성**. 날씨·난류처럼 다의적인 장(field)은 결정론적 회귀가 극단 사건을 뭉갠다. 확산·플로 매칭 모델과 앙상블, 순응 예측(conformal) UQ가 함께 필요하다.

v2.3.0(2026-11-21)은 이 축에서 **외부 공력 통합 레시피**(AB-UPT·SMART·ISLA), **DeFormer 충돌 대리 모델**, **FLARE++·GALE_FPP**, **플로 매칭 손실·멀티디퓨전**, **순응 예측·OOD 점수기**, **Horvitz-Thompson 메시 셀 샘플링**, **NonBlockingLogger**를 추가했다. v2.0.0(2026-03-10)은 패키지를 재조직하고 CUDA 백엔드를 `cu12`/`cu13` 직교 extras로 분리했으며, `physicsnemo-sym`을 `physicsnemo.sym`으로 흡수했다. v2.3에서는 v2.0–v2.2의 호환 레이어(`physicsnemo.compat`)가 제거됐다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 계층 구조 — `.importlinter`로 강제되는 의존 방향

README는 프레임워크를 3계층으로 그리고, 화살표가 허용된 의존 방향임을 `.importlinter`(import-layer contract)로 강제한다.

| 계층 | 패키지(파일 수) | 내용 |
| :--- | :--- | :--- |
| 응용·워크플로 | `examples/`(약 70 레시피), `active_learning`(8), `diffusion`(52) | 런타임 레시피, 재개 가능한 능동 학습 루프, 확산 스케줄러·샘플러·가이던스·멀티디퓨전 |
| 물리 AI 빌딩 블록 | `models`(112), `datapipes`(79), `metrics`(24), `domain_parallel`(29), `optim`(4) | 27개 모델 패밀리, 리더·변환·GPU 전처리·멀티데이터셋 샘플링, 지표, ShardTensor, 옵티마이저 |
| 재사용 기반 | `mesh`(272), `nn`(236), `utils`(24), `distributed`(8), `core`(8) | GPU 메시·공간 질의·리메싱·미분 가능 변형, 미분·보간·기하·샘플링 레이어, 체크포인트·로깅, 분산 FFT, 모델 생명주기(`Module`, `Meta`) |
| 실험·인큐베이터 | `experimental`(166), `sym`(11) | AeroJEPA·AB-UPT·DeFormer·SMART·ISLA·Strata, UQ(`conformal`, `gp`, `ood`), 가드레일, LoRA, PPDE·물리 잔차(`sym`) |

### B. FNO — 잘린 푸리에 모드 위의 스펙트럴 합성곱

`physicsnemo.models.fno.FNO`는 차원 1–4의 격자 입력을 받아 같은 격자 크기의 출력을 낸다. 핵심 연산은 `physicsnemo.nn.module.spectral_layers`의 `SpectralConv1d/2d`이며, 이산 푸리에 변환 후 **낮은 주파수 모드만** 학습 가중치와 복소 곱한 뒤 역변환한다.

$$
(K_\phi v)(x) = \mathcal{F}^{-1}\left( R_\phi \cdot \mathcal{F}(v) \right)(x), \qquad R_{\phi, i, o} \in \mathbb{C}^{\lvert k \rvert}
$$

$$
\mathcal{F}(v)(k) = \sum_{x} v(x) e^{-i 2\pi k \cdot x / N}, \qquad \left( R_\phi \cdot \mathcal{F}(v) \right)_{o}(k) = \sum_{i} R_{\phi, i, o}(k) \mathcal{F}(v_i)(k)
$$

구현은 `torch.fft.rfft2(x)` 뒤 잘라 낸 모드 블록에 `einsum("bixy,ioxy->boxy", ...)`를 적용하고 나머지 주파수는 0으로 둔 `irfft2`를 취한다. 기본 설정은 `latent_channels=32`, `num_fno_layers=4`, `num_fno_modes=16`, `padding=8`(constant/reflect), 활성 `gelu`, `coord_features=True`(좌표 격자를 입력 특징에 추가)다. 인코더(`FNO2DEncoder`) 뒤 `FullyConnected` 디코더가 점별로 채널을 사상한다. 4차원 FNO는 PyTorch FFT의 4차원 이상 스트라이드 버그(pytorch#106623) 때문에 `torch.compile`을 끈다.

$$
K_\phi v = \sigma\left( W v + K_{R_\phi} v \right)
$$

여기서 $W$는 점별 선형 스킵이고 $\sigma$는 활성 함수다. 합성곱 커널이 격자 해상도에 독립적으로 정의되므로(모드 수 $k_{\max}$로 잘림), 같은 모델을 다른 해상도에 제로샷으로 평가할 수 있다는 것이 FNO 계열의 핵심 성질이다.

### C. 그래프·점 기반 대리 모델 — MeshGraphNet에서 Transolver·GeoTransolver로

**MeshGraphNet/VFGN**은 메시의 노드·엣지를 그래프로 보고 인코더–프로세서–디코더로 갱신한다(예: 차량 충돌, 심혈관 1D 흐름, 금속 소결 변형). 메시지 패싱 한 층은 다음과 같다.

$$
m_{ij}^{l+1} = \phi_e\left( h_i^l, h_j^l, e_{ij}^l \right), \qquad h_i^{l+1} = h_i^l + \phi_v\left( h_i^l, \sum_{j \in \mathcal{N}(i)} m_{ij}^{l+1} \right)
$$

- **Transolver/GeoTransolver/FLARE**: 점 집합 위에서 물리적 주의(attention)로 격자 없는 연산자를 근사하고, GeoTransolver는 기하·전역 컨텍스트를 조건으로 받는다. v2.3의 FLARE++는 입력 조건부 동적 라우팅과 GeoTransolver 내부의 `GALE_FPP` 백엔드를 추가했다.
- **DoMINO**: 표면·체적 샘플 점과 SDF 격자를 입력으로 자동차 공력의 표면·체적 장을 예측한다(arXiv:2501.13350).
- **AeroJEPA**(실험): 3D 표면 점 구름·운전 조건·질의 점으로 공력 표현을 학습한다(arXiv:2605.05586).

### D. 확산·플로 매칭 — 스케줄·전처리·샘플러·멀티디퓨전

`physicsnemo.diffusion`은 노이즈 스케줄(`linear_gaussian`, `edm`, `edm_log_uniform`, `ve`, `vp`, `iddpm`, `rectified_flow`, `student_t_edm`), 전처리기(`VPPrecond`, `VEPrecond`, `iDDPMPrecond`, `EDMPrecond`), 샘플러(`euler`, `heun`, `dpmpp_2m`, `dpmpp_2m_unic2`, EDM 확률적 오일러·호인(Heun)), `DPSGuidance`, 멀티디퓨전 패칭·손실, 지표(FID·Wasserstein)를 제공한다. v2.3은 **플로 매칭** 손실을 추가했다.

$$
x_t = (1 - t) x_0 + t x_1, \qquad L_{\mathrm{FM}}(\theta) = E_{t \sim U(0,1)} \left\lVert v_\theta(x_t, t) - (x_1 - x_0) \right\rVert_2^2
$$

EDM 계열은 $x_t = x_0 + \sigma(t) \epsilon$, $\epsilon \sim \mathcal{N}(0, \sigma^2 I)$ 형태의 확산을 쓰고, 계수 $c_{\mathrm{skip}}, c_{\mathrm{out}}, c_{\mathrm{in}}, c_{\mathrm{noise}}$로 네트워크 입출력을 재파라미터화한다. 대표 레시피는 다음과 같다.

| 레시피 | 정식화 | 수치·설정 |
| :--- | :--- | :--- |
| StormCast(`weather/regional_weather_diffusion`) | NOAA HRRR(3 km)를 에뮬레이션하는 자기회귀 확산 모델 | 99개 상태 변수, 1시간 스텝, 26개 종관(synoptic) 조건 변수, 1–6시간 복합 레이더 반사도 예보 기량(arXiv:2408.10958) |
| CorrDiff-ERA5-HRRR | ERA5 → 3 km HRRR 다운스케일링, 플로 매칭으로 학습한 확산 전용 DiT | `replication_corrdiff_conus` 설정, 원 CorrDiff(회귀+확산) 대비 권장 레시피 |
| StormScope | 위성 복사·레이더 기반 나우캐스팅, 불확실성 정량화 | arXiv:2601.17268 |
| Diffusion FWI | 물리 정보 가이드 생성형 전파형 완전 파형 역산(FWI) | `examples/geophysics/diffusion_fwi` |
| TopoDiff | 설계 제약 조건부 위상 최적화 생성 | arXiv:2208.09591 |

### E. PINN — `physicsnemo.sym`의 기호 PDE와 잔차

v2.0에서 `physicsnemo-sym` 저장소가 아카이브되고 핵심 기능(기호 PDE 정의, 자동 공간 미분, 물리 잔차 평가)이 `physicsnemo.sym`으로 올라왔다. PDE는 SymPy로 인라인 정의하고 `PhysicsInformer`가 잔차를 계산한다. PINN의 표준 손실은 PDE 잔차·경계 조건·데이터 항의 가중합이다.

$$
\mathcal{L}(\theta) = \lambda_r \frac{1}{N_r} \sum_{i=1}^{N_r} \left\lvert \mathcal{N}\left( u_\theta(x_i) \right) \right\rvert^2 + \lambda_b \frac{1}{N_b} \sum_{j=1}^{N_b} \left\lvert \mathcal{B}\left( u_\theta(x_j) \right) \right\rvert^2 + \lambda_d \frac{1}{N_d} \sum_{k=1}^{N_d} \left\lvert u_\theta(x_k) - u_k \right\rvert^2
$$

여기서 $\mathcal{N}$은 나비에–스토크스 같은 미분 연산자, $\mathcal{B}$는 경계·초기 조건 연산자다. 예제는 `examples/cfd/ldc_pinns`(Lid-Driven Cavity, 순수 물리 학습), `examples/cfd/inverse_pinns`(역문제), `examples/cfd/darcy_physics_informed`(데이터+물리, DeepONet·PINO), `examples/cfd/mhd_pino`, `examples/cfd/swe_nonlinear_pino`다. `physicsnemo.sym.eq.gradients`의 `compute_connectivity_tensor`가 희소 연결 텐서로 공간 미분을 계산한다.

### F. ShardTensor — 배치 크기 1 미만의 도메인 병렬

ShardTensor는 입력 데이터의 공간 차원을 하드웨어 제약에서 분리해, **텐서의 공간 축을 여러 GPU에 쪼개고** 경계(halo)를 교환하며 합성곱·보간·FFT 같은 연산을 분산 실행한다. arXiv:2605.11111은 배치 크기 1 미만에서 임의 크기의 입력을 확장하는 도메인 병렬 패러다임을 제시하고, 학습·추론 모두에서 강 스케일링(지연 감소)과 약 스케일링(더 큰 데이터 처리)을 실증한다. PyTorch DDP/FSDP2와 결합해 "데이터 병렬 × 도메인 병렬" 다차원 병렬을 구성하며, `physicsnemo.domain_parallel`(29파일)과 `ShardTensor` 축약(`Mean`·`Variance`의 텐서 인식 스트리밍 축약)이 이를 담당한다. 모델 카탈로그에는 도메인 병렬 예제 `examples/minimal/ShardTensorExamples`와 에이전트 스킬 `physicsnemo-shard-tensor`(통합 체크리스트·새 연산 패턴·다중 GPU 정확도 테스트)이 있다.

### G. PhysicsNeMo-Mesh — GPU 네이티브 메시와 시뮬레이션 케이스

`physicsnemo.mesh`(272파일)는 PyVista와 비슷한 메시 처리를 GPU에서 배치로, PyTorch 자동 미분 안에서 한다. 점·셀·메시 전체에 이름과 형태를 붙이는 의미(semantics)와, 경계 조건·지정값까지 포함한 완전한 PDE 문제 사양인 시뮬레이션 케이스를 갖는다. arXiv:2610.39072의 수치는 GB200 GPU 한 장에서 메시 연산이 VTK(72스레드) 대비 **6.2–1,068배** 빠르고, 케이스 전체 로딩이 VTK 파일 읽기보다 **8.0–88배**(같은 필드를 읽을 때 8.0배) 빠르다는 것이다. 학습과 겹쳐 돌릴 때 전처리 비용은 127 ms Transolver 스텝 기준 처리량의 **2.1%** 수준이다. 그래서 하나의 저장 데이터셋(예: DrivAerML)이 Transolver·GeoTransolver·GLOBE 세 모델을 모두 먹일 수 있다.

v2.3.0은 셀의 측정값(measure)에 비례해 고정 개수의 셀을 뽑는 `sample_cells_systematic`을 추가하고, Horvitz-Thompson 가중치로 편향 없는 합을 추정한다.

$$
\hat{\mu} = \frac{1}{N} \sum_{i \in S} \frac{y_i}{p_i}, \qquad p_i \propto \text{measure}(c_i), \quad \lvert S \rvert = N
$$

샘플은 메시 전체에 고르게 퍼지고, 자세가 달라도 같은 셀을 뽑고, CPU·CUDA에서 비트 단위로 재현되며, 그래프 하나로 컴파일된다.

### H. 불확실성·가드레일·최적화(v2.3 추가분)

- **순응 예측**(`experimental.uq.conformal`): `PointwiseCalibrator`, `FunctionalBandCalibrator`, `RiskControlCalibrator`, `ConformalPredictor`, `CoverageAccumulator`, 비순응 점수(`AbsoluteErrorScore`, `NormalizedErrorScore`, `QuantileRegressionScore`)로 시공간 장의 사후 커버리지를 보정한다.
- **OOD 점수기**(`experimental.uq.ood`): `KNNScorer`(제한 거리 블록·leave-one-out 참조 점수), `DensityScorer`(홀드아웃 보정).
- **GP 헤드**(`experimental.uq.gp`): 스칼라·장 가우시안 과정 헤드(선택적 `gpytorch`).
- **가드레일·LoRA·옵티마이저**: `examples/minimal/guardrails`, `experimental`의 파라미터 효율 미세조정, `physicsnemo.optim`의 `Muon`·`CombinedOptimizer`.

### I. 설치·실행 커맨드(README·예제 기준)

```bash
# CUDA 13 백엔드(기본 권장)
pip install "nvidia-physicsnemo[cu13]"
# CUDA 12 백엔드(Linux 전용, PyTorch cu129 인덱스 필요)
pip install "nvidia-physicsnemo[cu12]" --extra-index-url https://download.pytorch.org/whl/cu129
# 기능 extras 조합 예
pip install "nvidia-physicsnemo[cu13,gnns]"
# 소스 체크아웃 + uv
git clone https://github.com/NVIDIA/physicsnemo.git && cd physicsnemo && uv sync --extra cu13

# 예: StormCast 레시피 최소 스모크(합성 데이터 → 20스텝 학습)
python -c "from datasets.xarray import write_example_files; write_example_files('data', image_shape=(128, 128))"
python train.py --config-name lite
pytest test_training.py
torchrun --standalone --nproc_per_node=2 --no-python pytest test_training.py
```

FNO를 코드에서 바로 부르는 최소 경로(도큐스트링 예시):

```python
import torch
from physicsnemo.models.fno import FNO

model = FNO(in_channels=4, out_channels=3, decoder_layers=2, decoder_layer_size=32,
            dimension=2, latent_channels=32, num_fno_layers=2, padding=0)
x = torch.randn(32, 4, 32, 32)
y = model(x)  # (32, 3, 32, 32)
```

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 모델 패밀리 지도 — 표현별 선택

| 모델 패밀리 | 데이터 표현 | 대표 용도·레시피 |
| :--- | :--- | :--- |
| FNO / DPOT | 정규 직교 격자, DPOT는 시간·이력 축 추가 | Darcy 흐름, 나비에–스토크스 DPOT(arXiv:2403.03542) |
| MeshGraphNet / VFGN | 비정형 메시 위 노드–엣지 그래프 | 차량 충돌, 심혈관 흐름, 금속 소결 |
| Transolver / FLARE | 점 집합·정형·비정형 이산화 | Darcy, 외부 공력 통합 레시피 |
| GeoTransolver | 기하·전역 컨텍스트를 가진 점 구름·격자 | 외부 공력, 언더필 디스펜싱, Rotor37 압축기 블레이드 |
| DoMINO | 기하 점·샘플 표면/체적 장·구조화 SDF 격자 | 자동차 공력 표면·체적 장(arXiv:2501.13350) |
| FIGConvNet | 인수분해 2D 격자로 표현한 대형 3D 점 구름 | 3D CAE 장 예측, 외부 공력, 차량 충돌 |
| GLOBE | 경계 메시 + 임의 질의 점 | 경계 구동 PDE, 대형 기하(arXiv:2511.15856) |
| AeroJEPA(실험) | 3D 표면 점 구름·운전 조건·질의 점 | 공력 표현 학습(arXiv:2605.05586) |
| AFNO | 정규 2D 장 | 전지구 예보(`weather/unified_recipe`) |
| GraphCast | 위경도 장 + 다중 해상도 정이십면체 메시 그래프 | 전지구 자기회귀 예보(arXiv:2212.12794) |
| Pangu-Weather / FengWu | 다층 위경도 격자 | 중기 전지구 예보 |
| DLWP / DLWP-HEALPix | 큐브 구면 격자 / HEALPix 메시 | 전지구·결합 예보 |
| Diffusion U-Net / DiT | 2D 장 또는 패치 토큰 | StormCast·StormScope, 확산 FWI |
| TopoDiff | 설계 제약 조건부 2D 위상 장 | 생성형 위상 최적화 |

### B. 릴리스 계보와 규모

| 버전 | 날짜 | 핵심 |
| :--- | :--- | :--- |
| v1.x | 2025-03 – 2025-11 | PhysicsNeMo(구 Modulus) 1세대, PhysicsNeMo-Sym 별도 저장소 |
| v2.0.0 | 2026-03-10 | 패키지 재조직(`models.Module` → `core`, `launch` 제거, `nn` 통합, `domain_parallel` 분리), `cu12`/`cu13` 직교 extras, `physicsnemo.sym` 흡수, DiT를 정식 `models.dit`로 승격 |
| v2.1.0–v2.2.2 | 2026-05 – 09 | 기능 추가·버그 수정, 호환 레이어 `physicsnemo.compat` 유지 |
| v2.3.0 | 2026-11-21 | 외부 공력 통합 레시피(AB-UPT·SMART·ISLA, ISLA 기본 설정이 80 GB GPU 한 장에 들어감), DeFormer 충돌 대리(전체 차량 Yaris 레시피 3종 + BIW), FLARE++·GALE_FPP, 플로 매칭·멀티디퓨전 손실, 순응 예측·OOD·GP UQ, Horvitz-Thompson 메시 샘플링, `MeshDataset(cache_host=True)`, `NonBlockingLogger`, compat 레이어 제거 |

| 규모 지표 | 값 |
| :--- | ---: |
| 저장소 파일(트리) | 5,135 |
| `physicsnemo/` 패키지 파일 | 약 760 |
| `models/` 패밀리 디렉터리 | 27 |
| `examples/` 레시피 디렉터리(2단계 기준) | 70여 개 |
| `test/test_*.py` | 596 |
| 스타 / 포크 | 3,848 / 894 |
| 열린 이슈 | 156 |

### C. 선행 연구·도구와의 구조 비교

| 비교 축 | PhysicsNeMo v2.3 | 순수 PINN 라이브러리(DeepXDE·PhysicsNeMo-Sym 단독) | 개별 논문 구현(FNO·GraphCast 등) |
| :--- | :--- | :--- | :--- |
| 범위 | PINN(`sym`) + 신경 연산자 + GNN + 확산 + 날씨 | PINN 중심 | 단일 모델 |
| 표현 | 격자·메시·점·그래프·표면+체적 | 주로 점/격자 | 논문별 고정 |
| 병렬 | 샘플 내부 도메인 병렬(ShardTensor) + DDP/FSDP2 | 배치 병렬 수준 | 논문별 |
| 메시/IO | GPU 네이티브 메시(Mesh), 사용 시점 전처리 | CPU 전처리 | 별도 스크립트 |
| UQ·생성 | 순응 예측·OOD·GP, EDM/VE/VP/플로 매칭 | 제한적 | 논문별 |
| 재현·배포 | 70여 Hydra 레시피, cu12/cu13 extras, NGC·HF 체크포인트 | 코드 저장소 | 가중치·코드 파편화 |

PhysicsNeMo는 "새 어텐션 블록"을 내세우기보다 **표현·물리·병렬의 공통 기반을 정규화**하는 데 강점이 있다. 이 아카이브에서 다룬 다른 물리·과학 모델과 비교하면, K-Dense `scientific-agent-skills`(177개 과학 절차 스킬)가 "절차 지식의 코퍼스"라면 PhysicsNeMo는 "연산자·메시·확산의 실행 라이브러리"이고, 두 저장소 모두 에이전트 스킬(`physicsnemo-discover`·`physicsnemo-shard-tensor`)을 함께 배포한다는 점이 2026년 SciML 저장소의 흐름을 보여준다.

### D. 검증 자산

- **테스트**: `test/` 아래 596개 테스트 파일(mesh 228, models 228, diffusion 1,318개 항목 파일, nn 116, experimental 200 등), GitHub Actions `install-ci.yml`과 Codecov 배지.
- **CI·계약**: `.importlinter` 의존 계층 계약, `CONTRIBUTING.md`의 "모든 PR은 열린 이슈에 대응" 규칙, 보안 정책 비공개 보고.
- **벤치마크·논문**: ShardTensor(arXiv:2605.11111), PhysicsNeMo-Mesh(arXiv:2610.39072), DoMINO(2501.13350), GLOBE(2511.15856), AeroJEPA(2605.05586), StormCast(2408.10958), StormScope(2601.17268), DPOT(2403.03542), TopoDiff(2208.09591), GraphCast(2212.12794), FengWu(2304.02948), FNO(2010.08895).
- **에이전트 스킬 평가**: `skills/physicsnemo-discover/BENCHMARK.md`, `skills/physicsnemo-shard-tensor/BENCHMARK.md`, 각 `evals/evals.json`, 서명 파일(`skill.oms.sig`).

---

## 4. 한계점 및 실패 모드 (Limitations & Trade-offs)

1. **NVIDIA GPU·CUDA 전제**. 기본 설치가 `cu13`/`cu12` extras이고, 수치 대부분(GB200·Transolver 스텝 등)이 NVIDIA GPU에서 측정됐다. CPU 실행은 제한적이며 CUDA 12 백엔드는 Linux 전용이다.
2. **최신 의존성 하한**. Python `>=3.11,<3.15`, `torch>=2.13.0`, `warp-lang>=1.17.0`, `tensordict[zarr]>=0.15.3` 같은 하한이 높아, 기존 프로젝트 환경과 충돌하기 쉽다. `physicsnemo-ops`는 Git 커밋(`dd1b00c8…`)으로 핀되어 있다.
3. **호환 레이어 제거로 인한 파괴적 변경**. v2.3에서 `physicsnemo.compat`과 `PHYSICSNEMO_ENABLE_COMPAT`가 제거돼 v1.x·v2.0 import 경로가 더 이상 동작하지 않는다. 마이그레이션 표를 보고 모든 import를 고쳐야 한다.
4. **실험 API의 변동**. `physicsnemo.experimental`(AeroJEPA, AB-UPT, DeFormer, SMART, ISLA, UQ 등)은 릴리스 사이에 바뀔 수 있다고 README가 명시한다. 실제로 v2.3 커밋 이력에서도 실험 FLARE import 경로 제거·GLOBE 레거시 경로 테스트 이동 같은 정리가 이어진다.
5. **PINN은 축소된 부분집합**. `physicsnemo.sym`은 아카이브된 `physicsnemo-sym`의 핵심 기능만 흡수했고, 마이그레이션 문서는 "아직 옮겨지지 않은 워크플로는 physicsnemo-sym에 의존하라"고 적는다. 기하 라이브러리(`physicsnemo.sym.geometry.*`)는 `physicsnemo.mesh` + PyVista로 대체해야 한다.
6. **PINN 자체의 일반적 난점**. 잔차 손실은 경직(stiff) PDE·다중 스케일·고주파에서 최적화가 어렵고 스펙트럴 편향이 있다는 것이 PINN 문헌의 공통된 보고다. PhysicsNeMo는 도구를 제공할 뿐, 이 난점을 없애는 새 정식화를 제시하지 않는다.
7. **대용량 메모리·데이터 요구**. v2.3의 ISLA 기본 설정은 80 GB GPU 한 장을 채우고, 외부 공력·날씨 예제는 수십 GB에서 수 TB급 데이터셋·체크포인트를 외부에서 받는다. README의 Notice and Disclaimer는 외부 소재의 약관·보안·적합성을 사용자가 직접 확인하라고 명시한다.
8. **벤치마크 수치의 출처**. 이 저장소는 논문·레시피 설정과 테스트를 제공하지만, 모든 모델 패밀리의 통일된 정확도 표를 저장소 안에 갖고 있지는 않다. StormCast 99변수·1시간 스텝, Mesh 속도 6.2–1,068배 같은 수치는 각각 논문의 주장이며 독립 재현은 사용자 몫이다.
9. **문서·체인지로그 드리프트**. `CHANGELOG.md` 최상단이 아직 `2.4.0 - 2026-XX-YY`(미출시)로 열려 있어, HEAD와 마지막 릴리스(v2.3.0) 사이에 문서·코드가 앞서 있을 수 있다. 재현하려면 태그를 고정해야 한다.
10. **이슈 처리량**. 열린 이슈 156건, watchers 64명으로 대규모 기업 프레임워크치고 커뮤니티 응답 대역이 좁다. CONTRIBUTING은 모든 PR을 열린 이슈와 먼저 연결하라고 요구하고, 상당한 변경은 메인테이너 피드백을 기다리라고 못 박는다.
11. **GPU 네이티브 메시의 성능 주장 조건**. 6.2–1,068배 수치는 GB200 한 장·VTK 72스레드 비교 조건이다. 다른 하드웨어·메시 크기·필드 수에서는 배수가 달라질 수 있고, "같은 필드를 읽을 때 8.0배" 같은 조건부 수치를 함께 읽어야 한다.
12. **UQ 도구는 선택적 의존성**. GP 헤드는 `gpytorch`가 없으면 생성 시 설치 오류를 낸다. `natten`(DiT)도 소스 빌드가 필요할 수 있어, 예제별로 별도 설치 부담이 있다.

---

## 5. 연구 및 실무 활용 포인트 (Research Impact)

- **표현별 모델 선택 지도**. 격자(FNO·AFNO), 메시(GNN·VFGN), 점(Transolver·GeoTransolver), 표면+체적(DoMINO), 경계 메시(GLOBE)라는 다섯 표현에 따라 어떤 모델 패밀리를 쓸지 한 표로 정리돼 있다. 새 물리 문제를 받으면 "데이터 표현 → 모델 → 레시피 → 지표" 순으로 고를 수 있는 카탈로그가 그대로 참고 자료가 된다.
- **잘린 푸리에 모드의 해상도 독립성**. FNO의 스펙트럴 합성곱 $K_\phi v = \mathcal{F}^{-1}(R_\phi \cdot \mathcal{F}(v))$에서 학습 가능한 것이 모드별 가중치 $R_\phi(k)$뿐이라는 점은, 같은 연산자를 다른 격자 해상도에서 평가할 수 있게 한다. 다만 비주기 경계에는 `padding`이 필요하고, 4차원 FNO는 `torch.compile`이 막히는 등 구현 제약도 함께 확인해야 한다.
- **샘플 내부 도메인 병렬(ShardTensor)**. "배치 크기 1 미만"에서 고해상도 장을 여러 GPU로 쪼개는 요구는 기상·CFD·구조 해석 모두에 공통이다. `physicsnemo-shard-tensor` 스킬과 `examples/minimal/ShardTensorExamples`는 도메인 병렬 연산에 필요한 halo 교환·다중 GPU 정확도 테스트를 체크리스트로 제공한다.
- **GPU 네이티브 메시와 사용 시점 전처리**. 전처리를 큐레이션에서 한 번만 하지 않고 사용 시점에 GPU로 다시 하는 발상은(예: DrivAerML 하나로 Transolver·GeoTransolver·GLOBE 학습) 데이터셋을 여러 모델·워크플로에 재사용하게 한다. Horvitz-Thompson 가중 셀 샘플링은 불균일 메시에서 unbiased 미니배치를 만드는 공식으로 다른 메시 학습에도 이식된다.
- **생성형 물리 모델의 불확실성**. StormCast형 자기회귀 확산(99 변수·1시간 스텝·26 종관 조건)과 플로 매칭 DiT(CorrDiff-ERA5-HRRR), 순응 예측 캘리브레이터(점별·함수 밴드·리스크 제어)를 조합하면 결정론적 대리 모델이 뭉개는 극단 사건을 확률적으로 다룰 수 있다. 의료·기후처럼 "틀릴 때의 비용"이 큰 영역에서 UQ를 붙이는 기준 구현이 된다.
- **PINN을 물리 정보 미세조정으로 쓰는 법**. 순수 PINN(`ldc_pinns`)뿐 아니라 데이터 학습 위에 물리 잔차·경계 조건을 얹는 PINO·물리 정보 미세조정 예제(`darcy_physics_informed`, `stokes_mgn`)가 있어, 데이터가 일부 있을 때와 전혀 없을 때의 두 경로를 같은 손실식으로 비교할 수 있다.
- **실무 진입점**. GPU 환경에서 `pip install "nvidia-physicsnemo[cu13]"` 뒤, 가장 작은 예제(`examples/minimal/`)나 FNO 코드 스니펫으로 API를 확인하고, 레시피는 `examples/<도메인>/<레시피>` 폴더를 통째로 복사해 Hydra 설정만 바꾸는 방식이 문서의 권장 경로다. 버전 재현에는 v2.3.0 태그를 고정하고, 에이전트에는 `physicsnemo-discover`와 `physicsnemo-shard-tensor` 스킬을 함께 주는 것이 검색·코드 작성 비용을 줄인다. 상업·배포 용도는 Apache-2.0과 외부 데이터·체크포인트의 별도 약관을 구분해 확인해야 한다.
