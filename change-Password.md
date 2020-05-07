> Content-type : application/json

```http
POST /users/changePassword
```

### Request

```json
{
	"email":"123123@gmail.com",
	"password":"123123",
        "newPassword":"123123123"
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