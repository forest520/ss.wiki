1. 访问地址：https://www.vultr.com/?ref=7057891 (我的推广链接)，create account注册一个账号，支持支付宝
2. 登陆https://my.vultr.com/ ，Servers里面，有一个+号，Location选美国Los Angeles的（或者日本、新加坡的），Server Type选默认的CentOS7 x64，Server Size选最便宜的，点击最下面的Deploy Now，然后等待5分钟左右，状态变成running，服务器就创建好了。
3. Running右边有。。。三个点，点进去，有个View Console，通过这个操作服务器，账号root，密码应该是创建服务器后邮件发给你的。因为给的密码太复杂记不住，可以改密码，例如给成abc，输入命令：
```
passwd abc
```
4. 接下来就是安装SS服务器，输入两行命令，每1行要按回车：
```
yum install python-setuptools && easy_install pip
pip install shadowsocks
```
5. 编辑一个配置文件/etc/shadowsocks.json
编辑文件的命令
```
vi /etc/shadowsocks.json
```
(这个有点门槛，需要懂点vi命令的操作，vi是命令行的文本文件编辑器)：编辑的话按i，编辑完成后按ESC，然后:wq保存退出
更详细的vi帮助：https://jingyan.baidu.com/article/46650658c9ff6cf549e5f839.html
配置文件的内容是这样的，其中my_server_ip改成真实的ip地址：
```
{
    "server":"my_server_ip",
    "server_port":443,
    "local_address": "127.0.0.1",
    "local_port":1080,
    "password":"passwd1",
    "timeout":300,
    "method":"aes-256-cfb",
    "fast_open": false
}
```
如果需要多帐号，配置文件是这样的，每个端口对应一个不同的密码，端口号最好大一些（下面的例子，有443，444，445三个端口，密码也不一样）：
```
{
    "server":"my_server_ip",
    "local_address": "127.0.0.1",
    "local_port":1080,
    "timeout":300,
    "method":"aes-256-cfb",
    "fast_open": false,
    "port_password":
    {
      "443":"passwd1",
      "444":"passwd2",
      "445":"passwd3"
    }
}
```
6. 关闭端口限制，开启ss服务：
```
iptables -F                                                                  
iptables -I INPUT -j ACCEPT  
ssserver -c /etc/shadowsocks.json -d start
```
7. 关闭ss服务：
```
ssserver -c /etc/shadowsocks.json -d stop
```
8. 重启ss服务的话，先关闭，后开启
9. 进阶：通过安装锐速，对服务器加速，对于视频和下载提速明显：
先检测是不是能安装：
```
wget -N --no-check-certificate https://raw.githubusercontent.com/91yun/code/master/vm_check.sh && bash vm_check.sh
```
如果可以，安装的命令：
```
wget -N --no-check-certificate https://github.com/91yun/serverspeeder/raw/master/serverspeeder.sh && bash serverspeeder.sh
```
如果不可以，需要换内核，稍微复杂，参考：https://www.91yun.co/archives/795
也可以用BBR加速，教程：https://teddysun.com/489.html