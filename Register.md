
> Content-type : application/json

```http
POST /users/register
```

### Request
```json
{
	"email":"123123@gmail.com",
	"password":"123123",
}
```

### Response
> Success : 200
```json
{
    "status": 200,
    "message": "성공",
    "data": {
        "accessToken": "RsIhKMF-MHmdUeGBNTZOKmcu0j1g8CdynGh-NyPaAqs",
        "userID": "AF70896A-E522-4E95-A504-3F8A13035C2F"
    }
}
```
