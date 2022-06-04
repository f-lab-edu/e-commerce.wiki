# 공통

### 1. RequestQuery

| 이름 | 타입   | 필수 | 설명                           | 비고                                               |
| ---- | ------ | ---- | ------------------------------ | -------------------------------------------------- |
| page | number | X    | page 기반 페이징 처리 파라미터 | 최소값 : 0, 최대값 : Integer.MAX_VALUE, 기본값 : 0 |
| size | number | X    | 출력할 아이템 개수             | 최소값 : 1, 최대값 5, 기본값 : 5                   |

### 2. Response Body

| 이름     | 타입    | 필수 | 설명           | 비고 |
| -------- | ------- | ---- | -------------- | ---- |
| success  | boolean | O    | 성공 여부      |      |
| response | object  | O    | 성공 응답 내용 |      |
| error    | object  | O    | 에러 응답 내용 |      |



# 회원

## 1. 회원 가입

1. URL : POST /api/v1/user

2. RequestBody

   | 이름     | 타입   | 필수 | 설명     | 비고        |
   | -------- | ------ | ---- | -------- | ----------- |
   | email    | string | O    | 이메일   | 중복 X      |
   | name     | string | O    | 이름     | -           |
   | password | string | O    | 패스워드 | 암호화 저장 |
   | address  | object | X    | 주소     | -           |

   ```json
   {
       "email": "e-commerce@ecommerce.com",
       "name": "홍길동",
       "password": "1234",
       "address": {
           "city": "서울",
           "street": "통일로",
           "zipcode": "08031"
       }
   }
   ```

3. ResponseBody

   ```json
   {
       "success": true,
       "response": {
           "email": "e-commerce@ecommerce.com",
           "name": "홍길동"
       },
       "error": null
   }
   ```

   



## 2. 회원 정보 수정

### 2.1 이름 변경

1. URL : POST /api/v1/user/{email}?type=name (수정 필요...)

2. RequestBody

   | 이름 | 타입   | 필수 | 설명 | 비고 |
   | ---- | ------ | ---- | ---- | ---- |
   | name | string | O    | 이름 | -    |

   ```json
   {
       "name" : "홍길동"
   }
   ```

3. ResponseBody

   ```json
   {
       "success" : true,
       "response" : {
           "name" : "홍길동"
       },
       "error" : null
   }
   ```

### 2.1 비밀번호 변경

1. URL : POST /api/v1/user/{email}?type=password   (수정 필요...)

2. RequestBody

   | 이름     | 타입   | 필수 | 설명     | 비고        |
   | -------- | ------ | ---- | -------- | ----------- |
   | password | string | O    | 패스워드 | 암호화 저장 |

   ```json
   {
       "password" : "1234"
   }
   ```

3. ResponseBody

   ```json
   {
       "success" : true,
       "response" : null
       "error" : null
   }
   ```

### 2.3 주소 변경

- URL : PUT /api/v1/user/{email}/address/{address_id}   (수정 필요...)

- RequestBody

  | 이름    | 타입   | 필수 | 설명 | 비고 |
  | ------- | ------ | ---- | ---- | ---- |
  | address | object | O    | 주소 |      |

  ```json
  {
      "address": {
          "city": "서울",
          "street": "국제로",
          "zipcode": "08101"
      }
  }
  ```

- ResponseBody

  ```json
  {
      "success": true,
      "response": {
          "id": "${address_id}",
          "city": "서울",
          "street": "국제로",
          "zipcode": "08101"
      },
      "error": null
  }
  ```

  

## 3. 회원 정보 조회

### 3.1 회원 포인트 조회

1. URL : GET /api/v1/user/{email}/point

2. RequestBody

   - 없음

3. ResponseBody

   ```json
   {
       "success" : true,
       "response" : {
       	"point" : 1200
       }
       "error" : null
   }
   ```

### 3.2 주문 조회

1. URL : GET /api/v1/user/{email}/order?page=0&size=5

2. RequestBody

   - 없음

3. ResponseBody

   | 이름          | 타입   | 필수 | 설명      | 비고 |
   | ------------- | :----- | ---- | --------- | ---- |
   | code          | string | O    | 주문 코드 |      |
   | description   | string | O    | 주문 설명 |      |
   | payment_price | number | O    | 결제 금액 |      |
   | status        | string | O    | 주문 상태 |      |

   ```json
   {
       "success": true,
       "response": [
           {
               "code": "20220603AAA001",
               "description": "위니아딤채 공기방울 세탁기",
               "payment_price": 429000,
               "status": "order"
           },
           {
               "code": "20220604BBB001",
               "description": "가그린 구강청결제",
               "payment_price": 15900,
               "status": "order"
           },
           {
               "code": "20220604CCC001",
               "description": "LG 17평 칸 멀티에어컨",
               "payment_price": 1491000,
               "status": "order"
           }
       ],
       "error": null
   }
   ```

