# ✏️ Kaggle

## 1. Kaggle 사용법

### 1-1. 등급
- Novice, Contributor(회원 인증), Expert, Master, Grandmaster
- Competitions, Datasets, Notebooks, Discussions 요소에서 받은 메달의 등급과 수를 기준으로 나뉨

### 1-2. 구성
- 데이터셋(Datasets): 전 세계 기업 및 연구자가 공유하는 수천 개의 데이터를 무료로 다운로드 및 활용
- 경진대회(Competitions): 정형 데이터 예측, 이미지 분류 등 다양한 과제를 해결하고 순위에 따라 상금이나 포인트를 얻음
- 코드(Code/Notebooks): 브라우저에서 직접 파이썬/R 코드를 작성하고 실행할 수 있는 클라우드 환경(Jupyter Notebook)을 제공
- 토론(Discussions): 다른 참가자들과 아이디어를 공유하고 질문

## 2. Competitions
- Status

| 상태        | 의미                    |
| --------- | --------------------- |
| Active    | 현재 진행 중인 대회           |
| Entered   | 내가 참가 등록한 대회          |
| Completed | 종료된 대회                |
| Spotlight | Kaggle이 추천하는 인기/주목 대회 |
- Categories

| 카테고리                | 의미                | 특징                       |
| ------------------- | ----------------- | ------------------------ |
| **Featured**        | 기업·기관이 주최하는 공식 대회 | 상금 있음, 참가자 많음, 우승 솔루션 공개 |
| **Research**        | 연구 목적 대회          | 논문 수준, 최신 AI 기법 활용       |
| **Getting Started** | 입문자 학습용 대회        | Titanic, House Prices 등  |
| **Playground**      | 실습용 소규모 대회        | 데이터 작고 난이도 낮음            |
| **Community**       | 사용자가 만든 대회        | 품질 편차 큼                  |
| **Simulation**      | 시뮬레이션 기반 대회       | 현실 문제를 가상 환경으로 구현        |
| **Hackathons**      | 단기 이벤트 대회         | 기간 짧고 행사성 성격             |

- 학습 시, 참가 팀 수가 1,000개 이상인 Completed 상태의 Featured 또는 Getting Started 대회를 추천
  - 우승 솔루션 공개 확률 높음 (Discussion에 우승 솔루션 글이 있는지 먼저 확인)
  - Discussion 자료 풍부
  - Notebook 많음
  - 최적화 기법 분석 가능

### 2-1. Competitions 관련
- **Kernel Only Competition**
  - 일반 대회는 내 PC -> 모델 학습 -> 결과 제출 가능
  - Kernel Only 대회는 Kaggle 서버 -> 코드 실행 -> 결과 제출 만 가능
  - 커널(Kernel) : Notebook 즉, Kaggle 서버에서 실행되는 Python 코드
  - 참가자가 로컬 PC에서 학습한 결과를 업로드하는 것이 아니라 Kaggle 서버에서 코드 자체를 실행해야 하는 대회
- **Validation**
  - Validation Score : 내가 만든 검증 데이터에서 측정한 점수
  - Public LB(Leaderboard) : Kaggle 공개 테스트셋에서 측정한 점수
  - Private LB : 최종 순위를 결정하는 비공개 점수

### 2-2. Competitions 우승 솔루션 링크
- 트윗 감정 분석 https://www.kaggle.com/competitions/tweet-sentiment-extraction/discussion/159477
- APTOS 2019 시각장애 탐지 https://www.kaggle.com/competitions/aptos2019-blindness-detection/writeups/guanshuo-xu-1st-place-solution-summary
- 유해 댓글 분류 과제 https://www.kaggle.com/competitions/jigsaw-toxic-comment-classification-challenge/writeups/toxic-crusaders-1st-place-solution-overview
- 혹등고래 식별 http://kaggle.com/competitions/humpback-whale-identification/writeups/earhian-venn-tom-a-l-kail-1st-solution-classificat
  - 3위 : https://www.kaggle.com/competitions/humpback-whale-identification/writeups/pudae-3rd-place-solution-with-code-arcface

# ✏️ Kaggle Study

## 3. APTOS 2019 Blindness Detection (APTOS 2019 시각장애 탐지)
- https://www.kaggle.com/competitions/aptos2019-blindness-detection/
- Completed 상태 / Featured Competitions / 2,928개 팀 참여
- 대회 주최자 : 아시아태평양 원격안과학회(APTOS)
- **문제 유형**	: 이미지 분류(Image Classification)

