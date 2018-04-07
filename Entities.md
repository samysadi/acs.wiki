[Home](Home) > [Core layer](Core) > Entities

# Overview
A simulation [Entity](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/entity/Entity.html) is an abstraction of a real object that we are simulating, for instance: a computer, an application, a car, etc.

It contains a set of data (properties and configuration items) and offers a set of methods. 
Besides, an entity can have several children entities and always has a parent (except for the [Simulator](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/Simulator.html) entity).

# Composition of an entity
You can see all fields and methods that are offered by an entity in its [java doc page](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/entity/Entity.html).

To sum up, an entity contains:
* An id number that uniquely identifies it in the simulator;
* An optional name;
* An optional [configuration](Configuration) object, that might be shared by multiple entity objects;
* A set of properties that is specific to the current entity instance;
* A parent entity;
* A list of children entities.

Besides, an entity also extends the [Notifier](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/notifications/Notifier.html) interface.
As such, an entity also contains a list of notification listeners (see [Notifications](Notifications)).

# Hierarchical organization of entities
Entities are organized in a parent-child fashion. That means that each entity has a parent (except for the [Simulator](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/Simulator.html) entity) and may have one or more children.

This organization can be useful for instance to model the membership of an object to another.
For example, we can organize the `Application` entity as children of a `Computer` entity.
This way, we can easily determine the applications running inside a given computer, and determine the computer where a given application is running.

The upmost ancestor of all entities is the [Simulator](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/Simulator.html) entity which is the sole entity that does not have a parent.

# Creating an entity
You can create an entity manually or using a factory.

If you create an entity manually, then you should instantiate the entity object, configure it and then assign it a parent.
See the following example, for instantiating a host entity:
```java
// instantiate an entity object
Host h = new HostDefault();

// configure the host
h.setConfig(config);
h.setName("My host");
h.setPowerState(PowerState.ON);
// eventually attach children: ram, processing units, storage disks, etc.

// set a parent
h.setParent(myCloudProvider);
```

The above code is indeed a little cumbersome.
The alternative is to use the methods inside the [Factory](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/utility/factory/Factory.html) and [FactoryUtils](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/utility/factory/FactoryUtils.html) classes to generate entities.
These methods usually rely on a supplied [configuration](Configuration) to generate entities and use some default configuration values if none is specified.
The above code can be rewritten as follows:
```java
Host h = FactoryUtils.generateHost(config, myCloudProvider);
```

# ACS predefined entities
Each layer of ACS defines several new entities.
For example, the [hardware layer](Hardware) defines the [Host](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/hardware/Host.html), [ProcessingUnit](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/hardware/pu/ProcessingUnit.html), [Ram](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/hardware/ram/Ram.html) and [Storage](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/hardware/storage/Storage.html) entities among others. 
Have a look at each layer for a detailed list of defined entities.

The core layer of ACS defines for its part three entities:
* The [FailureProneEntity](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/entity/FailureProneEntity.html) which is the base entity for all entities that can *fail*. For instance, a [Storage](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/hardware/storage/Storage.html) can fail at some point in the simulation.
* The [PoweredEntity](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/entity/PoweredEntity.html) which is the base entity for all entities that can be *powered on* and *powered off* during the simulation. For instance, a [Host](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/hardware/Host.html) can be powered on and off at some points in the simulation.
* The [RunnableEntity](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/entity/RunnableEntity.html) which is the base entity for all entities that can *run* for a given delay. For instance, this is the base entity for the [Job](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/virtualization/job/Job.html) entity.

# Defining a custom entity
You can define custom entities by extending the [EntityImpl](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/entity/EntityImpl.html) class.

It is recommended to override the following methods:
* [EntityImpl.clone()](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/entity/EntityImpl.html#clone\(\));
* [EntityImpl.initializeEntity()](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/entity/EntityImpl.html#initializeEntity\(\)) to initialize local fields of the entity;
* [EntityImpl.getParent()](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/entity/EntityImpl.html#getParent\(\)) if you want to return a specific instance type;
* [EntityImpl.setParent()](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/entity/EntityImpl.html#setParent\(com.samysadi.acs.core.entity.Entity\)) to enforce a particular entity type when setting the parent entity;