### 3.3 주문 상세 조회

1. URL : GET /api/v1/user/{email}/order/{code}?page=0&size=5

2. RequestBody

   - 없음

3. ResponseBody

   3.1) reponse

   | 이름          | 타입   | 필수 | 설명           | 비고  |
   | ------------- | :----- | ---- | -------------- | ----- |
   | code          | string | O    | 주문 코드      |       |
   | description   | string | O    | 주문 설명      |       |
   | payment_price | number | O    | 결제 금액      |       |
   | status        | string | O    | 주문 상태      |       |
   | products      | object | O    | 주문 상품 정보 | 1~n건 |

   3.2) products

   | 이름        | 타입   | 필수 | 설명           | 비고                            |
   | ----------- | ------ | ---- | -------------- | ------------------------------- |
   | id          | number| O    | 상품 ID        |                                 |
   | name        | string | O    | 상품 이름      |                                 |
   | description | string | O    | 상품 설명      |                                 |
   | amount      | number | O    | 상품 주문 수량 |                                 |
   | price       | number | O    | 주문 금액      | 상품 주문 수량 x 상품 개별 금액 |

   ```json
   {
       "success": true,
       "response": {
           "code": "20220603AAA001",
           "description": "위니아딤채 공기방울 세탁기",
           "payment_price": 429000,
           "status": "order",
           "products": [
               {
                   "id" : 1,
                   "name": "위니아딤채 공기방울 세탁기",
                   "description": "위니아 공기방울 드럼 세탁기 EWD12GEW 12kg 이불빨래 중형 가정용 원룸 기숙사 세탁기",
                   "amount": 1,
                   "price": 200000
               },
               {
                   "id" : 2,
                   "name": "삼성 비스포크 무선 청소기",
                   "description": "[혜택가58만원대]삼성 비스포크 무선청소기 VS20A957D2B 청정스테이션 일체형 미드나잇블루",
                   "amount": 1,
                   "price": 229000
               }
           ]
       }
   }
   ```





# 카테고리

## 1. 카테고리 생성

1. URL : POST /api/v1/category

2. RequestBody

   | 이름      | 타입   | 필수 | 설명             | 비고 |
   | --------- | ------ | ---- | ---------------- | ---- |
   | name      | string | O    | 카테고리 이름    |      |
   | parent_id | string | X    | 상위 카테고리 ID |      |

   ```json
   {
       "name" : "육류",
       "parent_id" : 2
   }
   ```

3. ResponseBody

   ```json
   {
       "success": true,
       "response": {
           "id": 3,
           "name": "육류",
           "parent_id": 2
       },
       "error": null
   }
   ```



## 2. 카테고리 조회

1. URL : GET /api/v1/category/{category_id}

2. RequestBody

   - 없음

3. ResponseBody

   ```json
   {
       "success": true,
       "response": {
           "id": 3,
           "name": "육류",
           "parent_id": 2
       },
       "error": null
   }
   ```

   

## 3. 카테고리 전체 조회

1. URL : GET /api/v1/category?page=0&size=5

2. RequestBody

   - 없음

3. ResponseBody

   ```json
   {
       "success": true,
       "response": [
           {
               "id": 2,
               "name": "식품",
               "parent_id": null
           },
           {
               "id": 3,
               "name": "육류",
               "parent_id": 2
           }
       ],
       "error": null
   }
   ```

## 4. 카테고리 수정

1. URL : PUT /api/v1/category/{category_id}

2. RequestBody

   ```json
   {
       "name": "육류(가공)",
       "parent_id": 2
   }
   ```

3. ResponseBody

   ```json
   {
       "success": true,
       "response": {
           "id": 3,
           "name": "육류(가공)",
           "parent_id": 2
       },
       "error": null
   }
   ```

   

# 상품

## 1. 상품 등록

1. URL : POST /api/v1/product

2. RequestBody

   | 이름           | 타입   | 필수 | 설명      | 비고 |
   | -------------- | ------ | ---- | --------- | ---- |
   | name           | string | O    | 상품 이름 |      |
   | description    | string | O    | 상품 설명 |      |
   | unit_price     | number | O    | 상품 가격 |      |
   | stock_quantity | number | O    | 재고 수량 |      |
   | category_id    | number | X    | 카테고리  |      |

   ```json
   {
       "name" : "위니아딤채 공기방울 세탁기",
       "description" : "위니아 공기방울 드럼 세탁기 EWD12GEW 12kg 이불빨래 중형 가정용 원룸 기숙사 세탁기",
       "unit_price" : 200000,
       "stock_quantity" : 100,
       "category_id" : 4
   }
   ```

