**▷ @SuppressWarnings ("unused")**
- all : 모든 경고를 억제
- cast : 캐스트 연산자 관련 경고 억제
- dep-ann : 사용하지 말아야 할 주석 관련 경고 억제
- deprecation : 사용하지 말아야 할 메소드 관련 경고 억제
- fallthrough : switch문에서의 break 누락 관련 경고 억제
- finally : 반환하지 않는 finally 블럭 관련 경고 억제
- null : null 분석 관련 경고 억제
- rawtypes : 제네릭을 사용하는 클래스 매개 변수가 불특정일 때의 경고 억제
- unchecked : 검증되지 않은 연산자 관련 경고 억제
- unused : 사용하지 않는 코드 관련 경고 억제

**▷ 사용자 정의 Annotation 생성 시 쓰이는 Annotation**
- @Retention
  - 자바 컴파일러가 어노테이션을 다루는 방법
  - 어떤 시점까지 영향을 미치는지를 결정
    - RetentionPolicy.SOURCE : 컴파일 전까지만 유효 (컴파일 이후에는 사라짐)
	- RetentionPolicy.CLASS : 컴파일러가 클래스를 참조할 때까지 유효
	- RetentionPolicy.RUNTIME : 컴파일 이후에도 JVM에 의해 계속 참조가 가능 (리플렉션 사용) 
- @Target
  - 어노테이션이 적용할 위치를 선택
    - ElementType.PACKAGE : 패키지 선언
	- ElementType.TYPE : 타입 선언
	- ElementType.ANNOTATION_TYPE : 어노테이션 타입 선언
	- ElementType.CONSTRUCTOR : 생성자 선언
	- ElementType.FIELD : 멤버 변수 선언
	- ElementType.LOCAL_VARIABLE : 지역 변수 선언
	- ElementType.METHOD : 메서드 선언
	- ElementType.PARAMETER : 전달인자 선언
	- ElementType.TYPE_PARAMETER : 전달인자 타입 선언
	- ElementType.TYPE_USE : 타입 선언
- @Documented
  - 해당 어노테이션을 Javadoc에 포함시킴
- @Inherited
  - 어노테이션의 상속을 가능하게 함
- @Repeatable
  - 연속적으로 어노테이션을 선언할 수 있게 함 (Java8 부터 지원)

**▷ 사용자 정의 Annotation 생성**
- @ 표시를 붙여 인터페이스 생성
``` java
// 정수 값 주입 예제
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
public @interface InsertIntData {
    int data() default 0;
}
```
- myAge 에는 30으로 값을 주입, defaultAge 에는 값이 없으므로 기본 0이 주입됨
``` java
public class AnnotationExam01 {
    @InsertIntData(data = 30)
    private int myAge;

    @InsertIntData
    private int defaultAge;

    public int getMyAge() {
        return myAge;
    }

    public int getDefaultAge() {
        return defaultAge;
    }
}
```

**▷ 사용자 정의 Annotation 예제**
``` java
@Target(value={ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Component
public @interface AnnotationTest {
	public enum ResultType {JSON, OBJECT};
	public enum CheckSession {TRUE, FALSE};
	
	ResultType ResultType() default ResultType.JSON;
	CheckSession adminSession() default CheckSession.TRUE;
	CheckSession frontSession() default CheckSession.TRUE;
	
	boolean setTest1() default false;
	String[] setTest2() default {};
	int setTest3() default 0;
}
```
``` java
@AnnotationTest(adminSession=AnnotationTest.CheckSession.FALSE)
@RequestMapping("/admin/memberList.do")
public @ResponseBody TestVO selectMemberList(@RequestParam Map<String, Object> hashMap, HttpServletRequest request) throws Exception {

// (생략)
```