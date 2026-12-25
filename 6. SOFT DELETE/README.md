# 6. SOFT DELETE

## 핵심 요약

이 문서는 데이터를 "정말로 지워도 되는가?"라는 질문에서 출발한다. `DELETE`로 데이터를 물리적으로 제거하는 HARD DELETE의 문제점을 살펴보고, 데이터를 남겨 둔 채 삭제 표시만 하는 **SOFT DELETE**의 구현 방식과 실무 적용 기준을 다룬다.

이 문서의 핵심은 다음과 같다.

- HARD DELETE는 복구가 어렵고, 연관 데이터 처리가 복잡하며, 법적 보관 의무·분석·감사 추적·삭제 시점 파악이 불가능하다.
- SOFT DELETE는 데이터를 지우지 않고 "삭제된 것으로 간주하라"는 표시만 남기는 **논리적 삭제**다.
- `is_deleted` 컬럼 방식은 단순하지만 삭제 시점을 알 수 없어 보관 기간 관리나 기간별 분석이 불가능하다.
- `deleted_at` 컬럼 방식은 하나의 컬럼으로 삭제 여부와 삭제 시점을 모두 알 수 있어 **실무에서 권장**된다.
- SOFT DELETE를 쓰면 조인하는 모든 테이블에 삭제 조건을 붙여야 한다. 뷰(View)로 실수를 줄일 수 있다.
- 모든 테이블에 기계적으로 SOFT DELETE를 적용하지 않는다. 상품, 주문처럼 생명주기가 중요한 데이터는 **상태(`status`)**로 관리한다.
- SOFT DELETE와 이력 테이블은 대체재가 아니라 **보완재**다. 참조되는 부모 데이터는 외래 키 때문에 HARD DELETE할 수 없다.
- 인덱스 선두 컬럼에 `deleted_at`을 두지 않는다. `UNIQUE` 충돌은 탈퇴 시 식별자 값을 변경해서 해결한다.

## SOFT DELETE가 필요한 이유

실무에서 데이터를 삭제할 때 가장 먼저 고민해야 할 것은 "정말로 데이터를 지워도 될까?"라는 질문이다. 데이터 삭제 시 발생할 수 있는 문제점을 살펴보고, 왜 SOFT DELETE라는 기법이 필요한지 알아본다.

### 문제 상황 - 데이터를 실수로 삭제했다

쇼핑몰에서 회원 관리를 하고 있다고 가정한다. 먼저 간단한 회원 테이블을 만든다.

```sql
DROP TABLE IF EXISTS member;
CREATE TABLE member (
    member_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    phone VARCHAR(20),
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO member (username, email, phone) VALUES
('kim', 'kim@example.com', '010-1111-1111'),
('lee', 'lee@example.com', '010-2222-2222'),
('park', 'park@example.com', '010-3333-3333'),
('choi', 'choi@example.com', '010-4444-4444');
```

```sql
SELECT * FROM member;
```

**[실행 결과]**

| member_id | username | email | phone | created_at |
| --- | --- | --- | --- | --- |
| 1 | kim | kim@example.com | 010-1111-1111 | ... |
| 2 | lee | lee@example.com | 010-2222-2222 | ... |
| 3 | park | park@example.com | 010-3333-3333 | ... |
| 4 | choi | choi@example.com | 010-4444-4444 | ... |

이제 `park` 회원이 탈퇴를 요청해서 삭제했다고 가정한다.

```sql
DELETE FROM member WHERE member_id = 3;
```

```sql
SELECT * FROM member;
```

**[실행 결과]**

| member_id | username | email | phone | created_at |
| --- | --- | --- | --- | --- |
| 1 | kim | kim@example.com | 010-1111-1111 | ... |
| 2 | lee | lee@example.com | 010-2222-2222 | ... |
| 4 | choi | choi@example.com | 010-4444-4444 | ... |

데이터가 깔끔하게 삭제되었다. 그런데 문제가 발생했다.

### 문제 1 - 복구가 어렵다

삭제 후 1시간이 지났는데, 고객센터에서 연락이 왔다. `park` 회원이 실수로 탈퇴 버튼을 눌렀다며 복구를 요청한다. 어떻게 해야 할까?

