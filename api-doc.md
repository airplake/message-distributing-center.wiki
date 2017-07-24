### 一、wechat message

```
1.1 customer message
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
1.2 template message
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

### 二、sms message

```
2.1 login sms
```

```
post /api/sms?type=login
```

body

```
{
  "phone": "string"
}
```

```
2.2 template sms
```

```
post /api/smsByTemplate
```

body

```
{
  "templateid": templateid,
  "tel": "tel",
  "message": "value"
}
```

```
2.3 other sms
```

```
post /api/sms
```

body

```
{
  "phone": "string"
}
```

