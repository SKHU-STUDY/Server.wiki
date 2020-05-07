> Content-type : application/json

```http
POST /users/updateInfo
```

### Request

```json
{
	"token":"WuVNeuz3vbhzx1xJlXTEYE9MCZM6OfGeVC_p_SpJYEA",
	"age": 25,
	"sex": 0,
	"nickName" : "닉네임",
	"location": "강남",
	"picImage": "이미지 링크",
	"category": ["IT","Swift","Vapor"]
}
```

### Response

> Success : 200

```
{
    "status": 200,
    "message": "성공！"
}
```
