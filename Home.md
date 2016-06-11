#### Welcome to the spring-batch-tutorial wiki

This project shows how to make batch jobs with spring-batch framework and runs in spring-boot.
A batch process usually is a process with large amount of data, this concept is called 'Job'.
Each Job is processed for a concept called 'Step'.
A Step is an operation that want to run for:
* Read(Input) from file, jdbc source, etc...
* Process(Transform) define a task to realize for each row of data obtained
* Write(Output) to file, database, etc...
Usually the flow of Steps are Input|Transform|Output


All configuration is annotation based, that means not xml configuration is present,instead was created a properties file that contains all configuration properties:
* paths to import or export files
* database properties

We can create more properties if our jobs grow up.
