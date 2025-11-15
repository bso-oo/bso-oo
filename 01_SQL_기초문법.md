# SQL 기초 문법 정리

## 1. SQL 개요

### SQL이란?
- **Structured Query Language** (구조화된 질의 언어)
- 데이터베이스에 데이터를 저장, 조회, 수정, 삭제하기 위한 언어
- 관계형 데이터베이스(RDBMS)에서 사용하는 표준 언어

### SQL 분류
1. **DDL (Data Definition Language)** - 데이터 정의어
   - CREATE, ALTER, DROP, TRUNCATE
   - 테이블 구조를 생성, 변경, 삭제

2. **DML (Data Manipulation Language)** - 데이터 조작어
   - SELECT, INSERT, UPDATE, DELETE
   - 데이터를 조회, 삽입, 수정, 삭제

3. **DCL (Data Control Language)** - 데이터 제어어
   - GRANT, REVOKE
   - 권한 부여, 회수

4. **TCL (Transaction Control Language)** - 트랜잭션 제어어
   - COMMIT, ROLLBACK, SAVEPOINT
   - 트랜잭션 관리

---

## 2. DDL 문법

### CREATE TABLE - 테이블 생성
```sql
CREATE TABLE 테이블명 (
    컬럼명1 데이터타입 [제약조건],
    컬럼명2 데이터타입 [제약조건],
    ...
);
```

**주요 데이터 타입:**
- `NUMBER`: 숫자
- `VARCHAR2(n)`: 가변 길이 문자열 (최대 n자)
- `CHAR(n)`: 고정 길이 문자열 (n자)
- `DATE`: 날짜/시간
- `CLOB`: 대용량 텍스트
- `BLOB`: 대용량 바이너리

**주요 제약조건:**
- `PRIMARY KEY`: 기본키 (유일성 + NOT NULL)
- `NOT NULL`: NULL 값 불가
- `UNIQUE`: 유일성 보장
- `FOREIGN KEY`: 외래키
- `CHECK`: 조건 검사
- `DEFAULT`: 기본값

**예시:**
```sql
CREATE TABLE 학생 (
    학번 NUMBER PRIMARY KEY,
    이름 VARCHAR2(20) NOT NULL,
    나이 NUMBER,
    학과 VARCHAR2(30),
    입학일자 DATE DEFAULT SYSDATE
);
```

### ALTER TABLE - 테이블 수정
```sql
-- 컬럼 추가
ALTER TABLE 테이블명 ADD 컬럼명 데이터타입;

-- 컬럼 수정
ALTER TABLE 테이블명 MODIFY 컬럼명 데이터타입;

-- 컬럼 삭제
ALTER TABLE 테이블명 DROP COLUMN 컬럼명;

-- 컬럼명 변경
ALTER TABLE 테이블명 RENAME COLUMN 기존컬럼명 TO 새컬럼명;
```

### DROP TABLE - 테이블 삭제
```sql
DROP TABLE 테이블명;
```

### TRUNCATE TABLE - 테이블 데이터 전체 삭제
```sql
TRUNCATE TABLE 테이블명;
-- DELETE와 달리 ROLLBACK 불가, 속도 빠름
```

---

## 3. DML 문법

### INSERT - 데이터 삽입
```sql
-- 모든 컬럼에 값 삽입
INSERT INTO 테이블명 VALUES (값1, 값2, ...);

-- 특정 컬럼에만 값 삽입
INSERT INTO 테이블명 (컬럼1, 컬럼2) VALUES (값1, 값2);

-- 서브쿼리로 삽입
INSERT INTO 테이블명 SELECT ...;
```

### UPDATE - 데이터 수정
```sql
UPDATE 테이블명
SET 컬럼1 = 값1, 컬럼2 = 값2
WHERE 조건;
```

### DELETE - 데이터 삭제
```sql
DELETE FROM 테이블명
WHERE 조건;
```

### SELECT - 데이터 조회
```sql
SELECT [DISTINCT] 컬럼1, 컬럼2, ...
FROM 테이블명
[WHERE 조건]
[GROUP BY 컬럼]
[HAVING 그룹조건]
[ORDER BY 컬럼 [ASC|DESC]];
```

**SELECT 실행 순서:**
1. FROM
2. WHERE
3. GROUP BY
4. HAVING
5. SELECT
6. ORDER BY

---

## 4. WHERE 절 조건문

### 비교 연산자
- `=`: 같음
- `<>` 또는 `!=`: 같지 않음
- `>`, `<`, `>=`, `<=`: 크기 비교

### 논리 연산자
- `AND`: 그리고
- `OR`: 또는
- `NOT`: 부정