```sql
-- park 회원을 다시 찾아보자
SELECT * FROM member WHERE username = 'park';
```

**[실행 결과]**

| member_id | username | email | phone | created_at |
| --- | --- | --- | --- | --- |

아무것도 없다. `DELETE`로 삭제한 데이터는 영구적으로 사라진다. 데이터베이스에서 물리적으로 제거되었기 때문에 일반적인 방법으로는 복구할 수 없다.

물론 데이터베이스 백업이나 데이터베이스 로그를 통해 복구할 수 있지만 시간이 오래 걸린다. DBA에게 요청하고, 백업 파일을 찾고, 데이터를 추출하는 과정이 필요하다. 고객은 그동안 기다려야 한다.

### 문제 2 - 연관된 데이터가 함께 사라진다

더 심각한 문제가 있다. 회원이 주문한 데이터가 있다면 어떻게 될까?

```sql
DROP TABLE IF EXISTS payments; -- 이전에 학습한 테이블
DROP TABLE IF EXISTS orders;
DROP TABLE IF EXISTS member;

CREATE TABLE member (
    member_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE orders (
    order_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    member_id BIGINT NOT NULL,
    product_name VARCHAR(100) NOT NULL,
    amount INT NOT NULL,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (member_id) REFERENCES member(member_id)
);
```

데이터를 입력한다.

```sql
INSERT INTO member (username, email) VALUES
('kim', 'kim@example.com'),
('lee', 'lee@example.com'),
('park', 'park@example.com');

INSERT INTO orders (member_id, product_name, amount) VALUES
(1, '노트북', 1500000),
(2, '키보드', 150000),
(3, '마우스', 50000),
(3, '모니터', 300000);
```

`park` 회원은 주문 내역이 2건 있다.

```sql
SELECT m.username, o.product_name, o.amount
FROM member m
JOIN orders o ON m.member_id = o.member_id
WHERE m.username = 'park';
```

**[실행 결과]**

| username | product_name | amount |
| --- | --- | --- |
| park | 마우스 | 50000 |
| park | 모니터 | 300000 |

이제 `park` 회원을 삭제하려고 하면 어떻게 될까?

```sql
SET SQL_SAFE_UPDATES = 0; -- 안전 업데이트 모드 끄기
DELETE FROM member WHERE username = 'park';
SET SQL_SAFE_UPDATES = 1; -- 안전 업데이트 모드 활성화
```

**[실행 결과]**

```
Error Code: 1451. Cannot delete or update a parent row: a foreign key
constraint fails (`my_shop4`.`orders`, CONSTRAINT `orders_ibfk_1` FOREIGN KEY
(`member_id`) REFERENCES `member` (`member_id`))
```

외래 키 제약 조건 때문에 삭제가 실패한다. 주문 테이블에서 `park` 회원을 참조하고 있기 때문이다. 이 문제를 해결하는 방법은 몇 가지가 있다.

**방법 1 - 연관된 데이터를 먼저 삭제**

```sql
-- 주문 데이터 먼저 삭제
DELETE FROM orders WHERE member_id = 3;
-- 그 다음 회원 삭제
DELETE FROM member WHERE member_id = 3;
```

이 방법은 주문 데이터까지 모두 사라진다. 매출 분석, 통계, 감사(audit) 등을 위해 주문 데이터가 필요하다면 큰 문제가 된다.

**방법 2 - CASCADE 옵션 사용**

테이블 생성 시 `ON DELETE CASCADE` 옵션을 사용하면 부모 데이터 삭제 시 자식 데이터도 자동으로 삭제된다.

```sql
DROP TABLE IF EXISTS orders;
DROP TABLE IF EXISTS member;

CREATE TABLE member (
    member_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE orders (
    order_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    member_id BIGINT NOT NULL,
    product_name VARCHAR(100) NOT NULL,
    amount INT NOT NULL,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (member_id) REFERENCES member(member_id) ON DELETE CASCADE
);
```

