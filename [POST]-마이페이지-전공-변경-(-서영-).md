### [POST] 마이페이지 이메일 변경 ( 서영 )

> 서영
> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | POST | /mypage/changeMajor | 이메일 변경 |

### 요청 예시
```
{baseURL}/mypage/changeMajor
```
### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| newMajor | 새 전공 | String | |

### 성공
```
{
    "success": true,
    "message": "major 변경 완료"
}
```
### 실패

* 서버 오류
```
{
    "result": false,
    "message": "major 변경 오류."
}
```