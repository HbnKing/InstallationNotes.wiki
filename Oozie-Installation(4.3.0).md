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


修改pom.xml 文件   
注意将文件里的java version相关的东西修改为当前版本（默认的是1.7）

执行 编译 
相关参数参考 [links](http://oozie.apache.org/docs/4.3.0/ENG_Building.html#Build_Options_Reference)
```
cd oozie-4.3.0
 bin/mkdistro.sh  -Puber -Phadoop-2 -Dhadoop.version=2.7.7 -Dhadoop.auth.version=2.7.7 -Ddistcp.version=2.7.7 -Dsqoop.version=1.4.6 -Dhive.version=2.3.3 -DskipTests
```
这里需要修改hadoop版本 如果有其他组件 也需要修改 hive版本 hbase 版本  
这个有个问题 测试用例并没有跳过 ，无奈 删除了了src/test/下的部分文件
全程大约  20分钟
之后执行成功
```
[INFO] 
[INFO] Apache Oozie Main .................................. SUCCESS [  0.572 s]
[INFO] Apache Oozie Hadoop Utils hadoop-2-4.3.0 ........... SUCCESS [  1.029 s]
[INFO] Apache Oozie Hadoop Distcp hadoop-2-4.3.0 .......... SUCCESS [  0.056 s]
[INFO] Apache Oozie Hadoop Auth hadoop-2-4.3.0 Test ....... SUCCESS [  0.165 s]
[INFO] Apache Oozie Hadoop Libs ........................... SUCCESS [  0.007 s]
[INFO] Apache Oozie Client ................................ SUCCESS [  5.435 s]
[INFO] Apache Oozie Share Lib Oozie ....................... SUCCESS [  1.040 s]
[INFO] Apache Oozie Share Lib HCatalog .................... SUCCESS [  4.498 s]
[INFO] Apache Oozie Share Lib Distcp ...................... SUCCESS [  0.342 s]
[INFO] Apache Oozie Core .................................. SUCCESS [ 22.271 s]
[INFO] Apache Oozie Share Lib Streaming ................... SUCCESS [  3.533 s]
[INFO] Apache Oozie Share Lib Pig ......................... SUCCESS [  5.347 s]
[INFO] Apache Oozie Share Lib Hive ........................ SUCCESS [  5.261 s]
[INFO] Apache Oozie Share Lib Hive 2 ...................... SUCCESS [  3.339 s]
[INFO] Apache Oozie Share Lib Sqoop ....................... SUCCESS [  1.110 s]
[INFO] Apache Oozie Examples .............................. SUCCESS [  2.508 s]
[INFO] Apache Oozie Share Lib Spark ....................... SUCCESS [  3.481 s]
[INFO] Apache Oozie Share Lib ............................. SUCCESS [ 17.742 s]
[INFO] Apache Oozie Docs .................................. SUCCESS [ 19.937 s]
[INFO] Apache Oozie WebApp ................................ SUCCESS [01:42 min]
[INFO] Apache Oozie Tools ................................. SUCCESS [  2.297 s]
[INFO] Apache Oozie MiniOozie ............................. SUCCESS [  2.206 s]
[INFO] Apache Oozie Distro ................................ SUCCESS [01:32 min]
[INFO] Apache Oozie ZooKeeper Security Tests .............. SUCCESS [ 18.104 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 05:16 min
[INFO] Finished at: 2018-11-28T01:26:42-05:00
[INFO] Final Memory: 747M/1463M
[INFO] ------------------------------------------------------------------------

Oozie distro created, DATE[2018.11.28-06:21:25GMT] VC-REV[unavailable], available at [/home/software/oozie-4.3.0/distro/target]
``` 

文件已经生成 
```
[root@wh target]# pwd
/home/software/oozie-4.3.0/distro/target
[root@wh target]# ls
antrun       classes         maven-shared-archive-resources  oozie-4.3.0-distro.tar.gz  test-classes
archive-tmp  maven-archiver  oozie-4.3.0-distro              oozie-distro-4.3.0.jar     tomcat
[root@wh target]# 
```
配置环境变量

修改oozie 的配置文件  


在 $OOZIE_HOME/conf 下  oozie-site.xml 文件中  。
增加配置 




创建oozie 数据库
`create database oozie;`  

在oozie-4.3.0（安装目录）目录下，新建文件夹libext，cd到$HADOOP_HOME/ 下，执行如下命令，把jar包全都copy到该目录下  
find -name *.jar |xargs  -t -i cp {} /home/software/oozie/oozie-4.3.0/libext/
注意：需要将libext中的hsqldb-2.0.0.jar删掉，否则会引起jar包冲突  
```
[root@wh libext]# ls | grep hsqldb-2.0.0.jar
hsqldb-2.0.0.jar
[root@wh libext]# rm hsqldb-2.0.0.jar 
rm: remove regular file ‘hsqldb-2.0.0.jar’? y
```
将下载好的ext-2.2.zip和mysql驱动包也放到libext目录下  
  





5）启动前的初始化
a. 打war包  
bin/oozie-setup.sh prepare-war

b. 初始化数据库
bin/ooziedb.sh create -sqlfile oozie.sql -run


c. 修改oozie-4.2.0/oozie-server/conf/server.xml文件，注释掉下面的记录
<!--<Listener className="org.apache.catalina.mbeans.ServerLifecycleListener" />-->

d. 上传jar包
bin/oozie-setup.sh sharelib create -fs hdfs://node1:8020 








