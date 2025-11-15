# SQLD 기초 문제 - DDL, DML, DCL

## 문제 1: CREATE TABLE 이해하기

### 문제
다음 중 테이블 생성 시 기본키(Primary Key) 제약조건에 대한 설명으로 옳은 것은?

① PRIMARY KEY는 NULL 값을 허용한다.
② PRIMARY KEY는 하나의 테이블에 여러 개를 설정할 수 있다.
③ PRIMARY KEY는 유일성(UNIQUE)과 NOT NULL을 모두 만족해야 한다.
④ PRIMARY KEY는 외래키(Foreign Key)와 동일한 개념이다.

### 정답
**③ PRIMARY KEY는 유일성(UNIQUE)과 NOT NULL을 모두 만족해야 한다.**

### 상세 해설

**왜 ③이 정답인가?**
- PRIMARY KEY는 기본키로, 테이블의 각 행을 유일하게 식별하는 컬럼입니다.
- **유일성(UNIQUE)**: 같은 값이 중복될 수 없습니다.
- **NOT NULL**: NULL 값을 가질 수 없습니다.
- 이 두 조건을 모두 만족해야 기본키가 됩니다.

**다른 선택지가 틀린 이유:**
- ①: PRIMARY KEY는 NULL을 허용하지 않습니다. NULL은 "값이 없다"는 의미인데, 기본키는 각 행을 식별해야 하므로 NULL이면 안 됩니다.
- ②: 하나의 테이블에는 기본키를 **하나만** 설정할 수 있습니다. 다만, 여러 컬럼을 묶어서 복합 기본키(Composite Primary Key)로 만들 수는 있습니다.
- ④: PRIMARY KEY와 FOREIGN KEY는 다릅니다. FOREIGN KEY는 다른 테이블의 PRIMARY KEY를 참조하는 컬럼입니다.

**실제 예시:**
```sql
CREATE TABLE 학생 (
    학번 NUMBER PRIMARY KEY,  -- 기본키: 유일하고 NULL 불가
    이름 VARCHAR2(20) NOT NULL,
    학과코드 NUMBER,
    FOREIGN KEY (학과코드) REFERENCES 학과(코드)  -- 외래키
);
```

---

## 문제 2: ALTER TABLE 문법

### 문제
다음 중 테이블의 컬럼을 삭제하는 올바른 문법은?

① `ALTER TABLE 학생 DELETE COLUMN 나이;`
② `ALTER TABLE 학생 DROP 나이;`
③ `ALTER TABLE 학생 DROP COLUMN 나이;`
④ `ALTER TABLE 학생 REMOVE COLUMN 나이;`

### 정답
**③ `ALTER TABLE 학생 DROP COLUMN 나이;`**

### 상세 해설

**왜 ③이 정답인가?**
- ALTER TABLE에서 컬럼을 삭제할 때는 `DROP COLUMN` 키워드를 사용합니다.
- 문법: `ALTER TABLE 테이블명 DROP COLUMN 컬럼명;`

**다른 선택지가 틀린 이유:**
- ①: `DELETE COLUMN`은 존재하지 않는 문법입니다. DELETE는 데이터를 삭제할 때 사용하는 DML 명령어입니다.
- ②: `DROP`만 사용하면 안 되고, 반드시 `DROP COLUMN`을 사용해야 합니다.
- ④: `REMOVE COLUMN`은 존재하지 않는 문법입니다.

**ALTER TABLE 주요 문법 정리:**
```sql
-- 컬럼 추가
ALTER TABLE 학생 ADD 전화번호 VARCHAR2(20);

-- 컬럼 수정 (데이터 타입 변경)
ALTER TABLE 학생 MODIFY 나이 NUMBER(3);

-- 컬럼 삭제
ALTER TABLE 학생 DROP COLUMN 나이;

-- 컬럼명 변경
ALTER TABLE 학생 RENAME COLUMN 나이 TO 연령;
```

---

## 문제 3: INSERT 문법

### 문제
다음 테이블이 있다고 가정하자.
```sql
CREATE TABLE 상품 (
    상품코드 NUMBER PRIMARY KEY,
    상품명 VARCHAR2(50) NOT NULL,
    가격 NUMBER,
    재고수량 NUMBER DEFAULT 0
);
```

다음 중 올바른 INSERT 문은? (단, 상품코드는 1001, 상품명은 '노트북', 가격은 1500000이다)

