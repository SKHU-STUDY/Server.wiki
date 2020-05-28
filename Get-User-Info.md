> Content-type : application/json

```http
GET /users/getUserInfo
```

### Param

|token|9xIJSIxbTCWRx-vThrthxITXJMdwlzOj2s1eIYZgGkU|
|----|----|


### Response

> Status : 200 - 사용자 정보를 안넣었을 시
```json
{
    "status": 200,
    "message": "요청이 성공했습니다.",
    "data": {
        "userID": "E6D78EA4-08A7-4C9C-9322-77687A780947",
        "location": "용산구",
        "content": "자기소개",
        "id": 1,
        "age": 25,
        "image": "image.jpg",
        "like": [
            {
                "studyID": 2,
                "studyName": "스위프트 스터디",
                "studyCategory": "IT"
            },
            {
                "studyID": 2,
                "studyName": "스위프트 스터디",
                "studyCategory": "IT"
            }
        ],
        "sex": 0,
        "nickName": "닉네임",
        "userCategory": [
            "IT",
            "Swift",
            "Vapor"
        ]
    }
}
```

> Status : 200

```json
{
    "status": 400,
    "message": "사용자 정보가 없습니다"
}
```
