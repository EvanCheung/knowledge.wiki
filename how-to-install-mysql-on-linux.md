> yum -y install mariadb mariadb-server  
> yum -y install mysql-server  
> cd /usr/share/mysql  
> mysql_install_db  


* mysql> SET PASSWORD FOR 'root'@'localhost' = PASSWORD('newpass');  

modify configuration in the following file:  
/etc/my.cnf  
...
* lower-case-table-name=1  
...  
restart mysql  
* mysqladmin -u xxx -p shutdown   
after db started , check the variable like following :+1:   
* mysql>show variables like 'lower%';  

