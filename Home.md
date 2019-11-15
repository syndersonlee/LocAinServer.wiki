### LocAin Server
#### 주소
```
13.125.48.35:5782/
```
* 유저페이지
   * [로그인](https://github.com/syndersonLEE/LocAinServer/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8)      /user/signin POST
   * [회원가입](https://github.com/syndersonLEE/LocAinServer/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)      /user/signup POST
   * [추가정보입력](https://github.com/syndersonLEE/LocAinServer/wiki/%EC%B6%94%EA%B0%80%EC%A0%95%EB%B3%B4%EC%9E%85%EB%A0%A5)       /user/additional POST
------
* [메인화면](https://github.com/syndersonLEE/LocAinServer/wiki/%EB%A9%94%EC%9D%B8%ED%8E%98%EC%9D%B4%EC%A7%80)      /main GET
------
* [공간상세](https://github.com/syndersonLEE/LocAinServer/wiki/%EA%B3%B5%EA%B0%84%EC%83%81%EC%84%B8)      /space/{spaceIdx} GET
   * [공간상세-예약캘린더](https://github.com/syndersonLEE/LocAinServer/wiki/%EA%B3%B5%EA%B0%84%EC%83%81%EC%84%B8---%EC%98%88%EC%95%BD-%EC%BA%98%EB%A6%B0%EB%8D%94)      /space/{spaceIdx}/calendar GET   
   * [공간상세-예약페이지](https://github.com/syndersonLEE/LocAinServer/wiki/%EA%B3%B5%EA%B0%84%EC%83%81%EC%84%B8---%EC%98%88%EC%95%BD%ED%8E%98%EC%9D%B4%EC%A7%80)      /space/{spaceIdx}/reservation GET
   * [공간상세-예약신청페이지](https://github.com/syndersonLEE/LocAinServer/wiki/%EA%B3%B5%EA%B0%84%EC%83%81%EC%84%B8---%EC%98%88%EC%95%BD%EC%8B%A0%EC%B2%AD%ED%8E%98%EC%9D%B4%EC%A7%80)      /space/{spaceIdx}/reservation POST
------
* [검색창](https://github.com/syndersonLEE/LocAinServer/wiki/%EA%B2%80%EC%83%89%EC%B0%BD)      /search GET
   * [검색리스트](https://github.com/syndersonLEE/LocAinServer/wiki/%EA%B2%80%EC%83%89%EB%A6%AC%EC%8A%A4%ED%8A%B8)      /search/result?keyword=키워드&minprice=최소가격&maxprice=최대가격&num=인원&comercial=상업적&location=위치 GET
-----
* [마이페이지](https://github.com/syndersonLEE/LocAinServer/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80)      /mypage GET
   * [마이페이지 - 찜한공간](https://github.com/syndersonLEE/LocAinServer/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80---%EC%B0%9C%ED%95%9C%EA%B3%B5%EA%B0%84) /mypage/userLike GET
   * [마이페이지 - 예약현황](https://github.com/syndersonLEE/LocAinServer/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80---%EC%98%88%EC%95%BD%ED%98%84%ED%99%A9)     /mypage/reservation/{reserveIdx} GET 
   * [마이페이지 - i-mod 예약 페이지](https://github.com/syndersonLEE/LocAinServer/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80-i-mod-%EC%98%88%EC%95%BD-%ED%8E%98%EC%9D%B4%EC%A7%80)     /mypage/reservation/{reservationIdx}/imod GET
   * [마이페이지 - i-mod 호출 페이지](https://github.com/syndersonLEE/LocAinServer/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80---i-mod-%ED%98%B8%EC%B6%9C)     /mypage/reservation/{reservationIdx}/imod POST
------
* [좋아요/취소 요청](https://github.com/syndersonLEE/LocAinServer/wiki/%EC%A2%8B%EC%95%84%EC%9A%94-%EC%B7%A8%EC%86%8C-%EC%9A%94%EC%B2%AD) /like/{reservationIdx} POST

