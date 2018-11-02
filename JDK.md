### JDK

1.JDK简介:

JDK（Java Development Kit）是Sun Microsystems针对Java开发员的产品。自从Java推出以来，JDK已经成为使用最广泛的Java SDK。JDK 是整个Java的核心，包括了Java运行环境、Java工具和Java基础类库。JDK是学好Java的第一步。从SUN的JDK5.0开始，提供了泛型等非常实用的功能，其版本也不断更新，运行效率得到了非常大的提高。

2.JDK下载：

网址：http://www.oracle.com/index.html 、http://www.java.sun.com

3.JDK目录介绍：

    1.bin目录：存放Java的编译器、解释器等工具(可执行文件)。

    2.db目录：JDK7附带的一个轻量级的数据库，名字叫做Derby。

    3.include目录：存放的调用系统资源的接口文件。

    4.jre目录：存放Java运行环境文件。

    5.lib目录：存放Java的类库文件。

    6.src.zip文件：JDK提供的类的源代码。

安装JDK需要注意的事项：

    1.安装路径中不要包含中文。

    2.安装路径中不要包含空格。

4.JRE简

JRE  Java Runtime Environment Java运行环境。包括Java虚拟机(JVM Java Virtual Machine)和Java程序所需的核心类库等，如果想要运行一个开发好的Java程序，计算机中只需要安装JRE即可。

5.配置环境变量：

  1.创建JAVA_HOME的变量：

   JAVA_HOME=JDK的安装目录

  2.配置path：

    %JAVA_HOME%/bin


    以后需要更换JDK的目录时，只需要更换JAVA_HOME的目录即可。

    设置临时变量：

	set ： 查看所有的环境变量信息。

	set  变量名 ：查看具体一个环境变量的值。

        set  变量名=：清空一个环境变量的值。

        set  变量名=具体值 ：给指定变量定义具体值。

想要在原有环境变量值基础上添加新值呢？

首先，通过%变量名%操作符获取到原有环境变量的值。

然后加上新值后在定义给该变量名即可

举例：给path环境变量加入新值

set  path=新值;%path%

注意：这种配置方式只在当前dos窗口有效。窗口关闭，配置消失。

6. classpath环境变量

1.classpath的作用: 作用是指定类搜索路径，要使用已经编写好的类，前提当然是能够找到它们了，一旦配置了classpath路径信息的时候，jvm与java编译器都会根据classpath指定的路径去寻找class文件。

2.如何设置当前目录（.）

set classpath=.;设置路径 与 set classpath=设置路径;.有什么区别?

“.”在前面的时候，java虚拟机会先从当前路径去寻找class文件，然后再到指定的路径去需找。如果”.”在后面，java虚拟机则会先寻找指定好的路径,
然后再在当前的路径去寻找。

设置classpath的时候要加上 ; 就会在当前目录下查找。