3. ResponseBody

   ```json
   {
       "success": true,
       "response": {
           "id": 1,
           "name": "위니아딤채 공기방울 세탁기",
           "description": "위니아 공기방울 드럼 세탁기 EWD12GEW 12kg 이불빨래 중형 가정용 원룸 기숙사 세탁기",
           "unit_price": 200000,
           "stock_quantity": 100,
           "category_id" : 4
       },
       "error": null
   }
   ```



## 2. 상품 조회

1. URL : GET /api/v1/product/{product_id}

2. RequestBody

   - 없음

3. ResponseBody

   ```json
   {
       "success": true,
       "response": {
           "id": 1,
           "name": "위니아딤채 공기방울 세탁기",
           "description": "위니아 공기방울 드럼 세탁기 EWD12GEW 12kg 이불빨래 중형 가정용 원룸 기숙사 세탁기",
           "unit_price": 200000,
           "stock_quantity": 100,
           "category_id" : 4
       },
       "error": null
   }
   ```



## 3. 상품 전체 조회

1. URL : GET /api/v1/product?page=0&size=5

2. RequestBody

   - 없음

3. ResponseBody

   ```json
   {
       "success": true,
       "response": [
           {
               "id" : 1,
               "name" : "위니아딤채 공기방울 세탁기",
               "description" : "위니아 공기방울 드럼 세탁기 EWD12GEW 12kg 이불빨래 중형 가정용 원룸 기숙사 세탁기",
               "unit_price" : 200000,
               "stock_quantity" : 100,
               "category_id" : 4
           },
           {
               "id" : 2,
               "name" : "삼성 비스포크 무선 청소기",
               "description" : "[혜택가58만원대]삼성 비스포크 무선청소기 VS20A957D2B 청정스테이션 일체형 미드나잇블루",
               "unit_price" : 229000,
               "stock_quantity" : 50,
               "category_id" : 4
           }        
       ],
       "error": null
   }
   ```



## 4. 상품 수정

1. URL : PUT /api/v1/product/{product_id}

2. RequestBody

   ```json
   {
       "name" : "위니아딤채 공기방울 세탁기",
       "description" : "위니아 공기방울 드럼 세탁기 가정용",
       "unit_price" : 150000,
       "stock_quantity" : 40,
       "category_id" : 4
   }
   ```

3. ResponseBody

   ```json
   {
       "success": true,
       "response": {
           "id": 1,
           "name": "위니아딤채 공기방울 세탁기",
           "description": "위니아 공기방울 드럼 세탁기 가정용",
           "unit_price": 150000,
           "stock_quantity": 40,
           "category_id" : 4
       },
       "error": null
   }
   ```



# 쿠폰 그룹

## 1. 쿠폰 그룹 생성

1. URL : POST /api/v1/coupon-group/{code}

2. RequestBody

   | 이름             | 타입   | 필수 | 설명                         | 비고              |
   | ---------------- | ------ | ---- | ---------------------------- | ----------------- |
   | name             | string | O    | 쿠폰명                       |                   |
   | point            | number | O    | 지급 포인트                  |                   |
   | published_amount | number | O    | 쿠폰 발행 개수               |                   |
   | valid_from_dt    | string | O    | 유효기간 시작일 (ISO format) | < 유효기간 종료일 |
   | valid_to_dt      | string | O    | 유효기간 종료일 (ISO format) | > 유효기간 시작일 |

   

   ```json
   {
     "name": "생일 축하 쿠폰",
     "point": 1000,
     "published_amount": 100,
     "valid_from_date": "2022-01-01T00:00:00.000Z",
     "valid_to_date": "2022-12-31T23:59:59.000Z",
   }
   ```

3. ResponseBody

   ```json
   {
       "success": true,
       "response": {
           "id": 1,
           "code": "BD1000",
           "name": "생일 축하 쿠폰",
           "status": "CREATED",
           "point": 1000,
           "published_amount": 100,
           "issued_amount": 0,
           "valid_from_date": "2022-01-01T00:00:00.000Z",
           "valid_to_date": "2022-12-31T23:59:59.000Z"
       },
       "error": null
   }
   ```



## 2. 쿠폰 그룹 수정

1. URL : PUT /api/v1/coupon-group/{code}