① `INSERT INTO 상품 VALUES (1001, '노트북', 1500000);`
② `INSERT INTO 상품 (상품코드, 상품명) VALUES (1001, '노트북', 1500000);`
③ `INSERT INTO 상품 VALUES ('노트북', 1001, 1500000);`
④ `INSERT 상품 VALUES (1001, '노트북', 1500000);`

### 정답
**① `INSERT INTO 상품 VALUES (1001, '노트북', 1500000);`**

### 상세 해설

**왜 ①이 정답인가?**
- `INSERT INTO 테이블명 VALUES (값1, 값2, ...)` 형식으로 모든 컬럼에 값을 넣을 수 있습니다.
- 컬럼 순서대로 값을 넣어야 합니다: 상품코드(1001) → 상품명('노트북') → 가격(1500000) → 재고수량(기본값 0)
- 재고수량은 DEFAULT 0이므로 값을 넣지 않아도 자동으로 0이 들어갑니다.

**다른 선택지가 틀린 이유:**
- ②: 컬럼을 명시했는데 값이 3개입니다. 컬럼 2개(상품코드, 상품명)에 값 3개를 넣으려고 해서 에러가 발생합니다.
- ③: 값의 순서가 잘못되었습니다. 상품코드가 첫 번째인데 '노트북'을 넣으려고 했습니다.
- ④: `INTO` 키워드가 빠졌습니다. `INSERT INTO`가 올바른 문법입니다.

**다른 방법으로 INSERT하기:**
```sql
-- 특정 컬럼만 지정
INSERT INTO 상품 (상품코드, 상품명, 가격) 
VALUES (1001, '노트북', 1500000);
-- 재고수량은 DEFAULT 0이 자동으로 들어감

-- 컬럼 순서를 바꿔서 넣기
INSERT INTO 상품 (상품명, 상품코드, 가격) 
VALUES ('노트북', 1001, 1500000);
```

---

## 문제 4: UPDATE 문법

### 문제
다음 테이블에서 모든 상품의 가격을 10% 인상하려고 한다. 올바른 SQL은?

```sql
CREATE TABLE 상품 (
    상품코드 NUMBER PRIMARY KEY,
    상품명 VARCHAR2(50),
    가격 NUMBER
);
```

① `UPDATE 상품 SET 가격 = 가격 * 1.1;`
② `UPDATE 상품 SET 가격 = 가격 + (가격 * 0.1);`
③ `UPDATE 상품 가격 = 가격 * 1.1;`
④ ①과 ② 모두 올바르다.

### 정답
**④ ①과 ② 모두 올바르다.**

### 상세 해설

**왜 ④가 정답인가?**
- ①: `가격 * 1.1` = 현재 가격의 110% = 10% 인상
- ②: `가격 + (가격 * 0.1)` = 현재 가격 + 현재 가격의 10% = 10% 인상
- 두 식은 수학적으로 동일합니다.

**UPDATE 문법:**
```sql
UPDATE 테이블명
SET 컬럼1 = 값1, 컬럼2 = 값2, ...
WHERE 조건;  -- WHERE가 없으면 모든 행이 수정됨!
```

**주의사항:**
- WHERE 절이 없으면 **모든 행**이 수정됩니다!
- 특정 행만 수정하려면 반드시 WHERE 절을 사용해야 합니다.

**예시:**
```sql
-- 특정 상품만 가격 인상
UPDATE 상품 
SET 가격 = 가격 * 1.1 
WHERE 상품코드 = 1001;

-- 여러 컬럼 동시 수정
UPDATE 상품 
SET 가격 = 가격 * 1.1, 재고수량 = 재고수량 + 10
WHERE 상품코드 = 1001;
```

---

## 문제 5: DELETE vs TRUNCATE

### 문제
다음 중 TRUNCATE TABLE에 대한 설명으로 옳은 것은?

① DELETE와 동일하게 ROLLBACK이 가능하다.
② DELETE보다 속도가 느리다.
③ 테이블의 모든 데이터를 삭제하지만 테이블 구조는 유지한다.
④ WHERE 절을 사용하여 특정 행만 삭제할 수 있다.

### 정답
**③ 테이블의 모든 데이터를 삭제하지만 테이블 구조는 유지한다.**

### 상세 해설

