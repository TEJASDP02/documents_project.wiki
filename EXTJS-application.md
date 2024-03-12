# 4.1 Setup application on Server and Document it on Wiki


### Pre-requisite

1. JBoss EAP: 5.2  
2. Java: 1.8     (later change to 1.8_77)  
3. Postgres Version: 13  




**1.** Install jboss-epa-5.2 as a zip file in the server and unzip it and give execute permission to run.sh script in /jboss-as/bin  directory.  
**2.** Install java 1.8_77  
We can use the zip file and install it from the official oracle website. And set the java path in server.  
**3.** Give java path, JBOSS_HOME, port no in which we want he jboss to run(default is 8080 for http and 8443 for https )  in server.xml (/jboss-as/server/default/deploy/jbossweb.sar/server.xml dir).  

Ex:-  
**** – must be path   
—----------------------------------------------------------------------------------------------------------  
**JBoss Bootstrap Environment**

  **JBOSS_HOME: /home/****/jbosseap5.2/jboss-eap-5.2/jboss-as**

  **JAVA: /home/****/jdk1.8.0_77/bin/java**

  **JAVA_OPTS: -Dprogram.name=run.sh -server -Xms1303m -Xmx1303m -XX:MaxPermSize=256m -Dorg.jboss.resolver.warning=true -Dsun.rmi.dgc.client.gcInterval=3600000 -Dsun.rmi.dgc.server.gcInterval=3600000 -Dsun.lang.ClassLoader.allowArraySyntax=true -Djava.net.preferIPv4Stack=true**

  **CLASSPATH: /home/****/jbosseap5.2/jboss-eap-5.2/jboss-as/bin/run.jar:/home/****/jdk1.8.0_77/lib/tools.jar**

-----------------------------------------------------------------------------------------

Also export JAVA_HOME  in run.sh as screenshot below 

![](https://github.com/TEJASDP02/documents_project/blob/main/extjs%20pic%201.png)



**4.** Setup postgres 13 version in server   
Complete guide for this is :- https://docs.google.com/document/d/15SgUWNwJcCgn7wqW5ax6S98T-Geb9wnW-YDu5kQkOtg/edit?usp=sharing
**This is correct solution (changing the port worked, file is aurora.properties)**
Create the required database by running the script/queries   
For ex - we are using aurorads0003, aurorads0041 etc.  database as of now 

For the complete application to be working We need 3 databases to run the equilibrium/EXtjs application  
1) that holds application data(ex-aurorads0003) 
2) security database which holds login, security, authentication details
3) webcatalog database which holds price details of products.(this is separate server)

For local we can use the dump of these databases.


**5.** Running the server  
 a) Since frontend and backend is bundled into a WAR file we need to deploy it on a server to run it.  
Files to be deployed are – aurora.war, websso.war and webcatalog_enterprise.ear  
 b) After build gets successful we use deployscripts to deploy the above files aurora.war. Also copy aurora_aurora-ds.xml, aurorasso_aurora-ds.xml files from this location  
D:\mnt\ramdisk\auroraweb\build\dist and replace them with the files in  jboss-eap-5.2\jboss-as\server\default\deploy .

*******************************************************************************************
**Note :- need to deploy 4 war file and all should be using different port ex- 8080,8480,8580 (http), https- 8443,8543,8643**
***************************************************************************

 c) Run the server with the help of **script created in the init.d folder** or to run directly got to /jboss-as/bin/ dir and run ./run.sh -b 0.0.0.0 (it need to run publicly so that’s what 0.0.0.0) and you can see the logs in the same screen.

**Cmds for scripts:-** 
```
**/etc/init.d/jboss start/restart/stop**
```
use any one of them .  


Use following to confirm that the jboss is running 

