### [POST] 시험일정 관리 추가 (승혜)

> | 메소드 | 경로 | 짧은 설명 |
> |:---------:|:---------:|:---------:|
> | POST | /manage/insert | 시험일정 관리 추가 |

### 요청 예시
```
{baseURL}/manage/insert
```

### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| date | 날짜 | Date | |
| subject | 과목(시험명) | String | |

**성공**
* 업데이트 된 시험일정 관리 목록 불러오기
```
res.redirect('/manage/list');
```

**실패**
* insert 실패
```
{
success : false,
message : '시험일정 추가 오류'
}
```