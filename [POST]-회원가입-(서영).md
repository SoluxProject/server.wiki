### [POST] 회원가입 (서영)

> 서영 - `Issue #3`
> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | POST | /auth/join | 회원가입 |

### 요청 예시
```
{baseURL}/auth/join 
```
### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| id | 아이디 | String | |
| name | 이름 | String | |
| email | 이메일 | String | |
| major | 전공 | String | |
| pw | 비밀번호 | String | |
| tel | 전화번호 |String | |

### 성공
```
{
    "success": true,
    "message": "회원가입 성공"
}
```
### 실패
* 이미 존재하는 아이디
```
{
    "success": false,
    "message": "이미 존재하는 id 입니다."
}
```
