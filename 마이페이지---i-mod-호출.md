## 마이페이지 - i-mod 호출

| 메소드 | 경로          | 짧은 설명 |
| ------ | ------------- | --------- |
| POST | /mypage/reservation/{reservationIdx}/imod | i-mod 호출 |

### 요청 헤더

### Header

| 변수 | 타입 | 짧은 설명 |
| ------ | ---------------------- | --------- |
| authorization | String | 유저 토큰 |

### 응답 바디

#### i-mod 호출 성공
```json
{
    "status": 200,
    "message": "imod 호출 성공",
    "data" : [
                 "카페 발로로 이동합니다", 
                 "2019년 09월 28일", 
                 "07:46 pm"
             ]
}
```
#### 예약현황 페이지 오류
```json
{
    "status" : 400,
    "message" : "예약현황 오류"
}
```

#### 토큰 오류
```json
{
    "status" : 401,
    "message" : "토큰 오류"
}
```