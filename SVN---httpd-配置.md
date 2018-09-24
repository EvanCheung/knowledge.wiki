https://blog.csdn.net/d_yang/article/details/2947670  
https://www.cnblogs.com/eastson/p/6051269.html  


# Linux svn httpd 

安装必要地组件  

> yum -y install subversion  
> yum -y httpd  
> yum -y mod_dav_svn  

配置：  
在linux中一般程序和数据都是放在/var文件夹下  
svn需要相关的认证(passwd)和权限控制(authz) 文件名可以自己定  
创建用户名密码文件  
> touch /var/yourdomainname/svnrepo/passwd  
创建用户  
> htpasswd /var/youdomainname/svnrepo/passwd zhangsan  
   
> cat /var/yourdomainname/svnrepo/passwd  

创建用户可访问的项目配置文件  
 > <font color=#0099ff size=12 face="宋体">touch /var/yourdomainname/svnrepo/authz</font>  

编辑用户权限配置

> vim /var/yourdomainname/svnrepo/authz  

	[groups]
	admin = zhangsan,lisi

	[/]
	@admin = rw

	[repository:/dushbase]
	@admin = rw

	[repository:/dushserv]
	@admin = rw  


> vim /etc/httpd/conf.d/subversion.conf   

	LoadModule dav_svn_module     modules/mod_dav_svn.so
	LoadModule authz_svn_module   modules/mod_authz_svn.so

	<Location /svn>
	    DAV svn
	    SVNParentPath /var/yourdomainname/svnrepo
	    AuthType Basic
	    AuthName "Authorization SVN"
	    AuthUserFile /var/yourdomainname/svnrepo/passwd
	    AuthzSVNAccessFile /var/yourdomainname/svnrepo/authz
	    Require valid-user
	</Location>


> service http start/restart