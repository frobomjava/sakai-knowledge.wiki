##Email Settings change in sakai.properties  for gmail 
mail.support=frobosakai@gmail.com
smtp.enabled=true
smtp@org.sakaiproject.email.api.EmailService=smtp.gmail.com
smtpPort@org.sakaiproject.email.api.EmailService=587
smtpUser@org.sakaiproject.email.api.EmailService=frobosakai@gmail.com
smtpFrom@org.sakaiproject.email.api.EmailService=frobosakai@gmail.com
smtpPassword@org.sakaiproject.email.api.EmailService=frobosakai123
smtpUseTLS@org.sakaiproject.email.api.EmailService=true
smtpUseSSL@org.sakaiproject.email.api.EmailService=false 
smtpDebug@org.sakaiproject.email.api.EmailService=true 
setup.request=frobosakai@gmail.com
notifyNewUserEmail=true

# dns addresses used by James for incoming email.
smtp.dns.1=8.8.8.8
smtp.dns.2=8.8.8.4

# SMTP port on which James runs.  
# Recommend running on 8025, and using a standard mailer on 25 to forward mail to Sakai.
# Default=25.
smtp.port=8025

##Email Settings change in sakai.properties for frobomail but occured error cannot convert to SSL socket 
So,I changed code in C:\opt\tomcat\sakai\kernel\kernel-impl\src\main\java\org\sakaiproject\email\impl\BasicEmailService.java
Properties props = createMailSessionProperties();
		//setnew code for all hosts trusted
		props.put("mail.smtp.auth",true);
                props.put("mail.smtp.ssl.trust","*");
		props.put("mail.smtp.sendpartial","true");
                //end
		Session session = Session.getInstance(props);

email   =>test01@frobom.com
password=>zC4FeDLr