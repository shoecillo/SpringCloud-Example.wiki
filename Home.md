#Spring Cloud Example

Full example with Spring Cloud:

* Eureka Discovery Server
* Spring Config Server
* Filesystem Explorer Service
* MongoDb Service


***

See [Spring Cloud](http://projects.spring.io/spring-cloud/) for oficial recefrence


In this example we build a cloud system with Spring cloud tools, we need 2 dedicated servers, ***discovery server (Eureka)*** and ***Config server*** .We build a 2 services too, ***Filesystem explorer service*** and ***MongoDb service***.We need all this pieces for register services and serve external configurations.

## Discovery Server (Eureka)

Spring uses Netflix tecnology for service discovery, called Eureka Server.
This server run under Spring boot, and its include in Spring Cloud Packages.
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

Eureka server is listening on port 8761.We can access to info in http://localhost:8761