### 기타 연산자
- `IN (값1, 값2, ...)`: 값 목록에 포함
- `NOT IN`: 값 목록에 포함되지 않음
- `BETWEEN A AND B`: A와 B 사이 (경계 포함)
- `LIKE '패턴'`: 패턴 매칭
  - `%`: 0개 이상의 문자
  - `_`: 1개의 문자
- `IS NULL`: NULL 값
- `IS NOT NULL`: NULL이 아닌 값

**예시:**
```sql
-- 나이가 20 이상 30 이하
WHERE 나이 BETWEEN 20 AND 30

-- 이름이 '김'으로 시작
WHERE 이름 LIKE '김%'

-- 이름이 '김'으로 시작하고 3글자
WHERE 이름 LIKE '김__'

-- NULL 값 조회
WHERE 학과 IS NULL
```

---

## 5. 함수

### 문자열 함수
- `UPPER(문자열)`: 대문자 변환
- `LOWER(문자열)`: 소문자 변환
- `LENGTH(문자열)`: 길이
- `SUBSTR(문자열, 시작위치, 길이)`: 부분 문자열
- `CONCAT(문자열1, 문자열2)`: 문자열 연결
- `TRIM(문자열)`: 앞뒤 공백 제거
- `REPLACE(문자열, 찾을문자, 바꿀문자)`: 문자열 치환

### 숫자 함수
- `ROUND(숫자, 자릿수)`: 반올림
- `TRUNC(숫자, 자릿수)`: 버림
- `CEIL(숫자)`: 올림
- `FLOOR(숫자)`: 내림
- `MOD(숫자1, 숫자2)`: 나머지
- `ABS(숫자)`: 절댓값

### 날짜 함수
- `SYSDATE`: 현재 날짜/시간
- `TO_CHAR(날짜, '형식')`: 날짜를 문자열로
- `TO_DATE(문자열, '형식')`: 문자열을 날짜로
- `MONTHS_BETWEEN(날짜1, 날짜2)`: 두 날짜 사이 개월 수
- `ADD_MONTHS(날짜, 개월수)`: 개월 수 더하기
- `NEXT_DAY(날짜, '요일')`: 다음 요일
- `LAST_DAY(날짜)`: 해당 월의 마지막 날

### 변환 함수
- `TO_CHAR`: 숫자/날짜 → 문자열
- `TO_NUMBER`: 문자열 → 숫자
- `TO_DATE`: 문자열 → 날짜
- `NVL(값, 대체값)`: NULL을 대체값으로
- `NVL2(값, NULL아닐때, NULL일때)`: NULL 여부에 따라 다른 값
- `COALESCE(값1, 값2, ...)`: 첫 번째 NULL이 아닌 값 반환
- `DECODE(값, 조건1, 결과1, 조건2, 결과2, 기본값)`: 조건에 따른 값 반환
- `CASE WHEN 조건 THEN 결과 ELSE 기본값 END`: 조건문

---

## 6. 집계 함수

- `COUNT(*)`: 전체 행 개수 (NULL 포함)
- `COUNT(컬럼)`: NULL 제외한 행 개수
- `SUM(컬럼)`: 합계
- `AVG(컬럼)`: 평균
- `MAX(컬럼)`: 최댓값
- `MIN(컬럼)`: 최솟값
- `STDDEV(컬럼)`: 표준편차
- `VARIANCE(컬럼)`: 분산

**GROUP BY와 함께 사용:**
```sql
SELECT 학과, COUNT(*) AS 학생수, AVG(나이) AS 평균나이
FROM 학생
GROUP BY 학과;
```

**HAVING 절:**
- GROUP BY 결과에 조건을 걸 때 사용
- WHERE는 GROUP BY 전에, HAVING은 GROUP BY 후에 실행

---

## 7. JOIN (조인)

### INNER JOIN (내부 조인)
- 양쪽 테이블에 모두 존재하는 데이터만 조회
```sql
SELECT *
FROM 테이블1 A
INNER JOIN 테이블2 B ON A.컬럼 = B.컬럼;

-- 또는 (구식 문법)
SELECT *
FROM 테이블1 A, 테이블2 B
WHERE A.컬럼 = B.컬럼;
```

### LEFT OUTER JOIN (왼쪽 외부 조인)
- 왼쪽 테이블의 모든 데이터 + 오른쪽 테이블의 매칭 데이터
```sql
SELECT *
FROM 테이블1 A
LEFT OUTER JOIN 테이블2 B ON A.컬럼 = B.컬럼;
```

### RIGHT OUTER JOIN (오른쪽 외부 조인)
- 오른쪽 테이블의 모든 데이터 + 왼쪽 테이블의 매칭 데이터
```sql
SELECT *
FROM 테이블1 A
RIGHT OUTER JOIN 테이블2 B ON A.컬럼 = B.컬럼;
```

### FULL OUTER JOIN (전체 외부 조인)
- 양쪽 테이블의 모든 데이터
```sql
SELECT *
FROM 테이블1 A
FULL OUTER JOIN 테이블2 B ON A.컬럼 = B.컬럼;
```