데이터를 입력하고 삭제해 보면 연관된 데이터가 함께 제거된다. 하지만 이 방법도 결국 주문 데이터가 사라지는 것은 마찬가지다. 오히려 자동으로 삭제되기 때문에 실수로 대량의 데이터가 삭제될 위험이 있다.

**방법 3 - SET NULL 옵션 사용**

```sql
DROP TABLE IF EXISTS orders;
DROP TABLE IF EXISTS member;

CREATE TABLE member (
    member_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE orders (
    order_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    member_id BIGINT,  -- NULL 허용
    product_name VARCHAR(100) NOT NULL,
    amount INT NOT NULL,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (member_id) REFERENCES member(member_id) ON DELETE SET NULL
);
```

데이터를 입력하고 삭제해 보면 `orders` 테이블의 `member_id`에 `NULL`이 입력된다. 주문 데이터는 유지되지만, 누가 주문했는지 알 수 없게 된다. "이 주문을 누가 했지?"라는 질문에 답할 수 없다.

## 문제 3 - 법적, 비즈니스적 요구사항

실무에서는 데이터를 함부로 삭제하면 안 되는 경우가 많다.

1. **법적 요구사항**: 전자상거래법에 따르면 거래 기록은 5년간 보관해야 한다. 세금 관련 자료도 일정 기간 보관 의무가 있다. 회원이 탈퇴했다고 관련 거래 기록까지 삭제하면 법적 문제가 생길 수 있다.
2. **비즈니스 분석**: 탈퇴한 회원도 포함해서 매출 분석, 고객 행동 분석을 해야 할 때가 있다. 데이터가 삭제되면 정확한 분석이 불가능하다.
3. **감사(Audit) 요구사항**: 금융, 의료 등의 분야에서는 누가 언제 무엇을 했는지 추적할 수 있어야 한다. 데이터가 물리적으로 삭제되면 추적이 불가능하다.

### 문제 4 - 삭제 시점을 알 수 없다

`DELETE`로 삭제하면 언제 삭제되었는지 알 수 없다. 고객센터에서 "이 회원이 언제 탈퇴했나요?"라고 물어보면 대답할 수 없다.

```sql
-- park 회원이 언제 탈퇴했는지 알 수 없다
SELECT * FROM member WHERE username = 'park';
```

**[실행 결과]**

| member_id | username | email | created_at |
| --- | --- | --- | --- |

데이터 자체가 없으니 탈퇴 시점도 알 수 없다.

### 정리 - HARD DELETE의 문제점

`DELETE` 문으로 데이터를 물리적으로 삭제하는 것을 **HARD DELETE**라고 한다. HARD DELETE는 다음과 같은 문제가 있다.

| 문제 | 설명 |
| --- | --- |
| 복구 불가 | 삭제된 데이터는 일반적인 방법으로 복구할 수 없다 |
| 연관 데이터 처리 | 외래 키로 연결된 데이터 처리가 복잡하다 |
| 법적 요구사항 | 일정 기간 데이터 보관 의무를 충족하기 어렵다 |
| 분석 불가 | 삭제된 데이터는 통계나 분석에 포함할 수 없다 |
| 감사 추적 불가 | 언제, 누가 삭제했는지 추적하기 어렵다 |
| 삭제 시점 불명 | 데이터가 언제 삭제되었는지 알 수 없다 |

이런 문제들을 해결하기 위해 **SOFT DELETE**라는 기법이 등장했다.

## SOFT DELETE - is_deleted 컬럼 방식

HARD DELETE의 문제를 해결하는 SOFT DELETE를 알아본다. 가장 기본적인 방식인 `is_deleted` 컬럼을 사용하는 방법부터 시작한다.

### SOFT DELETE란?

SOFT DELETE는 데이터를 실제로 삭제하지 않고, 삭제되었다는 표시만 해 두는 방식이다. 데이터베이스에서 물리적으로 제거하는 대신 "이 데이터는 삭제된 것으로 간주해라"라는 표시를 남긴다. 보통 **논리적 삭제**라고 한다.

가장 간단한 방법은 `is_deleted`라는 컬럼을 추가하는 것이다.

