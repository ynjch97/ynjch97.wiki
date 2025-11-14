# 1. 함수

## 1-1. 함수 정의
- 정의된 함수 확인
``` sql
SHOW CREATE FUNCTION [함수명];
```
- 함수 정의하기
``` sql
CREATE FUNCTION FN_YNJCH ( param1 VARCHAR(20), param2 VARCHAR(20) )
RETURNS VARCHAR(20) CHARSET utf8
	READS SQL DATA
    DETERMINISTIC
RETURN (
	SELECT   CODE_NM  
    FROM     COMMON_CODE
    WHERE    CODE_NUM = param1
		AND  CODE_GRP = param2
);
```

## 1-2. RANK 함수

- 순위는 중복 가능
``` sql
RANK() OVER (ORDER BY USR_SCORE DESC) AS SCORE_RANK
```

## 1-3. CAST (param AS type)

- Mysql 형변환 함수
  - binary
  - char
  - signed (부호있는 숫자)
  - date
  - date time
  - time
  - unsigned (부호없는 숫자)

## 1-4. COUNT(1) OVER() AS TOTAL_CNT

- 한번의 쿼리로 레코드 개수까지 얻어오고 싶을 때 SELECT 문 안에 함께 사용
- 아래 방법으로 사용하는 것이 더 빠름
``` sql
(SELECT COUNT(*) FROM TABLE_A) AS TOTAL_CNT
```

## 1-5. SUBSTR("문자열", n, m)

- n 번째부터 m 개의 문자를 추출

## 1-6. 시간/날짜 더하고 빼기

- SECOND, MINUTE, HOUR, DAY, MONTH, YEAR
- 빼려면 INTERVAL -1 YEAR
``` sql
SELECT DATE_ADD(NOW(), INTERVAL 1 SECOND);
```

# 2. INSERT문 관련

## 2-1. INSERT INTO SELECT 문

- 조회 결과 Insert 쿼리
``` sql
INSERT INTO 
	table2 (column1, column2, column3, ...)
SELECT 
	column1, column2, column3, ...
FROM 
	table1
WHERE
	condition;
```

## 2-2. INSERT 중복 키 관리

- INSERT IGNORE
  - 중복 키 에러가 발생했을 때 INSERT 구문 자체는 오류가 발생하지 않고, 대신 ’0 row affected’가 출력됨
  - 기존 레코드가 남아 있음
  - 기존 레코드의 AUTO_INCREMENT 값은 변하지 않음
``` sql
INSERT IGNORE INTO [테이블명] VALUES ([컬럼값1], [컬럼값2]);
-- PRIMARY KEY 설정된 값이 중복되면 무시됨
```
- ON DUPLICATE KEY UPDATE
  - 중복 키 오류 발생 시, 사용자가 UPDATE 될 값을 지정할 수 있음
  - INSERT IGNORE 의 장점 포함
``` sql
INSERT INTO [테이블명] VALUES ([컬럼값1], [컬럼값2])
ON DUPLICATE KEY UPDATE [컬럼명1] = VALUES([컬럼값1]);
```
``` sql
INSERT INTO [테이블명] VALUES ([컬럼값1], [컬럼값2], 1)
ON DUPLICATE KEY UPDATE [컬럼명3] = [컬럼명3] + 1;
-- 중복 INSERT 를 얼마나 실행했는지 count 할 수 있음
```

# 3. SELECT 관련

## 3-1. WHERE 절 관련

### 3-1-1. NOT IN, NOT EXISTS

- NOT IN
  - b 테이블을 먼저 접근
  - b.key를 IN 리스트에 나열 후 a.key에 공급
  - b 테이블: '공급자 역할'
``` sql
SELECT * FROM a WHERE a.key NOT IN ( SELECT b.key FROM b )
```
- NOT EXISTS
  - a 테이블을 먼저 접근
  - 구해진 a의 row들을 NOT EXISTS절의 b 테이블에서 필터링
  - b 테이블: '확인자 역할'
