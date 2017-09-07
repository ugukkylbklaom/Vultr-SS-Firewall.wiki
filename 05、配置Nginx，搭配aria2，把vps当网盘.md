### 1、安装Nginx (此教程系统为Centos 7)
```
yum -y install nginx
#安装Nginx
```

### 2、新建启动文件
```
vim /etc/init.d/nginx;
#按i编辑，黏贴该文件的内容
#文件地址 https://github.com/ugukkylbklaom/Vultr-SS-Firewall/blob/master/nginx
#按esc 输入 :wq 推出并保存

sudo chmod +x /etc/init.d/nginx;
#赋予读写权限
```

### 3、配置文件更改
```
vim /etc/nginx/nginx.conf
#按i编辑，把下列加到http那段中

    server_tokens      off;
    sendfile            on;
    tcp_nopush          on;
    tcp_nodelay         on;
    keepalive_timeout   65;
    types_hash_max_size 2048;
    charset utf-8,gbk;
    autoindex on;
    autoindex_exact_size off;
    autoindex_localtime on;
#显示文件时间 显示文件大小单位M 显示目录 隐藏版本号，文字编码为utf-8等

allow IP; 
deny IP;
#加入到location段中
#设置IP白名单和黑名单
#若只允许IP_1登陆并禁止除此外的所有IP
#设置成allow IP_1; deny all;
```