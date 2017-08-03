The Apache Gora open source framework provides an in-memory data model and persistence for big data. Gora supports persisting to column stores, key value stores, document stores and RDBMSs, and analyzing the data with extensive Apache Hadoop™ MapReduce support. Gora uses the Apache Software License v2.0. For more information, visit: http://gora.apache.org/

******Downloading and Installing Gora******
* Download and Install Maven to manage Gora, download and install Maven from here: https://maven.apache.org/
* To Download Gora, Go to: http://gora.apache.org/downloads.html
* To install and compile Gora, Go to: http://gora.apache.org/current/tutorial.html
* In mac, enable Remote Login. To enable Remote Login, go to: Apple-> System Preference-> Sharing-> check Remote Login

******Downloading and Installing Hbase******
* To Download Hbase, Go to: http://www.apache.org/dyn/closer.cgi/hbase/
* To Install Hbase, Go to: http://hbase.apache.org/book.html#quickstart

******Getting Hbase to work with Gora******
* Make sure you have Hbase installed and working on your machine
* As a default, gora.properties should already have Hbase as the default database, if not, then modify gora.properties file by changing the default: 
gora.datastore.default=org.apache.gora.hbase.store.HBaseStore
* As a default, Gora should already have an Hbase mapping file. If not, create a mapping file with the name “gora-hbase-mapping.xml” and paste the following content:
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

* Compile Gora with the command: 
    $ mvn clean install
* If you have already compiled Gora, use the following command instead: 
    $ mvn clean install -DskipTests
* Make sure you start Hbase shell before using Gora, start Hbase shell using the commands: 
    $ cd hbase
    $ bin/start-hbase.sh
    $ bin/hbase shell

