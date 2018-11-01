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

         3.3.1redis.conf 配置项说明如下：

         3.3.1.1. Redis默认不是以守护进程的方式运行，可以通过该配置项修改，使用yes启用守护进程

                  daemonize no

         3.3.1.2. 当Redis以守护进程方式运行时，Redis默认会把pid写入/var/run/redis.pid文件，可以通过pidfile指定

                  pidfile /var/run/redis.pid

         3.3.1.3. 指定Redis监听端口，默认端口为6379，作者在自己的一篇博文中解释了为什么选用6379作为默认端口，因为6379在手机按键上 
                  MERZ对应的号码，而MERZ取自意大利歌女Alessia Merz的名字

                   port 6379

         3.3.1.4. 绑定的主机地址

                   bind 127.0.0.1

         3.3.1.5.当 客户端闲置多长时间后关闭连接，如果指定为0，表示关闭该功能

                   timeout 300

         3.3.1.6. 指定日志记录级别，Redis总共支持四个级别：debug、verbose、notice、warning，默认为verbose

                   loglevel verbose

        3.3.1.7. 日志记录方式，默认为标准输出，如果配置Redis为守护进程方式运行，而这里又配置为日志记录方式为标准输出，则日志将会发送 
                 给/dev/null

                   logfile stdout

       3.3.1.8. 设置数据库的数量，默认数据库为0，可以使用SELECT <dbid>命令在连接上指定数据库id

                  databases 16

       3.3.1.9. 指定在多长时间内，有多少次更新操作，就将数据同步到数据文件，可以多个条件配合

                 save <seconds> <changes>

                 Redis默认配置文件中提供了三个条件：

                 save 900 1

                 save 300 10

                 save 60 10000

                 分别表示900秒（15分钟）内有1个更改，300秒（5分钟）内有10个更改以及60秒内有10000个更改。

 

      3.3.1.10. 指定存储至本地数据库时是否压缩数据，默认为yes，Redis采用LZF压缩，如果为了节省CPU时间，可以关闭该选项，但会导致数据库 
                文件变的巨大

                rdbcompression yes

     3.3.1.11. 指定本地数据库文件名，默认值为dump.rdb

                dbfilename dump.rdb

     3.3.1.12. 指定本地数据库存放目录

                dir ./

     3.3.1.13. 设置当本机为slav服务时，设置master服务的IP地址及端口，在Redis启动时，它会自动从master进行数据同步

               slaveof <masterip> <masterport>

     3.3.1.14. 当master服务设置了密码保护时，slav服务连接master的密码

               masterauth <master-password>

     3.3.1.15. 设置Redis连接密码，如果配置了连接密码，客户端在连接Redis时需要通过AUTH <password>命令提供密码，默认关闭

              requirepass foobared

     3.3.1.16. 设置同一时间最大客户端连接数，默认无限制，Redis可以同时打开的客户端连接数为Redis进程可以打开的最大文件描述符数，如果 
               设置 maxclients 0，表示不作限制。当客户端连接数到达限制时，Redis会关闭新的连接并向客户端返回max number of clients 
               reached错误信息

              maxclients 128

     3.3.1.17. 指定Redis最大内存限制，Redis在启动时会把数据加载到内存中，达到最大内存后，Redis会先尝试清除已到期或即将到期的Key，当 
               此方法处理 后，仍然到达最大内存设置，将无法再进行写入操作，但仍然可以进行读取操作。Redis新的vm机制，会把Key存放内存， 
               Value会存放在swap区

               maxmemory <bytes>

     3.3.1.18. 指定是否在每次更新操作后进行日志记录，Redis在默认情况下是异步的把数据写入磁盘，如果不开启，可能会在断电时导致一段时间 
               内的数据丢失。因为 redis本身同步数据文件是按上面save条件来同步的，所以有的数据会在一段时间内只存在于内存中。默认为no

              appendonly no

     3.3.1.19. 指定更新日志文件名，默认为appendonly.aof

             appendfilename appendonly.aof

     3.3.1.20. 指定更新日志条件，共有3个可选值： 

              no：表示等操作系统进行数据缓存同步到磁盘（快） 

              always：表示每次更新操作后手动调用fsync()将数据写到磁盘（慢，安全） 

              everysec：表示每秒同步一次（折中，默认值）

              appendfsync everysec

 

      3.3.1.21. 指定是否启用虚拟内存机制，默认值为no，简单的介绍一下，VM机制将数据分页存放，由Redis将访问量较少的页即冷数据swap到磁 
                盘，访问多的页面由磁盘自动换出到内存中（在后面的文章我会仔细分析Redis的VM机制）

               vm-enabled no

      3.3.1.22. 虚拟内存文件路径，默认值为/tmp/redis.swap，不可多个Redis实例共享

               vm-swap-file /tmp/redis.swap

      3.3.1.23. 将所有大于vm-max-memory的数据存入虚拟内存,无论vm-max-memory设置多小,所有索引数据都是内存存储的(Redis的索引数据 就 
                是keys),也就是说,当vm-max-memory设置为0的时候,其实是所有value都存在于磁盘。默认值为0

              vm-max-memory 0

      3.3.1.24. Redis swap文件分成了很多的page，一个对象可以保存在多个page上面，但一个page上不能被多个对象共享，vm-page-size是要根 
               据存储的 数据大小来设定的，作者建议如果存储很多小对象，page大小最好设置为32或者64bytes；如果存储很大大对象，则可以使 
               用更大的page，如果不 确定，就使用默认值

             vm-page-size 32

      3.3.1.25. 设置swap文件中的page数量，由于页表（一种表示页面空闲或使用的bitmap）是在放在内存中的，，在磁盘上每8个pages将消耗 
             1byte的内存。

            vm-pages 134217728

      3.3.1.26. 设置访问swap文件的线程数,最好不要超过机器的核数,如果设置为0,那么所有对swap文件的操作都是串行的，可能会造成比较长时间 
               的延迟。默认值为4

           vm-max-threads 4

       3.3.1.27. 设置在向客户端应答时，是否把较小的包合并为一个包发送，默认为开启

          glueoutputbuf yes

       3.3.1.28. 指定在超过一定的数量或者最大的元素超过某一临界值时，采用一种特殊的哈希算法

         hash-max-zipmap-entries 64

         hash-max-zipmap-value 512

      3.3.1.29. 指定是否激活重置哈希，默认为开启（后面在介绍Redis的哈希算法时具体介绍）

        activerehashing yes

      3.3.1.30. 指定包含其它的配置文件，可以在同一主机上多个Redis实例之间使用同一份配置文件，而同时各个实例又拥有自己的特定配置文件

        include /path/to/local.conf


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

     有时候会有中文乱码。

     要在 redis-cli 后面加上 --raw

     redis-cli --raw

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



