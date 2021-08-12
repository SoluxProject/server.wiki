### [POST] DAILYNOTE 삭제 (승혜)

> | 메소드 | 경로 | 짧은 설명 |
> |:---------:|:---------:|:---------:|
> | POST | /dailynote/delete | dailynote 삭제 |

### 요청 예시
```
{baseURL}/dailynote/delete
```
### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|:--------:|--------:|
| index | 인덱스 | Int | |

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