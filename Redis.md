### Redis介绍：

Redis是一个开源的使用ANSI C语言编写、支持网络、可基于内存亦可持久化的日志型、Key-Value数据库，并提供多种语言的API。

**redis是一个key-value存储系统**。和Memcached类似，它支持存储的value类型相对更多，包括string(字符串)、list(链表)、set(集合)、zset(sorted set --有序集合)和hash（哈希类型）。这些数据类型都支持push/pop、add/remove及取交集并集和差集及更丰富的操作，而且这些操作都是原子性的。在此基础上，redis支持各种不同方式的排序。与memcached一样，为了保证效率，数据都是缓存在内存中。区别的是redis会周期性的把更新的数据写入磁盘或者把修改操作写入追加的记录文件，并且在此基础上实现了master-slave(主从)同步。

**Redis 是一个高性能的key-value数据库**。 redis的出现，很大程度补偿了memcached这类key/value存储的不足，在部 分场合可以对关系数据库起到很好的补充作用。它提供了Java，C/C++，C#，PHP，JavaScript，Perl，Object-C，Python，Ruby，Erlang等客户端，使用很方便。

**Redis支持主从同步**。数据可以从主服务器向任意数量的从服务器上同步，从服务器可以是关联其他从服务器的主服务器。这使得Redis可执行单层树复制。存盘可以有意无意的对数据进行写操作。由于完全实现了发布/订阅机制，使得从数据库在任何地方同步树时，可订阅一个频道并接收主服务器完整的消息发布记录。同步对读取操作的可扩展性和数据冗余很有帮助。

### Redis 优势
   1.性能极高 – Redis能读的速度是110000次/s,写的速度是81000次/s 。

   2.丰富的数据类型 – Redis支持二进制案例的 Strings, Lists, Hashes, Sets 及 Ordered Sets 数据类型操作。

   3.原子 – Redis的所有操作都是原子性的，意思就是要么成功执行要么失败完全不执行。单个操作是原子性的。多个操作也支持事务，即原子性，通 
     过MULTI和EXEC指令包起来。

   4.丰富的特性 – Redis还支持 publish/subscribe, 通知, key 过期等等特性。


### Redis与其他key-value存储有什么不同？
   1.Redis有着更为复杂的数据结构并且提供对他们的原子性操作，这是一个不同于其他数据库的进化路径。Redis的数据类型都是基于基本数据结构的 
     同时对程序员透明，无需进行额外的抽象。

   2.Redis运行在内存中但是可以持久化到磁盘，所以在对不同数据集进行高速读写时需要权衡内存，因为数据量不能大于硬件内存。在内存数据库方面 
     的另一个优点是，相比在磁盘上相同的复杂的数据结构，在内存中操作起来非常简单，这样Redis可以做很多内部复杂性很强的事情。同时，在磁盘 
     格式方面他们是紧凑的以追加的方式产生的，因为他们并不需要进行随机访问。


### redis的应用场景

    1.缓存（数据查询、短连接、新闻内容、商品内容等等）。（最多使用）

    2.分布式集群架构中的session分离。

    3.聊天室的在线好友列表。

    4.任务队列。（秒杀、抢购、12306等等）

    5.应用排行榜。

    6.网站访问统计。

    7.数据过期处理（可以精确到毫秒）


### Redis 的安装

   1.Redis的安装环境：

     redis是C语言开发，建议在linux上运行。

     安装redis需要先将官网下载的源码进行编译，编译依赖gcc环境，如果没有gcc环境，需要安装gcc：

     命令：yum install gcc-c++


   2.下载：

      地址： http://redis.io/download

  3.安装：

    3.1解压源码
  
        tar -zxvf redis-3.0.0.tar.gz  

    3.2进入解压后的目录进行编译

        cd /usr/local/redis-3.0.0

	make

        安装到指定目录,如 /usr/local/redis

	cd /usr/local/redis-3.0.0 

	make PREFIX=/usr/local/redis install

     3.3redis.conf

        redis.conf是redis的配置文件，redis.conf在redis源码目录。
        注意修改port作为redis进程的端口,port默认6379。


    3.4拷贝配置文件到安装目录下	

	进入源码目录，里面有一份配置文件 redis.conf，然后将其拷贝到安装路径下 

	cd /usr/local/redis

	mkdir conf

	cp /usr/local/redis-3.0.0/redis.conf  /usr/local/redis/bin


     3.5安装目录bin下的文件列表

