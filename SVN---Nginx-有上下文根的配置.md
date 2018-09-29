svn 使用nginx时，如果配置了上下文，如testsvn,认证 的时候会有!符号出现，  
需要将!配置到nginx内部，即可进行带有上下文根的认证  
本配置是svn安装在windows上，nginx使用linux  

	location /testsvn {
		proxy_read_timeout 1500;
		proxy_set_header            Host $http_host;
		proxy_set_header            X-real-ip $remote_addr;
		proxy_set_header            X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_pass                  http://svnserver;
	}

	location /! {
		proxy_read_timeout 1500;
		proxy_set_header            Host $http_host;
		proxy_set_header            X-real-ip $remote_addr;
		proxy_set_header            X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_pass                  http://svnserver;
	}
