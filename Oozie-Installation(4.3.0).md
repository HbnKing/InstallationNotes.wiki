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
全程大约  






