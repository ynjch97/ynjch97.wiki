<h6>* 실습 파일을 Vue.js 폴더에 담아 커밋함</h6>

***

**▷ 컴포넌트 시스템**
- 작고 독립적이며 재사용할 수 있는 컴포넌트로 구성된 대규모 애플리케이션을 구축할 수 있게 해주는 추상적 개념
- 거의 모든 유형의 애플리케이션 인터페이스를 컴포넌트 트리로 추상화할 수 있음
- Vue에서 컴포넌트는 미리 정의된 옵션을 가진 Vue 인스턴스

**▷ 컴포넌트 등록 후 추가하기**
- 컴포넌트 등록
``` javascript 
// todo-item 이름을 가진 컴포넌트를 정의합니다
Vue.component('todo-item', {
  template: '<li>할일 항목 하나입니다.</li>'
})

var app = new Vue(...)
```
- 다른 컴포넌트의 템플릿에서 추가
``` html 
<ol>
  <!-- todo-item 컴포넌트의 인스턴스 만들기 -->
  <todo-item></todo-item>
</ol>
```
![](https://github.com/ynjch97/YNJCH_WIKI/blob/master/resultImg/Vue_0819.gif?raw=true)
![](https://github.com/ynjch97/YNJCH_WIKI/blob/master/resultImg/Vue_0820.gif?raw=true)

**▷ 이벤트 핸들링 - 이벤트 청취**
- v-on 디렉티브를 사용하여 DOM 이벤트를 듣고 트리거 될 때 JavaScript를 실행할 수 있음
- JavaScript를 속성 값으로 바로 가질 수 있음
``` javascript 
var example1 = new Vue({
	el: '#example-1',
	data: {
		counter: 0
	}
})
```
``` html 
<div id="example-1">
	<button v-on:click="counter += 1">Add 1</button>
	<p>위 버튼을 클릭한 횟수는 {{ counter }} 번 입니다.</p>
</div>
```

**▷ 메소드 이벤트 핸들러**
- v-on은 호출하고자 하는 메소드의 이름을 받을 수 있음
``` html 
<div id="example-2">
	<!-- `greet`는 메소드 이름으로 아래에 정의되어 있습니다 -->
	<button v-on:click="greet">Greet</button>
</div>
``` 
``` javascript 
var example2 = new Vue({
	el: '#example-2',
	data: {
		name: 'Vue.js'
	},
	// 메소드는 `methods` 객체 안에 정의합니다
	methods: {
		greet: function (event) {
			// 메소드 안에서 사용하는 `this` 는 Vue 인스턴스를 가리킵니다
			alert('Hello ' + this.name + '!')
			// `event` 는 네이티브 DOM 이벤트입니다
			if (event) {
				alert(event.target.tagName)
			}
		}
	}
})

// 또한 JavaScript를 이용해서 메소드를 호출할 수 있습니다.
example2.greet() // => 'Hello Vue.js!'
```
![](https://github.com/ynjch97/YNJCH_WIKI/blob/master/resultImg/Vue_0821-1.gif?raw=true)
![](https://github.com/ynjch97/YNJCH_WIKI/blob/master/resultImg/Vue_0821-2.gif?raw=true)