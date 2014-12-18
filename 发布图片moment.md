    POST /user/moment/pic
    Authorization: Bearer <Token>

*请求参数*

| 参数名 | 类型 | 描述 |  
| ----- | ----------------- | ------------------- |  
| ids | string | 设备集合, 多个设备username以','隔开 |  
| desc | string | moment描述 |  
| slug | string | **required.** moment 唯一标识 |  
| photo | string | **required.** moment图片key集合, 多个key以','隔开|  
| audio | string | moment 语音描述, 目前只支持一个 |  