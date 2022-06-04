# 1. 회원 가입

## A. USE CASE

1. 회원 가입 메뉴를 선택한다.
2. 회원 가입 폼에 정보를 기입한다.
   - 이메일
   - 이름
   - 비밀번호 / 비밀번호 확인
   - 주소

## B. API

- **URL : POST /api/v1/user**

- **RequestBody**

  | 이름     | 타입   | 필수 | 설명     | 비고        |
  | -------- | ------ | ---- | -------- | ----------- |
  | email    | string | O    | 이메일   | 중복 X      |
  | name     | string | O    | 이름     | -           |
  | password | string | O    | 패스워드 | 암호화 저장 |
  | address  | object | X    | 주소     | -           |

  ```json
  {
      "email" : "e-commerce@ecommerce.com",
      "name" : "홍길동",
      "password" : "1234",
      "address" : {
          "city" : "서울",
          "street" : "통일로",
          "zipcode" : "08031"
      }
  }
  ```

- **ResponseBody**

  ```json
  {
      "success" : true,
      "response" : {
          "email" : "e-commerce@ecommerce.com",
      	"name" : "홍길동"
      },
      "error" : null
  }
  ```

---



# 2. 회원 정보 수정

## A. USE CASE

1. 회원 정보 메뉴를 선택한다.
2. 비밀번호를 입력한다.
3. 변경하고자하는 메뉴를 선택한다.
   - 이름 변경
   - 비밀번호 변경
   - 주소 변경

## B. API

- **이름 변경**

- **URL : PUT /api/v1/user/{email}/name??????????? (url 수정필요)**

- **RequestBody**

  | 이름 | 타입   | 필수 | 설명 | 비고 |
  | ---- | ------ | ---- | ---- | ---- |
  | name | string | O    | 이름 | -    |

  ```json
  {
      "name" : "홍길동"
  }
  ```

- **ResponseBody**

  ```json
  {
      "success" : true,
      "response" : {
          "name" : "홍길동"
      },
      "error" : null
  }
  ```



- **비밀번호 변경**

- **URL : PUT /api/v1/user/{email}/password(수정필요)**

- **RequestBody**

  | 이름     | 타입   | 필수 | 설명     | 비고        |
  | -------- | ------ | ---- | -------- | ----------- |
  | password | string | O    | 패스워드 | 암호화 저장 |

  ```json
  {
      "password" : "1234"
  }
  ```

- **ResponseBody**

  ```json
  {
      "success" : true,
      "response" : null
      "error" : null
  }
  ```



- **주소 변경**

- **URL : PUT /api/v1/user/{email}/address/{address_id}(수정필요)**

- **RequestBody**

  | 이름    | 타입   | 필수 | 설명     | 비고        |
  | ------- | ------ | ---- | -------- | ----------- |
  | address | object | O    | 패스워드 | 암호화 저장 |

  ```json
  {
      "address" : {
      	"city" : "서울",
          "street" : "국제로",
          "zipcode" : "08101"
      }
  }
  ```

- **ResponseBody**

  ```json
  {
      "success" : true,
      "response" : {
          "id" : "${address_id}",
      	"city" : "서울",
          "street" : "국제로",
          "zipcode" : "08101"
      }
      "error" : null
  }
  ```



---

# 3. 회원 정보 조회

## A. USE CASE

1. **나의 포인트** 메뉴를 선택한다.
2. **주문 / 배송조회** 메뉴를 선택한다.
3. **취소/반품** 메뉴를 선택한다. (아직 작성 안함)



## B. API

- **나의 포인트 조회**

- **URL : GET /api/v1/user/{email}/point**

- **RequestBody**

  - 없음

- **ResponseBody**

  ```json
  {
      "success" : true,
      "response" : {
      	"point" : 1200
      }
      "error" : null
  }
  ```



- **주문 / 배송 조회**

- **URL : GET /api/v1/user/{email}/order?page=0&size=5**

- **RequestBody**

  - 없음

- **ResponseBody**

  ```json
  {
      "success": true,
      "response": [
          {
              "id": 1,
              "code": "20220603AAA001",
              "description": "위니아딤채 공기방울 세탁기",
              "order_price": 429000,
              "status": "order"
          },
          {
              "id": 2,
              "code": "20220604BBB001",
              "description": "가그린 구강청결제",
              "order_price": 15900,
              "status": "order"
          },
          {
              "id": 3,
              "code": "20220604CCC001",
              "description": "LG 17평 칸 멀티에어컨",
              "order_price": 1491000,
              "status": "order"
          }
      ],
      "error": null
  }
  ```



- **주문 상세 조회**
- **URL : GET /api/v1/user/{email}/order/{order_id}?page=0&size=5**

- **RequestBody**

  - 없음

- **ResponseBody **

  1. response 필드

     | 이름        | 타입   | 필수 | 설명           | 비고  |
     | ----------- | :----- | ---- | -------------- | ----- |
     | code        | string | O    | 주문 코드      |       |
     | description | string | O    | 주문 설명      |       |
     | order_price | number | O    | 결제 금액      |       |
     | status      | string | O    | 주문 상태      |       |
     | products    | object | O    | 주문 상품 정보 | 1~n건 |

  2. products 필드

     | 이름        | 타입   | 필수 | 설명      | 비고                       |
     | ----------- | ------ | ---- | --------- | -------------------------- |
     | id          | string | O    | 상품 ID   |                            |
     | name        | string | O    | 상품 이름 |                            |
     | description | string | O    | 상품 설명 |                            |
     | amount      | number | O    | 주문 수량 |                            |
     | price       | number | O    | 주문 금액 | 주문 수량 x 상품 개별 금액 |

     ```json
     {
         "success": true,
         "response": {
             "code": "20220603AAA001",
             "description": "위니아딤채 공기방울 세탁기",
             "order_price": 429000,
             "status": "order",
             "products": [
                 {
                     "id" : "MCS01",
                     "name": "위니아딤채 공기방울 세탁기",
             		"description": "위니아 공기방울 드럼 세탁기 EWD12GEW 12kg 이불빨래 중형 가정용 원룸 기숙사 세탁기",
                     "amount": 1,
                     "price": 200000
                 },
                 {
                     "id" : "AMD01",
                     "name": "삼성 비스포크 무선 청소기",
                     "description": "[혜택가58만원대]삼성 비스포크 무선청소기 VS20A957D2B 청정스테이션 일체형 미드나잇블루",
                     "amount": 1,
                     "price": 229000
                 }
             ]
         }
     }
     ```

     

  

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





