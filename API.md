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

### 1. 회원 가입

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

   



### 2. 회원 정보 수정

#### 2.1 이름 변경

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

#### 2.1 비밀번호 변경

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

#### 2.3 주소 변경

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

  

### 3. 회원 정보 조회

1. **나의 포인트** 메뉴를 선택한다.
2. **주문 / 배송조회** 메뉴를 선택한다.
3. **취소/반품** 메뉴를 선택한다.