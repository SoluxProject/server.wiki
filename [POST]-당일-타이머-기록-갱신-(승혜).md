### [POST] 당일 타이머 기록 갱신 (승혜)

> | 메소드 | 경로 | 짧은 설명 |
> |:---------:|:---------:|:---------:|
> | POST | /timerDay/update | timerDay record 갱신 |

### 요청 예시
```
{baseURL}/timerDay/update
```

**성공**
* update된 개인 timerDay list 불러오기
```
res.redirect('/timerDay/list');
```

**실패**
* token 만료
```
{
status : 401
success : false,
message : "token이 유효하지 않습니다."
}
```
