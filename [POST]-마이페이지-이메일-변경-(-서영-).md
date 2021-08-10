### [POST] 마이페이지 이메일 변경 ( 서영 )

> 서영
> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | POST | /mypage/changeEmail | 이메일 변경 |

### 요청 예시
```
{baseURL}/mypage/changeEmail
```
### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| newEmail | 새 이메일 | String | |

### 성공
```
{
    "success": true,
    "message": "email 변경 완료"
}
```
### 실패

* 서버 오류
```
{
    "result": false,
    "message": "email 변경 오류입니다."
}
```