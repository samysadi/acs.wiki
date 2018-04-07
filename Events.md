[Home](Home) > [Core layer](Core) > Events

# Overview
An event is defined by some code.
It can then be scheduled to be processed at a given time during the simulation.

When processing an event, some events might be created and scheduled and existing events may be canceled.

# Creating an event
An event is an object implementing the [Event](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/event/Event.html) interface.

You can instantiate an event by extending the [EventImpl](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/event/EventImpl.html) class or the [DispensableEventImpl](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/event/DispensableEventImpl.html) class (see below).

## Example code:
```java
Event myEvent = new EventImpl() {
	@Override
	public void process() {
		Simulator.getSimulator().getLogger().log("Hello world!");
	}
};
```

# Scheduling an event
You can schedule an event using the [Simulator.schedule()](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/Simulator.html#schedule\(long,%20com.samysadi.acs.core.event.Event\)) method.
You just need to give a delay to wait before the event is processed.

The delay needs to be a correct simulation time.

**Note:** if you want to reschedule an event, you must cancel it first before rescheduling it.
If you try to reschedule an event that is already scheduled, the simulator will throw an exception. 

## Example code:
```java
// schedule myEvent1 after 13 milliseconds
Simulator.getSimulator().schedule(13 * Simulator.MILLISECOND, myEvent1);

// schedule myEvent2 after 30 seconds
Simulator.getSimulator().schedule(30 * Simulator.SECOND, myEvent2);

// schedule myEvent3 after 3 hours
Simulator.getSimulator().schedule(3 * Simulator.HOUR, myEvent3);
```

# Canceling an event
You can cancel a scheduled event using the [Simulator.cancel()](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/Simulator.html#cancel\(com.samysadi.acs.core.event.Event\)) method.

You can also cancel a scheduled event using: [Event.cancel()](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/event/Event.html#cancel\(\)).

**Note:** if you try to cancel an event that is not already scheduled using [Simulator.cancel()](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/Simulator.html#cancel\(com.samysadi.acs.core.event.Event\)), the simulator will throw an exception. Use [Event.cancel()](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/event/Event.html#cancel\(\)) if you don't want the simulator to throw an exception if the event is not scheduled.

## Example code:
```java
// cancel an event using Simulator.cancel()
Simulator.getSimulator().cancel(myEvent1);

// cancel an event using Event.cancel()
myEvent2.cancel();
```

# Checking if an event is scheduled
You can check if an event is already scheduled using: [Event.isScheduled()](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/event/Event.html#isScheduled\(\)).

You can also get the simulation time when the event is scheduled using [Event.getScheduledAt()](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/event/Event.html#getScheduledAt\(\)).

# Processing order
The simulator keeps an ordered queue with all registered events and processes the events starting from the first event in that queue.

The order of the events in the queue is defined as follow:
* If event A is schedule at a more recent time than event B, then A is processed before B;
* If event A and B are scheduled at the same time, then the first event that is scheduled is processed first.

When the simulation is started, it will process events in an ordered manner.
More recent events are processed first, and older
The simulator keeps an ordered queue for events,

# Dispensable events<a name="Dispensable Events"></a>
Dispensable events are events implementing the [DispensableEvent](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/event/DispensableEvent.html) interface.

These events are processed the same way as all other events in the simulator with one small difference: *if only dispensable events remain in the simulator's queue, then the simulation ends*.

Thus, while a simulation will usually not end until all regular events are processed, dispensable events are treated differently.
