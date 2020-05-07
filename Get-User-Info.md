> Content-type : application/json

```http
POST /users/getUserInfo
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
        "userID": "1F881DAD-0740-4FE1-8800-D876F16894D8",
        "location": "강남",
        "id": 1,
        "age": 25,
        "picLink": "이미지 링크",
        "sex": 0,
        "nickName": "닉네임",
        "userCategory": [
            "IT",
            "Swift",
            "Vapor"
        ]
    }
}
```
