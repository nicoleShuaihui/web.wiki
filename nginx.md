# nginx: directory index of “xxx“ is forbidden

查看日志/usr/local/var/log/nginx/error.log，发现报错信息为：
directory index of "xxx" is forbidden

报错根因：直接使用IP地址和端口号访问时，需要指定index，如果未指定，出现该报错。

这时候，可以在/etc/nginx/nginx.conf中添加配置：
autoindex on; # 自动索引

这样再次访问的时候，就会列出所有的资源索引。

PS：修改/etc/nginx/nginx.conf后，记得重启服务才能生效。

