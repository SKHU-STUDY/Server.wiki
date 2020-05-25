> Content-type : application/json

```http
POST /users/changePassword
```

### Request

```json
{
    "email": "oh.junhyeon95@gmail.com",
    "password": "password",
    "newPassword":"newpassword"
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
> Success : 200

```
{
    "status": 421,
    "message": "사용자가 없습니다."
}
```


> Success : 200

```
{
    "status": 422,
    "message": "비밀번호가 올바르지 않습니다."
}
```


