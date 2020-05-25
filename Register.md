
> Content-type : application/json

```http
POST /users/register
```

### Reference
> 이메일 길이 : 6 ~ 50 자
<br> 비밀번호 길이 : 6 ~ 18 자
<br>

### Request
```json
{
    "email": "oh.junhyeon95@gmail.com", 
    "password": "password"
}
```

### Response
> Status : 200
```json
{
    "status": 200,
    "message": "성공",
    "data": {
        "accessToken": "81SA1hNwiOfPe-w_rkiWgej8Fp84rYiT1iqHUqVarv8",
        "userID": "885433F2-3A51-4E1B-ADE1-F5E313BA1DDD"
    }
}
```
> Status : 200
: 계정길이 초과시
```json
{
    "status": 400,
    "message": "계정의 길이를 초과되었습니다."
}
```
> Status : 200
: 계정 길이가 짧을 시
```json
{
    "status": 400,
    "message": "계정의 길이가 짧습니다."
}
```
> Status : 200
: 비밀번호 길이 초과시
```json
{
    "status": 400,
    "message": "비밀번호의 길이가 초과되었습니다."
}
```
> Status : 200
: 비밀번호 길이가 짧을시
```json
{
    "status": 400,
    "message": "비밀번호의 길이가 짧습니다."
}
```
