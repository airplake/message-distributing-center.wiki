## Welcome to the message-distributing-center wiki!

### Purpose

This project is built for enterprise level message distributing to handle SMS, Email, WeChat and other notifications. There are some benefits by using this message distributing center to meets enterprise level demands, stability, standardization, scalability and extensibility. 

#### RabbitMQ
Enterprise level couldn't effort high lost rate of messages due to degrading of user experience and service credibility.

By using RabbitMQ, all the message should be able to temporarily queued and digest later, thus even if the consumers are too busy to handle all the notification sending task at the moment, the messages won't be lost anyway. And if the message failed to be sent by vendors, it will be requeued and resend later. 



