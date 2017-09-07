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

### 3、修改配置文件
```
vim /etc/init.d/nginx;
#按i编辑

server {
     listen 0.0.0.0:自定义端口;
     resolver 8.8.8.8;
     location / {
         set $upstream_host $host;
     if ($request_uri ~ "^/announce.*") {
             return 403;
         }
         if ($request_uri ~ "^.*torrent.*") {
             return 403;
         }
         proxy_set_header Host $upstream_host;
         proxy_pass http://$upstream_host;
         proxy_buffering off;
     }
 }
#修改server段如上
#按esc 输入 :wq 推出并保存
```

### 4、启动Nginx
```
/etc/init.d/nginx start
# 启动Nginx