### [GET] 개인 타이머 list 보여주기 (승혜)

> | 메소드 | 경로 | 짧은 설명 |
> |:---------:|:---------:|:---------:|
> | GET | /timerDay/list | timerDay list 조회 |

### 요청 예시
```
{baseURL}/timerDay/list
```

**성공**
* tiemr Day list 존재
```
[
    {
        "timerDayid": "ex8",
        "recordDay": "0000002400"
    }
]
```

* timer Day list 없음
```
{ 
success: true, 
message: '아직 기록된 timer record 없음' 
}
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
* list select 오류
```
{ 
success: false, 
message: 'timer list 오류' 
}
```