![](https://github.com/aluxs/imags/blob/master/redis01.png)
![](https://github.com/aluxs/imags/blob/master/redis02.png)


       redis3.0新增的redis-sentinel是redis集群管理工具可实现高可用。
![](https://github.com/aluxs/imags/blob/master/redis03.png)


4.Redis 启动：

  4.1前置模式启动

    直接运行bin/redis-server将以前端模式启动，前端模式启动的缺点是ssh命令窗口关闭则redis-server程序结束，不推荐使用此方法。如下图：

![](https://github.com/aluxs/imags/blob/master/redis04.png)

   4.2后端模式启动

   修改redis.conf配置文件， daemonize yes 以后端模式启动。


   执行如下命令启动redis：


   cd /usr/local/redis

   ./bin/redis-server ./redis.conf

    redis默认使用6379端口。

    也可更改redis.conf文件，修改端口号：

![](https://github.com/aluxs/imags/blob/master/redis05.png)

5.启动多个redis

   方法1：

      启动时指定端口可在一台服务器启动多个redis进程。

      cd /usr/local/redis/bin

      ./redis-server ./redis.conf --port 6380

   方法2(推荐此方法)：

       创建多个redis目录，以端口号命名，比如：创建6379、6380两个目录，将redis的安装文件bin和conf拷贝至这两个目录。

       修改6379目录下的redis.conf设置端口号为6379

       修改6380目录下的redis.conf设置端口号为6380

       启动6379和6380目录下的redis-server程序：

       cd 6379

       ./redis-server . /redis.conf

       cd 6380

      ./redis-server . /redis.conf


查询当前redis的进程：

![](https://github.com/aluxs/imags/blob/master/redis06.png)

5.Redis停止

      强行终止Redis进程可能会导致redis持久化数据丢失。正确停止Redis的方式应该是向Redis发送SHUTDOWN命令，方法为：

      cd /usr/local/redis

      ./bin/redis-cli shutdown

6.Redis客户端：

      在redis的安装目录中有redis的客户端，即redis-cli（Redis Command Line Interface），它是Redis自带的基于命令行的Redis客户端。

7.连接Redis服务端：

     执行bin/redis-cli连接redis服务端：

![](https://github.com/aluxs/imags/blob/master/redis07.png)

     从上图得知redis-cli默认连接本机的redis，本机的redis没有启动则报上图中的错误。

     指定连接redis服务的ip和端口：

![](https://github.com/aluxs/imags/blob/master/redis08.png)


8.向Redis服务器发送命令：

   redis-cli连上redis服务后，可以在命令行发送命令。

   1.ping
      Redis提供了PING命令来测试客户端与Redis的连接是否正常，如果连接正常会收到回复PONG

![](https://github.com/aluxs/imags/blob/master/redis09.png)        
  
   2.set/get

      使用set和get可以向redis设置数据、获取数据。

![](https://github.com/aluxs/imags/blob/master/redis10.png)  

   3.del

      删除指定key的内容。

      例如：del name

   4.Keys *

      查看当前库中所有的key值


### 目前为止Redis支持的键值数据类型如下：
1.字符串类型(string)

   string是最简单的类型，你可以理解成与Memcached一模一样的类型，一个key对应一个value，其上支持的操作与Memcached的操作类似。但它的功 
   能更丰富。

   redis采用结构sdshdr和sds封装了字符串，字符串相关的操作实现在源文件sds.h/sds.c中。

2.散列类型(Hash)

3.列表类型(List)

4.集合类型(Set)

5.有序集合类型(Sorted Set)
  


