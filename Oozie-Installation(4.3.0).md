OOZIE  
•	OOZIE 安装  apache  版本   
•	http://www.apache.org/dyn/closer.lua/oozie/4.3.0  
•	下载对应的安装包  本案例 安装4.3.0 版本。  
•	先看官方文档   
系统需求
System Requirements  
•	Unix box (tested on Mac OS X and Linux)  
•	Java JDK 1.7+  
•	Maven 3.0.1+  
•	Hadoop 0.20.2+  
•	Pig 0.7+  
JDK commands (java, javac) must be in the command path.  
The Maven command (mvn) must be in the command path.  

PIG 的安装提示可以先不管   
  
Maven 安装
```
[root@wh ~]# mvn -version
Apache Maven 3.5.0 (ff8f5e7444045639af65f6095c62210b5713f426; 2017-04-03T15:39:06-04:00)
Maven home: /home/software/apache-maven-3.5.0
Java version: 1.8.0_151, vendor: Oracle Corporation
Java home: /home/software/jdk1.8.0_151/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "3.10.0-693.el7.x86_64", arch: "amd64", family: "unix"
[root@wh ~]#
```
并修改仓库地址 为阿里云 
```
<mirror>
     <id>nexus</id>
     <mirrorOf>*</mirrorOf> 
     <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
</mirror>
```
JDK 安装
```
[root@wh ~]#  java -version
java version "1.8.0_151"
Java(TM) SE Runtime Environment (build 1.8.0_151-b12)
Java HotSpot(TM) 64-Bit Server VM (build 25.151-b12, mixed mode)
```
HADOOP 安装
```
[root@wh ~]# hadoop version
Hadoop 2.7.7
Subversion Unknown -r c1aad84bd27cd79c3d1a7dd58202a8c3ee1ed3ac
Compiled by stevel on 2018-07-18T22:47Z
Compiled with protoc 2.5.0
From source with checksum 792e15d20b12c74bd6f19a1fb886490
This command was run using /home/software/hadoop-2.7.7/share/hadoop/common/hadoop-common-2.7.7.jar
```
下载并解压 oozie 
下载地址[links](http://www.apache.org/dyn/closer.lua/oozie/4.3.0)
```
[root@wh software]# tar -zxvf oozie-4.3.0.tar.gz
##相关目录如下
[root@wh oozie-4.3.0]# ls
bin     client  distro  examples    LICENSE.txt  minitest    pom.xml     release-log.txt  source-headers.txt  tools  webapp    zookeeper-security-tests
builds  core    docs    hadooplibs  login        NOTICE.txt  README.txt  sharelib         src                 utils  work.log
```
修改pom.xml 文件   
注意将文件里的java version相关的东西修改为当前版本（默认的是1.7）

执行 编译 
相关参数参考 [links](http://oozie.apache.org/docs/4.3.0/ENG_Building.html#Build_Options_Reference)
```
cd oozie-4.3.0
bin/mkdistro.sh  -DskipTests -Puber -Phadoop-2 \
-Dhadoop.version=2.7.7 \
-Dhadoop.auth.version=2.7.7 \
-Ddistcp.version=2.7.7 \
-Dsqoop.version=1.4.6 \
-Dhive.version=2.3.3 \
-Dhbase.version=1.2.0
```
这里需要修改hadoop版本 hive版本 hbase 版本  
全程大约  20分钟

备注 我这样做遇到很多问题 
最后 直接修改pom.xml 里的hadoop  version
等相关参数 。上传后编译 
bin/mkdistro.sh  -DskipTests -Puber -Phadoop-2  

编译完成后 
将target 目录里的文件拿出来 
解压  修改  conf  配置文件
oozie-4.3.0/conf   oozie-site.xml 

```
<!--mysql作为元数据存放的数据库-->
<property>
    <name>oozie.service.JPAService.jdbc.driver</name>
    <value>com.mysql.jdbc.Driver</value>
    <description>
        JDBC driver class.
    </description>
</property>
<property>
    <name>oozie.service.JPAService.jdbc.url</name>
    <value>jdbc:mysql://192.168.127.11:3306/oozie</value>
    <description>
        JDBC URL.
    </description>
</property>
<property>
    <name>oozie.service.JPAService.jdbc.username</name>
    <value>root</value>
    <description>
        DB user name.
    </description>
</property>
<property>
    <name>oozie.service.JPAService.jdbc.password</name>
    <value>123456</value>
    <description>
        DB user password.
        IMPORTANT: if password is emtpy leave a 1 space string, the service trims the value,
        if empty Configuration assumes it is NULL.
    </description>
</property>
<!--设置Hadoop的配置文件的路径-->
<property>
    <name>oozie.service.HadoopAccessorService.hadoop.configurations</name>
    <value>*=/opt/hadoop-2.6.0/etc/hadoop</value>
    <description>
        Comma separated AUTHORITY=HADOOP_CONF_DIR, where AUTHORITY is the HOST:PORT of
        the Hadoop service (JobTracker, YARN, HDFS). The wildcard '*' configuration is
        used when there is no exact match for an authority. The HADOOP_CONF_DIR contains
        the relevant Hadoop *-site.xml files. If the path is relative is looked within
        the Oozie configuration directory; though the path can be absolute (i.e. to point
        to Hadoop client conf/ directories in the local filesystem.
    </description>
</property>
<!--设置Spark的配置文件的路径-->
<property>
    <name>oozie.service.SparkConfigurationService.spark.configurations</name>
    <value>*=/opt/spark-1.4.0-bin-hadoop2.6-hive/conf</value>
    <description>
        Comma separated AUTHORITY=SPARK_CONF_DIR, where AUTHORITY is the HOST:PORT of
        the ResourceManager of a YARN cluster. The wildcard '*' configuration is
        used when there is no exact match for an authority. The SPARK_CONF_DIR contains
        the relevant spark-defaults.conf properties file. If the path is relative is looked within
        the Oozie configuration directory; though the path can be absolute.  This is only used
        when the Spark master is set to either "yarn-client" or "yarn-cluster".
    </description>
</property>
<!--
设置系统库存放在hdfs中，注意只有在job.properties中将设置oozie.use.system.libpath=true才会引用系统库
。注意，下面ns1是namenode的逻辑名称，根据自己集群的情况进行更改即可-->
<property>
    <name>oozie.service.WorkflowAppService.system.libpath</name>
    <value>hdfs://ns1/user/${user.name}/share/lib</value>
    <description>
        System library path to use for workflow applications.
        This path is added to workflow application if their job properties sets
        the property 'oozie.use.system.libpath' to true.
    </description>
</property>
```


5）启动前的初始化
a. 打war包  
bin/oozie-setup.sh prepare-war

b. 初始化数据库
bin/ooziedb.sh create -sqlfile oozie.sql -run


c. 修改oozie-4.2.0/oozie-server/conf/server.xml文件，注释掉下面的记录
<!--<Listener className="org.apache.catalina.mbeans.ServerLifecycleListener" />-->

d. 上传jar包
bin/oozie-setup.sh sharelib create -fs hdfs://node1:8020 