**왜 ③이 정답인가?**
- TRUNCATE는 테이블의 모든 데이터를 삭제하지만, 테이블 자체(구조)는 남아있습니다.
- DROP TABLE은 테이블 자체를 삭제하지만, TRUNCATE는 데이터만 삭제합니다.

**다른 선택지가 틀린 이유:**
- ①: TRUNCATE는 **ROLLBACK이 불가능**합니다. DELETE는 ROLLBACK 가능합니다.
- ②: TRUNCATE는 DELETE보다 **훨씬 빠릅니다**. 데이터를 한 번에 삭제하기 때문입니다.
- ④: TRUNCATE는 **WHERE 절을 사용할 수 없습니다**. 모든 데이터를 삭제하는 명령어입니다.

**비교표:**

| 구분 | DELETE | TRUNCATE | DROP |
|------|--------|----------|------|
| 데이터 삭제 | 가능 | 가능 | 테이블 자체 삭제 |
| WHERE 절 사용 | 가능 | 불가능 | 불가능 |
| ROLLBACK | 가능 | 불가능 | 가능 |
| 속도 | 느림 | 빠름 | 빠름 |
| 테이블 구조 | 유지 | 유지 | 삭제 |

**예시:**
```sql
-- DELETE: 특정 행만 삭제 가능, ROLLBACK 가능
DELETE FROM 상품 WHERE 가격 < 1000;
ROLLBACK;  -- 취소 가능

-- TRUNCATE: 모든 데이터 삭제, ROLLBACK 불가
TRUNCATE TABLE 상품;
-- ROLLBACK 불가능!

-- DROP: 테이블 자체 삭제
DROP TABLE 상품;
```

---

## 문제 6: GRANT 권한 부여

### 문제
사용자 '홍길동'에게 '상품' 테이블에 대한 SELECT와 INSERT 권한을 부여하는 올바른 문법은?

① `GRANT SELECT, INSERT TO 홍길동 ON 상품;`
② `GRANT SELECT, INSERT ON 상품 TO 홍길동;`
③ `GIVE SELECT, INSERT ON 상품 TO 홍길동;`
④ `ALLOW SELECT, INSERT ON 상품 TO 홍길동;`

### 정답
**② `GRANT SELECT, INSERT ON 상품 TO 홍길동;`**

### 상세 해설

**왜 ②가 정답인가?**
- GRANT 문법: `GRANT 권한 ON 객체 TO 사용자;`
- 권한을 여러 개 부여할 때는 쉼표로 구분합니다.
- 순서: GRANT → 권한 → ON → 객체 → TO → 사용자

**다른 선택지가 틀린 이유:**
- ①: `TO`와 `ON`의 순서가 바뀌었습니다. 올바른 순서는 `ON 객체 TO 사용자`입니다.
- ③: `GIVE`는 존재하지 않는 명령어입니다. `GRANT`를 사용해야 합니다.
- ④: `ALLOW`는 존재하지 않는 명령어입니다.

**권한 부여 예시:**
```sql
-- 객체 권한 부여
GRANT SELECT, INSERT, UPDATE ON 상품 TO 홍길동;
GRANT ALL ON 상품 TO 홍길동;  -- 모든 권한 부여

-- 시스템 권한 부여
GRANT CREATE TABLE TO 홍길동;
GRANT CREATE SESSION TO 홍길동;

-- 권한 회수
REVOKE SELECT ON 상품 FROM 홍길동;
```

---

## 문제 7: 제약조건 이해하기

### 문제
다음 테이블 정의에서 잘못된 부분은?

```sql
CREATE TABLE 주문 (
    주문번호 NUMBER PRIMARY KEY,
    고객번호 NUMBER NOT NULL,
    주문일자 DATE DEFAULT SYSDATE,
    주문금액 NUMBER CHECK (주문금액 > 0),
    상품코드 NUMBER UNIQUE,
    FOREIGN KEY (고객번호) REFERENCES 고객(고객번호)
);
```

① PRIMARY KEY는 하나만 설정할 수 없으므로 에러가 발생한다.
② CHECK 제약조건에서 주문금액 > 0 조건이 잘못되었다.
③ UNIQUE 제약조건은 PRIMARY KEY와 함께 사용할 수 없다.
④ 위의 코드는 문법적으로 올바르다.

### 정답
**④ 위의 코드는 문법적으로 올바르다.**

### 상세 해설