### CROSS JOIN (교차 조인)
- 두 테이블의 모든 조합 (카테시안 곱)
```sql
SELECT *
FROM 테이블1 A
CROSS JOIN 테이블2 B;
```

---

## 8. 서브쿼리 (Subquery)

### 스칼라 서브쿼리
- SELECT 절에 사용, 단일 값 반환
```sql
SELECT 이름, (SELECT AVG(나이) FROM 학생) AS 평균나이
FROM 학생;
```

### 인라인 뷰
- FROM 절에 사용, 테이블처럼 사용
```sql
SELECT *
FROM (SELECT * FROM 학생 WHERE 나이 > 20) A;
```

### 중첩 서브쿼리
- WHERE 절에 사용
```sql
-- 단일 행 서브쿼리 (=, <, > 등 사용)
SELECT * FROM 학생
WHERE 나이 = (SELECT MAX(나이) FROM 학생);

-- 다중 행 서브쿼리 (IN, ANY, ALL 사용)
SELECT * FROM 학생
WHERE 학과 IN (SELECT 학과 FROM 학과 WHERE 인원 > 100);
```

### 상관 서브쿼리
- 메인 쿼리의 값을 서브쿼리에서 사용
```sql
SELECT *
FROM 학생 A
WHERE 나이 > (SELECT AVG(나이) FROM 학생 B WHERE B.학과 = A.학과);
```

---

## 9. 집합 연산자

- `UNION`: 합집합 (중복 제거)
- `UNION ALL`: 합집합 (중복 허용)
- `INTERSECT`: 교집합
- `MINUS` (또는 `EXCEPT`): 차집합

**주의사항:**
- 컬럼 개수와 데이터 타입이 일치해야 함
- ORDER BY는 마지막에 한 번만 사용

---

## 10. 윈도우 함수 (Window Function)

### 순위 함수
- `RANK() OVER (ORDER BY 컬럼)`: 순위 (동점 시 같은 순위, 다음 순위 건너뜀)
- `DENSE_RANK() OVER (ORDER BY 컬럼)`: 순위 (동점 시 같은 순위, 다음 순위 연속)
- `ROW_NUMBER() OVER (ORDER BY 컬럼)`: 행 번호 (동점이어도 다른 번호)

### 집계 윈도우 함수
```sql
SUM(컬럼) OVER (PARTITION BY 그룹컬럼 ORDER BY 정렬컬럼)
AVG(컬럼) OVER (PARTITION BY 그룹컬럼)
COUNT(*) OVER (PARTITION BY 그룹컬럼)
```

### 행 지정 함수
- `LAG(컬럼, n)`: n행 이전 값
- `LEAD(컬럼, n)`: n행 이후 값
- `FIRST_VALUE(컬럼)`: 첫 번째 값
- `LAST_VALUE(컬럼)`: 마지막 값

---

## 11. DCL 문법

### GRANT - 권한 부여
```sql
-- 객체 권한 부여
GRANT SELECT, INSERT ON 테이블명 TO 사용자;

-- 시스템 권한 부여
GRANT CREATE TABLE TO 사용자;

-- 역할 부여
GRANT 역할명 TO 사용자;
```

### REVOKE - 권한 회수
```sql
REVOKE SELECT, INSERT ON 테이블명 FROM 사용자;
```

---

## 12. 기타 중요 개념

### 뷰 (VIEW)
- 가상 테이블, 실제 데이터는 저장하지 않음
```sql
CREATE VIEW 뷰명 AS SELECT ...;
```

### 인덱스 (INDEX)
- 검색 속도 향상을 위한 구조
```sql
CREATE INDEX 인덱스명 ON 테이블명(컬럼명);
```

### 시퀀스 (SEQUENCE)
- 자동 증가 번호 생성
```sql
CREATE SEQUENCE 시퀀스명;
-- 사용: 시퀀스명.NEXTVAL
```

---

## 13. SQL 실행 순서 (중요!)

```sql
SELECT 컬럼
FROM 테이블
WHERE 조건
GROUP BY 컬럼
HAVING 그룹조건
ORDER BY 컬럼;
```

**실행 순서:**
1. **FROM**: 테이블 선택
2. **WHERE**: 행 필터링
3. **GROUP BY**: 그룹화
4. **HAVING**: 그룹 필터링
5. **SELECT**: 컬럼 선택
6. **ORDER BY**: 정렬

**이 순서를 이해하면 에러를 예방할 수 있습니다!**
- SELECT에서 별칭(ALIAS)을 사용한 경우, WHERE 절에서는 사용 불가 (아직 실행 안 됨)
- SELECT에서 별칭을 사용한 경우, ORDER BY에서는 사용 가능 (이미 실행됨)
