### api 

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

### tempalte

* 下单成功
```
[您好，您已经成功预定{{ktv.DATA}}，开始时间为{{start.DATA}}，持续{{continue.DATA}}小时。请按时到店，凭借订单详情中的二维码到前台验证，如果有任何问题，请拨打夜点客服电话400-650-7351]。[NightPlus]
```

* 商家确认有房
```
预定已受理通知 您的KTV预定订单商家已确认 商户：{{merchant.DATA}} 时间：{{time.DATA}} 人数：{{num.DATA}}人 类型：{{type.DATA}} 到场后点击此消息，凭二维码验证即刻获取预定包房及套餐
```