---
UP:
  - "[[1️⃣ Figurehead]]"
  - "[[2️⃣ Engineering]]"
---

# 로컬에 Open model 설치
## 올라마 설치
[Ollama](https://ollama.com/)

## 모델 다운로드
```bash
ollama run {모델명}
```


# 랭체인 스타일로 프롬프트 작성하는 방법
##  Message
- system : 페르소나 (저는 개발자다), LLM App 의 목적 - 어플레케이션이 해야할일 정의
- human : 사람의 메세지
- AI : LLM (예제, 답변의 형식), 우리가 원하는 형태대로 답변을 하도록 함, 예제를 넣을수록 옳은 답변이 온다.
- Tool : 도구( agent)

## template 을 통해 LLM  요청
```python
# template 를 사용한 방법
# template 을 사용해야 LCEL 을 사용 할수 있다.
from langchain_core.prompts import ChatPromptTemplate

chat_prompt_template = ChatPromptTemplate.from_messages([
	("system", "Your are a helpful {role}"),
	("human", "What is the capital of {country}")
])

chat_prompt = chat_prompt_template.invoke({"country": "France", "role": "assistant"})

print(chat_prompt)
llm.invoke(chat_prompt)
```

# 답변의 형식을 컨트를 하는 방법
- parser 를 사용하지 않으면 AIMessage 객체로 응답됨. 이를 답변만 string 으로 받을수 있음
```python
from langchain_core.output_parsers import StrOutputParser

output_parser = StrOutputParser()
answer = output_parser.invoke(llm.invoke(chat_prompt_template.invoke({"country": "Korea"})))

print(answer)
```

## JsonOutputParser
- 잘 작동 안됨
- 응답 메세리가 json 형식의 문자열 메세지로 오기때문에 parser 가 에러남
- ## 대채제 : Json  으로 응답 받는 방법
	- pydantic 으로 모델 설정![[스크린샷 2025-08-31 오후 3.00.26.png]]

# LCEL 을 활용한 랭”체인” 생성하는 방법
- Runable 객체를 상속받으며 모두 invoke 메소드로 실행을 한다.
- 랭체인은 실행가능한 도구의 모음이다
- | 으로 체인 형성 

# Rag (Retrieval-Augmented Generation)
- 검색 - 증강 - 생성 
- rag 는 word 문서를 추천 (한글/pdf  추천 하지 않음)
# Vector Database 와 Embeding Model
[Embedding projector - visualization of high-dimensional data](https://projector.tensorflow.org/)
## 사용자가 원하는 정보
1. 사용자의 질문과 관련있는 데이터
	1. 관련이 있다는 것을 어떻게 판단할까
	2. 관련성 파악을 위해 vector 활용
2. Vector를 생성하는 방법
	1. Embedding 모델을 활용해서 vector를 생성함
# Langchain 과 Chroma 를 활용한 RAG 구성
1. 문서의 내용을 읽는다
2. 문서를 쪼갠다
	- 토큰수 초과로 답변을 생성하지 못할 수 있고
	- 문서가 길면 (인풋이 길면) 답변 생성이 오래걸림
3. 임베딩 -> 벡터 데이터베이스에 저장
4. 질문이 있을 때, 벡터 데이터베이스에 유사도 검색
5. 유사도 검색으로 가져온 문서를 LLM에 질문과 같이 전달

# Langchain 없이 구성하는 RAG 의 불편함
1. vector DB 추상화 없어서 vector DB 변경될때마다 코드 재 작성
2. 코드가 복잡함
3. 문서를 직접 쪼개야 하는 번거로움

# Langchain 을 활용한 Vector Database 변경 (Chroma → Pinecone)
## 차이점
- chroma 
	- in memory
- pinecon 
	- cloud 를 활용 (ex ) aws ..)

