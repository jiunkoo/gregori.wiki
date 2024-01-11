# 1. member 테이블

## 1.1. 정의

|Key|이름|설명|타입|Null|기본값|
|--|--|--|--|--|--|
|PK|id|테이블 인덱스|bigint|||
||name|회원 이름|varchar(255)|||
||email|회원 이메일|varchar(255)|||
||password|회원 비밀번호|varchar(255)|||
||status|회원 상태|varchar(255)||기본: ACTIVATE <br/> 기타: DEACTIVATE|
||authority|회원 권한|varchar(255)| |기본: GENERAL_MEMBER <br/> 기타: SELLING_MEMBER|
||created_at|회원 가입 날짜|timestamp||current_timestamp|
||updated_at|회원 수정 날짜|timestamp||current_timestamp|

* 스프링 시큐리티 관점에서 member와 authority의 분리가 필요할지는 고민 필요

## 1.2. 스키마

```sql
CREATE TABLE members (
  id         BIGINT       AUTO_INCREMENT PRIMARY KEY NOT NULL,
  name       VARCHAR(255) NOT NULL,
  email      VARCHAR(255) NOT NULL,
  password   VARCHAR(255) NOT NULL,
  status     VARCHAR(255) NOT NULL,
  authority  VARCHAR(255) NOT NULL,
  created_at TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

# 2. Refresh Token 테이블

## 1.1. 정의

|Key|이름|설명|타입|Null|기본값|
|--|--|--|--|--|--|
|PK|id|테이블 인덱스|bigint|||
||refresh_token_key|토큰 키|varchar(255)|||
||refresh_token_value|토큰 값|varchar(255)|||
||created_at|토큰 생성 날짜|timestamp||current_timestamp|
||updated_at|토큰 수정 날짜|timestamp||current_timestamp|

## 2.2. 스키마

```sql
CREATE TABLE refresh_tokens (
  id                  BIGINT       AUTO_INCREMENT NOT NULL PRIMARY KEY,
  refresh_token_key   VARCHAR(255) NOT NULL,
  refresh_token_value VARCHAR(255) NOT NULL,
  created_at          TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at          TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

# 3. Seller 테이블

## 3.1. 정의

|Key|이름|설명|타입|Null|기본값|
|--|--|--|--|--|--|
|PK|id|테이블 인덱스|bigint|||
|FK|member_id|회원 인덱스|bigint|||
||business_number|사업자 등록번호|varchar(255)|||
||business_name|사업장 이름|varchar(255)|||
||status|셀러 상태|varchar(255)||기본: OPERATING <br/> 기타: CLOSED|
||created_at|셀러 생성 날짜|timestamp||current_timestamp|
||updated_at|셀러 수정 날짜|timestamp||current_timestamp|

- 판매자를 seller로 명명한다.
  - 사업장 운영의 측면에서는 business_owner이나 물건을 판매하는 판매자의 역할에 집중했음
- seller:member는 N:1의 관계를 가진다.
  - 사업자 등록번호:사업장은 1:1 관계
  - 한 명의 회원은 여러 개의 사업자 등록번호를 가질 수 있음
  - 회원이 새로운 사업장 때문에 여러 개의 계정을 관리하는 건 비효율적

## 3.2. 스키마

```sql
CREATE TABLE sellers (
  id              BIGINT AUTO_INCREMENT NOT NULL PRIMARY KEY,
  member_id       BIGINT                NOT NULL,
  business_number VARCHAR(255)          NOT NULL,
  business_name   VARCHAR(255)          NOT NULL,
  status          VARCHAR(255)          NOT NULL,
  created_at      TIMESTAMP             NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at      TIMESTAMP             NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT,
  CONSTRAINT fk_sellers_member_id FOREIGN KEY (member_id) REFERENCES member(id)
);
```

# 4. Product 테이블

## 4.1. 정의

|Key|이름|설명|타입|Null|기본값|
|--|--|--|--|--|--|
|PK|id|테이블 인덱스|bigint|||
|FK|seller_id|셀러 인덱스|bigint|||
||name|상품 이름|varchar(255)|||
||price|상품 가격|bigint|||
||inventory|상품 재고|bigint|||
||status|상품 상태|varchar(255)||기본: PRE_SALE <br/> 기타: ON_SALE, END_OF_SALE|
||created_at|상품 생성 날짜|timestamp||current_timestamp|
||updated_at|상품 수정 날짜|timestamp||current_timestamp|

- 상품을 product로 명명한다.
  - item은 범용적인 개념이고, product은 상거래의 상품을 의미함
- product:seller는 N:1의 관계를 가진다.
  - 셀러는 여러 개의 상품을 등록할 수 있음

## 4.2. 스키마

```sql
CREATE TABLE products (
  id         BIGINT AUTO_INCREMENT NOT NULL PRIMARY KEY,
  seller_id  BIGINT                NOT NULL,
  name       VARCHAR(255)          NOT NULL,
  price      BIGINT                NOT NULL,
  inventory  BIGINT                NOT NULL,
  status     VARCHAR(255)          NOT NULL,
  created_at TIMESTAMP             NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP             NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  CONSTRAINT fk_products_seller_id FOREIGN KEY (seller_id) REFERENCES sellers(id)
);
```

# 5. Order 테이블

## 5.1. 정의

|Key|이름|설명|타입|Null|기본값|
|--|--|--|--|--|--|
|PK|id|테이블 인덱스|bigint|||
|FK|member_id|회원 인덱스|bigint|||
||order_number|주문 번호|varchar(255)|||
||payment_method|지불 방법|varchar(255)|||
||payment_amout|지불 금액|bigint|||
||delivery_cost|배송비|bigint|||
||status|주문 상태|varchar(255)||기본: ORDER_COMPLETED <br/> 기타: ORDER_CANCELED|
||created_at|주문 생성 날짜|timestamp||current_timestamp|
||updated_at|주문 수정 날짜|timestamp||current_timestamp|

## 5.2. 스키마

```sql
CREATE TABLE orders (
  id             BIGINT       AUTO_INCREMENT PRIMARY KEY NOT NULL,
  member_id      BIGINT       NOT NULL,
  order_number   VARCHAR(255) NOT NULL,
  payment_method VARCHAR(255) NOT NULL,
  payment_amount BIGINT       NOT NULL,
  delivery_cost  BIGINT       NOT NULL,
  status         VARCHAR(255) NOT NULL,
  created_at     TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at     TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT,
  CONSTRAINT fk_orders_member_id FOREIGN KEY (member_id) REFERENCES members(id)
);
```

# 6. Order Details 테이블

## 6.1. 정의

|Key|이름|설명|타입|Null|기본값|
|--|--|--|--|--|--|
|PK|id|테이블 인덱스|bigint|||
|FK|order_id|주문 인덱스|bigint|||
|FK|product_id|상품 인덱스|bigint|||
||product_name|상품 이름|varchar(255)|||
||product_price|상품 금액|bigint|||
||product_count|지불 금액|bigint|||
||status|주문 상세 상태|varchar(255)||기본: PAYMENT_COMPLETED <br/> 기타: SHIPMENT_PREPARATION, SHIPPED, DELIVERED|
||created_at|주문 상세 생성 날짜|timestamp||current_timestamp|
||updated_at|주문 상세 수정 날짜|timestamp||current_timestamp|

## 6.2. 스키마

```sql
CREATE TABLE order_details (
  id            BIGINT       AUTO_INCREMENT PRIMARY KEY NOT NULL,
  order_id      BIGINT       NOT NULL,
  product_id    BIGINT       NOT NULL,
  product_name  VARCHAR(255) NOT NULL,
  product_price BIGINT       NOT NULL,
  product_count BIGINT       NOT NULL,
  status        VARCHAR(255) NOT NULL,
  created_at    TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at    TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  CONSTRAINT fk_order_details_order_id FOREIGN KEY (order_id) REFERENCES orders(id),
  CONSTRAINT fk_order_details_product_id FOREIGN KEY (product_id) REFERENCES products(id)
);
```
