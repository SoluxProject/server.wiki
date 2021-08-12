### [POST] DAILYNOTE 추가 기능 (승혜)

> | 메소드 | 경로 | 짧은 설명 |
> |:---------:|:---------:|:---------:|
> | POST | /dailynote/insert | 새로운 dailynote 등록 |

### 요청 예시
```
{baseURL}/dailynote/insert
```
### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| date | 날짜 | Date | |
| content | 내용 | String | |
| subject | 과목 | String | |

**성공**
* 업데이트 된 dailynote list 불러오기
```
res.redirect('/dailynote/list');
```

**실패**
* insert 실패
```
{
success : false,
message : "dailynote insert 오류"
}
```