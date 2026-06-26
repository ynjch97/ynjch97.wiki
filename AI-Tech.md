## 🔶 임베딩(Embedding)
- 문장을 AI가 이해할 수 있도록 숫자 벡터로 변환하는 과정

### OpenAI text-embedding-3-small

### BAAI/bge-m3

### multilingual-e5

### Ollama Embedding

## 🔶 Vector DB

### FAISS(Facebook AI Similarity Search)
- https://wikidocs.net/234014
- 밀집 벡터의 효율적인 유사도 검색과 클러스터링을 위한 라이브러리
- 임베딩된 문서들을 저장하고, 질문과 가장 비슷한 문서를 빠르게 찾는 검색 시스템

### Chroma

### pgvector

### Pinecone

### Milvus

### Weaviate

## 🔶 검색기(Retriever)

### Vector Search

### BM25
- 문서 내 특정 단어의 출현 빈도와 문서 길이를 종합적으로 고려하여, 해당 키워드가 얼마나 중요한지 가중치를 계산하는 가장 강력하고 전통적인 '키워드 일치 기반' 검색 알고리즘

### Hybrid Search
- BM25 방식(키워드 매칭)과 인공지능이 문맥을 이해하는 벡터 의미 검색(유사도 계산)을 결합한 방식
- 두 방식의 장점만 취하여 검색 성능과 정확도를 극대화하는 최신 기법

## 🔶 재정렬(Reranker)

## 🔶 LLM Framework
- LLM 애플리케이션을 개발하기 위한 종합 프레임워크

### LangChain

### LlamaIndex

## 🔶 Agent/Workflow Framework
- Agent의 실행 흐름(State, Node, Edge)을 관리하는 프레임워크

### LangGraph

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


