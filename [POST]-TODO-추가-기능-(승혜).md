### [GET] TODO 추가 기능 (승혜)

> | 메소드 | 경로 | 짧은 설명 |
> |:---------:|:---------:|:---------:|
> | GET | /todo/insert | 새로운 todo 등록 |

### 요청 예시
```
{baseURL}/todo/insert
```

**성공**
* 업데이트 된 todo list 불러오기
```
res.redirect('/todo/list');
```

**실패**
* insert 실패
```
{
success : false,
message : "todo insert 오류"
}
```