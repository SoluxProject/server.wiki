[GET] 마이페이지 유저 정보 조회 ( 서영 )

> 서영
> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | GET | /mypage/info | 유저 정보 조회 |

### 요청 예시
```
{baseURL}/mypage/info
```

### 성공
```
{
    "success": true,
    "data": [
        {
            "id": "ex4",
            "name": "ex4",
            "email": "ex4@naver.com",
            "major": "IT",
            "pw": "$2b$12$jPn6vdrc.WwW.4J49vNfMOEclJZQxVxKMGkKWvDQRR239/6Cz1J4S",
            "tel": "111"
        }
    ]
}
```