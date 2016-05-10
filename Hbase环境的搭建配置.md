wiki涉及HBase系统的搭建

1、确保hadoop系统已经安装好了，例子上的系统是Hadoop2.6的伪分布式系统

2、去http://mirror.bit.edu.cn/apache/hbase/（或者其任何镜像地址） 下载Hbase。当前使用的是HBase 0.98.17-hadoop2 ，注意hbase版本跟hadoop版本的对应，0.98以前是分版本对应的，以后应该不是。解压hbase-0.98.19-hadoop2-bin.tar.gz至大数据目录 /apache. cd hbase-0.98.19-hadoop2

3、修改配置文件：
    3.1 修改 hbase-env.sh
        export JAVA_HOME=/usr/java/jdk1.8.0_91
        export HBASE_MANAGES_ZK=true // 告诉hbase使用自带的zk
    3.2 vim hbase-site.xml

    <configuration>
	<!-- 指定hbase在HDFS上存储的路径 -->
	<property>
		<name>hbase.rootdir</name>
		<value>hdfs://ns1/hbase</value>
	</property>
	<!-- 指定hbase是分布式的 -->
	<property>
		<name>hbase.cluster.distributed</name>
		<value>true</value>
	</property>
	<!-- 指定zk的地址，多个用“,”分割 -->
	<property>
		<name>hbase.zookeeper.quorum</name>
		<value>itcast04:2181,itcast05:2181,itcast06:2181</value>
	</property>
        <!-- ZooKeeper配置文件zoo.cfg中的dataDir。zookeeper存储数据库快照的位置。 -->
        <property>
               <name>hbase.zookeeper.property.dataDir</name>
               <value>/data/hbase/zookeeper</value>
               </property>
    </configuration>

4、可以启动hbase了，在命令行输入 hbase shell

    Version 0.98.17-hadoop2, rd5f8300c082a75ce8edbbe08b66f077e7d663a4a, Fri Jan 15 22:46:43 PST 2016

    hbase(main):001:0> list

 


