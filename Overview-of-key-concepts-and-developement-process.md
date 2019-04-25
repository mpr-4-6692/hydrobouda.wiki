This page is an attempt to provide a brief summary of key concepts related to Spring Boot and other technologies used in project. Also main points of developement process are highlighted and illustrated by examples taken from project.

# Spring Boot

This part contains a selection of basic information about concepts and usage of Spring Boot.

## What is it in general?

Spring boot is a module of spring framework which is used to create stand-alone, production-grade Spring based Applications with minimum programmer’s efforts. It is developed on top of core spring framework. The main concept behind spring boot is to avoid lot of boilerplate code and configuration to improve development, unit test etc. That includes XML configuration files, definitions of dependencies, server settings etc.

Spring Boot can be used to create Java applications that can be distributed as either .jar or .war archive.

## Components

![Spring Boot architecture](images/spring_boot_modules.jpg)

The picture above illustrates what modules does Spring Boot contain.

## What are main goals of Spring Boot?

Reference documentation states the following ones:

* Provide a radically faster and widely accessible getting-started experience for all Spring development.
* Be opinionated out of the box but get out of the way quickly as requirements start to diverge from the defaults.
* Provide a range of non-functional features that are common to large classes of projects (such as embedded servers, security, metrics, health checks, and externalized configuration).
* Absolutely no code generation and no requirement for XML configuration.

_Note: What is "opinionated default configuration"?_
_Spring Boot decides on a set of default configured beans which can be overridden if it is needed._
_For example if the spring boot starter pom for jpa is included, an in-memory database, a hibernate entity manager, and a simple datasource autoconfigured._

## What are system requirements?
To be able to use Spring Boot in it version vesion 2.1.3.RELEASE, which is the latest version in the time of writing this section, it is required to fulfill a few simple conditions:

* Java 8 / 9 / 10 / 11 is available
* Spring Framework 5.1.5.RELEASE is avalilable

## How to install Spring Boot?

There are several ways how to incorporate Spring Boot into the project. This section briefy describes some of them. 

### Manual

Spring Boot can be used in the same way as any other standard Java library. To do so, appropriate spring-boot-*.jar files have to be included on classpath. Spring Boot does not require any special tools integration, so any IDE or editor can be used. Also, there is nothing special about a Spring Boot application, so a Spring Boot application can be run and debugged as other Java program.

Although retrieved Spring Boot jars can just be copied to project, much better way is tu use a build tool of choice to manage dependencies.

### Maven

Spring Boot is compatible with Apache Maven 3.3 or above. Spring Boot dependencies use the org.springframework.boot groupId. Typically, project's Maven POM file inherits from the spring-boot-starter-parent project and declares dependencies to one or more "Starters". Spring Boot also provides an optional Maven plugin to create executable jars.

The following example shows a typical pom.xml file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>

	<groupId>com.example</groupId>
	<artifactId>myproject</artifactId>
	<version>0.0.1-SNAPSHOT</version>

	<!-- Inherit defaults from Spring Boot -->
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>2.1.3.RELEASE</version>
	</parent>

	<!-- Add typical dependencies for a web application -->
	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>
	</dependencies>

	<!-- Package as an executable jar -->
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
### Gradle

Spring Boot is compatible with Gradle 4.4 and later. Gradle way is similar to Maven way. Spring Boot dependencies can be declared by using the org.springframework.boot group. Typically, project declares dependencies to one or more "Starters". Spring Boot provides a useful Gradle plugin that can be used to simplify dependency declarations and to create executable jars.

## How to create a new project based on Spring Boot?

