**scorm-api\pom.xml**

1. add `<version>11.1</version>` in each dependency of <!-- Sakai API Dependencies --> 

**scorm-impl\client\pom.xml**

1. add two dependency after <!-- Sakai API Dependencies --> 

        <dependency>
            <groupId>org.sakaiproject.kernel</groupId>
            <artifactId>sakai-kernel-util</artifactId>
            <version>11.1</version>
        </dependency>
        <dependency>
            <groupId>org.sakaiproject.kernel</groupId>
            <artifactId>sakai-kernel-storage-util</artifactId>
            <version>11.1</version>
        </dependency>

2. add `<version>11.1</version>` in each dependency of <!-- Sakai API Dependencies --> 

**scorm-impl\content\pom.xml**

1. add `<version>11.1</version>` in each dependency of <!-- Sakai API Dependencies --> 

**scorm-impl\model\pom.xml**

1. add `<version>11.1</version>` in each dependency of <!-- Sakai API Dependencies --> 

**scorm-impl\pack\pom.xml**

1. add two dependency after <!-- Sakai API Dependencies --> 

        <dependency>
            <groupId>org.sakaiproject.kernel</groupId>
            <artifactId>sakai-kernel-util</artifactId>
            <version>11.1</version>
        </dependency>
        <dependency>
            <groupId>org.sakaiproject.kernel</groupId>
            <artifactId>sakai-kernel-storage-util</artifactId>
            <version>11.1</version>
        </dependency>

**scorm-impl\service\pom.xml**

1. add dependency after <!-- Sakai API Dependencies --> 

        <dependency>
            <groupId>org.sakaiproject.kernel</groupId>
            <artifactId>sakai-kernel-storage-util</artifactId>
            <version>11.1</version>
        </dependency>

2. add `<version>11.1</version>` in each dependency of <!-- Sakai API Dependencies --> 

**scorm-tool\pom.xml**

1. add dependency after <!-- Sakai API Dependencies --> 

        <dependency>
            <groupId>org.sakaiproject.kernel</groupId>
            <artifactId>sakai-kernel-storage-util</artifactId>
            <version>11.1</version>
        </dependency>

2. add  `<version>11.1</version>` in each dependency of <!-- Sakai API Dependencies --> 

**wicket-tool\pom.xml**

1. add  `<version>11.1</version>` in each dependency of <!-- Sakai API Dependencies --> 
