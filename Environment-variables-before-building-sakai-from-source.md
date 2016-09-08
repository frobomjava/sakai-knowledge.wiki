export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.101-3.b13.el7_2.x86_64/

export PATH=$PATH:$JAVA_HOME/bin/

export JAVA_OPTS='-server -Xms512m -Xmx1024m -XX:PermSize=128m -XX:NewSize=192m -XX:MaxNewSize=384m -Djava.awt.headless=true -Dhttp.agent=Sakai -Dorg.apache.jasper.compiler.Parser.STRICT_QUOTE_ESCAPING=false -Dsun.lang.ClassLoader.allowArraySyntax=true -Djava.util.Arrays.useLegacyMergeSort=true -Dsun.lang.ClassLoader.allowArraySyntax=true -Dorg.apache.jasper.compiler.Parser.STRICT_QUOTE_ESCAPING=false -Dhttp.agent=Sakai'

export MAVEN_HOME=/usr/local/apache-maven/
export PATH=$PATH:$MAVEN_HOME/bin

export MAVEN_OPTS='-Xms512m -Xmx1024m -XX:PermSize=256m -XX:MaxPermSize=512m -Djava.util.Arrays.useLegacyMergeSort=true'
export CATALINA_HOME=/usr/local/tomcat8
export PATH=$PATH:$CATALINA_HOME/bin/


mvn clean install sakai:deploy -Dmaven.test.skip=true -Dmaven.tomcat.home=/usr/local/tomcat8 -Dsakai.home=/usr/local/tomcat8/sakai -Djava.net.preferIPv4Stack=true