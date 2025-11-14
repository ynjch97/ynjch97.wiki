**▷ 정규식을 이용한 입력 방지**
- [] 로 감싸는데 [^] 처럼 사용하면 해당 문자를 제외한다는 뜻이 됨
- \ 뒤에 특수 문자 입력하여 정규식 문자열을 만든다.
``` javascript
var inputTxt = /[\{\};|~!^\┼<>\#$\'\"\\]/gi;
$("body").on("keyup", 'input:not([type="password"]):not(".noChk"), textarea:not(".noChk")', function(){
	var txtVal = $(this).val();
	if(inputTxt.test(txtVal)){ // 특수문자가 포함되면 ""으로 replace
		$(this).val(txtVal.replace(inputTxt,""));
	}
});
```
``` javascript
var numTxt = /[^0-9]+/;
$("body").on("keyup", 'input.number', function(){
	var txtVal = $(this).val();
	if(numTxt.test(txtVal)){ // 숫자를 제외한 모든 문자 replace
		$(this).val(txtVal.replace(numExcept,""));
	}
});
```

**▷ event.stopPropagation(), event.preventDefault()**
- event.stopPropagation()
  : 부모 객체의 onclick 이벤트와 자식 객체의 onclick 이벤트가 있을 시<br>
    자식 객체 클릭 이벤트만 실행되고 부모로 전파되지 않도록 함<br>
- event.preventDefault ()
  : a 태그의 경우 href 의 이벤트와 onclick 이벤트가 있을 시<br>
    클릭 이벤트만 실행되고 그 외의 것은 실행되지 않도록 함<br><br>

**▷ Formdata 메소드**
- append(key, value) : 데이터 키와 값을 추가
- delete(key) : 추가된 데이터 삭제
- has(key) : 특정 값을 가지고 있는지 확인
- entries() : 현재 가지고 있는 데이터의 값을 배열로 반환
- values() : 가지고 있는 값을 모두 반환
- get(key) : 키와 매핑된 값 반환
- set(key, value) : 데이터의 값을 설정, 설정된 값을 변경
``` javascript
// infoForm 의 input 중 testVal 클래스를 가진 것만 콤마(,)를 '&#44;' 로 변환
var formData = new FormData($('#infoForm')[0]);
var valStr = "";
var keyStr = "";
for(var keys of formData.keys()) {
	keyStr = String(keys);
	var valArray = formData.getAll(keyStr);
	if (formData.has(keyStr)){ // formData 에 있는 값 중에
		if ($("input[name='" + keyStr + "']").first().hasClass("testVal")) { // testVal 클래스를 가진 경우
			$.each(valArray, function(i, v) {
				valStr = v.replace(/,/g, '&#44;')
				valArray.splice(i, 1, valStr);
			});
			formData.set(keyStr, valArray);
		}
	}
}
```

**▷ Enter 키를 이용한 검색**
- form 안에 text 타입 input 박스가 하나만 존재할 경우 (hidden제외) input 박스에서 Enter 를 치면 자동으로 form submit이 됨
- input 박스에서 엔터 눌렀을 때 검색이 동작하게 하려면 다음과 같이 설정<br>
``` html
<input type="text" onkeypress="if( event.keyCode==13 ){searchList();}" />
```
- 다음과 같이 JQuery 를 이용하는 방법도 있음<br>
``` javascript
$("#searchKeyword").keyup(function(e){if(e.keyCode == 13)  searchList(); });
```

**▷ &lt;form&gt; 태그로 검색 실행**
- &lt;form&gt; 태그 내에 hidden 속성으로 넣은 input 값을 넘길 때 
``` html
<form id="frm" name="frm">
	<input type="hidden" id="type" name="type" value="0"> (...생략)
```
- 다음과 같이 스크립트를 작성하여 재활용 가능
``` javascript
function goDetail(){
	$("#frm").attr({action:'${pageContext.request.contextPath}/common/memberDetail.do', method:'post'});
	$("#frm").submit();
}
```

**▷ onload 와 ready**
- window.onload : 페이지가 모두 로드된 시점에 한 페이지 당 하나만 적용됨
``` javascript 
window.onload = function () {
}
```
- $(document).ready() : DOM이 모두 로드된 시점에 중복 사용해도 순서대로 모두 실행
``` javascript 
$(document).ready(function(){ // 생략하여 $().ready(function(){ 또는 $(function(){ 로 사용 가능
});
```

**▷ 옵셔널 체이닝(Optional Chaining)**
- Optional chaining은 ?. operator와 함께 사용함
- '?'를 붙여 그 속성이 존재하는 경우에만 chaining을 계속하고 존재하지 않으면 undefined 리턴
- object의 prop뿐만 아니고 배열, 함수에도 적용 가능
- obj?.prop / obj?.[expr] / arr?.[index] / func?.(args)
``` javascript 
const person = {
	name: 'Alice',
	job: {
		companyName: 'abc',
		title: 'developer'
	}
};

console.log(person.job.companyName); // 'abc'
console.log(person.pet.name); // error
console.log(person.pet?.name); // undefined
```
- 참고 [https://ko.javascript.info/optional-chaining](https://ko.javascript.info/optional-chaining)
- 참고 [https://im-developer.tistory.com/191](https://im-developer.tistory.com/191)