**curl localhost:8080**  
—---------------------------------------------------------------------------------------------------------- 
```
<?xml version="1.0" encoding="iso-8859-1"?> <!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"   "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"> <html xmlns="http://www.w3.org/1999/xhtml"> <head> <title>Welcome to JBoss   EAP</title> <meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" /> <link rel="StyleSheet" href="css/jboss.css"   type="text/css"/> </head> <body> <!-- header begin --> <div id="header"><a href="http://www.jboss.com/"> <img src="images/logo.gif"  
alt="JBoss" id="logo" width="226" height="105" /> </a></div> <!-- header end --> <h3>Manage this JBoss EAP Instance</h3> <ul> <li><a   href="/admin-console/">Admin Console</a></li> <li><a href="/jmx-console/">JMX Console</a></li> <li><a href="/web-console/">JBoss Web   Console</a></li> <li><a href="/jbossws/">JBoss WS Console</a></li> <li><a href="/status">Tomcat status</a> <a href="/status?full=true">   (full)</a> <a href="/status?XML=true">(XML)</a></li> </ul> <h3>JBoss EAP Online Resources</h3> <ul> <li><a>   href="http://www.jboss.com/docs/">JBoss EAP Documentation</a></li> <li><a href="http://jira.jboss.org/jira/browse/JBPAPP">JBoss EAP JIRA</a>  
 </li> </ul> <!-- footer begin --> <div id="footer"> <a href="http://www.jboss.com/products/platforms/application/">JBoss Enterprise    Application Platform</a> </div> <!-- footer end --> </body> </html>  
```  
—--------------------------------------------------------------------------------------------------  
d) You can access the application using the domain name that you registered or you can use **ssh tunneling(dont open ports using iptables/firewall cmd to keep the server secure )** if you want to acces the app using localhost i.e., http://localhost:8080/aurora/login.page 
At present you can access the application using this https://eqt.breakfront.com/aurora/login.page with this user creds: jaxonbizblog@gmail.com/C3l3st1alEQL0g1n!  

_**Note:-**_ to access the application on https make sure to create certificates and add it in jboss configuration in .jks format (also create keystorepass while converting to jks format)
Add it in server.xml file  
—---------------------------------------------------------------  
```
<!-- A AJP 1.3 Connector on port 8009 -->  
<Connector protocol="AJP/1.3" port="8009" address="${jboss.bind.address}"
redirectPort="8443" />

<!-- SSL/TLS Connector configuration using the admin devl guide keystore -->
<Connector protocol="HTTP/1.1" SSLEnabled="true" 
port="8443" address="${jboss.bind.address}"
scheme="https" secure="true" clientAuth="false" 
keystoreFile="${jboss.server.home.dir}/conf/keystore.jks"
keystorePass="****" sslProtocol = "TLS" />
```
—---------------------------------------------------------------------  



Deploy scripts link :-https://github.com/BreakFront/Celestial-Info/wiki/Build-Scripts  

## <u>**Testing the application**</u>  

1) Check for any error in the server and fix them.  
2) Try to access the application and login and if everything working fine then the application is setup from your end.  
3) To test any changes made follow the same process deploying the war file into Jboss.  



### <u>**Error/troubleshooting while deploying the files**</u>   

**1.** 
```
Caused by: java.lang.NoClassDefFoundError: Ljavax/ws/rs/client/WebTarget;
```
_**Solution:**_ added a jar file in auroraweb/Webcontent/lib/javax.ws.rs-api-2.0.1.jar  and server/default/lib in the jboss server to solve the issue  


**2.** 
```
Caused by: java.lang.ClassNotFoundException: org.apache.commons.digester.Digester from   BaseClassLoader@2f6c712e{vfszip:/usr/software/jboss-eap-5.2/jboss-as/server/default/deploy/aurora.war/}  
```
_**Solution:**_ It seems that JBoss EAP is unable to find the class org.apache.commons.digester.Digester in the classpath.  
So , added a jar file in auroraweb/Webcontent/lib/commons-digester-2.1.jar  and server/default/lib in the jboss server to solve the issue   
**Steps taken:-**  

Download the Apache Commons Digester JAR file from the official Apache Commons website  
 
   *  Place the downloaded JAR file (e.g., commons-digester-x.x.jar) in the WEB-INF/lib directory of aurora.war file.