### 3-1. 개요
- 인도의 아라빈드 안과 병원(Aravind Eye Hospital)은 의료 검진이 어려운 농촌 지역 주민들을 대상으로 당뇨병성 망막병증(Diabetic Retinopathy)을 조기에 발견하고 예방하고자 함
- 기존의 방식은 환자의 망막 사진을 촬영한 후, 전문 의사가 직접 이미지를 검토하여 당뇨병성 망막병증을 진단 -> 많은 시간과 인력이 소요됨
- 의료 서비스를 더 많은 지역으로 확대하기 위해 AI를 활용한 자동 진단 시스템이 필요
- 목표 : 수천 장의 망막 이미지를 학습하여 당뇨병성 망막병증의 존재 여부와 심각도를 자동으로 판별하는 머신러닝 모델을 개발하는 것
- 기대 효과 : 실명을 예방하는 데 기여 + 향후 녹내장이나 황반변성 등 다른 질병을 탐지하는 데에도 활용 가능

### 3-2. 평가(Evaluation)
- **목표** : 당뇨병성 망막병증(Diabetic Retinopathy) 심각도 0~4단계 분류
  - 이미지에는 0, 1, 2, 3, 4의 다섯 가지 등급이 존재
- **성능 평가 지표** : Quadratic Weighted Kappa(QWK)
  - 예측값과 실제값의 차이를 고려하는 지표 (평가자가 부여한 점수와 예측 점수 간의 차이를 계산하여 산출)
  - 실제 등급과 가까운 예측에는 작은 패널티를 부여하고, 차이가 큰 예측에는 큰 패널티를 부여
  - 질병의 심각도를 단계별로 분류하는 의료 영상 문제에 적합한 평가 방법
  - 0(평가자 간 무작위 일치)에서 1(평가자 간 완벽한 일치) 사이의 값을 가짐
- Accuracy 대신 QWK 사용하는 이유
  - 실제 정답이 4일 때, 모델 예측이 0이거나 3이어도 Accuracy는 둘 다 틀린 것으로 처리
  - 의료 분야에서는 0과 3의 차이가 매우 크므로 QWK를 사용

