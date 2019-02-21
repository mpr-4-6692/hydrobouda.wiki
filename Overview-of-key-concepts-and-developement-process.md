This page is an attempt to provide a brief summary of key concepts related to Spring Boot and other technologies used in project. Also main points of developement process are highlighted and illustrated by examples taken from project.

# Spring Boot

## What is it?

Spring boot is a module of spring framework which is used to create stand-alone, production-grade Spring based Applications with minimum programmer’s efforts. It is developed on top of core spring framework. The main concept behind spring boot is to avoid lot of boilerplate code and configuration to improve development, unit test etc. That includes XML configuration files, definitions of dependencies, server settings etc.

Spring Boot can be used to create Java applications that can be distributed as either .jar or .war archive.

## Components

![Spring Boot architecture](https://codesjava.com/wp-content/uploads/2018/04/spring-boot-codesjava.jpg)

The picture above illustrates what modules does Spring Boot contain.

## Main goals

* Provide a radically faster and widely accessible getting-started experience for all Spring development.
* Be opinionated out of the box but get out of the way quickly as requirements start to diverge from the defaults.
* Provide a range of non-functional features that are common to large classes of projects (such as embedded servers, security, metrics, health checks, and externalized configuration).
* Absolutely no code generation and no requirement for XML configuration.

_Note: What is "opinionated default configuration"?_
_Spring Boot decides on a set of default configured beans which can be overridden if it is needed._
_For example if the spring boot starter pom for jpa is included, an in-memory database, a hibernate entity manager, and a simple datasource autoconfigured._

## System requirements
To be able to use Spring Boot in it version vesion 2.1.3.RELEASE, which is the latest version in the time of writing this section, it is required to fulfill a few simple conditions:

* Java 8 / 9 / 10 / 11 is available
* Spring Framework 5.1.5.RELEASE is avalilable

# Project
## Developement Environment and tools

Respecting system requirements of Spring Boot described above, I prepared my developement environment for the project. Its main components are:

* openjdk-11.0.2
* Eclipse 2018-12
* Spring Tools 4 for Spring Boot 4.1.1.RELEASE (eclipse plugin)

Other tools that I prepared are:

* GitHub repository for project
* SourceTree
* Postman
* Visual Studio Code

TODO
* Spring Boot
* Developement environment, system reqirements, setup and tools
* Project initialization + starters
* Project structure
* Dependencies
* Configuration + autoconfiguration
* Profiles
* Logging (log4j2)
* Database (H2)
* Guestbook feature - overview
* Guestbook feature - data (Spring Data)
* Guestbook feature - backend (Spring MVC)
* Guestbook feature - frontend (Thymeleaf)
* Guestbook feature - REST API
* Actuator
* ???

# Sources of information
* [Spring Boot Reference Guide](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/)



