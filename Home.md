####Introduction

A batch process usually is a process with large amount of data, this concept is called 'Job'.
Each Job is processed for a concept called 'Step'.
A Step is an operation that want to run for:
* Read(Input) from file, jdbc source, etc...
* Process(Transform) define a task to realize for each row of data obtained
* Write(Output) to file, database, etc...

Usually the flow of Steps are Input|Transform|Output

In this examples we go to learn to build:
* Read from xml file, csv comma separated file, txt custom separated file or jdbc source(MYSQL in my case)
* Transform fields to uppercase and write to in-memory hsqldb database
* Write to xml file, csv comma separated file, txt custom separated file or jdbc source(MYSQL in my case)

***

#### How to make batch jobs with spring-batch framework and runs in spring-boot.

Now we know what is a Batch process go to specific point, in this examples, we go to learn [spring-batch](http://projects.spring.io/spring-batch/), that is part of [Spring framework](https://projects.spring.io/spring-framework/) and this examples is based on spring maven archetype (build over it)

Spring batch have the same components explained above, Jobs, Steps and Tasks and are represented for Java Classes.
It's important to note that spring batch projects power is in configuration, and there are 2 ways to configure:
* XML based configuration (Classic)
* Annotation based configuration

>Surfing the web I appreciate that there are tons of examples in xml based configuration but not from annotated configuration, this is the purpose of examples,show with annotations how to make batch processes.

All configuration is annotation based, that means not xml configuration is present,instead was created a properties file that contains all configuration properties:
* paths to import or export files
* database properties

We can create more properties if our jobs grow up.

***

#### Project structure

![structure](http://shoecillo.drivehq.com/images/ProjectStructure.png)

Image above represents all project resources, is a maven project, go to see pom.xml file:

`<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.sh</groupId>
    <artifactId>spring-batch-examples</artifactId>
    <version>1.0.0</version>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>1.3.5.RELEASE</version>
    </parent>
    <properties>
        <java.version>1.8</java.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-batch</artifactId>
        </dependency>
        <dependency>
            <groupId>org.hsqldb</groupId>
            <artifactId>hsqldb</artifactId>
        </dependency>
        
        <dependency>
		    <groupId>org.springframework</groupId>
		    <artifactId>spring-oxm</artifactId>
		</dependency>
   		
   		<dependency>
   			<groupId>mysql</groupId>
    		<artifactId>mysql-connector-java</artifactId>	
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
</project>`