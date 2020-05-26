>  Content-type : application/json

```http
GET /study/search
```

### Param

|Field|변수타입|목적|
|----|----|----|
|token|String|토큰값|
|name|String|검색어|

### Response

> Success : 200

```json
{
    "status": 200,
    "message": "요청이 성공했습니다.",
    "data": [
        {
            "userLimit": 10,
            "id": 17,
            "category": "IT",
            "fine": {
                "tardy": 1000,
                "attendance": 1000,
                "assignment": 1000
            },
            "wantUser": [],
            "chapter": [],
            "isEnd": false,
            "location": "서울 강남",
            "image": "https://developer.apple.com/swift/images/swift-og.png",
            "studyUser": [
                {
                    "id": 1,
                    "userID": "D8E16B55-E859-4A6C-85A1-EECF6E658355",
                    "name": "유저 1",
                    "image": "https://developer.apple.com/swift/images/swift-og.png"
                }
            ],
            "isFine": true,
            "createdAt": "2020-05-26T15:28:41Z",
            "name": "가나다라마바사",
            "content": "스위프트를 공부하는 모임입니다."
        }
    ]
}```