A traditional manual approach of creating a project folder with appropriate initial structure of directories and files is possible but there is an alternative. [Spring Initializr](https://start.spring.io/) web page offers more pleasant experience and is able to hadle this task. 

![Spring Initializr - a simple version](images/spring_initializr_simple.png)

Based on given input, web page is able to generate an archive containig project folder with appropriate structure of directories and files that is ready to be imported to IDE.

Input for project generation inludes following information divided into categories:
* Base:
  * Build tool (Maven / Gradle)
  * Language (Java / Kotlin / Groovy)
  * Spring Boot version
* Metadata:
  * Naming (group / artifact / name)
  * Description
  * Packaging (jar / war)
  * Java version (8 / 11)
* Dependencies
  * ..a broad selection of Spring Boot starters and other dependencies urther divided into logical groups (Core, Web, SQL, etc.)

## What are Spring Boot starters?

Dependency management is a very important aspect of almost every complex project. Manual approach can be very difficult and can lead to incompatibilities and other unexpected problems.

Spring Boot starters were built to address exactly this problem. Starter POMs are a set of convenient dependency descriptors that can be included in application. They serve as a reliable source for all the Spring and other related technologies that are needed for the project. They eliminate the need to search for copy-paste lots of individual dependency descriptors into the project.

Right now, there is almost 50 existing starters that cover broad range of technologies like database access, logging, embedded application servers etc.

# Hydrobouda project

This section describes important points of developement process of the Hydrobouda project itself.

## Goals

My main goals that I wanted to accomplish were following:

* create a standalone web application based on Spring Boot
* use common project structure and configuration
* implement sample CRUD feature
* compose simple frontend for the feature
* provide alternative REST access to the CRUD feature

The main feature that i chose to implement is a simple guestbook that allows user to create posts and browse them in a paged manner.

## Developement environment setup and tools

Respecting system requirements of Spring Boot described above, I prepared my developement environment for the project. 

Its main components are now:

* openjdk-11.0.2
* Eclipse 2018-12
* Spring Tools 4 for Spring Boot 4.1.1.RELEASE (eclipse plugin)

Other tools that I prepared are:

* GitHub repository for project
* SourceTree
* Postman
* Visual Studio Code

## Initialization of project and selection of starters

Project was intialized through [Spring Initializr](https://start.spring.io/). 

Java version and build system was specified (I chose Maven), basic project metadata were entered and the initial selection of starters was made.

In that stage, the pom.xml looked like this:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>

	<groupId>cz.martinprucha</groupId>
	<artifactId>hydrobouda</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<packaging>jar</packaging>

	<name>hydrobouda</name>
	<description>Demo project for Spring Boot</description>

	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>2.0.4.RELEASE</version>
		<relativePath/> <!-- lookup parent from repository -->
	</parent>

	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
		<java.version>1.8</java.version>
	</properties>

	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
	</dependencies>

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
As it can be seen from the contents of pom.xml above the initial selection of Spring Boot starters was following:

* spring-boot-starter-parent - Special starter, commonly used as a parent project that provides useful default dependencies and configuration related to developement of Spring Boot application
* spring-boot-starter-web - Starter for building web, including RESTful, applications using Spring MVC. Uses Tomcat as the default embedded container
* spring-boot-starter-test - Starter for testing Spring Boot applications with libraries including JUnit, Hamcrest and Mockito

It can be mentioned here that the definition of spring-boot-maven-plugin in build section was added automatically an provides a useful set of Spring Boot related Maven goals.

The file structure of generated project, when imported to Eclipse, looks like this:

![Initial project structure](images/initial_project_structure.PNG)

It complies to the common structture of a simple maven project, therefore its main parts are:

* src/main/java
* src/main/resources
* src/test/java
* Resolved JRE dependency
* Resolved Maven dependencies

## Automatic Configuration

As one of its benefits Spring Boot provides automatic configuration. 

What does it mean? When certain conditions are met, some appropriate steps are taken as a reaction. These steps include initialization of certain beans and definition of default values for certain properties.

I am going to provide an example. When the project was initialized the dependency on spring-boot-starter-web was defined. This starter includes the dependency on spring-boot-starter-json which in turn includes direct dependencies on JSON-related libraries (com.fasterxml.jackson.*). Presence of certain resources from these libraries on the classpath triggers autocofiguration whose implementation - JacksonAutoconfiguration class - can be located in spring-boot-autoconfigure library, inside the package _org.springframework.boot.autoconfigure.jackson_. As one of results ObjectMapper bean is configured.

![Jackson autoconfiguration](images/jackson_autoconfiguration.PNG)

Existing automatic Java configuration can be overriden at any time by implementing custom configuration classes providing needed beans.

## Externalized configuration

Spring Boot enables to externalize configuration into properties files. Following means can be used:
* properties files 
* YAML files 
* environment variables 
* command-line arguments

Property values can be injected directly into beans by using the @Value annotation, accessed through Spring’s Environment abstraction, or be bound to structured objects through @ConfigurationProperties.

Spring Boot uses a specific PropertySource order that is designed to allow sensible overriding of values. Its description is present in [here](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#boot-features-external-config).

It is also worth mentioning that there is a huge number of existing application properties with their default values that can be read or overriden. Their list is present in [here](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#common-application-properties).

Default application property file name is application.properties and there are several locations on classpath where it can be placed for it to be applied. In case of this project it is the src/main/resources folder.

## Profile-specific property files

Spring Profiles provide a way to segregate parts of application configuration and make it be available only in certain environments.

In addition to application.properties file, profile-specific properties can also be defined by using the following naming convention: application-{profile}.properties. The Environment has a set of default profiles (by default, [default]) that are used if no active profiles are set. In other words, if no profiles are explicitly activated, then properties from application-default.properties are loaded.

Profile-specific properties are loaded from the same locations as standard application.properties, with profile-specific files always overriding the non-specific ones, whether or not the profile-specific files are inside or outside the packaged jar.

As a result, in the project there are currently present three porperty files int src/main/resources. The default one, whose purpose is to include common profile-independent configuration items, and two more for dev and prod profile-specific confiuration items like datasource configuration, logging configuration, etc. 

The spring.profiles.active property present in default application.properties file is used to specify which profiles are active. Another way could be the definition of command line argument --spring.profiles.active on application startup.

## Logging

As the logging framework for this project I decided to choose Log4j2. It is advertised as modern logging framework with many benefits over its predecessors - classic Log4j and Logback described in more detail [here](https://stackify.com/compare-java-logging-frameworks/):

* supportfor SLF4J
* automatic reload of logging configuration
* support for advanced filtering
* lazy evaluation of log statements based on lambda expressions
* asynchronous loggers for low-latency systems
* garbage-free mode to avoid any latency caused by garbage collector operations

To use Log4j2 in spring boot project, the simplest option is to add its starter into project dependencies:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-log4j2</artifactId>
</dependency>
```
After that one more change in pom.xml has to be done. Default Spring Boot logging has to be excluded. It can be done like this:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
	<exclusions>
	    <exclusion>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-logging</artifactId>
	    </exclusion>
        </exclusions>
</dependency>
```
Now Log4j2 is ready to be configured and used in Java code. Configuration can be done through configuration file or programmatic approach. I decided to use configuration file in XML format, but it can be mentioned that JSON, YAML or properties file can be also used. 

Following code is the content of log4j-dev.xml for dev profile that was added to src/main/resources folder:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<!-- log4j2 configuration for Hydrobouda project -->
<Configuration status="WARN" strict="true" name="hydrobouda">
	<!-- properties -->
	<Properties>
		<Property name="filename">target/logs/hydrobouda_dev.log</Property>
		<Property name="filePattern">target/logs/hydrobouda_dev.%d{dd-MM-yyyy_HH}.log.gz</Property>
		<Property name="pattern">%d{dd-MM-yyyy HH:mm:ss,SSS} [%p] %C{1.} [%t] %m%n</Property>
	</Properties>

	<!-- appenders -->
	<Appenders>
		<!-- console appender -->
		<Console name="STDOUT" target="SYSTEM_OUT" ignoreExceptions="false">
			<Layout type="PatternLayout" pattern="${pattern}" />
		</Console>
		
		<!-- rolling file appender -->
		<RollingFile name="RollingFile"
  			fileName="${filename}"
  			filePattern="${filePattern}"
  			ignoreExceptions="false">
    		<TimeBasedTriggeringPolicy />
    		<Layout type="PatternLayout" pattern="${pattern}" />
		</RollingFile>
	</Appenders>

	<!-- loggers -->
	<Loggers>
		<!-- root logger -->
		<Root level="debug">
			<AppenderRef ref="STDOUT" />
			<AppenderRef ref="RollingFile" />
		</Root>
	</Loggers>

</Configuration>
```
As the last step for Log4j2 configuration to be applied it has to be referenced in Spring Boot configration file so I added following property to the application-dev.properties file:

```properties
logging.config=classpath:log4j2-dev.xml
```
And at this moment everything is prepared for logger instances to be created and used.

## Database (H2)

For the storage of data in dev profile I decided to use H2 database, which is mentioned in many materials that I read, in its in-memory mode. It means that the database is created when application starts and is destroyed when application terminates. Main benefits of this approach is the absence of complicated project or infrastructure setup, almost no configuration or no need to perform maintainance. It is therefore suitable for developement, testing and other experiments.

H2 database can be included into the project as a simple dependency:

```xml
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
</dependency>
```
For H2 to be used in dev profile, the following item, specifying database connection string was added to application-dev.properties:

```properties
spring.datasource.url=jdbc:h2:mem:hydrobouda
```

H2 is now ready to be used. There are also two more nice features of H2 that I decided to use. 

The first one is the possibility to populate database on application startup. If there is an SQL file on classpath, by default named data.sql, the SQL commands inside are executed. I placed the data.sql file into src/main.resources folder.

The second one is the presence of web interface called H2 Console that enables to browse current contents of the database and retrieve other useful information about it. H2 Console can be be enabled like this:

```properties
spring.h2.console.enabled=true
```

If enabled then it is by default available on URL http://localhost:8080/h2-console.
 
## GUI (Thymeleaf)

There are many ways how to realize GUI and I tried to choose the simple and efficient one, which I think is Thymeleaf. Reference documentation present in [here](https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html#what-is-thymeleaf) gives following explanation of what Thymeleaf is:

_Thymeleaf is a modern server-side Java template engine for both web and standalone environments, capable of processing HTML, XML, JavaScript, CSS and even plain text._

_The main goal of Thymeleaf is to provide an elegant and highly-maintainable way of creating templates. To achieve this, it builds on the concept of Natural Templates to inject its logic into template files in a way that doesn’t affect the template from being used as a design prototype. This improves communication of design and bridges the gap between design and development teams._

_Thymeleaf has also been designed from the beginning with Web Standards in mind – especially HTML5 – allowing you to create fully validating templates if that is a need for you._

I understand Thymeleaf as some kind of alternative to JSP. In practice it means that a set of HTML templates can be created that serve for gathering of input data for controllers, processing their outputs and other sources of information. This can be done with the usage of Thymeleaf's custom HTML attributes and expression language.

To include Thymeleaf into the project I used its starter project that provides needed dependencies:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```
Common location where where to place Thymeleaf-related resources - templates, fragments and static content is src/main/resources folder. Following folder layout for the is present in project for them:

![Thymeleaf-related resources folder layout](images/thymeleaf_resources.PNG)

## Build and execution

This project uses Maven as the build tool so build can be done through its appropriate commands. Most often I use these ones:

* **mvn clean compile** to compile the source code
* **mvn clean package** to build the project, run the tests and create output archive
* **mvn spring-boot:run** to build the project and run it afterwards

The last one item mentioned in previous list originates from spring-boot-maven-plugin defined in pom.xml. Application has to have an entry point. In case of Spring Boot it is a Java class, typically present int project's top-level package, anotated with @SpringBootApplication annotation and with main method that calls SpringBootApplication.run method inside. That's all what is needed and it can look like this:

```java
package cz.mpr.hydrobouda;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class HydroboudaApplication {

	public static void main(String[] args) {
		SpringApplication.run(HydroboudaApplication.class, args);
	}
}
```
Worth mentioning is that the @SprinbBootApplication is a special one that does more things at once. It indicates a configuration class that declares one or more @Bean methods and also triggers auto-configuration and component scanning. It is a convenience annotation that is equivalent to declaring @Configuration, @EnableAutoConfiguration and @ComponentScan.

When Spring Boot application is sucessfuly built and run, by default it is available on http://localhost:8080/. Main application url can be of course modified through properties like I did in application.properties file:

```properties
server.servlet.context-path=/hydrobouda
```
With this change applied the application is available on http://localhost:8080/hydrobouda when run.

## Devtools

Spring Boot Devtools is a module that provides certain "quality-of-life" improvements and enhancements to developement experience, when included to the project. Its dependency definition looks like this:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
</dependency>
```
Rest of this section provides a brief overview of what this modul has to offer.

### Property defaults

Spring-boot does a lot of auto-configurations, including enabling caching by default to improve performance. 

One such example, related to this project is, caching of templates used by template engines, in this case Thymeleaf. But during development, it’s more important to see the changes as quickly as possible.

The default behavior of caching can be disabled for Thymeleaf using the property _spring.thymeleaf.cache=false_ in the application.properties file. There is no need to to do this manually, introducing this spring-boot-devtools does this automatically.

### Automatic restart

In a typical application development environment, when a developer would make some changes, then a new build of the project its deploy and start are also needed for new changes to take effect.

Using spring-boot-devtools module, this process is also automated. Whenever files change in the classpath, application is restarted.

### Live reload

spring-boot-devtools module includes an embedded LiveReload server that is used to trigger a browser refresh when a resource is changed.

For this to happen in the browser it is needed to install the LiveReload plugin. One such implementation is [Remote Live Reload](https://chrome.google.com/webstore/detail/remotelivereload/jlppknnillhjgiengoigajegdpieppei?hl=en-GB) for Chrome.

### Global settings

spring-boot-devtools provides a way to configure global settings that are not coupled with any application. This file is named as .spring-boot-devtools.properties and it located at $HOME. In other words it means that properties present in mentioned file are going to apply to all the Spring Boot applications running on the machine taht use devtools module.

### Remote applications

#### Remote Debugging via HTTP (Remote Debug Tunnel)

spring-boot-devtools provides out of the box remote debugging capabilities via HTTP. To use this feature it is required that spring-boot-devtools module is packaged as part of the application itself. This can be achieved by disabling excludeDevtools in spring-boot-maven-plugin configuration in pom.xml and also properly configuring application arguments for its startup. The details on this process are described in [here](https://docs.spring.io/spring-boot/docs/current/reference/html/using-boot-devtools.html#using-boot-devtools-remote). 

Another useful feture is remote update. The remote client monitors the application classpath for changes in the same way as the local restart. Any updated resource is pushed to the remote application and (if required) triggers a restart. Generally, remote updates and restarts are much quicker than a full rebuild and deploy cycle.

## Guestbook feature

In this section I am going to describe the main experimental feature that I tried to develop along with the most important steps of that process.

### Overview

The main feature that I selected is a simple guestbook, which is suitable CRUD functionality to experiment with. I defined following goals for myself:

- use Spring MVC
- define database table structure
- implement data access layer - classes that directly access database and perform queries
- implement service layer - classes call data access functionality, process results or perform their own logic
- implement controller layer - classes called from GUI delegate calls down to service layer
- implement view layer - simple GUI using Thymeleaf 
- implement REST API to acces guestbook messages

### Data

Regarding data layer following tasks had to be solved:

1. select database engine to use for developmement
2. select ORM to be used
3. define dependencies covering of chosen tools
4. provide related appplication configuration
5. define database table structure
6. select a way to represent tables in Java code
7. select a way to access data in database from Java Code 

The first and the fourth item has already been solved. I choose to use H2 database engine in its in-memory mode developement and I also described its benefits and configuration above.

For the second one - Hibernate is the ORM of choice. It is quite popular - It was mentioned and used in many tutorials that I wen through. And I also have some experience with using it from before. It means that the fifth and the sixth point also have solution - database tables are going to be defined and represented as Hibernate classes in Java code.

Therefore as a solution for third item I added following dependencies to pom.xml:

```xml
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
    </dependency>
 
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
```
First dependency is self-explanatory. It is for H2. The second dependency - spring-boot-starter-jpa though does more. 
Spring Data JPA is part of the larger Spring Data umbrella project. It makes it easier to implement JPA based repositories by eliminating the boilerplate code that has to be writen to execute queries, perform pagination etc when using other approaches.

Official introduction present [here](https://spring.io/projects/spring-data-jpa) clearly states the benefits of its usage:

_Spring Data JPA aims to significantly improve the implementation of data access layers by reducing the effort to the amount that’s actually needed. As a developer you write your repository interfaces, including custom finder methods, and Spring will provide the implementation automatically._

The benefits described above are the reason why I chose Spring Data as a solution for seventh item - database is going to be accessed from Java code through Spring data.

As a result, data definition and data access logic, providing all the CRUD functionality that is needed for the guestbook can look like this:

As a first one comes the entity class for guestbook message:

```java
package cz.mpr.hydrobouda.jpa.model;

import java.util.Date;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;

@Entity
public class GuestbookMessage {
	@Id
	@GeneratedValue
	private Long id;
	private Date creationDate;
	private String author;
	
	@Column(length=2000)
	private String text;

        // getters & setters
        // hashcode & equals
}
```
And after it the simple repository interface itself:

```java
package cz.mpr.hydrobouda.jpa.repository;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import cz.mpr.hydrobouda.jpa.model.GuestbookMessage;

@Repository
public interface GuestbookMessageRepository extends JpaRepository<GuestbookMessage, Long>{
	/**
	 * @param pageable
	 * @return a page with guestbook messages sorted by creation date in descending order
	 */
	public Page<GuestbookMessage> findAllByOrderByCreationDateDesc(Pageable pageable);
}
```
All the details on how to use Spring Data, write repository interfaces can be found in [Spring Data JPA reference documentation](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/).

### Backend

A concept common for MVC projects is used in here. The backend logic is mainly didived between controller and service classes. When controller that is mapped to handle specified URLs is called from frontend, its task is to retrieve input information and delegate its processing to appropriate service which actualy does something useful and may return some output that is again processed inside the controller and finally returned back to frontend.

Following snippet shows the code of GuestbookMVController class which is the controller class for guestbook feature:

```java
package cz.mpr.hydrobouda.mvc.controller;

// imports

@Controller
public class GuestbookMVCController {
	@Autowired
	IGuestbookMessageService guestbookMessageService;
	
	private int pageNumber = 0; 
	private int pageSize = 10;
	
	@GetMapping("/guestbook")
	public String guestbook(Model model, @RequestParam("page") Optional<Integer> page, @RequestParam("size") Optional<Integer> size) {
		page.ifPresent(p -> pageNumber = p);
		size.ifPresent(s -> pageSize = s);

		retrieveAndAddGuestbookMessagePageToModel(model, pageNumber, pageSize);
        
		return "guestbook";
	}
	
	
	@PostMapping("/guestbook")
	public String saveGuestbookMessage(GuestbookMessage guestbookMessage, Model model) {
		guestbookMessage.setCreationDate(new Date());
		guestbookMessageService.saveGuestbookMessage(guestbookMessage);
		
		retrieveAndAddGuestbookMessagePageToModel(model, 0, pageSize);
        
		return "guestbook";
	}	
	
	private void retrieveAndAddGuestbookMessagePageToModel(Model model, Integer pageNumber, Integer pageSize) {
		Page<GuestbookMessage> guestbookMessagePage = guestbookMessageService.findAllGuestbookMessagesPaginated(PageRequest.of(pageNumber, pageSize));
		model.addAttribute("guestbookMessagePage", guestbookMessagePage);
        model.addAttribute("guestbookMessage", new GuestbookMessage());
        
        MVCControllerHelper.addPageNumbersToModel(guestbookMessagePage, "pageNumbers", model);
	}
}
```

It contains methods mapped to appropriate HTTP methods that are called when guestbook messages retrieval is needed or the creation of a new message is intitialized from frontend. Related service class - GuestbookMessageService - where the calls from controller are delegated to looks like this:

```java

// imports

@Service
public class GuestbookMessageService implements IGuestbookMessageService {

	@Autowired
	private GuestbookMessageRepository guestbookMessageRepository;
	
	@Override
	public Page<GuestbookMessage> findAllGuestbookMessagesPaginated(Pageable pageable) {
		return guestbookMessageRepository.findAllByOrderByCreationDateDesc(pageable);
	}
	
	@Override
	public GuestbookMessage saveGuestbookMessage(GuestbookMessage message) {
		return guestbookMessageRepository.save(message);
	}
	
	@Override
	public void deleteGuestbookMessage(Long id) {
		guestbookMessageRepository.deleteById(id);
	}
}
```

It can be clearly seen from the snippet that the service class just simply calls appropriate methods of autowired implementation of guestbook message repository interface. As was explained above that is the place where communication with database happens.

### Frontend

As was mentioned above, I decided to use Thymeleaf server-side template engine as the technology to develop application frontend. Defined dependency on spring-boot-starter-parent artifact provides needed libraries and also default configuration. 

Resources that compose the application frontend are placed under src/main/resources folder. Furthermore, templates and and fragments are placed under templates subfolder, while CSS and images are placed under static/css and static/img subfolders. There are no static javascript resources right now.

![Thymeleaf GUI resources folder structure](images/thymeleaf_resources_2.PNG)

The key building element of Thymeleaf GUI is template. Following code serves as an example how one such simple template can look like. In fact, it is the home template - the application's landing page.

```html
<!DOCTYPE html>

<html xmlns:th="http://www.thymeleaf.org">

<!-- template head -->
<head th:replace="fragment_head::head">
</head>

<!-- template body -->
<body>
	<!-- header -->
	<div th:replace="fragment_header::header"></div>

	<!-- headline -->
	<div class="w3-container w3-blue-gray">
		<h1>Welcome!</h1>
	</div>

	<!-- content -->
	<div class="w3-container">
		<h2>Motto: "Each day brings a plenty of possibilities... to fail" :-)</h2>
		<p>
			<img th:src="@{/img/trollface.jpg}"/>
		</p>
	</div>
	
	</body>
</html>
```

Following kinds of content are present in the example:
* classic HTML code
* CSS
* Thymeleaf custom attributes
* Thymeleaf expression language
* Thymeleaf fragments inclusion

HTML and CSS content is used in common way. Basic structure and appearance of resulting page is defined through it. Values of Thymeleaf custom attributes are places where expression language expressions can be placed. In the example above they serve to specify the included head fragment and to evaluate URL of included image.

What are fragments? I understand them as useful tool that enables to separate reusable frontend code and include it where it is needed. Therefore fragments help to eliminate code duplication. Fragment head refrenced from example of home template above contains links to static resources that are expected to be used in all the templates including home. It looks like this:

```html
<!DOCTYPE html>

<html xmlns:th="http://www.thymeleaf.org">

	<!-- head fragment -->
	<head th:fragment="head">
		<title>Hydrobouda - a place to be!</title>
		
		<meta name="viewport" content="width=device-width, initial-scale=1">
	
		<!-- W3.css -->
		<link rel="stylesheet" href="https://www.w3schools.com/w3css/4/w3.css">
		<!-- custom CSS -->
		<link rel="stylesheet" th:href="@{/css/style.css}"/>
		<!-- Font Awesome icons -->
		<link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.3.1/css/all.css">
	</head>
	
	<body>
	</body>
</html>
```
There is also one note worth mentioning. During developement of templates it is useful to set:

```properties
spring.thymeleaf.cache=false
```
to ensure that the changes to template code will apply immediately.

### REST API

One of my goals was to provide REST API for CRUD operations with guestbook messages. At first I thought that manual approach would be needed. Then I discovered that there is a thing called Spring Data REST that makes this task much more simple and that can be included to project through the following dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-rest</artifactId>
</dependency>
```
Spring Data REST is another member of the family of Spring projects and enables to realize exactly the functionality that I wanted to achieve. According to its official documentation it has following main features:

* _Exposes a discoverable REST API for your domain model using HAL as media type._
* _Exposes collection, item and association resources representing your model._
* _Supports pagination via navigational links._
* _Allows to dynamically filter collection resources._
* _Exposes dedicated search resources for query methods defined in your repositories._
* _Allows to hook into the handling of REST requests by handling Spring ApplicationEvents._
* _Exposes metadata about the model discovered as ALPS and JSON Schema._
* _Allows to define client specific representations through projections._
* _Ships a customized variant of the HAL Browser to leverage the exposed metadata._
* _Currently supports JPA, MongoDB, Neo4j, Solr, Cassandra, Gemfire._
* _Allows advanced customizations of the default resources exposed._

It means that just the presence of Spring Data REST dependency in the project now exposes REST API for exploring and manipulation with guestbook messages stored. Needed information that this REST API is based on is taken from the definition of GuestbookMessage entity class and GuestbookMessageRepository interface whse code was shown above.

Exposed REST API can be now accessed through some client application which can be for example command line client, web browser or some specialized tool like Postman. 

Useful thing would be to include some REST client right into the application itself. And that is exactly the case which the HAL browser is meant for. It is a tool that provides comfortable GUI for exploration of exposed REST API and making calls to it.

Last thing that needs to be done is to define the base path for the REST API through following line of configuration:

```properties
spring.data.rest.base-path=/api
```

When this is done, acessing the URL http://localhost:8080/hydrobouda/api/browser/index.html#/hydrobouda/api running locally results into opening the HAL browser directed to exposed REST API of database resources.

![HAL browser - Spring Data REST API](images/hal_browser_rest_api.PNG)

### Actuator

Another thing that HAL browser is ideal to connect with is Actuator. It is a library offering features that help to monitor the runtime of application, gather metrics, understand traffic or state of database.

Actuator is mainly used to expose operational information about the running application – health, metrics, info, dump, env, etc. It uses HTTP endpoints or JMX beans to enable us to interact with it.

Actuator is included to the project through following dependency:

```xml
dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Once this dependency is on the classpath several endpoints are out of the box. With the latest version of Spring Boot, most of these endpoints are disabled by default so to be able to browse them i enabled them all through followin line in application configuration properties file:

```properties
management.endpoints.web.exposure.include=* 
```
Now, similar to REST API of database resources, acessing URL http://localhost:8080/hydrobouda/api/browser/index.html#/hydrobouda/actuator of application running locally results into opening the HAL browser directed to exposed REST API endopoints of Actuator. It looks like this:

![HAL browser - Actuator](images/hal_browser_actuator.PNG)

Following list contains the names of most important endpoints that actuator provides:

* /auditevents – lists security audit-related events such as user login/logout
* /beans – returns all available beans
* /conditions – builds a report of conditions around auto-configuration
* /configprops – allows us to fetch all @ConfigurationProperties beans
*  /env – returns the current environment properties
*/health – summarises the health status of application
* /heapdump – builds and returns a heap dump from the JVM used by application
* /info – returns general information. It might be custom data, build information or details about the latest commit
* /logfile – returns ordinary application logs
* /loggers – enables us to query and modify the logging level of our application
* /metrics – details metrics of our application. This might include generic metrics as well as custom ones
* /scheduledtasks – provides details about every scheduled task within application
* /sessions – lists HTTP sessions given we are using Spring Session
* /shutdown – performs a graceful shutdown of the application
* /threaddump – dumps the thread information of the underlying JVM

More information on Actuator can be found in [Spring Boot Reference Guide](httdocs.spring.io/spring-boot/docs/current/reference/htmlsingle/) and [Spring Boot Actuator](https://www.baeldung.com/spring-boot-actuators).

## Conclusion and further experiments

I think that the main goal that I defined was acomplished and the most important parts of its solution were briefly described above. I learned how to initialize, develop and build a simple Spring Boot project, discovered new tools and acquired useful knowledge. But there is also much more that I would like to try and expriment with in the future:

* learn how to deploy application to some real environment other than localhost and make it available
* learn how to include only the configuration relevant for target environment into output archive
* learn how to use spring security and provide simple user management and login functionalitz
* try to use gradle instead of Maven as a build tool
* ???

# TODOs

* Table of contents - TODO
* Project initialization + starters - OK
* Project structure - OK
* Dependencies - OK
* Configuration + autoconfiguration - OK
* Profiles - OK
* Logging (Log4j2) - OK
* Database (H2) - OK
* GUI (Thymeleaf) - OK
* Build and execution of applicaton - OK
* Spring Devtools - OK
* Guestbook feature - overview - OK
* Guestbook feature - data (Spring Data) - OK
* Guestbook feature - backend (Spring MVC) - OK
* Guestbook feature - frontend (Thymeleaf) - OK
* Guestbook feature - REST API - OK
* Guestbook feature - Spring Security - TODO
* Actuator - OK
* Further Experiments - OK
* ???

# Sources of information
* [Spring Boot Reference Guide](httdocs.spring.io/spring-boot/docs/current/reference/htmlsingle/)
* [Spring Initializr](https://start.spring.io/)
* [Baeldung](https://www.baeldung.com/)
* [Spring Framework API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/)
* [Spring Boot API](https://docs.spring.io/spring-boot/docs/current/api/overview-summary.html)
* [Java logging frameworks comparison](https://stackify.com/compare-java-logging-frameworks/)
* [How to use Log4j2 with Spring Boot](https://www.callicoder.com/spring-boot-log4j-2-example/)
* [H2 Database Engine](http://www.h2database.com/html/main.html)
* [Using Thymeleaf](https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html#what-is-thymeleaf)
* [Spring Data JPA](https://spring.io/projects/spring-data-jpa)
* [Spring Data JPA reference documentation](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
* [Spring Data REST](https://spring.io/projects/spring-data-rest)
* [Spring REST and the HAL browser](https://www.baeldung.com/spring-rest-hal)
* [Spring Boot Actuator](https://www.baeldung.com/spring-boot-actuators)


