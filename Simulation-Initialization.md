[Home](Home) > [Core layer](Core) > Simulation Initialization

# Overview
The initialization step is where the simulation scenario is defined. In particular, you should:
* Create the simulator object;
* Create initial entities;
* Create and schedule initial events;
* Add notification listeners as needed;
* Creating probes and traces.

This can either be done automatically or manually.

# Automatic initialization
Fortunately, most of the initialization sub-steps can be automatically handled by using configuration files (see: [Simulation Configuration](Configuration)).
ACS provides a [factory](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/utility/factory/Factory.html) to create the simulator object and initialize everything else based on configuration files.
In which case, you can use the following code:
```java
// The path to configuration file is read from the environment variable "acs.config"
Simulator simulator = FactoryUtils.generateSimulator();
```
Or:
```java
// The path to configuration file is explicitly given
Simulator simulator = FactoryUtils.generateSimulator("/path/to/main/configuration/file.xml");
```

# Manual initialization
If you do not wish to use configuration files, you can still initialize the simulation by code.
In which case, you will have to go through all the initialization steps, and you create a simulator object with an empty configuration:
```java
Simulator simulator = new Simulator(new Config());
```
