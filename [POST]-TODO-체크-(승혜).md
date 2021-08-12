### [POST] TODO 체크 (승혜)

> | 메소드 | 경로 | 짧은 설명 |
> |:---------:|:---------:|:---------:|
> | POST | /todo/check | todo check 기능 |

### 요청 예시
```
{baseURL}/todo/check
```
### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|:--------:|--------:|
| index | 인덱스 | Int | |

**성공**
* 업데이트된 todo list 불러오기
```
redirect('/todo/list');
```
**실패**
* check 오류
```
{
success: false,
message : "todo check to 1 오류"
}
```
* uncheck 오류
```
{
success: false,
message : "todo check to 0 오류"
}
```