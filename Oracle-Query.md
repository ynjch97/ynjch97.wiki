# 1. Oracle Hint
- `/*+ [힌트명] */` 이와 같이 사용
- 여러 개의 힌트를 나열할 수 있으며 힌트 사이는 SPACE(공백)로 구분
- 괄호 안의 테이블은 ALIAS(별칭)로 정의하며, 괄호 사이에는 쉼표로 구분
- 예: `/*+ LEADING(A,B) USE_HASH(A,B) */`

## 1-1. 최적화 Hint
- `/*+ ALL_LOWS */` : 전체 처리속도 최적화
- `/*+ FIRST_ROWS(N) */` : 최초 N건 응답속도 최적화

## 1-2. 엑세스 방식에 따른 Hint
- `/*+ FULL */` : 인덱스를 타지 않고 바로 테이블 Full Scan 접근
- `/*+ INDEX */` : 인덱스를 타도록 함
- `/*+ INDEX_DESC */` : 인덱스를 역순으로(ORDER BY DESC) 타도록 함 (시간 순서가 최근인 것 또는 MAX값 구할 때 사용)
- `/*+ INDEX_FFS */` : INDEX FAST FULL SCAN
- `/*+ INDEX_SS */` : INDEX SKIP SCAN
- `/*+ INDEX_RS */` : INDEX RANGE SCAN

## 1-3. 조인 순서에 따른 Hint
- `/*+ ORDERED */` : FROM절에 나열된 테이블 순서대로 조인
- `/*+ LEADING */` : 힌트절에 열거한 테이블 순서대로 조인 (`/*+ LEADING(A B C) */` : A B C 순서대로 조인)
- `/*+ SWAP_JOIN_INPUTS */` : 해시조인의 경우, BUILD INPUT를 명시적으로 선택 ( `/*+ SWAP_JOIN_INPUTS(A) */`, BUILD INPUT과 PROBE에 대한 순서를 정할 수 있음)

## 1-4. 조인 방식에 따른 Hint
- `/*+ USE_NL */` : NL(NESTED LOOP - 중첩루프)방식 JOIN 유도
- `/*+ USE_MERGE */` : SORT MERGE JOIN 유도
- `/*+ USE_HASH */` : HASH JOIN 유도
- `/*+ NL_SJ */` : NL SEMI JOIN 유도
- `/*+ MERGE_SJ */` : SORT MERGE SEMI JOIN 유도
- `/*+ HASH_SJ */` : HASH SEMI JOIN 유도

## 1-5. 쿼리 변환 Hint
- `/*+ MEERGE */` : 뷰 머징 유도
- `/*+ NO_MERGE */` : 뷰 머징 방지
- `/*+ PUSH_PRED */` : 조인조건 PUSHDOWN 유도
- `/*+ NO_PUSH_PRED */` : 조인조건 PUSHDOWN 방지
- `/*+ USE_CONCAT */` : OR 또는 IN-LIST조건을 OR-EXPANSION으로 유도
- `/*+ NO_EXPAND */` : OR 또는 IN-LIST 조건에 대한 OR-EXPANSION방지

## 1-6. 병렬 처리 Hint
- `/*+ PARALLEL */` : 테이블 스캔, DML 병렬 방식으로 처리할 때 사용 (단일 대형 테이블 접근 시 사용, `/*+ PARALLEL(T1 4)*/`)
- `/*+ PARALLEL_INDEX */` : 인덱스 스캔을 병렬 방식으로 처리하도록 유도
- `/*+ PQ_DISTRIBUTE */` : 병렬 수행 시 데이터 분배 방식 결정 (`PQ_DISTRIBUTE(T1 HASH(--BUILD INPUT) HASH(--PROBE TABLE))`)

## 1-7. 서브쿼리 팩토링 Hint
- `/*+ MATERIALIZE */` : WITH문으로 정의한 집합을 물리적으로 생성하도록 유도 
- `/*+ INLINE */` : WITH문으로 정의한 집합을 물리적으로 생성하지않고 INLINE 처리하도록 유도
``` sql
WITH /*+ MATERIALIZE */ T AS (SELECT ...)
WITH /*+ INLINE */ T AS (SELECT ...)
```

## 1-8. 서브쿼리 Hint
- `/*+ UNNEST */` : FILTER 동작 방식이 아닌 조인 동작 방식으로 처리하려면, 서브쿼리 UNNESTING 유도
- `/*+ NO_UNNEST */` : 서브쿼리를 FILTER 동작 방식으로 처리하려면, 서브쿼리 UNNESTING 방지
- `/*+ NL_SJ */` : EXISTS or IN 조건 사용 시 서브쿼리에 UNNEST와 함께 사용하면, NESTED LOOPS SEMI JOIN 처리됨
- `/*+ HASH_SJ */` : EXISTS or IN 조건 사용 시 서브쿼리에 UNNEST와 함께 사용하면, HASH SEMI JOIN 처리됨 (`/*+ UNNEST HASH_AJ */`)
- `/*+ NL_AJ */` : NOT EXISTS or NOT IN 조건 사용 시 서브쿼리에 UNNEST와 함께 사용하면, NESTED LOOPS ANTI JOIN 처리됨
- `/*+ HASH_AJ */` : NOT EXISTS or NOT IN 조건 사용 시 서브쿼리에 UNNEST와 함께 사용하면, HASH ANTI JOIN 처리됨
- `/*+ ORDERED */` : FROM 절에 나열된 순서대로 조인, 서브쿼리가 존재한다면 서브쿼리가 가장 먼저 수행
- `/*+ QB_NAME */` : QUERY BLOCK의 이름을 지정
- `/*+ SWAP_JOIN_INPUTS */` : HASH JOIN 시 조인 순서 변경 가능 (명시된 테이블이 BUILD 테이블이 됨)
- `/*+ NO_SWAP_JOIN_INPUTS */` : HASH JOIN시 조인 순서가 바뀌는 경우, 이를 강제적으로 변경되지 못하도록 제어
- `/*+ PUSH_SUBQ */` : 서브쿼리 먼저 수행하도록 제어 (FILTER로 수행됨)
``` sql
-- 서브쿼리부터 수행하도록 실행계획 제어
-- 변경되는 것을 막으려면 NO_SWAP_JOIN_INPUTS 사용
SELECT COL1, COL2, COL3
FROM TBL_T1 T1
WHERE COL1 >= :B1
AND EXISTS (
        SELECT /*+ UNNEST HASH_SJ SWAP_JOIN_INPUTS(T2)*/ 1 
        FROM TBL_T2 T2 
        WHERE T2.COL1 = T1.COL1
    )
;
```

## 1-9. INSERT, UPDATE, DELETE Hint
- `/*+ APPNED */` : INSERT 속도 향상
- `/*+ ENABLE_PARALLEL_DML PARALLEL(32) */` : UPDATE, DELETE 속도 향상