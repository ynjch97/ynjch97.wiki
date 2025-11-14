**▷ instanceof**
- System.out.println(a instanceof A);
- true, false 타입으로 반환
- 부모 객체여도 true 반환

**▷ Enumeration**
- 메소드
  - hasMoreElements(요소가 있으면 true, 아니면 false 반환)
  - nextElement(다음 요소를 반환)
- 예시
``` java
java.util.Enumeration < ? > enumeration = null ;
enumeration = request.getSession ( ).getAttributeNames ( ) ;
while ( enumeration.hasMoreElements ( ) ) {
	keyStr = enumeration.nextElement ( ).toString ( ) ;
}
hashMap.put ( keyStr , request.getParameter ( keyStr ) ) ;
```

**▷ Model, ModelMap**
- 둘 다 addAttribute를 사용함
- 데이터만 저장 후 View에서 사용하기 위해 쓰임
- Model 은 인터페이스, ModelMap 은 클래스라는 차이점이 있음
``` java 
model.addAttribute("변수명");
modelMap.addAttribute("변수명");
```

**▷ ModelAndView**
- addObject를 통해 데이터를 저장
- setViewName을 통해 이동하고자 하는 View를 저장
- return type ModelAndView 
``` java
ModelAndView mv = new ModelAndView(); 
mv.addObject("modelAndViewVar", modelAndViewStr);
mv.setViewName("temp/test");
return mv;
```

**▷ Enum 사용**
- 실행 결과 리턴 시 Enum 사용 예제
``` java 
// 클래스 생성
public class ResultVO {

	public ResultVO() {
	}
	
	public ResultVO(ResultStatus result) {
		setResult(result);
	}

	protected ResultStatus result;
	protected String resultMsg;
	protected boolean isSuccess;
	
	public ResultStatus getResult() {
		return result;
	}
	public void setResult(ResultStatus result) {
		this.result = result;
		isSuccess = (ResultStatus.SUCCESS == this.result);
	}
	public String getresultMsg() {
		return resultMsg;
	}
	public void setresultMsg(String resultMsg) {
		this.resultMsg = resultMsg;
	}
	public boolean getIsSuccess() {
		return isSuccess;
	}
	
	public enum ResultStatus {
		SUCCESS,
		FAIL
	}
}
```
``` java
int result = testMapper.insertTest(testVo);
if (result == 1) {
	return new ResultVO(ResultStatus.SUCCESS);
} else {
	return new ResultVO(ResultStatus.FAIL);
}
```

**▷ map 전체 출력하기**
- key 와 value 두 개 모두가 필요할 경우 : entrySet()
- key 값만 필요할 경우 : keySet()
- Iterator() 를 사용하여 방법 3, 4와 같이 사용해도 됨
``` java
// 방법 01 : entrySet()
for (Map.Entry<String, String> entry : map.entrySet()) {
	System.out.println("[key]:" + entry.getKey() + ", [value]:" + entry.getValue());
}

// 방법 02 : keySet()
for (String key : map.keySet()) {
	String value = map.get(key);
	System.out.println("[key]:" + key + ", [value]:" + value);
}

// 방법 03 : entrySet().iterator()
Iterator<Map.Entry<String, String>> iteratorE = map.entrySet().iterator();
while (iteratorE.hasNext()) {
	Map.Entry<String, String> entry = (Map.Entry<String, String>) iteratorE.next();
	String key = entry.getKey();
	String value = entry.getValue();
	System.out.println("[key]:" + key + ", [value]:" + value);
}

// 방법 04 : keySet().iterator()
Iterator<String> iteratorK = map.keySet().iterator();
while (iteratorK.hasNext()) {
	String key = iteratorK.next();
	String value = map.get(key);
	System.out.println("[key]:" + key + ", [value]:" + value);
}
```

**▷ HashMap 관련 함수**
<table>
  <tr>
    <th>clear()</th>
    <td>HashMap에 저장된 모든 객체를 제거</td>
  </tr>
  <tr>
    <th>clone()</th>
    <td>현재 HashMap을 복제하여 반환</td>
  </tr>
<table>

``` java
map.clear();
newmap = (HashMap)map.clone();
``` 

**▷ Queue**
- PriorityQueue : 우선순위 큐(넣은 순서가 아닌 값의 순서대로 출력됨)
``` java 
PriorityQueue<Integer> q = new PriorityQueue<Integer>();
PriorityQueue<Integer> q = new PriorityQueue<Integer>(Collections.reverseOrder()); // 역순 출력
```
- Queue 조작
``` java 
Queue<Integer> queue = new LinkedList<>();
queue.offer(1); // 값 넣기 
queue.add(1); // 값 넣기 (offer와 달리 큐가 꽉 차서 추가할 수 없는 경우에는 에러가 출력)
queue.poll(); // 값 빼기
queue.remove(); // 다음에 출력될 값을 지움
queue.peek(); // 다음에 출력될 값을 확인
queue.element(); // 다음에 출력될 값을 확인 (peek과 달리 Queue에서 다 뽑아내거나 Queue가 비어있으면 에러가 출력)
```