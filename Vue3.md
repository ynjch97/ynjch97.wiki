# 1. Vue Lifecycle
- https://vuejs.org/guide/essentials/lifecycle.html
<img src="https://velog.velcdn.com/images/ynjch97/post/564e7816-4b5a-4233-96d6-4420c3dd2c0a/image.png" style="width:50%; height:50%;" />
> 각 Vue 구성 요소 Instance는 생성될 때 일련의 초기화 단계를 거치게 된다. 예를 들어, 데이터 관찰(Create)을 설정하고 템플릿을 컴파일하고 DOM에 인스턴스를 마운트(Mount)하고 데이터가 변경될 때 DOM을 업데이트(Update)해야 한다. 그 과정에서 Lifecycle Hooks 이라는 기능도 실행하여 사용자가 특정 단계에서 자신의 코드를 추가할 수 있는 기회를 제공한다.

## 1-1. Vue Instance
- 모든 Vue.js 앱은 Vue를 사용하여 루트 Vue 인스턴스를 생성하여 부트스트랩 됨
- Instance는 Vue.js 로 화면을 개발하기 위해 꼭 생성해야 하는 필수 단위
- `new Vue({...})` 로 선언하여 만들어진 객체를 Vue 인스턴스라고 함
```vue
<script>
new Vue({
  // instance 생성
  // instance option properties
});
</script>
```

## 1-2. Composition API
- https://sungjaecloud.tistory.com/346
> 컴포지션(Composition) API는 컴포넌트 내에서 사용하는 특정 기능을 갖는 코드를 유연하게 구성하여 사용할 수 있도록 Vue3 버전에 추가된 함수 기반의 API이다. 컴포넌트 API가 생긴 이유는 Vue는 프로젝트 규모가 커질수록 관리하기 힘든 단점과 컴포넌트의 계층구조가 복잡할수록 코드에 대한 추적 및 관리가 힘든 점을 보안하기 위해 등장하게 되었다.

## 1-3. 액세스할 수 있는 옵션
- `beforeCreate` 및 `created`(setup() 메서드 자체로 대체됨)를 제외하고 설정 메소드에서 액세스할 수 있는 옵션 API Lifecycle Hooks 중 9개
  - `onBeforeMount` : mounting이 시작되기 전에 호출
  - `onMounted` : 컴포넌트가 mount될 때 호출
  - `onBeforeUpdate` : 반응형 데이터가 변경될 때와 re-render되기 전에 호출
  - `onUpdated` : re-render된 후에 호출
  - `onBeforeUnmount` : Vue 인스턴스가 파괴(삭제)되기 전에 호출
  - `onUnmounted` : 인스턴스가 파괴(삭제)된 후 호출됨
  - `onActivated` : 보관된 구성 요소가 활성화되면 호출
  - `onDeactivated` : 보관된 구성 요소가 비활성화되면 호출
  - `onErrorCaptured` : 하위 구성 요소에서 오류가 캡처되면 호출

## 1-4. 업데이트된 항목
- Vue 2 코드를 Vue 3 Lifecycle Hooks 로 업데이트된 항목
  - `beforeCreate` -> use setup()
  - `created` -> use setup()
  - `beforeMount` -> onBeforeMount
  - `mounted` -> onMounted
  - `beforeUpdate` -> onBeforeUpdate
  - `updated` -> onUpdated
  - `beforeDestroy` -> onBeforeUnmount
  - `destroyed` -> onUnmounted
  - `errorCaptured` -> onErrorCaptured

<!-- ===================================================================================================================== -->

