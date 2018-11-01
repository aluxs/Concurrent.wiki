### Redis单机版安装及Java中的使用


安装：
1.Redis的安装

Redis是c语言开发的。

安装redis需要c语言的编译环境。如果没有gcc需要在线安装。

yum install gcc-c++

安装步骤：

第一步：redis的源码包上传到linux系统。

第二步：解压缩redis。

第三步：编译。进入redis源码目录。make 

第四步：安装。make install PREFIX=/usr/local/redis

PREFIX参数指定redis的安装目录。一般软件安装到/usr目录下

2.连接redis
2.1.redis的启动：
前端启动：在redis的安装目录下直接启动redis-server
[root@localhost bin]# ./redis-server 

后台启动：
把/root/redis-3.0.0/redis.conf复制到/usr/local/redis/bin目录下
[root@localhost redis-3.0.0]# cp redis.conf /usr/local/redis/bin/
修改配置文件：

![](https://github.com/aluxs/imags/blob/master/redisbackstart.png)

[root@localhost bin]# ./redis-server redis.conf

查看redis进程：

[root@localhost bin]# ps aux|grep redis

root      5190  0.1  0.3  33936  1712 ?        Ssl  18:23   0:00 ./redis-server *:6379   
 
root      5196  0.0  0.1   4356   728 pts/0    S+   18:24   0:00 grep redis

[root@localhost bin]#

### 连接单机版

第一步：创建一个Jedis对象。需要指定服务端的ip及端口。

第二步：使用Jedis对象操作数据库，每个redis命令对应一个方法。

第三步：打印结果。

第四步：关闭Jedis

@Test

	public void testJedis() throws Exception {

		// 第一步：创建一个Jedis对象。需要指定服务端的ip及端口。

		Jedis jedis = new Jedis("192.168.25.153", 6379);

		// 第二步：使用Jedis对象操作数据库，每个redis命令对应一个方法。

		String result = jedis.get("hello");

		// 第三步：打印结果。

		System.out.println(result);

		// 第四步：关闭Jedis

		jedis.close();
	}


### 连接单机版使用连接池

第一步：创建一个JedisPool对象。需要指定服务端的ip及端口。

第二步：从JedisPool中获得Jedis对象。

第三步：使用Jedis操作redis服务器。

第四步：操作完毕后关闭jedis对象，连接池回收资源。

第五步：关闭JedisPool对象。

@Test

	public void testJedisPool() throws Exception {

		// 第一步：创建一个JedisPool对象。需要指定服务端的ip及端口。

		JedisPool jedisPool = new JedisPool("192.168.25.153", 6379);

		// 第二步：从JedisPool中获得Jedis对象。

		Jedis jedis = jedisPool.getResource();

		// 第三步：使用Jedis操作redis服务器。

		jedis.set("jedis", "test");

		String result = jedis.get("jedis");

		System.out.println(result);

		// 第四步：操作完毕后关闭jedis对象，连接池回收资源。

		jedis.close();

		// 第五步：关闭JedisPool对象。

		jedisPool.close();
	}