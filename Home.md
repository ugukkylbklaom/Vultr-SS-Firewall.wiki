### **[原创]自建Shadowsocks教程，速度安全，兼而有之，适合非IT专业人士 (限18岁以上**

### **[原创]一整套翻墙方案，翻墙，速度，安全，面面俱到**

---
keywords="翻墙, Shadowsocks, SS, Vultr, VPN, VPS, Fail2ban, iptables, ssh, MAC, OS X, Windows"
<meta name="翻墙, Shadowsocks, SS, Vultr, VPN, VPS, Fail2ban, iptables, ssh, MAC, OS X, Windows" content="HTML XHTML" />
---
**欢迎转载，请附上链接**

**https://github.com/ugukkylbklaom/Vultr-SS-Firewall/wiki**

**如有不清楚或出现错误，请[在此](https://github.com/ugukkylbklaom/Vultr-SS-Firewall/issues)留言，记得附上错误的相关信息**

---
本超速科学上网教程可以：

1. 0障碍 番羽 土啬

1. 上网速度满速,10M 可以看youtube 1080P，50M可以看4K(靠的是开源的finalspeed)

1. 统计并限制多端口的流量，确保总量不会超出套餐的限制

1. 服务器端安全性高(靠的是开源的fail2ban和iptables)

1. 支持手机，电脑等各种终端

1. vultr支持设置快照(free)，IP被封后只要用快照覆盖，主机IP就会变了

**如嫌麻烦，可[点此](https://github.com/ugukkylbklaom/Vultr-SS-Firewall/wiki/telegram%E7%BE%A4%E7%BB%84%E9%A1%B5%E9%9D%A2)购买，或者[点此](https://github.com/ugukkylbklaom/Vultr-SS-Firewall/issues)留下邮箱**
---
需要准备的材料有：

1、一张支持美元$的信用卡或普通信用卡或者普通带银联标识的借记卡

---------------
本教程的VPS服务商以Vultr为例，系统为Centos 7 64位，python 2.7.8。最终效果为能够跑满用户的本地带宽，10M的网速表现为流程观看Youtube 1080P，无暂停。主要步骤为：

1、注册Vultr，选择支付方式，选定套餐5$每月，每月1000G的流量，部署VPS

2、建立防火墙，设置非ROOT账户(一下简称A)，赋予sudo权限，禁止ROOT账户用密码，用凭证(SSH Key)登陆等措施。最终实现用SSH Key登陆A，必要时可用```sudo su```转到ROOT账户，确保自己vps的安全。

3、在VPS和本地电脑上部署shadowsocks(用来科学上网)

4、在VPS和本地电脑上部署Finaspeed(用来加速)

---

**教程正式开始：**
----

1. [OS X 系统教程](https://github.com/ugukkylbklaom/Vultr-SS-Firewall/wiki/OS-X-%E7%B3%BB%E7%BB%9F%E6%95%99%E7%A8%8B)

1. [WIN系统教程](https://github.com/ugukkylbklaom/Vultr-SS-Firewall/wiki/WIN%E7%B3%BB%E7%BB%9F%E6%95%99%E7%A8%8B)

---
本文hash_1：vsFYF^*g7g*^R*G(G*F%^DIGOUGe^&$%&bKBUY

本文hash_2：#%$^%&*&GFTUYGUFDRYTJYKUH^&%Er76git

本文hash_3：hiukhkuR%&^*&(gigffD^%ED&Ff868BKBK