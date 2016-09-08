**Error Solving of Building Sakai in Windows**

**Tomcat does not start. Can't load the bootstrap.jar or Can't find the main class.**
[Downloaded xerces-J_1.4.0.jar, jdbc-sec2.0.jar, jndi_1.2.1.jar and Added to /tomcat/lib/ ]

**File Not Found Exception: xerces-J_1.4.0.jar not found**
**File Not Found Exception: jdbc-sec2.0.jar not found**
**File Not Found Exception: jndi_1.2.1.jar**
Added this line to /tomcat/config/catalina.properties
[tomcat.util.scan.StandardJarScanFilter.jarsToSkip=xerces-J_1.4.0.jar,jdbc-sec2.0.jar,jndi_1.2.1.jar,
jta1.0.1.jar,cglib-full-2.0.2.jar,commons-logging.jar\
bootstrap.jar,commons-daemon.jar,tomcat-juli.jar,]

**Error: DataSource**
[/tomcat/lib/mysql-connector-java-5.1.39.jar]

**Build Failed: Failed to write core dump. Minidumps are not enabled by default on client versions of Windows**
[/tomcat/bin/msvcr100.dll]