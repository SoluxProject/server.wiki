### [POST] TODO 삭제 (승혜)

> | 메소드 | 경로 | 짧은 설명 |
> |:---------:|:---------:|:---------:|
> | POST | /todo/delete | 등록된 todo 삭제 |

### 요청 예시
```
{baseURL}/todo/delete
```
### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|:--------:|--------:|
| index | 인덱스 | Int | |


**성공**
* 업데이트 된 todo list 불러오기
```
res.redirect('/todo/list');
```

**실패**
* delete 삭제
```
{
success : false,
message : "delete 오류"
}
```