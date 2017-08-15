The Apache Gora open source framework provides an in-memory data model and persistence for big data. Gora supports persisting to column stores, key value stores, document stores and RDBMSs, and analyzing the data with extensive Apache Hadoop™ MapReduce support. Gora uses the Apache Software License v2.0. For more information, visit: http://gora.apache.org/

******Downloading and Installing Gora******
* Download and install Maven to manage Gora, download and install Maven from here: https://maven.apache.org/
* To download Gora, go to: http://gora.apache.org/downloads.html
* To install and compile Gora, go to: http://gora.apache.org/current/tutorial.html
* In mac, enable Remote Login. To enable Remote Login, go to: Apple-> System Preference-> Sharing-> check Remote Login

******Downloading and Installing Hbase******
* To download Hbase, go to: http://www.apache.org/dyn/closer.cgi/hbase/
* To install Hbase, go to: http://hbase.apache.org/book.html#quickstart

******Getting Hbase to work with Gora******
* Make sure you have Hbase installed and working on your machine
* As a default, gora.properties should already have Hbase as the default database, if not, then modify gora.properties file by changing the default: 
``` gora.datastore.default=org.apache.gora.hbase.store.HBaseStore ```

* As a default, Gora should already have an Hbase mapping file. If not, create a mapping file with the name “gora-hbase-mapping.xml” and paste the following content:
```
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
```

* Compile Gora with the command: 
```
$ mvn clean install
```
* If you have already compiled Gora, use the following command instead: 
```
$ mvn clean install -DskipTests
```
* Make sure you start Hbase shell before using Gora, start Hbase shell using the commands: 
```
$ cd hbase
$ bin/start-hbase.sh
$ bin/hbase shell
```
******Downloading and Installing MongoDB******
* To download MongoDB, go to: https://www.mongodb.com/download-center#community
* To install MongoDB, go to: https://treehouse.github.io/installation-guides/mac/mongo-mac.html

******Getting MongoDB to work with Gora******
* Make sure you have MongoDB installed and working on your machine
* Change gora.properties to have MongoDB as the default database. Modify gora.properties file as follows: https://github.com/apache/gora/blob/master/gora-mongodb/src/test/conf/gora.properties
* As a default, Gora does not have a mapping file for MongoDB. Create gora-mongodb-mapping.xml file. This is an example of a mapping file for MongoDB: 
```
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
```
* Add gora-mongodb artifact to pom.xml file as follows:
```
<dependency>
      <groupId>org.apache.gora</groupId>
      <artifactId>gora-mongodb</artifactId>
      <version>${project.version}</version>
    </dependency>
```
   Replace ${project.version} by MongoDB version 

* Edit the file gora.properties as follows:

```
gora.datastore.autocreateschema=true
gora.datastore.default=org.apache.gora.mongodb.store.MongoStore
gora.mongodb.override_hadoop_configuration=false
gora.mongodb.mapping.file=/gora-mongodb-mapping.xml
gora.mongodb.servers=localhost:27017
gora.mongodb.db=test
gora.mongodb.readpreference=primary
gora.mongodb.writeconcern=acknowledged

gora.datastore.autocreateschema=true
gora.sqlstore.jdbc.driver=org.hsqldb.jdbcDriver
gora.sqlstore.jdbc.url=jdbc:hsqldb:file:./hsql-data

gora.solrstore.solr.url=http://localhost:8983/solr
gora.solrstore.solr.commitwithin=0
gora.solrstore.solr.batchsize=100
gora.solrstore.solr.solrjserver=http

#JCache dataStore properties
gora.cache.datastore.default=org.apache.gora.jcache.store.JCacheStore
gora.datastore.jcache.provider=com.hazelcast.cache.impl.HazelcastServerCachingProvider
gora.datastore.jcache.hazelcast.config=hazelcast.xml
```

* Edit the file /etc/hosts as follows:
```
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
```
   make sure your replace “LMC-056430” by your computer name. 
* If you have already compiled Gora, recompile using the command: 
```
$ mvn clean install –DskipTests
```
* Make sure you start your MongoDB shell before using Gora. To start MongoDB shell, use the command:
```
$ cd mongodb
$ ./bin/mongo
```
******Common Errors in Gora******

1- Java Mismatch error 

![](https://raw.githubusercontent.com/stccenter/gora/master/Images/java-mismatch-error.png)

To fix this error, change the JAVA_HOME environment by the following command: 
Export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_131.jdk /Contents/Home
For more information about this error, visit https://stackoverflow.com/questions/10382929/how-to-fix-java-lang-unsupportedclassversionerror-unsupported-major-minor-versi

2- Unable to load native-hadoop library for your platform error

![](https://raw.githubusercontent.com/stccenter/gora/master/Images/hadoop_library_error.png)

To fix this error, make sure you start your shell before using Gora and that your database is set up correctly

3- Connection refused error

![](https://raw.githubusercontent.com/stccenter/gora/master/Images/connection_refuse_error.png)

To fix this error, enable Remote Login. In mac, go to Apple -> System Preference -> Sharing and check Remote Login



 

