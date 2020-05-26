>  Content-type : application/json

```http
DELETE /study/delete
```

### Param

|Field|변수타입|목적|
|----|----|----|
|token|String|토큰값|
|id|Int|삭제 할 스터디 아이디값|

### Response

> Success : 200

```json
{
    "status": 200,
    "message": "삭제가 완료되었습니다."
}
```
