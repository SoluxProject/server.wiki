### [GET] 주간 타이머 순위 조회 (서영)

> | 메소드 | 경로 | 짧은 설명 |
> |:---------:|:---------:|:---------:|
> | GET | /timerWeek/rank | 주간 순위 조회 |

### 요청 예시
```
{baseURL}/timerWeek/rank
```

**성공**
* 주간 순위 상위 5명 출력
```
{
    "success": true,
    "data": [
        {
            "timerWeekid": "ex8",
            "recordWeek": "0000003000"
        },
        {
            "timerWeekid": "1234",
            "recordWeek": "0000000000"
        },
        {
            "timerWeekid": "ex3",
            "recordWeek": "0000000000"
        },
        {
            "timerWeekid": "ex4",
            "recordWeek": "0000000000"
        },
        {
            "timerWeekid": "ex5",
            "recordWeek": "0000000000"
        }
    ]
}
```

**실패**
* console에 오류 출력
```
console.log(err)
```