# 2. Vue Component
- `props`, `watch` 가 많아지면 유지보수가 어려움 > [대용량 데이터의 처리 방법과 성능 최적화 방법 (Vue.js Performance)](https://kdydesign.github.io/2019/04/10/vuejs-performance/)

## 2-1. props
- `props` 가 많다는 것은 이미 부모 컴포넌트(Parent Component)에서 많은 속성을 전달하고 있다는 것
- `props` 는 해당 컴포넌트에서 직접적으로 변경 불가능 > 이미 넘어온 `props` 를 변경하려면 바인딩 되어있는 `props` 를 data 에 재 바인딩해야 하는 경우가 많음
  - `watch` 와 같은 감시자와 상위 컴포넌트로 이벤트를 전달하는 `$emit` 이 많아짐

## 2-1. watch
- `watch` 가 많다는 것은 이미 해당 컴포넌트에서 반강제적으로 반응적인 모델이 필요하다는 것
- `watch` 가 많아지게 되면 해당 컴포넌트를 다른 곳에 바인딩하였을 때 의도치 않은 동작을 야기할 수 있음
- 특히나 Vue.js 의 반응적 모델은 Application 의 성능에 직접적인 연관 > `watch` 최소화

<!-- ===================================================================================================================== -->

# 3. v-form, v-input

## 3-1. Request 차단
- 유효하지 않은 값을 Submit 하면 제출 버튼이 비활성화 되는 등, 잘못된 형태의 Request를 보내지 않게 차단해야 함
  - value 값이 변경되면(@change) 처리하는 방식이 존재하나, 사용자가 focus out 해야만 change 상태가 인식된다는 문제점 有
- 유효성을 체크를 모두 통과해야 Submit : `v-form` 에 `ref="form"` 기재
- `:rules` : 가져올 규칙명을 입력
```vue
<v-form ref="form" @submit.prevent="login">
  <v-text-field
    :rules="emailRule"
  />
</v-form>

<script lang="ts">
data: () => ({
  email: "",
  password: "",
  passwordShow: false,
  autoLoginCheckBox: false,
  emailRule: [
    (v) => !!v || "이메일을 입력해주세요.",
    (v) => {
      const replaceV = v.replace(/(\s*)/g, "");
      const pattern =
        /^[0-9a-zA-Z]([-_.]?[0-9a-zA-Z])*@[0-9a-zA-Z]([-_.]?[0-9a-zA-Z])*.[a-zA-Z]{2,3}$/;
      return pattern.test(replaceV) || "이메일 형식으로 입력해주세요";
    },
  ],
  passwordRule: [
    (v) => !!v || "비밀번호를 입력해주세요.",
    (v) => {
      const replaceV = v.replace(/(\s*)/g, "");
      return replaceV.length >= 8 || "8자리 이상 입력해주세요.";
    },
  ],
});
</script>
```
- Submit 시에는 `this.$refs.form.validate()` 로 유효성 체크 결과 확인 가능
```vue
<script>
methods:{
    async login(){
      const validate = this.$refs.form.validate()
      if (validate){
        const email = this.email.replace(/(\s*)/g, '')
        const password = this.password.replace(/(\s*)/g, '')
        await this.$store.dispatch('LOGIN', { email, password, saveLogin:this.autoLoginCheckBox })
      }
    }
  }
</script>
```

## 3-2. Quasar 유효성 체크
- q-form 에 ref 값 지정
  - `:rules="[user_pw_rules]"` : script 에서 처리할 함수 user_pw_rules 기재
``` vue
<q-form ref="loginForm" class="q-gutter-md">
    <q-input square filled clearable v-model="user_id" :rules="[user_id_rules]" type="text" label="ID" />
    <q-input square filled clearable v-model="user_pw" :rules="[user_pw_rules]" type="password" label="password" />
</q-form>
```

### 3-2-1. rules
- 유효성 체크에 위반되는 경우, 빨간 테두리가 생기면서 하단에 에러 문구가 출력되는 것이 디폴트 동작
- boolean 함수/변수들을 넣을 수 있으나, async-await(Promise)는 넣을 수 없음
- 아래와 같이 rules 에 바로 유효성 체크 로직을 추가할 수 있음
``` vue
:rules="[val => val.length <= item.maxLength || `${item.maxLength}자를 초과했습니다.`]"

:rules="[val => !getNotNullYn(val, item) || '필수로 입력되어야 합니다.'
    , val => { let textLength = getTextLength(val);
          return textLength <= item.maxLength || `${item.maxLength}자를 초과했습니다.`} ]"
```

### 3-2-2. 실제 활용한 소스
``` vue
<q-form ref="updateForm">
    <q-input
			v-if="item.type === 'text'"
			type="text"
			:rules="[val => !getNotNullYn(val, item) || '필수로 입력되어야 합니다.'
					    , val => { let textLength = getTextLength(val);
							return textLength <= item.maxLength || `${item.maxLength}자를 초과했습니다.`} ]"
			v-model="item.data"
		/>
		<q-input
			v-if="item.type === 'number'"
			type="number"
			:rules="item.maxLength && [val => val.length <= item.maxLength || `${item.maxLength}자를 초과했습니다.`]"
			v-model="item.data"
		/>
    <q-btn label="추가" @click="updateInfo('1', clickedRow)" />
</q-form>

<script setup>
const updateForm = ref(null); // 입력/수정 폼


const updateInfo = async (type, updatedRow) => {
	const valid = await updateForm.value.validate(); // 유효성 검사 결과를 담음

	if (!valid) {
		$q.notify({ color: 'negative', message: '유효한 값이 아닙니다.' });
		return;
	}

	const bmigHeaders = new Headers();
	bmigHeaders.append('Content-Type', 'application/x-www-form-urlencoded');

  // 중략 (Submit 하는 과정)
};
</script>
```

<!-- ===================================================================================================================== -->

# 4. Vue Event

## 4-1. Vue Event
- [Vue.js의 이벤트 사용 방법 정리](https://ux.stories.pe.kr/119)

| 이벤트명  | 설명                                             |
| --------- | ------------------------------------------------ |
| click     | 마우스를 클릭했을 때 실행함                      |
| dblclick  | 마우스를 더블 클릭했을 때 실행함                 |
| mouseover | 마우스의 포인트가 요소 위로 올라왔을 때 실행함   |
| mouseout  | 마우스의 포인트가 요소 밖으로 벗어났을 때 실행함 |
| mousemove | 마우스의 포인트가 이동했을 때 실행함             |
| mousedown | 마우스의 버튼을 눌렀을 때 실행함                 |
| mouseup   | 마우스의 버튼을 놓았을 때 실행함                 |
| keydown   | 키보드의 키를 눌렀을 때 실행함                   |
| keyup     | 키보드의 키를 놓았을 때 실행함                   |
| keypress  | 키보드의 키를 눌렀다가 놓았을 때 실행함          |
| change    | 요소가 변경될 때 실행함                          |
| submit    | Form 이 제출될 때 실행함                        |
| reset     | Form 이 재설정될 때 실행함                      |
| select    | select 의 값이 선택되었을 때 실행함             |
| focus     | 태그에 포커스가 있을 때 실행함                   |
| blur      | 태그에 포커스를 잃었을 때 실행함                 |

## 4-2. Event 여러 개 사용
- Event 여러 개 사용 시 대괄호 안에서 콤마로 구분
```vue
<template>
  <div>
    <button @click="[method1(), method2()]">클릭 버튼</button>
  </div>
</template>
```

<!-- ===================================================================================================================== -->

# 5. Axios
- https://axios-http.com/kr/docs/intro
- node.js와 브라우저를 위한 Promise 기반 HTTP 클라이언트
- 동일한 코드베이스로 브라우저와 node.js에서 실행할 수 있음
  - 서버 사이드에서는 네이티브 node.js의 http 모듈을 사용, 클라이언트(브라우저)에서는 XMLHttpRequests를 사용
  
## 5-1. 특징
- 브라우저를 위해 XMLHttpRequests 생성
- node.js를 위해 http 요청 생성
- Promise API를 지원
- 요청 및 응답 인터셉트
- 요청 및 응답 데이터 변환
- 요청 취소
- JSON 데이터 자동 변환
- XSRF를 막기위한 클라이언트 사이드 지원

<!-- ===================================================================================================================== -->

# 6. 배열과 객체 

## 6-1. 객체 배열에서 특정 원소 찾기
- Javascript > `findIndex()`, `find()` ([참고자료 바로가기](https://velog.io/@rkio/Javascript-%EA%B0%9D%EC%B2%B4-%EB%B0%B0%EC%97%B4%EC%97%90%EC%84%9C-%ED%8A%B9%EC%A0%95-%EA%B0%92%EC%9D%84-%EA%B0%80%EC%A7%80%EB%8A%94-%EC%9B%90%EC%86%8C-%EC%B0%BE%EA%B8%B0))
- 객체의 속성값 가져오기 
  - String 으로 : `item['bmigEnginePkey']`
  - `item.bmigEnginePkey`
``` javascript
	if (res.status === 200) {
		res = await res.json();
		
		console.log(res.rows);
		console.log(res.rows[0]['bmigEnginePkey']);
		console.log(res.rows.findIndex((item) => item['bmigEnginePkey'] === 73));
		console.log(res.rows.findIndex((item) => item.bmigEnginePkey === 73));
	}
```