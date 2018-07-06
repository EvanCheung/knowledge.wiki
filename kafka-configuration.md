1. start server in daemon method  
> kafka-server-start.sh -daemon config/server.properties &  

2. ssl for kafka invocation  
[ssl for kafka](https://blog.csdn.net/jsjsjs1789/article/details/53161985)  


3. 云服务器中的多ip地址，外网不能调用  
修改server.properties文件  
> listeners=PLAINTEXT://内网IP地址:9092  
* listeners 必须使用内网IP地址，否则不能正常启动  

> advertised.listeners=PLAINTEXT://x.x.x.x:9092  

x.x.x.x 表示外网的IP地址  

> zookeeper.connect=localhost:2181  

4. kafka具体配置参数说明  
[kafka配置说明](https://blog.csdn.net/tototuzuoquan/article/details/73430874)  

  
  
  
Growing up   
need to understand :  
1.Streaming Platform's capablilities   
2.Kafka's scenaria  
3.Kafka's base concepts  
4. 4 core apis
Problems on 7.6.2018  
1)What's the usage of record's key?  
2)effectively constant with respect to data size  