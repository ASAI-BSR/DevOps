FROM centos:7

RUN  sed -i 's|mirrorlist=|#mirrorlist=|g' /etc/yum.repos.d/CentOS-Base.repo && \
     sed -i 's|#baseurl=http://mirror.centos.org|baseurl=http://vault.centos.org|g' /etc/yum.repos.d/CentOS-Base.repo
	 
RUN yum install -y java-11-openjdk wget tar 

ENV TOMCAT_VERSION=9.0.89
ENV CATALINA_HOME=/opt/tomcat


RUN  wget https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin/apache-tomcat-${TOMCAT_VERSION}.tar.gz && \
      tar -xf apache-tomcat-9.0.89.tar.gz && \
	  mv apache-tomcat-9.0.89 /opt/tomcat


COPY student-demo-app.war /opt/tomcat/webapps/

EXPOSE 8080

CMD ["/opt/tomcat/bin/catalina.sh", "run"]