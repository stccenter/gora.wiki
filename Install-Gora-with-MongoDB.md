Installing Gora 
•	Go to: http://gora.apache.org/downloads.html
•	Download (0.7 src.tar.gz) file 
•	Unzip file
•	Install a database and make sure it’s working, follow the direction below for installing Hbase and MongoDB
•	Compile Gora:
o	Go to Gora directory by the command: cd gora
o	Compile using Maven: mvn clean install 
o	Use Gora compiler: bin/gora goracompiler gora-tutorial/src/main/avro /pageview.json gora-tutorial/src/main/java/
•	Make sure you enable remote login
o	In mac, go to Apple -> System Preference -> Sharing and check Remote Login 
•	Start the database shell before parsing the file
o	For hbase:
cd hbase
bin/start-hbase.sh
bin/hbase shell

o	For mongoDB: 
cd mongo
./bin/mongo
•	Use the command below to parse the file: 
bin/gora logmanager -parse gora-tutorial/src/main/resources/access.log
•	Follow direction on this page for more information: http://gora.apache.org/current/quickstart.html

Note: Need to install Maven to manage Gora, download Maven binary file from here: https://maven.apache.org/download.cgi

Installing HBase:
•	Download hbase from here: http://www.apache.org/dyn/closer.cgi/hbase/
•	In the directory that hbase was installed, create a directory called hbase-data and create two directories inside of it, “hbase” and “zookeeper”
•	Unzip hbase file, go to hbase directory, set java home environment using the command: 
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_131.jdk/Contents /Home
•	Modify the command accordingly based on your computer
•	Edit the file conf/hbase-site.xml: 

<configuration>
  <property>
    <name>hbase.rootdir</name>
    <value>file:///home/testuser/hbase</value>
  </property>
  <property>
    <name>hbase.zookeeper.property.dataDir</name>
    <value>/home/testuser/zookeeper</value>
  </property>
</configuration>


•	Replace the two paths:      <value>file:///home/testuser/hbase</value> and <value>/home/testuser/zookeeper</value>
by the path where the two files where created  
•	For more information, go here: http://hbase.apache.org/book.html#quickstart

Getting Gora to work with Hbase:
•	Make sure you have Hbase installed and working
•	As a default, gora.properties should already support Hbase, if not, then go to gora-tutorial/conf/gora.properties and make sure you have the following: 
gora.datastore.default=org.apache.gora.hbase.store.HBaseStore

•	As a default, hbase mapping file should already be in gora-tutorial/conf, if not, create a mapping file with the name “gora-hbase-mapping.xml” and paste the following content:

<gora-otd>
  <table name="Pageview"> <!-- optional descriptors for tables -->
    <family name="common"/> <!-- This can also have params like compression, bloom filters -->
    <family name="http"/>
    <family name="misc"/>
  </table>

  <class name="org.apache.gora.tutorial.log.generated.Pageview" keyClass="java.lang.Long" table="AccessLog">
    <field name="url" family="common" qualifier="url"/>
    <field name="timestamp" family="common" qualifier="timestamp"/>
    <field name="ip" family="common" qualifier="ip" />
    <field name="httpMethod" family="http" qualifier="httpMethod"/>
    <field name="httpStatusCode" family="http" qualifier="httpStatusCode"/>
    <field name="responseSize" family="http" qualifier="responseSize"/>
    <field name="referrer" family="misc" qualifier="referrer"/>
    <field name="userAgent" family="misc" qualifier="userAgent"/>
  </class>

  <class name="org.apache.gora.tutorial.log.generated.MetricDatum" keyClass="java.lang.String" table="Metrics">
    <field name="metricDimension" family="common"  qualifier="metricDimension"/>
    <field name="timestamp" family="common" qualifier="ts"/>
    <field name="metric" family="common" qualifier="metric"/>
  </class>

</gora-otd>

•	Compile gora using the command: mvn clean install
o	If you have already compiled it before, use this command instead: mvn clean install –DskipTests 
•	Start the shell using the commands: 
cd hbase
bin/start-hbase.sh
bin/hbase shell
•	Use logmanager to manage database 