9.redis多数据库

   1.redis实例：

    一个redis进程就是一个redis实例，一台服务器可以同时有多个redis实例，不同的redis实例提供不同的服务端口对外提供服务，
    每个redis实例之间互相影响。每个redis实例都包括自己的数据库，
    数据库中可以存储自己的数据。


   2.redis多数据库：

         一个Redis实例可以包括多个数据库，客户端可以指定连接某个redis实例的哪个数据库，就好比一个mysql中创建多个数据库，
         客户端连接时指定连接哪个数据库。

	一个redis实例最多可提供16个数据库，下标从0到15，客户端默认连接第0号数据库，
        也可以通过select选择连接哪个数据库，如下连接1号库：
![](https://github.com/aluxs/imags/blob/master/redis11.png)

        在1号库中查询上节设置的数据，结果查询不到
![](https://github.com/aluxs/imags/blob/master/redis12.png)

        重新选择第0号数据库，查询数据：
![](https://github.com/aluxs/imags/blob/master/redis13.png)

        如果选择一个不存在数据库则会报错：
![](https://github.com/aluxs/imags/blob/master/redis14.png)

注意：redis不支持修改数据库的名称，只能通过select 0、select 1...选择数据库。

注意问题：

在0号数据库存储数据，在1号数据库执行清空数据命令却把0号数据库的数据给清空了：

![](https://github.com/aluxs/imags/blob/master/redis15.png)

建议：不同的应用系统要使用不同的redis实例而不是使用同一个redis实例下的不同数据库。
### 目前为止Redis支持的键值数据类型及redis命令如下：
1.redis  key(键)
         Redis 键命令用于管理 redis 的键。

         语法

         Redis 键命令的基本语法如下：
      
         redis 127.0.0.1:6379> COMMAND KEY_NAME

        实例：

        redis 127.0.0.1:6379> SET runoobkey redis

        OK

        redis 127.0.0.1:6379> DEL runoobkey

        (integer) 1

在以上实例中 DEL 是一个命令， runoobkey 是一个键。 如果键被删除成功，命令执行后输出 (integer) 1，否则将输出 (integer) 0

redis keys 命令：


          
1.字符串类型(string)

   string是最简单的类型，你可以理解成与Memcached一模一样的类型，一个key对应一个value，其上支持的操作与Memcached的操作类似。但它的功 
   能更丰富。

   redis采用结构sdshdr和sds封装了字符串，字符串相关的操作实现在源文件sds.h/sds.c中。

2.散列类型(Hash)

3.列表类型(List)

4.集合类型(Set)

5.有序集合类型(Sorted Set)
  


