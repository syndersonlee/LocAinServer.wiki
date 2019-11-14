## 마이페이지 - i-mod 예약 페이지

| 메소드 | 경로          | 짧은 설명 |
| ------ | ------------- | --------- |
| GET | /mypage/reservation/{reservationIdx}/imod | imod 호출 페이지 |

### 요청 헤더

### Header

| 변수 | 타입 | 짧은 설명 |
| ------ | ---------------------- | --------- |
| authorization | String | 유저 토큰 |

### 응답 바디

#### imod 예약 페이지 성공
```json
{
    "status": 200,
    "message": "imod 예약 페이지 성공",
    "data" : {
                 "currentLocation" : "인천광역시 웅앵웅 어쩌구",
                 "targetLocation" : "카페 발로 : 인천광역시 중구"
             }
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