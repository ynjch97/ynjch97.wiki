<!-- 플러터 개발 스터디 중 알게 된 정보 기록 -->

## 1. WidgetsBinding.instance.addPostFrameCallback

#### 상황
- ViewModel > `Future<void>` 타입으로 선언된 `async` 함수 호출하게 됨
- View > `initState()` 에서 `Provider.notifier` 로 Firebase 의 데이터를 가져오려고 함
- View > `ref.watch(Provider).when(` 으로 확인함

#### 에러
``` bash
FlutterError (Tried to modify a provider while the widget tree was building.
If you are encountering this error, chances are you tried to modify a provider
in a widget life-cycle, such as but not limited to:
```

#### 원인
- Life Cycle 문제로 `initState()` 에서 사용할 수 없음

#### 해결
- `addPostFrameCallback` 으로 레아이웃이 모두 구성된 이후 호출
- `addPostFrameCallback`
  - 현재 프레임의 Rendering 이 완료된 직후, 호출되는 Callback Method
  - 레이아웃에 대한 데이터가 구성된 이후에 접근 가능
  - 레이아웃을 모두 구성한 이후, 호출할 필요가 있는 경우 사용
``` dart
    WidgetsBinding.instance.addPostFrameCallback((_) {
      _initTimeTable();
    });
```

#### 사용 예시
- 위젯의 크기나 위치를 얻고 싶을 때
  - Rendering 된 후, 크기나 위치가 필요한 경우
  - 동적으로 위젯의 크기를 결정하는 경우
``` dart
GlobalKey _key = GlobalKey();

@override
void initState() {
  super.initState();
  WidgetsBinding.instance.addPostFrameCallback((_) => _afterLayout());
}

void _afterLayout() {
  final RenderBox renderBox = _key.currentContext?.findRenderObject() as RenderBox;
  final size = renderBox.size;
  final position = renderBox.localToGlobal(Offset.zero);
  print("Size: $size, Position: $position");
}

@override
Widget build(BuildContext context) {
  return Container(
    key: _key, // 위젯에 GlobalKey 할당
    // 위젯 구성
  );
}
```
- 초기 애니메이션 실행
  - 앱이 시작할 때, 특정 애니메이션을 보여주고 싶은 경우
``` dart
@override
void initState() {
  super.initState();
  WidgetsBinding.instance.addPostFrameCallback((_) => _startAnimation());
}

void _startAnimation() {
  // 애니메이션 컨트롤러 초기화 및 시작 로직
}
```
- 데이터 로딩 및 UI 업데이트
  - 위젯이 화면에 그려지는 시점에, 외부 API로 부터 데이터를 가져와야 하는 경우
``` dart
@override
void initState() {
  super.initState();
  WidgetsBinding.instance.addPostFrameCallback((_) => _loadData());
}

void _loadData() async {
  final data = await fetchDataFromNetwork(); // 네트워크에서 데이터를 비동기적으로 로드
  setState(() {
    // 데이터를 사용하여 상태 업데이트
  });
}
```