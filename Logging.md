[Home](Home) > [Core layer](Core) > Logging

# Overview
ACS offers a set of methods to easily log information to the console and / or to a file.

These methods are grouped inside the [Logger](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/Logger.html) class.
You can get an instance of this class from any entity using the [Entity.getLogger()](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/entity/Entity.html#getLogger\(\)) method.

When you log a message to the console, the current simulation time is also displayed right before the message.

# Code example
```java
// log some information with the info level
Simulator.getSimulator().getLogger().log(Level.INFO, "Hello world");
```

# Logger configuration
By default, all logged messages with higher verbosity than `Level.FINER` are displayed to the console.
You can see existing log levels by having a look at the standard `Level` class.

However, you can also ask the simulator to save logged message to a file and make the logging more or less verbose by using configuration files or directly using code.

Through configuration files, the log level is specified under `"Log.Level"`. You can disable the console by setting the `"Log.DisableConsole"` configuration value to false. Finally, you can specify an output file where to save logged messages by modifying the `"Log.Output"`.
See the [Configuration](Configuration) page for more details about using configurations.

Through code, you just need to use the methods: `Logger.setLevel()`, `Logger.disableConsole()` and `Logger.enableOutputToFile()` to achieve the same results.

