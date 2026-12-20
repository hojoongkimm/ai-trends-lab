# 🧬 GNM: 인체 두부 전체를 하나의 통계 공간에 담은 3D 파라메트릭 모델 — 부위별 합성 선형 기저(신원 253·표정 383), 내부 해부(눈알·치아·혀)와 729 랜드마크 단안 적합 스택, arXiv:2607.23687

- **Repository**: [google/GNM](https://github.com/google/GNM)
- **Stars**: ⭐ 3,071 (forks 291, watchers 49, open issues 43, created 2026-03-23 14:54 UTC, last push **2026-12-20 03:10 UTC**, 기본 브랜치 `main`, 최근 커밋 `90ba15b` "Add tracing and PyTorch tests for bone-aligned rotations."(2026-12-19 22:02 UTC), 릴리스 `openxr-avatars-v1`(2026-12-16, glTF 2.0 아바타 4종)·`website-assets`(2026-12-17), GitHub 언어 Python, Apache-2.0, 저장소 트리 384개 파일·309개 `.py`·127개 `_test.py`·4개 `.ipynb`, 저장소 크기 380,074 KB·트리 blob 합계 약 49.8 MB). 홈페이지는 [google.github.io/GNM](https://google.github.io/GNM/).
- **Category**: `Deep Learning` / 3D Morphable Model (3DMM), Parametric Human Head, Monocular Fitting & OpenXR Retargeting
- **Project**: Google(Google Research/AR 팀). 기술 보고서 **GNM Head: A Generative aNthropometric Model of the human head**([arXiv:2607.23687](https://arxiv.org/abs/2607.23687), v3 2026-09-11, 저자 33인; 2026-07-28 공개)와 함께 공개된 생태계로, 현재 **GNM Head**(통계 3D 두부 모델)와 **GNM Prediction**(단안 이미지·영상 → 3D 두부 피팅) 두 패키지를 포함한다. 저장소에는 `gnm/shape`(모델 라이브러리)와 `gnm/prediction`(추론·최적화 스택)이 있고, 전체 몸(body) 모델은 로드맵 단계다.
- **License / Runtime**: **Apache-2.0**(연구·상용 모두 허용). **Python 3.12+**(3.12·3.13 테스트). `pyproject.toml` 패키지 버전 `3.0.0`이지만 모델은 `v4.0`(`GNMMajorVersion.V4`, `GNMShapeVariant.HEAD`·`OPENXR_HEAD`). 백엔드는 NumPy(주 구현)·JAX·PyTorch·TensorFlow이며, 렌더링 예제는 Mitsuba(기본 Dr.Jit `llvm_ad_rgb` CPU 백엔드)와 LLVM, 영상 입출력은 `mediapy`·`ffmpeg`, Kaggle 다운로드는 `kagglehub`를 요구한다. 핵심 런타임 의존성은 `absl-py`, `etils`, `jaxtyping`, `numpy`, `scipy`, `opencv-python`, `trimesh`, `rtree`, `opt-einsum`, `tensorflow`, `typeguard==2.13.3`이고, 선택 extras는 `jax`, `pytorch`, `mitsuba`, `predict`(`ai-edge-litert`, `optax>=0.2.4`, `einops` 등), `predict-all`, `all`, `dev`다.
- **Key Themes**: 부위별 합성 선형 기저(신원 253 = 두부 170 + 눈알 3 + 치아 80, 표정 383 = 왼눈 100 + 오른눈 100 + 아래얼굴 150 + 혀 32 + 동공 1), 17,821 정점·4개 관절(목·머리·왼눈·오른눈) 선형 블렌딩 스키닝(LBS), 2구 모델 눈알(공막 반지름 14.6 mm, 각막·융륜 반지름 분포), 치아 5,000 합성 표본, 혀 약 2.5K 자세, 부분별 비중심 PCA와 좌우 거울 대칭, GLR(729 랜드마크 + 불확실성)·GMR(ViT-L 3D 파라미터 회귀)·JAX Fitter(충돌·점성 입술·시간 평활)의 4단계 예측 스택, 68개 OpenXR 블렌드셰이프 매퍼(2.58 MiB MLP), 이중 CVAE 의미 샘플러, UDIM 1001–1007 텍스처 레이아웃

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

3D Morphable Model(3DMM)은 얼굴 형상·표면을 저차원 잠재 공간으로 요약해 애니메이션, 렌더링, 복원, 생성형 비전 모델의 공간 조건 신호로 쓰여 왔다(Blanz & Vetter 1999). 그런데 공개된 기존 모델 — FLAME, Basel Face Model(BFM), Large Scale Face Model(LSFM), Universal Head Model — 은 대체로 세 가지 구조적 한계를 공유한다.

1. **속 빈 껍데기(hollow shell) 문제**. 대부분 바깥 피부 표면만 모델링하고 **구강 내부의 치아·잇몸·혀와 안구 내부 구조의 공막·각막·홍채·동공**을 거의 다루지 않는다. 입을 크게 벌린 표정, 발음 시 혀·치아의 협응, 응시에 따른 동공 확장을 표현할 기하학적 근거가 없어, 2D 생성 모델·신경 렌더링(3D Gaussian Splatting, NeRF)·음성 기반 토킹 헤드에서 입안이 부정확해지고 비언어 단서(입술·혀 조음) 제어가 불가능해진다.
2. **전역 PCA의 결합 변형**. 전통적 전역 PCA는 얼굴 한 부위를 바꾸면 두개골·눈꺼풀까지 원치 않게 함께 변하고, 안구·치아 같은 독립 해부 부위를 같은 통계 공간에 섞기 어렵다. 신경 파라메트릭 모델(NPHM, imHead, Shape Transformer, AIM 등)은 위상 변화와 고주파 디테일을 잘 다루지만 잠재 공간이 블랙박스여서 "치아 정렬만", "동공 확장만"처럼 지정하는 의미론적 제어가 불가능하다.
3. **단안 영상에서의 피팅 견고성**. 단일 RGB 이미지·단일 시점 영상에서 3DMM 파라미터를 풀 때, 조명·가림·극단 표정·입안 가림 때문에 2D 랜드마크 신뢰도가 무너진다. 기존 파이프라인은 외부 얼굴 표면에만 랜드마크를 두어 혀·치아 같은 가려진 내부를 추정할 신호가 부족하고, 프레임 간 떨림과 충돌(피부 vs 눈알/치아/혀) 제약도 없다.
4. **제어 인터페이스의 부재**. PCA 계수는 통계적으로는 직교해도 의미가 없다. 애니메이터가 "행복 70% + 놀람 30%" 같은 합성 표정이나 "아시아 남성" 같은 인구통계 조건으로 샘플링하고, 그 결과를 실시간 XR 런타임의 표준 블렌드셰이프(OpenXR `XR_ANDROID_face_tracking` 68채널)로 내보내는 사상이 없으면 산업 파이프라인에 붙지 않는다.

GNM은 이 네 병목을 한 생태계에서 다룬다. (i) 22대 다시점 카메라와 14개 조명으로 수집한 고해상도 3D 스캔(약 5,000명, 약 150,000 표본)과 예술가 제작 합성 자산(치아 5,000개, 혀 약 2.5K 자세, 두개골 보완용 200개 두부 메시, 안구 2구 모델 10,000 단면)을 결합해 **두부·눈알·치아·혀·동공을 하나의 선형 통계 공간**에 넣는다. (ii) 신원 기저를 두부·눈알·치아 세 조각으로, 표정 기저를 왼눈 주위·오른눈 주위·아래얼굴·혀·동공 다섯 조각으로 쪼개 지역화된 직교 PCA와 좌우 대칭을 얻는다. (iii) GLR→GMR→Fitter→OpenXR 매퍼의 4단계 추론 스택으로 단안 이미지·영상을 3D 메시와 68채널 블렌드셰이프로 바꾼다. (iv) 이중 CVAE 의미 샘플러로 이산 인구통계·행동 기반 표정 클래스와 연속 보간을 제공한다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 생태계 구성과 4단계 예측 파이프라인

| 패키지/구성 | 위치 | 입력 → 출력 | 핵심 정식화·상수 |
| :--- | :--- | :--- | :--- |
| **GNM Head** | `gnm/shape` | 신원 $\boldsymbol{\beta}\in\mathbb{R}^{253}$, 표정 $\boldsymbol{\phi}\in\mathbb{R}^{383}$, 관절 회전 $\boldsymbol{\theta}\in\mathbb{R}^{4\times 3}$, 이동 $\boldsymbol{\tau}\in\mathbb{R}^{3}$ → 17,821 정점 메시 | 부위별 합성 PCA 기저 + 선형 관절 회귀 + LBS(식 1–6) |
| **GLR** (GNM Landmark Regressor) | `gnm/prediction/predictors/landmarks` | 448×448 RGB 크롭 → 729개 2D 랜드마크(얼굴 663 + 혀 66) + 점별 분산 | ViT-L(TIPSv2 사전학습, 약 1.59 GB) 또는 ViT Edge XXS(약 33 MB), TFLite fp32 |
| **GMR** (GNM Mesh Regressor) | `gnm/prediction/predictors/gmr` | 252×252 RGB 크롭(+선택적 3×3 카메라 내참) → 신원 253·표정 383·회전 4×3·이동 3 | ViT-L(TIPSv2) + 파라미터 그룹별 전용 토큰의 크로스 어텐션 디코딩 헤드, 약 1.87 GB TFLite |
| **Fitter** (`FirstOrderFitter`) | `gnm/prediction/fitter` | GLR 랜드마크 + GMR 초기값 → 정제된 GNM 파라미터(단일 이미지/다중 이미지/영상) | JAX 최적화, 식 (7)의 4개 에너지 항 + 해부학적 충돌·점성 입술·동시성 제약 |
| **OpenXR 매퍼** | `gnm/shape/conversion/openxr` | 383차 PCA 표정 → 68개 `XR_ANDROID_face_tracking` 블렌드셰이프([0,1]) | 2.58 MiB MLP(TFLite), 역방향은 정규화 최소제곱, 눈 응시는 눈 관절 회전에서 계산 |
| **Semantic Sampler** | `gnm/shape/semantic_sampler.py` | 인구통계(성별 2 × 민족 4) 또는 표정 클래스 20 → 신원/표정 PCA 계수 | 이중 CVAE(MLP, 잠재 64차원), L1 재구성 + KL 주기적 어닐링 + mixup |

파이프라인은 **GLR로 729개 조밀 2D 랜드마크와 불확실성을 뽑고 → GMR로 초기 신원·표정·포즈·카메라 공간 이동을 회귀하고 → Fitter가 랜드마크 재투영과 사전분포·해부 제약·시간 평활로 정제하며 영상 전체에 공유 신원 하나를 풀고 → OpenXR 매퍼가 표정을 68채널로 사상**하는 순서다. GLR·GMR은 TFLite 배포 모델로 정적 배치 1이고, `from_remote`가 첫 사용 시 Hugging Face·Kaggle·HTTP CDN에서 체크포인트와 `metadata.json`을 받아 캐시한다.

### B. GNM Head의 정식화 — 부위별 합성 선형 기저와 LBS

모델은 $\mathcal{M}(\Theta;\Psi):\mathbb{R}^{|\Theta|}\to\mathbb{R}^{N_V\times 3}$로 정의된다. 파라미터 $\Theta=(\boldsymbol{\beta},\boldsymbol{\phi},\boldsymbol{\theta},\boldsymbol{\tau})$, 고정 모델 데이터 $\Psi=(\mathbf{T},\mathbf{J},\mathbf{I},\mathbf{E},\mathbf{Q},\mathbf{W},\mathbf{p})$이며, 각각 템플릿 메시 $\mathbf{T}\in\mathbb{R}^{N_V\times 3}$, 템플릿 관절 위치 $\mathbf{J}\in\mathbb{R}^{K\times 3}$, 신원 기저 $\mathbf{I}$, 표정 기저 $\mathbf{E}$, 관절 위치 신원 기저 $\mathbf{Q}$, LBS 가중치 $\mathbf{W}\in\mathbb{R}^{K\times N_V}$, 운동 사슬 정의 $\mathbf{p}\in\mathbb{Z}^{K}$다.

바인드 포즈 정점은 템플릿에 신원·표정 오프셋을 더해 만든다.

$$
\mathbf{V}_B=\mathbf{T}+\sum_{i=1}^{|\boldsymbol{\beta}|}\beta_i\mathbf{I}_i+\sum_{j=1}^{|\boldsymbol{\phi}|}\phi_j\mathbf{E}_j
$$

관절 위치도 신원 계수에 따라 변한다.

$$
\mathbf{J}(\boldsymbol{\beta})=\mathbf{J}_0+\sum_{i=1}^{|\boldsymbol{\beta}|}\beta_i\mathbf{Q}_i,\qquad \mathbf{Q}_i=\mathfrak{R}\mathbf{I}_i
$$

여기서 $\mathfrak{R}\in\mathbb{R}^{K\times N_V}$는 템플릿 메시에서 관절을 회귀하는 선형 관절 회귀기로, $\lVert\mathfrak{R}\mathbf{T}-\mathbf{J}\rVert_{\mathrm{Frob}}$ 최소화에 희소성·좌우 대칭 정규화를 붙여 구한다. 최종 정점은 표준 선형 블렌딩 스키닝이다.

$$
\mathbf{v}^{(i)}=\sum_{k=1}^{K}w_{k,i}\ \mathbf{X}_k\ \mathcal{H}(\mathbf{V}_{B,i})
$$

여기서 $\mathcal{H}(\mathbf{v})=(\mathbf{v}^{\top},1)^{\top}$는 동차 좌표 확장이고 $\mathbf{X}_k\in\mathbb{R}^{4\times 4}$는 운동 사슬을 따라 전파된 관절별 전역 변환이다. 토폴로지는 $N_V=17{,}821$ 정점, 관절은 $K=4$(목·머리·왼눈·오른눈)이며, 블렌드 가중치와 운동 사슬은 예술가가 수작업으로 설계하고 템플릿 관절 위치는 예술가가 배치한다.

**합성 선형 기저.** 정점 단위 전역 PCA 대신 해부 부위별로 기저를 잘라 쌓는다.

$$
\mathbf{I}=\mathbf{I}^{(\mathrm{head})}\ \Vert\ \mathbf{I}^{(\mathrm{eye})}\ \Vert\ \mathbf{I}^{(\mathrm{teeth})}
$$

$$
\mathbf{E}=\mathbf{E}^{(\mathrm{left\ eye})}\ \Vert\ \mathbf{E}^{(\mathrm{right\ eye})}\ \Vert\ \mathbf{E}^{(\mathrm{lower\ face})}\ \Vert\ \mathbf{E}^{(\mathrm{tongue})}\ \Vert\ \mathbf{E}^{(\mathrm{pupil})}
$$

| 기저 | 영역 | 성분 수 | 구성 방법 |
| :--- | :--- | ---: | :--- |
| 신원 $\mathbf{I}$ | head | 170 | 중립 표정 메시 Procrustes 정렬 후 표준 PCA, 눈알 정점 0 처리 후 눈꺼풀 접촉을 위해 부위별 강체 이동 역채움, 약 99% 분산 |
| 신원 $\mathbf{I}$ | eye | 3 | 2구 모델의 각막 반지름 $r_c$·융륜 반지름 $r_l$을 생리 분포에서 샘플링한 10,000개 2D 단면 폴리라인 PCA → 극좌표 보간으로 3D 내·외부 안구 메시에 전사 |
| 신원 $\mathbf{I}$ | teeth | 80 | 치아별 리깅 템플릿에서 절차적으로 만든 합성 치열 5,000개($N_T=5{,}000$)의 PCA, 약 99% 분산 |
| 신원 합계 | — | **253** | README·모델 카드와 일치 |
| 표정 $\mathbf{E}$ | left eye / right eye | 100 / 100 | 영역 가중 마스크 $S_r\in[0,1]^{3N_V}$를 곱한 비중심 PCA(중립 얼굴이 계수 0이 되도록), 왼눈을 계산해 수직면으로 거울 복사 |
| 표정 $\mathbf{E}$ | lower face | 150 | 아래얼굴 영역 비중심 PCA, 턱·아래 치아 운동을 포함 |
| 표정 $\mathbf{E}$ | tongue | 31 + `tongue_mean` 1 | 혀 리그를 실제 표정 등록과 희소 3D 키포인트에 적합해 만든 약 2.5K 표본의 중심 PCA, 평균을 첫 성분으로 흡수해 계수 0에서 입안에 감춰진 중립 혀가 되게 함 |
| 표정 $\mathbf{E}$ | pupil | 1 | 수작업 기하 기저: 계수 $-3$에서 동공 반지름 0, $0$에서 홍채 반지름의 절반, $+3$에서 홍채 전체 |
| 표정 합계 | — | **383** | 논문 Table 1은 tongue를 31로만 세어 합계 382로 적었으나, 저장소 테스트는 `tongue_mean`을 별도 성분으로 세어 383을 요구함 |

각 PCA 성분은 고유벡터에 고유값을 곱해 분산 비례 스케일을 맞춘다(직교하지만 단위 길이는 아님). 그래서 신원·표정 계수의 유효 범위가 통일되고, 0 계수가 완전한 중립 얼굴이 된다. 논문 식으로는 $\mathbf{b}_i=\mathcal{F}^{-1}(\overline{\mathbf{b}}_i\lambda_i)$다. 신원 기저는 정점별로 눈알을 0으로 만든 뒤 PCA하고, 각 성분이 만드는 양·음 경계 변형에서 눈꺼풀에 가장 잘 맞는 눈알 강체 이동을 찾아 다시 채워 넣는다. 표정 기저는 부위별로 직교하지만 인접 영역 마스크가 조금 겹쳐 경계에서 선형 혼합된다.

**눈알 2구 모델.** 공막 구(반지름 $r_s\approx 14.6$ mm, 고정)와 각막 구(반지름 $r_c$)의 중심을 잇는 광축으로 정의한다. 생리 분포는 융륜 반지름 $r_l\sim\mathcal{N}(6.0,0.44^2)$ mm, 각막 반지름 $r_c\sim\mathcal{N}(8.5,0.73^2)$ mm이고, 각막의 미묘한 곡률은 합성 데이터의 LED 반사(glint)와 시선 추정에 직접 영향을 주므로 신원 공간에 포함한다. 양쪽 눈은 같은 $\mathbf{I}^{(\mathrm{eye})}$와 $\mathbf{E}^{(\mathrm{pupil})}$ 계수를 공유해 좌우 대칭이다.

**템플릿·치아·혀 초기 배치.** 템플릿 치아는 치아 데이터셋 평균으로 교체하고, 눈알 위치는 눈꺼풀에 맞게 최적화한다. 신원 변화에 따른 치아·혀의 강체 이동은 각 신원 성분이 만드는 위·아래 입술 내측 정점의 평균 변위로 근사해 채워 넣고, 턱 운동에 따른 아래 치아·혀는 아래입술·턱 정점 군의 Procrustes 6자유도 변환을 복사한다.

### C. 데이터 기반과 등록 파이프라인

- **캡처 시스템**: 6144×4096 ZCam E2 S6G 카메라 22대, 제어 조명 14개, 수평 약 150°·수직 약 60° 시야, 다시점 깊이 정제 파이프라인.
- **규모**: 약 5,000명 이상, 1인당 다수 정적 표정으로 총 약 150,000 표본(10개 유형의 표준 viseme, 입술 움직임, 감정, 혀 운동, 턱 측방, 윙크·찡그림, 시선, 눈썹, 볼 변형 등), 하루 약 10,000 표본 처리 파이프라인.
- **등록**: FLAME처럼 등록과 모델 구축을 번갈아 하는 반복 공동 등록(iterative coregistration). Mitsuba 비음영 역렌더링 + edge sampling 가시성 그래디언트로 GNM 파라미터·정점 오프셋·RGB 텍스처를 동시에 최적화하고, RGB·법선·의미론 분할 L1, RGB SSIM, UV 공간 SSIM(비중립 표정의 표면 미끄러짐 억제), 정점 오프셋 L2, 그래프 라플라시안 L2, 자기교차 방지 손실을 쓴다. 가려진 치아·혀는 주로 조밀 랜드마크에 의존한다.
- **두개골 보완**: 정면 캡처로는 머리카락에 가려 두개골을 직접 잴 수 없으므로, 예술가가 조각한 두부 메시 200개로 보조 모델을 만들어 교차 영역 잠재 공간 회귀(Ploumpis et al. 2019)로 생리적으로 그럴듯한 두개골을 채운 뒤 비강체 변형으로 원래 등록에 되돌린다.
- **평가 데이터**: 학습에서 제외한 고해상도 3D 스캔 **15,000개**, 그리고 GLR·GMR·매퍼 평가용으로 149명(여 75·남 74)의 다시점 스튜디오 영상 **7,282 시퀀스·52,283 프레임**.
- **문서·라이선스**: 모든 모델은 동의받은 데이터 또는 합성 데이터만 사용했고, 파라미터는 개인 식별용이 아니라 3D 복원·피팅·애니메이션용이라고 명시한다. GLR·GMR에서 멤버십 추론 공격(MIA) 테스트로 학습 데이터 암기 위험이 낮다고 보고한다.

### D. GLR·GMR — 조밀 랜드마크와 피드포워드 3D 초기화

- **GLR**은 448×448 크롭에서 729개 점(얼굴 663 + 혀 66, `dense_663_with_tongue`)의 픽셀 좌표와 등방 분산(`landmarks_variances`, 픽셀$^2$)을 낸다. ViT-L(TIPSv2 사전학습) 버전은 약 1.59 GB, ViT Edge XXS(처음부터 학습) 버전은 약 33 MB다. `metadata.json`(약 75 KB)에 크롭 설정(확장 계수 0.2), GNM v4 정점 인덱스 729개, 연결 간선 637개가 들어 있다.
- **검출기**: `IterativeDetector`는 최대 3회 패스, 수렴 IoU 0.95로 ROI를 반복 정제하고, `SlidingWindowDetector`는 `min(H,W)` 대비 배율 (0.75, 1.0, 1.25), 겹침 0.8, 패딩 0.2, NMS IoU 0.1로 어려운 이미지를 탐색한다. 두 검출기 모두 랜드마크 불확실성 평균으로 신뢰도 $1/(1+\bar{\sigma})$를 매긴다.
- **불확실성 추적**: `LandmarkTracker`는 프레임마다 검출하지 않고, ROI 정규화 분산의 지정 백분위수(기본 100.0%)가 이전 유효 프레임 대비 급증하면(분산 스파이크) 신뢰도를 떨어뜨려 재검출을 유도한다. `ConfidenceTracker`는 프레임별 최고 신뢰도 상자를 한 트랙으로 묶는다.
- **GMR**은 252×252 크롭을 ViT-L(TIPSv2)로 인코딩하고, 파라미터 그룹마다 전용 토큰을 두는 트랜스포머 크로스 어텐션 디코딩 헤드로 `identity.coefficients`[1,253], `expression.coefficients`[1,383], `rotations.rotmats`[1,4,3,3], `translation.camera`[1,3]을 낸다. 기본 서명 `inference`는 이미지만 받고, `inference_with_camera_to_image` 서명은 3×3 핀홀 내참 행렬을 추가로 받는다.

### E. Fitter — 4개 에너지 항과 해부학적 제약

Fitter는 GMR 추정을 시작점으로 조밀 2D 랜드마크에 대해 파라미터(신원·표정·관절 회전·이동·선택적 카메라 내참)를 정제한다. 논문의 목적함수는 다음과 같다.

$$
E_{\mathrm{total}}=w_{\mathrm{lan}}E_{\mathrm{lan}}+w_{\mathrm{prior}}E_{\mathrm{prior}}+w_{\mathrm{anat}}E_{\mathrm{anat}}+w_{\mathrm{temp}}E_{\mathrm{temp}}
$$

- $E_{\mathrm{lan}}$: 가중 2D 랜드마크 재투영 오차(기본 가중 2.0, L2 강건화 함수, 영점 가중 정규화 옵션).
- $E_{\mathrm{prior}}$: 신원·표정 계수 L2 사전. 기본 신원 가중 $10^{-3}$(치아 영역 100배 가중 기본값), 표정 가중 $5\times 10^{-2}$.
- $E_{\mathrm{anat}}$: 자기교차 방지 해부 제약 — `EyeballCollisionLoss`(가중 1.0, 공막 반지름·각막 융기 기반 표면 거리), `StickyLipsLoss`(가중 $10^{-3}$, 입술 간격 `gap_size` 이하에서 평면 거리 페널티), 볼록 껍질 교차 테스트(`ConvexHullTest`, 입안 혀/치아 충돌 검사). 논문은 피부-눈알, 피부-구강(치아·혀·잇몸) 자기교차 페널티라고 설명한다.
- $E_{\mathrm{temp}}$: 영상용 시간 항 — 정점 속도·가속도(기본 가중 $5\times 10^4$), 관절 회전·이동·표정의 유한차분 평활.

시나리오 4종과 기본 스케줄(`presets.py`)은 다음과 같다.

| 시나리오 | 프리셋 | 단계 구성 | 파라미터 공유 |
| :--- | :--- | :--- | :--- |
| `SINGLE_PERSON_IMAGE` | `single_image_preset()` | full_fine_tuning 2,000스텝 | 한 사람·한 프레임 |
| `SINGLE_PERSON_IMAGES` | `same_person_preset()` | full 2,000스텝 | 신원 공유, 이미지별 표정·포즈 |
| `INDEPENDENT_IMAGES` | `independent_images_preset()` | rigid_alignment 200스텝 → independent_fitting 1,800스텝 | 이미지별 독립 인물 |
| `SINGLE_PERSON_VIDEO` | `video_preset()` | calibration 2,000스텝(균일 키프레임 최대 100장) → temporal_fitting 2,000스텝/청크(청크 65프레임, 겹침 1, 겹침 고정) | 신원·초점거리 고정, 프레임별 표정·포즈 |

학습률은 5% 선형 워밍업 후 코사인 감쇠($10^{-3}\to3\times10^{-2}\to6\times10^{-4}$), 옵티마이저는 Adam이다. PnP 초기화(`GNMPnPInitializer`)와 영상에서의 카메라 내참 추정을 지원한다.

### F. OpenXR 변환과 의미 샘플러

**OpenXR 매퍼.** 383차 PCA 표정을 68개 `XR_ANDROID_face_tracking` 블렌드셰이프(안면 63 + 혀 5, 값 $[0,1]$)로 사상하는 2.58 MiB MLP TFLite 모델이다. 8개 `eyes_look_*` 응시 채널은 0으로 마스킹되고, 응시는 GNM 눈 관절 회전을 `EyeLookConverter`에 넣어 채운다. 역방향 OpenXR→PCA는 GNM `HEAD` 기저와 `OPENXR_HEAD` 기저 사이의 정규화 최소제곱 사영이다. 영상용 후처리기로 선택적 시간 평활, 혀, 윙크(`EyeWinkPostprocessor`)가 상태를 유지하며 프레임별로 적용된다. 오픈소스 릴리스에는 68채널 리그를 갖춘 glTF 2.0 아바타 4종(`openxr-avatars-v1`)도 제공된다.

**의미 샘플러(이중 CVAE).** 신원 샘플러는 조건 벡터 $\mathbf{c}_{\mathrm{id}}$와 표준정규 잠재 $\mathbf{z}$를 받아 신원 계수를, 표정 샘플러는 표정 조건 $\mathbf{c}_{\mathrm{exp}}$로 표정 계수를 생성한다.

$$
\boldsymbol{\beta}=f_{\mathrm{id}}(\mathbf{z}_{\mathrm{id}},\mathbf{c}_{\mathrm{id}}),\qquad \boldsymbol{\phi}=f_{\mathrm{exp}}(\mathbf{z}_{\mathrm{exp}},\mathbf{c}_{\mathrm{exp}})
$$

| 항목 | 신원 샘플러 | 표정 샘플러 |
| :--- | :--- | :--- |
| 인코더 MLP | 3층(256, 128, 64), ReLU, 마지막 선형 | 4층(512, 128, 256, 64) |
| 잠재 차원 | 64 | 64 |
| 조건 벡터 | 성별 2클래스 + 민족 4클래스 원-핫 6차원 | 20개 행동 기반 표정 클래스 원-핫 20차원 |
| 학습 표본 | 12K | 12K |
| 정규화 | L1 재구성 + $w_{\mathrm{KL}}$ KL, 4,000스텝에 0→0.05 주기적 어닐링, 조건 mixup $\lambda\sim\mathrm{Beta}(0.2,0.2)$ | 동일 |

조건 벡터를 인코더·디코더 입력에 모두 이어 붙이는 대칭 CVAE이고, 손실은 $\mathcal{L}_{\mathrm{CVAE}}=\mathcal{L}_{\mathrm{recon}}+w_{\mathrm{KL}}\mathcal{L}_{\mathrm{KL}}$이다. L1 재구성을 쓰는 이유는 극단 표정·날카로운 해부 경계의 고주파를 뭉개지 않기 위해서고, 사후 붕괴(posterior collapse)를 막기 위해 KL 가중을 키우는 주기적 어닐링을 쓴다. 조건 mixup이 이산 조건 간 연속 보간(예: 민족 40%/60%, 행복 70% + 놀람 30%)을 자연스럽게 만든다.

### G. 텍스처 좌표 — UDIM 1001–1007

Mari UDIM 관례 $1001+u+10v$로 영역마다 타일을 하나씩 배정해 서로 다른 해상도의 텍스처를 허용한다(예: 피부 2048×2048, 눈 128×128). 타일은 피부(1001), 왼눈 내부(1002)·외부(1003), 오른눈 내부(1004)·외부(1005), 위·아래 치아 및 잇몸(1006), 혀(1007)다. 레거시 `quad_uvs`/`triangle_uvs`는 모든 영역을 단위 정사각형에 겹쳐 두어 단일 텍스처로는 쓸 수 없고 새 코드에는 UDIM 좌표를 권장한다.

### H. 실행 커맨드(README·코드 기준)

```bash
# 저장소 클론과 설치 (전체 생태계)
git clone https://github.com/google/gnm.git
cd gnm
pip install -e ".[all]"          # 또는 .[predict-all], .[shape-all], .[jax], .[pytorch], .[mitsuba]

# 모델 로드와 기본 메시 생성 (첫 실행 시 원격 CDN에서 .npz 다운로드·캐시)
python - <<'PY'
import numpy as np, trimesh
from gnm.shape import gnm_numpy
gnm = gnm_numpy.GNM.from_remote(version=gnm_numpy.GNMMajorVersion.V4,
                                variant=gnm_numpy.GNMVariant.HEAD)
v = gnm(np.zeros(gnm.identity_dim), np.zeros(gnm.expression_dim),
        np.zeros((gnm.num_joints, 3)), np.zeros(3))
trimesh.Trimesh(v, gnm.triangles, process=False).export("gnm_head.obj")
PY

# GNM Prediction: 예제 스크립트(기본 입력은 번들 합성 샘플)
python gnm/prediction/examples/run_landmarks_on_image.py --output=landmarks.png
python gnm/prediction/examples/run_gmr_on_image.py --output=gmr.png
python gnm/prediction/examples/fit_gnm_to_image.py --output=fit.png
python gnm/prediction/examples/fit_gnm_to_video.py --output=fit.mp4 --max_frames=60

# 데모 노트북(저장소 포함)
# gnm/shape/demos/gnm_head_demo.ipynb, semantic_gnm_demo.ipynb
# gnm/prediction/demos/gnm_prediction_demo.ipynb
# gnm/shape/conversion/openxr/demos/openxr_conversion_demo.ipynb
```

렌더링 예제는 Mitsuba의 `llvm_ad_rgb` CPU 백엔드를 쓰므로 LLVM이 필요하다(macOS는 Homebrew LLVM의 `libLLVM.dylib`를 `DRJIT_LIBLLVM_PATH`로 지정, Windows는 conda-forge `libllvm-c19` 또는 공식 LLVM 설치 후 `LLVM-C.dll` 지정, NVIDIA GPU에서는 `device=RenderDevice.GPU`로 우회). 영상 예제는 `ffmpeg`가 PATH에 있어야 한다.

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 본질적 평가 — 새로운 형상 일반화와 특이성(논문 Table 2·Table 3)

평가는 FLAME과의 공통 얼굴 영역으로 제한한다(FLAME에는 구강 내부·치아·혀·잇몸이 없고 몸통도 덜 포함). FLAME은 턱을 선형 기저로 모델링한 변형 `FLAME (w/o Jaw)`와 턱 관절 LBS 변형 `FLAME` 두 가지를 쓴다. 대상 스캔 15,000개 각각에 대해 2단계로 적합한다: ① 등록 메시에 L2 손실로 5,000스텝(Adam, 학습률 $10^{-3}$) 적합해 초기화하고, ② 대상 스캔 표면에 대한 최근접 점-표면 제약으로 정규화 없이 5,000스텝 추가 정제한다. FLAME을 GNM 템플릿에 정렬하는 밀집 베리센트릭 사상의 평균 거리는 0.02 mm 미만이다.

| 방법 | 평균(mm) | 중앙값(mm) | 표준편차(mm) |
| :--- | ---: | ---: | ---: |
| FLAME (w/o Jaw) | 0.968 | 0.779 | 0.729 |
| FLAME | 0.971 | 0.780 | 0.734 |
| **GNM** | **0.748** | **0.623** | **0.529** |

15,000개 스캔에서 GNM은 평균 스캔-대-메시 거리를 0.748 mm로, FLAME의 0.971 mm 대비 약 23% 줄였다. 영역별 오차 분석에서도 모든 얼굴 부위에서 GNM이 낮았고, 특히 입을 크게 벌린 극단 표정에서 아래얼굴의 위상적 오류(빨간 핫스팟)를 없앴다. 신원·표정 성분 수를 늘릴수록 오차가 더 빨리 낮아지는 일반화 곡선(논문 Figure 13)으로 더 높은 압축성을 보였고, 특이성은 $\boldsymbol{\beta}\sim\mathcal{N}(\mathbf{0},\mathbf{\Sigma})$에서 샘플링한 2,000개 중립 두부의 평가 DB 최근접 표면 거리 평균으로 측정해 GNM이 FLAME보다 낮았다(낮을수록 해부학적으로 그럴듯한 표본을 만든다는 뜻).

### B. 단안 합성 이미지 피팅 비교(논문 Table 3)

2,000개 합성 이미지에 대해 GT 2D 표면 랜드마크 7,000개를 동일 최적화 파이프라인(GNM·FLAME 공통)에 넣어 적합했다. 랜드마크 검출 오차가 없는 조건이라 모델 표현력만 비교한다.

| 방법 | 평균(mm) | 중앙값(mm) | 표준편차(mm) |
| :--- | ---: | ---: | ---: |
| FLAME | 2.172 | 2.086 | 0.458 |
| **GNM** | **1.683** | **1.589** | **0.591** |

다시점 스튜디오 캡처 적합과 야생(in-the-wild) 단안 이미지 적합에서는 정성적으로, GNM이 치아 배열·혀 내밀기·비대칭 눈 운동·큰 입 벌림 같은 극단 비선형 표정을 복원함을 보였다. FLAME은 입안 구조가 없어 핫스팟 오차가 남는다.

### C. GNM Prediction 모델의 공개 수치(모델 카드 기준)

| 모델 | 평가 지표 | 전체 | 성별(여 vs 남) | 기타 슬라이스 |
| :--- | :--- | ---: | :--- | :--- |
| GLR-Small (ViT Edge XXS, 33 MB) | 2D MPPE(px) | — | 2.36 vs 2.40 | 민족×성별 2.16–2.78 · 연령×성별 2.26–2.66 · 피부톤(Monk 1–10) 2.25–2.87 |
| GLR-Large (ViT-L, 1.59 GB) | 2D MPPE(px) | — | 1.79 vs 1.81 | 민족×성별 1.64–2.05 · 연령×성별 1.73–2.08 · 피부톤 1.74–2.19 |
| GMR Head (ViT-L, 1.87 GB) | 2D MPPE(px, 시퀀스 수준) | — | 6.72 vs 6.81 (중앙값 6.43 vs 6.62, $p=0.1379$) | 민족×성별 중앙값 5.91–7.03 · 연령×성별 6.32–7.61 · 피부톤 6.07–7.24 |
| GMR Head | 3D MPVE(mm, 프레임 수준) | 6.00 (root-aligned) · 3.06 (neutral-pose) | — | 7,282 시퀀스·52,283 프레임 |
| OpenXR 매퍼 (2.58 MiB) | 전체 두부 정점 RMSE(mm) | 평균 1.442 · 중앙값 1.156 | 1.38 vs 1.47 ($p=0.276$) | 민족×성별 중앙값 0.96–1.35 · 연령×성별 1.06–1.31 · 피부톤 1.00–1.34 |

OpenXR 매퍼의 CPU 추론 속도(AMD EPYC 7B13, C++ LiteRT + XNNPACK, 100회 워밍업·2,000회 계측)는 4스레드에서 중앙값 **0.046 ms**(21,739 FPS), 1스레드 0.058 ms(17,241 FPS)로 가장 빠르고, 32스레드 0.184 ms·64스레드 0.356 ms로 과도한 스레드에서 동기화 오버헤드가 커진다. 매퍼 학습에는 다시점 스튜디오 203,852프레임과 합성 OpenXR·혀 자세 데이터가 쓰였고, 평가는 149명·91개 표정 스텝의 7,282개 홀드아웃 표본에서 했다.

### D. 구조적 비교 — 기존 3DMM·신경 두부 모델·부위별 자산

| 축 | GNM | FLAME·BFM·LSFM (전통 3DMM) | 신경 두부 모델(NPHM·imHead·Shape Transformer·AIM) | 부위별 자산(치아·혀·눈 모델) |
| :--- | :--- | :--- | :--- | :--- |
| 해부 범위 | 피부 + 목 + 눈알(각막·공막·홍채·동공) + 치아·잇몸 + 혀 | 주로 바깥 피부; FLAME은 목·턱·눈알 관절 | 위상 변화·고주파에 강하나 치아·눈알이 부피에 baked 되기 쉬움 | 개별 부위만, 통합 유체 없음 |
| 기저 구조 | 부위별 합성 선형 PCA(신원 3조각·표정 5조각) + 4관절 LBS | 전역 PCA + (FLAME) 4관절 LBS | 암묵적 신경 잠재 공간 | 부위별 PCA·리그 |
| 지역 제어 | 부위별 마스크로 의미 누출 차단, 좌우 정확 대칭 | 전역 결합 변형 존재 | 블랙박스로 "치아 정렬만" 지정 곤란 | 부위별 가능, 통합 제어 불가 |
| 의미론적 샘플링 | 이중 CVAE(성별·민족 6차원 / 표정 20클래스) + 연속 보간 | 없음(평균·분산 샘플링만) | 데이터 기반 클러스터링 의존 | 없음 |
| 단안 피팅 | GLR 729점 + GMR + JAX Fitter(충돌·점성 입술·시간) | 외부 랜드마크 최적화 | 별도 학습 파이프라인 | 해당 없음 |
| 실시간 표준 | OpenXR 68블렌드셰이프 + glTF 아바타 | 자체 계수 | 자체 잠재 | 개별 |
| 라이선스·공개 | Apache-2.0, 코드·모델·기술 보고서 공개 | 모델별 라이선스 제한 | 연구 논문 다수, 코드 공개 편차 | 각기 상이 |

### E. 재현성 자산과 엔지니어링 규모

- **테스트·CI**: 저장소 트리에 Python 테스트 파일 127개(`*_test.py`)와 노트북 4개가 있고, GNM Shape·GNM Prediction 각각 Linux·macOS·Windows CI와 린트 워크플로 배지가 README에 걸려 있다. GNM Shape는 NumPy·JAX·PyTorch·TensorFlow 4개 백엔드 결과 일치를 테스트하고, Prediction은 검출기·추적기·피터·카메라·OpenXR 변환을 단위 테스트한다.
- **백엔드 추상화**: `gnm_xnp.py`(etils.enp)가 백엔드 중립 구현을 제공하고 `gnm_numpy.py`·`gnm_jax.py`·`gnm_pytorch.py`·`gnm_tensorflow.py`가 파사드다. 텐서 형태, 관절 회전 프레임(`world_aligned`·`bone_aligned`), 정점 그룹, UDIM, 변형 리그(`gnm_deformation_rig.py`)를 데이터 스키마(`GNM_DATA_ATTRIBUTES`)로 검증한다.
- **최근 변화**: 2026-12-17 GNM Prediction 첫 공개, 12-16 OpenXR 데모 아바타 릴리스, 12-19에는 뼈 정렬 회전(bone-aligned rotations)과 PyTorch 변형 리그 테스트 추가가 이어지는 등 활발히 정비 중이다.
- **커뮤니티 규모**: 스타 3,071·포크 291(2026-12-20 03:xx UTC 조회), 생성 2026-03-23, 열린 이슈 43건.

---

## 4. 한계점 및 실패 모드 (Limitations & Trade-offs)

1. **머리(Head)만 공개, 몸 전체는 로드맵**. README가 밝히듯 현재 오픈소스 릴리스는 GNM Head와 GNM Prediction뿐이고, GNM Body·추가 통계 모델은 아직 나오지 않았다. 두부·목까지만 포함하며 몸·손·의상은 범위 밖이다.
2. **신원 기저 모델 파일 Hugging Face 저장소의 접근 제한 가능성**. 2026-12-20 확인 시 `google/gnm-4` Hugging Face 페이지와 `resolve/main/v4_0/gnm_head.npz` URL이 비인증 요청에 **HTTP 401**을 반환했고, 반면 GLR(`google/glr-v4`)·GMR(`google/gmr-v4`)·OpenXR 매퍼(`google/gnm-expression-mapper-v4`) 저장소는 공개(200)였다. `from_remote` 기본 HTTP 경로는 `google/gnm-{major}` HF URL이므로, 인증·게이트 동의 없이는 기본 다운로드가 실패할 수 있고 Kaggle 경로(`kagglehub`)나 로컬 `.npz`를 써야 할 수 있다. 이는 접근 정책 문제로, 저장소 코드만으로는 해결되지 않는다.
3. **두부 기하 평가가 FLAME과의 공통 얼굴 영역에 갇혀 있다**. FLAME과 공정 비교를 위해 내부 구강·눈알·목을 제외한 공통 얼굴 영역에서만 정량 비교했고, 경쟁 상대도 FLAME 두 변형뿐이다. DECA·EMOCA·NPHM·imHead 같은 신경 기반 모델과의 정량 비교는 제시되지 않았고, 다시점·야생 이미지 적합 결과는 정성 그림에 머문다.
4. **문서 불일치(논문 Table 1 vs README·코드)**. 논문 Table 1은 혀 성분을 31개로 적어 표정 합계를 382로 셌지만, README 모델 조와 모델 카드·테스트는 혀 32개·합계 383개다(코드 테스트가 `tongue_mean` 1개를 별도로 셈). 또 `pyproject.toml` 패키지 버전은 `3.0.0`이고 모델은 `v4.0`이라 버전 체계가 두 갈래다. 수치를 인용할 때 출처를 구분해야 한다.
5. **Prediction 기술 보고서 미공개**. GNM Prediction README의 인용 절은 "Report coming soon"이고, 공개된 기술 보고서는 GNM Head(2607.23687)뿐이다. GLR·GMR의 학습 손실·데이터 구성·아키텍처 세부는 모델 카드 수준의 요약과 수치에 의존해야 한다.
6. **렌더링·런타임 전제가 무겁다**. 예제와 시각화가 Mitsuba의 Dr.Jit `llvm_ad_rgb` CPU 백엔드에 의존해 OS별 LLVM 설치·경로 설정(`DRJIT_LIBLLVM_PATH`)이 필요하고, 영상 예제는 `ffmpeg`가 필요하다. 기본 의존성에 TensorFlow가 포함돼 NumPy만으로 모델을 쓰려 해도 설치 부담이 크며, Python 3.12+만 지원한다.
7. **모델 체크포인트가 거대하다**. GLR-Large 약 1.59 GB, GMR 약 1.87 GB의 fp32 TFLite로, 모바일·브라우저 실시간 추론에는 사실상 GLR-Small(33 MB)과 경량 대안이 필요하다. GLR-Small은 ViT Edge XXS를 처음부터 학습해 정확도가 GLR-Large보다 0.5–0.6 px가량 낮다(2.36/2.40 vs 1.79/1.81 px).
8. **단일 프레임·단일 얼굴 범위**. GLR과 GMR은 크롭된 얼굴 한 명을 한 프레임씩 처리하며 내장 다중 인물 검출기·시간 평활이 없다. 영상에서는 별도 검출기·추적기와 Fitter의 시간 항이 필요하고, 여러 사람이거나 얼굴이 작으면 `SlidingWindowDetector`가 느린 대안으로 남는다. 다인(多人)·군중 검출과 안면 인식·생체감시·의료 진단은 명시적 범위 밖이다.
9. **인구통계 범주가 이진 성별·4개 민족**. 학습·샘플러가 3DMM 문헌 관례에 따라 성별 2클래스, 민족 4클래스(Middle Eastern·Asian·Black·White)를 쓴다. README와 논문이 스펙트럼을 대표하지 못한다고 인정하며, 공정성·표현 다양성은 사용처에서 별도 평가가 필요하다. 평가 슬라이스도 이 범주 체계 위에서 측정됐다.
10. **해부 제약은 고정 상수·근사 기반**. 점성 입술(`gap_size` 임계), 눈알-피부 충돌, 볼록 껍질 혀 충돌은 학습된 물리 모델이 아니라 거리·기하 휴리스틱이고 PNG·안구 반지름($r_s$ 고정 14.6 mm)도 고정·근사다. 중증 부정교합·비정상 안구·극단적 표정에서 표현 범위가 제한될 수 있다.
11. **사전학습 데이터·파이프라인은 비공개**. 22대 카메라 캡처 데이터, 등록 파이프라인, 정제 데이터셋은 저장소에 없다. 재현은 공개된 통계 모델·추론 스택·파인튜닝 가중치 수준으로 제한되고, 자체 데이터로 신원 기저를 다시 학습하는 스크립트는 제공되지 않는다.
12. **3D 기하 중심, 텍스처·외형은 별도**. GNM Head는 통계 기하(정점·기저·UV·일부 텍스처 자산) 모델이고, 고품질 외형 렌더링·모발·피부 셰이딩은 포함하지 않는다. 문서는 신경 렌더링의 기하 사전으로 쓰는 용도를 강조하며, 실제 응용에서는 별도 외형 모델과 결합해야 한다.

---

## 5. 연구 및 실무 활용 포인트 (Research Impact)

- **부위별 합성 기저 + 해부학 내부 구조의 통합**. 두부·눈알·치아·혀·동공을 하나의 선형 공간에 넣으면서 각 부위를 독립 PCA로 쪼개는 설계는, 구강·안과·치과 같은 다부위 해부 모델을 만들 때 그대로 옮겨 쓸 수 있는 정식화다. 특히 눈알 2구 모델의 각막·융륜 반지름을 신원 계수 3개로 압축해 신원 변화에 따라 눈꺼풀·관절 위치와 함께 이동시키는 방식은, 합성 데이터의 시선·반사(glint) 정합과 응시 추정에 대한 좋은 출발점이다.
- **CV 내부와 3DMM 외부를 잇는 평가 설계**. FLAME을 GNM 템플릿에 0.02 mm 미만으로 정렬해 공통 영역에서 비교하고, 일반화를 15,000개 스캔의 스캔-대-메시 거리(평균·중앙값·표준편차)로, 특이성을 2,000개 표본의 최근접 거리로 보고하는 구성은 다른 3DMM·신경 두부 모델 평가에도 재사용할 기준이다.
- **이미지→랜드마크→3D 파라미터→피팅의 분업 스택**. GLR(불확실성 추정) → GMR(피드포워드 초기화) → Fitter(재투영·사전·해부 제약·시간 평활)의 분업은 실시간성과 정확도를 교환하는 표준적 단안 3DMM 파이프라인이며, 불확실성 백분위 급증으로 ROI를 리셋하는 추적기(`percentile_change_threshold=100.0`)는 영상 추론에서 재검출 빈도를 줄이는 실무적 장치다.
- **표정 공간의 의미론적 인터페이스**. 이중 CVAE에 L1 재구성, KL 주기적 어닐링, 조건 mixup을 조합해 이산 클래스와 연속 보간을 동시에 얻는 방식은, 임의의 통계 잠재 공간 위에 사람이 제어할 수 있는 조건부 사상을 얹는 레시피로 참고할 수 있다. OpenXR 68채널 매퍼와 역방향 정규화 최소제곱도 애니메이션 리그 표준으로 내보내는 실용적 경로다.
- **캡처·등록·자산 제작의 하이브리드**. 실제 다중 시점 스캔만으로는 가려진 치아·혀를 등록할 수 없어 예술가 제작 합성 자산·리그를 모델 부트스트랩에 섞고, 반복 공동 등록으로 내부 구조를 추정한다. 이런 하이브리드 데이터 전략은 데이터가 희소한 다른 해부 구조(귀·손·전신)로 확장할 때 참고가 된다.
- **진입점**. ① 코드만 써 보려면 `pip install -e ".[shape-all]"` 뒤 `gnm_numpy.GNM.from_remote`로 `v4.0`을 로드해 메시를 내보내고, ② 이미지·영상 피팅은 `pip install -e ".[predict-all]"`로 Colab 데모나 `gnm/prediction/examples/` 스크립트를 돌리며, ③ 실시간 XR 연동은 OpenXR 매퍼와 glTF 2.0 아바타 릴리스(`openxr-avatars-v1`)를 붙이면 된다. 모델 체크포인트 접근(특히 `google/gnm-4`)과 라이브러리 LLVM 의존성을 먼저 확인하고, 인구통계·범위 제약을 사용처 공정성 검토에 반영해야 한다.