Installing MongoDB
•	Download mongodb from here: https://www.mongodb.com/download-center#community
•	Unzip file 
•	Use the command: brew install mongodb 
•	Make data directory by the command: mkdir –p /data/db
•	Make sure that /data/db directory has the right permissions by the command:
sudo chown –R ‘username’ /data/db
#Enter password 
•	To start the mongo shell, use: ./bin/mongo
•	For more information, visit:
o	 https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/
o	https://docs.mongodb.com/manual/mongo/

Getting MongoDB to work with Gora: 
•	Make sure you have MongoDB installed and working 
•	Change the default database to MongoDB:
o	Go to gora/gora-tutorial/conf/gora.properties and add the following lines found here: https://github.com/apache/gora/blob/master/gora-mongodb/src/test/conf/gora.properties
•	As default, mapping file for mongodb doesn’t exist therefore, create a mapping file for mongoDB
o	Go to gora/gora-tutorial/conf 
o	Create gora-mongodb-mapping.xml with the following content:

<gora-otd>

  <class name="org.apache.gora.tutorial.log.generated.Pageview" keyClass="java.lang.Long" document="AccessLog">
    <field name="url" docfield="url" type="string"/>
    <field name="timestamp" docfield="timestamp" type="int32"/>
    <field name="ip" docfield="ip" type="string" />
    <field name="httpMethod" docfield="httpMethod" type="string"/>
    <field name="httpStatusCode" docfield="httpStatusCode" type="int32"/>
    <field name="responseSize" docfield="responseSize" type="int32"/>
    <field name="referrer" docfield="referrer" type="string"/>
    <field name="userAgent" docfield="userAgent" type="string"/>
  </class>

  <class name="org.apache.gora.tutorial.log.generated.MetricDatum" keyClass="java.lang.String" document="Metrics">
    <field name="metricDimension" docfield="metricDimension" type="string"/>
    <field name="timestamp" docfield="timestamp" type="long"/>
    <field name="metric" docfield="timestamp" type="long"/>
  </class>

</gora-otd>

•	Add gora-mongodb artifact to gora-tutorial/pom.xml as follows:
<dependency>
      <groupId>org.apache.gora</groupId>
      <artifactId>gora-mongodb</artifactId>
      <version>${project.version}</version>
    </dependency>
o	Replace ${project.version} by mongodb version 
•	Edit the file /etc/hosts as follows:
##
# Host Database
#
# localhost is used to configure the loopback interface
# when the system is booting.  Do not change this entry.
##
127.0.0.1              LMC-056430
127.0.0.1              localhost
255.255.255.255                broadcasthost
::1             localhost
fe80::1%lo0     localhost

	make sure your replace “LMC-056430” by your computer name 
•	If you have already compiled Gora, recompile using the command: mvn clean install –DskipTests
•	Before using Gora, make sure to start your mongo shell by the following command: ./bin/mongo
•	Use logmanager to manage database 

Common errors in Gora:
•	Exception in thread "main" java.lang.UnsupportedClassVersionError: org/apache/gora/tutorial/log/LogManager : Unsupported major.minor version 52.0
o	This error means that you are using an older version of Java, more information is found here: https://stackoverflow.com/questions/10382929/how-to-fix-java-lang-unsupportedclassversionerror-unsupported-major-minor-versi
o	The way to fix that error is to change Java home by the following command: 
Export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_131.jdk /Contents/Home
o	Make sure you change your path accordingly 
•	Exception in thread "main" java.lang.UnsupportedClassVersionError: org/apache/gora/tutorial/log/LogManager : Unsupported major.minor version 51.0
o	This is a similar error to the pervious one, it means that you are using a newer version of Java so change Java home to use an older version of Java: use the command below: export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents /Home
•	Util.NativeCodeLoader: Unable to load native-hadoop library for your platform 
o	Make sure you have started your database shell
•	java.net.ConnectException: Connection refused at sun.nio.ch.SocketChannelImpl.checkConnect(Native Method)
o	make sure you enable remote login 
♣	In mac, go to Apple -> System Preference -> Sharing and check Remote Login 
•	SLF4J: Class path contains multiple SLF4J bindings.
o	Go to gora/gora-tutrial/lib
o	Remove slf4j-simple-1.6.6.jar 