**3.**  
```
Caused by: java.lang.ClassNotFoundException: javax.ws.rs.client.WebTarget from BaseClassLoader@2f6c712e{vfszip:/usr/software/jboss-eap-5.2/jboss-as/server/default/deploy/aurora.war/}  
```
_**Solution:**_ the above solution will solve this too  
This dependency need to be added  build.xml fileand create .war file again.  

**4.** 
```
ERROR [AbstractKernelController] Error installing to Start:  
name=persistence.unit:unitName=aurora.war#aurorads0003 state=Create java.lang.NoClassDefFoundError: org/apache/lucene/analysis/Analyzer  
```
_**Solution:**_ added the lucene-core-2.4.1.jar /auroraweb/Webcontent/lib/ and inserver/default/lib in the jboss serve, then jar will be part of the aurora.war file.

**5.** 
```
03:04:31,784 ERROR [ProfileServiceBootstrap] Failed to load profile: Summary of incomplete deployments (SEE PREVIOUS ERRORS FOR DETAILS): DEPLOYMENTS MISSING DEPENDENCIES: Deployment  
"persistence.unit:unitName=aurora.war#auroraDS0003" is missing the following dependencies: Dependency "jboss.jca:name=auroraDS0003,service=DataSourceBinding" (should be in state "Create", but is actually in state "** NOT FOUND Depends on 'jboss.jca:name=auroraDS0003,service=DataSourceBinding' **") Deployment "persistence.unit:unitName=aurora.war#auroraDS0046" is missing the following dependencies: Dependency "jboss.jca:name=auroraDS0046,service=DataSourceBinding" (should be in state "Create", but is actually in state "** NOT FOUND Depends on 'jboss.jca:name=auroraDS0046,service=DataSourceBinding' **") DEPLOYMENTS IN ERROR: Deployment "jboss.jca:name=auroraDS0003,service=DataSourceBinding" is in error due to the following reason(s): ** NOT FOUND Depends on 'jboss.jca:name=auroraDS0003,service=DataSourceBinding' ** Deployment "jboss.jca:name=auroraDS0046,service=DataSourceBinding" is in error due to the following reason(s): ** NOT FOUND Depends on 'jboss.jca:name=auroraDS0046,service=DataSourceBinding' **
```

<u>**Relevant error messages from above stack tree :**</u>  

DEPLOYMENTS MISSING DEPENDENCIES:
```
  Deployment "persistence.unit:unitName=aurora.war#auroraDS0003" is missing the following dependencies:  
    Dependency "jboss.jca:name=auroraDS0003,service=DataSourceBinding" (should be in state "Create", but is actually in state "** NOT FOUND Depends on 'jboss.jca:name=auroraDS0003,service=DataSourceBinding' **")  
  Deployment "persistence.unit:unitName=aurora.war#auroraDS0046" is missing the following dependencies:  
    Dependency "jboss.jca:name=auroraDS0046,service=DataSourceBinding" (should be in state "Create", but is actually in state "** NOT FOUND Depends on 'jboss.jca:name=auroraDS0046,service=DataSourceBinding' **")  
```
DEPLOYMENTS IN ERROR:  
```
  Deployment "jboss.jca:name=auroraDS0003,service=DataSourceBinding" is in error due to the following reason(s): ** NOT FOUND Depends on 'jboss.jca:name=auroraDS0003,service=DataSourceBinding' **  
  Deployment "jboss.jca:name=auroraDS0046,service=DataSourceBinding" is in error due to the following reason(s): ** NOT FOUND Depends on 'jboss.jca:name=auroraDS0046,service=DataSourceBinding' **  
```
**Troubleshooting steps that can be taken:**

 1. Check Datasource Configuration:  
Verify that the datasource configurations for auroraDS0003 and auroraDS0046 are correctly defined in your JBoss configuration files. You may need to check the *-ds.xml(ex-aurora-ds.xml file in /deploy dir) files or the JBoss Admin Console to ensure that the datasources are properly configured.  

 2. Verify JNDI Names:  
