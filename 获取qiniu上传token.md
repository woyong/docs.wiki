    POST /qiniu/uptoken
    Authorization: Bearer <Token>

**请求参数**

| 参数名 | 类型 | 描述 |  
| ----- | ----------------- | ------------------- |  
| url | string | 七牛需要回调的业务服务器url |  
| body | string | 回调url的参数, 以k1=v1&k2=v2形式上传 |  
| expires | int | token过期有效期（单位:秒, 默认3600秒） |  

---
七牛编程模型请[参考][ref]
[ref]:http://developer.qiniu.com/docs/v6/api/overview/programming-model.html