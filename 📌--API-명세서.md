# 회원
## 1. 이메일 인증 요청 (이메일로 인증 코드 발송)
- Endpoint: `POST /api/v1/users/request-verification`
- Description: 사용자의 이메일로 인증 코드를 전송합니다.
- Request Parameters 
   * `email` (string, required) : 사용자의 이메일 주소
- **Request Example:**
   ```
   {
      "email": "user@example.com"
   }
   ```
#### Response:
- 성공 : 
```
{
  "code": "200-1",
  "msg": "인증번호가 이메일로 전송되었습니다."
}
```

- 실패 :
```
{
  "code": "500-1",
  "msg": "이메일 발송 실패: 오류 메시지"
}
```

***

## 2. 이메일 인증 코드 확인 (인증 코드 제출)
- Endpoint: `POST /api/v1/users/verify-email`
- Description: 사용자가 입력한 인증 코드를 확인하고 이메일 인증을 완료합니다.
- Request Body:
```
{
  "email": "user@example.com",
  "code": "A1B2C3D4"
}
```

#### Response:
- 성공 : 
```
{
  "code": "200-2",
  "msg": "이메일 인증 성공"
}
```

- 실패(인증 코드 불일치 또는 회원 정보 없음) : 
```
{
  "code": "400-2",
  "msg": "이메일 인증 실패"
}
```

***

## 3. 회원가입
- Endpoint: `POST /api/v1/users/signup`
- Description: 회원가입을 진행하며 이메일 인증을 위한 코드가 전송됩니다.
- **Request Body:**
   ```
   {
     "email": "user@example.com",
     "password": "securePassword!",
     "name": "홍길동",
     "city": "서울",
     "street": "강남대로 123",
     "zipcode": "12345"
   }
   ```
#### Response:
- 성공 : 
```
{
  "code": "200-3",
  "msg": "회원가입이 완료되었습니다.",
  "data": {
    "email": "user@example.com",
    "name": "홍길동",
    "address": {
      "city": "서울",
      "street": "강남대로 123",
      "zipcode": "12345"
    }
  }
}
```
- 실패 (이메일 중복):
```
{
  "code": "409-1",
  "msg": "이미 사용중인 이메일입니다."
}
```

***
## 4. 회원 정보 수정
### 4.1 회원 이름 변경
- Endpoint: POST /api/v1/users/modify/name
- Description: 사용자의 이름을 변경합니다.
- **Request Parameters**:
   - `email (string, required)` : 사용자 이메일
   - `newName (string, required)` : 변경할 이름
   - **Request Example**:
   ```
   {
     "email": "user@example.com",
     "newName": "김철수"
   }
   ```
- **Response**:
   ```
   {
     "code": "200-4",
     "msg": "이름이 성공적으로 변경되었습니다.",
     "data": "김철수"
   }
