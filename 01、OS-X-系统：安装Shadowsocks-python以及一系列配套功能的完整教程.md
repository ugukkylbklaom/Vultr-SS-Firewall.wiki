

**注册、支付：**
###  1、注册Paypal 

以下以带visa标识的信用卡为例，其他卡等同, 选Paypal是可以避免信用卡盗刷，万一被盗刷，Paypal的赔付速度也是很快的

注册[Paypal](https://paypal.com)时选择买家(外币转换手续费不用你支付，由卖家支付)，绑定信用卡/借记卡

在我的账户中上方可以看到账户状态，显示未认证(找不到的用ctrl+f搜索“未认证”)，进行认证

绑定你的信用卡/借记卡，Paypal会从你的信用卡/借记卡扣除小额的费用，等2-3天美元账单入账后，你会从入账单中看到4 位数的 code，在Paypal中输入4 位数的 code就认证完成了

注意：若绑定的是银联借记卡，则需要：

```
点击右上角的齿轮(设置)->点击 上方的付款->点击 管理预核准付款->点击 设置可用资金来源

->勾选该银联借记卡->点击 兑换选项->选择 在给我的账单中使用卖家列出的币种->提交
```


### 注册Vultr 

**简介：5刀起冲，不足1月按小时收费，$0.004/h起，也就是$2.5/月，按照vps搭建完成到删除这段时间来计费，不足1h按1h计算。独享1 Gbps带宽，搭配SSD，配置好Nginx可做网盘，可在线看mp4。亦可建立快照，快照覆盖后IP会更换，所以不怕被墙，重新搭建可以选择已有快照，方便。**

**目前活动：** 仅限信用卡和paypal支付，比特币和支付宝暂不支持此活动

### 失效 【  1) 新用户注册，充值就送25美金，金额有效期1年】

[活动1链接](https://www.vultr.com/?ref=7585495)

### 失效【 2)新用户注册，充多少送多少活动，最高送100美金。活动码：VULTRMATCH】

[活动2链接](https://www.vultr.com/?ref=7585495)  

### 失效【3)新用户注册，送50美金。有效期30天】

[活动3链接](https://www.vultr.com/promo/try50/?ref=7796119-4F)

### 有效 4)新用户注册，送100美金。有效期30天

[活动4链接](https://www.vultr.com/?ref=8374546-6G)

点击上述有效的活动链接，进入官网，点Creat Account注册，设置完密码后进入支付页面，

在左边选择信用卡或者[Paypal](https://paypal.com)，自动满足活动3，

选择充值额度，点击 Link Credit Card 或者 Pay with Paypal 


### 2、部署：

支付完毕后，回到Vulrt的界面，点击右侧的＋号，部署(deploy)一个新的VPS(虚拟服务器)。名字自己取，IP选择日本，操作系统选择**CentOS 7**，套餐选$5/月的($2.5的仅支持IPV6，无法使用)。点生成，之后跳转到管理页面，当显示绿色的running时，该VPS就部署好了，点击该VPS，进入管理页面，可以看到VPS的IP，在VPS管理页面点那个眼睛，可以看到你的ROOT账户的密码。

### 3、服务器端操作：打开terminal_1

```
ssh root@IP_address
#利用SSH登陆 ROOT账户，然后输入yes，输入密码，密码在此台vps管理页面的Password:
#点击后面两个正方形，复制密码，粘贴到terminal_1(密码不会显示)，直接回车。
#当光标变成[ROOT@vultr ~]就说明当前你用ROOT账户登录VPS成功，
#通过@vultr 前的字母来判定当前是哪个账户

useradd A
#建立非ROOT账户，A

passwd A
#为A设置密码，输入两次,此时ROOT账户和非ROOT账户置成功了，
#在ROOT账户下可利用su A转到非ROOT账户

echo -e "\nA ALL=(ALL) ALL\n" >> /etc/sudoers; tail -3 /etc/sudoers
#赋予A sudo 权限
#在A账户下利用 sudo su 可以转到ROOT账户
#利用control+D来推出账户

systemctl disable firewalld
#移除firewall

yum -y install iptables-services
#安装防火墙

systemctl enable iptables
#加入系统

yum -y install vim
#安装编辑器vim

rm -rf /etc/localtime; ln -s /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
#把vps时间设定成北京时间
#用命令 date 查看

```

### 4、客户端操作：另开一个terminal_2，

为A账户设置SSH Key

```
ssh-keygen -t rsa
#在本地生成SSH Key 密钥

Generating public/private rsa key pair.
 
Enter file in which to save the key (/user/.ssh/id_rsa):
#回车，路径默认为括号中的内容
 
Created directory '/user/.ssh '
 
Enter passphrase (empty for no passphrase):
#输入调用私钥时需要的密码
 
Enter same passphrase again:
#确认密码
 
Your identification has been saved in /user/.ssh/id_rsa. #私钥 地址
Your public key has been saved in /user/.ssh/id_rsa.pub. #公钥 地址
The key fingerprint is:
05:71:53:92:96:ba:53:20:55:15:7e:5d:59:85:32:e4 root@test
The key's randomart image is:
+--[ RSA 2048]----+
| o o ..      	|
| . o oo.+ .  	|
| o.+... =    	|
| ...o        	|
| o S         	|
| .             | 
|             	|
|             	|
+-----------------+

chmod 700 ~/.ssh
#对~/.ssh设置700权限，这里不赘述权限相关的内容，有兴趣的同学可以自己查资料

chmod 600 /user/.ssh/id_rsa 
#对私钥赋予 600 的权限，user是自己电脑的用户名

brew install ssh-copy-id
#安装ssh-copy-id工具

ssh-copy-id -i /user/.ssh/id_rsa.pub A@IP_address
#把公钥 /user/.ssh/id_rsa.pub
#上传到账户 A 中的 /home/A/.ssh/authorized_keys
 
The authenticity of host 'XXXXXX (XXXXXXX)' can't be established.
RSA key fingerprint is XXXXXXXXXXXXXXXXXXXXXXXXXXXXX
Are you sure you want to continue connecting (yes/no)? #输入yes

Warning: Permanently added 'XXXXXXXX' (RSA) to the list of known hosts. user@XXXXXXXX's password:  Now try logging into the machine, with "ssh 'user@XXXXXX'", and check in: 
~/.ssh/authorized_keys  to make sure we haven't added extra keys that you weren't expecting.
```

### 5、服务器端操作：回到terminal_1

设置服务器端公钥的权限

```
chmod 400 /home/A/.ssh/authorized_keys
#将authorized_keys 的权限设置为对拥有者只读，其他用户没有任何权限
 
chattr +i /home/A/.ssh/authorized_keys
#保证 authorized_keys 的权限不会被改掉
 
chattr +i /home/A/.ssh
#设置 ~./ssh 的 immutable 位权限，
#防止重命名 ~/.ssh ，然后新建新的 ~/.ssh 目录和 authorized_keys 文件 攥改密码
```

### 6、新建一个terminal_3

检验A是否能够用SSHKey登陆，因为SSH可重复登陆VPS，所以不用关闭原有的terminal_1

```
ssh -i  /Users/.ssh/id_rsa  A@XXXXX
#尝试登陆，若成功就关闭terminal_3
```

### 7、服务器端操作：回到terminal_1

```
vim /etc/ssh/sshd_config
#编辑 config 文件，按i编辑

利用滚轮或方向键下翻，确保各条目所示的状态和下面对应
(去掉注释符号#及注释内容，右下角数字表示光标位置，1，1表示第一行第一列，通过方向键移动光标)

将 #Port 22改为                    Port XXXX    #改默认端口为XXX，XXX为数字，第18行
PermitRootLogin                    no           #禁止 ROOT 通过SSH登陆，第50行
RSAAuthentication                  yes          #允许 RSA 认证，第55行
PubkeyAuthentication               yes          #允许公钥认证，第56行
PermitEmptyPasswords               no           #禁止空密码登陆，第79行
PasswordAuthentication             no           #禁止密码登陆，第80行
ChallengeResponseAuthentication    no           #禁止使用任何的密码登陆，第84行

按 esc 退出编辑，输入:wq  
#保存并退出 sshd_config

chkconfig iptables on 
#将 iptables 加入到系统服务，随系统启动而启动

service iptables start 
#直接启动 iptables 服务

iptables -I INPUT -p tcp --dport XXXX -j ACCEPT
iptables -I OUTPUT -p tcp --sport XXXX -j ACCEPT
#开放刚才改掉的端口，以免以后无法登陆A账户和ROOT账户，XXX表示之前设置的端口

service iptables save  
#保存更改

service iptables restart
#重启iptables

service sshd restart
##重启 SSH

#iptables命令示例
#iptables -D INPUT 5    #删除INPUT 中第五条规则
#iptables -I INPUT 6    #新建规则插入到INPUT中 为第6条
```

### 8、客户端操作：回到terminal_2

在本机设置 config 文件方便 SSH-Key 登陆

```
vim ~/.ssh/config  
#在私钥所在的.ssh 文件夹内新建一个 config 文件
 
按 i 编辑，复制以下内容
Host          vps                       #这个名字随意，感觉像调用函数
HostName      IP_address                #IP 地址，即VPS的域名
Port          XXXXX                     #服务器端开放的 ssh 端口，第 7 步中改的端口
User          A                         #登录的用户名
IdentityFile  ~/.ssh/id_rsa            #使用的密钥文件密钥文件，本地私钥地址

按 esc 退出编辑，输入:wq 退出并保存。

ssh vps
#输入ssh vps来验证能否登陆A，若成功登陆则关闭terminal_2
```

### 9、服务器端操作：返回terminal_1

设置fail2ban，防止暴力破解

```
sudo su 
#输密码，转回ROOT，密码在第3步中已设置

yum -y install epel-release; yum -y install fail2ban
#安装fail2ban

cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
#复制配置文件

vim /etc/fail2ban/jail.local
#按i编辑配置文件

[DEFAULT]  #找到第41行，之后对照修改成下面的样子

# "ignoreip" can be an IP address, a CIDR mask or a DNS host. Fail2ban will not
# ban a host which matches an address in this list. Several addresses can be
# defined using space separator.
ignoreip = 127.0.0.1

# "bantime" is the number of seconds that a host is banned.
bantime  = 3600

# A host is banned if it has generated "maxretry" during the last "findtime"
# seconds.
findtime  = 600

# "maxretry" is the number of failures before a host get banned.
maxretry = 3

#找到223行，回车，黏贴下面的内容，其中XXX第7步中修改后的端口

[ssh-iptables]
enabled  = true
filter   = sshd
action   = iptables[name=SSH, port=xxx, protocol=tcp]
           sendmail-whois[name=SSH, dest=root, sender=fail2ban@example.com]
logpath  = /var/log/secure
maxretry = 10

按 esc 退出编辑，:wq  #保存并退出

chkconfig --level 23 fail2ban on; service fail2ban start
#启动 fail2ban

iptables -L -nv --line-number
#查看是否启动，正常启动则如下所示
#num   pkts bytes target     prot opt in     out     source               destination         
#1     1922  189K f2b-SSH    tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            tcp dpt:第七步中的端口

```

### 10、服务器端操作：terminal_1

VPS端安装Shadowsocks

```
yum -y install python-setuptools && easy_install pip; yum -y install libevent; yum -y install python-devel; pip install gevent; yum -y install openssl-devel; yum -y install swig; yum -y install gcc; pip install M2Crypto; pip install shadowsocks
##安装python-setuptools，easy_install pip，libevent，python-devel，
##gevent，openssl-devel，swig，gcc，M2Crypto，shadowsocks等安装包
##期间需要输入y来确认

vim /etc/shadowsocks.json  
#按i编辑 (记得把注释内容(#所标记)整行删去，
#黏贴的时候注意结果要英文半角，中文字符会报错)

{
    "server":"0.0.0.0",
    "server_port":XXX,
    #自定义端口，不能和第7步中的端口一样
    "local_address":"127.0.0.1",
    "local_port":1080,
    "password":"*****",
    #自定义密码，必须超过8位，包含0-9,a-z,A-Z,各种％＊&字符
    "timeout":300,
    "method":"aes-256-cfb",
    "fast_open": false
}
# ESC退出  :wq保存

sudo ssserver -c /etc/shadowsocks.json -d start --user A; echo 'ssserver -c /etc/shadowsocks.json -d start' >> /etc/rc.local
#用ssuser这个用户来运行ss 
#开机启动

iptables -I INPUT -p tcp --dport XXXX -j ACCEPT
#开放SS中的端口，XXXX为刚才所设的"server_port":XXX端口

service iptables save
#保存iptables的更改

service iptables restart
#重启iptables

```

### 11、安装电脑端的SS

本机上新建一文件夹，文件名自己取。以下2选一，下到新建文件夹中

OS X ShadowsocksX: 2.6.3.dmg

[https://github.com/shadowsocks/shadowsocks-iOS/releases/download/2.6.3/ShadowsocksX-2.6.3.dmg](https://github.com/shadowsocks/shadowsocks-iOS/releases/download/2.6.3/ShadowsocksX-2.6.3.dmg)

### 12、服务器端操作：terminal_1

VPS端安装FS

```
rm -f install_fs.sh; wget https://raw.githubusercontent.com/ugukkylbklaom/Vultr-SS-Firewall/master/install_fs.sh; chmod +x install_fs.sh; ./install_fs.sh 2>&1 | tee install.log
#一键安装，需要按y确认
#查看日志，如果有success字样则表示成功安装。按ctrl+c退出

chmod +x /etc/rc.local
#设置开机启动

vim /etc/rc.local
#按i编辑，另起一行，加入一条 sh /fs/start.sh
#然后按ESC推出，输入 :wq  保存 退出

crontab -e
#编辑crontab
#按i编辑

0 3 * * *  sh /fs/restart.sh
#每天晚上3点自动重启
#然后按ESC推出，输入 :wq  保存 退出

iptables -I INPUT -p tcp --dport XXXX -j ACCEPT
iptables -I OUTPUT -p tcp --sport XXXX -j ACCEPT
#开放第7步改掉的端口，以免以后无法登陆A账户和ROOT账户，XXX表示之前设置的端口

iptables -I INPUT -p tcp --dport XXXX -j ACCEPT
#开放SS中的端口，XXXX为第10步所设的"server_port":XXX端口

service iptables save  
#保存更改


service iptables restart
#重启iptables


service sshd restart
##重启 SSH

iptables -L -nv --line-number
#查看iptables

```

### 13、服务器端操作：terminal_1

在VPS上进行流量统计

```
yum -y install git; yum -y install bc; git clone https://github.com/hellofwy/ss-bash
#安装git
#安装计算器
#安装ss-bash

ssserver -c /etc/shadowsocks.json  -d stop
#先把SS停止运行

sudo ss-bash/ssadmin.sh add port password  limits
#例如sudo ss-bash/ssadmin.sh add 8388 123456 10G
#表示8388端口的密码是123456，流量限制10G，$ &这两个符号不能作为密码
#只有ss-bash/ssmlt.json中的用户才能正常使用SS
#当10G用完后就会断网，此时fianlspeed中还可以看到ping值但是无法联网
#你需要估算自己的使用量，在sudo crontab中加入定时命令，定时清空使用量
#crontab的格式见 http://www.nncron.ru/help/EN/working/cron-format.htm

vim ss-bash/ssadmin.sh
#修改ss的日志位置，保证日志正常输出
#找到第71行的run_ssserver函数，修改成下面的样子(第一列#不算)，具体即修改72行，且在73行前加注释符号#
#run_ssserver () {
#    $SSSERVER -c $JSON_FILE -d start --log-file /var/log/shadowsocks.log --pid-file $SSSERVER_PID 2>/dev/null #>/dev/null &
#    #echo $! > $SSSERVER_PID
#}
#按 esc 退出编辑，输入:wq 退出保存

which ssserver
#找到ssserver的目录

vim ss-bash/sslib.sh
#在第24行，有SSSERVER=，查看ssserver的位置是否和上面的一致，
#如果不同，把等号后面的改成which ssserver显示的内容
#按 esc 退出编辑，输入:wq 退出保存

sudo crontab -e
#进入crontab，按i编辑

5 0 1 * * sudo sh /home/A/ss-bash/ssadmin.sh reset_all_used
#加入此条命令
#表示每月1日0点5分的时候 全部用户流量限制置零

按esc键，输入:wq
#退出crontab并保存

service crond restart
#重启crontab

vim /etc/sudoers
#按i编辑，在第56行的Defaults  requiretty前面加注释符#
#按ESC  :wq 退出并保存

sudo ss-bash/ssadmin.sh restart
#重新启动ss-bash

vim /etc/rc.local  
#设置开机启动，按i编辑

#可以看到第10步中让SS开机启动的命令，你可以在它前面加#注释掉
#改成 #ssserver -c /etc/shadowsocks.json -d start

sudo /home/A/ss-bash/ssadmin.sh start
#添加让ss-bash开机启动，按ESC  :wq 退出并保存


#一些常见的错误代码 sudo: ss-bash/ssadmin.sh: command not found , 
#用ls -la | sed "s:^:`pwd`/:"列出所有文件的目录，查看ss-bash
#是否安装，若没有，用git clone https://github.com/hellofwy/ss-bash重新安装。

```


### 14、搭建BBR
```
sudo rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org; sudo rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-2.el7.elrepo.noarch.rpm; sudo yum --enablerepo=elrepo-kernel install kernel-ml -y; sudo egrep ^menuentry /etc/grub2.cfg | cut -f 2 -d \’; 
#更新内核

awk -F\' '$1=="menuentry " {print i++ " : " $2}' /etc/grub2.cfg
#检查4.X内核的位置，最前面的数字，例如，0，1，2就代表内核的位置

sudo grub2-set-default Y
#Y改成4.X的位置，如果4.X最左边的是2，那么命令为sudo grub2-set-default 2

reboot
#重启vps，重新连上vps，sudo su切换到root权限

echo 'net.core.default_qdisc=fq' | sudo tee -a /etc/sysctl.conf; echo 'net.ipv4.tcp_congestion_control=bbr' | sudo tee -a /etc/sysctl.conf; sudo sysctl -p; sudo sysctl net.ipv4.tcp_available_congestion_control
#搭建bbr

lsmod | grep bbr
#检验结果，若出现 tcp_bbr         XXX  XXX 表示搭建成功
```

### 15、电脑端安装FS以及使用教程，永远不要更新FS

下载到桌面

下载地址 [finalspeed 1.0](https://raw.githubusercontent.com/DonQvixote/FinalSpeed/master/finalspeed_server.zip)

简单来说，流程是：桌面端ss的端口号1->桌面端fs的端口号1->vps端ss的端口号2

. 下载完成后解压，把解压出来的文件夹改名为finalspeed
```
cd ~/Desktop/finalspeed
#用 cd 命令前往所在文件夹，因为下载地址是桌面所以用/Desktop
#若地址有更改则~/更改后的地址/finalspeed

sudo java -jar finalspeed_client.jar
#启动finalspeed
#输入你电脑的开机密码，记住不要更新FS

```

假设服务器IP为10.10.10.10,finalspeed端口为默认150,Shadowsocks端口为8989.

. 运行FinalSpeed客户端,填写服务器地址 10.10.10.10,点击设置带宽，弹出对话框，填写，点确定

![](https://web.archive.org/web/20160603233752im_/http://www.ip4a.com/upload/image/20160315/1457984343009039613.jpg)

. 点击添加,增加加速端口,加速端口为ss端口8989,如果为其他端口,请相应修改,本地端口任意,这里是2000 .

![](https://web.archive.org/web/20160603233752im_/http://www.ip4a.com/upload/image/20160315/1457984343386082282.jpg)

. 打开ss客户端,添加服务器,服务器IP为127.0.0.1,服务器端口为加速端口对应的本地端口,这里是2000,然后设置你的ss密码,加密方式.

![](https://web.archive.org/web/20160603233752im_/http://www.ip4a.com/upload/image/20160315/1457984343795054547.jpg)


按照上面的链接设置好shadowsocks和finalspeed后，即可超速科学上网了。

### 15、设置SS开机启动和FS开机启动 (可选，仅供方便)

. 先把SS和FS都关闭

. 把Shadowsocks拖到Docker上，双击启动，右键Options(操作)-Open at login(开机启动)，SS开机启动就设置成功了

. 按F4在“其他”里找到Automator(图标是机器人)，点击，键盘按command+N，选择第一行第二个Application，点击choose(选择)

. 点击左侧的Utilities，双击"Run AppleScript"，右边弹出对话框，覆盖黏贴下面的命令(参见第14步)

```
do shell script "cd ~/Desktop/finalspeed; sudo java -jar finalspeed_client.jar" with administrator privileges
```

点击右上角的RUN(三角形)，输入开机密码，按command+s保存，文件名自己取，保存到Application(应用)里面。你可以按F4查看到，把生成的.app文件拖到Docker，参照SS的开机启动依样画葫芦。

此后，每当开机只要输一遍密码，即可超速科学上网


**一些常用的命令(参考)**
```
ifconfig eth0
#查阅vps的ip

ssserver -c /etc/shadowsocks.json  -d restart; tail  -f -n 20 /var/log/shadowsocks.log
#重启SS+查看最后20行

ls -la | sed "s:^:`pwd`/:"
# 列出文件夹内所有文件的绝对路径

pip show shadowsocks
#查看当前版本

sh /fs/restart.sh; tail -f -n 20 /fs/server.log
#重启＋查看日志最后20行

iptables -D INPUT X #删除INPUT 
iptables -I INPUT X  #新建规则插入到第六6条
iptables -A INPUT -p all -j REJECT

sudo ssserver -c /etc/shadowsocks.json  -d stop #停止SS 
```
---
**shadowsocks桌面端下载**

[OS X ShadowsocksX: 2.6.3.dmg](https://github.com/shadowsocks/shadowsocks-iOS/releases/download/2.6.3/ShadowsocksX-2.6.3.dmg)