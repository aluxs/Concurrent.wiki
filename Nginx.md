### Nginx

### 介绍

Nginx (engine x) 是一个 **高性能的HTTP和反向代理服务** ，也是一个IMAP/POP3/SMTP服务。Nginx是由伊戈尔·赛索耶夫为俄罗斯访问量第二的Rambler.ru站点（俄文：Рамблер）开发的，第一个公开版本0.1.0发布于2004年10月4日

Nginx是一款轻量级的Web 服务器/反向代理服务器及电子邮件（IMAP/POP3）代理服务器，并在一个BSD-like 协议下发行

官方测试nginx能够支撑5万并发链接，并且cpu、内存等资源消耗却非常低，运行非常稳定


### 使用Nginx的原因：

传统WEB项目：

并发量小，用户使用的少。所以在低并发的情况下，用户可以直接访问tomcat服务器，然后tomcat服务器返回消息给用户,如图所示：

![](https://github.com/aluxs/imags/blob/master/20170612174630569.jpg)

为了解决并发，可以使用负载均衡：多增加几个tomcat服务器。当用户访问的时候，请求可以提交到空闲的tomcat服务器上。

![](https://github.com/aluxs/imags/blob/master/20170612175104670.jpg)

但是这种情况下可能会有一种这样的问题：上传图片操作。把图片上传到了tomcat1上了，当要访问这个图片的时候，tomcat1正好在工作，所以访问的请求就交给其他的tomcat操作，而tomcat之间的数据没有进行同步，所以就发生了要请求的图片找不到。

为了解决这种情况，搭建了分布式。专门建立一个图片服务器，用来存储图片。这样都把图片上传的时候，不管是哪个服务器接收到图片，都把图片上传到图片服务器。

图片服务器上需要安装一个http服务器，可以使用tomcat、apache、nginx。

![](https://github.com/aluxs/imags/blob/master/20170612175553583.png)


nginx常用做静态内容服务和代理服务器，直面外来请求转发给后面的应用服务（tomcat，django什么的），tomcat更多用来做做一个应用容器，让java web app跑在里面的东西，对应同级别的有jboss,jetty等东西。

### Nginx的应用场景

      1、 http服务器。Nginx是一个http服务可以独立提供http服务。可以做网页静态服务器。

      2、 虚拟主机。可以实现在一台服务器虚拟出多个网站。例如个人网站使用的虚拟主机。

          基于端口的，不同的端口
          基于域名的，不同域名
      3、 反向代理，负载均衡。当网站的访问量达到一定程度后，单台服务器不能满足用户的请求时，需要用多台服务器集群可以使用nginx做反向代理。并且多台服务器可以平均分担负载，不会因为某台服务器负载高宕机而某台服务器闲置的情况。




### Nginx安装及配置：


1.下载

[下载](http://nginx.org/en/download.html) 有两个版本windows版本和linux版本。生产环境都是使用linux版本。


2.安装

  2.1 安装环境

   nginx是C语言开发，建议在linux上运行，案例使用Centos6.4作为安装环境。

    2.1.1 gcc

     安装nginx需要先将官网下载的源码进行编译，编译依赖gcc环境，如果没有gcc环境，需要安装gcc
   
       yum install gcc-c++

    2.1.2 PCRE

      PCRE(Perl Compatible Regular Expressions)是一个Perl库，包括 perl 兼容的正则表达式库。nginx的http模块使用pcre来解析正则表达 
      式，所以需要在linux上安装pcre库。

      注：pcre-devel是使用pcre开发的一个二次开发库。nginx也需要此库。

      yum install -y pcre pcre-devel

   2.1.3 zlib

      zlib库提供了很多种压缩和解压缩的方式，nginx使用zlib对http包的内容进行gzip，所以需要在linux上安装zlib库。

      yum install -y zlib zlib-devel

   2.1.4 openssl

      OpenSSL 是一个强大的安全套接字层密码库，囊括主要的密码算法、常用的密钥和证书封装管理功能及SSL协议，并提供丰富的应用程序供测试或 
      其它目的使用。
      Nginx不仅支持http协议，还支持https（即在ssl协议上传输http），所以需要在linux安装openssl库。

      yum install -y openssl openssl-devel

3.编译及安装

     第一步：把nginx的源码包上传至linux服务器

     第二步：解压源码包。 tar -zxf nginx-1.8.0.tar.gz 

     第三步：进入nginx-1.8.0文件夹。使用configure命令创建makefile。

     第四步：参数设置如下：

      ./configure \
      --prefix=/usr/local/nginx \
      --pid-path=/var/run/nginx/nginx.pid \
      --lock-path=/var/lock/nginx.lock \
      --error-log-path=/var/log/nginx/error.log \
      --http-log-path=/var/log/nginx/access.log \
      --with-http_gzip_static_module \
      --http-client-body-temp-path=/var/temp/nginx/client \
      --http-proxy-temp-path=/var/temp/nginx/proxy \
      --http-fastcgi-temp-path=/var/temp/nginx/fastcgi \
      --http-uwsgi-temp-path=/var/temp/nginx/uwsgi \
      --http-scgi-temp-path=/var/temp/nginx/scgi

      注意：上边将临时文件目录指定为/var/temp/nginx，需要在/var下创建temp及nginx目录

    第五步：make

    第六步 make install

![](https://github.com/aluxs/imags/blob/master/nignx01.png)

   第七步  查看Nignx版本
   
     ./nginx -v
![](https://github.com/aluxs/imags/blob/master/nignx04.png)

4.Nginx启动及关闭

  4.1启动

  在nginx目录下有一个sbin目录，sbin目录下有一个nginx可执行程序。

   命令：**./nginx**

  启动之后查看进程：

  命令： **ps aux|grep nignx**
![](https://github.com/aluxs/imags/blob/master/nignx03.png)

  启动之后浏览器访问：
![](https://github.com/aluxs/imags/blob/master/nignx02.png)


5.关闭

    关闭命令：相当于找到nginx进程kill。

     ./nginx -s stop

    退出命令：

     ./nginx -s quit
    等程序执行完毕后关闭，建议使用此命令。

6.动态加载配置文件

   ./nginx -s reload

   可以不关闭nginx的情况下更新配置文件。



### Nginx的基本操作

   启动

   [root@localhost ~]# /usr/local/nginx/sbin/nginx

   停止/重启

   [root@localhost ~]# /usr/local/nginx/sbin/nginx -s stop(quit、reload)

   命令帮助

   [root@localhost ~]# /usr/local/nginx/sbin/nginx -h

   验证配置文件

   [root@localhost ~]# /usr/local/nginx/sbin/nginx -t

   配置文件

   [root@localhost ~]# vim /usr/local/nginx/conf/nginx.conf

### 简单配置Nginx

  打开nginx配置文件位于nginx目录下的conf文件夹下

  [root@localhost ~]# vim /usr/local/nginx/conf/nginx.conf

vim的语法：

默认vim打开后是不能录入的，需要按键才能操作，具体如下：

开启编辑：按“i”或者“Insert”键

退出编辑：“Esc”键

退出vim：“:q”

保存vim：“:w”

保存退出vim：“:wq”

不保存退出vim：“:q!”

"#"代表注释，最重要的是server{}块这部分就代表每一个web站点
![](https://github.com/aluxs/imags/blob/master/nginx02.png)

分别使用不同的端口80、81、82保存退出并且重启nginx

./nginx -s reload


在Linux系统中默认有防火墙Iptables管理者所有的端口，只启用默认远程连接22端口其他都关闭；访问Nginx需设置Linux可以被外网访问

 1.  直接关闭防火墙   性能较好；安全性差

     service iptables stop 停止

     关闭开机自启动防火墙

     chkconfig iptables off

     chkconfig --list|grep ipt

     启动防火墙

     service iptables start

     重启防火墙：

     service  iptables restart

     查看防火墙状态：

     service iptables status

2.将的端口加入白名单：安全性好；性能差

     编辑防火墙白名单

     vim /etc/sysconfig/iptables

     增加下面一行代码

     -A INPUT -p tcp -m state -- state NEW -m tcp --dport 80 -j ACCEPT

     保存退出，重启防火墙

     service iptables restart


 配置Windows 域名

  配置一下host在“C:\Windows\System32\drivers\etc”下的hosts中配置一下域名重定向；

  linux IP地址 nginx.test.com nginx.test1.com nginx.test2.com




### Nginx 配置负载均衡：

1、Nginx的负载分发策略

      Nginx 的 upstream目前支持的分配算法： 

1)、轮询 ——1：1 轮流处理请求（默认）

      每个请求按时间顺序逐一分配到不同的应用服务器，如果应用服务器down掉，自动剔除，剩下的继续轮询。 

2)、权重 ——you can you up

      通过配置权重，指定轮询几率，权重和访问比率成正比，用于应用服务器性能不均的情况。 

3)、ip_哈希算法

      每个请求按访问ip的hash结果分配，这样每个访客固定访问一个应用服务器，可以解决session共享的问题。


2.Nginx集反向代理和负载均衡于一身，在配置文件中修改配就可以实现

    首先我们打开配置文件

    [root@localhost nginx]# vim conf/nginx.conf

    每一个server就是一个虚拟主机，我们有一个当作web服务器来使用

     listen 80;代表监听80端口
     server_name xxx.com;代表外网访问的域名
     location / {};代表一个过滤器，/匹配所有请求，我们还可以根据自己的情况定义不同的过滤，比如对静态文件js、css、image制定专属过滤
     root html;代表站点根目录
     index index.html;代表默认主页

![](https://github.com/aluxs/imags/blob/master/nginx06.png)


这样配置完毕输入域名就可以访问到该站点了。

负载均衡功能往往在接收到某个请求后分配到后端的多台服务器上，那我们就需要upstream{}块来配合使用

   upstream xxx{};upstream模块是命名一个后端服务器组，组名必须为后端服务器站点域名，内部可以写多台服务器ip和port，还可以设置跳转规 
   则及权重等等

   ip_hash;代表使用ip地址方式分配跳转后端服务器，同一ip请求每次都会访问同一台后端服务器

   server;代表后端服务器地址

   server{};server模块依然是接收外部请求的部分

   server_name;代表外网访问域名

   location / {};同样代表过滤器，用于制定不同请求的不同操作

   proxy_pass;代表后端服务器组名，此组名必须为后端服务器站点域名

   server_name和upstream{}的组名可以不一致，server_name是外网访问接收请求的域名，upstream{}的组名是跳转后端服务器时站点访问的域名


upstream tomcatserver1 {  
    server 192.168.72.49:8080 weight=3;  
    server 192.168.72.49:8081;  
    }   
  
 server {  
        listen       80;  
        server_name  8080.max.com;  
        #charset koi8-r;  
        #access_log  logs/host.access.log  main;  
        location / {  
            proxy_pass   http://tomcatserver1;  
            index  index.html index.htm;  
        }  
     } 


3.Nginx 其他配置：

upstream myServer {    
  
    server 192.168.72.49:9090 down;   
    server 192.168.72.49:8080 weight=2;   
    server 192.168.72.49:6060;   
    server 192.168.72.49:7070 backup;   
}

1）down

    表示单前的server暂时不参与负载

2）Weight

    默认为1.weight越大，负载的权重就越大。

3）max_fails

    允许请求失败的次数默认为1.当超过最大次数时，返回proxy_next_upstream 模块定义的错误

4）fail_timeout

    max_fails 次失败后，暂停的时间。

5）Backup

    其它所有的非backup机器down或者忙的时候，请求backup机器。所以这台机器压力会最轻。

### keepalive+nginx实现负载均衡高可用

详见 [keepalive+nginx实现负载均衡高可用]()

















