    GET /user/moment
    
**请求参数**

| 参数名 | 类型 | 描述 |  
| ----- | ----------------- | ------------------- |  
| moment_id | string | 指定moment id |  
| username | string | 发布者username |  
| id | string | 接收者username |
| page_size | string | 每页显示数量|  
| page | string | 页数 |
| tstp | long | 最新的moment时间 |

---  
1.moment_id不为空， 返回指定moment id的Moment， 这时参数username/id无效.

2.moment id不存在的情况下, 

  如果username为空，id不为空， 则返回所有发送给id的Moment.

  如果id为空, username不为空， 则返回username发布的所有Moment. 

  如果username/id都为空, 如果请求的user是设备，就返回所有发送给请求设备的Moment. 如果请求的user是普通
  用户, 则返回所有联系人发送的Moment（包括自己发的）即TimeLine.