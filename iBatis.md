# 1. iBatis

## 1-1. 동적 쿼리 지원 태그
- &lt;isNull&gt; : null인지 체크
- &lt;isNotNull&gt; : null이 아닌지 체크
- &lt;isEqual&gt; : 같은지 체크
- &lt;isNotEqual&gt; : 같지 않은지 체크
- &lt;isEmpty&gt; : null 이거나 empty("" or size()<1) 인지 체크
- &lt;isNotEmpty&gt; : null 아니거나 empty("" or size()<1) 아닌지 체크
- &lt;isGreaterThan&gt; : 큰지 체크 (>)
- &lt;isGreaterEqual&gt; : 크거나 같은지 체크 (>=)
- &lt;isLessThan&gt; : 작은지 체크  (<)
- &lt;isLessEqual&gt; : 작거나 같은지 체크 (<=)

### 1-1-1. 속성
- prepend : statement에 붙을 오버라이딩 가능한 SQL부분(옵션)
  - prepend="AND" 또는 prepend="OR" : AND 나 OR 생략할 수 있음
- property : 비교되는 프로퍼티(필수)
- compareProperty : 비교되는 다른 프로퍼티(필수 또는 compareValue)
- compareValue : 비교되는 값(필수 또는 compareProperty)
``` xml
<isNotEmpty property="memberName">
     <isEqual property="memberName" compareValue="홍길동">
          AND memberName = '홍길동'
     </isEqual>
     <isNotEqual property="memberName" compareValue="홍길동">
          AND memberName = #memberName#
     </isNotEqual>
</isNotEmpty>
```
``` xml
<isNotNull prepend="AND" property="firstName">
 (    ACC_FIRST_NAME = #firstName#
<isNotNull prepend="OR" property="lastName">
       ACC_LAST_NAME = #lastName#
</isNotNull>
)
</isNotNull>
```
``` xml
<isNotNull prepend="AND" property="emailAddress">
       ACC_EMAIL like #emailAddress#
</isNotNull>

<isGreaterThan prepend="AND" property="id" compareValue="0">
       where ACC_ID = #id#
</isGreaterThan>
```

# 2. MyBatis

