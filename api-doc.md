### 一、wechat message

```
1.1 发送客服消息
```

```
post /api/wechats
```

body

```
{
    "emit": "sendCustomer",
    "message": {
        "touser": "openId",
        "msgtype": "msgtype",
        "text": {
            "content": "Hello World"
        }
    }
}
```

```
1.2 发送模板消息
```

```
post /api/wechats 
```

body

```
{
    "emit": "sendTemplate",
    "message": {
        "templateId": "templateId",
        "to": "openId",
        "url": "url",
        "data": {
            "first": {
                "value": "value ",
                "color": "color"
            }
        }
    }
}
```