``` sql
SELECT * FROM a WHERE NOT EXISTS ( SELECT * FROM b WHERE a.key = b.key )
```
- NOT IN 은 조건 수행 시 조건에 맞지 않으면서 null 값이면 SELECT 하지 않음
  - INFULL 과 같은 처리를 해주어야 원하는 결과를 얻을 수 있음
- EXISTS 의 반환값은 True/False

## 3-2. WITH RECURSIVE 구문

- 재귀 쿼리
- 미리 정의한 쿼리를 한번 작성하여 2번이상 사용하게 되는 경우 가독성을 높힐 수 있고 실제로 실행 결과를 갖고 있어 퍼포먼스도 높아짐
``` sql
with recursive 뷰명 as(
    초기 SQL
    union all(or union)
    반복할 SQL(+반복을 멈출 where절 포함)
)select * from 뷰명;
```
``` sql
-- 1개의 컬럼으로 10개의 레코드를 1~10형태로 출력하기
with recursive VIEWNAME as(
    select 1 as num
    union all
    select num+1 from VIEWNAME where num < 10
)select * from VIEWNAME;
```

# 4. 쿼리 튜닝

## 4-1. SQL QUERY 작성 시

### 4-1-1. WHERE 조건

- 인덱스 컬럼을 WHERE 절에 모두 사용하도록 함
   - 인덱스 컬럼이 3개인데, WHERE 절에서 하나라도 사용하지 않으면 FULL SCAN을 하게 됨
- OR 연산자 보다 AND 연산자 사용
   - OR 연산자보다 UNION ALL을 쓰는 것이 더 효과적
``` sql
/* OR 사용 */
SELECT *
FROM USER
WHERE USER_ID = ‘sql’
OR USER_ID = ‘query’;
/* UNION ALL 사용 */
SELECT *
FROM USER
WHERE USER_ID = ‘sql’
UNION ALL
SELECT *
FROM USER
WHERE USER_ID = ‘query’;
```
- LIKE, NOT IN, IS NOT NULL, NOT NULL 보다 등호(=) 사용이 효율적
   - IN, NOT IN 보다 EXISTS, NOT EXISTS 사용이 효율적
``` sql
SELECT * 
FROM USER
WHERE USER_ID LIKE ‘abc%’;
```
- 컬럼을 변형하여 사용하는 것을 지양
   - 해당 컬럼에 대해 기존에 생성된 인덱스를 사용할 수 없게 됨
``` sql
SELECT * 
FROM USER
WHERE SUBSTR(USER_ID, 1, 3) = ‘abc’;
```
- ‘USER_ID’가 UNIQUE 인덱스일 경우, LIKE를 사용하면 INDEX ROWID SCAN을 하지만 컬럼을 변형하면 FULL SCAN을 하게 됨

### 4-1-2. GROUP BY

- GROUP BY 사용 시, HAVING 보다는 WHERE 절을 사용
- WHERE 절 실행 후 HAVING 조건이 필터링 됨
- DISTINCT 사용 지양

## 4-2. 인덱스 설정

### 4-2-1. B-TREE 인덱스

- UNIQUE, Non UNIQUE, Function Based, Descending, Compisite(결합)
- 결합 인덱스 : 인덱스 생성 시 두 개 이상의 컬럼을 합쳐서 인덱스를 만드는 것
- UNIQUE 인덱스 : 중복된 값을 허용하지 않도록 설정하는 인덱스
   - 해당 컬럼에 이미 중복된 값이 존재하면 생성 불가
   - 여러 컬럼을 조합하여 생성할 경우, 모든 컬럼의 조합이 중복되지 않으면 생성 가능
``` sql
/* UNIQUE 인덱스 생성 */
CREATE UNIQUE INDEX index_name ON table_name (column_name1, column_name2, …);
/* 인덱스 삭제 */
DROP INDEX index_name;
/* 인덱스 확인 */
SHOW INDEX FROM table_name;
``` 

### 4-2-2. BITMAP 인덱스

- 데이터 값의 종류가 많고 동일 데이터가 적을 때 사용
- 인덱스 컬럼 개수만큼 맵이 만들어지는데, 데이터 추가 시 맵을 전부 수정해야 함
- 데이터 변경이 안되는 테이블, 값의 종류가 적은 컬럼에 생성