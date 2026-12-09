# 🔶 임베딩(Embedding)
- AI가 이해할 수 있도록 텍스트를 수치화된 벡터 형태로 변환하는 과정
- 벡터가 가까울수록 의미가 비슷하다는 의미
- 텍스트 데이터를 다루는 다양한 응용 분야에서 사용 (감성 분석, 텍스트 분류, 기계 번역 등)
- 단어 임베딩(Word Embedding)
  - 원-핫 인코딩(one-hot encoding)의 문제점을 해결 (메모리 낭비, 모든 단어 쌍의 거리가 동일)
  - 단어 유사도 계산, 초기 피처 추출에 사용 (문맥 이해 불가)
  - `Word2Vec` : "비슷한 맥락에서 등장하는 단어는 비슷한 의미를 가진다"는 원리를 활용
  - `GloVe(Global Vectors for Word Representation)`
- 문장 임베딩(Sentence Embedding)
  - 문단 전체를 하나의 벡터로 변환 (ex. 모든 토큰 출력 벡터를 평균 내는 것(mean pooling))
  - Transformer 아키텍처의 발전 -> Self-Attention 은 문장 안의 모든 단어 관계를 동시에 고려
  - 문장 분류, 개체명 인식 등 다운스트림 학습에 사용

#### [임베딩 모델 선택하기](https://wikidocs.net/338685)
- 임베딩 차원(dimension) : 차원이 높을수록 -> 의미를 세밀하게 표현 가능 + 저장 공간과 검색 속도에 따른 비용 증가
- 최대 입력 길이 : 모델마다 한 번에 처리할 수 있는 토큰 수의 상한 존재
- 다국어 지원 여부 : 영어 중심으로 학습된 모델은 한국어 텍스트에서 성능 낮을 수 있음
- 방식 차이 : API 방식(인프라 관리 없이 호출하므로 비용 발생, 데이터가 외부로 전송됨) vs 자체 호스팅 방식(데이터 통제권을 유지, GPU 인프라 필요)

## OpenAI text-embedding
- 장점 : API 기반이라 별도의 인프라 없이 사용 가능, 다국어 지원, 프레임워크와 연동이 간편함(LangChain, LlamaIndex 등)
- 단점 : 데이터 보안 정책이 엄격한 환경에서는 사용 제한됨(텍스트가 OpenAI 서버로 전송), 호출 횟수에 따라 비용 누적됨
- text-embedding-3 시리즈
  - 최대 8,191 토큰의 입력을 처리 -> 긴 문단이나 짧은 문서를 통째로 임베딩 가능
  - 차원 축소(dimension reduction) 지원 -> 저장 공간과 검색 속도에서 이점, 성능 저하는 미미함
  - `text-embedding-3-small` : 1,536 차원의 벡터 생성
  - `text-embedding-3-large` : 3,072 차원의 벡터 생성, 더 세밀한 의미 구분이 필요한 경우 사용

## Sentence-BERT(SBERT)
- BERT 모델을 문장 유사도 비교에 최적화한 모델
  - BERT : 두 문장의 유사도를 구하기 위해 두 문장을 함께 모델에 넣어 속도가 매우 느림
  - 각 문장을 독립적인 하나의 벡터로 변환하도록 BERT를 재학습시킴
  - 문장마다 벡터를 미리 계산 -> 벡터 간 거리 계산만으로 유사도 비교 가능
- 오픈 소스이므로 자체 서버에서 로컬 실행 가능 (Python 라이브러리 `sentence-transformers`)
- `all-MiniLM-L6-v2` : 384 차원의 벡터 생성, 모델 크기가 작아서 CPU에서도 실행 가능, 빠른 속도, 영어 텍스트 주로 사용할 때 유용

## BGE(BAAI General Embedding)
- 중국의 BAAI(Beijing Academy of Artificial Intelligence)에서 개발한 모델
- 검색 품질 향상을 위해 질문 앞에 "Represent this sentence:"와 같은 지시문을 붙이도록 설계
- `bge-large-en-v1.5` : 1,024 차원의 벡터 생성, 영어 전용 문서 검색, 짧은 문장 매칭, 경량 서버 환경
- `bge-m3` : 다국어(한국어 우수) RAG, 긴 문서 검색, 하이브리드 검색


## E5(EmbEddings from bidirEctional Encoder rEpresentations)
- Microsoft에서 개발한 모델
- 지시문 기반으로 설계 ("query:", "passage:" 접두사를 사용하여 질문과 문서를 구분)
- `e5-large-v2` : 1,024 차원의 벡터 생성
- `multilingual-e5-large` : 다국어 지원, 한국어에서도 높은 성능

## GTE(General Text Embeddings)
- Alibaba에서 개발한 모델
- `gte-large` : 1,024 차원의 벡터 생성, 지시문 없이도 높은 성능
- `gte-Qwen2` : 대규모 언어 모델을 기반으로 한 임베딩 모델

