    POST /oauth2/access_token

**请求参数**

| 参数名 | 类型 | 描述 |  
| ----- | ----------------- | ------------------- |  
| client_id | string | **required.** 客户端id |  
| client_secret | string | **required.** 客户端secret |  
| grant_type | string | **required.** password |  
| username | string | **required.** 用户名 |  
| password | string | **required.** 密码 |  

**Response**
```python
{  
   "access_token":"8ed5fec5846e4cd850ff92937d4a423b2ef159d5",
   "token_type":"Bearer",
   "expires_in":2591999,
   "scope":"read"
}
```

---
说明: client_id=1c9ffe11bcd58be38daf & client_secret=dc45f8768c4e8bd795562a92481d79013a96aa1d