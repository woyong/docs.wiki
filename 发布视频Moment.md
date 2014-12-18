    POST /user/moment/video
    Authorization: Bearer <Token>

*请求参数*

| 参数名 | 类型 | 描述 |  
| ----- | ----------------- | ------------------- |  
| ids | string | 设备集合, 多个设备username以','隔开 |  
| desc | string | moment描述 |  
| slug | string | **required.** moment 唯一标识 |
| video | string | **required.** 上传到七牛存储上的key |
| snapshot | string | **required.** 视频第一帧图片，需要先上传到七牛， 然后通过callback url通知api服务器 |
    