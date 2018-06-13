> yum -y install mariadb mariadb-server
> 'yum -y install mysql-server
'cd /usr/share/mysql
'mysql_install_db


mysql> SET PASSWORD FOR 'root'@'localhost' = PASSWORD('newpass');

/etc/my.cnf
lower-case-table-name=1
