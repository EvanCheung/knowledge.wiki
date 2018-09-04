yum -y install subversion  

修改httpd  

<Location /svn>
DAV svn
#SVNPath /home/svn
SVNParentPath /home/svn
 
` # # Limit write permission to list of valid users.`  
`# <LimitExcept GET PROPFIND OPTIONS REPORT>`  
`# # Require SSL connection for password protection.`  
`# # SSLRequireSSL`  
`#`  
`AuthType Basic`  
`AuthName "Authorization SVN"`  
`AuthzSVNAccessFile /home/svn/conf/authz`  
`AuthUserFile /home/svn/conf/http_passwd`  
`Require valid-user`  
`# </LimitExcept>`  
 
`</Location>`  
