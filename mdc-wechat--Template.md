api 

```javascrpt
post /api/wechat
```

```javascrpt
{
    "queue":"wechat",  // 唯一
    "templateId": "",  //模板id
    "to": "openid",   // openid
    "url": "https://www.baidu.com",  // 链接url
    "data": {
        "city": {
            "value": "Shanghai", // 模板参数
            "color": "#000"
        }
    }
}
```


dev url = http://dev-yedian.chinacloudapp.cn:3001
