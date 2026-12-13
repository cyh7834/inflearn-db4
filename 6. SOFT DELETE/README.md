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