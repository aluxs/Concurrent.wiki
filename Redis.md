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

#### redis keys 命令：
![](https://github.com/aluxs/imags/blob/master/rediskeys16.png)
![](https://github.com/aluxs/imags/blob/master/rediskeys17.png)



          
2.字符串类型(string)

   string 是 redis 最基本的类型，你可以理解成与 Memcached 一模一样的类型，一个 key 对应一个 value。

   string 类型是二进制安全的。意思是 redis 的 string 可以包含任何数据。比如jpg图片或者序列化的对象。

   string 类型是 Redis 最基本的数据类型，string 类型的值最大能存储 512MB。

   redis采用结构sdshdr和sds封装了字符串，字符串相关的操作实现在源文件sds.h/sds.c中。

   struct sdshdr {

    //字符串长度

	unsigned int len;

	//buf数组中未使用的字节数量

    unsigned int free;

	//用于保存字符串

    char buf[];

};

Redis 字符串数据类型的相关命令用于管理 redis 字符串值，基本语法如下：

语法

redis 127.0.0.1:6379> COMMAND KEY_NAME

实例

redis 127.0.0.1:6379> SET runoobkey redis

OK

redis 127.0.0.1:6379> GET runoobkey

"redis"

在以上实例中我们使用了 SET 和 GET 命令，键为 runoobkey。

#### Redis 字符串命令

![](https://github.com/aluxs/imags/blob/master/redisstring01.png)
![](https://github.com/aluxs/imags/blob/master/redisstring02.png)
![](https://github.com/aluxs/imags/blob/master/redisstring03.png)

2.散列类型(Hash)

Redis hash 是一个键值(key=>value)对集合。

Redis hash 是一个 string 类型的 field 和 value 的映射表，hash 特别适合用于存储对象。

Redis hash 提供了字段和字段值的映射。字段值只能是字符串类型，不支持散列类型、集合类型等其它类型。如下：

![](https://github.com/aluxs/imags/blob/master/hash01.png)

实例

redis> HMSET myhash field1 "Hello" field2 "World"

"OK"

redis> HGET myhash field1

"Hello"

redis> HGET myhash field2

"World"

实例中我们使用了 Redis HMSET, HGET 命令，HMSET 设置了两个 field=>value 对, HGET 获取对应 field 对应的 value。

每个 hash 可以存储 232 -1 键值对（40多亿）。

#### Redis hash 命令
![](https://github.com/aluxs/imags/blob/master/hash02.png)
![](https://github.com/aluxs/imags/blob/master/hash03.png)



3.列表类型(List)

  #### ArrayList与LinkedList的区别

       1.ArrayList使用数组方式存储数据，所以根据索引查询数据速度快，而新增或者删除元素时需要设计到位移操作，所以比较慢。 

       2.LinkedList使用双向链接方式存储数据，每个元素都记录前后元素的指针，所以插入、删除数据时只是更改前后元素的指针指向即可，
         速度非常快，然后通过下标查询元素时需要从头开始索引，所以比较慢，但是如果查询前几个元素或后几个元素速度比较快。
![](https://github.com/aluxs/imags/blob/master/list01.png)
![](https://github.com/aluxs/imags/blob/master/list02.png)

Redis列表是简单的字符串列表，按照插入顺序排序。你可以添加一个元素到列表的头部（左边）或者尾部（右边）；常用的操作是向列表两端添加元素，或者获得列表的某一个片段。

一个列表最多可以包含 232 - 1 个元素 (4294967295, 每个列表超过40亿个元素)。

列表类型内部是使用双向链表（double linked list）实现的，所以向列表两端添加元素的时间复杂度为0(1)，获取越接近两端的元素速度就越快。这意味着即使是一个有几千万个元素的列表，获取头部或尾部的10条记录也是极快的。

实例

redis 127.0.0.1:6379> LPUSH runoobkey redis

(integer) 1

redis 127.0.0.1:6379> LPUSH runoobkey mongodb

(integer) 2

redis 127.0.0.1:6379> LPUSH runoobkey mysql

(integer) 3

redis 127.0.0.1:6379> LRANGE runoobkey 0 10

1) "mysql"

2) "mongodb"

3) "redis"

在以上实例中我们使用了 LPUSH 将三个值插入了名为 runoobkey 的列表当中。

#### Redis 列表命令
![](https://github.com/aluxs/imags/blob/master/redislist01.png)
![](https://github.com/aluxs/imags/blob/master/redislist02.png)

4.集合类型(Set)

Redis的Set是string类型的无序集合。在集合中的每个元素都是不同的，且没有顺序。

集合类型的常用操作是向集合中加入或删除元素、判断某个元素是否存在等，由于集合类型的Redis内部是使用值为空的散列表实现，所有这些操作的时间复杂度都为0(1)。 

Redis还提供了多个集合之间的交集、并集、差集的运算。

集合类型和列表类型的对比：
![](https://github.com/aluxs/imags/blob/master/set.png)

集合类型的常用操作是向集合中加入或删除元素、判断某个元素是否存在等，由于集合类型的Redis内部是使用值为空的散列表实现，所有这些操作的时间复杂度都为0(1)。 

Redis还提供了多个集合之间的交集、并集、差集的运算。

实例
redis 127.0.0.1:6379> SADD runoobkey redis

(integer) 1

redis 127.0.0.1:6379> SADD runoobkey mongodb

(integer) 1

redis 127.0.0.1:6379> SADD runoobkey mysql

(integer) 1

redis 127.0.0.1:6379> SADD runoobkey mysql

(integer) 0

redis 127.0.0.1:6379> SMEMBERS runoobkey

1) "mysql"

2) "mongodb"

3) "redis"

在以上实例中我们通过 SADD 命令向名为 runoobkey 的集合插入的三个元素。

#### Redis 集合命令
![](https://github.com/aluxs/imags/blob/master/set01.png)
![](https://github.com/aluxs/imags/blob/master/set02.png)

5.有序集合类型(Sorted Set)

在集合类型的基础上有序集合类型为集合中的每个元素都关联一个分数，这使得我们不仅可以完成插入、删除和判断元素是否存在在集合中，还能够获得分数最高或最低的前N个元素、获取指定分数范围内的元素等与分数有关的操作。 

在某些方面有序集合和列表类型有些相似。 

1、二者都是有序的。 

2、二者都可以获得某一范围的元素。 

但是，二者有着很大区别： 

1、列表类型是通过链表实现的，获取靠近两端的数据速度极快，而当元素增多后，访问中间数据的速度会变慢。 

2、有序集合类型使用散列表实现，所有即使读取位于中间部分的数据也很快。 

3、列表中不能简单的调整某个元素的位置，但是有序集合可以（通过更改分数实现） 

4、有序集合要比列表类型更耗内存。 

Redis 有序集合和集合一样也是string类型元素的集合,且不允许重复的成员。

不同的是每个元素都会关联一个double类型的分数。redis正是通过分数来为集合中的成员进行从小到大的排序。

有序集合的成员是唯一的,但分数(score)却可以重复。

集合是通过哈希表实现的，所以添加，删除，查找的复杂度都是O(1)。 集合中最大的成员数为 232 - 1 (4294967295, 每个集合可存储40多亿个成员)。

实例

redis 127.0.0.1:6379> ZADD runoobkey 1 redis

(integer) 1

redis 127.0.0.1:6379> ZADD runoobkey 2 mongodb

(integer) 1

redis 127.0.0.1:6379> ZADD runoobkey 3 mysql

(integer) 1

redis 127.0.0.1:6379> ZADD runoobkey 3 mysql

(integer) 0

redis 127.0.0.1:6379> ZADD runoobkey 4 mysql

(integer) 0

redis 127.0.0.1:6379> ZRANGE runoobkey 0 10 WITHSCORES

1) "redis"

2) "1"

3) "mongodb"

4) "2"

5) "mysql"

6) "4"

在以上实例中我们通过命令 ZADD 向 redis 的有序集合中添加了三个值并关联上分数。

Redis 有序集合命令
  
![](https://github.com/aluxs/imags/blob/master/sortset01.png)
![](https://github.com/aluxs/imags/blob/master/sortset02.png)
![](https://github.com/aluxs/imags/blob/master/sortset03.png)



Redis持久化：

	Redis的高性能是由于其将所有数据都存储在了内存中，为了使Redis在重启之后仍能保证数据不丢失，需要将数据从内存中同步到硬盘中，这 
        一过程就是持久化。

	Redis支持两种方式的持久化，一种是RDB方式，一种是AOF方式。可以单独使用其中一种或将二者结合使用。

        1.RDB持久化

	RDB方式的持久化是通过快照（snapshotting）完成的，当符合一定条件时Redis会自动将内存中的数据进行快照并持久化到硬盘。

	RDB是Redis默认采用的持久化方式，在redis.conf配置文件中默认有此下配置：

        save 900 1
        save 300 10
        save 60 10000

	save 开头的一行就是持久化配置，可以配置多个条件（每行配置一个条件），每个条件之间是“或”的关系，“save 900 1”表示15分钟（900 
        秒钟）内至少1个键被更改则进行快照，“save 300 10”表示5分钟（300秒）内至少10个键被更改则进行快照。

        在redis.conf中：

	配置dir指定rdb快照文件的位置

	配置dbfilenam指定rdb快照文件的名称


	Redis启动后会读取RDB快照文件，将数据从硬盘载入到内存。根据数据量大小与结构和服务器性能不同，这个时间也不同。通常将记录一千万 
        个字符串类型键、大小为1GB的快照文件载入到内存中需要花费20～30秒钟。

	问题总结：

	通过RDB方式实现持久化，一旦Redis异常退出，就会丢失最后一次快照以后更改的所有数据。这就需要开发者根据具体的应用场合，通过组合 

        设置自动快照条件的方式来将可能发生的数据损失控制在能够接受的范围。如果数据很重要以至于无法承受任何损失，则可以考虑使用AOF方式 

        进行持久化。

     2.AOF持久化
	默认情况下Redis没有开启AOF（append only file）方式的持久化，可以通过appendonly参数开启：

        appendonly yes

        开启AOF持久化后每执行一条会更改Redis中的数据的命令，Redis就会将该命令写入硬

        盘中的AOF文件。AOF文件的保存位置和RDB文件的位置相同，都是通过dir参数设置的，默认的文件名是appendonly.aof，可以通过

        appendfilename参数修改：appendfilename appendonly.aof

Redis 事务

Redis 事务可以一次执行多个命令， 并且带有以下两个重要的保证：

批量操作在发送 EXEC 命令前被放入队列缓存。

收到 EXEC 命令后进入事务执行，事务中任意命令执行失败，其余的命令依然被执行。

在事务执行过程，其他客户端提交的命令请求不会插入到事务执行命令序列中。

一个事务从开始到执行会经历以下三个阶段：

1.开始事务。

2.命令入队。

3.执行事务。

实例

以下是一个事务的例子， 它先以 MULTI 开始一个事务， 然后将多个命令入队到事务中， 最后由 EXEC 命令触发事务， 一并执行事务中的所有命令：

redis 127.0.0.1:6379> MULTI

OK

redis 127.0.0.1:6379> SET book-name "Mastering C++ in 21 days"

QUEUED

redis 127.0.0.1:6379> GET book-name

QUEUED

redis 127.0.0.1:6379> SADD tag "C++" "Programming" "Mastering Series"

QUEUED

redis 127.0.0.1:6379> SMEMBERS tag

QUEUED

redis 127.0.0.1:6379> EXEC

1) OK

2) "Mastering C++ in 21 days"

3) (integer) 3

4) 1) "Mastering Series"

   2) "C++"

   3) "Programming"