Confirm that the JNDI names used in the deployment descriptors match the actual JNDI names configured for the datasources. The JNDI names are specified in the error messages as jboss.jca:name=auroraDS0003,service=DataSourceBinding and jboss.jca:name=auroraDS0046,service=DataSourceBinding.  


 3. Check for Typos  
 4. Inspect JBoss Server Logs: Look into the JBoss server logs for additional details or error messages that might provide more information about why the datasource dependencies are not being satisfied.  
 5. Verify Datasource Existence: Make sure that the datasources (auroraDS0003 and auroraDS0046) are defined and available in your JBoss configuration.  

**Solution taken :-**  
Correct the datasource configuration in persistence.xml file and aurora-ds.xml file and correct  **JNDI Names** Confirm that the JNDI names used in  persistence units match the names specified in datasource configurations. For example, ensure that the JNDI name java:aurorads0003 matches the <jndi-name> in the aurorads0003-ds.xml file.  
Line added was  
```
<property name="hibernate.dialect" value="org.hibernate.dialect.PostgreSQLDialect"
```
**Or add this property directly in persistence-templateDEV-KBC.xml file which is under auroraweb/tools/antbuild/template for permanent change instead of changing the WEB-INF/classes/META-INF/persistence.xml**
![](https://github.com/TEJASDP02/documents_project/blob/main/extjs%20pic%202.png)







**6.** 
```
Caused by: java.lang.IllegalArgumentException: EntityManagerFactory not found in JNDI : java:/auroraDS0003EntityManagerFactory  
 Caused by: javax.naming.NameNotFoundException: auroraDS0003EntityManagerFactory not bound  
```
_**Solution:-**_ the below property must be present in Web-inf/classes/Meta-Inf/persistence.xml
```
**<property name="jboss.entity.manager.factory.jndi.name" value="java:/auroraDS0003EntityManagerFactory"/> **  
```  

For more error and solution  we can refer this link   
https://github.com/BreakFront/Celestial-Info/wiki/Deployment-Issues-in-JBOSS-Application-server  

_**Note:-**_ Keep in mind if there is requirement for any jar file to be added it should also be added in 
server/default/lib  folder in jboss.  

Current list of dependencies that need to be present in /jboss-as/server/default/lib  
```
[root@2024-server lib]# ls
hibernate-jbosscache2.jar  jacorb.jar  jbosscache-core.jar  jbosscache-pojo.jar  jcip-annotations.jar  jgroups.jar  lucene-core-2.4.1.jar  postgresql-42.7.0.jar  saaj-impl-1.3.8_1.jar
```


### <u>**Error in deploying websso.war file**</u>

**_Note:-_**
<u>**Error might be repeating and above solution would solution the below solution, but still adding the error for more understanding.**</u>

**1.**
DEPLOYMENTS MISSING DEPENDENCIES:  
```
  Deployment "persistence.unit:unitName=websso.war#webssods" is missing the following dependencies:
    Dependency "jboss.jca:name=webssods,service=DataSourceBinding" (should be in state "Create", but is actually in state "** NOT FOUND Depends on 'jboss.jca:name=webssods,service=DataSourceBinding' **")  
```
```
DEPLOYMENTS IN ERROR:  
  Deployment "jboss.jca:name=webssods,service=DataSourceBinding" is in error due to the following reason(s): ** NOT FOUND Depends on 'jboss.jca:name=webssods,service=DataSourceBinding' **  
  
```
**Solution:-** solved above error by changing jndi name is persistence.xml file and aurorasso-ds.xml file !  



**2.**
```
ERROR [AbstractKernelController] Error installing to Start: name=persistence.unit:unitName=websso.war#webssods state=Create
java.lang.NoClassDefFoundError: org/apache/lucene/analysis/Analyzer
	at org.hibernate.search.impl.SearchFactoryImpl.initDocumentBuilders(SearchFactoryImpl.java:382)
	at org.hibernate.search.impl.SearchFactoryImpl.<init>(SearchFactoryImpl.java:119)
	at org.hibernate.search.event.ContextHolder.getOrBuildSearchFactory(ContextHolder.java:30)
	at org.hibernate.search.event.FullTextIndexEventListener.initialize(FullTextIndexEventListener.java:7

Caused by: java.lang.ClassNotFoundException: org.apache.lucene.analysis.Analyzer from BaseClassLoader@2058111e{vfszip:/home/bsharma/jbosseap5.2/jboss-eap-5.2/jboss-as/server/default/deploy/websso.war/}
at org.jboss.classloader.spi.base.BaseClassLoader.loadClass(BaseClassLoader.java:481)
at java.lang.ClassLoader.loadClass(ClassLoader.java:357)
... 74 more



04:08:44,527 **ERROR** [CatalogProperties] catalog.properties is not found, quitting.  
04:08:44,527 WARN  [PersistentPermissionResolver] no permission store available - please install a PermissionStore with the name 'org.jboss.seam.security.jpaPermissionStore' if persistent permissions are required.  
04:08:44,552 INFO  [CcsCacheManagerTimer] Cache sweeper is disabled.  
04:08:44,579 INFO  [ProfileServiceBootstrap] Loading profile: ProfileKey@41a54f66[domain=default, server=default, name=default]  
04:08:44,580 **ERROR** [ProfileServiceBootstrap] Failed to load profile: Summary of incomplete deployments (SEE PREVIOUS ERRORS FOR DETAILS):  

DEPLOYMENTS IN ERROR:  

  Deployment "persistence.unit:unitName=websso.war#webssods" is in error due to the following reason(s): java.lang.ClassNotFoundException: org.apache.lucene.analysis.Analyzer from BaseClassLoader@2058111e{vfszip:/home/bsharma/jbosseap5.2/jboss-eap-5.2/jboss-as/server/default/deploy/websso.war/}  
```

**Solutions:-** COPIED lucene.jar FILE to serverdefault/lib and in websso.war file
just check which lucene.jar version is best suitable.  

Here are the general steps taken:  
  1. Download Lucene JARs: Download the Lucene JARs from the official Apache Lucene website. Make sure to download a version that is compatible with your Hibernate Search version.  
Apache Lucene Downloads  
  2. Add JARs to WEB-INF/lib: Place the downloaded Lucene JARs into the WEB-INF/lib directory of your web application. These JARs should be available in the classpath during runtime.  









**3.**
```
04:19:39,346 ERROR [SchemaUpdate] ERROR: schema "security" does not exist
  Position: 14
04:19:39,347 ERROR [SchemaUpdate] Unsuccessful: create table security.ssoaudit (ssoauditid int4 not null unique, active bool, createdStamp timestamp, lastUpdatedStamp timestamp, optLock integer default 0, auditactiontype varchar(255), authorizedBy varchar(255), username varchar(255), sso_ssoId int4, primary key (ssoauditid))
04:19:39,347 ERROR [SchemaUpdate] ERROR: schema "security" does not exist
  Position: 14
04:19:39,347 ERROR [SchemaUpdate] Unsuccessful: alter table security.ssoaudit add constraint FK308B4F2C9F1B69A6 foreign key (sso_ssoId) references security.sso
04:19:39,347 ERROR [SchemaUpdate] ERROR: schema "security" does not exist
04:19:39,347 ERROR [SchemaUpdate] Unsuccessful: create sequence security.hibernate_sequence start 1 increment 1
04:19:39,347 ERROR [SchemaUpdate] ERROR: schema "security" does not exist
04:19:39,347 INFO  [SchemaUpdate] schema update complete
```
**Solution:-** The log shows that your application is trying to create database tables (sso and ssoaudit), and it seems to encounter issues related to the absence of the schema "security" in the PostgreSQL database.  
What we can do :
```  
Schema "security" Not Found:  
ERROR [SchemaUpdate] ERROR: schema "security" does not exist  
Position: 14  
```
This error indicates that the schema "security" does not exist in  PostgreSQL database. We  need to create this schema before Hibernate tries to create tables within it.  

**Table Creation Failures:**
```
ERROR [SchemaUpdate] Unsuccessful: create table security.sso ...
ERROR [SchemaUpdate] ERROR: schema "security" does not exist
Position: 14
```
Similar to the schema issue, these errors indicate that the tables (sso and ssoaudit) are not being created because the schema "security" is not present.

**Sequence Creation Failure:**
```
ERROR [SchemaUpdate] Unsuccessful: create sequence security.hibernate_sequence ...  
ERROR [SchemaUpdate] ERROR: schema "security" does not exist
```

The same issue applies to the sequence creation. The sequence "security.hibernate_sequence" cannot be created because the schema "security" is missing.

Steps taken:  
    • Create the Schema: Connect to your PostgreSQL database and create the "security" schema. You can do this using a SQL command like:


**CREATE SCHEMA security;**  

Adjust Configuration: Ensure that your Hibernate configuration specifies the correct schema. In your Hibernate configuration file or persistence.xml, make sure you have something like:  


**<property name="hibernate.default_schema" value="security" />**
![](https://github.com/TEJASDP02/documents_project/blob/main/extjs%20pic%203.png)




**Ensure security schema must be present in postgres.**




**4.**
```
**ERROR [SsoServiceFacade] Unable to connect to the url at this wsdl location (verify service is running): 'http://localhost:8480/websso/services/SsoServices?wsdl'**
07:03:44,107 ERROR [SsoServiceFacade] Connection refused
07:03:44,111 WARNING [CcsIdentity] Login failed for: jaxonbizblog@gmail.com
07:04:04,341 WARNING [CcsIdentity] Login failed for: jaxonbizblog@gmail.com
^C07:10:55,736 INFO [ServerImpl] Runtime shutdown hook called, forceHalt: true
07:10:55,738 INFO [Http11Protocol] Pausing Coyote HTTP/1.1 on http-0.0.0.0-8080
07:10:55,741 INFO [Http11Protocol] Stopping Coyote HTTP/1.1 on http-0.0.0.0-8080
```

**Solution:-**
changed jboss default port to 8480  
path is serverdefault/deploy/jbossweb.sar/server.xml --------- change connnector port to 8480 .  


_**Note:-**_ this should not be done 
**Reason — every war file created with their particular port no and deployed on their respective node i.e., p1.p2.p3.p4. So deploy correct file in correct node.**



**5.**
```
ERROR [JmsActivation] Unable to reconnect org.jboss.resource.adapter.jms.inflow.JmsActivationSpec@3043cb1f(ra=org.jboss.resource.adapter.jms.JmsResourceAdapter@17db4ec9 **destination=queue/integrationRequestQueue** destinationType=javax.jms.Queue tx=true durable=false reconnectInterval=10 reconnectAttempts=5 provider=java:/DefaultJMSProvider user=null maxMessages=1 minSession=1 maxSession=15 keepAlive=60000 useDLQ=true DLQHandler=org.jboss.resource.adapter.jms.inflow.dlq.GenericDLQHandler DLQJndiName=queue/DLQ DLQUser=null DLQMaxResent=5)
javax.naming.NameNotFoundException: integrationRequestQueue not bound
  at org.jnp.server.NamingServer.getBinding(NamingServer.java:771)
```


**Solution:-**
**used below  in deploy/messaging/destination-service.xml**  

—----------------------------------------------------------------------------------------------------  
```
<?xml version="1.0" encoding="UTF-8"?>
<!--
     Messaging Destinations deployment descriptor.
 
     $Id: destinations-service.xml 85945 2009-03-16 19:45:12Z dimitris@jboss.org $
-->
 
<server>
 
   <!--
      The Default Dead Letter Queue. This destination is a dependency of an EJB MDB container.
   -->
 
   <mbean code="org.jboss.jms.server.destination.QueueService"
      name="jboss.messaging.destination:service=Queue,name=DLQ"
      xmbean-dd="xmdesc/Queue-xmbean.xml">
<depends optional-attribute-name="ServerPeer">jboss.messaging:service=ServerPeer</depends>
<depends>jboss.messaging:service=PostOffice</depends>
</mbean>
 
   <!--
      The Default Expiry Queue.
   -->
 
   <mbean code="org.jboss.jms.server.destination.QueueService"
      name="jboss.messaging.destination:service=Queue,name=ExpiryQueue"
      xmbean-dd="xmdesc/Queue-xmbean.xml">
<depends optional-attribute-name="ServerPeer">jboss.messaging:service=ServerPeer</depends>
<depends>jboss.messaging:service=PostOffice</depends>
<attribute name="JNDIName">queue/integrationRequestQueue</attribute>
<attribute name="RedeliveryDelay">60000</attribute>
<attribute name="MaxDeliveryAttempts">3</attribute>
</mbean>
</server>

```
—---------------------------------------------------------------------------------------------------------

**Added the last three lines from the above xml code("three attributes") for our jboss configuration.**






**6.**
```
INFO [AbstractVirtualFileHandler] VFS force copy (NestedJarHandler) is enabled. 07:30:46,974 INFO [STDOUT] USER NAME IS: jaxonbizblog@gmail.com 07:30:47,104 WARN [SeamLoginModule] **Error invoking login method javax.el.ELException: java.lang.NoClassDefFoundError:** com/sun/xml/messaging/saaj/soap/AttachmentPartImpl 	at   org.jboss.el.util.ReflectionUtil.invokeMethod(ReflectionUtil.java:339) 	at   org.jboss.el.util.ReflectionUtil.invokeMethod(ReflectionUtil.java:348) 	at   org.jboss.el.parser.AstPropertySuffix.invoke(AstPropertySuffix.java:58)  



Caused by: java.lang.NoClassDefFoundError: com/sun/xml/messaging/saaj/soap/AttachmentPartImpl 	at   com.sun.xml.ws.message.AttachmentUnmarshallerImpl.<clinit>(AttachmentUnmarshallerImpl.java:55) 	at   com.sun.xml.ws.client.sei.ResponseBuilder$DocLit.readResponse(ResponseBuilder.java:500) 	at   com.sun.xml.ws.client.sei.SyncMethodHandler.invoke(SyncMethodHandler.java:242) 	at    com.sun.xml.ws.client.sei.SyncMethodHandler.invoke(SyncMethodHandler.java:210  
```

**Solution:-**  
Added **saaj-impl-1.3.8_1.jar in  server/default/lib** folder in jboss configuration.

**7.**
```
INFO [STDOUT] USER NAME IS: jaxonbizblog@gmail.com 02:25:28,186 WARN [SeamLoginModule] **Error invoking login method javax.el.ELException: java.lang.NullPointerException**

**Caused by:** java.lang.NullPointerException 	at com.companioncabinet.ccs.security.identity.AbstractAuthenticator.lookupUser(AbstractAuthenticator.java:103) 	at com.companioncabinet.ccs.security.identity.SecureAuthenticator.authenticate(SecureAuthenticator.java:58) 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method) 	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62) 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43) 	at java.lang.reflect.Method.invoke(Method.java:498) 	at org.jboss.el.util.ReflectionUtil.invokeMethod(ReflectionUtil.java:335) 	... 77 more 02:25:28,187 WARNING [CcsIdentity] Login failed for: [jaxonbizblog@gmail.com](mailto:jaxonbizblog@gmail.com)


8.04:50:55,869 INFO  [http] WSSERVLET14: JAX-WS servlet initializing
04:50:55,870 INFO  [ServletContextListener] Welcome to Seam 2.2.2.Final
04:50:56,537 ERROR [CatalogProperties] catalog.properties is not found, quitting.
04:50:56,537 WARN  [PersistentPermissionResolver] no permission store available - please install a PermissionStore with the name 'org.jboss.seam.security.jpaPermissionStore' if persistent permissions are required.
04:50:56,562 INFO  [CcsCacheManagerTimer] Cache sweeper is disabled.
04:50:56,588 INFO  [ProfileServiceBootstrap] Loading profile: ProfileKey@3c920b7d[domain=default, server=default, name=default]
04:50:56,592 INFO  [Http11Protocol] Starting Coyote HTTP/1.1 on http-0.0.0.0-8480
04:50:56,601 INFO  [AjpProtocol] Starting Coyote AJP/1.3 on ajp-0.0.0.0-8009
04:50:56,604 INFO  [ServerImpl] JBoss (Microcontainer) [5.2.0 (build: SVNTag=JBPAPP_5_2_0 date=201211232041)] Started in 28s:640ms
04:52:28,611 INFO  [STDOUT] USER NAME IS: jaxonbizblog@gmail.com
04:52:28,832 WARN  [ProxyWarnLog] Narrowing proxy to class com.companioncabinet.ccs.domain.party.Employee - this operation breaks ==
04:52:29,429 INFO  [CcsIdentity] Login successful for: jaxonbizblog@gmail.com
```  

_**Note**_ - logs are saying ----   login successful , but the page is not getting loaded !

**Solution:-**  installed  **jdk1.8.0_77** and updated the jboss configuration.

We also need to add certificate so that we can access the secured https url otherwise page will not load.  

Able to load the page also! 
![](https://github.com/TEJASDP02/documents_project/blob/main/exitjs%20pic%204.png)







**8.**
```
INFO  [ServerImpl] JBoss (Microcontainer) [5.2.0 (build: SVNTag=JBPAPP_5_2_0 date=201211232041)] Started in 28s:456ms
15:28:06,473 INFO  [STDOUT] USER NAME IS: jaxonbizblog@gmail.com
15:28:06,713 WARN  [ProxyWarnLog] Narrowing proxy to class com.companioncabinet.ccs.domain.party.Employee - this operation breaks ==
15:28:07,326 INFO  [CcsIdentity] Login successful for: jaxonbizblog@gmail.com
15:29:04,560 ERROR [[Faces Servlet]] Servlet.service() for servlet Faces Servlet threw exception
org.ajax4jsf.resource.ResourceNotFoundException: Resource not registered : org/richfaces/renderkit/html/scripts/skinning.js.companion
  at org.ajax4jsf.resource.ResourceBuilderImpl.getResource(ResourceBuilderImpl.java:408)
  at org.ajax4jsf.resource.ResourceBuilderImpl.getResourceForKey(ResourceBuilderImpl.java:352)
  at org.ajax4jsf.resource.InternetResourceService.serviceResource(InternetResourceService.java:152)
```

Above error is not hampering the login and other processes.



**9.**
```
ERROR [CatalogServiceFacade] Unable to connect to the url at this wsdl location **(verify service is running): 'http://localhost:8480/webcatalog/services/CatalogService?wsdl'**  
12:09:31,870 ERROR [CatalogServiceFacade] Connection refused
12:09:31,873 ERROR [ProductCatalogWebService] com.companioncabinet.ccs.utils.CCSException: Catalog service not available: :Unable to connect to the url at this wsdl location (verify service is running): 'http://localhost:8480/webcatalog/services/CatalogService?wsdl'
12:09:31,874 FATAL [CatalogListing] java.lang.NullPointerException
java.lang.NullPointerException
	at com.companioncabinet.ccs.catalog.ProductCatalogWebService.getProductCatalog(ProductCatalogWebService.java:84)
	at com.companioncabinet.ccs.catalog.ProductCatalogWebService.getProductCatalog(ProductCatalogWebService.java:116)
	at com.companioncabinet.ccs.gui.pages.sales.catalog.CatalogListing.getCatalogGridJson(CatalogListing.java:58)
```
<u>**Solution:-**</u>

************************************************************************************************************
**Imp note:-  I think this is bcz we need to build 4 war file for 4 diffnt node server and all are using different url with different port no.**

*************************************************************************************************************

Possible solution :- 
1. Create new war file with correct port 



**This is correct solution (changing the port worked, file is aurora.properties)**