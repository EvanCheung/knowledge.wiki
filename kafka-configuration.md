1. start server in daemon method  
> kafka-server-start.sh -daemon config/server.properties &  

2. ssl for kafka invocation  
[ssl for kafka](https://blog.csdn.net/jsjsjs1789/article/details/53161985)  


3. 云服务器中的多ip地址，外网不能调用  
#listeners=PLAINTEXT://:9092  
advertised.listeners=PLAINTEXT://x.x.x.x:9092  
zookeeper.connect=localhost:2181  