> Content-type : application/json

```http
POST users/login
```

### Request
```json
{
    "email": "oh.junhyeon95@gmail.com",
    "password": "password"
}
```


### Response
> Success : 200
```json
{
    "status": 200,
    "message": "성공",
    "data": {
        "accessToken": "lKlcT_lR6mObKWVBhqyQ2V3fILmacRSlllB20WaxfIA",
        "userID": "885433F2-3A51-4E1B-ADE1-F5E313BA1DDD"
    }
}
```
