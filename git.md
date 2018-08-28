> yum -y remove git  
或者   
> yum -y remove git-all  

> wget https://github.com/git/git/archive/v2.18.0.tar.gz (具体的版本视实际情况而定)  
   
> tar -xvf v2.18.0.tar.gz   

> cd git2.18.0    

> make configure  
**_若无autoconf ，则需要 yum -y install autoconf_  
**_若报zlib错，则需要  
yum -y install zlib-devel  
若报asciidoc错，则需要  
yum -y install asciidoc  
yum -y install xmlto
yum -y install book2x
yum install epel-release_


'$ tar -zxf git-2.0.0.tar.gz  

'$ cd git-2.0.0  
$ make configure  
$ ./configure --prefix=/usr  
$ make all doc info  
$ sudo make install install-doc install-html install-info  
[dtd error](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=709158)  

> `sudo vim ~/.bash_profile`  

> `(in an empty line insert)`  
> `export XML_CATALOG_FILES=/usr/local/etc/xml/catalog`  

> `save & exit`  

> `. ~/.bash_profile`  


其实很简单：  
yum -y install git-all  
$ git clone git://git.kernel.org/pub/scm/git/git.git  (这是升级)  