```sql
DROP TABLE IF EXISTS orders;
DROP TABLE IF EXISTS member;

CREATE TABLE member (
    member_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    phone VARCHAR(20),
    is_deleted BOOLEAN DEFAULT FALSE,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO member (username, email, phone) VALUES
('kim', 'kim@example.com', '010-1111-1111'),
('lee', 'lee@example.com', '010-2222-2222'),
('park', 'park@example.com', '010-3333-3333'),
('choi', 'choi@example.com', '010-4444-4444');
```

```sql
SELECT * FROM member;
```

**[실행 결과]**

| member_id | username | email | phone | is_deleted | created_at |
| --- | --- | --- | --- | --- | --- |
| 1 | kim | kim@example.com | 010-1111-1111 | 0 | 2026-01-15 10:00:00 |
| 2 | lee | lee@example.com | 010-2222-2222 | 0 | 2026-01-15 10:00:00 |
| 3 | park | park@example.com | 010-3333-3333 | 0 | 2026-01-15 10:00:00 |
| 4 | choi | choi@example.com | 010-4444-4444 | 0 | 2026-01-15 10:00:00 |

모든 회원의 `is_deleted`가 `0`이다. 아직 아무도 삭제되지 않았다는 뜻이다.

### SOFT DELETE 실행하기

이제 `park` 회원이 탈퇴를 요청했다. HARD DELETE와 달리 `DELETE` 문이 아닌 `UPDATE` 문을 사용한다.

```sql
-- SOFT DELETE: 실제로 삭제하지 않고 is_deleted를 TRUE(1)로 변경
UPDATE member
SET is_deleted = TRUE
WHERE member_id = 3;
```

```sql
SELECT * FROM member;
```

**[실행 결과]**

| member_id | username | email | phone | is_deleted | created_at |
| --- | --- | --- | --- | --- | --- |
| 1 | kim | kim@example.com | 010-1111-1111 | 0 | 2026-01-15 10:00:00 |
| 2 | lee | lee@example.com | 010-2222-2222 | 0 | 2026-01-15 10:00:00 |
| 3 | park | park@example.com | 010-3333-3333 | 1 | 2026-01-15 10:00:00 |
| 4 | choi | choi@example.com | 010-4444-4444 | 0 | 2026-01-15 10:00:00 |

`park` 회원의 `is_deleted`가 `TRUE(1)`로 변경되었다. 데이터는 그대로 있지만, "삭제된 것으로 간주"하라는 표시가 되었다.

### 삭제되지 않은 데이터만 조회하기

일반적인 조회에서는 삭제된 데이터를 보여주면 안 된다. 조회할 때 `is_deleted = FALSE` 조건을 추가한다.

```sql
-- 활성 회원만 조회 (삭제되지 않은 회원)
SELECT * FROM member WHERE is_deleted = FALSE;
```

**[실행 결과]**

| member_id | username | email | phone | is_deleted | created_at |
| --- | --- | --- | --- | --- | --- |
| 1 | kim | kim@example.com | 010-1111-1111 | 0 | 2026-01-15 10:00:00 |
| 2 | lee | lee@example.com | 010-2222-2222 | 0 | 2026-01-15 10:00:00 |
| 4 | choi | choi@example.com | 010-4444-4444 | 0 | 2026-01-15 10:00:00 |

사용자 입장에서는 `park` 회원이 삭제된 것처럼 보인다. 하지만 데이터는 여전히 데이터베이스에 존재한다.

### 삭제된 데이터 복구하기

이제 `park` 회원이 복구를 요청했다. SOFT DELETE의 가장 큰 장점이 여기서 드러난다.

```sql
-- 복구: is_deleted를 다시 FALSE로 변경
UPDATE member
SET is_deleted = FALSE
WHERE member_id = 3;
```

```sql
SELECT * FROM member WHERE is_deleted = FALSE;
```

**[실행 결과]**

| member_id | username | email | phone | is_deleted | created_at |
| --- | --- | --- | --- | --- | --- |
| 1 | kim | kim@example.com | 010-1111-1111 | 0 | 2026-01-15 10:00:00 |
| 2 | lee | lee@example.com | 010-2222-2222 | 0 | 2026-01-15 10:00:00 |
| 3 | park | park@example.com | 010-3333-3333 | 0 | 2026-01-15 10:00:00 |
| 4 | choi | choi@example.com | 010-4444-4444 | 0 | 2026-01-15 10:00:00 |

