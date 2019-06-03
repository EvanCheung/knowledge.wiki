### 1. Install MYSQL from remote url  
> yum -y install mariadb mariadb-server  
> yum -y install mysql-server  
> cd /usr/share/mysql  
> mysql_install_db  

To change user's password correctly :  
> mysql> SET PASSWORD FOR 'root'@'localhost' = PASSWORD('newpass');  

### 2. To avoid table's name case sensitive   
modify configuration in the following file:  
/etc/my.cnf  
...
* lower_case_table_name=1  
...  
restart mysql  
* mysqladmin -u xxx -p shutdown   
after db started , check the variable like following :+1:   
* mysql>show variables like 'lower%';  

### 3. Export & Import DATABASE  
To export database:  
> mysqldump -u username -p dbname > filepath;  

To import database:  
> mysql -u username -p dbname < filepath;  

### 4.MariaDB Installation  
本地安装：  
sudo yum localinstall platform-and-version-specific-package-name.rpm  



## MariaDB 从tar包安装  
1. 解压后需要执行scripts/mysql_install_db  
2. 启动mysqld或者mysqld_safe  
3. 使用 mysqladmin -u root password 'xxxx' 给root 用户设置密码   

