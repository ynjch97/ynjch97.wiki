## 🌈 Python

### 1. 설치
- [Python 다운로드 페이지](http://www.python.org/downloads)
- "Add Python 3.7 to PATH" 옵션 선택하여 install
- 아래와 같이 버전 확인
``` cmd 
C:\Users\xxx> python -V
Python 3.8.5
```

#### 1-1. Python 개발 실습
- Nomad Coders [Python으로 웹 스크래퍼 만들기](https://nomadcoders.co/python-for-beginners)

#### 1-2. Replit
- Python 코드를 작성하려고 하는 웹 사이트 (https://replit.com/)
- Home > Create > Python 선택 > 사용할 Sandbox 를 만들어줌 (Python 코드 작성, 파일 생성 등의 작업 가능)
- Title 설정 후 `Create Repl`

### 2. 파이썬 IDLE
- 기본으로 설치되는 파이썬 IDLE 에디터
- IDLE Shell > File > New File > 코드 작성
``` python
a = 3
b = 2

if a < b :
    print("b is bigger than a")

if a > b :
    print("a is bigger than b")
```
- F5 키 또는 Run > Run Module 을 클릭하여 실행
- IDLE Shell 에 출력된 결과 확인
- cmd 창에서도 확인 가능 (ctrl + R > cmd 입력 후 엔터)
```
python D:\STUDY\git\Python/0123-1.py 
```

### 3. 파이참(Pycharm)
- [Pycharm 공식 다운로드 페이지](http://www.jetbrains.com/pycharm/download)
- 파이썬 전용 에디터로서 별도의 Extension이나 플러그인을 따로 설치할 필요가 없음
- Community용으로 다운로드 후 실행
- Next > Next > Next > Install > Finish

#### 3-1. 파이참 실행하기
- [Pycharm 실행하기](https://leirbag.tistory.com/42)

## 🌈 Python 패키지

### 1. 웹 크롤링(Web Crawling)
- 웹 크롤링 관련 설명 https://wikidocs.net/135794
- 크롬 드라이버 설치
  - Chrome 메뉴 > 도움말 > Chrome 정보 > 업데이트 안되었으면 `다시 시작` > 버전 정보 확인 (137.0.7151.56)
  - *selenium이라는 패키지가 2022년 4월에 4.6 버전으로 업데이트 되기 전까지는 크롬 드라이버를 매번 크롬 버전에 맞춰서 설치해주어야 했지만, 더 이상 그런 번거로운 일을 하지 않아도 됩니다.*
- 정적/동적 페이지의 Python 패키지

## 🌈 Python 프로젝트 관리

### 1. 가상환경(.venv)
- 프로젝트마다 라이브러리를 따로 관리하기 위해 독립된 Python 환경을 만드는 것
- 가상환경 만들기 : `python -m venv .venv`
- 활성화 : `.venv\Scripts\activate`
- 아래와 같이 `(.venv)`가 붙는지 확인
``` bash
PS D:\STUDY> python -m venv .venv
PS D:\STUDY> .venv\Scripts\activate
(.venv) PS D:\STUDY> 
```

### 2. requirements.txt
- 필요한 라이브러리 설치
``` bash
# pip : Python 라이브러리를 설치하는 프로그램
pip install openai
pip install fastapi
```
- `requirements.txt`에 저장 : `pip freeze > requirements.txt`
- 공유 받아 설치하기 : `pip install -r requirements.txt`

### 3. 캐시 파일
- `__pycache__ ` 폴더 및 `*.pyc` 파일 : Python이 자동으로 만드는 실행 캐시 파일
  - `__init__.cpython-310.pyc` : __init__.py를 Python 3.10용 바이트코드로 컴파일한 캐시 파일
  - `ABC.cpython-310.pyc` : ABC.py를 Python 3.10용 바이트코드로 컴파일한 캐시 파일
- Git 에 올리지 않는게 일반적으로, 아래와 같이 `.gitignore` 설정
``` plain
__pycache__/
*.pyc
```

## 🌈 Python 문법

### 1. 문자열
- `.strip()` : 문자열 앞뒤 공백 문자를 제거 (탭(`\t`), 줄바꿈(`\n`) 등도 포함)

### 2. if문
- `if A in B` : A 문자열이 B 에 포함되는지 여부 확인 가능


### 3. with 구문
- `with file_path.open(...) as 파일객체:`
- `open()` 함수로 파일을 연 뒤, 코드 블록을 벗어나는 순간 자동으로 파일을 닫아줌
- 개발자가 명시적으로 `close()`를 호출할 필요가 없음 -> 안정성 향상