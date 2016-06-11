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