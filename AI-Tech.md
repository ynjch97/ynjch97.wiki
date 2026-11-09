## 🔶 임베딩(Embedding)
- AI가 이해할 수 있도록 텍스트를 숫자 벡터로 변환하는 과정
- 벡터가 가까울수록 의미가 비슷하다는 의미

### OpenAI text-embedding-3-small

### BAAI/bge-m3

### multilingual-e5

### Ollama Embedding

## 🔶 Vector DB
- 벡터를 저장하고, 주어진 벡터와 비슷한 벡터를 검색하는 데이터베이스

### FAISS(Facebook AI Similarity Search)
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

### Chroma

### pgvector

### Pinecone

### Milvus

### Weaviate

## 🔶 검색기(Retriever)

### Vector Search
- 임베딩으로 표현한 의미 기준으로 검색
- 동의어, 자연어 질문에 유리 / 정확한 숫자·고유명사 구분에 약할 수 있음
- 유사도 계산 기준
  - `코사인 유사도(Cosine Similarity)` : 두 벡터 사이의 각도(코사인 값)를 이용, 두 벡터가 향하는 방향 비교 (값이 클수록 유사)
  - `내적(Inner Product / Dot Product)` : 방향과 벡터 크기를 함께 반영 (값이 클수록 유사)
    - 모든 벡터의 크기를 1로 정규화하면 `내적 = 코사인 유사도` 가 됨
  - `L2 거리(Euclidean Distance / 유클리드 거리)` : 벡터 사이의 직선 최단 거리 (값이 작을수록 유사)
- 인덱스 검색 방식
  - 수많은 벡터 중 가장 유사한 데이터를 일일이 비교하지 않고 빠르게 찾아내기 위한 근사 최근접 이웃(ANN, Approximate Nearest Neighbor) 탐색 구조
  - `IVF(Inverted File Index / 역파일 인덱스)` : 벡터 공간을 구역(클러스터)으로 나눠두고 질문 벡터와 가장 가까운 일부 구역만 선택해 검색 (속도와 검색 정확도 사이 조절 가능, 메모리 효율)
  - `HNSW(Hierarchical Navigable Small World)` : 그래프를 정밀하게 탐색하며 가까운 벡터 검색, 벡터 데이터베이스에서 가장 널리 쓰이는 방식 (높은 정확도와 속도, 높은 메모리 사용)
  
### BM25
- 문서 내 특정 단어의 출현 빈도와 문서 길이를 종합적으로 고려하여, 해당 키워드가 얼마나 중요한지 가중치를 계산하는 가장 강력하고 전통적인 '키워드 일치 기반' 검색 알고리즘

### Hybrid Search
- BM25 방식(키워드 매칭)과 인공지능이 문맥을 이해하는 벡터 의미 검색(유사도 계산)을 결합한 방식
- 두 방식의 장점만 취하여 검색 성능과 정확도를 극대화하는 최신 기법
  - 결과를 그대로 더하지 않고, 점수를 정규화 or RRF처럼 순위를 합치는 방식 사용

## 🔶 재정렬(Reranker)

## 🔶 LLM Framework
- LLM 애플리케이션을 개발하기 위한 종합 프레임워크

### LangChain

### LlamaIndex
- 데이터 인덱싱/검색 강점

## 🔶 Agent/Workflow Framework
- Agent의 실행 흐름(State, Node, Edge)을 관리하는 프레임워크

### LangGraph
- 순환 구조 및 상태 기반 에이전트 제어

### CrewAI

### Multi Agent

## 🔶 LLM Model

### GPT-5.5

### Claude

### Gemini

### DeepSeek

### Ollama

## 🔶 Database

### PostgreSQL

### MongoDB

## 🔶 Server

### FastAPI
- 파이썬 기반의 현대적이고 고성능인 웹 API 프레임워크
- AI 시스템을 웹 서비스 형태로 제공하기 위한 API 서버
- 파이썬 타입 힌트(Type Hints)를 기반으로 하여 배우기 쉬움
- 기존 프레임워크 대비 개발 속도가 최대 300% 빠름


