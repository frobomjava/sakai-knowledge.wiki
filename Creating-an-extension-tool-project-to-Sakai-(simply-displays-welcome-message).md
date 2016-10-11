**1.Run the command from the link**

_https://github.com/sakaiproject/sakai-wicket-maven-archetype/_

**2.Delete the original code files from api,impl folders**

-api(logic,model folders)

-impl(dao,logic,resources folders)

**3.Compare pom.xml files from scorm project and demo project and then mix them**

-add some `<dependencies/>` and `<build/> ` tags

**4.To show the html page** 

-replace code from _scorm_ project(_wicket-from-scorm-tool_) package(_org.sakaiproject.wicket.markup.html_) SakaiPortletWebPage.html

-delete code of _BasePage.java_ from _tool_ folder except _renderHead()_ function 

-delete all code other than the code which is for showing _userDisplayName_ variable

-delete 'init()' function in MyApplication.java and unwanted code in MyApplication.properties as the html and java files of SecondPage and Third Page need to be deleted.

**5.Fix some code of xml files as following**

> webapp/tools/sakai.frobomtool.xml (tool)

    <?xml version="1.0"?>
    <registration>
	<tool id="sakai.frobomtool"
		title="Frobom Tool" 
		description="Tool produced by Frobo Myanmar">
		<category name="course" />
      	        <category name="project" />
        </tool>
    </registration>

> webapp/WEB-INF/applicationContext.xml (tool)

    <beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">
	<!-- frobomApplication player tool -->
	<bean id="frobomApplication" class="pom.tool.MyApplication">
	</bean>
    </beans>

> webapp/WEB-INF/web.xml (tool)

    <?xml version="1.0" encoding="ISO-8859-1"?>
    <web-app xmlns="http://java.sun.com/xml/ns/j2ee"
	 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
     xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
     version="2.5">

	<display-name>sakai.frobomtool</display-name>
	
     <servlet>
        <servlet-name>sakai.frobomtool</servlet-name>
        <servlet-class>org.apache.wicket.protocol.http.WicketServlet</servlet-class>

        <init-param>
            <param-name>applicationFactoryClassName</param-name>
            <param-value>org.apache.wicket.spring.SpringWebApplicationFactory</param-value>
        </init-param>
        <init-param>
          <param-name>configuration</param-name>
          <param-value>deployment</param-value>
        </init-param>
        <init-param>
            <param-name>applicationBean</param-name>
            <param-value>frobomApplication</param-value>
        </init-param>
    </servlet>
    <servlet-mapping>
        <servlet-name>sakai.frobomtool</servlet-name>
        <url-pattern>/*</url-pattern>
    </servlet-mapping> 
	
	<!-- Sakai Tool Listener -->
	<listener>
		<listener-class>org.sakaiproject.util.ToolListener</listener-class>
	</listener>	
	
	<!-- Sakai Spring Listener -->
	<listener>
        <listener-class>org.sakaiproject.util.SakaiContextLoaderListener</listener-class>
    </listener>	

    </web-app>

> webapp/WEB-INF/components.xml (pack)

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE beans PUBLIC "-//SPRING//DTD BEAN//EN" "http://www.springframework.org/dtd/spring-beans.dtd">

    <beans>
    <bean id="pom.cache"
        class="org.springframework.cache.ehcache.EhCacheFactoryBean">
        <property name="cacheManager">
            <ref bean="org.sakaiproject.memory.api.MemoryService.cacheManager"/>
        </property>
        <property name="cacheName">
            <value>pom.cache</value>
        </property>
        <property name="maxElementsInMemory" value="1000" />
        <property name="diskPersistent" value="false" />
        <property name="eternal" value="false" />
        <property name="timeToLive" value="3600" />
        <property name="timeToIdle" value="3600" />
    </bean>
    </beans>