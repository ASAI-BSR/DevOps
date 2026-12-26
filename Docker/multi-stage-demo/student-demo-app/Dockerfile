# Stage 1: Build application
FROM maven:3.9-eclipse-temurin-17 AS build

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package -DskipTests

# Stage 2: Run application


FROM centos:7

RUN  sed -i 's|mirrorlist=|#mirrorlist=|g' /etc/yum.repos.d/CentOS-Base.repo && \
     sed -i 's|#baseurl=http://mirror.centos.org|baseurl=http://vault.centos.org|g' /etc/yum.repos.d/CentOS-Base.repo
	 
RUN yum install -y java-11-openjdk wget tar 

ENV TOMCAT_VERSION=9.0.89
ENV CATALINA_HOME=/opt/tomcat


RUN wget --no-check-certificate \
    https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin/apache-tomcat-${TOMCAT_VERSION}.tar.gz && \
    tar -xzf apache-tomcat-${TOMCAT_VERSION}.tar.gz && \
    mv apache-tomcat-${TOMCAT_VERSION} /opt/tomcat

COPY --from=build \
    /app/target/student-demo-app.war \
    /opt/tomcat/webapps/student-demo-app.war

EXPOSE 8080

CMD ["/opt/tomcat/bin/catalina.sh", "run"]