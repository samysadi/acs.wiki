[Home](Home) > Core layer

# Overview
The core layer of ACS provides the fundamental functionality of the simulator.

It defines the elemental components of the simulator (e.g. entities, events, etc.) and the underlying code
to execute a simulation and retrieve results.

# Flow of a simulation
The simulation flow is handled by the [Simulator](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/Simulator.html) class.

Basically, here are the steps to create a simulation:
1. [Initialize the simulation](Simulation-Initialization): by creating the simulator object, creating entities, registering events and eventually register notification listeners;
2. [Launch the simulation](Launching-a-Simulation).

The simulator keeps an ordered queue of events.
Each time you schedule an event, it is added to the events queue.
When you launch the simulation, the events in the queue are processed one by one.
When an event is processed, it might schedule new events or cancel existing events.

The simulation ends when one of the following conditions is met:
* The events queue is empty (i.e. there are no more remaining events in the queue);
* The events queue contains only [Dispensable Events](Events#Dispensable\ Events);
* The simulation time is equal or greater than the maximum simulation time specified when launching the simulation;
* You called [Simulator.stop()](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/Simulator.html#stop\(\)).

# Events
Events are defined by some code and can be scheduled at some simulation time and canceled if necessary.

For more details, see this page: [Events](Events).

# Entities
An entity is an abstraction of a real object, for instance: a computer, an application, a car, etc.

It is a simulation object that can hold data, properties and a [configuration](Configuration).
Entities are organized in a parent-child fashion.
Each entity has a parent and might have one or multiple children entities (e.g. a computer entity can be a parent of all of its components: a computing unit, storage disks, etc.).
The upmost parent of all entities is the [simulator](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/Simulator.html) entity,
which is the sole entity that doesn't have a parent.

For more details, see this page: [Entities](Entitites).

# Notifications
The notification mechanism of the simulator is used to easily track modifications in entities.
For example: if you have a `computer` entity, then you can define a `powered on` notification.
You can then add a notification listener from other entities and events to take a specific action each time the computer is powered on.

Basically, each entity can throw several types of notifications.
Each notification is identified by a code and some optional data.

For more details, see this page: [Notifications](Notifications)

# Configuration
When creating a simulation there are usually many input parameters that should be specified.
Although specifying all these by code is possible, it is a troublesome task and the code becomes hardly maintainable.
Fortunately, ACS offers a set of configuration and factory tools that can be used to access all these parameters from XML files.

Each entity has an attached configuration and it can access and modify this configuration before or during the simulation.
For more details about ACS configuration, see this page: [Configuration](Configuration) and this page: [Factory](Factory).

# Logging
It is sometimes handy to display some information to the user during the simulation.
This can be achieved using the logging mechanism of ACS.

For more details, see this page: [Logging](Logging)

# Probing and tracing
When you run a simulation, you expect to get some results.
For example: you might expect to retrieve some performance measure.
This can be achieved, by adding some code when processing events to print the wanted result.
However, this is not really practical and needs cumbersome dispositions to track all changes during the simulation.
ACS provides a solution to this using [probes and traces](Probing-and-Tracing).

A probe is an object that registers listeners for different notifications.
For example: a probe for `cpu usage` will always have the current cpu usage value.

A trace is an object that relies on a probe to keep track of the change of a value during time.
For example: a trace for `cpu usage` will keep track of all cpu usage values from the beginning of the simulation until the current time.

For more details, see this page: [Probing and Tracing](Probing-and-Tracing).
