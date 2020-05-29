> Content-type : application/json

```http
POST /study/updatestudy
```

!! token과 id를 제외하고 모든것을 바꿔넣어주면 수정이 됩니다

### Request
```json
{
    "token": "Q7rm0qZIVLBOfy_ZQBlX-hHOVAKILNekHnBgKnsJnqw",
    "id": 1,
    "name": "스위프트 스터디",
    "image": "https://developer.apple.com/swift/images/swift-og.png",
    "location": "서울 강남",
    "content": "스위프트를 공부하는 모임입니다.",
    "userLimit": 10,
    "isFine": true,
    "isEnd": false,
    "isDate": false,
    "startDate": "2019.09.06",
    "endDate": "2020.09.06",
    "studyUser": [
        {
            "id": 1,
            "name": "유저 1",
            "userID": "D8E16B55-E859-4A6C-85A1-EECF6E658355",
            "image": "https://developer.apple.com/swift/images/swift-og.png"
        }
    ],
    "category": "IT",
    "fine": {
        "attendance": 1000,
        "tardy": 1000,
        "assignment": 1000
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
