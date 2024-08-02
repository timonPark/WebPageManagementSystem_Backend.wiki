# Users
## API 설명
- 계정 다루는 API 입니다. 회원가입, 로그인, 소셜로그인 등을 가지고 있습니다
- accessToken을 발행받기 위해서 로그인과 소셜로그인을 호출해야 합니다
## API 스펙
### 소셜로그인
- API Method: POST
- URL: {baseURL}/social/{socialType}
```
socialType
- naver : 네이버
- kakao : 카카오
- google: 구글
```

### 이메일 유효성 검사
- API Method: GET

### 회원가입
- API Method: POST

### 로그인
- API Method: POST