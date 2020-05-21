> Content-type : application/json

```http
GET /users/getUserInfo
```

### Request

```json
{
	"token":"WuVNeuz3vbhzx1xJlXTEYE9MCZM6OfGeVC_p_SpJYEA",
}
```

### Response

> Success : 200

```json
{
    "status": 200,
    "message": "요청이 성공했습니다.",
    "data": {
        "userID": "8BAF606E-2E65-4419-A765-C31D479EC908",
        "location": "용산구",
        "content": "123",
        "id": 1,
        "age": 25,
        "image": "이미지 링크",
        "sex": 0,
        "nickName": "닉네임",
        "userCategory": [
            "IT",
            "Swift",
            "Vapor"
        ]
    }
}```
