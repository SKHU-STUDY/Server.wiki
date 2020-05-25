> Content-type : application/json

```http
POST /users/exit
```

~~~json
{
	"token":"WuVNeuz3vbhzx1xJlXTEYE9MCZM6OfGeVC_p_SpJYEA"
}
~~~

### Response

> Success : 200

~~~json
{
    "status": 200,
    "message": "성공"
}
~~~

> Success : 200

~~~json
{
    "status": 411,
    "message": "Token 토큰이 효력을 잃었습니다."
}
~~~