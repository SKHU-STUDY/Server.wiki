> Content-type : application/json

```http
POST /users/updateInfo
```

### Request

```json
{
    "token": "JTElSO01x4IMBUcbqT-zp3WkbMemMu4Rf7LXLV1JhQY",
    "age": 25,
    "sex": 0,
    "nickName": "닉네임",
    "content": "자기소개",
    "location": "용산구",
    "image": "이미지 링크",
    "category": [
        "IT",
        "Swift",
        "Vapor"
    ]
}
```

### Response

> Success : 200

```json
{
    "status": 200,
    "message": "요청이 성공했습니다.",
    "data": {
        "userID": "6175B9AF-6CAC-489F-925A-5ACD36757DDE",
        "location": "용산구",
        "content": "자기소개",
        "id": 1,
        "age": 25,
        "image": "image.jpg",
        "like": [],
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
