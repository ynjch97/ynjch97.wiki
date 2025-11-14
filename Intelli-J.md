# 1. Intelli J 세팅
- Maven, Node.js 환경으로 세팅

## 1-1. JDK 세팅
- File > Project Structure > Project Settings > Project
  - SDK : JDK 1.8
  - Language Level : SDK default (8)
- build > The SDK is not specified for module TestApp... 발생 시 : Configure
- Run > 오류 발생 시 ctrl + shift + alt + S > Problems > fix 클릭하여 문제 해결
- LinkageError occurred while loading main class IQExtractMain 오류 (java.lang.UnsupportedClassVersionError)
  - 상단 Run > Edit Configuration > 버전 변경
  - ctrl + alt + S > Build, Execution, Deployment > Compiler > Java Compiler > Project Bytecode Version > 11

## 1-2. Maven
- 메이븐 설치 : 3.8.1 버전 
- 환경변수 편집 > 시스템 변수 > Path 
  - `C:\Program Files\Maven\apache-maven-3.8.1\bin` 추가
- Nexus Repository 사용
  - 프로젝트 진행 시 외부 Repository 접속이 어려우므로, 필요한 라이브러리를 다운받을 수 있게 사내망에 저장소 생성 필요
  - 중요 라이브러리를 자체적으로 관리할 수 있음
  - 외부 Repository에 접속하기 어려운 경우 프록시 역할

