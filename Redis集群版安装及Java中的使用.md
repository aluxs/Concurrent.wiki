### Redis集群版安装及Java中的使用

注意：单机版和集群版不能共存，使用单机版时注释集群版的配置。使用集群版，把单机版注释。

redis集群的介绍：

   结构图：

![](https://github.com/aluxs/imags/blob/master/rediscluster01.png)


redis-cluster投票:容错


![](https://github.com/aluxs/imags/blob/master/rediscluster02.png)

架构细节:
(1)所有的redis节点彼此互联(PING-PONG机制),内部使用二进制协议优化传输速度和带宽.

(2)节点的fail是通过集群中超过半数的节点检测失效时才生效.

(3)客户端与redis节点直连,不需要中间proxy层.客户端不需要连接集群所有节点,连接集群中任何一个可用节点即可

(4)redis-cluster把所有的物理节点映射到[0-16383]slot上,cluster 负责维护node<->slot<->value

Redis 集群中内置了 16384 个哈希槽，当需要在 Redis 集群中放置一个 key-value 时，redis 先对 key 使用 crc16 算法算出一个结果，然后把

结果对 16384 求余数，这样每个 key 都会对应一个编号在 0-16383 之间的哈希槽，redis 会根据节点数量大致均等的将哈希槽映射到不同的节点

![](https://github.com/aluxs/imags/blob/master/rediscluster03.png)



#### Redis集群的搭建

Redis集群中至少应该有三个节点。要保证集群的高可用，需要每个节点有一个备份机。

Redis集群至少需要6台服务器。

搭建伪分布式。可以使用一台虚拟机运行6个redis实例。需要修改redis的端口号7001-7006

#### 集群搭建环境

1、使用ruby脚本搭建集群。需要ruby的运行环境。

安装ruby

yum install ruby

yum install rubygems

2、安装ruby脚本运行使用的包。

[root@localhost ~]# gem install redis-3.0.0.gem 

Successfully installed redis-3.0.0

1 gem installed

Installing ri documentation for redis-3.0.0...

Installing RDoc documentation for redis-3.0.0...

[root@localhost ~]# 

[root@localhost ~]# cd redis-3.0.0/src

[root@localhost src]# ll *.rb

-rwxrwxr-x. 1 root root 48141 Apr  1  2015 redis-trib.rb


搭建步骤

需要6台redis服务器。搭建伪分布式。

需要6个redis实例。

需要运行在不同的端口7001-7006

第一步：创建6个redis实例，每个实例运行在不同的端口。需要修改redis.conf配置文件。配置文件中还需要把cluster-enabled yes前的注释去掉。

![](https://github.com/aluxs/imags/blob/master/rediscluster04.png)

第二步：启动每个redis实例。

第三步：使用ruby脚本搭建集群。

./redis-trib.rb create --replicas 1 192.168.25.153:7001 192.168.25.153:7002 192.168.25.153:7003 192.168.25.153:7004 

192.168.25.153:7005 192.168.25.153:7006


创建关闭集群的脚本：
[root@localhost redis-cluster]# vim shutdow-all.sh

redis01/redis-cli -p 7001 shutdown

redis02/redis-cli -p 7002 shutdown

redis03/redis-cli -p 7003 shutdown

redis04/redis-cli -p 7004 shutdown

redis05/redis-cli -p 7005 shutdown

redis06/redis-cli -p 7006 shutdown

[root@localhost redis-cluster]# chmod u+x shutdow-all.sh 


#### 集群的使用方法

Redis-cli连接集群。

[root@localhost redis-cluster]# redis01/redis-cli -p 7002 -c

-c：代表连接的是redis集群


#### 连接集群版

第一步：添加Jedis  jar maven坐标：

<dependency>

    <groupId>redis.clients</groupId>

    <artifactId>jedis</artifactId>

    <version>2.9.0</version>

</dependency>

第二步：使用JedisCluster对象。需要一个Set<HostAndPort>参数。Redis节点的列表。

第三步：直接使用JedisCluster对象操作redis。在系统中单例存在。

第四步：打印结果

第五步：系统关闭前，关闭JedisCluster对象。

@Test

	public void testJedisCluster() throws Exception {

		// 第一步：使用JedisCluster对象。需要一个Set<HostAndPort>参数。Redis节点的列表。

		Set<HostAndPort> nodes = new HashSet<>();

		nodes.add(new HostAndPort("192.168.25.153", 7001));

		nodes.add(new HostAndPort("192.168.25.153", 7002));

		nodes.add(new HostAndPort("192.168.25.153", 7003));

		nodes.add(new HostAndPort("192.168.25.153", 7004));

		nodes.add(new HostAndPort("192.168.25.153", 7005));

		nodes.add(new HostAndPort("192.168.25.153", 7006));

		JedisCluster jedisCluster = new JedisCluster(nodes);

		// 第二步：直接使用JedisCluster对象操作redis。在系统中单例存在。

		jedisCluster.set("hello", "100");

		String result = jedisCluster.get("hello");

		// 第三步：打印结果

		System.out.println(result);

		// 第四步：系统关闭前，关闭JedisCluster对象。

		jedisCluster.close();

	}

spring整合集群：

接口定义：

public interface JedisClient {

	String set(String key, String value);

	String get(String key);

	Boolean exists(String key);

	Long expire(String key, int seconds);

	Long ttl(String key);

	Long incr(String key);

	Long hset(String key, String field, String value);

	String hget(String key, String field);

	Long hdel(String key, String... field);
}


实现接口：

import org.springframework.beans.factory.annotation.Autowired;

import redis.clients.jedis.JedisCluster;

public class JedisClientCluster implements JedisClient {
	
	@Autowired

	private JedisCluster jedisCluster;

	@Override

	public String set(String key, String value) {

		return jedisCluster.set(key, value);

	}

	@Override

	public String get(String key) {

		return jedisCluster.get(key);
	}


	@Override

	public Boolean exists(String key) {

		return jedisCluster.exists(key);

	}

	@Override

	public Long expire(String key, int seconds) {

		return jedisCluster.expire(key, seconds);

	}

	@Override

	public Long ttl(String key) {

		return jedisCluster.ttl(key);

	}

	@Override

	public Long incr(String key) {

		return jedisCluster.incr(key);

	}

	@Override

	public Long hset(String key, String field, String value) {

		return jedisCluster.hset(key, field, value);

	}

	@Override

	public String hget(String key, String field) {

		return jedisCluster.hget(key, field);

	}

	@Override

	public Long hdel(String key, String... field) {

		return jedisCluster.hdel(key, field);

	}

}

spring配置文件：

<!-- 集群版的配置 -->

	<bean id="jedisCluster" class="redis.clients.jedis.JedisCluster">

		<constructor-arg>

			<set>

				<bean class="redis.clients.jedis.HostAndPort">

					<constructor-arg name="host" value="192.168.25.153"></constructor-arg>

					<constructor-arg name="port" value="7001"></constructor-arg>

				</bean>

				<bean class="redis.clients.jedis.HostAndPort">

					<constructor-arg name="host" value="192.168.25.153"></constructor-arg>

					<constructor-arg name="port" value="7002"></constructor-arg>

				</bean>

				<bean class="redis.clients.jedis.HostAndPort">

					<constructor-arg name="host" value="192.168.25.153"></constructor-arg>

					<constructor-arg name="port" value="7003"></constructor-arg>

				</bean>

				<bean class="redis.clients.jedis.HostAndPort">

					<constructor-arg name="host" value="192.168.25.153"></constructor-arg>

					<constructor-arg name="port" value="7004"></constructor-arg>

				</bean>

				<bean class="redis.clients.jedis.HostAndPort">

					<constructor-arg name="host" value="192.168.25.153"></constructor-arg>

					<constructor-arg name="port" value="7005"></constructor-arg>

				</bean>

				<bean class="redis.clients.jedis.HostAndPort">

					<constructor-arg name="host" value="192.168.25.153"></constructor-arg>

					<constructor-arg name="port" value="7006"></constructor-arg>

				</bean>

			</set>

		</constructor-arg>

	</bean>

	<bean id="jedisClientCluster" class="com.jedis.JedisClientCluster"/>