# 🔶 Vector DB
- 벡터를 저장하고, 주어진 벡터와 비슷한 벡터를 검색하는 데이터베이스

## FAISS(Facebook AI Similarity Search)
- https://wikidocs.net/234014
- 밀집 벡터의 효율적인 유사도 검색과 클러스터링을 위한 라이브러리
- 임베딩된 문서들을 저장하고, 질문과 가장 비슷한 문서를 빠르게 찾는 검색 시스템
- 유사도 계산 기준
  - `IndexFlatIP` : 모든 벡터의 내적 비교 (벡터 정규화 시 코사인 유사도 검색에 활용)
  - `IndexFlatL2` : 모든 벡터의 L2 거리 비교 (정확한 최근접 검색, 데이터가 많으면 비교량 증가)
  - 문서·질문 벡터를 길이 1로 정규화한 뒤 내적으로 비교하는 경우가 많음 (정규화된 벡터에서는 내적이 코사인 유사도와 같아짐)
- 인덱스 검색 방식
  - `Flat` : 모든 벡터를 비교하므로 검색 품질의 기준을 잡기 좋음
  - `Flat` 으로 시작해 실제 검색 시간 측정 -> 느려질 때 `HNSW`, `IVF` 검토
``` python
matrix = np.array(vectors, dtype=np.float32, order="C", copy=True) # 입력 벡터
norms = np.linalg.norm(matrix.astype(np.float64), axis=1) # 각 벡터의 길이 계산
matrix /= norms[:, None] # 각 벡터를 자기 길이로 나눔 (이때 이미 1로 정규화 됨)
faiss.normalize_L2(matrix) # 각 벡터의 L2 길이를 1로 정규화

# IP(내적) : 정규화된 벡터는 코사인 유사도와 동일
# Flat : 검색할 때 모든 저장 벡터와 비교
index = faiss.IndexFlatIP(matrix.shape[1])
```

## Chroma

## pgvector

## Pinecone

## Milvus

## Weaviate

# 🔶 검색기(Retriever)

## Vector Search
- 임베딩으로 표현한 의미 기준으로 검색
- 동의어, 자연어 질문에 유리 / 정확한 숫자·고유명사 구분에 약할 수 있음
- 유사도 계산 기준
  - **코사인 유사도(Cosine Similarity)** : 두 벡터 사이의 각도(코사인 값)를 이용, 두 벡터가 향하는 방향 비교 (값이 클수록 유사)
  - **내적(Inner Product / Dot Product)** : 방향과 벡터 크기를 함께 반영 (값이 클수록 유사)
    - 모든 벡터의 크기를 1로 정규화하면 `내적 = 코사인 유사도` 가 됨
  - **L2 거리(Euclidean Distance / 유클리드 거리)** : 벡터 사이의 직선 최단 거리 (값이 작을수록 유사)
- 인덱스 검색 방식
  - 정확 최근접 이웃 검색(Exact Search) : 모든 벡터를 비교해 가장 가까운 벡터 검색 (ex. `Flat`)
  - 근사 최근접 이웃 검색(ANN) : 전체 벡터를 일일이 비교하지 않고, 탐색 범위를 줄여 가까운 벡터를 빠르게 검색
    - **IVF(Inverted File Index / 역파일 인덱스)** : 벡터 공간을 구역(클러스터)으로 나눠두고 질문 벡터와 가장 가까운 일부 구역만 선택해 검색 (속도와 검색 정확도 사이 조절 가능, 메모리 효율)
    - **HNSW(Hierarchical Navigable Small World)** : 그래프를 정밀하게 탐색하며 가까운 벡터 검색, 벡터 데이터베이스에서 가장 널리 쓰이는 방식 (높은 정확도와 속도, 높은 메모리 사용)
  
## BM25
- 문서 내 특정 단어의 출현 빈도와 문서 길이를 종합적으로 고려하여, 해당 키워드가 얼마나 중요한지 가중치를 계산하는 가장 강력하고 전통적인 '키워드 일치 기반' 검색 알고리즘
- BM25 Score 기준
  - 단어 출현 빈도(TF) : 검색어가 문서에 자주 등장할수록 높아짐
  - 단어 희소성(IDF) : 전체 문서에서 드물게 등장하는 단어일수록 중요하게 평가
  - 문서 길이 보정 : 같은 횟수로 등장하면 긴 문서보다 짧은 문서에서 더 중요하게 평가 (평균보다 긴 청크가 단어를 많이 포함한다는 이유만으로 유리해지는 것을 보정)

## Hybrid Search
- Vector Search + Keyword Search
  - BM25 방식(키워드 매칭)과 인공지능이 문맥을 이해하는 벡터 의미 검색(유사도 계산)을 결합한 방식
- 두 방식의 장점만 취하여 검색 성능과 정확도를 극대화하는 최신 기법
  - 결과를 그대로 더하지 않고, 점수를 정규화 or RRF처럼 순위를 합치는 방식 사용
