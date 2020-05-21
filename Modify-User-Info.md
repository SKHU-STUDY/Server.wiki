> Content-type : application/json

```http
POST /users/updateInfo
```

### Request

```json
{
	"token":"XgBXRlNrvB5eq72OcqqYjF9NmnbAVd5fia79qNmIL0c",
	"age": 25,
	"sex": 0,
	"nickName" : "닉네임",
	"content" : "자기소개",
	"location": "용산구",
	"image": "이미지 링크",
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
