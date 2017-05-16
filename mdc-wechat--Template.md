### api 

```javascrpt
post /api/wechat
```

```javascrpt
{
    "queue":"wechat-wechat",  // 唯一
    "templateId": "",  //模板id
    "to": "openid",   // openid
    "url": "https://www.baidu.com",  // 链接url
    "data": {
        "ktv": {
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
```
[您好，您已经成功预定UFO-KTV，开始时间为2017年04月26日17：00，持续1小时。请按时到店，凭借订单详情中的二维码到前台验证，如果有任何问题，请拨打夜点客服电话400-650-7351]。[NightPlus]
```
```
templateId:t1wCDHOxamWxbpk0BbshCJ1m-9gx1GyymEE-j6Aivyc
```
* 商家确认有房
```
预定已受理通知 您的KTV预定订单商家已确认 商户：{{merchant.DATA}} 时间：{{time.DATA}} 人数：{{num.DATA}}人 类型：{{type.DATA}} 到场后点击此消息，凭二维码验证即刻获取预定包房及套餐
```
```
预定已受理通知
您的KTV预定订单商家已确认
商户：UFO-KTV
时间：2017-04-26 17：00：00
人数：5-12人
类型：中包
到场后点击此消息，凭二维码验证即刻获取预定包房及套餐
```
```
templateId:RPJDHgCopY3lQ6b6PuZpKHdE3tanW6IkNOMKttmDNwQ
```
* 无房
```
抱歉，您已经预定的{{ktv.DATA}},开始时间为{{start.DATA}}，持续时间为{{continue.DATA}}小时，因预定房间已满，所以预定不成功。请尝试选择其他时段或者其他KTV。您已经绑定的兑酒券将在5分钟内返还到您的账户中，下次预定还可使用。感谢您对夜点的支持。如果有任何问题，请拨打夜点客服电话400-650-7351.[夜点]
```
```
抱歉，您已经预定的UFO-KTV,开始时间为2017年04月26日17：00，持续时间为1小时，因预定房间已满，所以预定不成功。请尝试选择其他时段或者其他KTV。您已经绑定的兑酒券将在5分钟内返还到您的账户中，下次预定还可使用。感谢您对夜点的支持。如果有任何问题，请拨打夜点客服电话400-650-7351.[夜点]
```
```
templateId:OWih3RxYxjy7T-ors88IolzrBJfsyNEcq7ytFl6dzRQ
```
* 核销成功_1
```
您好，您已经成功兑换{{commodity.DATA}}，兑换时间：{{time.DATA}}，如有任何问题，请联系客服电话400-650-7351
```
```
您好，您已经成功兑换普通百威啤酒1罐，兑换时间：2017-04-26 17：00，如有任何问题，请联系客服电话400-650-7351
```
```
templateId:nS3pcowmWmsHz-CIwStQX6VCAZJ_19b999Z8Mu4Zlbo
```
* 核销成功_3
```
您好，您预定的{{ktv.DATA}}开始时间为：{{start.DATA}}确认成功。祝您欢唱愉快！
```
```
您好，您预定的UF0-KTV开始时间为：2017-04-26 17：00：00中包确认成功。祝您欢唱愉快！
```
```
templateId:JPjESToAHbY19TiUdrTTRs_geKJZmNmqu5bwKX4tTVU
```