单个 Redis 命令的执行是原子性的，但 Redis 没有在事务上增加任何维持原子性的机制，所以 Redis 事务的执行并不是原子性的。

事务可以理解为一个打包的批量执行脚本，但批量指令并非原子化的操作，中间某条指令的失败不会导致前面已做指令的回滚，也不会造成后续的指令不

做。

这是官网上的说明 From redis docs on transactions:

It's important to note that even when a command fails, all the other commands in the queue are processed – Redis will not 

stop the processing of commands.

比如：

redis 127.0.0.1:7000> multi

OK

redis 127.0.0.1:7000> set a aaa

QUEUED

redis 127.0.0.1:7000> set b bbb

QUEUED

redis 127.0.0.1:7000> set c ccc

QUEUED

redis 127.0.0.1:7000> exec

1) OK

2) OK

3) OK

如果在 set b bbb 处失败，set a 已成功不会回滚，set c 还会继续执行。

![](https://github.com/aluxs/imags/blob/master/redistrans.png)


Redis 发布订阅

Redis 发布订阅(pub/sub)是一种消息通信模式：发送者(pub)发送消息，订阅者(sub)接收消息。

Redis 客户端可以订阅任意数量的频道。

下图展示了频道 channel1 ， 以及订阅这个频道的三个客户端 —— client2 、 client5 和 client1 之间的关系：
![](https://github.com/aluxs/imags/blob/master/redispsub01.png)

当有新消息通过 PUBLISH 命令发送给频道 channel1 时， 这个消息就会被发送给订阅它的三个客户端：

![](https://github.com/aluxs/imags/blob/master/redispsub02.png)

实例

以下实例演示了发布订阅是如何工作的。在我们实例中我们创建了订阅频道名为 redisChat:

redis 127.0.0.1:6379> SUBSCRIBE redisChat

Reading messages... (press Ctrl-C to quit)

1) "subscribe"

2) "redisChat"

3) (integer) 1

现在，我们先重新开启个 redis 客户端，然后在同一个频道 redisChat 发布两次消息，订阅者就能接收到消息。

redis 127.0.0.1:6379> PUBLISH redisChat "Redis is a great caching technique"

(integer) 1

redis 127.0.0.1:6379> PUBLISH redisChat "Learn redis by runoob.com"

(integer) 1

订阅者的客户端会显示如下消息

1) "message"

2) "redisChat"

3) "Redis is a great caching technique"

1) "message"

2) "redisChat"

3) "Learn redis by runoob.com"


Redis 发布/订阅命令：

![](https://github.com/aluxs/imags/blob/master/redispsub03.png)