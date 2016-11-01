#Spring Cloud Example

Full example with Spring Cloud:

* Eureka Discovery Server
* Spring Config Server
* Filesystem Explorer Service
* MongoDb Service


***

See [Spring Cloud](http://projects.spring.io/spring-cloud/) for oficial recefrence

for the example we use this Spring Cloud version:
```xml
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-dependencies</artifactId>
    <version>Brixton.SR5</version>
```

In this example we build a cloud system with Spring cloud tools, we need 2 dedicated servers, ***discovery server (Eureka)*** and ***Config server*** .We build a 2 services too, ***Filesystem explorer service*** and ***MongoDb service***.We need all this pieces for register services and serve external configurations.
We need to have been installed [MongoDb](https://www.mongodb.com/download-center#community) for run this example complete,but if you are not interested in MongoDb skills,simply, dont run it.

## Discovery Server (Eureka)

Spring uses Netflix tecnology for service discovery, called Eureka Server.
This server run under Spring boot, and its include in Spring Cloud Packages.

pom.xml:

``` xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.sh</groupId>
  <artifactId>EurekaDiscoverServer</artifactId>
  <version>0.0.1</version>
  
    
   <parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>1.4.1.RELEASE</version>
		<relativePath/> <!-- lookup parent from repository -->
	</parent>

	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<java.version>1.8</java.version>
	</properties>

	<dependencies>
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-eureka-server</artifactId>
		</dependency>
		
		
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
	</dependencies>

	<dependencyManagement>
		<dependencies>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-dependencies</artifactId>
				<version>Brixton.SR5</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
		</dependencies>
	</dependencyManagement>

	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build>
</project>
```
We have to include ***spring-cloud-starter-eureka-server*** package and ***spring-boot-starter-parent*** for use Eureka server.

***

In this simple example only include the annotations 
```java
@EnableEurekaServer
@SpringBootApplication
```
And only with that we are created Eureka server:

```java
package sh.cloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@EnableEurekaServer
@SpringBootApplication
public class DiscoverServer {
	
	public static void main(String[] args)
	{
		SpringApplication.run(DiscoverServer.class, args);
	}
	
}
````

We have to configure it in src/main/resources/application.properties file, by default eureka try to autoregister himself,and we dont want to do that.We configure the port too:
```properties
server.port=8761

eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false

logging.level.com.netflix.eureka=OFF
logging.level.com.netflix.discovery=OFF
```
With all configured, we can build the project and execute the jar (java -jar EurekaServer.jar).
Eureka server is listening on port 8761.We can access to info in [localhost:8761](http://localhost:8761)

## Spring Config Server

Spring Cloud is centralized way to serve properties to services.We have to work with repository, in this case I used git for store properties.This server is a Spring boot application too.

pom.xml:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>CloudConfigServer</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <packaging>jar</packaging>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>1.4.1.RELEASE</version>
        <relativePath /> <!-- lookup parent from repository -->
    </parent>

    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <java.version>1.8</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-config-server</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>Brixton.SR5</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>


</project>

``` 

We include ***spring-cloud-config-server*** for use it as cloud config server.

In this project we start for the configuration file, src/main/resources/application.properties

```properties
server.port=8888
spring.cloud.config.server.git.uri=/path/to/your/git/repository
```
In properties file we check 2 entries, we listen on port 8888 and our properties repository will be located in uri entry.
This is a local repository, we have to create in this path a git repository with `git init`.
Will leave the repository empty for now,we will back later.

We have configured the Config server, now we have to write the Spring boot application:

```java
package com.sh;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.config.server.EnableConfigServer;

@EnableConfigServer
@SpringBootApplication
public class ConfigApp {
    
    public static void main(String[] args) {
        SpringApplication.run(ConfigApp.class, args);
    }
}

```

Very simple,only adding `@EnableConfigServer` we have created our config server,listening on port 8888 and with properties repository to store services configurations.
Now we can build the project and execute the jar.

## FileSystem Explorer Service

This service is a filesystem explorer, as FTP, by properties u have to pass the root folder.
Its a Spring Boot application and will register in the Eureka server and properties file will be server by the Spring Config server.
