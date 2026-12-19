# 📈 Kronos: 금융 K-라인(OHLCV) 전용 파운데이션 모델 — BSQ 2단 토크나이저(10+10비트)와 계층적 디코더, 12B봉·45거래소 사전학습, AAAI 2026

- **Repository**: [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)
- **Stars**: ⭐ 50,158 (forks 8,241, watchers 429, open issues 319, created 2025-07-01 02:54 UTC, last push **2026-04-13 12:38 UTC**, 기본 브랜치 `master`, 최근 커밋 `67b630e` "Merge pull request #243 …fix/batch-dimension-training", 릴리스·태그 없음, GitHub 언어 Python, 저장소 트리 92개 파일 약 9.5 MB). 논문은 [arXiv:2508.02739](https://arxiv.org/abs/2508.02739)(2025-08-02), **AAAI 2026 채택**(2025-11-10 뉴스). 가중치는 Hugging Face [NeoQuasar](https://huggingface.co/NeoQuasar)에 있고, 라이브 데모는 BTC/USDT 24시간 예측을 보여준다.
- **Category**: `Deep Learning` / Financial Time-Series Foundation Model (K-line Tokenization, Autoregressive Forecasting)
- **Project**: 칭화대(IIIS·자동화계) Yu Shi, Zongliang Fu, Shuo Chen, Bohan Zhao, Wei Xu, Changshui Zhang, Jian Li. 저장소 구성은 `model/`(kronos.py, module.py), `finetune/`(Qlib 파이프라인), `finetune_csv/`(CSV 파이프라인·샘플 데이터 5.85 MB), `examples/`, `webui/`, `tests/`다.
- **License / Runtime**: **MIT**. Python 3.10+, `torch>=2.0.0`, `einops==0.8.1`, `huggingface_hub==0.33.1`, `pandas==2.2.2`, `matplotlib==3.9.3`, `safetensors==0.6.2`, `tqdm==4.67.1`. 추론은 CPU·CUDA 모두 가능하며, 파인튜닝 스크립트는 `torchrun` 다중 GPU를 전제로 한다. Qlib 파이프라인은 `pyqlib` 추가 설치가 필요하다.
- **Key Themes**: K-라인 6차원 입력(open·high·low·close·volume·amount)을 20비트 이진 구면 양자화(BSQuantizer, 10+10비트)로 계층적 이산 토큰화하는 전용 토크나이저, 계층 임베딩과 의존 인식 레이어(DependencyAwareLayer)·이중 헤드(DualHead)를 갖춘 decoder-only Transformer, 자기회귀 샘플링(온도·top-p·다중 경로 평균), Kronos-mini/small/base 공개와 large(499.2M) 비공개, 12B K-라인 레코드·45개 거래소·7개 시간 단위 사전학습, Qlib 파인튜닝·백테스트 파이프라인, 회귀 테스트의 HF 리비전 핀과 MSE 기대값 고정

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

시계열 파운데이션 모델(TSFM)은 언어모델의 대규모 사전학습 패러다임을 시계열로 옮겼지만, **금융 K-라인(캔들) 데이터**에서는 세 가지 이유로 힘을 쓰지 못한다. 첫째, 금융 데이터는 일반 시계열보다 잡음이 크고 비정상적이며 자산 간 상호작용(교차 자산 표현)이 중요하다. 둘째, 범용 TSFM의 사전학습 코퍼스에서 금융 데이터가 차지하는 비중이 1% 미만이라(논문의 기준 모델 비교표) 이 영역의 구조가 평균에 묻힌다. 셋째, 기존 TSFM은 가격 예측만 겨냥하고 변동성 예측·합성 데이터 생성 같은 하류 과제를 소홀히 한다. 논문은 "금융 K-라인에 특화된 전용 토크나이저와 자기회귀 사전학습"으로 이 세 문제를 함께 다룬다.

1. **연속 다차원 OHLCV의 이산화**. 한 봉(bar)은 시가·고가·저가·종가·거래량·거래대금의 6차원 벡터이고, `low ≤ open, close ≤ high` 같은 구조적 제약을 갖는다. 각 차원을 따로 정규화해 회귀하면 봉 사이의 가격 역학과 거래 활동 패턴이 흩어진다. Kronos는 6차원 벡터를 Transformer 오토인코더로 20비트 코드로 압축한다.
2. **계층적 표현**. 거친(coarse) 하위 토큰이 극단적 가격 변화를, 세밀(fine) 하위 토큰이 미세 변동을 담도록 20비트를 앞 10비트(`s1`, pre)와 뒤 10비트(`s2`, post)로 나눠 **순차적으로** 예측한다. 병렬 예측(ablation의 Kronos-Parallel)보다 계층 순차 예측이 낫다는 것이 논문의 주장이다.
3. **대규모 이종 코퍼스의 품질**. 저유동성, 가격 제한(상한가·하한가), 데이터 피드 오류로 생긴 인공 패턴을 걸러야 한다. 논문은 시간 단위별 임계값을 둔 2단계 정제 파이프라인을 쓴다.
4. **제로샷 평가와 누출**. 파운데이션 모델 평가는 학습·테스트 분리와 정규화 창 누출 통제가 관건이다. 이 저장소는 평가 하네스를 공개하지 않지만, 정규화 창 누출을 고치는 PR(#227, 2026-04-11)을 마지막 릴리스 이후에야 머지했다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 두 단계 — 전용 토크나이저와 자기회귀 Transformer

| 구성 | 파일 | 정식화 |
| :--- | :--- | :--- |
| `KronosTokenizer` | `model/kronos.py`, `model/module.py` | 6차원 봉 → 3블록 인코더 Transformer → 20차원 선형 사영 → L2 정규화 → `BSQuantizer`(이진 구면 양자화) → 10비트 `s1` + 10비트 `s2` → 3블록 디코더 → 6차원 복원 |
| `Kronos` | `model/kronos.py` | `(s1, s2)` 계층 임베딩 + 시간 임베딩 → N층 decoder-only Transformer(RoPE, RMSNorm, SwiGLU) → `s1` 헤드 → `DependencyAwareLayer` → 조건부 `s2` 헤드 |
| `KronosPredictor` | `model/kronos.py` | 정규화·클립(±5)·타임스탬프 인코딩 → 자기회귀 샘플링(온도 $T$, top-k, top-p, `sample_count` 경로 평균) → 역정규화 |

### B. BSQuantizer — 20비트 이진 구면 양자화

토크나이저 인코더 출력 $z \in \mathbb{R}^{20}$은 L2 정규화된 뒤 부호 함수로 $\lbrace -1, +1 \rbrace^{20}$의 꼭짓점에 사상되고 $\sqrt{d}$로 스케일된다(직선 통과 기울기 추정기를 위한 stop-gradient 포함).

$$
q = \frac{\mathrm{sign}(z)}{\sqrt{d}}, \qquad d = s_1^{\text{bits}} + s_2^{\text{bits}} = 10 + 10 = 20
$$

$$
L_{BSQ} = \beta \mathrm{mean}\left( \left\lVert \mathrm{sg}(q) - z \right\rVert_2^2 \right) + \zeta \left( \gamma_0 H(q) - \gamma H(\bar{q}) \right)
$$

- 확정 손실 가중 $\beta = 0.05$, 엔트로피 항 가중 $\gamma_0 = 1.0$, $\gamma = 1.1$, $\zeta = 0.05$가 두 토크나이저(HF `config.json`)에 공통이다.
- 첫 10비트가 `s1`(거친 토큰), 뒤 10비트가 `s2`(세밀 토큰)이며, 20비트 전체로 표현 가능한 코드 쌍은 $2^{20} = 1{,}048{,}576$개다. 디코더는 `s1`만으로 복원한 출력(`z_pre`)과 20비트 전체로 복원한 출력(`z`)을 모두 내어 계층 정보의 기여를 학습한다.
- 그룹 크기는 `Tokenizer-base`가 4, 2048 문맥을 쓰는 `Tokenizer-2k`가 5다. 두 토크나이저 모두 `d_in=6`, `d_model=256`, `n_heads=4`, `ff_dim=512`, 인코더·디코더 각 4(코드상 블록은 각 3개 + 선형 사영), `s1_bits=s2_bits=10`이다.
- 인코더·디코더는 각각 `TransformerBlock`(RoPE 멀티헤드 어텐션 + FFN) 스택이며, `KronosTokenizer.forward`는 `(z_pre, z)`, `bsq_loss`, `quantized`, `z_indices`를 반환한다.

### C. Kronos 디코더 — 계층 임베딩과 의존 인식 이중 헤드

각 시점의 입력 토큰은 `s1` 임베딩과 `s2` 임베딩을 더한 계층 임베딩에, 다섯 개 달력 특징(minute, hour, weekday, day, month)을 각각 임베딩해 합산한 시간 임베딩을 더한다(`learn_te=true`). Transformer는 RoPE를 쓴 멀티헤드 어텐션 블록을 $L$층 쌓고, RMSNorm 뒤 `DualHead`가 `s1` 로짓(어휘 $2^{10}=1{,}024$)을 낸다. 그다음 `s1`을 샘플링(학습 시 teacher forcing 가능)해 그 임베딩을 질의로 `DependencyAwareLayer`(크로스 어텐션이 있는 조건부 갱신)를 거쳐 `s2` 로짓을 낸다.

$$
p_\theta(a_{1:T}, b_{1:T} \mid u) = \prod_{t=1}^{T} p_\theta\left( a_t \mid h_{1:t-1}, u \right) p_\theta\left( b_t \mid h_{1:t-1}, a_t, u \right)
$$

여기서 $a_t$는 `s1`, $b_t$는 `s2`, $u$는 시간 임베딩(과 선택적 스탬프)이다. 이 인수분해는 20비트 코드를 한 번에 1,048,576-분류로 예측하는 대신 1,024-분류 두 번으로 쪼개며, `s2`가 `s1`에 조건화되도록 순서를 강제한다.

### D. 모델 크기와 문맥 길이

HF 공개 `config.json`과 논문 Table 1을 합치면 다음과 같다.

| 모델 | 토크나이저 | 문맥 길이 | 레이어 | $d_{\text{model}}$ | $d_{\text{ff}}$ | 헤드 | 파라미터 | 공개 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| Kronos-mini | Tokenizer-2k | 2,048 | 4 | 256 | 512 | 4 | 4.1M | ✅ `NeoQuasar/Kronos-mini` |
| Kronos-small | Tokenizer-base | 512 | 8 | 512 | 1,024 | 8 | 24.7M | ✅ `NeoQuasar/Kronos-small` |
| Kronos-base | Tokenizer-base | 512 | 12 | 832 | 2,048 | 16 | 102.3M | ✅ `NeoQuasar/Kronos-base` |
| Kronos-large | Tokenizer-base | 512 | 18 | 1,664 | 3,072 | 32 | 499.2M | ❌ 비공개 |

- small·base·mini는 `s1_bits=10`, `s2_bits=10`, 어휘 $2^{20}$, `token_dropout_p` 0.1(기본 드롭아웃은 small이 0.1–0.25로 더 큼)이고, large는 논문 Table 1 기준 18층 · $d_{\text{model}}$ 1,664 · 32헤드·약 0.5B 파라미터다.
- `max_context`(small·base 512)가 최대 입력 길이이고, 긴 이력은 `KronosPredictor`가 자동으로 잘라 낸다(추론 루프는 슬라이딩 버퍼로 `max_context`를 유지).
- 기본 예측 horizon은 데이터 빈도로 조절한다. 1분봉에 512토큰이면 약 8.5시간, 5분봉이면 약 42시간, 일봉이면 약 2년이다.

### E. 자기회귀 추론과 다중 경로 평균

`auto_regressive_inference`는 배치를 `sample_count`배로 복제해 각 경로를 독립적으로 샘플링한 뒤, 모든 경로의 (토크나이저 복원) 출력을 데이터 공간에서 평균한다.

$$
x_{t+1} = \frac{1}{S} \sum_{s=1}^{S} \mathcal{D}\left( a_{s,1:t+1}, b_{s,1:t+1} \right)
$$

각 단계에서 $a_t$는 $s_1$ 로짓을 온도 $T$로 나눈 소프트맥스에서 top-k·top-p 필터링 후 샘플링하고, $b_t$는 그 $a_t$를 조건으로 같은 방식으로 샘플링한다. 기본값은 `T=1.0`, `top_p=0.9`, `top_k=0`이며, 입력은 `clip=5`로 잘라 이상치를 막는다. 파인튜닝 설정(`finetune/config.py`)은 백테스트 추론에 `T=0.6`, `top_p=0.9`, `sample_count=5`를 쓴다. 회귀 테스트는 `T=1.0, top_k=1, top_p=1.0, sample_count=1`로 결정론 경로를 고정한다.

### F. 학습·파인튜닝 파이프라인

| 단계 | 스크립트 | 설정(`finetune/config.py`) |
| :--- | :--- | :--- |
| 데이터 준비 | `finetune/qlib_data_preprocess.py` | Qlib 중국 A주(`csi300`), 학습 2011-01-01–2022-12-31, 검증 2022-09-01–2024-06-30, 테스트 2024-04-01–2025-06-05, 백테스트 2024-07-01–2025-06-05 |
| 특징·창 | — | 특징 6종(open·high·low·close·vol·amt), 시간 특징 5종, lookback 90, predict 10, `max_context` 512, `clip` 5.0 |
| 토크나이저 파인튜닝 | `finetune/train_tokenizer.py` | 학습률 $2\times 10^{-4}$ |
| 예측기 파인튜닝 | `finetune/train_predictor.py` | 학습률 $4\times 10^{-5}$, AdamW($\beta_1=0.9$, $\beta_2=0.95$, 가중치 감쇠 0.1), 배치 50, 30에폭, 시드 100 |
| 백테스트 | `finetune/qlib_test.py --device cuda:0` | 상위 50종목 보유, 5종목 교체, 최소 보유 5일, 추론 `T=0.6`·`top_p=0.9`·`sample_count=5`, 배치 1,000 |

`finetune_csv/`는 Qlib 없이 CSV와 YAML 설정(`configs/config_ali09988_candle-5min.yaml`, 홍콩 알리바바 09988 5분봉 샘플 5.85 MB 포함)로 같은 2단계 파인튜닝을 한다. `finetune/` 코드 주석 상당수는 AI 보조(Gemini 2.5 Pro)로 생성됐고 부정확할 수 있다고 README가 명시한다.

### G. 사전학습 코퍼스

- **규모**: 120억 건 이상의 K-라인 레코드, 45개 이상 거래소, 1분봉에서 주봉까지 7개 시간 단위(논문 부록은 30개국 이상 40개 이상 거래소, 다중 자산 클래스로 기술).
- **정제**: 저유동성·가격 제한·피드 오류에서 생긴 인공 패턴을 막기 위한 2단계 파이프라인(시간 단위별 임계값 표 Table 4).
- **구조 제약**: OHLC 순서와 거래량·거래대금의 동시성(가격–거래량 상호작용)을 토크나이저가 6차원 입력으로 함께 받는다.

### H. 실행 커맨드(README·논문·테스트 기준)

```bash
pip install -r requirements.txt
# 파인튜닝용(선택)
pip install pyqlib

# 예측 예제(학습된 가중치를 HF Hub에서 로드)
python examples/prediction_example.py
python examples/prediction_wo_vol_example.py

# 파인튜닝 2단계(Qlib)
python finetune/qlib_data_preprocess.py
torchrun --standalone --nproc_per_node=NUM_GPUS finetune/train_tokenizer.py
torchrun --standalone --nproc_per_node=NUM_GPUS finetune/train_predictor.py
python finetune/qlib_test.py --device cuda:0

# 회귀 테스트(HF 리비전 핀·결정론 샘플링으로 출력과 MSE 고정)
pytest tests/test_kronos_regression.py
```

```python
from model import Kronos, KronosTokenizer, KronosPredictor

tokenizer = KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base")
model = Kronos.from_pretrained("NeoQuasar/Kronos-small")
predictor = KronosPredictor(model, tokenizer, max_context=512)

pred_df = predictor.predict(df=x_df, x_timestamp=x_timestamp, y_timestamp=y_timestamp,
                            pred_len=120, T=1.0, top_p=0.9, sample_count=1)
```

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. 논문의 실험 설계 — 5개 과제, 25개 기준선

논문은 예측 과제 3종(가격 시계열, 수익률, 실현 변동성)과 생성 과제(합성 K-라인), 투자 시뮬레이션으로 평가한다. 기준선은 4개 패러다임에서 25개 모델이다 — 비사전학습 전량 학습(iTransformer 등), 제로샷 TSFM(TimeMOE 등), 계량 변동성 모델(GARCH 등), 생성 시계열 모델(DiffusionTS 등).

| 과제 | 지표 | 핵심 결과 |
| :--- | :--- | :--- |
| 가격 시계열 예측 | IC, RankIC | 최강 TSFM 대비 RankIC **+93%**, 최고 비사전학습 기준선 대비 **+87%** |
| 수익률 예측 | IC, RankIC | 전 기준선 대비 우세 |
| 변동성 예측 | MAE, $R^2$ | MAE **9% 감소**, $R^2$ 우세 |
| 합성 K-라인 생성 | 판별 점수(충실도), TSTR(유용성) | 충실도 **22% 개선**, 유용성 최고, t-SNE·KDE 분포 중첩 우수 |
| 투자 시뮬레이션(A주, long-only top-k) | 연간 초과수익(AER), 정보비율(IR) | 모든 기준선 중 최고 AER·IR |

모델 크기를 키우면 과제 성능이 단조적으로 오른다는 스케일링 경향도 보고한다.

### B. 절제 실험(논문 Table 2) — 이산 계층 토큰과 순차 하위 토큰의 기여

| 모델(예측 공간·손실) | 가격 IC | 가격 RankIC | 수익률 IC | 수익률 RankIC | 변동성 MAE | 변동성 $R^2$ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Direct-AR(연속·MSE) | 0.0212 | 0.0149 | 0.0416 | 0.0399 | 0.0565 | 0.1608 |
| Prob-AR(연속·NLL) | 0.0179 | 0.0102 | 0.0356 | 0.0329 | 0.0464 | 0.1383 |
| Kronos-Parallel(이산·CE, 병렬 하위 토큰) | 0.0345 | 0.0226 | 0.0529 | 0.0505 | 0.0461 | 0.1784 |
| **Kronos-small(이산·CE, 순차 하위 토큰)** | **0.0431** | **0.0254** | **0.0665** | **0.0622** | **0.0384** | **0.2490** |

- 이산 표현 + 교차엔트로피가 연속 회귀·NLL을 모든 지표에서 앞선다(RankIC 0.0149·0.0102 → 0.0254).
- 순차 하위 토큰(`s1`→`s2`)이 병렬 예측을 RankIC 0.0226 → 0.0254, 변동성 MAE 0.0461 → 0.0384로 앞선다. 계층 순서의 조건화가 기여한다는 논문의 주장과 일치한다.
- 변동성 예측에서 이산 모델의 MAE 우위(0.0565 → 0.0384)가 가장 크다. 확률적 분포를 이산 토큰으로 표현하는 것이 꼬리 위험에 유리함을 시사한다.

### C. 모델 패밀리와 문맥 길이 비교

| 모델 | 컨텍스트 | 파라미터 | 토크나이저 | HF 공개 |
| :--- | ---: | ---: | :--- | :--- |
| Kronos-mini | 2,048 | 4.1M | Tokenizer-2k(group 5) | ✅ |
| Kronos-small | 512 | 24.7M | Tokenizer-base(group 4) | ✅ |
| Kronos-base | 512 | 102.3M | Tokenizer-base | ✅ |
| Kronos-large | 512 | 499.2M | Tokenizer-base | ❌ |

### D. 일반 TSFM·금융 전용 모델과의 구조 비교

| 축 | Kronos | 범용 TSFM(TimeMOE·iTransformer 등) | 금융 전용 예측 모델(GARCH 등 계량, DiffusionTS 등 생성) |
| :--- | :--- | :--- | :--- |
| 사전학습 데이터 | 금융 K-라인 전용 12B 레코드·45거래소·7빈도 | 범용 시계열, 금융 비중 <1% | 과제별 소규모 표본 |
| 입력 단위 | 봉(6차원)을 20비트 계층 토큰으로 | 스칼라 채널 시계열 | 수익률·분산 등 통계량 |
| 출력 | 확률적 자기회귀(다중 경로 평균) | 점 예측 또는 분포 헤드 | 점·구간 예측 |
| 하류 과제 | 예측·변동성·생성·백테스트 통합 | 주로 예측 | 과제 단일 |
| 토크나이저 | BSQuantizer(10+10비트, 이진 구면) + Transformer AE | 대개 패치·스케일 정규화 | 해당 없음 |

### E. 재현성 자산

- **회귀 테스트**(`tests/test_kronos_regression.py`): HF 리비전을 `MODEL_REVISION = 901c26c…`, `TOKENIZER_REVISION = 0e01173…`으로 고정하고, `T=1.0, top_k=1, top_p=1.0, sample_count=1` 결정론 경로에서 문맥 512·256의 8스텝 예측을 `rtol=1e-5`로 비교한다. 무작위 4표본·30스텝 예측의 MSE도 문맥 512에서 0.008979, 256에서 0.003741로 고정(허용오차 $10^{-6}$)돼 있다.
- **샘플 데이터**: `tests/data/regression_input.csv`(148 KB), `finetune_csv/data/HK_ali_09988_kline_5min_all.csv`(5.85 MB), `webui/prediction_results/` JSON 27건.
- **커뮤니티 기여**: 마지막 커밋(2026-04-13)까지 배치 차원 보존, `topk` 호출 버그, webui Python 3.12 의존성, 정규화 창 누출 수정(#227) 등 수십 건의 PR이 머지됐다.

---

## 4. 한계점 및 실패 모드 (Limitations & Trade-offs)

1. **8개월 넘게 커밋이 멈춰 있다**. 마지막 push는 2026-04-13(`67b630e`)이고 조회 시점 2026-12-19까지 약 8개월간 커밋이 없다. 릴리스·태그도 없다. 최근 주간 급상승은 과거 인기의 재부상 성격이지 새 개발의 결과가 아니다. 열린 이슈는 319건이다.
2. **대형 모델 가중치 비공개**. Kronos-large(499.2M, 18층 · $d_{\text{model}}$ 1,664)는 README 모델 조에서 공개 표시가 ❌로 비어 있다. 논문의 스케일링 결과를 재현하려면 직접 사전학습해야 하고, 공개 가중치는 mini·small·base에 한정된다.
3. **정규화 창 누출 수정이 늦었다**. 2026-04-11 PR #227 "Fix data leakage in normalization window"가 머지되기 전 코드로 계산된 파인튜닝·백테스트 수치는 정규화 통계가 미래 구간을 포함했을 수 있다. README의 예시 백테스트 그림도 이 수정 전후를 구분하지 않는다.
4. **백테스트는 데모다**. README 스스로 "생산용 퀀트 시스템이 아니며 포트폴리오 최적화·리스크 팩터 중립화 같은 정교한 기법이 필요하다"고 밝힌다. 예시 전략은 상위 50종목 보유·5종목 교체·최소 5일 보유의 단순 top-K이고, 거래 비용·슬리피지·시장 충격·유동성 제약을 모델링하지 않는다.
5. **확률적 예측의 해석**. 출력은 온도 $T$·top-p로 샘플링한 경로의 평균이다. 경로 분산이 곧 예측 불확실성을 뜻하지 않으며, 보정된 예측 구간(covered interval)을 제공하지 않는다. `sample_count`와 $T$를 바꾸면 점 예측이 달라진다.
6. **데이터 라이선스와 사용 책임**. 코드는 MIT지만 사전학습에 쓰인 시세 데이터와 HF 가중치의 이용 조건은 별개다. 투자 자문·권유가 아니며, 실거래 사용의 법적·규제적 책임은 사용자에게 있다.
7. **문맥 길이 제한**. small·base의 컨텍스트는 512토큰이다. 일봉이면 약 2년, 1분봉이면 약 8.5시간에 해당해, 더 긴 이력은 잘려 나간다(mini만 2,048). 예측 지평을 늘리려면 더 낮은 빈도의 봉을 쓰거나 토큰을 늘려야 한다.
8. **AI 생성 주석과 문서 드리프트**. `finetune/` 주석 상당수는 Gemini 2.5 Pro가 생성했고 부정확할 수 있다고 README가 명시한다. 논문 Table 1은 small·base·large만 싣고 mini는 README에만 있어, 파라미터·문맥 수치를 인용할 때 출처를 구분해야 한다.
9. **정성적 벤치마크의 한계**. 25개 기준선 비교는 논문 저자들이 고른 데이터셋·기간·지표에 대한 제로샷 결과다. 금융 시계열은 체제 전환이 잦아 특정 기간의 RankIC 우위가 다른 기간·시장(미국·암호화폐 등)에서 유지된다는 보장이 없다. 라이브 데모는 BTC/USDT 24시간 한 사례다.
10. **토크나이저의 손실 압축**. 20비트(1,048,576 코드)로 6차원 연속 봉을 표현하므로 재구성 오차가 남는다(회귀 테스트의 MSE 0.008979·0.003741). 극단 가격 변동·거래량 급증처럼 코드 경계에 걸친 사건은 양자화 오차가 커질 수 있다.
11. **학습 코드 비공개**. 사전학습 스크립트·코퍼스·정제 파이프라인은 저장소에 없다(파인튜닝 스크립트만 공개). 사전학습 재현은 사실상 불가능하고, 파인튜닝 시 토크나이저와 예측기를 순서대로 다시 학습해야 하므로 비용이 든다.
12. **저장소 유지보수 상태**. 이슈 319건, PR 리뷰 중단, 의존성 핀(`huggingface_hub==0.33.1`, `matplotlib==3.9.3`, `pandas==2.2.2`)이 오래돼 새로운 Python·CUDA 환경에서 설치 충돌이 날 수 있다. `requirements.txt`가 `torch>=2.0.0`만 요구하는 것은 유연하지만 재현성은 떨어진다.

---

## 5. 연구 및 실무 활용 포인트 (Research Impact)

- **다차원 연속 시계열의 계층적 이산 토큰화**. BSQuantizer(이진 구면 양자화)와 `s1`(10비트)·`s2`(10비트) 순차 예측을 조합하면, 6차원 봉을 1,024-분류 두 번으로 다룰 수 있다. 절제 실험에서 병렬 하위 토큰보다 순차 조건화가 RankIC·변동성 MAE 모두에서 앞섰다는 결과는, **다차원 금융 데이터를 토큰 모델로 다룰 때의 계층 설계**에 직접 쓸 수 있는 근거다.
- **자기회귀 금융 파운데이션 모델의 평가 설계**. RankIC(+93%/+87%)뿐 아니라 변동성 MAE(−9%), 합성 데이터 판별 점수·TSTR(충실도·유용성), long-only top-k 투자 시뮬레이션(AER·IR)을 함께 보고하는 구성은, 생성·예측·의사결정을 한 모델로 평가하는 틀로 참고할 수 있다. 동시에 백테스트 단순화·비용 미반영 같은 한계도 함께 읽어야 한다.
- **확률적 예측의 경로 평균과 결정론 회귀 테스트**. 추론은 온도·top-p로 샘플링한 다중 경로를 데이터 공간에서 평균하고, 회귀 테스트는 `top_k=1`·`sample_count=1` 결정론 경로로 HF 리비전을 핀해 고정 MSE(0.008979·0.003741)를 확인한다. 확률적 생성 모델의 재현성을 확보하는 실무적 방법(샘플링을 끄고 해시·수치를 고정)의 예다.
- **금융 시계열 파인튜닝 레시피**. Qlib A주와 CSV 두 경로, 토크나이저 → 예측기 순서의 2단계 파인튜닝, lookback 90·predict 10·학습률 $2\times 10^{-4}$ / $4\times 10^{-5}$ · AdamW($\beta_2=0.95$, wd 0.1) 설정은 다른 자산·빈도에 적응할 때 출발점이 된다. 단, 정규화 창 누출 수정 이후의 코드로 다시 측정해야 한다.
- **도메인 한정 TSFM의 설계 교훈**. 범용 TSFM의 금융 데이터 비중이 1% 미만이라는 진단은, "도메인 데이터를 전용 토크나이저로 처음부터 학습하는 것이 범용 모델에 조건을 붙이는 것보다 나을 수 있다"는 가설의 사례다. 같은 논리를 주문장(LOB)·체결 데이터·센서 로그 같은 고잡음 도메인에 적용할 수 있다.
- **실무 진입점**. `pip install -r requirements.txt` 뒤 `KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base")`와 `Kronos.from_pretrained("NeoQuasar/Kronos-small")`로 바로 예측할 수 있고, 재현성 확인은 `pytest tests/test_kronos_regression.py`가 가장 빠르다. 실사용 전에는 ① 대형 가중치 비공개와 8개월 정체를 감안해 유지보수 리스크를 평가하고, ② 정규화 창 누출 수정(#227) 이후의 코드로 백테스트를 다시 돌리고, ③ 거래 비용·슬리피지·리스크 중립화를 넣은 별도 평가를 거쳐야 한다. 금융 데이터·가중치의 라이선스와 투자 책임은 사용자 몫이다.
