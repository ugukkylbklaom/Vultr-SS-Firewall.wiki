### 1、安装Nginx (此教程系统为Centos 7)
```
yum -y install nginx
#安装Nginx
```

### 2、新建启动文件
```
vim /etc/init.d/nginx;
#按i编辑，黏贴下列文件的内容
#文件地址 https://github.com/ugukkylbklaom/Vultr-SS-Firewall/blob/master/nginx
#按esc 输入 :wq 推出并保存

sudo chmod +x /etc/init.d/nginx;
#赋予读写权限
```

### 3、配置文件更改
```
vim /etc/nginx/nginx.conf

user A;
#在第5行
#更改使用账户，让非root账户运行Ningx，此处为A

#按i编辑，把下列加到http那段中，第25行开始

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
#设置IP白名单和黑名单，确保vps安全
#若只允许IP_1登陆并禁止除此外的所有IP
#设置成allow IP_1; deny all;

    server {
        listen       port default_server;
        listen       [::]:port default_server;
        server_name  _;
        root         /var/www;
        auth_basic "Private Property";
        auth_basic_user_file /etc/nginx/.nginx_wd;
        charset utf-8,gbk;
...
}
#修改server段如上
#开放/var/www索引，修改端口，把port按需修改，例如1234，并需要账户密码才能登陆
#按esc 输入 :wq 推出并保存
```

### 4、修改fastcgi.conf
```
vim /etc/nginx/fastcgi.conf
#按i编辑，17行改成如下
#fastcgi_param SERVER_SOFTWARE nginx;
#隐藏Nginx版本号，增加安全性
#按esc 输入 :wq 推出并保存
```
### 5、新建登陆账户与密码
```
yum install httpd-tools -y;
#安装相关工具

htpasswd -c /etc/nginx/.nginx_wd A
#给登陆账户A设置密码，账户名可更换
#照着屏幕提示来
#/etc/nginx/.nginx_wd为密码所在文件
```

### 6、设置权限
```
chmod 004 /etc/nginx/.nginx_wd;
chattr +i /etc/nginx/.nginx_wd;
chattr +i /etc/nginx;
#权限相关详细内容见 https://www.freebsd.org/doc/zh_CN.UTF-8/books/handbook/permissions.html
```

### 7、启动Nginx
```
/etc/init.d/nginx start
# 启动Nginx
```

### 8、设置iptables
```
iptables -I INPUT X -p tcp --dport XXXX -j ACCEPT
#开放INPUT端口，在第3步server中开放，X表示INPUT表中的位置，XXX表示端口

iptables -I OUTPUT X -p tcp --sport XXXX -j ACCEPT
#开放OUTPUT端口，在第3步server中开放，X表示第几条，XXX表示端口

iptables -L -nv --line-number
#查看是否开启，在各表中的位置是否正确

service iptables save
#保存iptables的更改

#至此已经完成设置，用location中允许的IP尝试登陆，在浏览器地址栏中输入vps_IP:开放端口
#会弹出登录框，输入5中设置的账户名与密码
#回车登陆
```

### 9、其他命令
```
/etc/init.d/nginx reload
#重启Nginx
tail -fn 50 /var/log/nginx/error.log
#查看错误日志
tail -fn 50 /var/log/nginx/access.log
#查看登陆日志
echo > /var/log/shadowsocks.log
echo > /var/log/nginx/access.log
#清空
yum -y remove nginx
#卸载Nginx
```
