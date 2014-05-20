### Deploying the OBA apps in Tomcat web server (Linux)

**Assumptions:**
Build dependencies have been met including the following libraries:
- Tomcat6
- OpenJdk6
- git
- Maven3
- MySql5.x or hsqldb

On Ubuntu 12.04 LTS, this can be accomplished via:
```
    user@ubuntu:~$ sudo apt-get install tomcat6 git openjdk-6-jdk mysql-server
```
And then retrieving and installing apache-maven-3.0.x.tar.gz (http://maven.apache.org/download.cgi)

The procedure goes like this:

- Download the source: (if you are first time using "git clone to github" from your linux box you may need to set up SSH Keys, follow this: https://help.github.com/articles/generating-ssh-keys#platform-linux. if not you will get this error: "The authenticity of host 'github.com (1.3.2.1)' can't be established.")

```
    user@ubuntu:~/src$ git clone git@github.com:OneBusAway/onebusaway-application-modules.git
    user@ubuntu:~src$ cd onebusaway-application-modules
```

- Build it (it takes a some time to finish)

```
    user@ubuntu:~src/onebusaway-application-modules$ mvn clean install
```

- Deploy it

```
    user@ubuntu:~src/onebusaway-application-modules$ sudo cp onebusaway-combined-webapp/target/onebusaway-combined-webapp-1.x.x-full.war /var/lib/tomcat6/webapps/ROOT.war
```

- The following command will explode the war file to add data-sources.xml (example: /var/lib/tomcat6/webapps/ROOT/WEB-INF/data-sources.xml). Remove your .../tomcat6/webapps/ROOT dir if it exists.

```
    user@ubuntu:~src/onebusaway-application-modules$ sudo su -
    root@ubuntu:/root$ cd /var/lib/tomcat6/webapps && mkdir ROOT && cd ROOT && jar xvf ../ROOT.war
```
- Add data-sources.xml and **be sure it references a valid bundle on disk!** Here is an example data-sources.xml given below where my bundles are kept in parent directory "/Program2/gtfs/< bundleDir >". (Go ahead create it and keep it on desktop for now). Here is my basic working example:
```
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
	xsi:schemaLocation="
    http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
    http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-3.0.xsd">

	<bean id="transitDataService"
		class="org.springframework.remoting.caucho.HessianProxyFactoryBean">
		<property name="serviceUrl"
			value="http://localhost:8080/onebusaway-transit-data-federation-webapp/remoting/transit-data-service" />
		<property name="serviceInterface"
			value="org.onebusaway.transit_data.services.TransitDataService" />
	</bean>

	<!-- Database Connection Configuration -->
	<bean id="dataSource"
		class="org.springframework.jdbc.datasource.DriverManagerDataSource">
		<property name="driverClassName" value="org.hsqldb.jdbcDriver" />
		<property name="url"
			value="jdbc:hsqldb:file:/Program2/gtfs/bundle_webapp/org_onebusaway_transit_data" />
		<property name="username" value="sa" />
		<property name="password" value="" />
	</bean>

	<!-- The Geocoder is used in the SMS interface for determining your default 
		search location. The DefaultGeocoderImpl doesn't actually do much geocoding... 
		it's just there for testing -->
	<bean id="externalGeocoderImpl" class="org.onebusaway.geocoder.impl.FixedGeocoderImpl">
		<property name="lat" value="42.345" />
		<property name="lon" value="-71.083" />
		<property name="city" value="Boston" />
		<property name="state" value="MA" />
		<property name="postalCode" value="02116" />
	</bean>

	<bean id="serviceAreaServiceImpl" class="org.onebusaway.presentation.impl.ServiceAreaServiceImpl">
		<property name="defaultBounds">
			<bean class="org.onebusaway.geospatial.model.CoordinateBounds">
				<property name="minLat" value="42.237" />
				<property name="minLon" value="-71.247" />
				<property name="maxLat" value="42.452" />
				<property name="maxLon" value="-70.945" />
			</bean>
		</property>
		<property name="calculateDefaultBoundsFromAgencyCoverage"
			value="false" />
	</bean>

	<bean id="wikiDocumentService" class="org.onebusaway.wiki.xwiki.impl.XWikiDocumentServiceImpl">
    	<property name="xwikiUrl" value="http://10.70.1.29:8080/xwiki" />
	</bean>

	<bean id="wikiRenderingService" class="org.onebusaway.wiki.xwiki.impl.XWikiRenderingServiceImpl">
	    <property name="wikiDocumentViewUrl" value="/onebusaway-webapp/p/%{documentName}.action" />
	    <property name="wikiDocumentEditUrl" value="http://10.70.1.29:8080/xwiki/bin/edit/Main/%{documentName}" />
	    <property name="wikiAttachmentUrl" value="http://10.70.1.29:8080/xwiki/bin/download/Main/%{documentName}/%{attachmentName}" />
	</bean>

	<!-- Tells ehCache to use a different name for the cache (to avoid conflicting 
		with other onebusaway webapps) -->
	<bean class="org.onebusaway.container.spring.PropertyOverrideConfigurer">
		<property name="properties">
			<props>
				<prop key="cacheManager.cacheManagerName">org.onebusaway.webapp.cacheManager</prop>
			</props>
		</property>
	</bean>

</beans>
``` 
- **Then makes sure tomcat can read this directory, and that ServiceAlerts.xml is writeable!**
```
    root@ubuntu:~src$ chown -R tomcat6:tomcat6 <bundleDir> (mine as above is: /Program2/gtfs/bundle_webapp/org_onebusaway_transit_data")
    root@ubuntu:~src$ chmod 744 <bundleDir>/ServiceAlerts.xml (/Program2/gtfs/bundle_webapp/ServiceAlerts.xml")
```
(If you are not sure what < bundleDir > is follow this to create them: https://github.com/OneBusAway/onebusaway-application-modules/wiki/Developer-Guide#building-a-transit-data-bundle

- Now copy your data-sources.xml you created and saved on desktop above in to /var/lib/tomcatX/webapps/ROOT/WEB-INF/classes/

- Change the default tomcat java settings in /etc/default/tomcatX to something like (go bigger if necessary)
`JAVA_OPTS="-Xmx2G -XX:MaxPermSize=512m -Djava.awt.headless=true"`

- Configure Xwiki

    **There are 2 ways Please follow**  https://github.com/OneBusAway/onebusaway/wiki/Wiki-Integration

### MySql Database
OneBusAway can work with any database that supports JDBC.  See the next section below for Hsql instructions
- Create a MySql database (notice we are no longer root)

```
    user@ubuntu:~src$ mysql -u root
    mysql> create database onebusaway_xwiki_prod;
    mysql> create database onebusaway_users;
    mysql> quit;
```

- Please consider creating an xwiki user, and a onebusaway user, and granting them privileges here

- Ensure the db connection information is in the above data-sources.xml and that the mysql connector jdbc jar is in the lib directory of tomcat

### hsql database

- Please refer to https://github.com/OneBusAway/onebusaway-application-modules/wiki/Developer-Guide#building-a-transit-data-bundle OR https://github.com/OneBusAway/onebusaway-application-modules/wiki/Transit-Data-Bundle-Guide . Note that the oba module you need to build bundles is `onebusaway-transit-data-federation-builder`. In case you are not sure where or what, restart here https://github.com/OneBusAway/onebusaway/wiki/Importing-source-code-into-Eclipse then continue here https://github.com/OneBusAway/onebusaway-application-modules/wiki/Developer-Guide#building-a-transit-data-bundle and post questions here https://groups.google.com/forum/#!forum/onebusaway-developers

### Lastly Run webapp server

- Start up tomcat

```
    user@ubuntu:~src$ sudo /etc/init.d/tomcat start
```

- view the logs to ensure a sucessful statup

```
    user@ubuntu:~src$ sudo less /var/log/tomcatX/catalina.out
```

### Below is one other example of a developer attempts to successfully deploy straight from Windows to Linux (Optional)

- Assuming you have successfully built and run and deployed (2 basic web version .wars files - one is `onebusaway-webapp.war` the other is `onebusaway-transit-data-federation-webapp.war`) on Windows machine with tomcat6/7 as web server and you now want to deploy your .war files to Linux server with tomcat6/7 as web server.

- I have only worked with 2 basic web version .wars files - one is `onebusaway-webapp.war` the other is `onebusaway-transit-data-federation-webapp.war` (both required for a basic web application of oba)

- my oba version is `1.1.12-SNAPSHOT` so it will work on both java6 or java7. I set up java6 & tomcat6 on ubuntu 12.04.

- so deploy/copy the 2 .war files to `/var/lib/tomcat6/webapps/` (it does not work yet :)

- remember there is back end database for the application, i use embedded oracle database `embedded HSQLDB`. So you need to copy this database (you created when deployed on Windows and just reuse it do not need to create again) to the exact location path/directory on Linux, for example on Windows I have it like this: `C:\Program2\gtfs\bundle` and on Linux I have it like this: `/Program2/gtfs/bundle` (PLEASE also make sure Linux directory  /Program2/gtfs/*subdirs* are owned by tomcat6.), you will need all db directory such as: `bundle`, `bundle_api`, `bundle_fed`, `bundle_webapp`. If you've done this on Windows in previous section (https://github.com/OneBusAway/onebusaway-application-modules/wiki/Developer-Guide#choosing-a-database), you sure know what they are . again I assume you have successfully done this on Windows and copy db dirs to Linux.

- Now you can go ahead start your tomcat server and your webapp .war files will get picked up and try it out to see if it works such as http://localhost:8080/onebusaway-webapp/  or http://localhost:8080/onebusaway-webapp/where/standard/

- BUT it does not work yet in my case i got lots of errors. The errors are so big and messy to post them all in here. So please look at the 3 files for these errors, location: `/var/lib/tomcat6/logs` and names: `catalina.2014-04-15.log`  `catalina.out` and `localhost.2014-04-15.log` - look at all of them. I am puzzled by it and all error messages are related but so hideous and misleading such as "SEVERE: Error listenerStart" this not really the problem but the side effect, and warnings you can ignore, and "Error creating bean with name 'mbeanExporter' defined in class path resource [org/onebusaway/container/application-context.xml]" again it is side effect, and etc ... bunch of errors. But a little surprised that tomcat started and some webapps runs accept the one that provide database and connection to database `onebusaway-transit-data-federation-webapp`, and I use tomcat manager web interface to try to start it and and monitoring the 3 logs i saw memory error `OutOfMemory` or you can search the log for the word Memory that tells me to increase the memory for tomcat so i went here http://ubuntuforums.org/showthread.php?t=1069289 learnt to set tomcat java memory in `/etc/default/tomcat6 ` file at the end adding a line `JAVA_OPTS="-Djava.awt.headless=true -Xmx5120M -XX:MaxPermSize=5560m"` Now it works! (it takes a little time to load data depending on your data size, i recommend to use small data set to test to save headache).