## 1-3. Node.js
-  nvm 설치 : [https://github.com/coreybutler/nvm-windows/releases](https://github.com/coreybutler/nvm-windows/releases)
  - nvm-setup.zip 을 다운로드
  - `nvm-setup.exe` 실행 후 버전 확인 : `nvm version`
  - nvm 에 설치된 Node 리스트 보기 : `nvm ls`
- Node 설치 : [https://nodejs.org/en](https://nodejs.org/en)
  - `node-v14.17.1-x64.msi`

### 1-3-1. nvm
- node.js의 버전관리 도구 (Node Version Manager)
- node.js는 버전이 빠르게 바뀌므로 동일한 서버 환경 내에서 여러 버전을 전환하면서 사용할 수 있어 유용함
- 여러 버전의 node.js를 설치, 버전을 선택해서 사용
- Mac/Linux에서만 사용 가능 (Window 환경에서는 nvm-windows 설치, node.js와 npm을 설치하는 것이 좋음)

### 1-3-2. nvm 에서 Node 설치하기
- 노드 버전 확인 후 필요한 버전을 다운로드
  - 버전 확인 : [https://nodejs.org/en/download/releases](https://nodejs.org/en/download/releases)
  - LTS 버전이 안정적 (LTS 중 가장 최신 버전을 추천)
- 특정 버전을 사용하려면 `use` 명령어로 활성화
``` bash
nvm install 17.5.0
nvm use 17.5.0
```
- 특정 버전의 Node 삭제 : `nvm uninstall 17.5.0`
- Default 버전 지정 : `nvm alias default v12.18.2`

### 1-3-3. Node.js 실행
- VS Code 프로그램 > Terminal > New Terminal 
  - `$ mvn package` 실행
- 아래 명령어로 구동
``` bash
$ npm install
$ npm run dev # dev 버전으로 run 할 것을 의미
```

## 1-4. Tomcat
- 외부 라이브러리 추가로 설정 : `Apache Tomcat/9.0.30`
- File > Project Structure > Project Settings > Libraries > 추가 버튼 > Java 로 선택하여 Tomcat 파일 선택

## 1-5. Lombok
- C:\Users\YNJCH\.m2\repository\org\projectlombok\lombok\1.18.12 => lombok-1.18.12.jar 실행
  - IntelliJ 2020년 버전 이후로는 설치 없이 사용 가능하므로 Skip

# 2. Intelli J 활용

## 2-1. 단축키

### 2-1-1. 일반
|단축키|설명|
|---|---|
|Ctrl + Alt + S|설정(Settings) 열기|
|Ctrl + Alt + Shift + S|프로젝트 구조(Project Structure) 열기|

### 2-1-2. 검색
|단축키|설명|
|---|---|
|Ctrl + N|검색창 열기 (Alt + 방향키로 탭 이동)|
|Shift + Shift|전체 검색|
|Ctrl + Shift + F|문자열 검색창 열기|
|Ctrl + F|현재 파일에서 검색|
|Ctrl + R|현재 파일에서 문자열 대체|
|F3 / Shift + F3|검색 결과에서 이전/이후 이동|

### 2-1-3. 이동
|단축키|설명|
|---|---|
|Alt + ← / Alt + →|에디터 탭 이동|
|Alt + Shift + ↑ / ↓|선택 라인 혹은 영역을 위/아래로 이동(문법 관계 없이)|
|Ctrl + Shift + ↑ / ↓|선택 라인 혹은 영역을 위/아래로 이동(메서드 벗어날 수 없음)|
|ESC|에디터로 포커스 이동, 변경 사항 적용하지 않고 팝업 창 닫기|
|Ctrl + G|몇 번째 라인으로 이동할지 입력|
|Ctrl + E|최근 열어본 파일 목록 (최근 실행 파일)|
|Ctrl + Shift + E|최근 위치 목록|
|Ctrl + [ / ]|괄호의 시작과 끝으로 이동|
|Ctrl + F12|파일의 클래스 구조|

### 2-1-4. 에디터
|단축키|설명|
|---|---|
|Ctrl + Space|기본 코드 자동완성|
|Ctrl + Shift + Space|스마트 자동완성|
|Ctrl + Shift + Enter|문장 자동완성(조건문, 반복문 등)|
|Alt + Insert|getter, setter, 생성자 자동완성|
|Alt + Enter|오류 수정, 인텐션 액션, 검사 (코드에 필요한 적당한 액션)|
|Ctrl + /|라인 단위 주석 처리(//)|
|Ctrl + Shift + /|블록 단위 주석 처리 (/* */)|
|Ctrl + D|라인 복제|
|Ctrl + Y|커서가 있는 라인 삭제|
|Ctrl + P|메서드 파라미터 자동완성|
|Ctrl + Q|JavaDoc 조회|
|Ctrl + O|Override 가능한 메서드 목록을 확인해 코드 자동생성|
|Ctrl + I|Implement(구현) 가능한 메서드 목록을 확인해 코드 자동생성|
|Ctrl + .|블록 접기/열기|
|Ctrl + W|커서 위치의 코드 영역 확대해가면서 선택|
|Ctrl + Shift + W|커서 위치의 코드 영역 축소해가면서 선택|
|Ctrl + Shift + U|대/소문자 변경|
|Ctrl + Shift + J|라인 합치기|
|Ctrl + Alt + I|들여쓰기 정렬|
|Ctrl + Alt + L|코드 정렬|
|Ctrl + Alt + Enter|커서 윗행에 라인 추가하고 편집|
|Shift + Enter|커서 아래 행에 라인 추가하고 편집|

### 2-1-5. 리팩토링
|단축키|설명|
|---|---|
|Shift + F6|이름 일괄 변경(Refactor > Rename)|
|Ctrl + Shift + F6|타입 일괄 변경|
|Ctrl + Alt + O|사용하지 않는 Import 문 정리|
|Shift + Ctrl + Alt + T|사용 가능한 리팩토링 옵션 표시|

### 2-1-6. 디버깅
|단축키|설명|
|---|---|
|F7|현재 메서드로 들어가기|
|F8|다음 라인으로 이동|
|Shift + F8|현재 메서드를 호출한 곳으로 가기|
|Alt + F8|현재 라인에서 사용 가능한 모든 코드를 실행|
|Alt + F9|포커스 되어있는 라인으로 이동|
|F9|다음 Breakpoint 까지 진행|

### 2-1-7. 프로젝트 빌드/실행
|단축키|설명|
|---|---|
|Ctrl + F9|프로젝트 빌드|
|Shift + F9|프로젝트 디버그|
|Shift + F10|프로젝트 실행|
|Ctrl + Shift + T|클래스에 대한 테스트 케이스 생성 및 이동|
|Ctrl + Ctrl|Run Anything|

### 2-1-8. VCS(Version Control System)
|단축키|설명|
|---|---|
|Ctrl + K|Commit|
|Ctrl + T|프로젝트 Update|
|Ctrl + Shift + K|Push|
|Alt + `|VCS 메뉴 팝업|