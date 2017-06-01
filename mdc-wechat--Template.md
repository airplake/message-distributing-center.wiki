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
        "ktv": {
            "value": "Shanghai", // 模板参数
            "color": "#000"
        }
    }
}
```


dev url = http://dev-api.chinacloudapp.cn:3001

### tempalte

* 下单成功
```
您好，您已经成功预定{{ktv.DATA}}，开始时间为{{start.DATA}}，持续{{continue.DATA}}小时。请按时到店，凭借订单详情中的二维码到前台验证，如果有任何问题，请拨打夜点客服电话400-650-7351。[夜点]
```
```
[您好，您已经成功预定UFO-KTV，开始时间为2017年04月26日17：00，持续1小时。请按时到店，凭借订单详情中的二维码到前台验证，如果有任何问题，请拨打夜点客服电话400-650-7351]。[夜点]
```
```
templateId:ktHaA9NdIj-IV-ec7jsCR-R_GaF4LhdlMk9QEBYpAZQ
```
* 预定已受理通知
```
您的KTV预定订单商家已确认。
 商户：{{merchant.DATA}} 
时间：{{time.DATA}} 
类型：{{type.DATA}} 
{{notice.DATA}}
```
```
您的KTV预定订单商家已确认
商户：UFO-KTV
时间：2017-04-26 17：00：00
类型：中包5-12人
到场后点击此消息，凭二维码验证即刻获取预定包房及套餐
```
```
templateId:lc9SBuYpQ7VLdvwNGGaRIwVE-ychiTG5RgfzjrJblsg

```

```
Production
templateId (NightPlus): W0SD6fOrDlSc763b19cndjvA82naKNvGy9NAGLZrjSo

标题：预定成功通知

{{first.DATA}}
客户姓名：{{keyword1.DATA}}
客户手机：{{keyword2.DATA}}
提交时间：{{keyword3.DATA}}
预定详情：{{keyword4.DATA}}
{{remark.DATA}}
```
* 无房
```
抱歉，您已经预定的{{ktv.DATA}},开始时间为{{start.DATA}}，因预定房间已满，所以预定不成功。请尝试选择其他时段或者其他KTV。您已经绑定的兑酒券将在5分钟内返还到您的账户中，下次预定还可使用。感谢您对夜点的支持。如果有任何问题，请拨打夜点客服电话400-650-7351.[夜点]
```
```
抱歉，您已经预定的UFO-KTV,开始时间为2017年04月26日17：00，因预定房间已满，所以预定不成功。请尝试选择其他时段或者其他KTV。您已经绑定的兑酒券将在5分钟内返还到您的账户中，下次预定还可使用。感谢您对夜点的支持。如果有任何问题，请拨打夜点客服电话400-650-7351.[夜点]
```
```
templateId:YlEbgFCfc6a4XuMakqjpOJ5ak7AbB5zHwmTfd1BcbIo
```
* 核销成功
```
您好，您已经成功兑换{{commodity.DATA}}，兑换时间：{{time.DATA}}，如有任何问题，请联系客服电话400-650-7351
```
```
您好，您已经成功兑换普通百威啤酒1罐，兑换时间：2017-04-26 17：00，如有任何问题，请联系客服电话400-650-7351
```
```
templateId:jrZO75ydI8yCZcs1-d9zb3i0zjE38ix4h_yUx2JAYzY
```
* 核销成功
```
您好，您预定的{{ktv.DATA}}开始时间为：{{start.DATA}}确认成功。祝您欢唱愉快！
```
```
您好，您预定的UF0-KTV开始时间为：2017-04-26 17：00：00中包确认成功。祝您欢唱愉快！
```
```
templateId:g8VDEc1rxLpJUuVONHMMS9mWQQrK4ZZCbhTkWaj9jI0
```