### 3-3. 데이터셋(Dataset)
- **입력 데이터** : 안저 사진 촬영을 통해 얻은 다수의 망막 이미지
  - Fundus photography(안저 촬영) : 안과에서 특수 카메라(안저 카메라)를 이용해 눈의 가장 안쪽 부위인 안저(Fundus)를 고해상도로 촬영하는 검사
  ![image](https://github.com/ynjch97/ynjch97/blob/main/photos/kaggle/3_Image.png?raw=true)
- 임상의는 각 이미지에 대해 당뇨병성 망막병증의 심각도를 0에서 4까지의 척도로 평가

| 등급 | 의미         |
| -- | ---------- |
| 0  | 정상         |
| 1  | 경증         |
| 2  | 중등도        |
| 3  | 중증         |
| 4  | 증식성(가장 위험) |
- 데이터는 다양한 환경에서 수집되어 품질 편차와 노이즈가 존재
  - 전처리와 데이터 증강을 통한 최적화가 필수적
- **파일 목록**
  - `train.csv` : 학습 레이블
  - `test.csv` : 테스트 데이터 세트 ( diagnosis이 변수들의 값을 예측해야 함)
  - `sample_submission.csv` :  올바른 형식의 샘플 제출 파일
  - `train.zip` : 학습 데이터셋 이미지
  - `test.zip` : 공개 테스트 세트 이미지

### 3-4. 1위 솔루션
- https://www.kaggle.com/competitions/aptos2019-blindness-detection/writeups/guanshuo-xu-1st-place-solution-summary

#### 3-4-1. 전처리(Preprocessing)
- 최적화 기법 : **데이터 변환(Data Transformation)**
- 적용 내용 : 이미지 Resize 수행 / 추가적인 이미지 보정 미적용
  - 복잡한 이미지 전처리 대신 단순 resizing만 적용하고 원본 이미지를 최대한 유지하는 전략을 사용
- 적용 이유 : Deep Neural Network가 원본 특징을 충분히 학습 가능
- 효과 : 데이터의 핵심 특징 유지 / 불필요한 전처리 과정 제거

#### 3-4-2. 모델 및 입력 크기(Models and Input sizes)
- 최적화 기법 : **앙상블 학습(Ensemble Learning)**
  - 효과 : 각 모델의 오류를 상쇄, 여러 모델의 예측 결과를 결합하여 일반화 성능 향상, 과적합 완화
- 최종 결과물은 8개 CNN 모델의 예측값을 단순 평균(Simple Averaging)내어 생성
  - 하나의 강력한 모델을 사용한 것이 아니라, 여러 CNN 모델을 조합하여 최종 성능을 높임
  ![image](https://github.com/ynjch97/ynjch97/blob/main/photos/kaggle/3_Model.png?raw=true)
- 최종 모델 수 : 8개
- 사용 모델	: Inception-ResNet-v2, Inception-v4, SE-ResNeXt50, SE-ResNeXt101
  - Inception 계열 모델과 ResNet 계열 모델을 함께 사용하는 경우 성능이 잘 나오는 경향이 있다는 의견
- Ensemble 방식 : 단순 평균(Simple Averaging)
- 입력 크기 : 384, 512
  - 입력 크기가 커질수록 성능이 향상되는 현상을 관찰하여 입력 크기를 키움

#### 3-4-3. 손실, 증강, 풀링(Loss, Augmentations, Pooling)
- 손실 함수(Loss Function)
  - 모든 모델에서 nn.SmoothL1Loss() 사용
  - Ensemble 과정의 일관성과 단순화를 위해 하나의 Loss Function만 사용
- 데이터 증강(Data Augmentation)
  - 최적화 기법 : **데이터 증강(Data Augmentation)**
  - 다양한 이미지 변환을 적용하여 학습 데이터 다양성 확보
  - 기대 효과 : 데이터 다양성 증가 -> 과적합 방지
```python
contrast_range=0.2,
brightness_range=20.,
hue_range=10.,
saturation_range=20.,
blur_and_sharpen=True,
rotate_range=180.,
scale_range=0.2,
shear_range=0.2,
shift_range=0.2,
do_mirror=True,
```
- 풀링(Pooling)
  - 최적화 기법 : **모델구조 최적화(Model Architecture Optimization)**
  - 마지막 풀링 레이어에 기존 Average Pooling 대신 GeM(Generalized Mean Pooling) 적용
  - 테스트 결과 GeM이 Average Pooling보다 더 우수한 성능을 보임 (특징 추출 성능 향상)
```python
from torch.nn.parameter import Parameter
def gem(x, p=3, eps=1e-6):
    return F.avg_pool2d(x.clamp(min=eps).pow(p), (x.size(-2), x.size(-1))).pow(1./p)
class GeM(nn.Module):
    def __init__(self, p=3, eps=1e-6):
        super(GeM,self).__init__()
        self.p = Parameter(torch.ones(1)*p)
        self.eps = eps
    def forward(self, x):
        return gem(x, p=self.p, eps=self.eps)       
    def __repr__(self):
        return self.__class__.__name__ + '(' + 'p=' + '{:.4f}'.format(self.p.data.tolist()[0]) + ', ' + 'eps=' + str(self.eps) + ')'
model = se_resnet50(num_classes=1000, pretrained='imagenet')
model.avg_pool = GeM()
```

#### 3-4-4. 학습 및 테스트(Training and Testing)
- 1단계
  - 더 안정적인 성능 평가를 위해 서로 다른 seed를 사용하여 2개씩 학습
  - Public LB에 과적합되는 것을 방지하기 위해 hyperparameter의 자유도를 최소화
  - 5 epoch 단위로 탐색
  - 1단계 학습 후의 결과 확인

| 모델                  | Public LB | Private LB |
| ------------------- | :-------: | :--------: |
| Inception-ResNet-v2 | 0.831     | 0.927      |
| Inception-v4        | 0.826     | 0.924      |
| SE-ResNeXt50        | 0.826     | 0.931      |
| SE-ResNeXt101       | 0.819     | 0.923      |
| Ensemble            | 0.844     | 0.934      |

- 2단계
  - 최적화 기법 : **정보 병합(Data Fusion)**
    - 데이터를 통합하여 더 풍부한 정보를 제공 -> 일반화 성능 향상
  - 성능 향상을 위해 학습 데이터를 추가
  - Pseudo-labelled Public Test Data / Idrid Dataset / Messidor Dataset
  - Idrid Dataset 처리 : 레이블 편향(Labeling Bias)을 줄이기 위해 원본 레이블 + 1단계 모델 예측값의 평균을 사용하여 레이블을 보정
  - Messidor Dataset 처리 : 1단계 모델의 예측값을 활용하여 레이블을 재조정, 이상치(Outlier)를 평균값 기반으로 보정
- 3단계
  - 최적화 기법 : **하이퍼파라미터 튜닝(Hyperparameter Tuning)**
  - 1단계 모델을 10 epoch 추가 학습
  - QWK Threshold 조정 : [0.5, 1.5, 2.5, 3.5] -> [0.7, 1.5, 2.5, 3.5]
  - Private LB 결과가 향상되었음

| 구분               | 점수                         |
| ----------------- | :--------------------------: |
| 10 epoch 학습      | Public 0.850 / Private 0.935 |
| QWK Threshold 조정 | Public 0.850 / Private 0.936 |