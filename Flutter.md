# 1. Flutter
- 참고 : https://nomadcoders.co/flutter-for-beginners
- Dart 언어와 Flutter 프레임워크 사용
- 멀티 플랫폼 지원
  - 웹 사이트 어플리케이션
  - iOS, Android 어플리케이션
  - Mac OS, Windows, Linux
  - IoT 와 같은 임베디드 어플리케이션

## 1-1. Flutter 사용 예시
- https://flutter.dev/showcase
- 앱 : Tiktok, Tencent, Toyota, Wonderous 등
- 웹 : [I∕O Photo Booth](https://photobooth.flutter.dev/#/), [flokk](https://flokk.app/#/), [pinball](https://pinball.flutter.dev/#/) 등

## 1-2. Flutter 동작 방식
- Swift(iOS), Java(Android) 로 네이티브 앱 개발 시, OS 와 직접적으로 대화하게 됨 (네이티브 프레임워크 동작 방식)
- Flutter/Dart 코드는 운영체제와 직접 소통하지 않음
  - https://docs.flutter.dev/resources/architectural-overview
  - Engine 을 어플리케이션 내부에 넣고, Dart 코드를 컴파일함
  - C or C++ 로 만들어진 Engine 이 화면 상에 요소들을 그려줌 (ex. Unity 엔진)
  - 앱 실행 시, Flutter 라이브러리를 불러오고 코드를 동작시켜 모든 UI 를 렌더링 해줌
  - Flutter 로 통제할 수 있는 것들이 많아짐 (화면 상 모든 픽셀을 조절 > 애니메이션/내비게이션 등을 통제)
  - 게임 엔진이 화면의 모든 픽셀을 다루는 것처럼 모든 것을 그려줌 (∴ 렌더링 시 호스트 플랫폼 사용 X)
  - 독자적 엔진을 가지며, 이것으로 렌더링함 > 네이티브 앱들의 컴포넌트, 위젯들을 가질 수 없음
- 유저가 Mac OS, Windows, iOS, Android 어플리케이션 실행 시, 엔진을 가동시키는 'runner' 프로젝트 실행
- Embedder : 호스트 플랫폼 상에서 엔진을 가동시키는 역할 (특정 플랫폼에 특화)
![2](https://github.com/ynjch97/YNJCH_WIKI/blob/master/photos/2.png?raw=true)

## 1-3. Flutter VS React Native
- Flutter
  - 세밀한 디자인 요구사항이 있거나 100% 커스터마이징하고 싶은 경우
  - 외부 패키지에 의존하지 않고 고수준의 애니메이션을 구현하고 싶은 경우
- React Native
  - 네이티브 앱 운영체제 상에서 가능한 위젯을 사용해야 하는 경우
  - 디자인이 iOS 혹은 Android 앱처럼 보이게끔 만들고 싶은 경우

# 2. Flutter 설치
- 참고 : [Flutter SDK 설치](https://codingapple.com/unit/flutter-install-on-windows-and-mac/)
- 설치 단계 1. SDK 설치 (Flutter, Dart) > 2. 시뮬레이터 설치
- https://docs.flutter.dev/get-started/install > Windows

## 2-1. SDK 설치
- SDK 설치가 선행되어야 함
- Windows Flutter SDK 설치
  - https://docs.flutter.dev/release/archive?tab=windows
  - `flutter_windows_3.3.8-stable.zip` 파일로 설치, path 설정
- Mac OS Flutter SDK 설치
  - https://docs.flutter.dev/release/archive?tab=macos
  - `flutter_macos_3.19.6-stable.zip` 파일로 설치, path 설정
  - M1 Mac 인지 확인하여 맞는 .zip 파일 다운로드
- 둘 다 설치하는 것이 번거롭다면 아래와 같이 진행

### 2-1-1. Windows SDK 간편 설치
- **Chocolatey** : 콘솔을 이용한 Windows 패키지 설치 매니저 (.zip 다운로드 및 path 설정 필요 X)
- https://chocolatey.org/install#individual
- PowerShell 설치 및 관리자 권한 실행 (administrative shell)
![3](https://github.com/ynjch97/YNJCH_WIKI/blob/master/photos/3.png?raw=true)
``` bash
# Get-ExecutionPolicy -> Restricted 반환 시 그 아래 명령어들 입력
PS C:\Users\YNJCH> Get-ExecutionPolicy
Unrestricted
PS C:\Users\YNJCH> Set-ExecutionPolicy AllSigned
PS C:\Users\YNJCH> Set-ExecutionPolicy Bypass -Scope Process
PS C:\Users\YNJCH> Get-ExecutionPolicy
Bypass

# 위 명령어 이후 실행
PS C:\Users\YNJCH> Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

경고: 'choco' was found at 'C:\ProgramData\chocolatey\bin\choco.exe'.
경고: An existing Chocolatey installation was detected. Installation will not continue. This script will not overwrite
existing installations.
If there is no Chocolatey installation at 'C:\ProgramData\chocolatey', delete the folder and attempt the installation
again.

Please use choco upgrade chocolatey to handle upgrades of Chocolatey itself.
If the existing installation is not functional or a prior installation did not complete, follow these steps:
 - Backup the files at the path listed above so you can restore your previous installation if needed.
 - Remove the existing installation manually.
 - Rerun this installation script.
 - Reinstall any packages previously installed, if needed (refer to the lib folder in the backup).

Once installation is completed, the backup folder is no longer needed and can be deleted.
```
- Chocolatey 설치 후, choco- 명령어 사용 가능
``` bash
PS C:\Users\YNJCH> choco install flutter

Chocolatey v1.1.0
Installing the following packages:
flutter
By installing, you accept licenses for the packages.
Progress: Downloading flutter 3.19.6... 100%

flutter v3.19.6 [Approved]
flutter package files install completed. Performing other installation steps.
The package flutter wants to run 'chocolateyinstall.ps1'.
Note: If you don't run this script, the installation will fail.
Note: To confirm automatically next time, use '-y' or consider:
choco feature enable -n allowGlobalConfirmation
Do you want to run the script?([Y]es/[A]ll - yes to all/[N]o/[P]rint): y

Downloading flutter
  from 'https://storage.googleapis.com/flutter_infra_release/releases/stable/windows/flutter_windows_3.19.6-stable.zip'
Progress: 100% - Completed download of C:\Users\YNJCH\AppData\Local\Temp\flutter\3.19.6\flutter_windows_3.19.6-stable.zip (955.15 MB).
Download of flutter_windows_3.19.6-stable.zip (955.15 MB) completed.
Hashes match.
Extracting C:\Users\YNJCH\AppData\Local\Temp\flutter\3.19.6\flutter_windows_3.19.6-stable.zip to C:\tools...
C:\tools
PATH environment variable does not have C:\tools\flutter\bin in it. Adding...
Environment Vars (like PATH) have changed. Close/reopen your shell to
 see the changes (or in powershell/cmd.exe just type `refreshenv`).
 The install of flutter was successful.
  Software installed to 'C:\tools'

Chocolatey installed 1/1 packages.
 See the log for details (C:\ProgramData\chocolatey\logs\chocolatey.log).
```

### 2-1-2. Mac OS SDK 간편 설치
- **Homebrew** : Mac OS 용 패키지 관리자 (Node, Python 등 설치도 가능)
- https://brew.sh/
``` bash
brew install --cask flutter
```

### 2-1-3. Flutter 설치 확인
- Chocolatey, Homebrew 관계 없이 콘솔에 아래 명령어 입력하여 확인
``` bash
PS C:\Users\YNJCH> flutter
Manage your Flutter app development.

Common commands:
(생략)

PS C:\Users\YNJCH> flutter --version
Flutter 3.19.6 • channel stable • https://github.com/flutter/flutter.git
Framework • revision 54e66469a9 (5 weeks ago) • 2024-04-17 13:08:03 -0700
Engine • revision c4cd48e186
Tools • Dart 3.3.4 • DevTools 2.31.1
```

## 2-2. 시뮬레이터 설치
- Windows 사용자 기준으로 `Windows`, `Web`, `Android` 세 가지 중 선택
- Web 개발 > 이미 웹 브라우저가 있기 때문에 별도로 할 일 X
- Android 개발 > [https://docs.flutter.dev/get-started/install/windows/mobile](https://docs.flutter.dev/get-started/install/windows/mobile#configure-android-development) 확인
  - Android Studio 설치해야 함
  - 휴대폰 연결하여 실행 or 애뮬레이터 실행

### 2-2-1. Android Studio 설치
- [https://developer.android.com/](https://developer.android.com/studio?gad_source=1&gclid=CjwKCAjw88yxBhBWEiwA7cm6pVG0pICw6n2-yzvkSzAoXCzcHY_lXG94nYcKBRbf_xlUCzFn2sFK6RoCXJ4QAvD_BwE&gclsrc=aw.ds&hl=ko)
- Setup Wizard 
  - Install Type `Standard` 
  - Install the following components 확인
```
Android SDK Platform, API 34.0.0
Android SDK Command-line Tools
Android SDK Build-Tools
Android SDK Platform-Tools
Android Emulator
```
- Android Studio 실행 > `Plugins` > `SDK Manager` 확인 가능 (프로젝트 열기 > `Tools` 에서도 확인 가능)
- Android Studio > 프로젝트 열기 > `Tools` > `Device Manager`
  - `Create Virtual Device` 클릭 > 기종 선택
  - Next > `x86 Images` > 원하는 이미지의 오른쪽 다운로드 아이콘 클릭 > SDK Quickfix 설치 대화상자 확인
  - AVD(Android Virtual Device) 이름 변경
  - `Show Advanced Settings` > `Emulated Performance` > `Graphics` > `Hardware - GLES 2.0.`<br/>(하드웨어 가속이 가능해지고 렌더링 성능이 향상됨)
- PowerShell > `Run Flutter doctor`
  - `Android용으로 개발하기로 선택했으므로 모든 구성 요소가 필요하지는 않습니다. 이 가이드를 따른 경우 명령 결과는 다음과 유사합니다.` 와 같은 결과이므로 패스
``` bash
PS C:\Users\YNJCH> flutter doctor
Found an existing Pub cache at C:\Users\YNJCH\AppData\Local\Pub\Cache.
It can be repaired by running `dart pub cache repair`.
It can be reset by running `dart pub cache clean`.
Doctor summary (to see all details, run flutter doctor -v):
[√] Flutter (Channel stable, 3.19.6, on Microsoft Windows [Version 10.0.22631.3447], locale ko-KR)
[√] Windows Version (Installed version of Windows is version 10 or higher)
[!] Android toolchain - develop for Android devices (Android SDK version 34.0.0)
    X cmdline-tools component is missing
      Run `path/to/sdkmanager --install "cmdline-tools;latest"`
      See https://developer.android.com/studio/command-line for more details.
    X Android license status unknown.
      Run `flutter doctor --android-licenses` to accept the SDK licenses.
      See https://flutter.dev/docs/get-started/install/windows#android-setup for more details.
[√] Chrome - develop for the web
[X] Visual Studio - develop Windows apps
    X Visual Studio not installed; this is necessary to develop Windows apps.
      Download at https://visualstudio.microsoft.com/downloads/.
      Please install the "Desktop development with C++" workload, including all of its default components
[√] Android Studio (version 2023.2)
[√] VS Code (version 1.76.0)
[√] Connected device (4 available)
[√] Network resources

! Doctor found issues in 2 categories.
```
- Wi-Fi 로 로컬 디바이스에서 실행하기
  - 상단 프로젝트명 드롭다운 > `Pair Devices Using Wi-Fi`
  - https://developer.android.com/studio/run/device?hl=ko#wireless

# 3. Flutter 온라인 에디터
- 별도 프로그램 없이 실행 가능
- DartPad 에서 `counter` 샘플 확인 (https://dartpad.dev/?sample=counter)

# 4. Flutter Project
- PowerShell > Flutter Project 생성
``` bash
PS C:\Users\YNJCH> cd C:\Users\YNJCH\Flutter
PS C:\Users\YNJCH\Flutter> flutter create toonflix
Creating project toonflix...
Resolving dependencies in toonflix...
Got dependencies in toonflix.
Wrote 129 files.

All done!
You can find general documentation for Flutter at: https://docs.flutter.dev/
Detailed API documentation is available at: https://api.flutter.dev/
If you prefer video documentation, consider: https://www.youtube.com/c/flutterdev

In order to run your application, type:

  $ cd toonflix
  $ flutter run

Your application code is in toonflix\lib\main.dart.
```
- 실행하기 (브라우저 선택 > http://localhost:11542/)
  - Flutter 를 console 에서 실행시킨 것이므로 정상 실행된 것 확인 후 중지
``` bash
PS C:\Users\YNJCH\Flutter> cd toonflix
PS C:\Users\YNJCH\Flutter\toonflix> flutter run
# 위와 같이 실행할 수 있음
```

## 4-1. Project 구조
- Flutter 파일 > `C:\Users\YNJCH\Flutter\toonflix\lib\main.dart`
- `linux`, `windows`, `macos`, `web`, `android`, `ios` 폴더 : 각각 개발을 위한 설정 파일 有

## 4-2. VSCode 에서 실행하기
- PowerShell 로 VSCode 열기 : `PS C:\Users\YNJCH\Flutter\toonflix> code .`
  - `Extension` > `Dart`, `Flutter` 설치
- 하단에 `Dart DevTools` 존재 확인, `Windows(windows-64)` 확인
  - 클릭하여 실행할 수 있는 시뮬레이터 확인
  - `Chrome(web-javascript)` 선택 or `Android Emulator` 선택
  - [새로운 시뮬레이터 추가 시 `avdmanager is missing from the Android SDK` 오류 발생 해결](https://huiyu.tistory.com/entry/Flutter-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95-%EC%B2%AB-Flutter-%EC%95%B1-%ED%8A%9C%ED%86%A0%EB%A6%AC%EC%96%BC-%EB%94%B0%EB%9D%BC%ED%95%98%EA%B8%B0)
- `Start Debbugging` > 시뮬레이터에서 실행되는 것 확인

### 4-2-1. 정상 작동 확인
- `Widget Inspector` 확인 가능
![4](https://github.com/ynjch97/YNJCH_WIKI/blob/master/photos/4.png?raw=true)
- `main.dart` > 색상 변경하여 반영되는 것 확인
``` dart
    backgroundColor: Theme.of(context).colorScheme.inversePrimary,
    backgroundColor: Theme.of(context).colorScheme.inverseSurface,
```

# 5. 참고 링크
- Flutter Docs Widget : https://docs.flutter.dev/ui/widgets
  - Animation and Motion, Input, Layout 등
- pub.dev : https://pub.dev/
- Samsung Android USB Driver : https://developer.samsung.com/android-usb-driver
- UI CHALLENGE 참고 사이트 : https://dribbble.com/shots/19858341-Financial-Mobile-IOS-App
- POMODORO APP 참고 사이트 : [https://www.behance.net/gallery/98918603/POMO-UIKIT](https://www.behance.net/gallery/98918603/POMO-UIKIT?tracking_source=search_projects%7Cpomo+uikit)
- WEBTOON APP 참고 사이트
  - 웹툰 정보 조회 API : https://webtoon-crawler.nomadcoders.workers.dev/
  - API 개발 방법 : https://developers.cloudflare.com/workers/runtime-apis/html-rewriter/ (Cloudflare Workers application)
    <div style="width=100%; display: flex; justify-content: center;">
        <img src="https://github.com/ynjch97/YNJCH_WIKI/blob/master/photos/웹툰앱결과1.gif?raw=true" style="width: 30%; height: auto; margin-right: 35px;" />
        <img src="https://github.com/ynjch97/YNJCH_WIKI/blob/master/photos/웹툰앱결과2.gif?raw=true" style="width: 30%; height: auto;" />
    </div>

- Tiktok 클론 코딩 : https://nomadcoders.co/tiktok-clone/lobby
  - 강의 기준 스크린샷 : https://nomadcoders.co/downloads/tiktok.zip
- Google Fonts : https://fonts.google.com/
- Font Awesome : https://fontawesome.com/icons
- CSS Framework (Size 기준표) : https://tailwindcss.com/

## 5-1. pub.dev
- [pub.dev](https://pub.dev/) : Dart, Flutter 공식 패키지 보관소
  - Node.js 의 npm, Python 의 PyPI 와 비슷한 개념
- HTTP 관련 패키지 : https://pub.dev/packages/http
  - `A composable, Future-based library for making HTTP requests.`
  - PLATFORM > ANDROID, IOS, LINUX, MACOS, WEB, WINDOWS
  - 설치 방법 : command line 입력, `pubspec.yaml`
``` bash
$ dart pub add http     # Dart 설치
$ flutter pub add http  # Flutter 설치
```
``` yaml
dependencies:
  flutter:
    sdk: flutter

  http: ^1.2.1 # 버전 정보 기재
```
- `pubspec.yaml` : VSCode 에서 저장 즉시 바로 패키지 설치 (아래와 같이 버튼을 눌러 설치할 수도 있음)
![10](https://github.com/ynjch97/YNJCH_WIKI/blob/master/photos/10.png?raw=true)

### 5-1-1. Font Awesome
- [Font Awesome](https://fontawesome.com/icons) :무료 아이콘 (브랜드 로고 有)
- https://pub.dev/packages/font_awesome_flutter 패키지 설치
  - nomadcoders 강의 기준 설치 시, `pubspec.yaml` > `font_awesome_flutter: 10.3.0` 작성
- `FaIcon(FontAwesomeIcons.amazon)`
  - 아이콘 이름은 FontAwesome 사이트에서 검색하여 사용

## 5-2. UI/UX
- Mobbin : https://mobbin.com/
- UXArchive : https://uxarchive.com/
- WWIT : https://wwit.design/
- 유아이볼 : https://uibowl.io/
- Refero : https://refero.design/
- Land-book : https://land-book.com/

## 5-3. material design
- https://m3.material.io/
- Flutter Framework 는 material design 사양을 따름
  - ex. 내비게이션 바 ([버전 2](https://m2.material.io/components/bottom-navigation), [버전 3](https://m3.material.io/components/navigation-bar/overview))
- material design 3 사용 시, `useMaterial3` 사용
``` dart
    return MaterialApp(
      theme: ThemeData(
        useMaterial3: true,
```

# 6. 개발 시 참고
- `Error Lens` Extension 설치 > 에러 내용을 바로 볼 수 있게 해줌
![8](https://github.com/ynjch97/YNJCH_WIKI/blob/master/photos/8.png?raw=true)

## 6-1. Widget Inspector Page
- Widget 구조 파악
- `Toggle select widget mode` : 시뮬레이터에서 Widget 선택 가능
- `Overlay guidelines to assist with fixing layout issues` : 가이드라인 확인 가능
- Widget Tree : tree 구조로 파악 가능
- Layout Explorer : 옵션 값을 변경하여 미리보기 가능 (소스 변경 X)
- Widget Details Tree : 모든 속성값 확인 가능
![5](https://github.com/ynjch97/YNJCH_WIKI/blob/master/photos/5.png?raw=true)

## 6-2. 코드 블록 단위 이동
- 선택한 라인 좌측의 노란 전구 클릭 (or `Ctrl` + `.`)
- 특정 Widget 코드 블록을 다른 Widget 하위로 이동 시 > `Wrap with ~` 클릭
![7](https://github.com/ynjch97/YNJCH_WIKI/blob/master/photos/7.png?raw=true)
  - `Wrap with widget...` : 직접 입력하여 사용할 수 있도록 틀만 제공
  - `Remove this widget` : 감싸고 있던 Widget 제거 가능
- 재사용 가능한 Widget 생성 시 > `Extract Widget` 클릭

# 7. 시뮬레이터

## 7-1. Android Studio 에서 핸드폰 연결
- 스마트폰을 연결하려면, PC에 `Samsung Android USB Driver` 설치
- 스마트폰 설정 > 휴대전화 정보 > 소프트웨어 정보 > 빌드번호 5-6회 클릭 > 개발자 모드 활성화
- 설정 > 개발자 옵션 > USB 디버깅 `ON`
- 스마트폰이 기기 목록에 뜨면 성공 > Run

## 7-2. VSCode 에서 시뮬레이터 활용
- UI 에서 overflow 발생 시 아래와 같이 안내됨
![9](https://github.com/ynjch97/YNJCH_WIKI/blob/master/photos/9.png?raw=true)

# 8. main.dart 개발

## 8-1. 화면 스크롤
- 화면이 overflow 되는 이유는 스크롤이 불가하기 때문
  - `SingleChildScrollView` Widget 사용

## 8-2. BuildContext
- `Widget build(BuildContext context) { ...`
- **theme** : 앱의 모든 스타일을 한 곳에서 지정할 수 있는 기능 제공
  - 색상, 크기, 글자 굵기 등일 변수로 사용
  - 애플리케이션을 위한 스타일 시트 지정
  - `MaterialApp` > `theme: ThemeData.dark()` 와 같이 사용
- Flutter 렌더링 순서 예시) Container > Row > Column > Container > Text
  - `Text` 가 부모 요소 정보 `MaterialApp` 에 접근하려면 => `context` 사용
- **context** : `Text` 이전의 모든 상위 요소들에 대한 정보를 가지고 있음 (= 위젯 트리에 대한 정보)

## 8-3. OrientationBuilder
- 핸드폰 방향 전환을 위한 Widget
- `builder: (context, orientation) {}`
  - `orientation` : Orientation.portrait or Orientation.landscape 를 리턴
- 안에 if 문을 이용하여 Widget list 또는 Widget 을 배치하도록 함
```dart
if (orientation == Orientation.portrait) ...[
    AuthButton(
        text: 'Use email & password',
    ),
    Gaps.v16,
    AuthButton(
        text: 'Continue with Google',
    ),
],
```

### 8-3-1. 세로 모드로 고정
- 앱 시작 전에 바꾸고 싶은 state 가 있다면 engine 자체와 engine-widget 연결을 확실히 초기화해야 함
- `WidgetsFlutterBinding : This is the glue that binds the framework to the Flutter engine.`
  - `WidgetsFlutterBinding.ensureInitialized();` : GestureBinding, SchedulerBinding, ServicesBinding, PaintingBinding, SemanticsBinding, RendererBinding, WidgetsBinding 를 모두 초기화
```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  await SystemChrome.setPreferredOrientations(
    [DeviceOrientation.portraitUp], // 세로 모드로 고정
  );

  SystemChrome.setSystemUIOverlayStyle(SystemUiOverlayStyle.light); // 다크 모드

  runApp(const TikTokApp());
}
```

# 9. Stateless Widget 개발
- Stateless Widget : `build()` 메소드를 통해 UI 를 출력하는 역할만 함
``` dart
class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
        home: Scaffold(
      backgroundColor: Color(0xFFF4EDDB),
      body: Container(),
    ));
  }
}
```
- `Scaffold`
  - navigation bar, body, navbar 사용
  - Text 방향, 사이즈 등을 설정

## 9-1. Widget 파일 생성
- `st` 자동완성 `Flutter Stateless Widget` 로 Widget 파일 구조 생성 가능
- 모든 Widget 은 각자의 build 메소드가 실행되어야 함 -> `@override ~ build()`
- 노란 전구 Code Action > `Create constructor for final fields` 로 생성자 함수 자동 완성
``` dart
class Button extends StatelessWidget {
  final String text;
  final Color bgColor;
  final Color textColor;

  const Button({super.key, required this.text, required this.bgColor, required this.textColor,});
```

### 9-1-1. const variables
- `_blackColor` : 자주 사용하는 값을 상수형 변수로 등록 (`_` 를 붙여 **private** 타입으로 사용)
- `isInverted` : bool 값으로 받아서 분기 처리에 활용
``` dart
  final String name, code, amount;
  final bool isInverted; // 색상 반전 여부

  final _blackColor = const Color(0xFF1F2123);

  (중략)
  color: isInverted ? _blackColor : Colors.white,
```

## 9-2. Container
- `<div>` 와 같은 역할을 하는 Widget
- child 를 가지는 단순한 box 로,버튼 디자인 시 사용하게 됨
- 의미 없이 사용 시 `Unnecessary instance of 'Container'` 문구 뜸 > 스타일 지정 필요

## 9-3. Transform
- `Transform.scale` : 아이콘이 overflow 되도록 scale 설정 필수
- `Transform.translate` : 아이콘이 이동되도록 offset 설정 필수
  - _통화 아이콘 위치 조정, 카드 겹쳐 보이도록 위치 조정 등_
``` dart
  Transform.scale(
    scale: 2.2,
    child: Transform.translate(
      offset: const Offset(-5, 12),
```

## 9-4. Row, Column, Stack
- `Row`, `Column` : 가로, 세로로 차례대로 배치
- `Stack` : 위젯을 위에 쌓을 수 있게 함 (겹쳐지도록)
  - `alignment` 속성으로 배치할 수 있음
``` dart
child: Stack(
  alignment: Alignment.center,
  children: [
    Align(
      alignment: Alignment.centerLeft,
      child: icon,
    ),
    Expanded(
      child: Text(
        text,
      ),
    ),
  ],
```

# 10. Stateful Widget 개발
- Stateful Widget : 데이터가 변경됨에 따라 실시간으로 UI 에 반영됨
- 아래 두 개의 부분으로 나뉘어짐 (하단 소스 확인)
  - Stateless Widget 그 자체
  - State : Widget 에 들어갈 데이터와 UI 를 저장
- `StatelessWidget` > Code Action > `Convert to StatefulWidget` 으로 수정 가능
``` dart
class App extends StatefulWidget {
  const App({super.key});

  @override
  State<App> createState() => _AppState();
}

class _AppState extends State<App> {
  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
        home: Scaffold(
      backgroundColor: Color(0xFFF4EDDB),
      body: Container(),
    ));
  }
}
```
- State 의 데이터를 바꿀 때, UI 가 새로고침 되면서 최신 데이터를 보여줌
  - 데이터 = class property
- State 는 `build()` 함수가 필요
  - `initState()`, `dispose()` 등의 함수도 존재 (필수 X)

## 10-1. setState
- State 클래스에게 데이터가 변경되었다고 알리는 함수
- State 에게 새로운 데이터가 있음을 알리고 스스로 새로고침하게 함
- 함수 내부에 작성하게 됨

## 10-2. initState
- 상태를 초기화 하기 위한 메소드 (Initialize)
  - 대부분 변수(Variable) 선언으로 초기화 하기 때문에 잘 쓰지 않음
  - 부모 요소에 의존하는 데이터 초기화 시 사용
  - 데이터 초기화, API 에서 업데이트 시 사용
- `initState()` 는 `build()` 보다 먼저 호출되어야 함

## 10-3. dispose
- 위젯이 스크린에서 제거될 때 호출되는 메소드
  - API 업데이트, 이벤트 리스너로부터 구독 취소 시 사용
  - 위젯이 위젯 트리에서 제거되기 전에 무언가 취소할 때

## 10-4. IconButton
- `IconButton(onPressed: onClicked, icon: icon)`
  - `onPressed` : 클릭할 때마다 실행될 함수를 할당
  - 아무것도 할당하지 않을 때는 `onPressed: () {},` 로 작성
- 실행될 함수는 `_AppState` 내부에 작성
``` dart
class _AppState extends State<App> {
  int counter = 0;

  void onClicked() {
    setState(() {
      counter += 1;
    });
  }

  (중략)
        child: IconButton(
          onPressed: onClicked,

  (중략)

          Text(
            '$counter',
          ),
```

# 11. API 개발
- `import 'package:http/http.dart' as http;`
- HTTP 관련 패키지 설치 후 import -> `as ALIAS` 로 이름 지정하여 사용 가능

## 11-1. http.get()
- return 값 : `Future<Response>`
  - `Future` : 미래에 받을 값의 타입
  - 나중에 완료될 값이지만, 완료되면 `Response` 를 반환한다는 뜻

### 11-1-1. await http.get()
- async(비동기) programming 처리
- `http.get()` 함수의 API 요청이 처리되고 응답이 반환될 때까지 기다림
  - 서버가 응답할 때까지 프로그램이 기다리게 됨
- 비동기 함수(asynchronous function) 내에서만 사용 가능
  - 보통 `Future` 타입에 사용됨
``` dart
  void getTodaysToons() async {
    final url = Uri.parse('$baseUrl/$today');
    final response = await http.get(url);
  }
```
- 함수 실행 완료될 때까지 기다리기 때문에 `Future` 가 아닌 `Response` 타입으로 바로 반환

## 11-2. JSON 데이터
- API 통신으로 받은 데이터 `response.body` 는 String 형식
``` json
[
  {
    "id": "208",
    "rating": "9.91",
    "date": "24.05.12"
  },
  {
    "id": "207",
    "rating": "9.96",
    "date": "24.05.05"
  },
]
```
- 이 텍스트를 클래스들의 List 형태로 변환하는 작업 필요 : `List<dynamic>`
  - String to JSON : `jsonDecode(response.body)`
  - return 값이 `dynamic` 타입이므로 어떤 타입이든 수용할 수 있게 됨
``` dart
  final List<dynamic> webtoons = jsonDecode(response.body);
  for (var webtoon in webtoons) {
    print(webtoon); // webtoon.runtimeType = _JsonMap
  }
```
- named constructor(이름이 있는 클래스 생성자) 로 초기화하기
  - Java 의 VO 객체 생성 과정과 동일 (`WebtoonModel` 생성)
``` dart
  WebtoonModel.fromJson(Map<String, dynamic> json)
      : id = json['id'],
        title = json['title'],
        thumb = json['thumb'];
```
- `WebtoonModel` 클래스로 매핑하기
``` dart
  List<WebtoonModel> webtoonInstances = [];
  final List<dynamic> webtoons = jsonDecode(response.body);
  for (var webtoon in webtoons) {
    webtoonInstances.add(WebtoonModel.fromJson(webtoon));
  }
```

## 11-3. 데이터 출력
- API 통신을 통해 불러온 데이터를 보여주는 방법은 두 가지

### 11-3-1. async & await
- `StatefulWidget` 에서 `async`, `await` 사용 **~~(잘 사용하지 않음)~~**
- `webtoons`, `isLoading` 변수 생성
- `isLoading` 상태 변화 및 `initState`, `setState` 사용
``` dart
class _HomeScreenState extends State<HomeScreen> {
  List<WebtoonModel> webtoons = [];
  bool isLoading = true;

  void waitForWebtoons() async {
    webtoons = await ApiService.getTodaysToons();
    isLoading = false;
    setState(() {});
  }

  @override
  void initState() {
    super.initState();
    waitForWebtoons();
  }
```

### 11-3-2. FutureBuilder
- `await` 를 사용할 필요가 없음
- StatelessWidget 에서 `FutureBuilder` 사용
  - `future` : Future 값을 전달
  - `builder` : UI 를 그려주는 함수 (`BuildContext`, `Snapshot` 을 전달)
- `Snapshot` : Future 의 상태를 알 수 있음 (데이터를 받았는지, 오류 발생했는지)
``` dart
  final Future<List<WebtoonModel>> webtoons = ApiService.getTodaysToons();
  (중략)
  body: FutureBuilder(
    future: webtoons,
    builder: (context, snapshot) {
      if (snapshot.hasData) {
        return const Text('there is data');
      }
      return const Text('loading...');
    },
  ),
```
- `snapshot.hasData` : false 이면 로딩 중 UI, true 이면 if 문 내 UI 로 전환됨
- `snapshot.data` : API 호출 후 받은 데이터

## 11-4. Parameter 값 전달
- `getToonById()` 는 파라미터로 `webtoon.id` 를 받음
  - StatelessWidget 에서 `webtoonDetail` 프로퍼티를 초기화 시, `webtoon` 프로퍼티에 접근 불가
``` dart
class DetailScreen extends StatefulWidget {
  final WebtoonModel webtoon;
  (중략)
}

class _DetailScreenState extends State<DetailScreen> {
  //final Future<WebtoonDetailModel> webtoonDetail = ApiService.getToonById(widget.webtoon.id);
  late Future<WebtoonDetailModel> webtoonDetail; // initState() 에서 define 예정

  @override
  void initState() {
    super.initState();
    webtoonDetail = ApiService.getToonById(widget.webtoon.id);
  }
  (중략)
```
- State 의 build method 가 StatefulWidget 의 data 를 받아오는 법
  - `DetailScreen` > `webtoon` 데이터를 `_DetailScreenState` 클래스에서 사용 -> **`widget` 을 붙임**
  - `late` 처리한 후 `initState()` 에서 `widget.webtoon.id` 로 사용
- _초기화하고 싶은 값이 있지만, constructor 에서 불가능한 경우 `late` 사용_
- _`initState()` 는 항상 `build()` 보다 먼저, 단 한 번만 실행된다는 특징_

## 11-5. ListView
- 많은 양의 데이터를 연속적으로 나열할 때 사용
- 자동으로 Scroll View 도 가짐 (Overflow X)
``` dart
return ListView(
  children: [
    for (var webtoon in snapshot.data!) Text(webtoon.title)
  ],
);
```
- 한번에 모든 아이템 로딩하는 방식
- 인스타그램
  - 타임라인의 모든 사진을 한번에 로딩하지 않음
  - 사용자가 보고있는 사진이나 섹션만 로딩해야 함

### 11-5-1. ListView.builder
- `ListView` : 메모리 문제 발생
- `ListView.builder` : 많은 아이템에 최적화 -> 사용자가 보고 있는 아이템만 build (나머지는 메모리에서 삭제)
  - `itemCount` : 몇 개의 아이템을 build 할지 설정 (전체 개수 설정 -> 화면에 보이는 것만 먼저 build 됨)
``` dart
return ListView.builder(
  scrollDirection: Axis.vertical, // 스크롤 방향
  itemCount: snapshot.data!.length,
  itemBuilder: (context, index) {
    var webtoon = snapshot.data![index];
    return Text('$index  ${webtoon.title}');
  },
);
```

### 11-5-2. ListView.separated
- `ListView.builder` + `separatorBuilder` 로 리스트 아이템 사이 렌더링 될 Widget 설정

# 12. 화면 전환
- `*.dart` 로 만든 클래스는 단순한 Widget 의 개념
- 위젯 전환 애니메이션 효과, 내비게이션 바 등이 중요

## 12-1. GestureDetector
- 이벤트 발생을 감지하기 위한 위젯
  - `onTap` : 유저가 버튼을 클릭했을 때
``` dart
return GestureDetector(
  onTap: () {
    print('objects');
  },
  child: Column(
    (생략)
```

## 12-2. Navigator
- 페이지 이동이 필요할 때 사용
- `Navigator.push(context, route)`
  - Navigator 로 새로운 route 를 push
  - `route` : StatelessWidget 을 애니메이션 효과로 감싸, 스크린처럼 보이도록 함
- `Navigator.push(context, MaterialPageRoute(builder: builder))`
  - `builder` : route 를 만드는 함수
  - StatelessWidget 위젯을 렌더링
- 기존 화면에서 이동되므로, `Scaffold` 렌더링 필요
``` dart
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) {
      DetailScreen(webtoon: webtoon);
    },
  ),
);
```

### 12-2-1. PageRouteBuilder
- `MaterialPageRoute` 대신 `PageRouteBuilder` 사용해도 됨
``` dart
Navigator.push(
  context,
  PageRouteBuilder(
    pageBuilder: (context, animation, secondaryAnimation) {
      return DetailScreen(webtoon: webtoon);
    },
    fullscreenDialog: true,
  ),
);
```

### 12-2-2. fullscreenDialog
- default : 옆으로 스와이프 되면서 새 페이지 등장
  - 좌측 상단 아이콘이 `←` 로 뜸
- `fullscreenDialog: true`
  - 좌측 상단 아이콘은 `X`, 애니메이션 효과도 변경됨

## 12-3. Hero
- 화면 전환 시 애니메이션 제공
``` dart
// webtoon_widget.dart > 목록 페이지의 이미지
Hero(
  tag: webtoon.id,
  child: Container(

// detail_screen.dart > 상세 페이지의 이미지
Hero(
  tag: webtoon.id,
  child: Container(
```
- 화면 전환 시, 새로운 이미지로 덮어버리는 게 아닌 기존 이미지를 움직이는 효과 주기
  - 두 개 화면에 각각 사용, 각각에 같은 태그를 줌

## 12-4. Url Launcher
- Flutter 에서 브라우저 열기
- 패키지 설치 : https://pub.dev/packages/url_launcher
  - `pubspec.yaml` > `url_launcher: ^6.2.6` 입력
  - Readme 탭 확인 > iOS > `Info.plist` 파일 수정
  - Readme 탭 확인 > Android > `AndroidManifest.xml` 파일 수정
  - `sms`, `tel` 은 각각 문자, 전화 관련이므로 `https` 를 추가해야 함
``` dart
onButtonTap() async {
  final url = Uri.parse("https://www.naver.com");
  await launchUrl(url);
}
```

# 13. 기기 내 데이터 저장
- 핸드폰 저장소에 데이터를 담을 수 있음
  - ex. 하트 버튼을 눌러 핸드폰 저장소에 좋아요 한 웹툰 저장
- 패키지 설치 : https://pub.dev/packages/shared_preferences
  - `pubspec.yaml` > `shared_preferences: ^2.2.3` 입력
  - Readme 탭 > 작동 방식 확인
- `SharedPreferences` 초기화 필요 > `async`, `await` 필요
``` dart
// SharedPreferences.getInstance()
final SharedPreferences prefs = await SharedPreferences.getInstance();

// initState() 활용 시 late 변수 지정
late SharedPreferences prefs;

Future initPrefs() async {
  prefs = await SharedPreferences.getInstance();
}

@override
void initState() {
  super.initState();
  initPrefs();
}
```
- 값을 읽거나 저장할 수 있음
``` dart
await prefs.setInt('counter', 10);
final String? action = prefs.getString('action');
```

# 14. Controller
- Code, Method 등으로 Textfield 와 같은 위젯을 컨트롤할 수 있게 해줌
  - `StatefulWidget` > `State` 클래스 안에 Controller 를 선언하여 사용
``` dart
class _UsernameScreenState extends State<UsernameScreen> {
  final TextEditingController _usernameController = TextEditingController();

  @override
  void initState() {
    super.initState();
    _usernameController.addListener(() {
      print(_usernameController.text); // 입력값을 보여줌
    });
  }

      (생략)
      TextField(
        controller: _usernameController,
```
- `initState()` > `addListener` : Textfield 의 텍스트 변화 등을 감지하기 위해 필요

## 14-1. Animated~ Widget
- AnimatedContainer
  - decoration 이 변경되었을 때 애니메이션 효과가 적용됨
  - AnimatedContainer 의 효과가 자식에게까지 영향을 주진 않음
  - 필수 속성값 : `duration: const Duration(milliseconds: 300),`
- AnimatedDefaultTextStyle
  - text 가 변경되었을 때 애니메이션 효과가 적용됨
  - 필수 속성값 : `duration`, `style`
``` dart
child: AnimatedDefaultTextStyle(
  // style : 애니메이션화 시키고 싶은 대상
  style: TextStyle(
      color: _username.isEmpty
          ? Colors.grey.shade400
          : Colors.white,
      fontWeight: FontWeight.w600,
    ),
  duration: const Duration(milliseconds: 300),
  child: const Text("Next"),
```

### 14-1-1. AnimationController
- Widget 이 아닌 Controller 를 사용하는 방식
``` dart
  late final AnimationController _animationController;

  @override
  void initState() {
    super.initState();

    _animationController = AnimationController(
      vsync: this,
      lowerBound: 1.0, // 크기 지정
      upperBound: 1.5, // 크기 지정
      value: 1.5, // default 크기
      duration: _animationDuration,
    );

    _animationController.addListener(() {
      setState(() {});
    });
  }
```
- `_animationController.reverse()` 수행
  - 1.5 => 1.0 으로 값이 바뀌게 되는데, build() 는 1.5, 1.0 일 때만 재수행 됨
  - build() 가 값이 바뀌는 것을 감지하게 하려면? `_animationController` 에 이벤트 리스너 추가
  - 모든 단계에서 build 메서드를 실행하기 위해 `addListener` 내부에 `setState()` 추가
``` dart
    child: Transform.scale(
      scale: _animationController.value,
```
- `scale` : 사이즈 조절을 위해 AnimationController 사용

### 14-1-2. AnimatedBuilder
- [14-1-1.]() 대신 사용 가능한 방법 (`_animationController.addListener( ~` 주석 처리)
- `AnimatedBuilder` 가 애니메이션의 변화를 감지하고, builder 가 최신 값으로 return 하도록 함
``` dart
child: AnimatedBuilder(
  animation: _animationController,
  builder: (context, child) {
    return Transform.scale(
      scale: _animationController.value,
      child: child,
    );
  },
```

## 14-2. dispose
- Widget 이 사라지면 Controller 도 메모리에서 지워야 함 (Listener 가 작동하는 상태)
``` dart
  @override
  void dispose() {
    // _usernameController 와 연관된 이벤트 리스너를 모두 지움
    _usernameController.dispose();

    super.dispose();
  }
```
- `super.dispose();` 는 모든 것의 뒤에, `super.initState();` 는 모든 것의 앞에 선언하는 것을 권장

## 14-3. TextField
- `controller: _emailController` : 위젯을 컨트롤하기 위해 Controller 추가
- `onSubmitted: (value) => _onSubmit` : 키보드의 Done 클릭 시에도 `_onSubmit` 이 작동하도록 + value 입력값을 제공
- `onEditingComplete: () => _onSubmit` : 키보드의 Done 클릭 시에도 `_onSubmit` 이 작동하도록 + 매개변수 없이 실행
- `keyboardType: TextInputType.emailAddress` : 키보드 타입 지정
- `autocorrect: false` : 자동완성 끄기
- `hintText: "Email"` : 힌트 문자열
- `errorText: _isEmailValid()` : 에러 메시지 표시 (없으면 에러 표시되지 않음)

### 14-3-1. 키보드 unfocus
- 입력 필드가 아닌 아무 공간이나 탭할 경우, 키보드가 사라지도록 해야함
  - focus 된 것을 모두 unfocus 시키기
``` dart
void _onScaffoldTap() {
  FocusScope.of(context).unfocus();
}
```

### 14-3-2. function ()
- 함수에 `()` 를 붙이면 즉시 실행됨
  - `_isEmailVaild()` : 즉시 실행됨
- 붙이지 않으면 이벤트 발생 시에만 Flutter 가 add
  - `_onNextTap` : 유저가 탭한 순간에만 `()` 를 붙이게 됨

# 15. Form
- 고유 식별자 역할을 하는 Global Key 필요
  - Form 의 State 에 접근 가능 / Method Trigger 실행 가능
  - Controller 를 이용해 추적할 필요가 없음
``` dart
class _LoginFormScreenState extends State<LoginFormScreen> {
  final GlobalKey<FormState> _formKey = GlobalKey<FormState>();

(생략)

    child: Form(
      key: _formKey,
```

## 15-1. _formKey
- `validate()` : 각 필드의 유효성 검사 수행 (return bool)
- `save()` : 모든 텍스트 입력에 onSaved 콜백 함수 실행
``` dart
  void _onSubmitTap() {
    if (_formKey.currentState != null) {
      if (_formKey.currentState!.validate()) {
        _formKey.currentState!.save();
      }
    }
  }
```

## 15-2. TextFormField
- `validator` : `String?` 의 유효성 검사 결과, 안내 메시지 `String?` 을 반환 (null 일 수도 있음)
- `onSaved` : `_formKey.currentState!.save();` 실행 시 콜백 함수
  - `newValue` : 저장된 순간의 입력값
``` dart
  TextFormField(
    decoration: const InputDecoration( ~ ),
    validator: _chkTextField,
    onSaved: (newValue) {
      if (newValue != null) formData['email'] = newValue;
    },
  ),
```
- `_chkTextField()` 실행 결과 리턴값이 null 이면, `onSaved` 에 의해 `formData` Map 에 입력값이 세팅됨

# 16. Navigation Bar
- `NavTab` : Custom Widget 임
``` dart
    return Scaffold(
      // screens[_selectedIndex] 로도 작성 가능
      body: screens.elementAt(_selectedIndex),
      bottomNavigationBar: BottomAppBar(
        child: Row(
          children: [
            NavTab(
              icon: FontAwesomeIcons.house,
              isSelected: _selectedIndex == 0,
              onTap: () => _onNavTap(0),
            ),
            (x4 반복)
          ],
        ),
      ),
    );
```
- `body` : 교체할 Widget 의 배열 index
  - `screens.elementAt(_selectedIndex)` : NavigationBar 선택된 화면만을 보여주도록 build, 선택되지 않은 이전 화면은 Flutter 가 없애게 됨
  - Tab Navigation 은 있던 자리를 기억함
- `bottomNavigationBar` > `onTap` : 현재 index `_selectedIndex` 값을 변경

## 16-1. state
- `StfScreen` Widget 을 NavigationBar 각 탭마다 사용하고 있는 경우, 각 state 를 혼동하게 됨
- `StfScreen( key: GlobalKey() )` : key 파라미터를 사용하여, 서로 다른 Widget 인 것처럼 렌더링함
  - 다시 탭을 돌아오면 새로 build 하게 됨 (화면을 새로 그림)
``` dart
final screens = [
  StfScreen(key: GlobalKey()),
  StfScreen(key: GlobalKey()),
  StfScreen(key: GlobalKey()),
  StfScreen(key: GlobalKey())
];
```

## 16-2. Offstage
- 보고 있었던 영상을 다시 fetch 하지 않고, 사용자의 스크롤 위치도 기억할 수 있어야 함
  - `screens.elementAt(0)` : `screens` 의 0번째 화면만 렌더링
- `Offstage` : Widget 이 안보이게 하면서 계속 존재하게 해줌
  - `Creates a widget that visually hides its child.` (실제로 build 되어 render 되고 있으나, child 를 보이지 않게 숨김)
  - `offstage` : bool 값으로 화면을 보여줄지 결정
``` dart
body: Stack(
  children: [
    Offstage(
      offstage: _selectedIndex != 0,
      child: StfScreen(), // GlobalKey 미사용
    ),
  ],
),
```
- 유저가 화면을 보고 있는지 확인 가능
  - 사용자가 화면을 나가면, 영상을 멈추고 모든 fetching 을 중단 -> 돌아왔을 때 재개하도록 함
- 한 화면에서 너무 많은 resource 사용 시, Widget 이 사라지지 않고 앱이 느려질 수 있음

# 17. Video Player
- https://pub.dev/packages/video_player 패키지 사용
- `pubspec.yaml`
  - `video_player: 2.4.10` 다운로드
  - 아래와 같이 assets 폴더 또한 추가할 수 있음
``` yaml
assets:
  - assets/videos/
```

## 17-1. Visibility Detector
- https://pub.dev/packages/visibility_detector 패키지 사용
- `pubspec.yaml` > `visibility_detector: 0.3.3` 다운로드
- 스크롤을 내리는 와중에 영상이 재생되는 문제 해결
  - 스크롤을 완전히 내린 다음 영상이 재생되도록 변경하기 위해 사용
  - 한 번에 하나의 비디오만 재생하기 위해
``` dart
return VisibilityDetector(
  key: Key("${widget.index}"),
  onVisibilityChanged: (info) {
    print("${widget.index} is ${info.visibleFraction * 100} Visible");
  },
  child: Stack(
```
- `Key("${widget.index}")` : 이전 화면에서 받은 index 값을 Key 로
- `onVisibilityChanged` > `info.visibleFraction` : Widget 이 얼마나 보이는지 나타내는 0 이상 1 이하 범위의 수 (%)

# 18. CustomScrollView
- `slivers` : 사용자가 스크롤할 수 있는 구역 (특정한 sliver widget 목록을 넣음)
- Sliver* 안에 또 다른 Sliver* 를 사용할 수 없음

## 18-1. slivers

### 18-1-1. SliverAppBar
- 아래로 스크롤해도 볼 수 있는 상단 제목 바
- `snap`, `floating`, `stretch`, `pinned` : SliverAppBar 가 숨겨지거나 보여지는 방식
- `collapsedHeight` : 화면을 쓸어올리면 80px까지 줄어들었다가 사라짐
``` dart
return CustomScrollView(
  slivers: [
    SliverAppBar(
      snap: true, // 살짝만 올라가도 appbar 전체가 바로 보여짐
      floating: true, // 스크롤을 내렸다가 올라가면 다시 보여짐
      stretch: true,
      pinned: true, // FlexibleSpaceBar 를 볼 수 있게 유지
      collapsedHeight : 80,
      expandedHeight: 200,
      flexibleSpace: FlexibleSpaceBar(
        stretchModes: const [
          StretchMode.blurBackground,
          StretchMode.zoomBackground,
          StretchMode.fadeTitle,
        ],
        background: Image.asset(
          "assets/images/kota.jpg",
          fit: BoxFit.cover,
        ),
        title: const Text("Hello!"),
        titlePadding:
            const EdgeInsets.symmetric(horizontal: 0, vertical: 10),
        centerTitle: true,
      ),
```

### 18-1-2. SliverFixedExtentList
- `childCount` : 목록 아이템 개수
- `itemExtent` : 아이템의 크기 (height)
``` dart
    SliverFixedExtentList(
      delegate: SliverChildBuilderDelegate(
        childCount: 20, // 20개 제한
        (context, index) => Container(
          color: Colors.amber[100 * (index % 9)],
          child: Align(
            alignment: Alignment.center,
            child: Text("Item $index"),
          ),
        ),
      ),
      itemExtent: 100, // item 의 height
    ),
```

### 18-1-3. SliverGrid
- `childCount` : 그리드 아이템 개수
``` dart
    SliverGrid(
      delegate: SliverChildBuilderDelegate(
        childCount: 50, // 50개 제한
        (context, index) => Container(
          color: Colors.blue[100 * (index % 9)],
          child: Align(
            alignment: Alignment.center,
            child: Text("Item $index"),
          ),
        ),
      ),
      // 허용된 만큼의 무한한 grid 를 생성
      gridDelegate: const SliverGridDelegateWithMaxCrossAxisExtent(
        maxCrossAxisExtent: 100,
        mainAxisSpacing: Sizes.size20,
        crossAxisSpacing: Sizes.size20,
        childAspectRatio: 1,
      ),
    ),
```

### 18-1-4. SliverPersistentHeader
- 스크롤을 내리는 중 이 영역에 걸리면 `pinned` 에 의해 `CustomDelegate()` 영역이 고정됨
``` dart
    SliverPersistentHeader(
      delegate: CustomDelegate(),
      pinned: true,
    ),
```
- `CustomDelegate` 클래스는 `SliverPersistentHeaderDelegate` 를 extends 해서 사용해야 함
``` dart
class CustomDelegate extends SliverPersistentHeaderDelegate {
  @override
  Widget build(
      BuildContext context, double shrinkOffset, bool overlapsContent) {
    return Container(
      color: Colors.lightGreen,
      // FractionallySizedBox : 부모로부터 최대한 많은 공간을 차지
      child: const FractionallySizedBox(
        heightFactor: 1, // 100% (maxExtent)
        child: Center(
          child: Text(
            'SliverPersistentHeader!!!!!',
            style: TextStyle(
              color: Colors.white,
            ),
          ),
        ),
      ),
    );
  }

  @override
  double get maxExtent => 150; // 최고 높이

  @override
  double get minExtent => 80; // 최저 높이

  // SliverPersistentHeader 가 보여져야 되는지 알려주는 method
  @override
  bool shouldRebuild(covariant SliverPersistentHeaderDelegate oldDelegate) {
    // maxExtent, minExtent 변경 시에는 true 반환
    // build 에서 완전히 다른 widget tree 리턴 시 false 반환
    return false;
  }
}
```

### 18-1-5. SliverToBoxAdapter
- 일반적인 Flutter Widget 을 render 할 때 사용
``` dart
    SliverToBoxAdapter(
      child: Column(
        children: [
          CircleAvatar(
            backgroundColor: Colors.red,
            radius: 20,
          )
        ],
      ),
    ),
```

## 18-2. NestedScrollView
- 여러 개의 스크롤 가능한 View 들을 넣을 수 있게 해줌
- 모든 scroll position 들을 연결해줌
  - `SliverAppBar`, `TabBar` 를 사용하는 경우

# 19. GoRouter
- `pubspec.yaml` > `go_router: 6.0.2` 입력
  - [12. 화면 전환]() 보다 복잡하고 다양한 활용이 가능한 방법을 사용
  - 멀티 플랫폼 환경에서 사용하기 적합 (`Navigator.pushNamed` : 브라우저에서 사용 시 앞으로 가기 버튼 지원 X, 비추천)
  - `/video/1` 과 같이 파라미터도 사용할 수 있도록 함

## 19-1. GoRouter 사용 클래스
- 아래와 같이 클래스를 생성하여 사용함
- routes 는 중첩하여 사용할 수 있음 (nested routes)
  - `users/:id/settings` 같은 경우 모든 route 를 적지 않고 중첩시켜 해결
``` dart
final router = GoRouter(
  routes: [
    GoRoute(
      path: SignUpScreen.routeURL, // String 값
      builder: (context, state) => const SignUpScreen(),
      routes: [
        GoRoute(
          path: UsernameScreen.routeURL, // 이때는 슬래시 제거
          builder: (context, state) => const UsernameScreen(),
        ),
      ],
    ),
    GoRoute(
      path: "/users/:username", // parameter 를 받아옴
      builder: (context, state) {
        final username = state.params['username'];
        return UserProfileScreen(username: username!);
      },
    ),
  ],
);
```
- `main.dart` > `MaterialApp.router` 사용, `routerConfig` 속성값으로 연결
``` dart
return MaterialApp.router(
  routerConfig: router,
```

### 19-1-1. GoRouter name
- `path` 대신 `name` 사용 가능
``` dart
    // router.dart
    GoRoute(
      name: UsernameScreen.routeName,
      path: UsernameScreen.routeURL,

    // sign_up_screen.dart
    context.pushNamed(UsernameScreen.routeName);
    context.goNamed(UsernameScreen.routeName);
```

## 19-2. push, pop, go
- go_router 패키지가 context 를 확장시킴
- `context.push(LoginScreen.routeURL);`, `context.pop();`
  - 앞으로, 뒤로가기 버튼으로 왔다갔다할 수 있음 (Stack 구조)
- `context.go(LoginScreen.routeURL);`
  - Stack 에 관련된 것은 전부 무시 (Screen, Navigation)
  - Stack 에 관계 없이 별도의 위치로 이동시킴 (뒤로가기 할 수 없음)
  - back 버튼이 필요 없을 때 사용

## 19-3. queryParams
- `:username` : Path Parameter
- `~/users/ynjch?show=likes` : `show` 는 Query Parameter
``` dart
    GoRoute(
      path: "/users/:username", // parameter 를 받아옴
      builder: (context, state) {
        final username = state.params['username'];
        final tab = state.params['show'];
        return UserProfileScreen(username: username!, tab: tab!);
      },
    )
```

## 19-4. Extra Parameter
- URL 에 담지 않고 데이터를 전달할 수 있음
- `extra` : 어떤 형태의 데이터든 전달 가능
``` dart
    context.push(
      EmailScreen.routeURL,
      extra: EmailScreenArgs(username: _username),
    );
```
- `router.dart` > 다음과 같이 extra 를 받아옴
``` dart
    GoRoute(
      path: EmailScreen.routeURL,
      builder: (context, state) {
        final args = state.extra as EmailScreenArgs;
        return EmailScreen(
          username: args.username,
        );
      },
    ),
```

# 20. Video
- 터미널 > `flutter pub add camera` 입력하여 camera 패키지 다운로드 (`camera: ^0.11.0+1`)
- Android > `Change the minimum Android sdk version to 21 (or higher) in your android/app/build.gradle file.`
  - `~\tiktok_clone\android\app\build.gradle` > `minSdkVersion 21` 로 대체
- iOS > `Add two rows to the ios/Runner/Info.plist`
  - `ios/Runner/Info.plist` > 아래 내용 추가
``` xml
<key>NSCameraUsageDescription</key>
<string>your usage description here</string>
<key>NSMicrophoneUsageDescription</key>
<string>your usage description here</string>
```
- 더 좋은 camera 패키지 추천 : https://pub.dev/packages/camerawesome

## 20-1. permission_handler
- 권한 관련 패키지 설치 : https://pub.dev/packages/permission_handler
- `pubspec.yaml` > `permission_handler: ^10.2.0` 입력
``` dart
    final cameraPermission = await Permission.camera.request();
    final micPermission = await Permission.microphone.request();
```

## 20-2. gallery_saver
- 미디어 파일 저장 패키지 설치 : https://pub.dev/packages/gallery_saver
- `pubspec.yaml` > `gallery_saver: 2.3.2` 입력
- 사용 전 권한 요청 필요 (Readme 탭 확인)
  - Android : `~\tiktok_clone\android\app\src\main\AndroidManifest.xml` 설정
``` xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <application
        android:label="tiktok_clone"
        android:name="${applicationName}"
        android:icon="@mipmap/ic_launcher">
(생략)
```
  - iOS : `~\tiktok_clone\ios\Runner\Info.plist` 설정
``` xml
	<key>NSPhotoLibraryUsageDescription</key>
	<string>This app required NSPhotoLibraryUsageDescription permission</string>
```

## 20-3. didChangeAppLifecycleState
- Application 이 제거되었을 때(비활성화), 유저가 앱을 떠났을 때 수동으로 감지해야 함
- https://docs.flutter.dev/release/breaking-changes/add-applifecyclestate-hidden
  - `with WidgetsBindingObserver` 추가
- `initState()` > `WidgetsBinding.instance.addObserver(this);`
  - 유저가 Application 에서 벗어나면 알 수 있도록 함
``` dart
  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    if (state == AppLifecycleState.inactive) {
      _cameraController.dispose();
    } else if (state == AppLifecycleState.resumed) {
      initCamera();
    }
  }
```
- `didChangeAppLifecycleState()` : 시스템이 앱을 background 로 보내거나 다시 돌아올 때 호출

## 20-4. ImagePicker
- https://pub.dev/packages/image_picker 패키지 다운로드
- `pubspec.yaml` > `image_picker: 0.8.6+1` 입력
  - `~\tiktok_clone\ios\Runner\Info.plist` > iOS 권한 설정 필요
  - Android 는 별도 설정할 필요 없음
``` xml
	<key>NSCameraUsageDescription</key>
	<string>your usage description here</string>
	<key>NSMicrophoneUsageDescription</key>
	<string>your usage description here</string>
	<key>NSPhotoLibraryUsageDescription</key>
	<string>This app required NSPhotoLibraryUsageDescription permission</string>
```
- `final video = await ImagePicker().pickVideo(source: ImageSource.gallery);`

# 21. InheritedWidget (비추천)
- State 관리
  - 앱의 데이터를 체계적으로 정리, 데이터의 변경을 감지, 데이터를 변경하는 방식
  - 위젯과 데이터를 분리하는 목적으로 사용
- `InheritedWidget` : 상태를 관리하는 가장 쉬운 방법
- 위젯 트리 맨 위에서 정의된 값도 접근 가능 (부모/자식 간 전달할 필요 X)
- 크고 요구사항이 많은 앱에는 사용하지 않는 것을 추천
``` dart
class VideoConfig extends InheritedWidget {
  (생략)
  final bool autoMute = false;

  static VideoConfig of(BuildContext context) {
    return context.dependOnInheritedWidgetOfExactType<VideoConfig>()!;
  }

  @override
  bool updateShouldNotify(covariant InheritedWidget oldWidget) {
    return true;
  }
}
```
- `updateShouldNotify`
  - 위젯을 rebuild 할지 말지를 정할 수 있게 해줌 (상속하는 위젯들도 rebuild 해야할 수도 있음)
  - 이 위젯을 다시 render 하면, `oldWidget` 의 state 를 가질 수 있음
  - 이 위젯을 상속하는 위젯들에게 알려줄 것인가를 결정
- `dependOnInheritedWidgetOfExactType`
  - VideoConfig 로 접근할 수 있는 직접적인 링크 필요
  - dependOnInheritedWidgetOfExactType : VideoConfig 라는 이름의 InheritedWidget 을 가져오도록 함
  - of Constructor 생성하여 간단하게 접근하게 함 (화면마다 길게 작성할 필요 X)
``` dart
theme: ThemeData(
        primaryColor: const Color(0xFFE9435A),
```
- `ThemeData.of(context)`, `MediaQuery.of(context)` 도 `dependOnInheritedWidgetOfExactType` 사용

# 22. ChangeNotifier
- 화면이 10개 미만 + API 에서 받아올 것이 많거나, 메소드, 데이터가 많을 때 추천
``` dart
class VideoConfig extends ChangeNotifier {
  bool autoMute = true;

  void toggleAutoMute() {
    autoMute = !autoMute;
    notifyListeners();
  }
}
```
- `notifyListeners()` : 특정 데이터 값이 변경되었다고 알려주기 위해 사용

## 22-1. 화면에서 사용하기

### 22-1-1. AnimatedBuilder
``` dart
AnimatedBuilder(
  animation: videoConfig,
  builder: (context, child) => SwitchListTile.adaptive(
    value: videoConfig.autoMute,
    onChanged: (value) => videoConfig.toggleAutoMute(),
```
- `AnimatedBuilder`
  - `ChangeNotifier` 와 같이 쓰임 => 데이터가 보여지는 화면에서 사용
  - 애니메이션 뿐만 아니라 값 변경 알림에도 사용됨
  - 데이터 변경 시 이 부분만 새로 rebuild 되기 때문에 `InheritedWidget` 보다 유용함

### 22-1-2. addListener()
``` dart
  bool _autoMute = videoConfig.autoMute;

  @override
  void initState() {
    super.initState();

    videoConfig.addListener(() {
      setState(() {
        _autoMute = videoConfig.autoMute;
      });
    });
  }
```
- `notifyListeners()` 를 듣기 위해 `initState()` 에 리스너 추가
- 값이 변경될 때마다 업데이트를 받음

## 22-2. ValueNotifier
``` dart
final videoConfig = ValueNotifier(true);
```
- 값이 하나고 true, false 등 간단한 구분만 필요한 경우 `ChangeNotifier` 보다 짧은 코드로 사용 가능
``` dart
ValueListenableBuilder(
  valueListenable: videoConfig,
  builder: (context, value, child) => SwitchListTile.adaptive(
    value: videoConfig.value,
    onChanged: (value) => videoConfig.value = !videoConfig.value,
```
- `AnimatedBuilder` 대신 `ValueListenableBuilder` 사용 가능

# 23. Provider (권장)
- https://pub.dev/packages/provider 패키지 다운로드
- `pubspec.yaml` > `provider: 6.0.5` 설치
``` dart
class VideoConfig extends ChangeNotifier {
  bool isMuted = false;

  void toggleIsMuted() {
    isMuted = !isMuted;
    notifyListeners();
  }
}
```
- `wrapper around InheritedWidget` -> `InheritedWidget` 를 쉽게 사용하고 재사용할 수 있도록 함
- 사용자가 보는 UI 위젯만 있는 앱을 만들 수 있음 => 기능은 `ChangeNotifier` 로 분리

## 23-1. ChangeNotifierProvider
``` dart
  Widget build(BuildContext context) {
    // VideoConfig ChangeNotifier 를 앱 전체에 제공
    return ChangeNotifierProvider(
      create: (context) => VideoConfig(),
      child: MaterialApp.router(
```
- `Provider` : The most basic form of provider. It takes a value and exposes it, whatever the value is.
- `ChangeNotifierProvider` : A specification of ListenableProvider for ChangeNotifier. It will automatically call `ChangeNotifier.dispose` when needed.

``` dart
  Widget build(BuildContext context) {
    return MultiProvider(
      providers: [
        ChangeNotifierProvider(
          create: (context) => VideoConfig(),
        ),
      ],
      child: MaterialApp.router(
```
- Provider 가 많을 때는 `MultiProvider` 안에 리스트로 기재

## 23-2. context.watch
``` dart
SwitchListTile.adaptive(
  value: context.watch<VideoConfig>().isMuted,
  onChanged: (value) => context.read<VideoConfig>().toggleIsMuted(),
```
- 가져다 쓸 때는 `context.watch<VideoConfig>()` 로 작성
  - `watch` : 변경사항이 있으면 rebuild (프로퍼티 값에 사용)
  - `read` : 메소드 접근 시 사용

# 24. MVVM 아키텍처
- ChangeNotifier, Provider 와 잘맞는 아키텍처로 선정
- Model, View, View Model 로 구성됨
  - View : UI 표현, 사용자 입력
  - Model : 데이터
  - View Model : 화면과 데이터를 연결 => 화면으로부터 이벤트를 받아 데이터를 변경하고 이를 화면에 알려줌 (ChangeNotifier)
  - Repository : 데이터를 저장하고 가져오는 역할
    - 기기 저장소에 저장 => 데이터를 디스크에 저장(persist)하고, 디스크에서 가져옴(read)
    - Firebase 와 통신

## 24-1. SharedPreferences
- https://pub.dev/packages/shared_preferences 패키지 다운로드
- `pubspec.yaml` > `shared_preferences: ^2.0.17` 입력

## 24-2. Model, View, View Model

### 24-2-1. Model
``` dart
class PlaybackConfigModel {
  bool muted;

  PlaybackConfigModel({
    required this.muted,
  });
}
```

### 24-2-2. Repository
- `SharedPreferences` 이용하여 기기 내 저장소에 데이터 저장
``` dart
class PlaybackConfigRepository {
  static const String _muted = "muted";

  final SharedPreferences _preferences;

  PlaybackConfigRepository(this._preferences);

  // 음소거 관련 데이터 디스크에 저장
  Future<void> setMuted(bool value) async {
    _preferences.setBool(_muted, value);
  }

  // 음소거 관련 데이터 디스크에서 읽기
  bool isMuted() {
    return _preferences.getBool(_muted) ?? false;
  }
}
```

### 24-2-3. View Model
- `PlaybackConfigViewModel` 클래스 construct 시점에 Repository 요구
``` dart
class PlaybackConfigViewModel extends ChangeNotifier {
  final PlaybackConfigRepository _repository;

  late final PlaybackConfigModel _model = PlaybackConfigModel(
    muted: _repository.isMuted(),
    autoplay: _repository.isAutoplay(),
  );

  PlaybackConfigViewModel(this._repository);

  // _model 은 private 하게 두고 getter 사용
  bool get muted => _model.muted;

  void setMuted(bool value) {
    _repository.setMuted(value); // 디스크에 저장(persist)
    _model.muted = value; // Model 수정
    notifyListeners(); // 데이터를 listen 하고 있는 screen 들에게 전달
  }
}
```

## 24-3. Provider 초기화
- `main.dart`
  - `PlaybackConfigViewModel` 사용을 위해 Repository 를 보내줘야 함
  - Repository 사용을 위해 `SharedPreferences` 의 Instance 에 접근이 필요
``` dart
  // Provider 초기화
  final preferences = await SharedPreferences.getInstance();
  final repository = PlaybackConfigRepository(preferences);

  runApp(MultiProvider(
    providers: [
      ChangeNotifierProvider(
        create: (context) => PlaybackConfigViewModel(repository),
      ),
    ],
    child: const TikTokApp(),
  ));
```

# 25. Riverpod 
- **View 로직과 Business 로직을 각각 다른 곳에 위치하게** 만들어줌
- dependency 주입하여 Provider 들을 어디에서나 읽을 수 있게 해줌
- 여러 개의 Provider 가 동일한 type 의 값을 노출할 수 있음 (복제 가능)
- 위젯 트리 밖에 위치할 수 있음 (상속 받은 위젯 트리를 사용할 필요 X)
- Provider 의 후속작 / Provider 와 유사
  - 객체를 캐싱(cache)하고 종료(dispose)함
  - 그러한 객체들을 위젯이 listen 할 수 있는 방법 제공
  - Provider 가 가진 문제점 보완 (Provider 간의 결합을 간소화)

## 25-1. Riverpod 설치
- 공식 문서 참고 : https://riverpod.dev/docs/introduction/getting_started
  - https://pub.dev/packages/riverpod 패키지 다운로드
  - Getting started > `flutter_riverpod: ^2.1.3` 입력
- VSCode > Extensions > `Flutter Riverpod Snippets` install (shortcut 제공)

## 25-2. NotifierProvider 
- View Model 에 Provider 를 extend 해야 함
  - [NotifierProvider, AsyncNotifierProvider](https://riverpod.dev/docs/providers/notifier_provider)
  - Firebase 이용 시, [FutureProvider](https://riverpod.dev/docs/providers/future_provider)

## 25-3. Notifier

### 25-3-1. View Model
- `PlaybackConfigViewModel` > Notifier
``` dart
class PlaybackConfigViewModel extends Notifier<PlaybackConfigModel> {
  final PlaybackConfigRepository _repository;

  PlaybackConfigViewModel(this._repository);

  @override
  PlaybackConfigModel build() {
    // PlaybackConfigViewModel build => 화면이 갖게 되는 초기 데이터를 return
    return PlaybackConfigModel(
      muted: _repository.isMuted(),
    );
  }

  void setMuted(bool value) {
    _repository.setMuted(value);
    // 상태 변경하면 모든 listener 들이 자동으로 통지 받음
    state = PlaybackConfigModel(muted: value);
  }
}
```
- Notifier 안에 expose 할 데이터를 넣음 (화면이 listen 하기를 원하는 데이터)
  - Notifier 는 `State` 를 가짐 => Notifier 내 어디서든 데이터에 접근 가능
  - `State` : 사용자에게 노출시키고 싶은 데이터
  - 모델 객체 접근 방식 => state.muted (데이터가 변경되지 않음)
  - 모델 객체 데이터 변경 => State 를 대체해야 함
    - `state = PlaybackConfigModel(muted: value, autoplay: state.autoplay);`
``` dart
final playbackConfigProvider =
    NotifierProvider<PlaybackConfigViewModel, PlaybackConfigModel>(
  () => throw UnimplementedError(),
  // SharedPreferences 이 필요해서 PlaybackConfigViewModel(repository) 가 필요한데, 여기에 repository 를 쓸 수 없어서 에러를 내고, main.dart 에서 받아옴
);
```
- NotifierProvider<[데이터 변화를 통지](), [Provider 가 expose 할 데이터]()>

### 25-3-2. main.dart
``` dart
final preferences = await SharedPreferences.getInstance();
final repository = PlaybackConfigRepository(preferences);

// 22.1 Riverpod 사용 가능한 환경으로 설정
runApp(
  ProviderScope(overrides: [
    playbackConfigProvider.overrideWith(
      () => PlaybackConfigViewModel(repository),
    ),
  ], child: const TikTokApp()),
);
```

### 25-3-2. View
- Riverpod > `ConsumerWidget`
  - `WidgetRef ref` : Provide 를 가져오고, 읽을 수 있는 레퍼런스
  - `ref.watch` : 변화를 listen 하기 위함 / `ref.read` : 한 번 읽는 것
    - `ref` : ViewModel > Notifier 내에서도 사용할 수 있음
``` dart
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    (생략)
    SwitchListTile.adaptive(
      value: ref.watch(playbackConfigProvider).muted,
      onChanged: (value) =>
          ref.read(playbackConfigProvider.notifier).setMuted(value),
      title: const Text("Mute video"),
    ),
```
- Riverpod > `ConsumerStatefulWidget`
  - `ConsumerState` 사용해야 하며, `ref` 는 어디에서나 이용 가능 
``` dart
// StatefulWidget
class VideoPost extends StatefulWidget {
  @override
  State<VideoPost> createState() => _VideoPostState();
}

class _VideoPostState extends State<VideoPost> {}

// ConsumerStatefulWidget
class VideoPost extends ConsumerStatefulWidget {
  @override
  VideoPostState createState() => VideoPostState();
}

class VideoPostState extends ConsumerState<VideoPost> {}
```

## 25-4. AsyncNotifier

### 25-4-1. View Model
- `TimelineViewModel` > AsyncNotifier
``` dart
class TimelineViewModel extends AsyncNotifier<List<VideoModel>> {
  List<VideoModel> _list = [VideoModel(title: "First video")];

  @override
  FutureOr<List<VideoModel>> build() async {
    await Future.delayed(const Duration(seconds: 3));
    return _list;
  }

  void uploadVideo() async {
    state = const AsyncValue.loading(); // 강제로 loading state 가 되도록 함
    await Future.delayed(const Duration(seconds: 2));

    final newVideo = VideoModel(title: "${DateTime.now()}");
    _list = [..._list, newVideo];
    state = AsyncValue.data(_list);
  }
}

final timelineProvider =
    AsyncNotifierProvider<TimelineViewModel, List<VideoModel>>(
  () => TimelineViewModel(),
);
```
- `FutureOr` : Future 또는 모델을 return
- `state = AsyncValue.data(_list);` : AsyncNotifier 안에서 State 를 대체할 때

### 25-4-2. View
- `when()` 을 이용하여 각기 다른 state 를 위한 callback 제공 (async 값이므로)
  - `return ref.watch(timelineProvider).when(data: data, error: error, loading: loading)`
  - 각 state 에 대한 위젯을 세팅
``` dart
  (생략)
  data: (videos) => PageView.builder( // videos : timelineProvider 가 expose 하는 데이터
    controller: _pageController,
    onPageChanged: _onPageChanged,
    itemCount: videos.length,
    itemBuilder: (context, index) => VideoPost(onVideoFinished: _onVideoFinished, index: index),
  ),
```
- state 에 따른 분기 처리
``` dart
  IconButton(
    onPressed: _onUploadPressed,
    icon: ref.watch(timelineProvider).isLoading // state 조회
        ? const CircularProgressIndicator()
        : const FaIcon(FontAwesomeIcons.cloudArrowUp),
  ),
```

## 25-5. GoRouter 수정
- `router.dart` > `GoRouter` 를 `Provider` 로 감싸서 사용
``` dart
final routerProvider = Provider((ref) {
  GoRouter(
```
- `main.dart` > `ConsumerWidget` 으로 변경하여 `ref.watch` 사용
``` dart
class TikTokApp extends ConsumerWidget {
  const TikTokApp({super.key});
  
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return MaterialApp.router(
      routerConfig: ref.watch(routerProvider),
```

# 26. Firebase
- https://firebase.google.com/?hl=ko
- 백엔드에서 사용할 수 있는 여러가지 솔루션 제공 (백엔드를 만들 필요 X)
  - Firestore DB 제공
  - 클라우드 저장소 제공 (비디오, 유저 아바타 등)
  - Authentication, 소셜미디어 인증, Cookie, Token, 보안 등 제공
  - 앱 배포, 통계분석, 테스트, 알림창, 동적 링크 등
- 요금제 정보 : https://firebase.google.com/pricing?authuser=0&hl=ko
- 프로토타입 제작, 스타트업에서 사용하기 적합
  - SQL 을 사용할 수 없고,  Firebase 에서 제공하는 DB 를 써야 함

## 26-1. Firebase 설치
- Firebase CLI reference > https://firebase.google.com/docs/cli?hl=ko
- Windows > binary 파일을 받아서 설치, console 에서 `firebase` command 입력 가능한지 확인
  - `firebase-tools-instant-win.exe` 실행 > 설치 과정에서 로그인 진행 > "Firebase CLI Login Successful"
``` bash
> firebase --version
13.11.2
```
![11](https://github.com/ynjch97/YNJCH_WIKI/blob/master/photos/11.png?raw=true)
- macOS > `curl -sL https://firebase.tools | bash` 입력

### 26-1-1. Flutter 앱에 Firebase 추가
- https://firebase.google.com/docs/flutter/setup?hl=ko&platform=ios
- Firebase CLI : Firebase 와 직접 소통을 하기 위해 필요
  - VSCode > Terminal > `dart pub global activate flutterfire_cli`
``` bash
PS C:\Users\> dart pub global activate flutterfire_cli
+ ansi_styles 0.3.2+1s... (1.0s)
(생략)
+ test_api 0.7.2
You can fix that by adding that directory to your system's "Path" environment variable.
A web search for "configure windows path" will show you how.
Activated flutterfire_cli 1.0.0.
Warning: Pub installs executables into C:\Users\YNJCH\AppData\Local\Pub\Cache\bin, which is not on your path.
You can fix that by adding that directory to your system's "Path" environment variable.
A web search for "configure windows path" will show you how.
Activated flutterfire_cli 1.0.0.
```
- 환경 변수 편집 >  Path > 위 명령어 수행 결과로 나온 경로 추가 (`C:\Users\YNJCH\AppData\Local\Pub\Cache\bin`)
- flutterfire : Flutter 앱에서 Firebase 를 설정하기 위해 필요
  - VSCode > Terminal > `flutterfire configure`
  - 여기서 **CommandNotFoundException** 발생 시, 아래 [26-1-2.](#26-1-2) 내용 먼저 수행
``` dart
PS C:\Users\YNJCH\Flutter\tiktok_clone> flutterfire configure
i Found 2 Firebase projects.
✔ Select a Firebase project to configure your Flutter application with · tiktokclone-3260b (TikTokClone)
✔ Which platforms should your configuration support (use arrow keys & space to select)? · web, ios, android
i Firebase android app com.example.tiktok_clone is not registered on Firebase project tiktokclone-3260b.
i Registered a new Firebase android app on Firebase project tiktokclone-3260b.
i Firebase ios app com.example.tiktokClone is not registered on Firebase project tiktokclone-3260b.
i Registered a new Firebase ios app on Firebase project tiktokclone-3260b.
i Firebase web app tiktok_clone (web) is not registered on Firebase project tiktokclone-3260b.
i Registered a new Firebase web app on Firebase project tiktokclone-3260b.

Firebase configuration file lib\firebase_options.dart generated successfully with the following Firebase apps:

Platform  Firebase App Id
web       1:[숫자]:web:[코드]     // ~\tiktok_clone\firebase.json 에 쓰여있는 내용 확인!
android   1:[숫자]:android:[코드]
ios       1:[숫자]:ios:[코드]

Learn more about using this file and next steps from the documentation:
 > https://firebase.google.com/docs/flutter/setup
```

### 26-1-2. flutterfire CommandNotFoundException
- `C:\tools\flutter\bin` > `cache` 폴더 삭제 > cmd 창에서 `flutter doctor` 수행
- PowerShell 관리자 권한 실행 > dart sdk 파일 업그레이드 `choco upgrade dart-sdk`
  - `~\tiktok_clone\android\app\build.gradle` > `minSdkVersion 23` 로 대체
``` bash
PS C:\Users\YNJCH> choco upgrade dart-sdk
Chocolatey v1.1.0
2 validations performed. 1 success(es), 1 warning(s), and 0 error(s).

Validation Warnings:
 - A pending system reboot request has been detected, however, this is
   being ignored due to the current Chocolatey configuration.  If you
   want to halt when this occurs, then either set the global feature
   using:
     choco feature enable -name=exitOnRebootDetected
   or pass the option --exit-when-reboot-detected.

Upgrading the following packages:
dart-sdk
By upgrading, you accept licenses for the packages.
dart-sdk is not installed. Installing...
Progress: Downloading dart-sdk 3.4.3... 100%
Progress: Downloading dart-sdk 3.4.3... 100%

dart-sdk v3.4.3 [Approved]
```
- PowerShell 관리자 권한 실행 > `npm install -g firebase-tools`
``` bash
PS C:\Users\YNJCH> npm install -g firebase-tools
npm WARN deprecated inflight@1.0.6: This module is not supported, and leaks memory. Do not use it. Check out lru-cache if you want a good and tested way to coalesce async requests by a key value, which is much more comprehensive and powerful.
npm WARN deprecated rimraf@3.0.2: Rimraf versions prior to v4 are no longer supported
npm WARN deprecated glob@7.2.3: Glob versions prior to v9 are no longer supported

added 620 packages in 27s

66 packages are looking for funding
  run `npm fund` for details
PS C:\Users\YNJCH> firebase --version
13.11.2
PS C:\Users\YNJCH> firebase login
Already logged in as [로그인 이메일 주소]
```
- 콘솔로 이동 > https://console.firebase.google.com/
  - 프로젝트 만들기 > **`TikTokClone`** 프로젝트 기본 설정으로 생성
- PC 다시 시작하니 되었음...

### 26-1-3. Flutter 앱에 Firebase 추가 2
- https://firebase.google.com/docs/flutter/setup?hl=ko&platform=ios
- Firebase DB 경로 : https://console.firebase.google.com/project/tiktokclone-3260b
- `flutterfire configure` 진행 후,
  - `~\tiktok_clone\lib\firebase_options.dart` 파일 생성된 것 확인
- VSCode > Terminal > 아래 명령어 순서대로 입력
  - Firebase 플러그인을 추가/제거할 때마다 `flutterfire configure` 실행해주어야 함
``` bash
flutter pub add firebase_core # core 플러그인을 설치
flutterfire configure # Flutter 앱의 Firebase 구성이 최신 상태인지 확인
```
- 플러그인 추가 설치 (4단계: Firebase 플러그인 추가)
``` bash
# flutter pub add [PLUGIN_NAME] 로 설치 수행 => flutterfire configure 수행
flutter pub add firebase_auth
flutter pub add cloud_firestore
flutterfire configure
```

# 27. Firebase 연동

## 27-1. Firebase 초기화
- `main.dart` 에서 초기화
``` dart
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
```

### 27-1-1. Firebase 연결
- Firebase 초기화 + FirebaseAuth.instance 생성 => 바로 Firebase 와 소통할 수 있음
``` dart
class AuthenticationRepository {
  final FirebaseAuth _firebaseAuth = FirebaseAuth.instance;

  bool get isLoggedIn => user != null;
  User? get user => _firebaseAuth.currentUser; // 로그인한 사용자는 Nullable
}

final authRepo = Provider((ref) => AuthenticationRepository());
```

## 27-2. Firebase Authentication
- `GoRouter` > `redirect` 속성을 이용해 로그인 여부 확인 후 페이지 리턴
``` dart
final routerProvider = Provider((ref) {
  return GoRouter(
    redirect: (context, state) {
      final isLoggedIn = ref.read(authRepo).isLoggedIn;
      if (!isLoggedIn) { // 회원가입, 로그인 페이지 제외 접근 불가하도록
        if (state.subloc != SignUpScreen.routeURL &&
            state.subloc != LoginScreen.routeURL) {
          return SignUpScreen.routeURL;
        }
      }
      return null;
    },
```

## 27-3. Email/Password 로 계정 생성하기
- Firebase console > Authentication > Get Started
  - 로그인 방식 선택하기 > Email/Password > Enable 후 저장

### 27-3-1. View Model
- `signup_view_model.dart` > `AsyncNotifier` view_model 생성
  - 계정 생성 시 로딩 화면 보여주고, 계정 생성을 트리거 (*회원가입*)
``` dart
class SignUpViewModel extends AsyncNotifier<void> {
  late final AuthenticationRepository _authRepo;

  @override
  FutureOr<void> build() {
    _authRepo = ref.read(authRepo);
  }

  Future<void> signUp() async {
    state = const AsyncValue.loading();
    final form = ref.read(signUpForm);

    state = await AsyncValue.guard(
      () async => await _authRepo.signUp(form["email"], form["password"]),
    );
  }
}

final signUpForm = StateProvider((ref) => {});
final signUpProvider = AsyncNotifierProvider<SignUpViewModel, void>(
  () => SignUpViewModel(),
);
```
- AsyncValue 상태 관련
  - `AsyncValue.loading()` : 로딩 중
  - `AsyncValue.data(null)` : 로딩 상태 제거
  - `AsyncValue.guard()` : 코드 실행 후 에러 발생 시 그 에러를 state 에 리턴하고, 정상 실행 시 결과값을 state 에 리턴
    - `(state.error as FirebaseException).message` 로 에러 메세지 확인 가능
- `signUpForm` : 사용자가 입력한 정보를 담는 역할
  - `StateProvider` => 바깥에서 수정할 수 있는 value 를 expose 하게 함
- `signUpProvider` : state 확인 / `signUp()` 등 메소드 실행

### 27-3-2. View
``` dart
    ref.read(signUpForm.notifier).state = {"email": _email};
```
- `email_screen.dart` > 이메일 주소 정보를 `signUpForm` state 에 전달
``` dart
    final state = ref.read(signUpForm.notifier).state;
    ref.read(signUpForm.notifier).state = {...state, "password": _password};
```
- `password_screen.dart` > 기존 state 에 password 값 전달
  - print 결과 : `I/flutter ( 4427): {email: [이메일], password: [패스워드]}`
``` dart
    void _onNextTap() {
      ref.read(signUpProvider.notifier).signUp();
    }
```
- `birthday_screen.dart` > `signUp()` 실행
  - 버튼 활성화 > `disabled: ref.watch(signUpProvider).isLoading,`

## 27-4. Stream 적용
- UI와 백엔드 간의 실시간 연결
  - 사용자 인증 상태가 바뀔 때 앱을 실시간으로 새로고침

### 27-4-1. Repository
- `StreamProvider` : 변화를 바로 감지할 수 있음 => 유저 인증 상태 변경을 감지 (ex. 로그인/로그아웃)
``` dart
class AuthenticationRepository {
  final FirebaseAuth _firebaseAuth = FirebaseAuth.instance;
  (생략)
  Stream<User?> authStateChanges() => _firebaseAuth.authStateChanges();
}

final authStateStream = StreamProvider((ref) {
  final repo = ref.read(authRepo);
  return repo.authStateChanges();
});
```
- View > `ref.watch(authStateStream);` : Stream 변화가 있으면 바로 rebuild 되며, router 의 `initialLocation` 로 돌아감

## 27-5. Github 로그인 연결
- https://console.firebase.google.com/project/tiktokclone-3260b/authentication/providers
  - Firebase console > Authentication > Github > Enable 활성화
  - 콜백 URL 복사 `https://tiktokclone-3260b.firebaseapp.com/__/auth/handler`
- Github Register a new OAuth application > https://github.com/settings/applications/new
  - Application name : `TikTokClone`
  - Homepage URL : `http://temp.com` (현재 아무거나 상관 X)
  - Authorization callback URL : `https://tiktokclone-3260b.firebaseapp.com/__/auth/handler`
  - `Register application` 클릭
- Client ID 확인, `Generate a new client secret` 클릭하여 Client secrets 확인
- Firebase console > Authentication > Github 이어서 작업
  - Client ID : `Ov23li855FeRNA2vsRJV`
  - Client secrets : `1f81dbd16227abc6bf14dbac251480268a1d0870`

### 27-5-1. Android 에서 연결
- Firebase Docs > https://firebase.google.com/docs/auth/flutter/federated-auth?hl=ko
  - GitHub 로그인 관련 내용 확인
  - iOS : iOS 가이드를 따라 custom URL scheme 추가 (https://nomadcoders.co/tiktok-clone/lectures/4333)
- VSCode > Terminal > App 의 signature 를 생성 (Firebase 가 이를 알아야 Authorization Client 를 만들어 줄 수 있음)
``` bash
PS C:\Users\YNJCH\Flutter\tiktok_clone\android> ./gradlew signinReport
Starting a Gradle Daemon, 1 incompatible Daemon could not be reused, use --status for details

> Task :app:signingReport
Variant: debug
Config: debug
Store: C:\Users\YNJCH\.android\debug.keystore
Alias: AndroidDebugKey
MD5: B4:80:06:00:30:25:53:E8:1C:2B:F3:58:41:71:B1:02
SHA1: C9:FD:F1:9A:FC:30:57:E5:5F:D6:C0:96:81:18:37:36:8B:9F:CC:79
SHA-256: CA:E3:44:17:BE:6F:60:8C:08:54:BA:0F:A6:ED:BB:F2:C3:0F:5E:73:30:40:A5:8E:79:F7:E7:29:E9:27:0B:4C
Valid until: 2054년 4월 26일 일요일
----------
Variant: release
Variant: profile
Variant: debugAndroidTest
... (생략)

BUILD SUCCESSFUL in 12s
16 actionable tasks: 12 executed, 4 up-to-date
```
- Firebase console > Project Settings(프로젝트 설정) > `tiktok_clone (android)` > `Add fingerprint`
  - https://console.firebase.google.com/project/tiktokclone-3260b/settings/general/android:com.example.tiktok_clone
  - 복사한 `SHA1` 내용 붙여넣기
  - 이것은 *Debug* 전용이므로 실제 *배포* 시에는 `Release > Setup > App Integrity` 에서 설정!
  
# 28. Firestore
- Firebase 의 NoSQL 데이터베이스
  - 데이터 중복이 발생할 수 있고, 업데이트 발생 시 여러 곳에서 해당 데이터 업데이트 해주어야 함
- Firestore : https://console.firebase.google.com/project/tiktokclone-3260b/firestore
  - Create Database > 보안 규칙(테스트 모드) / 서버 위치(유저와 가까운 지역) 선택 > Create

## 28-1. 테이블 생성
- `Start Collection` 로 테이블 생성하기 
  - Collection ID : `users`
  - Document ID : `Auto generate ID` 클릭하여 자동 생성 (`user id` 개념)
  - Field : `name`, `bio`, `link` 모두 String 타입으로 생성
- 생성된 `users` 내에 새 Collection 생성 가능
  - Collection ID : `likes`
  - Document ID : `Auto generate ID` 클릭하여 자동 생성 (`video likes` 개념)
  - Field : `video` 를 Reference 타입으로 생성, 참조 경로 설정 (`videos/124`)

## 28-2. 데이터 전달
- 데이터는 Dart 클래스가 아닌 JSON 타입으로 보내야 함
- `Map<String, String>` 형태로 변경하여 Repository 에서 Insert
  - `await _db.collection("users").doc(user.uid).set(user.toJson());`
``` dart
  Map<String, String> toJson() {
    return {
      "uid": uid,
      "email": email,
      "name": name,
      "bio": bio,
      "link": link,
    };
  }
```
- 데이터를 받을 때는 JSON 타입을 Dart 클래스로 변환
``` dart
  UserProfileModel.fromJson(Map<String, dynamic> json)
      : uid = json["uid"],
        email = json["email"],
        name = json["name"],
        bio = json["bio"],
        link = json["link"],
        birthday = json["birthday"];
```
- 이때 Permission 에러 발생 시, Firestore Rules 확인
``` java
    match /{document=**} {
      allow read, write: if request.time < timestamp.date(2025, 7, 17);
    }
```

# 29. Storage
- `flutter pub add firebase_storage` 설치되어야 함
- Storage : https://console.firebase.google.com/project/tiktokclone-3260b/storage
  - Start > 보안 규칙(테스트 모드) > Done
  
## 29-1. 프로필 이미지 변경
- 사용자 정보를 담은 `ref.watch()` 를 프로필 이미지 변경에도 활용한다면 이미지 변경 시, 화면 전체가 로딩될 것임
  - `CircleAvatar` 부분만 로딩될 수 있도록 하나의 View 로 분리해야 함
``` dart
  @override
  Widget build(BuildContext context) {
    return ref.watch(userProvider).when(
          data: (data) => SafeArea(
                          (생략)
                          CircleAvatar(
                            radius: 50,
                            foregroundImage: const NetworkImage(
                              "https://avatars.githubusercontent.com/u/69029517",
                            ),
                            child: Text(data.name),
                          ),
```
- Firebase Storage 에서는 대부분 reference 로 작동
  - reference : 앱과 Firebase 폴더와의 link 같은 것
``` dart
  Future<void> uploadAvatar(File file, String fileName) async {
    final fileRef = _storage.ref().child("avatar/$fileName");
    await fileRef.putFile(file);
  }
```
- `_storage.ref()` : Storage Bucket
- `child()` : reference 에 대한 상대 경로의 reference 를 리턴

# 30. Cloud Functions
- Google 백엔드에 어떤 코드도 배포할 수 있게 해줌 (백엔드에서 이벤트를 관찰, 커스텀 함수 실행)
  - AWS, Cloudflare, Google Cloud 등과 같은 기능
- Authentication, Database, Storage 에 변화 발생 시 실행할 커스텀 코드 작성 가능
- 아래 코드로 설치하는 과정이 필요하나 우선 스킵하였음
  - Firebase 도구 설치 코드 : `$ npm install -g firebase-tools`
  - 프로젝트 시작 : `$ firebase init`
  - 함수 배포 : `$ firebase deploy`

## 30-1. Cloud Functions 환경설정
- https://console.firebase.google.com/project/tiktokclone-3260b/functions 시작하기
  - 종량제 요금제로 업그레이드 필요
- VSCode > Terminal > 아래 명령어 입력
  - Firebase 플러그인을 추가/제거할 때마다 `flutterfire configure` 실행해주어야 함
``` bash
flutter pub add cloud_functions # Cloud Functions 플러그인을 설치
```
- Node.js 설치 여부 확인
  - Cloud Functions 는 Typescript 로 작성되며, Typescript 는 Node.js 위에서 동작
``` bash
C:\Users\YNJCH>node -v
v20.10.0
```
- VSCode > Terminal > 아래 명령어 입력
  - 기존 프로젝트 선택 `Use an existing project` > `tiktokclone-3260b (TikTokClone)`
  - `TypeScript` 선택 및 `ESLint` 는 사용하지 않음
``` bash
firebase init functions

? Please select an option: Use an existing project
? Select a default Firebase project for this directory: tiktokclone-3260b (TikTokClone)
? What language would you like to use to write Cloud Functions? TypeScript
? Do you want to use ESLint to catch probable bugs and enforce style? No
+  Firebase initialization complete!
```
- `functions` 폴더 -> `~\functions\src\index.ts` 파일 생성된 것 확인
  - 백엔드에 들어갈 코드를 작성하게 됨
  - 생성, 수정, 삭제를 listen 할 수 있음

## 30-2. TikTok Clone
- 영상 업로드 했을 때, 이를 관찰하는 커스텀 코드를 작성
  - 사용자는 영상을 올리기만 하면 백그라운드에서 모두 동작할 것임
  - 사용자가 비디오 document 업로드 하는 것을 관찰 -> 파일 다운로드, 썸네일 추출 -> Storage bucket 에 썸네일 파일을 업로드 -> 썸네일 property 를 추가해 영상 업데이트

### 30-2-1. index.ts
- Firebase 의 admin 을 import (Firebase 에 관리자 도구 존재)
- `~\tiktok_clone\functions\package.json` 에 `firebase-admin`, `firebase-functions` 있는 것 확인
``` json
  "dependencies": {
    "firebase-admin": "^12.1.0",
    "firebase-functions": "^5.0.0"
  },
```
- `~\tiktok_clone\functions\src\index.ts` 아래와 같이 입력
``` ts
import * as functions from "firebase-functions";
import * as admin from "firebase-admin";

// admin 초기화
admin.initializeApp();

/**새 영상이 있는지 listen -> 데이터베이스에 추가 -> 추가적인 정보를 영상에 추가
 * document() : listen 할 데이터베이스 경로 입력
 * {videoId} : 변수처럼 작동 -> onCreate 로 값이 생성될 때 알림을 받음
 * onCreate() : snapshot(생성된 document), context(어떤 document 가 생성되었는지 videoId 정보 얻을 수 있음) 파라미터
 */
export const onVideoCreated = functions.firestore
    .document("videos/{videoId}")
    .onCreate(async (snapshot, context) => {
        // snapshot : 방금 만들어진 영상을 의미 (ref 로 document 에 접근 가능)
        snapshot.ref.update({ "hello": "from functions" });
});
```

### 30-2-2. firebase deploy (구글 서버에 배포하기)
- VSCode > Terminal > 아래 명령어 입력
``` bash
PS C:\Users\YNJCH\Flutter\tiktok_clone> firebase deploy --only functions
(생략)
+  Deploy complete!
```
![12](https://github.com/ynjch97/YNJCH_WIKI/blob/master/photos/12.png?raw=true)

### 30-2-3. firebase deploy (오류 해결하기)
- 오류 발생 시 아래와 같이 해결 (~never read 내용만 주석하였더니 해결됨)
- `src/index.ts:10:1 - error TS6133: 'onRequest' is declared but its value is never read.`
  - 관련 내용 주석 처리 : `// import {onRequest} from "firebase-functions/v2/https";`
- 노드 관련 오류 발생 시, 노드 버전 일치시키기 : `"node": "18"` -> `"node": "20"`
- `Error: HTTP Error: 500, Failed to generate source upload url for 1st Gen function projects/tiktokclone-3260b/locations/us-central1`
  - region 추가하기 : `functions.region('asia-northeast3').firestore.document('videos/{videoId}')`

### 30-2-4. 실행
- `.document("videos/{videoId}")` : 새로운 document 가 생성되면 
- `.update({ "hello": "from functions" })` : hello 라는 필드 추가하도록 함