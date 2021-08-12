### [POST] DAILYNOTE 삭제 (승혜)

> | 메소드 | 경로 | 짧은 설명 |
> |:---------:|:---------:|:---------:|
> | POST | /dailynote/delete | dailynote 삭제 |

### 요청 예시
```
{baseURL}/dailynote/delete
```
**성공**
* 업데이트 된 dailynote list 불러오기
```
res.redirect('/dailynote/list');
```

**실패**
* delete 실패
```
{
success : false,
message : "daily delete 오류"
}
```