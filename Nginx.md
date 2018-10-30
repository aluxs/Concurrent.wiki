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















