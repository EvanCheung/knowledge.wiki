> yum -y remove git  

> yum -y install perl cpio autoconf tk zlib-devel libcurl-devel openssl-devel expat-devel gettext-devel perl-ExtUtils-MakeMaker automake gcc  

> cd /usr/local/src; wget https://github.com/git/git/archive/v2.11.1.tar.gz  

> tar zxf v2.11.1.tar.gz && cd git-2.11.1  

> autoconf && ./configure && make && make install  