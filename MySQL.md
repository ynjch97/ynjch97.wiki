# 1. MySQL 8.0.28 설치
- https://downloads.mysql.com/archives/installer/ > `mysql-installer-community-8.0.28.0.msi`
- 실행하여 기본 설정으로 `MySQL Server`, `MySQL Workbench` 설치
- 환경 변수 설정 > 시스템 변수 > `Path` : `C:\Program Files\MySQL\MySQL Server 8.0\bin`

## 1-1. MySQL Server
- 아래 기재된 내용만 설정 후 Next 버튼 클릭
- Type and Networking
  - Config Type : Development Computer
  - Connectivity : 기본 포트 3306
- Authentication Method
  - RECOMMENDED 설정으로 체크
- Accounts and Roles
  - root 계정(최상위 권한 계정)의 패스워드 설정 -> 1111
- Window Service
  - Window Service Name : MySQL
  - Start the MySQL Server at System Startup 항목 체크 (OS 부팅 후 자동으로 MySQL이 재시작하도록)
- MySQL Workbench 에서 접속 테스트

## 1-2. cmd 창에서 접속
- 사전에 환경 변수 설정 필요
  - 시스템 변수 > `Path` : `C:\Program Files\MySQL\MySQL Server 8.0\bin`
``` bash
C:\Users\ynjch> mysql -u root --port 3306 -p
Enter password: 
```

# 2. MySQL Workbench

## 2-1. Public key retrieval is not allowed 오류
- Mysql 8.0 버전이라면 아래 옵션을 확인해야 함
  - useSSL: DB에 SSL로 연결
  - allowPublicKeyRetrieval: 서버에서 RSA 공개키를 검색하거나 가져와야 하는지
- URL 에 아래 설정을 해주지 않으면 에러가 발생
- `jdbc:mysql://localhost:3306/[DB명]?useSSL=false&allowPublicKeyRetrieval=true`

## 2-2. MariaDB 가 MySQL Workbench 에서 Export 되지 않을 때
- C:\Program Files\MariaDB 10.4\bin\mysqldump.exe 에러 발생
- MariaDB 설치 후 C:\Program Files\MariaDB 10.4\bin\mysqldump.exe 파일 확인
- Workbench > Edit > Preferences > Administration > Path to mysqldump Tool 에 해당 exe 파일 설정
- Export 정상 실행됨

## 2-3. MariaDB 가 MySQL Workbench 에서 Import 되지 않을 때
- Operation failed with exitcode 1 / ERROR 1049 (42000): Unknown database
- 스키마 생성을 해야 함
``` sql 
CREATE DATABASE [스키마 이름];
```

# 3. 생성

## 3-1. 데이터베이스 생성
``` bash
mysql> CREATE DATABASE ynjch;
Query OK, 1 row affected (0.00 sec)
```

## 3-2. 사용자 생성
``` bash
mysql> CREATE USER 'ynjch'@'%' IDENTIFIED BY 'ynjch';
Query OK, 0 rows affected (0.01 sec)
mysql> GRANT ALL PRIVILEGES ON ynjch.* TO 'ynjch'@'%';
Query OK, 0 rows affected (0.01 sec)
mysql> FLUSH PRIVILEGES;
Query OK, 0 rows affected (0.01 sec)

# 아래와 같이 로그인하여 성공 여부 확인
C:\Users\YNJCH>mysql -u ynjch -p
Enter password: *****
```

# 9. 문자열 처리

## 9-1. Text Length
- MySQL 의 varchar(n) 타입 : MySQL 4.1 이전에는 n 바이트를, 4.1 이후에는 문자 수를 나타냄
- varcher(30) : ascii 문자, 한글 상관 없이 30자 만큼 입력 가능

### 9-1-1. 문자 인코딩 방식

#### 🔶 euc-kr
- euc-kr 또는 ksc5601
- ascii 코드 + 한글
- 영문/숫자/기호는 1바이트, 한글과 한자는 2바이트
- 웹페이지 작성에 사용 가능
- 특수한 외국어 문자나 일본식/중국식 한자는 표현 불가

#### 🔶 unicode
- 모든 글자를 2바이트로 표현
- 전세계 모든 글자들을 한꺼번에 표현 가능
- 웹페이지 작성에 사용 불가

#### 🔶 utf-8
- 영문/숫자/기호는 1바이트, 한글과 한자 등은 3바이트
- 전세계 모든 글자들을 한꺼번에 표현 가능
- 웹페이지 작성에 사용 가능

### 9-1-2. 문자 크기 계산
- charater_length(char_length) : 문자수를 계산하는 연산
- octet_length : 바이트 수를 계산하는 연산
- 인코딩 방식을 주의하여 사용해야 함
  - MySQL 4.1 이후로는 `char_length()` 사용

# 10. 기타

## 10-1. MySQL 에 scv 파일로 데이터 삽입하기
``` sql 
LOAD DATA INFILE 'C:/ynjch/01_DB.csv' INTO TABLE [테이블명] FIELDS TERMINATED BY ',';
```
- MySQL 5.1.17 이후부터 보안을 위해 파일 입/출력 전용 경로를 지정할 수 있음
- 서버의 secure-file-priv 값을 통해 설정 가능 (이곳에 설정된 경로 이외에는 파입 입출력이 불가능)
- 만약 그 밖의 경로로 입출력을 시도하게 되는 경우 다음과 같은 오류가 발생함
- Error Code: 1290. The MySQL server is running with the --secure-file-priv option so it cannot execute this statement	0.016 sec
``` sql 
SHOW VARIABLES LIKE 'secure_file%';
```
- 입출력 경로 확인 후 해당 경로로 설정 후 실행해야 함
``` sql 
LOAD DATA INFILE 'C:/ProgramData/MySQL/MySQL Server 8.0/Uploads/01_DB.csv' INTO TABLE [테이블명] FIELDS TERMINATED BY ',';
```
- 정상 작동

## 10-2. MySQL 입출력 경로 변경하기
- MySQL 설정파일인 my.ini 파일 을 통해 수정할 수 있음
- C:\ProgramData\MySQL\MySQL Server 8.0\my.ini
- 해당 파일을 열어 secure-file 이라는 키워드로 검색
- 다음과 같은 부분이 나타나면 원하는 경로로 변경 가능 (만약 옵션을 여러 번 쓰는 경우 가장 마지막의 경로만 적용됨)
``` bash 
# Secure File Priv.
secure-file-priv="C:/ProgramData/MySQL/MySQL Server 5.7/Uploads"
```
- my.ini 파일을 저장하고 MySQL 서버(서비스)를 재시작
- cmd를 관리자 모드로 열고 다음의 명령어를 통해 재시작 가능
``` bash 
net stop MySQL
net start MySQL
```

## 10-3. MySQL SELECT 쿼리 실행 순서
- FROM > ON > JOIN > WHERE > GROUP BY > CUBE | ROLLUP > HAVING > SELECT > DISTINCT > ORDER BY