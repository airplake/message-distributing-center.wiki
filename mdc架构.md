![message distributing center mdc design diagram 1](https://cloud.githubusercontent.com/assets/7462849/21214532/2bace6f6-c2d6-11e6-8ee7-c1d94eb94793.png)  

# 说明  
+ rabbitmq公用类  

    > 集成在mdc的项目中，只需要提供publish和consume方法。具体用哪个服务商，在consume方法中通过config配置，require不同的module包，实现其功能
