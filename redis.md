install  

yum install redis   
yum install epel-release   
yum install redis   
redis-server &  
或者  
redis-server /etc/redis.conf  
redis-client  
config get *  

修改配置文件/etc/redis.conf  
注释127.0.0.1 以监听该机器对应的所有的ip地址  

