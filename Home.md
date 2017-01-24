# Bot

Bot is a small application to help keep an eye over network resources using variety predefined checks and same time be extensible for custom needs. 

In a broad context app might be used as a scheduler for any kind of tasks

## Project goals
1. Provide easy way to check network resource availability with different checks
  * Ping
  * Http
  * Trace
2. Make it runnable on major OS: Windows, Mac OS, *nix
3. Easy customizable and manageable

## Features 

* Set of predefined checks: Ping, HTTP, Trace
* Command line interface
* Configuration with XML config
* Modular design (just add jar with custom executors and/or reports to classpath)
* API for custom checks and reporting

## Use case

![use case](https://raw.githubusercontent.com/AleksNFedorov/Bot/docs/docs/img/use_case_diagramm.png)

## Component diagram

![component diagram](https://raw.githubusercontent.com/AleksNFedorov/Bot/docs/docs/img/component_diagramm.png)

Where 

* Core (worker)
 * __Config loader__ - loads task config from config file
 * __Command line processor__ - process user commands coming from console
 * __Task manager__ - runs tasks, processes user commands from CLI and publishes results to Result processor 
* __Check task executor__ - executes specific task, identified with `executor id` in task config. Particular executor called by Task manager
* __Check task result processor__ - process task execution results, called by task manager on task execution completion.


## Deployment diagram

![component diagram](https://raw.githubusercontent.com/AleksNFedorov/Bot/docs/docs/img/deployment_diagramm.png)

Where

* __Yellow block__ - artifact with particular check(s) implementation
* __Green block__ - artifact with result processor(s) implementations
* __Blue block__ - core component with running logic

### Important
Core component __is not__ compile time aware about available checks(Check task executor). Resolution happens during runtime using [Java extension mechanism](https://docs.oracle.com/javase/tutorial/ext/index.html)

This helps extend app with custom checks without changes in core module and/or using special configs. Just add new module jar into classpath.


## Class diagram

![component diagram](https://raw.githubusercontent.com/AleksNFedorov/Bot/docs/docs/img/class_diagramm.png)

[Java Doc]

## Used libraries/projects/modules

### Run

1. [Logback](https://logback.qos.ch/) - Logging
2. [JAXB](http://www.oracle.com/technetwork/articles/javase/index-140168.html) - Processing XML configs
3. [Google guava](https://github.com/google/guava) - Useful stuff
  * Event bus
  * Collections
  * Threading
4. [Google guice](https://github.com/google/guice) - Dependency injection
5. [Commons CLI](https://commons.apache.org/proper/commons-cli/) - working with command line
6. [FreeBuilder](http://freebuilder.inferred.org/) - Easy way to create immutable
7. [Oval](http://oval.sourceforge.net/) - Java validation library
8. [Java extension](https://docs.oracle.com/javase/tutorial/ext/index.html) Java way to modularize application


### Test

1. [JUnit](http://junit.org/junit4/) - Run tests
2. [Mockito](http://site.mockito.org/) - Mock objects
3. [Truth](https://github.com/google/truth) - Simplify test result verification