> Content-type : application/json

```http
POST /sendEmail
```

### Request

```json
{
	"email": "123123@gmail.com",
	"myName" : "StudyTogether",
	"subject" : "이메일 인증",
	"text" : "인증번호를 입력해주세요"
}
```

### Response

> Success : 200

```json
{
    "status": 200,
    "message": "발신에 성공했습니다.",
    "data": {
        "state": true,
        "email": "123123@gmail.com",
        "sendTime": "2020-05-07 18:22:11"
    }
}
```
