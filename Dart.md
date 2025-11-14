# 💙 Dart
- User Interface 생성의 필요에 맞게 특별히 설계되고 최적화된 익숙한 구문
- 객체 지향 언어
![1](https://github.com/ynjch97/YNJCH_WIKI/assets/69029517/6a65518a-4dec-4671-a21c-aad7a3f6eec0)
- Dart : https://dart.dev/
- Dart 강의 (Nomad Coder) : https://nomadcoders.co/dart-for-beginners

## Dart Compiler
- Dart 는 두 개의 컴파일러를 가짐
- Dart Web (JavaScript dev & prod)
  - Dart to JavaScript Translator
- Dart Native (machine code JIT and AOT)
  - Dart 코드를 여러 CPU 아키텍처에 맞게 변환
  - iOS, Android, Windows, Mac OS, Linux
- just-in-time (JIT) compiler 
  - dart VM 사용, 코드의 결과를 바로 화면에 보여줌 (+ 디버깅 지원)
  - 가상 머신에서 돌아가므로 조금 느림 > 개발 중에만 사용 > '빠른 피드백'
- ahead-of-time (AOT) compiler
  - 컴파일 먼저 하고 바이너리를 배포
  - 여러 CPU 아키텍처를 위한 프로젝트 컴파일
  - 배포 시에 사용 > '최종 앱이 빠름'

## Null Safety
- 프로그램이 더 안전함 (Null 값 참조 시)

## Flutter 와 관계
- Flutter 최적화를 위해 Dart 언어를 수정할 수 있음

# 💙 Dart Editor
- DartPad : https://dartpad.dev/
  - 소스 상 오류가 있으면 실시간으로 에러 메시지 출력
  - 키워드 클릭 시 관련 정보 제공

## VSCode
- `Flutter` 확장 프로그램 사용
  - `Flutter` 확장 프로그램은 `Dart` 확장 프로그램을 포함
  - Ctrl + Shift + P (-> Show all commands) > Dart: New Project
- SDK 세팅
  - `Could not find a Dart SDK. Please download, or, if already downloaded, click 'Locate SDK'.`
  - Download SDK > `Do you want Code to open the external website?` > Open 클릭
  - Choose an installation option > [Download from the SDK Archive](https://dart.dev/get-dart/archive)
  - Stable channel, Beta channel, Dev channel, Main channel 등 존재
  - Stable channel > Dart SDK (SHA-256) 다운로드 (`dartsdk-windows-x64-release.zip`)
  - Locate SDK > `~\dartsdk-windows-x64-release\dart-sdk\bin` 경로 선택
- `0429_1.dart` 파일 생성 및 열기 > run 으로 바로 실행 가능
``` dart
void main() {
  print('hello world!');
}
```

# 💙 VSCode
- `main()` 함수에서 코드가 호출되며, `run | debug` 버튼이 활성화됨
- VSCode > Terminal 에서 테스트
``` bash
PS C:\Users\YNJCH\Flutter\Dart> pwd
C:\Users\YNJCH\Flutter\Dart
PS C:\Users\YNJCH\Flutter\Dart> dart run 0429_1.dart
hello world!
PS C:\Users\YNJCH\Flutter\Dart> dart run 0429_2.dart
Invoked Dart programs must have a 'main' function defined:
https://dart.dev/guides/language/language-tour#a-basic-dart-program
```

## vscode 디버그 관련 단축키
- `F5` : 디버그 시작/정지
- `Shift` + `F5` : 디버그 종료
- `Ctrl` + `F5` : 시작(디버그 실행 x)
- `F9` : breakpoint on/off
- `F10` : 디버그 현재 라인 실행(한줄씩 실행), 함수를 만나면 함수 안으로 들어가지 않음
- `F11` : 디버그 함수의 경우 함수 내부로 들어가서 실행
- `Shift` + `F11` : 디버그 하고 있는 현재 함수 빠져나오기