**왜 ④가 정답인가?**
- 모든 제약조건이 올바르게 사용되었습니다.
- PRIMARY KEY: 주문번호를 기본키로 설정 (올바름)
- NOT NULL: 고객번호에 NULL 불가 (올바름)
- DEFAULT: 주문일자에 현재 날짜를 기본값으로 (올바름)
- CHECK: 주문금액이 0보다 커야 함 (올바름)
- UNIQUE: 상품코드가 유일해야 함 (올바름, PRIMARY KEY와 함께 사용 가능)
- FOREIGN KEY: 고객 테이블 참조 (올바름)

**다른 선택지가 틀린 이유:**
- ①: PRIMARY KEY는 하나만 설정할 수 있지만, 여기서는 주문번호 하나만 기본키로 설정했으므로 문제없습니다.
- ②: CHECK 제약조건에서 `주문금액 > 0`은 올바른 조건입니다. 주문금액이 양수여야 한다는 의미입니다.
- ③: UNIQUE와 PRIMARY KEY는 함께 사용할 수 있습니다. PRIMARY KEY는 기본키, UNIQUE는 다른 컬럼의 유일성을 보장합니다.

**제약조건 정리:**
- **PRIMARY KEY**: 기본키 (유일성 + NOT NULL), 테이블당 하나
- **UNIQUE**: 유일성 보장 (NULL 허용), 여러 개 가능
- **NOT NULL**: NULL 불가
- **CHECK**: 조건 검사
- **FOREIGN KEY**: 다른 테이블 참조
- **DEFAULT**: 기본값 설정

---

## 문제 8: 데이터 타입 이해하기

### 문제
다음 중 VARCHAR2와 CHAR의 차이에 대한 설명으로 옳은 것은?

① VARCHAR2는 고정 길이, CHAR는 가변 길이이다.
② 'ABC'를 저장할 때, VARCHAR2(10)은 10바이트, CHAR(10)은 3바이트를 사용한다.
③ 'ABC'를 저장할 때, VARCHAR2(10)은 3바이트, CHAR(10)은 10바이트를 사용한다.
④ VARCHAR2와 CHAR는 동일하다.

### 정답
**③ 'ABC'를 저장할 때, VARCHAR2(10)은 3바이트, CHAR(10)은 10바이트를 사용한다.**

### 상세 해설

**왜 ③이 정답인가?**
- **VARCHAR2**: 가변 길이 문자열
  - 실제 데이터 길이만큼만 저장 공간 사용
  - 'ABC' (3글자) → 3바이트 사용
- **CHAR**: 고정 길이 문자열
  - 지정한 길이만큼 항상 저장 공간 사용 (남은 공간은 공백으로 채움)
  - 'ABC'를 CHAR(10)에 저장 → 10바이트 사용 (나머지 7바이트는 공백)

**다른 선택지가 틀린 이유:**
- ①: 반대입니다. VARCHAR2가 가변 길이, CHAR가 고정 길이입니다.
- ②: 반대입니다. VARCHAR2는 실제 길이만, CHAR는 지정 길이만큼 사용합니다.
- ④: 완전히 다릅니다.

**비교표:**

| 구분 | VARCHAR2(n) | CHAR(n) |
|------|-------------|---------|
| 타입 | 가변 길이 | 고정 길이 |
| 저장 공간 | 실제 데이터 길이만큼 | 항상 n바이트 |
| 'ABC' 저장 시 | 3바이트 | n바이트 (예: 10바이트) |
| 용도 | 대부분의 경우 (권장) | 고정 길이 데이터 (예: 주민등록번호) |

**예시:**
```sql
CREATE TABLE 테스트 (
    이름1 VARCHAR2(10),  -- '홍길동' 저장 시 6바이트 (한글 1글자 = 2바이트)
    이름2 CHAR(10)       -- '홍길동' 저장 시 10바이트 (나머지 공백)
);
```

---

## 문제 9: DROP vs DELETE vs TRUNCATE

### 문제
다음 중 테이블의 구조와 데이터를 모두 삭제하는 명령어는?

① DELETE TABLE 상품;
② DROP TABLE 상품;
③ TRUNCATE TABLE 상품;
④ REMOVE TABLE 상품;

### 정답
**② DROP TABLE 상품;**

### 상세 해설

**왜 ②가 정답인가?**
- DROP TABLE은 테이블 자체를 삭제하므로 구조와 데이터가 모두 삭제됩니다.

