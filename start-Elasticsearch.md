use other users exclude root to start elasticsearch service

bin/elasticsearch -d  

[IK下载](https://github.com/medcl/elasticsearch-analysis-ik)  
安装分词器(在elasticsearch目录下)  
> bin/elasticsearch-plugin install https://github.com/medcl/elasticsearch-analysis-ik/releases/download/v5.6.9/elasticsearch-analysis-ik-5.6.9.zip  


elasticsearch.yml中需要修改network.host 为 0.0.0.0 以监听服务器所有的ip地址。