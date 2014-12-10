    GET /user/moment/<id>
    Authorization: Bearer <TOKEN>

**请求参数**

| 参数名 | 类型 | 描述 |  
| ----- | ----------------- | ------------------- |  
|  id | int | **required.** Moment ID | 

**Response**

```python
{  
   "status_code":200,
   "data":{  
      "id":47,
      "created":1417754251,
      "author":{  
         "username":"rf3x4u9",
         "display_name":"woyong",
         "mobile":"18612589826",
         "email":null,
         "remark":"",
         "avatar":""
      },
      "media":[  
         {  
            …
         }
      ],
      "description":"",
      "reviews":[  

      ],
      "like":[  

      ],
      "devices":[  

      ]
   },
   "detail":"success."
}
``` 