2. RequestBody

   | 이름             | 타입   | 필수 | 설명                         | 비고              |
   | ---------------- | ------ | ---- | ---------------------------- | ----------------- |
   | name             | string | O    | 쿠폰명                       |                   |
   | point            | number | O    | 지급 포인트                  |                   |
   | published_amount | number | O    | 쿠폰 발행 개수               | > 쿠폰 발급 개수  |
   | valid_from_dt    | string | O    | 유효기간 시작일 (ISO format) | < 유효기간 종료일 |
   | valid_to_dt      | string | O    | 유효기간 종료일 (ISO format) | > 유효기간 시작일 |

3. ResponseBody

   ```json
   {
       "success": true,
       "response": {
           "id": 1,
           "code": "BD1000",
           "name": "생일 축하 쿠폰",
           "status": "CREATED",
           "point": 1000,
           "published_amount": 300,
           "issued_amount": 0,
           "valid_from_date": "2022-01-01T00:00:00.000Z",
           "valid_to_date": "2022-12-31T23:59:59.000Z"
       },
       "error": null
   }
   ```



## 3. 쿠폰 그룹 발행

1. URL : PUT /api/v1/coupon-group/{code}/publish

2. RequestBody

   - 없음

3. ResponseBody

   ```json
   {
       "success": true,
       "response": {
           "id": 1,
           "code": "BD1000",
           "name": "생일 축하 쿠폰",
           "status": "PUBLISHED",
           "point": 1000,
           "published_amount": 300,
           "issued_amount": 0,
           "valid_from_date": "2022-01-01T00:00:00.000Z",
           "valid_to_date": "2022-12-31T23:59:59.000Z"
       },
       "error": null
   }
   ```

   

## 4. 쿠폰 그룹 비활성화

1. URL : PUT /api/v1/coupon-group/{code}/disable

2. RequestBody

   - 없음

3. ResponseBody

   ```json
   {
       "success": true,
       "response": {
           "id": 1,
           "code": "BD1000",
           "name": "생일 축하 쿠폰",
           "status": "DISABLED",
           "point": 1000,
           "published_amount": 300,
           "issued_amount": 0,
           "valid_from_date": "2022-01-01T00:00:00.000Z",
           "valid_to_date": "2022-12-31T23:59:59.000Z"
       },
       "error": null
   }
   ```

   

# 쿠폰

## 1. 쿠폰 다운로드

1. URL : POST /api/v1/user/{email}/coupon/{code}/download

2. RequestBody

   - 없음

3. ResponseBody

   ```json
   {
       "success": true,
       "response": {
           "id": 1,
           "code": "BD1000",
           "name": "생일 축하 쿠폰",
           "amount": 2,
           "point": 1000,
           "status": "ISSUED",
           "used_date": "2022-03-01T00:00:00.000Z",
           "valid_from_date": "2022-01-01T00:00:00.000Z",
           "valid_to_date": "2022-12-31T23:59:59.000Z",
           "member_id": 1
       },
       "error": null
   }
   ```

   

## 2. 쿠폰 사용

1. URL : PUT /api/v1/user/{email}/coupon/{code}/use

2. RequestBody

   - 없음

3. ResponseBody

   ```json
   {
       "success": true,
       "response": {
           "id": 1,
           "code": "BD1000",
           "name": "생일 축하 쿠폰",
           "amount": 2,
           "point": 1000,
           "status": "USED",
           "used_date": "2022-03-01T00:00:00.000Z",
           "valid_from_date": "2022-01-01T00:00:00.000Z",
           "valid_to_date": "2022-12-31T23:59:59.000Z",
           "member_id": 1
       },
       "error": null
   }
   ```



## 3. 보유 쿠폰 전체 조회

1. URL : PUT /api/v1/user/{email}/coupon?page=0&size=5

2. RequestBody

   - 없음

3. ResponseBody

   ```json
   {
       "success": true,
       "response": [
           {
               "id": 1,
               "code": "BD1000",
               "name": "생일 축하 쿠폰",
               "amount": 2,
               "point" : 1000,
               "status": "ISSUED",
               "used_date": null,
               "valid_from_date": "2022-01-01T00:00:00.000Z",
               "valid_to_date": "2022-12-31T23:59:59.000Z",
               "member_id": 1
           },
           {
               "id": 2,
               "code": "WC1000",
               "name": "방문 기념 쿠폰",
               "amount": 1,
               "point" : 2000,
               "status": "ISSUED",
               "used_date": null,
               "valid_from_date": "2022-01-01T00:00:00.000Z",
               "valid_to_date": "2022-12-31T23:59:59.000Z",
               "member_id": 1
           }
       ],
       "error": null
   }
   ```

   