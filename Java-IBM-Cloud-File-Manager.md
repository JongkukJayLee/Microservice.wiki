Overview:
This is a java microservice application to manage file on IBM Cloud environment. 

Implementation:
This section will discuss the application implementation steps.

Install OpenJDK1.8
Install Docker
Install Spring Tool Suite (STS)

(1) Go to the Spring Boot Initialzr page

(2) Fill out and Select Dependencies

Dependencies

```
Web, which includes Tomcat and Spring 
Rest repositories to expose Spring Data repositories over REST
```

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/m1.jpg)


(3) Click "Generate" Button 

(4) Get "GS1CloudFileManager.zip" file

(5) Import it to Eclipse

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/m2.jpg)

(6) Open CMD

(7) Go to the working directory: C:\Dev\SpringBoot\GS1CloudFileManager

(8) Issue "mvn install"

(9) Confirm if there is a jar file installed in target fold

(10) Issue: java -jar .\GS1CloudFileManager-0.0.1-SNAPSHOT.jar

(11) Go to http://localhost:8080

(12) Create Dockerfile

```dockerfile
FROM adoptopenjdk:8-jdk-hotspot

RUN ln -fs /usr/share/zoneinfo/America/Toronto /etc/localtime && \
    apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y tzdata && \
    dpkg-reconfigure --frontend noninteractive tzdata && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
    
COPY target/cloudfilemanager-api-0.0.1-SNAPSHOT.jar /opt/app/
WORKDIR /opt/app

EXPOSE 8040

CMD ["java", "-jar", "/opt/app/cloudfilemanager-api-0.0.1-SNAPSHOT.jar"]
```

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/m3.jpg)

(13) docker build -t cloudfilemanager-api . 

(14) docker run -p 127.0.0.1:8000:8080/tcp cloudfilemanager-api:latest

(15) docker ps

(16) go into docker container: docker exec -it 22deae9dc821 /bin/bash

(17) create "Data" directory

(18) Install VIM editor: https://stackoverflow.com/questions/31515863/how-to-run-vi-on-docker-container/43043211

```
apt-get update
apt-get install vim
```

(19) Create Test file inside Data directory with vim editor

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/m6.jpg)

(20) Download the test file with postman application

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/m7.jpg)

(21) test it in web browser: http://localhost:8000/downloadFile/test.txt

**Azure Devops setting**

(1) Kubernetes file setting

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/m4.jpg)

(2) Environmental library setting

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/m5.jpg)

 (3) Pipeline Yaml file setting





Spring Boot File Upload / Download Rest API Example
https://www.callicoder.com/spring-boot-file-upload-download-rest-api-example/


Deploy Spring Boot Application to Apache Tomcat
https://www.youtube.com/watch?v=kDZ5KkVQDxE


Deploying Spring Boot Microservice to Docker

https://www.youtube.com/watch?v=JGc8KJai1f0


Extending, Securing, and Dockerizing Spring Boot Microservices

https://www.linkedin.com/learning/extending-securing-and-dockerizing-spring-boot-microservices/link-the-java-application-and-database-docker-containers?u=2169170


Docker Command

```
docker build -t cloudfilemanager-api . 
docker run cloudfilemanager-api:latest -i

docker exec -it e723d0a5927b /bin/bash
docker stop e723d0a5927b
docker rm e723d0a5927b
docker system prune -a

docker run -p 127.0.0.1:8000:8080/tcp cloudfilemanager-api:latest bash

docker run -P cloudfilemanager-api:latest bash
```