**다른 선택지가 틀린 이유:**
- ①: `DELETE TABLE`은 존재하지 않는 문법입니다. DELETE는 데이터만 삭제하는 DML 명령어입니다.
- ③: TRUNCATE는 데이터만 삭제하고 테이블 구조는 유지합니다.
- ④: `REMOVE TABLE`은 존재하지 않는 문법입니다.

**비교:**

| 명령어 | 데이터 | 구조 | ROLLBACK | WHERE |
|--------|--------|------|----------|-------|
| DELETE | 삭제 | 유지 | 가능 | 가능 |
| TRUNCATE | 삭제 | 유지 | 불가능 | 불가능 |
| DROP | 삭제 | 삭제 | 가능 | 불가능 |

**예시:**
```sql
-- 데이터만 삭제 (구조 유지)
DELETE FROM 상품 WHERE 가격 < 1000;  -- 특정 행만
TRUNCATE TABLE 상품;  -- 모든 데이터

-- 테이블 자체 삭제 (구조 + 데이터 모두 삭제)
DROP TABLE 상품;
```

---

## 문제 10: 제약조건 추가하기

### 문제
이미 생성된 '학생' 테이블에 '학번' 컬럼에 PRIMARY KEY 제약조건을 추가하려고 한다. 올바른 문법은?

① `ALTER TABLE 학생 ADD PRIMARY KEY (학번);`
② `ALTER TABLE 학생 MODIFY 학번 PRIMARY KEY;`
③ `ALTER TABLE 학생 CHANGE 학번 PRIMARY KEY;`
④ `ALTER TABLE 학생 SET 학번 PRIMARY KEY;`

### 정답
**① `ALTER TABLE 학생 ADD PRIMARY KEY (학번);`**

### 상세 해설

**왜 ①이 정답인가?**
- 제약조건을 추가할 때는 `ALTER TABLE 테이블명 ADD 제약조건;` 형식을 사용합니다.
- PRIMARY KEY 제약조건을 추가할 때는 `ADD PRIMARY KEY (컬럼명)` 형식을 사용합니다.

**다른 선택지가 틀린 이유:**
- ②: `MODIFY`는 컬럼의 데이터 타입을 변경할 때 사용합니다. 제약조건 추가에는 사용하지 않습니다.
- ③: `CHANGE`는 존재하지 않는 키워드입니다.
- ④: `SET`은 제약조건 추가에 사용하지 않습니다.

**제약조건 추가/삭제 문법:**
```sql
-- PRIMARY KEY 추가
ALTER TABLE 학생 ADD PRIMARY KEY (학번);

-- PRIMARY KEY 삭제
ALTER TABLE 학생 DROP PRIMARY KEY;

-- FOREIGN KEY 추가
ALTER TABLE 학생 ADD FOREIGN KEY (학과코드) REFERENCES 학과(코드);

-- UNIQUE 제약조건 추가
ALTER TABLE 학생 ADD UNIQUE (이메일);

-- CHECK 제약조건 추가
ALTER TABLE 학생 ADD CHECK (나이 >= 0);

-- 제약조건 삭제 (이름으로)
ALTER TABLE 학생 DROP CONSTRAINT 제약조건이름;
```

---

## 학습 포인트 정리

1. **DDL (데이터 정의어)**
   - CREATE: 테이블 생성
   - ALTER: 테이블 수정 (ADD, MODIFY, DROP COLUMN, RENAME COLUMN)
   - DROP: 테이블 삭제
   - TRUNCATE: 데이터 전체 삭제

2. **DML (데이터 조작어)**
   - INSERT: 데이터 삽입
   - UPDATE: 데이터 수정 (WHERE 절 중요!)
   - DELETE: 데이터 삭제
   - SELECT: 데이터 조회

3. **DCL (데이터 제어어)**
   - GRANT: 권한 부여 (`GRANT 권한 ON 객체 TO 사용자`)
   - REVOKE: 권한 회수

4. **제약조건**
   - PRIMARY KEY: 기본키 (유일성 + NOT NULL)
   - UNIQUE: 유일성
   - NOT NULL: NULL 불가
   - CHECK: 조건 검사
   - FOREIGN KEY: 외래키
   - DEFAULT: 기본값

5. **데이터 타입**
   - VARCHAR2: 가변 길이 (실제 길이만큼 저장)
   - CHAR: 고정 길이 (지정 길이만큼 저장)
   - NUMBER: 숫자
   - DATE: 날짜/시간
