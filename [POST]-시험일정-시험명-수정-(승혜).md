### [POST] 시험일정 시험명 수정 (승혜)

> | 메소드 | 경로 | 짧은 설명 |
> |:---------:|:---------:|:---------:|
> | POST | /manage/changeSub | 시험명 변경 |

### 요청 예시
```
{baseURL}/manage/changeSub
```
### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|:--------:|--------:|
| index | 인덱스 | Int | |
| subject | 과목명 | String | 시험명 |


**성공**
* 업데이트 된 시험일정 목록 불러오기
```
res.redirect('/manage/list');
```

**실패**
* 내용 변경 실패
```
{
success : false,
message : '시험일정 시험명 변경 오류'
}
```