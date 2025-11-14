# 1. 디버깅 모드
- Window > Perspective > Open Perspective > Debug  또는 Window > Show View > Debug, Breakpoints, Variables, Expressions
- Breakpoint 표시할 라인에서 마우스 우클릭, Toggle Breakpoints
- 디버깅 모드로 실행
  - Breakpoint 걸린 곳에서 변수 확인 : 변수명에 마우스 오버 또는 Variables 탭 확인
  - 다음 코드 실행 : Breakpoint 에서 마우스 우클릭, Run to Line 
  - 직접 입력하여 변수 확인 및 함수 실행 : Expressions 에서 Add new expression 으로 추가하여 사용

# 2. Tomcat

## 2-1. Tomcat 설치
- https://tomcat.apache.org/download-80.cgi > 64-bit Windows zip
- Tomcat 환경 변수 설정
  - 시스템 변수 > CATALINA_HOME : 설치한 경로 입력 (C:\server\apache-tomcat-8.0.36)
  - 시스템 변수 > Path > 추가 : %CATALINA_HOME%\bin
- cmd 창에서 echo %CATALINA_HOME% 로 등록되었는지 확인

### 2-1-1. Tomcat Install
``` bash 
C:\home\ezmig\tomcat\apache-tomcat-8.5.98\bin>service.bat install
Installing the service 'Tomcat8' ...
Using CATALINA_HOME:    "C:\home\ezmig\tomcat\apache-tomcat-8.5.98"
Using CATALINA_BASE:    "C:\home\ezmig\tomcat\apache-tomcat-8.5.98"
Using JAVA_HOME:        "C:\Program Files\Java\jdk-17.0.4.1"
Using JRE_HOME:         "C:\Program Files\Java\jdk-17.0.4.1"
Using JVM:              "C:\Program Files\Java\jdk-17.0.4.1\bin\server\jvm.dll"
The service 'Tomcat8' has been installed.
```
- 설치되어 올라간 서비스 삭제 방법 : cmd 창에서 sc delete [서비스명]
  - `sc delete Tomcat8`

## 2-2. Tomcat Kill
- 현재 실행되고 있는 포트의 PID 확인 후 taskkill 명령어로 종료시킴
``` bash
netstat -a -o
taskkill /f /pid [PID번호]

# 특정 포트만 확인
netstat -ano | findstr :8080
# 해당 PID의 프로그램을 확인
tasklist | findstr PID번호
```

#### ping 명령어
``` bash
C:\Users\YNJCH>ping 192.168.1.111

Ping 192.168.1.111 32바이트 데이터 사용:
192.168.1.111의 응답: 바이트=32 시간<1ms TTL=128
192.168.1.111의 응답: 바이트=32 시간<1ms TTL=128
192.168.1.111의 응답: 바이트=32 시간<1ms TTL=128
192.168.1.111의 응답: 바이트=32 시간<1ms TTL=128

192.168.1.111에 대한 Ping 통계:
    패킷: 보냄 = 4, 받음 = 4, 손실 = 0 (0% 손실),
왕복 시간(밀리초):
    최소 = 0ms, 최대 = 0ms, 평균 = 0ms
```

#### telnet 명령어
- Windows > Windows 기능 켜기/끄기 > 텔넷 클라이언트 체크
``` bash
C:\Users\YNJCH>telnet 192.168.1.111 8080
```

# 3. eclipse remote tracking 추가
- 프로젝트 우클릭 후 Team -> remote -> Configure Fetch from Upstream 
- Advanced ... 클릭
- Add create/update specification 탭 > Source ref 에서 remote 브랜치 선택, 우측에 경로 나오는 것 확인 
- Add Spec 클릭
- 하단 목록에 나오는 것 확인, Force Update 선택
- Finish 선택
- Save and Fetch 선택