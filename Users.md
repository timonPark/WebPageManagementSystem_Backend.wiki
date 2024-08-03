# Users
## API 설명
- 계정 다루는 API 입니다. 회원가입, 로그인, 소셜로그인 등을 가지고 있습니다
- accessToken을 발행받기 위해서 로그인과 소셜로그인을 호출해야 합니다
## API 스펙
### 소셜로그인
#### API Method: POST
#### URL: {baseURL}/social/{socialType}
```
socialType
- naver : 네이버
- kakao : 카카오
- google: 구글
```
#### Request Body
```
{
  "accessToken": {소셜 플랫폼으로 부터 발급받은 accessToken}
}
```
#### Response Body
- 성공
```
{
  "status": "success",
  "data":{
    "accessToken": {백엔드에서 발급한 accessToken}
  },
  "message": null
}
```
- 실패: 계정 삭제
```
{
  "status": "error",
  "data": null,
  "message": "해당 계정은 삭제 되었습니다"
}
```
- 실패: 휴면 계정
```
{
  "status": "error",
  "data": null,
  "message": "해당 계정은 휴면 계정입니다"
}
```
- 실패: 중복 회원가입
```
{
  "status": "error",
  "data": null,
  "message": "이미 가입되어 있는 계정입니다. 소셜로그인여부: Y, 소셜타입: naver"
}
```
- 실패: 소셜 인증실패
```
{
  "status": "error",
  "data": null,
  "message": ""소셜 kakao 인증에 실패하였습니다. accessToken: {입력한 accessToken}"
}"
}
```

### 이메일 유효성 검사
- API Method: GET
- URL: {baseURL}/social/{socialType}

### 회원가입
- API Method: POST
- URL: {baseURL}/social/{socialType}

### 로그인
- API Method: POST
- URL: {baseURL}/social/{socialType}

### ID 찾기
### 비밀번호 재설정
