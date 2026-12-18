# 🧠 Universal Brain Model: 다섯 뇌 기록 장치를 하나의 인코더로 묶은 뇌 활동 파운데이션 모델 — 113.1k시간 마스크드 오토인코더, 온라인 RVQ 코드와 자극 특징 예측, NeuralBench 5개 장치 1위

- **Repository**: [facebookresearch/universal-brain](https://github.com/facebookresearch/universal-brain)
- **Stars**: ⭐ 1,743 (forks 249, watchers 21, open issues 16 + open pull requests 21, created 2026-12-09 09:17 UTC, last push 2026-12-15 18:54 UTC, 기본 브랜치 `main`, 태그 `v0.1.0`·`v0.1.1`(둘 다 2026-12-09), 클론 HEAD `8bb91c7` "Initial commit"). GitHub 언어 집계는 Jupyter Notebook 372,570 B, Python 224,005 B이고, 클론 트리는 42개 파일 7.8 MB다 — `paper/universal_brain_model.pdf` 7.16 MB(59쪽), `tutorials/` 노트북 5개, `universal_brain/` Python 모듈 9개와 테스트 5개 파일(테스트 함수 77개), `configs/` YAML 11개.
- **Category**: `Deep Learning` / Brain Activity Foundation Model (Multimodal Neuroimaging)
- **Project**: Meta FAIR Brain & AI team(Hubert Banville·Stéphane d'Ascoli·Simon Dahan·Julien Gadonneix·Bruno Aristimunha 등, 교신 meta.com)과 Hôpital Fondation Adolphe de Rothschild·Université Paris Cité·UC San Diego·Radboud·Inria·ENS·CEA·NeuroSpin·Reality Labs·Emotiv 등. 코드 저장소 밖에 가중치 [facebook/universal-brain-xtiny·tiny·small·base](https://huggingface.co/facebook/universal-brain-base)(v0.1), 공개 데모 [aidemos.atmeta.com/universal-brain](https://aidemos.atmeta.com/universal-brain/), 벤치마크 [facebookresearch/neuroai neuralbench](https://facebookresearch.github.io/neuroai/stable/neuralbench)가 있다. 논문은 저장소에 동봉된 59쪽 기술 보고서(2026, arXiv 번호 없음, `@misc{banville2026universal}`)다.
- **License / Runtime**: 코드 MIT, 가중치 **CC BY-NC 4.0(비상업)**. Python 3.12 이상, `pip install universal-brain`(v0.1.1)이 `neuraltrain[pretrain]==0.5.0`·`neuralbench==0.5.0`·`neuralset==0.5.0`·`neuralfetch==0.5.0`과 `exca>=0.6.2`, `nilearn`을 정확히 고정 설치한다. 사전학습은 Slurm + 8×H100(대형 590 GPU-hour), 추론은 CPU도 가능하며 Triton 없는 macOS·CPU 전용 PyTorch용 우회(`_no_triton.py`)를 내장한다.
- **Key Themes**: 장치별 토크나이저(EEG·MEG·iEEG는 0.5초 합성곱 패치 인코더, fMRI는 영역별 rank-64 사영, fNIRS는 선형) 위의 단일 transformer, MNI 한 공간의 3D Fourier 위치 + 시간 + 센서 타입 + 장치 임베딩, 75% 마스킹 마스크드 오토인코더, 온라인 k-means 잔차 벡터 양자화(4계층×512, iEEG 4×2,048) 코드 예측 + patch 로그표준편차 회귀, 자극 특징(Llama-3.2-3B·w2v-BERT 2.0·DINOv2-L, 20 Hz, 5,120차원) 동시 예측, 1.6M–308M 다섯 크기의 멱법칙 스케일링, 그리고 74과제·132 task–device 쌍·99 데이터셋의 NeuralBench

---

## 1. 연구 배경 및 시스템 병목 (Systems Research Problem)

뇌 활동은 한 가지 방식으로만 기록되지 않는다. EEG는 두피의 전기장을 밀리초 단위로, MEG는 머리 밖 자기장을 같은 시간 해상도로, iEEG는 뇌 내부 전극에서 밀리미터 이하 공간 해상도로, fMRI는 1 Hz의 BOLD 신호를, fNIRS는 광원–검출기 쌍 사이 헤모글로빈 농도를 센티미터 공간 해상도로 잰다. 이 기술적 다원성은 인지·임상 신경과학을 **흩어진 관행·데이터셋·모델의 모음**으로 만들었다. 이 작업이 푸는 문제는 "더 정확한 단일 장치 모델"이 아니라, 서로 다른 다섯 장치의 기록을 **한 아키텍처·한 목적함수·한 벤치마크**로 다루는 일이다.

1. **데이터 규모의 불균형**. 공개 기록을 모으면 iEEG 61.1k시간, EEG 42.3k시간인데 반해 MEG는 1.6k시간, fNIRS는 1.5k시간이다(논문 Table S6). 장치마다 전용 모델을 따로 학습하면 데이터가 적은 장치가 구조적으로 뒤처진다.
2. **모델의 사일로**. 최근 뇌 파운데이션 모델 대부분은 단일 영역·단일 장치에만 집중(Kostas et al. 2021; Jiang et al. 2024; El Ouahidi et al. 2025; Huang et al. 2026 등)하고, 모델마다 아키텍처가 다르며 공개 데이터의 일부만 쓰고, 자극·행동·임상 상태 같은 **기록에 붙은 메타데이터를 거의 무시**한다. 두세 장치를 다룬 모델(BrainOmni, Brain-OF, DIVER-1, EpiNT 등)도 각자 다른 전처리·공간에서 평가된다.
3. **평가의 사일로**. EEG 벤치마크는 여럿이지만 MEG·iEEG·fMRI는 대개 하나의 데이터셋·응용(음성 디코딩, 영상 디코딩, 발작 검출)만 겨냥하고, 다섯 장치를 한 프로토콜로 비교하는 벤치마크가 없었다. 그 결과 "사전학습이 과제별 모델보다 얼마나 나은가"라는 질문조차 프로토콜마다 답이 달랐고, 파운데이션 모델의 이득이 작다는 보고가 이어졌다.
4. **자극·행동 메타데이터의 방치**. 피험자가 본 이미지·들은 소리·읽은 텍스트는 이미 동결된 다른 모델(Llama-3.2-3B, w2v-BERT 2.0, DINOv2-L)로 임베딩할 수 있는 강한 감독 신호인데, 기존 뇌 파운데이션 모델은 이를 목표로 쓰지 않았다.

이 논문은 두 가지를 동시에 내놓는다. 첫째, **Universal Brain Model** — 다섯 장치를 각자의 입력층으로 읽는 하나의 마스크드 오토인코더로, 113.1k시간(526개 연구, 38.1k명)의 공개 기록에 사전학습됐다. 가려진 뇌 토큰을 복원하면서 동시에 자극 특징을 예측한다. 둘째, **NeuralBench 확장** — 74개 과제, 132개 task–device 쌍(99개 공개 데이터셋, 15.2k 피험자), 60개 모델을 같은 프로토콜로 비교하는 벤치마크다. 보고된 결과는 다섯 장치 벤치마크 **모두에서 1위**, 132쌍 중 73%에서 top-3, 그리고 모델 크기·컴퓨트에 따라 검증 손실과 과제 점수가 함께 오르는 스케일링 법칙이다.

---

## 2. 아키텍처 및 정식화 (Architecture & Formulation)

### A. 한 창(window)의 다섯 단계

Figure 2a의 흐름은 다섯 단계다.

1. **Tokenize and embed** — 기록 창을 시공간 패치(뇌 토큰)로 자르고, 장치별 토크나이저로 각 패치를 토큰에 사영한다. 자극이 제시됐으면 50 ms마다 자극 특징 토큰도 만든다.
2. **Mask** — 한 창의 뇌 토큰 중 정확히 75%(1,024개 중 768개)를 무작위로 가린다. 자극 스트림은 **항상 전부** 가린다.
3. **Encode** — 공유 transformer 인코더가 보이는 25% 토큰만 읽는다(4개의 register 토큰과 학습된 장치 임베딩 포함).
4. **Decode** — 4층·인코더 폭의 절반인 공유 디코더가 가려진 뇌 패치와 자극 특징을 예측한다.
5. **Adapt** — 사전학습 뒤에는 인코더만 남기고, 각 과제에 선형/어텐티브 프로브, LoRA, 전체 미세조정(AP-FT)으로 적응한다.

핵심 설계는 **장치마다 토크나이저와 예측 목표만 다르고, 인코더·디코더·목적함수 형태·하이퍼파라미터는 모든 장치가 공유**한다는 점이다.

### B. 장치별 토크나이저 — "한 토큰 = 한 공간 단위 × 한 시간 패치"

| 항목 | EEG | MEG | iEEG | fMRI | fNIRS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 표본화 | 200 Hz | 200 Hz | 500 Hz | 1 Hz | 5 Hz |
| 전처리 | 0.1–75 Hz 대역 + 50/60 Hz 노치, 채널별 강건 스케일·±20 절단 | EEG와 동일 | 0.1–200 Hz 대역 + 같은 노치, ±20 | 추세 제거·회색질 좌표당 z-score | 0.01–0.5 Hz, 강건 스케일·±5, HbO·HbR |
| 창 길이 | 8 s | 8 s | 8 s | 16 s(자극 5 s 뒤 시작) | 16 s(자극 5 s 뒤 시작) |
| 공간 단위 | 채널 1개 | 센서 1개 | 접점 1개 | Glasser 영역 360 + 피질하 47 = 407 중 128 | 광원–검출기 쌍 1개(1.5 cm 미만 단락 제외) 중 128 |
| 토큰 패치 | 0.5 s | 0.5 s | 0.5 s | 2 s | 2 s |
| 창당 토큰 | 64채널 × 16 = 1,024 | 64 센서 × 16 = 1,024 | 64 접점 × 16 = 1,024 | 128 영역 × 8 = 1,024 | 128 쌍 × 8 = 1,024 |
| 입력 인코더 | NeuroCLUS 합성곱 스택(4×128채널, 커널 9/7/3/3, 스트라이드 5/4/2/2, GroupNorm·GELU) + 선형 | EEG와 동일 | 자체 합성곱 스택 | 영역별 rank-64 사영 → 공유 사영 | 선형 |
| 위치·보조 특징 | MNI305 3D 위치(m) | MNI305 위치 3 + 방향 3 + 자기·그라디오미터 one-hot 2 | MNI 좌표(스케일 ×4.348; 문서상 좌표계는 이슈 #37) + DKT 영역·전극형 | 91k fsLR grayordinate 표준 순서(영역 인덱스) | 쌍 중점의 MNI305 위치 + 영역·타입(선택) |

- fMRI는 91,282 grayordinate를 표준 순서로 받아 407개 영역(Glasser 360 + 피질하 47)으로 묶고, 창마다 그중 128개 영역을 무작위로 뽑는다. fNIRS는 한 쌍의 HbO·HbR을 연속 채널로 다룬다.
- 자극 토큰은 20 Hz(토큰당 50 ms)로, 텍스트 Llama-3.2-3B(3,072차원) · 오디오 w2v-BERT 2.0(1,024차원, 영상 사운드트랙 포함) · 영상 DINOv2-L(1,024차원)을 각각 깊이의 2/3에서 읽어 이어 붙인 **5,120차원**이다. 없는 모달리티는 0으로 채운다.
- 다운스트림 평가에서는 창당 최대 64채널 제한이 사라지고 인코더가 기록의 **모든 채널**을 읽는다.

### C. 토큰 임베딩 — 한 MNI 공간과 하나의 시간 축

토큰 $i$의 임베딩은 패치 내용·시각·위치·센서 종류·장치를 더한 것이다.

$$
e_{i} = P_{d}\left(\mathrm{Tok}(d, x_{i})\right) + e^{\mathrm{time}}(t_{i}) + e^{\mathrm{pos}}\left(p_{u(i)}\right) + e^{\mathrm{type}}(u(i)) + e^{\mathrm{dev}}(d)
$$

- $x_{i}$는 장치 $d$의 시공간 패치, $P_{d}$는 장치별 사영, $t_{i}$는 패치 중심의 창 시작 기준 시각(사인 임베딩)이다.
- $p_{u(i)}$는 공간 단위 $u$의 3D 위치로, EEG·MEG 센서와 fNIRS 쌍 중점은 헤드 프레임에서 fsaverage 템플릿을 거쳐 MNI로, iEEG 접점과 fMRI 영역은 MNI 좌표로 읽는다. Fourier 특징은 20 cm 단위(`coordinate_scale: 5.0`/m)로 만든다. 위치가 없는 채널용 학습된 unknown 코드가 따로 있다.
- $e^{\mathrm{type}}$은 MEG 센서 방향·코일형, iEEG·fNIRS의 DKT 영역과 전극형 같은 선택적 특징을 담는다.
- $e^{\mathrm{dev}}$는 학습된 장치 임베딩이다. 토큰 순서는 transformer 안에 위치 임베딩으로 들어가지 않고, **위치·시간은 오직 이 토큰 임베딩으로만** 들어간다.

이 설계가 다섯 장치를 한 인코더로 묶는 접점이다. "같은 좌표계(MNI)에서 같은 시간(패치 중심 시각)에 잡힌 같은 종류의 단위"라면, 장치가 무엇이든 인코더에게 같은 문법의 토큰이 된다.

### D. 마스킹과 잔차 벡터 양자화 목적

한 창의 뇌 토큰 집합을 $\lbrace 1, \dots, N \rbrace$ ($N = 1{,}024$)이라 하고, 가려진 인덱스 집합을 $M$, 보이는 집합을 $V$라 하자. 정확히 $\lvert V \rvert = 0.25 N = 256$이다. 인코더는 보이는 토큰과 4개의 register 토큰만 읽는다.

$$
\lbrace z_{i} : i \in V \rbrace = \mathrm{Enc}\left( \lbrace e_{i} : i \in V \rbrace \cup \lbrace r_{1}, \dots, r_{4} \rbrace \right)
$$

가려진 뇌 패치의 목표는 패치별로 z-정규화한 $\tilde{x}$를 **잔차 벡터 양자화(RVQ, Zeghidour et al. 2022)** 한 이산 코드다. 코드북 $C_{\ell} = (c_{\ell,1}, \dots, c_{\ell,K})$ ($L = 4$계층, $K = 512$, iEEG는 $K = 2{,}048$)에 대해

$$
r_{i,0} = x_{i}, \qquad k_{i,\ell} = \arg\min_{k} \left\lVert r_{i,\ell-1} - c_{\ell,k} \right\rVert_{2}^{2}, \qquad r_{i,\ell} = r_{i,\ell-1} - c_{\ell,k_{i,\ell}}
$$

이며($x_{i}$는 패치 $i$의 z-정규화 값), 코드북은 **별도 토크나이저 네트워크 없이** 사전학습 중 k-means로 초기화해 지수이동평균(감쇠 0.99)으로 갱신하다가 1,000스텝 뒤 동결한다. 즉 LaBraM·BrainOmni·NeuroRVQ처럼 "신경 토크나이저를 먼저 학습하는 2단계"가 아니라 **1단계 사전학습**이다.

코드 예측 손실은 레이블 스무딩 0.1을 준 교차엔트로피를 $\ln K$로 나눠 정규화한다.

$$
\mathcal{L}^{\mathrm{code}} = \frac{1}{\lvert M \rvert} \sum_{i \in M} \frac{1}{L} \sum_{\ell=1}^{L} \frac{\mathrm{CE}\left( p_{\theta}(c_{i,\ell} \mid z_{V}), c_{i,\ell} \right)}{\ln K}
$$

z-정규화가 패치의 진폭을 지우므로, 모델은 코드와 함께 **패치의 로그표준편차** $g_{i} = \log \sigma_{i}$도 회귀한다(예측 $a_{i}$, MSE 가중치 1). iEEG는 코드·로그표준편차에 더해 z-정규화 패치 자체도 MSE로 회귀한다. fMRI는 RVQ 없이 패치별 선형 판독으로 z-정규화 패치를 MSE 회귀하고, 패치 평균과 로그표준편차를 가중치 2로 함께 회귀한다(회귀하는 통계량마다 배치 분산으로 나눠 정규화). "정규화가 절대 스케일과 느린 진폭 변화 정보를 버리지 않게" 하는 장치다.

### E. 자극 특징 목표 — 완전히 가려진 두 번째 스트림

자극이 동반된 창에서는 위에 적은 5,120차원 자극 스트림 전체를 디코더가 MSE로 회귀한다.

$$
\mathcal{L}^{\mathrm{stim}} = \frac{1}{\lvert S \rvert} \sum_{t \in S} \left\lVert v_{t} - s_{t} \right\rVert_{2}^{2}
$$

- 자극 스트림은 항상 전부 마스킹되므로 인코더는 뇌 활동만으로 자극 특징을 복원하는 법을 배운다. 자극 토큰은 뇌 토큰과 같은 시간 임베딩을 쓰고, 디코더를 공유한다.
- 행동·임상 라벨은 사전학습 목표로 쓰지 않는다.
- 자극 목표는 연구당 자극 제시 횟수 $r$에 대해 확률 $\min(1, 33/r)$로만 유지한다(자극 dropout). 자극이 동반된 시간은 전체 사전학습 시간의 **3%**(약 3.4k시간)뿐이지만, 아래의 풀 샘플링이 자극 포함 창의 비중을 약 25%로 끌어올린다.

장치 손실은 배치에서 그 장치가 차지하는 창 비중 $\pi_{d}$로 가중해 합친다.

$$
\mathcal{L} = \sum_{d=1}^{5} \pi_{d}\left( \mathcal{L}^{\mathrm{brain}}(d) + \mathcal{L}^{\mathrm{stim}}(d) \right)
$$

### F. 인코더·디코더와 다섯 크기

인코더는 Llama식 블록(RMSNorm, SwiGLU)에 **양방향 어텐션**을 쓰고 dropout이 없다. register 토큰 4개(Darcet et al. 2024)와 학습된 장치 임베딩을 더한다. 디코더는 공유 4층·폭 $d/2$·헤드 수는 인코더와 같은 구조이며 **사전학습에만** 쓴다.

| 크기 | 레이어 | 폭 $d$ | 헤드 | 인코더 파라미터 | 입력 투영 포함 | 피크 학습률 | 공개 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| xtiny | 6 | 128 | 2 | 1.6M | 46M | 1.2e-3 | Hugging Face v0.1 |
| tiny | 12 | 192 | 3 | 5.3M | 50M | 8e-4 | Hugging Face v0.1 |
| small | 12 | 384 | 6 | 21M | 66M | 4e-4 | Hugging Face v0.1 |
| base | 12 | 768 | 12 | 85M | 130M | 2e-4 | Hugging Face v0.1 |
| large | 24 | 1024 | 16 | 308M | 354M | 1.5e-4 | 미공개("coming soon") |

- 피크 학습률은 폭에 대해 $\eta = 2\times 10^{-4} \cdot 768/d$로 맞춘다. 데이터·배치·스텝 수를 고정하고 크기만 바꾼 비교가 성립하도록 한 스케일링 규칙이다(3장 D절).
- 작은 크기에서 "입력 투영 포함" 파라미터가 인코더의 30–40배로 커지는 이유는 다섯 장치가 각자의 합성곱 토크나이저·영역 사영을 갖기 때문이다(xtiny 1.6M → 46M).
- 참고로 저장소 `configs/model_sizes.yaml`의 주석은 xtiny 1.2M·large 302M로 적혀 있고, 논문·README·HF 카드에는 없는 `huge`(632M) 설정도 들어 있다(4장 12번).

### G. 데이터·샘플링·최적화

| 장치 | 사전학습 시간 | 연구 수 | 피험자 수(연구별 집계) | 창 비중 |
| :--- | ---: | ---: | ---: | ---: |
| iEEG | 61.1k h | 207 | 4.1k | 30% |
| EEG | 42.3k h | 108 | 22.0k | 29% |
| fMRI | 6.5k h | 63 | 7.7k | 17% |
| MEG | 1.6k h | 68 | 1.9k | 15% |
| fNIRS | 1.5k h | 80 | 2.4k | 9% |
| 합계 | 113.1k h | 526 | 38.1k | 100% |

- **풀 샘플링**. 장치마다 자극이 있는 연구와 없는 연구 두 풀을 두고(fNIRS는 한 풀), 풀의 창 배분은 시간의 **4제곱근**에 비례, 풀 안의 연구 배분은 창 수의 **제곱근**에 비례한다. 61.1k시간 iEEG와 1.5k시간 fNIRS의 격차를 줄이면서 자극 포함 창을 약 25%까지 끌어올리는 설계다. 이 비중이 곧 손실 가중치 $\pi_{d}$가 된다.
- **창·배치**. EEG·MEG·iEEG는 8초(토큰 1,024, 채널 최대 64개 무작위 추출), fMRI·fNIRS는 16초(영역·쌍 128개 무작위 추출)의 비겹침 창이다. 배치는 창 1,024개, 8×H100, bf16, `torch.compile`이다.
- **최적화**. AdamW(가중치 감쇠 0.02, $\beta_{2}$ 0.999, large는 0.95), 그래디언트 클리핑 1.0. 스케일링 실험은 모든 크기가 90,000스텝(약 92M 창, 94B 뇌 토큰)으로 one-cycle 스케줄($\eta/20 \to \eta \to \eta/20$, 10% 워밍업, 코사인)을 쓴다. 논문의 비교 대상 모델은 **large를 396,000스텝** 학습한 것으로, 워밍업-안정-감쇠 스케줄이다 — 9,000스텝까지 선형으로 $1.5\times 10^{-4}$까지 올리고 360,000스텝까지 상수, 마지막 36,000스텝을 $1-\sqrt{t}$로 0까지 감쇠한다. 모델 카드는 이 학습에 **590 GPU-hour(8×H100에서 73시간)** 이 걸렸다고 적는다.
- **검증**. 기록의 5%를 검증으로 떼고 매 3,000스텝마다 같은 30,720개 창으로 평가해 뇌 토큰 손실이 가장 낮은 체크포인트를 저장한다(early stopping 없음).
- **누출 차단**. NeuralBench 테스트 창과, 피험자 분할 과제의 테스트·검증 피험자 기록을 사전학습에서 제외한다. 132쌍 중 95쌍의 데이터셋은 코퍼스에서 통째로 빼고, 데이터가 희소한 37쌍은 테스트·검증 기록만 뺀다. `transforms.py`와 `neuralbench_holdout.py`의 `TestWindow`·`PretrainSpan` 이벤트 변환이 이 규칙을 구현한다.

### H. 공개 코드의 구조와 실행 경로

이 저장소는 **얇은 래퍼**다. 인코더·토크나이저·손실·학습 루프는 `facebookresearch/neuroai` 모노레포의 `neuraltrain`에, 데이터 파이프라인은 `neuralset`, 벤치마크는 `neuralbench`, 다운로드는 `neuralfetch`에 있고 모두 `==0.5.0`으로 고정된다. 저장소 안에는 그 위의 접착·설정·실행 코드가 있다.

| 파일 | 역할 |
| :--- | :--- |
| `universal_brain/checkpoints.py` | `resolve(model, revision)`가 크기 문자열(`hf://facebook/universal-brain-<size>`), 로컬 릴리스 폴더(`config.json`·`model.safetensors`), 사전학습 런 체크포인트(`config.yaml`)를 해석한다. `load_encoder(model, device=, revision=)`는 무그래디언트 추론에서 서브배치를 하나씩 장치로 옮기고 토큰을 입력 장치로 돌려주는 `OnDeviceEncoder` 래퍼를 씌운다(진행 막대 포함, `progress=False`로 끔) |
| `universal_brain/processor.py` | `load_processor(model, device=)`가 체크포인트의 `brain_model_config.tokenizers.<device>`에서 Neuralset `BaseExtractor`(신호 `neuro`, 위치 `positions`)를 만들어 `Processor`를 만든다. `processor(recording, starts=, duration=)`는 `x`(창, 채널, 샘플)와 `channel_positions`를 돌려준다. fMRI는 CIFTI dtseries 헤더에서 TR을 읽어 1/TR Hz로 읽고, fNIRS는 `.snirf`·NIRx `.hdr`·Hitachi `.csv`·Boxy `.txt` 파일에서 읽는다 |
| `configs/defaults.yaml` | `RandomMask`(비율 0.75, exact), 시간 임베딩(`TimeInSeconds`, base 640·max_frequency 10 Hz, 가장 느린 주기 64초), 공간 임베딩(`ChannelPositionEmbeddings`, 3D·단위 20 cm·위치 미상 학습 코드), `ConvStackPatchCnn`, `target_normalization: true`, `regressed_target_stats: [log_std]`, quantizer `{4, 512}`, `CodeCrossEntropyLoss`(label smoothing 0.1, normalize), Slurm 기본값 |
| `configs/eeg·meg·ieeg·fmri·fnirs.yaml` | 장치별 연구 체인(`!study_chain`)과 홀드아웃 태그(`strict`·`speech`·`reading`·`other`), `subset_weights`(학습 시간의 0.25제곱), 토크나이저·패치 설정. 설치되지 않은 연구는 건너뛴다 |
| `configs/model_sizes.yaml`, `stim.yaml`, `grids/` | 다섯 크기(xtiny–large)와 `huge`, 자극 설정, 그리고 `scaling`(5개 크기 90k 스텝), `ablations`(공동 base + 장치별 단독 1/5 배치 51창·4 GPU), `wsd`(large 396k 스텝 warmup-stable-decay) 그리드 |
| `transforms.py`, `neuralbench_holdout.py` | `TestWindow`·`PretrainSpan` 이벤트, `MarkTestStimuli`·`MarkSiblingTest`·`PretrainSpans`·`DropSharedSubjects` — NeuralBench 테스트 창과 분할 피험자를 사전학습 창에서 빼는 이벤트 변환 |
| `launch.py` | YAML·환경변수로 설정을 합치고 실행 이름을 만들어 Slurm 작업(또는 `--print`)을 낸다. `python -m universal_brain.launch --devices eeg meg --size base --print`, `--grid scaling`, `--grid wsd --cooldown <run>/epochs/epoch=119.ckpt --cooldown-epochs 12`, `--evaluate` |
| `yaml_tags.py`, `config_utils.py` | `!study_chain`·`!merge`·`!preset`·`!cluster` YAML 태그와 로더. `NEURALSET_STUDY_FOLDER`, `UNIVERSAL_BRAIN_DIR`, `NEURALSET_PRESETS_CACHE_FOLDER`, `SLURM_*`·`EXTRACTOR_*`·`CPU_*`, `WANDB_HOST`·`WANDB_ENTITY` 환경변수 |
| `_no_triton.py` | Triton 없는 CPU 전용 PyTorch·macOS에서 MoE 커널을 건너뛰게 한다. v0.1.1 릴리스 노트의 변경점 |
| 테스트 5개 파일 | `test_channel_features.py` 9, `test_encoder.py` 14, `test_launch.py` 28, `test_processor.py` 1, `test_transforms.py` 25 — 합 77개. CI는 ruff `check`·`format --check`와 uv + CPU torch로 pytest 실행 |

CPU 몇 분이면 도는 최소 실행 경로(README):

```python
import mne
import torch

from universal_brain import load_encoder, load_processor

path = mne.datasets.sample.data_path() / "MEG" / "sample" / "sample_audvis_raw.fif"
processor = load_processor("base", device="eeg")
encoder = load_encoder("base", device="eeg")

inputs = processor(path, starts=[0, 8, 16], duration=8)  # 세 개의 8 s 창
with torch.no_grad():
    tokens = encoder(**inputs)  # (3 windows, 60 channels x 16 patches, 768)
embedding = tokens.mean(dim=1)  # 창당 한 벡터, 예: 선형 프로브용
```

벤치마크 평가와 사전학습은 별도 CLI로 부른다.

```bash
pip install neuralbench
neuralbench eeg lite -m universal_brain_eeg -w frozen_no-agg_attentive lpft_no-agg_attentive --checkpoint hf://facebook/universal-brain-small
python -m universal_brain.launch --grid scaling
```

---

## 3. 구조적 비교 및 정량 결과 (Comparative Positioning & Quantitative Results)

### A. NeuralBench — "더미 예측자 0, 완벽 100"의 정규화 점수

이 작업은 NeuralBench를 EEG(원래 36과제)에서 MEG·iEEG·fMRI·fNIRS로 확장해 **74개 채점 과제(+점수가 매겨지지 않는 Signal 5과제)**, 132개 task–device 쌍, 99개 공개 데이터셋, 15.2k 피험자로 만들었다. 장치별 과제 수는 EEG 35(23개 모델), MEG 24(15), iEEG 27(16), fMRI 26(19), fNIRS 20(10), 합 132쌍이다. 과제는 일곱 범주로 묶인다 — Vision 19쌍, Audition & language 33, Motor 19, Executive function 15, States 18, Clinical 14, Traits 14. NeuralBench-Extended는 과제당 데이터셋을 늘려 235개 데이터셋·19.6k 참가자·24.5k시간을 만들며, 그 위에서도 모델 순위는 거의 유지된다(장치별 Kendall $\tau$ 0.85·0.92·0.73·0.95·0.91). Lite 스위트는 범주당 주 데이터셋 하나(7개)만으로 빠르게 거른다.

점수는 각 데이터셋에서 세 시드 평균 $s$를 더미 예측자 $s_{\mathrm{dummy}}$와 완벽 점수 $s_{\mathrm{perfect}}$ 사이로 정규화한 뒤, 데이터셋 → 과제 → 범주 → 장치 순으로 같은 가중 평균한다(범주 가중치 동일).

$$
\tilde{s} = \mathrm{clip}\left( \frac{s - s_{\mathrm{dummy}}}{s_{\mathrm{perfect}} - s_{\mathrm{dummy}}}, 0, 1 \right) \times 100
$$

- 과제 하나의 비중은 범주 크기에 따라 1.4%에서 14.3%다. 점수는 다른 모델과 무관한 절대 척도지만 **다른 장치·다른 스위트 버전과는 비교할 수 없다**.
- 과제별 단일 헤드라인 지표는 다음과 같다: 단일 라벨 분류는 balanced accuracy, 다중 라벨 분류는 macro-F1, 회귀는 Pearson $r$, 검색(retrieval)은 CLIP 손실로 학습해 **검색 AUC**를 쓴다. $M$개 후보 중 정답 자극의 순위를 $r_{i}$라 하면

$$
\mathrm{AUC} = \frac{1}{N} \sum_{i=1}^{N} \left(1 - \frac{r_{i} - 1}{M - 1}\right)
$$

로, 정답이 항상 1위면 1, 우연이면 0.5다(이전 EEG v1.0의 top-5 정확도를 대체).

- **적응 전략은 네 가지**다. ① 동결 인코더 출력의 평균에 선형 프로브, ② 학습된 질의(query)가 모든 토큰에 어텐션하는 어텐티브 프로브(Bardes et al. 2024), ③ AP-LoRA(프로브 3에폭 뒤 rank 8, 스케일 인자 $\alpha=16$, dropout 0.1 어댑터), ④ **AP-FT**(LP-FT 스케줄: 프로브 3에폭 → 인코더 전체를 학습률 $10^{-4}$·AdamW 가중치 감쇠 0.05로 최대 40에폭, patience 10). 논문의 헤드라인 수치는 AP-FT다.
- **위생 규칙**. 라벨을 뇌 없이도 맞히는 지름길(사이트·창 순서·길이/빈도 등)을 대조 분석으로 걸러내고(fMRI HCP-YA 블록 설계 5과제는 창 위치만으로 94–100%여서 제외), 시드 간 신뢰도는 ICC(1,k) 0.75 이상인 데이터셋만 포함한다. fMRI 임상 3과제는 사이트만으로 55.4%·46.1%까지 맞힐 수 있어 사이트를 학습·테스트에 공통으로 두지 않는 분할로 바꿨다. 시드 3개, 40개 파운데이션 모델 + 20개 과제별 모델(장치별 평가 수는 23·15·16·19·10, 합 83회 — 다중 장치 모델은 고유 모델 수 60에서 한 번만 센다).

### B. 장치별 리더보드 — 다섯 장치 모두 1위

| 장치 | 과제 | 모델 수 | **Universal Brain Model** | 2위 | 3위 | 최하위 |
| :--- | ---: | ---: | ---: | :--- | :--- | :--- |
| EEG | 35 | 23 | **46.9** | NeuroRVQ 44.2 | REVE 42.0 | BDTCN 19.2 |
| MEG | 24 | 15 | **38.5** | REVE 36.7 | Brain-OF 30.6 | ATCNet 12.5 |
| iEEG | 27 | 16 | **43.5** | PopT 32.3 | DIVER-1 30.0 | Deep4Net 16.6 |
| fMRI | 26 | 19 | **52.9** | CortexMAE-F 50.5 | CortexMAE-P 49.0 | BrainMass 7.2 |
| fNIRS | 20 | 10 | **36.1** | GeoNIRS 30.3 | MtReNIRS 30.2 | SimpleConv 17.2 |

- 다섯 장치 모두에서 1위이며, 여유는 iEEG +11.2·fNIRS +5.8, 반면 EEG +2.7·MEG +1.8·fMRI +2.4로 얇은 장치도 있다(각 과제 3시드 s.e.m.은 Figure 3a).
- 132 task–device 쌍의 **73%에서 top-3**이고, 35개 장치×범주 조합 중 **24개에서 1위**(손수 만든 특징과 최고 과제별 모델만 남긴 비교에서도 25개)다.
- 범주별로는 Vision·Audition & language·Motor·Executive function의 86쌍 중 52쌍에서 1위(60%, 중앙 순위 1), States 18쌍 중 7쌍, Traits·Clinical은 28쌍 중 6쌍(21%, 중앙 순위 4)이다. 즉 **지각·언어·운동 디코딩은 강하고 임상·특질 예측은 약하다**.
- 상위 경쟁자 지형: EEG는 NeuroRVQ·REVE·LaBraM·DIVER-1·ST-EEGFormer, MEG는 REVE·Brain-OF·BBL·CTNet, iEEG는 PopT·DIVER-1·BrainBERT, fMRI는 CortexMAE-F/P/V·ReadyNeuro·MS-SiT, fNIRS는 GeoNIRS·MtReNIRS·Jung-MAE가 2–3위권이다. 최하위는 EEG BDTCN 19.2, MEG ATCNet 12.5, iEEG Deep4Net 16.6, fMRI BrainMass 7.2, fNIRS SimpleConv 17.2다.

### C. 적응 전략 민감도 — 선형 프로브는 모델을 과소평가한다

Figure 3d는 같은 동결 인코더라도 읽는 방법에 따라 점수가 크게 달라짐을 보인다. 전체 미세조정(AP-FT) 점수에 대한 상대 점수로, LoRA는 **95–100%**, 동결 특징 위 어텐티브 프로브는 **70–90%**, 선형 프로브는 절반에도 못 미치는 경우가 많다. 선형 프로브에서는 파운데이션 모델이 EEG·MEG·fMRI에서 최고 과제별 아키텍처에 모두 밀렸고, EEG·MEG에서 선형 프로브 순위와 전체 미세조정 순위의 상관은 Kendall $\tau$ 0.10·0.07에 불과했다. "동결 선형 프로브로 파운데이션 모델을 평가한다"는 관행이 모델의 능력을 체계적으로 감춘다는 것이 이 벤치마크의 방법론적 주장이다.

### D. 스케일링 법칙과 절제

**스케일링.** 다섯 크기(1.6M–308M 인코더)를 같은 데이터·배치·90,000스텝으로 학습하면 모든 장치에서 큰 모델이 매 시점 더 낮은 검증 손실을 내고, 종료 시점 손실은 컴퓨트에 대해 약 2자릿수 범위에서 멱법칙을 따른다($R^{2}$ 0.95(EEG)–0.996(fMRI), 308M에서 포화 징후 없음). 파라미터에 대한 종료 손실 $L = a N^{-\alpha}$의 지수는 다음과 같다(Figure S8b).

| 장치 | $\alpha$ | $R^{2}$ |
| :--- | ---: | ---: |
| EEG | 0.027 | 0.95 |
| MEG | 0.028 | 0.97 |
| iEEG | 0.014 | 0.97 |
| fMRI | 0.022 | 1.00 |
| fNIRS | 0.012 | 0.98 |

- 큰 모델이 같은 손실에 더 적은 토큰으로 도달한다(샘플 효율). 이는 언어 모델에서 온 관찰이다.
- **검증 손실이 다운스트림 점수를 예측한다.** 90,000스텝 시점 검증 손실과 NeuralBench 점수의 순위 상관은 EEG·MEG·fMRI에서 Spearman $\rho = -1$, iEEG·fNIRS에서 $-0.9$이고, 선형 적합의 $R^{2}$는 fNIRS 0.79에서 EEG 0.99다. 경쟁 모델들에서는 크기와 다운스트림 성능의 관계가 약한 것과 대조된다.

**절제**(Figure 4c–e, 공동 base 90k 스텝 기준, AP-FT 점수 차이, 과제·시드 부트스트랩 95% 구간):

| 변형 | 평균 차이 | 유의한 장치 | 비고 |
| :--- | ---: | :--- | :--- |
| 사전학습 vs 처음부터 과제별 학습 | **+10.4점** | 다섯 장치 모두(8.7 fMRI – 14.3 MEG) | 132쌍 중 112쌍(85%)에서 사전학습 모델이 우세, 35개 장치×범주 세포 중 33개 |
| 자극 특징 목표 추가 vs 제거 | **+1.6점** | MEG +2.4, fMRI +1.9 | EEG +0.7·iEEG +0.3·fNIRS +2.6은 비유의. 22/35 세포, 77/132 쌍에서 이득. 자극은 시간의 3%뿐 |
| 5개 장치 공동 vs 장치 단독(같은 크기·스텝, 1/5 배치) | **+1.0점** | MEG +2.9, iEEG +1.4 | fMRI −0.3(비유의), fNIRS +0.7. MEG 7개 범주 중 6개·24과제 중 18개 개선, iEEG 27과제 중 19개 개선 |

### E. 구체적 응용 — 벤치마크 밖의 실제 과제

| 응용 | 데이터·설정 | 지표 | Universal Brain Model | 비교 모델 |
| :--- | :--- | :--- | :--- | :--- |
| 본 이미지 검색 | NOD-EEG/MEG/fMRI, 본 이미지의 DINOv2 임베딩 예측, 100지선다 | top-1 | 6.6%·5.4%·15.9% | NeuroRVQ 5.2%(EEG)·Brain-OF 3.7%(MEG)·CortexMAE-F 13.8%(fMRI), 우연 1% |
| 타이핑 디코딩 | MEG typing(23명, 29키, 학습과 다른 테스트 문장 26개) | 문자 정확도 중앙값 | 0.71 | Brain2Qwerty v1 0.63(23명 전원에서 우세, sign test $p=2\times 10^{-7}$) |
| 손 악력 디코딩 | ECoG, 환자 16명 | Pearson $r$ | 0.65 | 대역파워 ridge 0.39($p=3\times 10^{-5}$) |
| 발작 검출 | 임상 두피 EEG, 평가 환자 34명, 시간당 오경보 1회 | 발작 검출률 | 75% | SeizureTransformer 60%(Wilcoxon $p=0.03$, 사전학습에 없던 9명에서는 82% vs 46%, 비유의) |
| 수면 단계 분류 | HMC, 31개 테스트 야간 | balanced accuracy | 0.79 | log 대역파워 선형 프로브 0.69($p=9\times 10^{-10}$) |
| 자극 특징 재구성 | MEG 이야기 48개 / fMRI 영화 48명 | PC1 상관 $r$ | MEG 음성 0.87·텍스트 0.58 / fMRI 음성 0.97·영상 0.84 | (재구성 품질 비교) |
| 뇌 신호 재구성 | 75% 토큰을 가리고 공간 필드 복원 | 공간 상관 $r$ | MEG 0.85–0.89 / fMRI 0.70–0.92 | 최근접 3채널 보간보다 6/6 비교에서 우세($p<10^{-8}$) |

- **시공간 구조 보존**. 동결 토큰에 ridge 회귀를 걸어 원신호와 비교하면, 공간 조직의 순위 상관 중앙값 0.69, 시간 경과의 상관 중앙값 0.93을 보존한다. 과제 디코딩은 12과제 중 10과제에서 원신호보다 유의하게 낫고 2과제는 동등하다. 특히 iEEG 운동 실행에서는 토큰이 빠른 진동(고감마) 전력을 선형으로 거의 완벽히 복원해 원신호의 위상 고정 성분만 읽는 선형 판독을 앞선다(다섯 대역 전력을 다 써도 $r=0.62$, 토큰은 0.73).
- **교차 장치 번역과 결합**. 같은 순간에 기록된 다른 장치를 한 인코더로 예측하게 하면(동시 기록 iEEG→두피 EEG 상관 0.36 vs DIVER-1 0.24, iEEG→단일 뉴런 0.26 vs 0.09, EEG→iEEG 0.48 vs NeuroRVQ 0.35, MEG→시상하부 iEEG 0.35 vs BBL 0.23) 모든 과제에서 입력 장치의 기존 파운데이션 모델을 앞선다. 반면 **두 장치를 한 forward에 넣어 결합**하면 3개 데이터셋 중 1개(EEG+fNIRS 정신 산수 +4.7 동결·+2.5 미세조정)에서만 이득이고, 정신 작업부하는 −1.4, 운동은 이미 천장에 가까워 −2.9였다.
- **강건성**. 학습 예시 1–100%, SNR −18–24 dB, 채널 2개–전체로 열화한 Lite 과제에서도 동결 어텐티브 프로브로 최고 파운데이션·과제별 모델·손수 특징과 비교된다(Figure S9).

### F. 튜토리얼 실측 — tiny를 CPU에서 몇 분

저장소의 노트북 5개는 공개 데이터 일부를 내려받아 동결 tiny 인코더 토큰에 ridge 분류·회귀를 걸고 원신호 기준선과 비교한다. 노트북에 저장된 출력값은 다음과 같다.

| 노트북 | 과제·데이터 | 원신호·기준선 | Universal Brain Model tiny |
| :--- | :--- | :--- | :--- |
| `eeg_meg_decoding` | MNE sample, 4자극(좌/우 톤·체커보드), MEG → EEG | 87.2% / 68.2% | 91.0% / 77.9% |
| `ieeg_decoding` | Merk et al. 2022, 왼손 악력, ECoG 1명 | 대역파워 0.77 (원신호 0.49) | 0.80 |
| `fnirs_decoding` | InterGenSynchrony, 나이(18–35 vs 69+), 31 dyad | 창 50%·참가자 60% | 89%·89% |
| `fmri_decoding` | NOD, 영상의 동물 여부, 참가자 1명 6런 | 56.6% | 65.2% |
| `fmri_volumetric` | nilearn 발달 fMRI, 아동/성인, 16·32·64 s | 신호 79.4/78.7/73.4%, 연결성 86.2/90.6/94.3% | 93.9/97.6/98.2% |

노트북은 모두 Colab 배지로 열 수 있고, `load_processor`가 체크포인트 설정에서 전처리를 그대로 읽으므로 사용자가 전처리를 다시 구현할 필요가 없다.

### G. 선행 연구와의 구조적 비교

| 모델 | 장치 범위 | 설계 요지 | NeuralBench 최고 순위 |
| :--- | :--- | :--- | :--- |
| **Universal Brain Model** | EEG·MEG·iEEG·fMRI·fNIRS | 단일 인코더, 온라인 k-means RVQ 코드 CE + 로그표준편차 + 자극 특징, MNI Fourier 위치, 1단계 사전학습 | **1위(다섯 장치 모두)** |
| BrainOmni | EEG·MEG | 센서 위치·방향·타입을 인코딩하는 토크나이저, 이산 코드 예측 | EEG 9위, MEG 9위 |
| Brain-OF | fMRI·EEG·MEG | 세 장치를 한 공간으로 사영하는 샘플러 + 공유/모달리티 전문가 MoE | MEG 3위 |
| DIVER-1 | 두피·두개내 EEG | 두 장치 EEG 사전학습 | iEEG 2위, EEG 5위 |
| REVE | EEG(벤치마크서 MEG에도) | 25,000 피험자 EEG 사전학습, 센서 위치 적응 | EEG 3위, MEG 2위 |
| NeuroRVQ | EEG | 사전학습 신경 토크나이저의 다중 스케일 코드 예측(2단계) | EEG 2위 |
| LaBraM | EEG | VQ 토크나이저의 이산 코드 예측(2단계) | EEG 4위 |
| CortexMAE-F/V/P, ReadyNeuro | fMRI | ViT-B 마스크드 오토인코더(HCP-YA 2.1k시간; F=피질 평면, V=MNI 복셀, P=400 Schaefer 영역), ReadyNeuro는 ViT-L로 837개 연구 22.4k시간 | fMRI 2·3·4위 |
| GeoNIRS·MtReNIRS | fNIRS | 각자 8개·3개 held-out 데이터셋에서 평가 | fNIRS 2·3위 |

- 이 저장소가 새로 만든 것은 새 어텐션 블록이 아니라 **다섯 장치를 한 토큰 문법으로 접는 입력 계약**이다: ① 장치별 토크나이저와 예측 목표, ② 한 MNI 공간의 위치 + 시간 + 타입 + 장치 임베딩, ③ 별도 토크나이저 없는 1단계 online RVQ, ④ 자극 특징을 완전히 가린 목표로 두는 약지도, ⑤ 이를 공정하게 비교하는 정규화 벤치마크. 논문 C.1은 다장치 벤치마크로 Brain4FMs(17모델·21 EEG/iEEG 데이터셋)가 유일하다고 적는다.
- 평가 비용도 비교 축이다. 대형 사전학습 1회가 590 GPU-hour인데, NeuralBench의 기준 모델 학습만 장치별로 EEG 6.0k·MEG 3.7k·iEEG 5.0k·fMRI 11.3k·fNIRS 14 GPU-hour(Extended는 17.7k·9.2k·11.1k·13.3k·22)이고, fMRI 원본 데이터는 141 TB(Extended 157 TB, 캐시 6.2·6.6 TB), iEEG DIVER-1의 최대 실행은 112 GB GPU 메모리를 쓴다(Figure S2). 독립 재현의 진짜 문턱은 모델이 아니라 데이터·평가 컴퓨트다.

---

## 4. 한계점 및 실패 모드 (Limitations & Trade-offs)

1. **공개 가중치는 논문의 모델이 아니다**. 논문의 장치별 1위 점수(46.9·38.5·43.5·52.9·36.1)는 large(인코더 308M, 입력층 포함 354M)를 **396,000스텝** 학습한 런의 것이다. Hugging Face에 공개된 xtiny–base(v0.1)는 출시 승인을 받은 연구 부분집합(카드 기준 전체 113k시간 중 약 61k시간)으로 **90,000스텝**만 학습한 "이 작업의 런이 아니고"(모델 카드 Table S6) large는 "coming soon"이다. 공개 가중치로 Figure 3의 수치를 그대로 재현할 수 없다.
2. **사전학습–벤치마크 겹침이 남아 있다**. 132쌍 중 95쌍의 데이터셋은 코퍼스에서 통째로 빠졌지만 37쌍은 테스트·검증 기록만 뺐고, 사전학습 코퍼스는 NeuralBench 주 데이터셋과 EEG 15/35·MEG 17/24·iEEG 1/27·fMRI 3/26·fNIRS 1/20 과제에서 겹친다(테스트 창은 가림). 게다가 공개 v0.1 체크포인트는 각 과제 주 데이터셋의 테스트만 가렸고 NeuralBench-Extended의 나머지 데이터셋은 가리지 않았다(HF 카드). 벤치마크 점수는 이 겹침을 감안해 읽어야 한다.
3. **가중치 라이선스가 비상업이다**. 코드는 MIT지만 가중치는 CC BY-NC 4.0이다. 상업 제품·임상 배포·유료 서비스에 쓰려면 별도 허가가 필요하다. 모델 카드의 범위 밖 용도(out-of-scope)는 임상 진단·모니터링·개인에 대한 결정, 사람의 특질·정신 상태·건강 추론, 대상 인구·장치·과제에 대한 검증 없는 사용이다.
4. **임상·특질 예측이 약하고 판독 방식에 민감하다**. Traits·Clinical 28쌍 중 1위는 6쌍(중앙 순위 4)이고, fMRI 임상 3과제(ADHD·자폐·치매)는 어떤 모델도 천장에 못 미치며 네 가지 판독 방식 평균에서 상위 모델 간 차이가 1.5점 이내(51.2–52.7%)로 3과제 평균의 95% 구간(약 ±4점)보다 작아 **모델을 구별할 수 없다**. 사이트 지름길을 막기 위한 분할도 적용돼 있지만, 임상 평가는 모두 소규모·후향적이다.
5. **단일 사전학습 시드와 고정된 레시피**. 구성마다 사전학습 시드가 하나다. 마스킹 비율 75%, RVQ 목표, 풀의 4제곱근 샘플링, 디코더 깊이, 창·패치 길이, 자극 인코더 선택은 개발 중 고정했고 절제하지 않았다. 그래서 "왜 75%인가, 왜 4층 디코더인가"는 이 논문으로 답할 수 없다.
6. **코퍼스 범위가 사람·비침습·공개 데이터에 갇혀 있다**. 공개 사람 기록만 쓴다. 동물 기록, 세포 해상도 장치(칼슘 이미징, 단일 뉴런 스파이킹)는 없고(별도 모델이 담당), 해부 MRI·심전도·임상 점수 같은 추가 측정도 통합하지 않는다. 행동·임상 라벨을 사전학습 목표로 쓰지 않는 것도 의도적 선택이지만 임상 전이의 상한을 만든다.
7. **장치 결합(fusion)은 아직 아니다**. 공유 인코더는 한 장치에서 다른 장치의 신호를 잘 예측하지만(장치 간 번역은 이기지만), 같은 순간의 두 장치를 한 forward에 넣으면 3개 중 1개에서만 이득이고 오히려 잃는 경우도 있다. 목적함수가 장치 간 표현 정렬을 요구하지 않고 손실을 합칠 뿐이기 때문이며, 논문은 동시 기록과 정렬 목표를 다음 단계로 남긴다.
8. **벤치마크 자체의 한계**. 논문 C.2가 네 가지를 자인한다. ① 뇌 없이도 통하는 지름길(사이트, 모터 이미지 데이터셋의 클래스 순서, 단어 길이·빈도)이 일부 과제에 남아 점수가 "의도한 과정의 상한"이 된다. ② 공유 판독이 채널별 스트림을 가진 모델을 과소평가한다 — MEG-XL은 한 MEGIN 데이터셋에서 공유 평균 풀링 24%, 저자 판독 70%였다. ③ 임상 fMRI는 별도 벤치마크가 필요하다. ④ 테스트 분할이 작아 순위가 불안정하고, BCI가 과대표집되고 기억은 거의 샘플링되지 않았으며 MEG·fNIRS 트랙은 빈약하다. 범주별 과제 수 차이로 과제 가중치가 1.4–14.3%로 달라지는 것도 해석 시 유의해야 한다.
9. **선형 프로브 평가 관행과의 충돌**. 이 논문의 주장 상당 부분이 "어떻게 읽느냐"에 의존한다. 동결 선형 프로브는 점수를 절반 이하로 떨어뜨리고 순위도 뒤집는다. 최소한 어텐티브 프로브나 LoRA로 비교해야 하며, 이런 전략 없이 이 모델을 다른 모델과 비교하면 오해가 생긴다.
10. **저장소의 실체는 얇은 래퍼이고 외부 패키지에 묶여 있다**. 인코더·손실·학습 루프는 `neuroai`의 `neuraltrain` 등에 있고 이 저장소는 네 개의 neuroai 패키지(neuraltrain·neuralbench·neuralset·neuralfetch)를 `==0.5.0`으로 정확히 고정하고 `exca>=0.6.2`에 의존한다. Python 3.12 이상이 필요하고, 사전학습은 Slurm·H100 클러스터와 연구 클래스(`neuralset`의 study 구현)를 전제로 한다. `main` 이력은 2026-12-09 `8bb91c7` "Initial commit" 하나뿐이고, 이 종류의 코드에는 인스턴스 수준의 새 버그가 계속 나온다.
11. **main에 미수정 결함이 공개돼 있다**(2026-12-18 기준 open issue 16·open PR 21, `main`은 여전히 `8bb91c7`). 대표적으로: NaN이 든 짧은 구간 하나가 EEG·MEG 채널의 모든 토큰을 NaN으로 만든다(#17); 몽타주에 없는 채널은 위치 패딩값을 받아 경고 없이 **0 토큰**으로 인코딩된다(#25); 33초 이하 EEG·MEG 기록이 필터 문제로 거부되고 메시지가 노출되지 않은 옵션을 가리킨다(#27); TemplateFlow의 Glasser 라벨 갱신 이후 fMRI 토크나이저 로드가 SHA-256 불일치로 실패한다(#23); Windows CUDA 휠에는 FlashAttention이 없어 첫 GPU forward가 죽는다(#24); fNIRS 광원 위치가 이미 MNI305인 파일을 head frame으로 보고 약 5 cm 옮긴다(#40); iEEG 위치 좌표계 설명이 README(head frame)와 논문(MNI)에서 어긋난다(#37); 기록 밖의 창을 경고 없이 0으로 채운다(#14); 같은 경로의 파일을 고쳐도 Processor 캐시가 옛 기록을 계속 준다(#28); 크기 이름과 같은 로컬 체크포인트 경로가 허브 모델로 취급된다(#10); `launch --grid`가 실행 옵션을 조용히 무시한다(#18).
12. **설정·문서·코드의 드리프트**. `configs/model_sizes.yaml` 주석은 xtiny 1.2M·large 302M인데 논문·README·HF 카드는 1.6M·308M이고, 카드·논문에서 공개되지 않은 `huge`(632M) 설정이 저장소에 있다. HF 카드가 광고하는 `load_encoder(..., representation="registers")`는 v0.1.1 시그니처에 없고, 카드의 "fNIRS 손가락 두드림 튜토리얼"은 저장소의 "fNIRS 나이 예측 튜토리얼"과 다르다. 버전을 고정하지 않고 인용하면 어긋난다.
13. **재현·평가의 컴퓨트와 저장 비용이 크다**. 대형 사전학습 590 GPU-hour, 벤치마크 기준 모델 학습만 장치별 3.7k–17.7k GPU-hour, fMRI 원본 141 TB, 최대 실행 112 GB GPU(DIVER-1). 개인 연구실 규모에서는 전체 NeuralBench 재평가가 사실상 불가능하고, Lite 스위트·소규모 튜토리얼로 범위를 줄여야 한다.
14. **1위와 2위의 간격이 장치마다 다르다**. iEEG(+11.2)·fNIRS(+5.8)는 여유가 있지만 EEG(+2.7)·MEG(+1.8)·fMRI(+2.4)는 3시드 s.e.m.(Figure 3a)을 감안해 해석해야 한다. "다섯 장치 모두 1위"는 방향으로는 일관되지만 개별 장치의 우위가 통계적으로 단단한지는 과제별 시드 분산을 함께 봐야 한다. 점수는 같은 스위트 버전 안에서만 비교 가능하다.

---

## 5. 연구 및 실무 활용 포인트 (Research Impact)

- **이질적 시계열을 위한 "토큰 계약"의 일반형**. 장치마다 다른 표본화(200 Hz·500 Hz·1 Hz·5 Hz), 창 길이(8 s·16 s), 공간 단위(채널·접점·Glasser 영역·광원–검출기 쌍)를 **공간 단위 × 시간 패치 + MNI Fourier 위치 + 시간 임베딩 + 타입 + 장치**라는 한 문법으로 접은 것이 이 저장소에서 가장 이식성이 높은 설계다. 뇌 기록이 아니어도 "서로 다른 센서망·다른 샘플링의 시계열을 한 transformer에 넣는" 문제(산업 센서, 웨어러블, 천문·지구 관측)에 그대로 옮겨진다.
- **별도 토크나이저 없는 1단계 RVQ**. z-정규화한 패치에 k-means로 코드북을 초기화하고 EMA로 갱신하다 1,000스텝 뒤 동결해 곧바로 코드 예측 CE를 학습하는 방식은, VQ 토크나이저 사전학습 단계를 없애 파이프라인과 하이퍼파라미터를 하나 줄인다. 코드북을 "데이터로 한 번 접고 동결"한다는 단순함이 재현성에 유리하다.
- **정규화가 버리는 것을 따로 예측한다**. 패치 z-score가 진폭과 느린 변화를 지우므로 **로그표준편차**(fMRI는 평균까지)를 보조 목표로 회귀한다. "정규화 전 보존량을 예측 목표로 되돌리는" 이 장치는 어떤 정규화 기반 자기지도 학습에도 적용된다.
- **이미 존재하는 다중 모달 감독을 약지도로 쓰기**. 텍스트·오디오·영상의 동결 임베딩(Llama-3.2-3B·w2v-BERT 2.0·DINOv2-L)을 20 Hz 스트림으로 이어 붙여 **항상 전부 가린 목표**로 두면, 자극이 동반된 시간이 3%뿐이어도 평균 +1.6점(지원이 적은 MEG +2.4·fMRI +1.9)을 얻는다. 자극 제시 횟수에 따른 dropout 확률 $\min(1, 33/r)$과 풀 4제곱근 샘플링이 이 희소 감독을 배치의 약 25%로 끌어올린다.
- **다장치 코퍼스의 샘플링 설계**. 풀 배분을 시간의 4제곱근, 풀 안 연구 배분을 창 수의 제곱근에 비례하게 두고, 장치 손실을 배치 창 비중 $\pi_{d}$로 가중하는 계산은 드물다(자극 포함 여부로 갈라진 풀 배분에 그대로 반영된다). 데이터가 불균형한 멀티도메인 사전학습에서 그대로 참고할 수 있는 공식이다.
- **벤치마크 방법론**. "더미 0 · 완벽 100" 정규화, 범주 동일 가중, 데이터셋→과제→범주 평균, 시드 간 ICC $\ge 0.75$ 필터, 지름길 대조 분석, 그리고 **선형 프로브 대신 어텐티브 프로브·LP-FT를 헤드라인으로** 두는 원칙은 다른 파운데이션 모델 벤치마크 설계에 바로 쓸 수 있다. "동결 선형 프로브로 평가하지 말라"는 Figure 3d의 결과는 특히 강한 메시지다.
- **해석 가능성**. 동결 토큰이 원신호의 공간 조직(순위 상관 중앙값 0.69)과 시간 경과(0.93)를 보존하고, 고감마 전력 같은 빠른 진동 정보를 선형으로 판독 가능하게 담는다는 결과는 "토큰 어디에서 무엇을 읽을 수 있는가"를 과제별로 지도처럼 그릴 수 있음을 보여준다. 공간 단위별·패치별 ridge 판독으로 영역–시간 해상도를 그대로 측정하는 분석틀은 다른 생체신호 파운데이션 모델에도 이식된다.
- **바로 쓸 수 있는 실무 진입점**. `pip install universal-brain` 뒤 `load_processor`와 `load_encoder` 두 함수로 MNE가 읽는 파일(EEG·MEG·iEEG·fNIRS)이나 fsLR CIFTI(fMRI)를 창 단위 토큰으로 바꿀 수 있고, `revision`으로 허브 리비전을 고정하며, 무그래디언트 추론은 서브배치로 장치를 오가게 해 CPU에서도 돈다. 튜토리얼 5개는 공개 데이터 일부로 tiny 가중치의 동결 특징이 원신호·대역파워 ridge 기준선을 대부분 앞서는 것을 보여준다(예: fNIRS 나이 50%→89%, fMRI 아동/성인 79.4%→93.9%, MEG 4자극 87.2%→91.0%). 다만 상업 이용은 가중치 라이선스(CC BY-NC 4.0)와 모델 카드의 범위 밖 용도 제한을 먼저 확인해야 한다.
