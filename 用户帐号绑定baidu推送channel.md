    POST /baidu/push
    Authorization: Bearer <Token>

**请求参数**

| 参数名 | 类型 | 描述 |  
| ----- | ----------------- | ------------------- |  
| user_id | string | **required.** 百度推送应用端'user_id'字段 |  
| channel_id | string | **required.** 百度推送应用端'channel_id'字段 |  
| pkg | string | **required** 应用包名, 目前是针对Android应用设计，如果是ios, 请设置cc.songshu.ios.gallery |