- Hybrid Search 결과 결합 방식
  - `RRF`	: 각 검색 결과의 순위
  - `가중 점수 합산(Weighted Sum)` : 각 검색 점수에 가중치를 적용해 합산
  - `CombSUM` : 각 검색기의 정규화된 점수 합산 -> 여러 검색기에서 높은 점수를 받은 문서에 유리
  - `CombMNZ` : 합산 점수 × 해당 문서를 검색한 검색기 수 -> 여러 검색기에 공통으로 등장한 문서를 더 우대

#### RRF(Reciprocal Rank Fusion)
- 여러 검색 결과의 순위를 기준으로 점수를 매겨 하나로 합치는 방법
- 각 검색기의 점수 기준과 범위가 다르기 때문에 원래 점수 대신 각 검색 결과에서의 순위를 이용함

#### 가중 점수 합산(Weighted Sum)
- 각 검색기의 점수에 중요도에 따른 가중치를 곱한 뒤 더하는 방식
  - 예시 : `최종 점수 = 0.4 × 정규화된 BM25 점수 + 0.6 × 정규화된 벡터 검색 점수`
  - Vector Search, Keyword Search 의 비중 조절 가능
- 합산 전에 점수를 정규화하는 것이 중요

# 🔶 Agent / Workflow

## Tool Calling (Function Calling)
- LLM이 사용자 질문을 해결하기 위해 외부 함수 or API or 시스템 호출이 필요하다고 판단할 경우, 실행에 필요한 인자(Arguments)를 구조화된 JSON 형식으로 생성하는 기능
- LLM이 도구 이름과 호출 인자를 반환하고, 애플리케이션이 이를 받아 처리하는 방식
- LLM이 함수를 직접 실행하지 않음

## Agent / Workflow Framework
- Agent의 실행 흐름(State, Node, Edge)을 관리하는 프레임워크

#### LangGraph
- 순환 구조 및 상태 기반 에이전트 제어

#### CrewAI

#### Multi Agent

# 🔶 재정렬(Reranker)

# 🔶 LLM Framework
- LLM 애플리케이션을 개발하기 위한 종합 프레임워크

## LangChain

## LlamaIndex
- 데이터 인덱싱/검색 강점

# 🔶 LLM Model

## GPT-5.5

## Claude

## Gemini

## DeepSeek

## Ollama

# 🔶 Database

## PostgreSQL

## MongoDB

# 🔶 Server

## FastAPI
- 파이썬 기반의 현대적이고 고성능인 웹 API 프레임워크
- AI 시스템을 웹 서비스 형태로 제공하기 위한 API 서버
- 파이썬 타입 힌트(Type Hints)를 기반으로 하여 배우기 쉬움
- 기존 프레임워크 대비 개발 속도가 최대 300% 빠름

# 🔶 AI Model Platform

## Hugging Face
- 전 세계 AI 연구자와 개발자가 사용하는 오픈소스 AI 생태계 플랫폼 (https://huggingface.co/)
- AI 모델·데이터셋·데모를 한 곳에서 공유
- `Hub` : AI 모델의 GitHub와 같은 공간 (모델 개발 → 업로드 → 버전 관리 → 데모 배포까지)

#### Hub의 구성 요소
- `Model` : AI 모델 저장소 (BERT, GPT, Stable Diffusion)
- `Dataset` : 학습/평가 데이터 (IMDB, SQuAD, Common Voice)
- `Space` : 웹 기반 데모 (챗봇, 이미지 생성기)

#### Model
- 사전학습(pre-trained) 또는 미세조정(fine-tuned) 모델
- 바로 다운로드 또는 API 호출 가능
- 주요 모델
  - BERT : 문장 임베딩 및 문장 이해에 최적화된 모델
  - GPT-2 : 텍스트 생성 및 대화형 모델
  - T5 : 텍스트 요약, 번역, 질의응답에 사용
  - BART : 텍스트 복원 및 생성 최적화 모델
- 추가 구성 요소
  - Pipelines : 모델을 즉시 실행할 수 있는 고수준 API
  - Tokenizers : 텍스트 전처리 라이브러리
  - Transformers : 모델 호출을 위한 Python 라이브러리
  - accelerate : 모델 학습 최적화
  - gradio / streamlit : Python 기반 웹 앱 프레임워크
- 모델 검색 시 Tasks, Libraries, Languages 필터를 사용

#### Dataset
- 공개 데이터의 표준 저장소
- 학습/검증/테스트 분리
- 재현성 있는 연구 가능
- 버전 관리, 스트리밍 로딩 가능, 데이터 전처리 없이 바로 사용 가능
``` python
from datasets import load_dataset

dataset = load_dataset("imdb")
print(dataset["train"][0])
```

#### Space
- AI 모델을 웹 앱 형태로 시각화
- Gradio / Streamlit 기반
  - `Gradio` : AI 모델을 웹에서 테스트하고 공유하는 데 적합
  - `Streamlit` : 보다 정교한 데이터 분석 및 대시보드 애플리케이션에 적합