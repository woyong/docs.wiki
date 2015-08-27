    POST /moments/secure
    Authorization: Bearer <token>
    Content-Type: application/json

**Request Body**

```json
{
    "pictures":["图片qiniu key"],
    "videos":[
        {
            "src": "视频qiniu key",
            "snapshot":"视频截图 qiniu key"
        }
    ]
}
```