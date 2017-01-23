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

### Use case

![use case](https://raw.githubusercontent.com/AleksNFedorov/Bot/docs/docs/img/use_case_diagramm.png)

### Component diagramm

![component diagramm](https://raw.githubusercontent.com/AleksNFedorov/Bot/docs/docs/img/component_diagramm.png)

Where 

* Core (worker)
 * __Config loader__ - loads task config from config file
 * __Command line processor__ - process user commands coming from console
 * __Task manager__ - runs tasks, processes user commands from CLI and publishes results to Result processor 
* __Check task executor__ - executes specific task, identified with `executor id` in task config. Particular executor called by Task manager
* __Check task result processor__ - process task execution results, called by task manager on task execution completion.

