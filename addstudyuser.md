> Content-type : application/json

```http
POST /study/addstudyuser
```

### Request
```json
{
	"token":"oqblAcPzj75TCGo6qckv0a6JYfkm59oXN6M8LOCBmoI",
	"id": 1,
	"deleteUserIndex": 0,
	"studyUser": [{
		"id": 1,
		"name": "유유저",
		"userID": "D8E16B55-E859-4A6C-85A1-EECF6E658355",
		"image": "123123"
	}]
}
```


### Response
> Success : 200

```json
{
    "status": 200,
    "message": "요청 성공"
}
```