단 한 번의 `UPDATE`로 복구가 완료되었다. HARD DELETE였다면 백업에서 데이터를 찾아 복원하는 복잡한 과정이 필요했을 것이다.

### 연관된 데이터와 함께 사용하기

주문 테이블에도 SOFT DELETE를 적용한다.

```sql
DROP TABLE IF EXISTS orders;
CREATE TABLE orders (
    order_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    member_id BIGINT NOT NULL,
    product_name VARCHAR(100) NOT NULL,
    amount INT NOT NULL,
    is_deleted BOOLEAN DEFAULT FALSE,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (member_id) REFERENCES member(member_id)
);

INSERT INTO orders (member_id, product_name, amount) VALUES
(1, '노트북', 1500000),
(2, '키보드', 150000),
(3, '마우스', 50000),
(3, '모니터', 300000),
(3, '헤드셋', 80000);
```

`park` 회원(`member_id = 3`)이 탈퇴하면서 주문 내역도 함께 SOFT DELETE 하고 싶다면 다음과 같이 한다.

```sql
-- 회원 SOFT DELETE
UPDATE member SET is_deleted = TRUE WHERE member_id = 3;
-- 해당 회원의 주문도 SOFT DELETE
UPDATE orders SET is_deleted = TRUE WHERE member_id = 3;
```

```sql
-- 삭제되지 않은 주문만 조회
SELECT * FROM orders WHERE is_deleted = FALSE;
```

**[실행 결과]**

| order_id | member_id | product_name | amount | is_deleted | order_date |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 노트북 | 1500000 | 0 | 2026-01-15 10:00:00 |
| 2 | 2 | 키보드 | 150000 | 0 | 2026-01-15 10:00:00 |

`park` 회원(`member_id = 3`)의 주문 3건이 모두 보이지 않는다. 하지만 데이터는 남아 있어서 필요할 때 조회할 수 있다.

```sql
-- 관리자가 삭제된 주문 포함 전체 조회
SELECT * FROM orders;
```

**[실행 결과]**

| order_id | member_id | product_name | amount | is_deleted | order_date |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 노트북 | 1500000 | 0 | 2026-01-15 10:00:00 |
| 2 | 2 | 키보드 | 150000 | 0 | 2026-01-15 10:00:00 |
| 3 | 3 | 마우스 | 50000 | 1 | 2026-01-15 10:00:00 |
| 4 | 3 | 모니터 | 300000 | 1 | 2026-01-15 10:00:00 |
| 5 | 3 | 헤드셋 | 80000 | 1 | 2026-01-15 10:00:00 |

### 통계와 분석에 활용하기

SOFT DELETE의 또 다른 장점은 삭제된 데이터도 분석에 활용할 수 있다는 것이다.

```sql
-- 전체 매출 (삭제된 주문 포함)
SELECT SUM(amount) AS total_revenue FROM orders;
```

**[실행 결과]**

| total_revenue |
| --- |
| 2080000 |

```sql
-- 활성 주문의 매출만
SELECT SUM(amount) AS active_revenue FROM orders WHERE is_deleted = FALSE;
```

**[실행 결과]**

| active_revenue |
| --- |
| 1650000 |

```sql
-- 탈퇴한 회원의 매출 기여도 분석
SELECT
    SUM(CASE WHEN is_deleted = FALSE THEN amount ELSE 0 END) AS active_revenue,
    SUM(CASE WHEN is_deleted = TRUE THEN amount ELSE 0 END) AS churned_revenue,
    SUM(amount) AS total_revenue
FROM orders;
```

**[실행 결과]**

| active_revenue | churned_revenue | total_revenue |
| --- | --- | --- |
| 1650000 | 430000 | 2080000 |

이처럼 탈퇴한 회원의 데이터도 분석에 활용할 수 있다. HARD DELETE였다면 이런 분석이 불가능했을 것이다.
