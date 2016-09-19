-Download https://github.com/sakaicontrib/SCORM.2004.3ED.RTE
-unzip SCORM.2004.3ED.RTE-master
-mkdir scorm in sakai
-mvn clean install sakai:deploy -Dmaven.tomcat.home=/sakai 
-required dependency
<dependency>
<groupId>org.sakaiproject.kernel</groupId>
<artifactId>sakai-kernel-api</artifactId>
<type>jar</type>
<version>11.1</version>
</dependency>
<dependency>
<groupId>org.sakaiproject.edu-services.gradebook</groupId>
<artifactId>gradebook-service-api</artifactId>
<version>11.1</version>
<type>jar</type>
</dependency>
<dependency>
<groupId>org.sakaiproject.kernel</groupId>
<artifactId>sakai-component-manager</artifactId>
<type>jar</type>
<version>11.1</version>
</dependency>
<dependency>
<groupId>org.sakaiproject.entitybroker</groupId>
<artifactId>entitybroker-api</artifactId>
<type>jar</type>
<version>11.1</version>
</dependency>
<dependency>
<groupId>org.sakaiproject.kernel</groupId>
<artifactId>sakai-kernel-util</artifactId>
<version>11.1</version>
<type>jar</type>
</dependency>
<dependency>
 <groupId>org.sakaiproject.edu-services.course-management</groupId>
 <artifactId>coursemanagement-api</artifactId>
<version>11.1</version>
<type>jar</type>
</dependency>
<dependency>
<groupId>org.sakaiproject.kernel</groupId>
<artifactId>sakai-kernel-storage-util</artifactId>
<version>11.1</version>
<type>jar</type>
</dependency>


