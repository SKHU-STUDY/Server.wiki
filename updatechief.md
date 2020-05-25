> Content-type : application/json

```http
POST study/updatechief
```

### Request
```json
{
    "token": "Q7rm0qZIVLBOfy_ZQBlX-hHOVAKILNekHnBgKnsJnqw",
    "id": 1,
    "chiefUser": {
        "id": 222,
        "userID": "D8E16B55-E859-4A6C-85A1-EECF6E658355",
        "name": "유저 1",
        "image": "https://developer.apple.com/swift/images/swift-og.png"
    }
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
