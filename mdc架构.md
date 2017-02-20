![message distributing center mdc design diagram 1](https://cloud.githubusercontent.com/assets/7462849/21214532/2bace6f6-c2d6-11e6-8ee7-c1d94eb94793.png)  

# 说明  
+ rabbitmq公用类  

    > 集成在mdc的项目中，只需要提供publish和consume方法。具体用哪个服务商，在consume方法中通过config配置，require不同的module包，实现其功能  

+ module包  

    > 每个服务商例如短信(阿里大于，创世漫道),email(smtp)等等都需要单独写成一个module。 并且发送的方法名保持一致。  

+ consume服务  
   
    > 集成在mdc的consume文件夹下，只是单独的consume，业务的实现逻辑其实都是在rabbitmq的类中实现。
