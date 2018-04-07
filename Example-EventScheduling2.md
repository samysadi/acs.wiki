[Home](Home) > [Examples](Examples) > Events scheduling 2

TODO, this document is a draft...

<!--
This document illustrates the process for scheduling events and canceling events.
The ability to cancel an event is important as some events might become unnecessary at some point in the simulation.
For example, let's assume you want to 

To do so, we simulate a simple car traffic scenario where a car has to travel from town A to town B.

Let's put some numbers on this scenario. If the distance between the two towns is 160Km and that the car travels at a speed of 80Km/h, then we can estimate that the car arrives at the destination town after a delay of 2 hours.

In this scenario, there are two main events happening: one is the departure of the car, and the other is its arrival which should happen 2 hours after the first event. These two events should be created and scheduled to be executed. However, the arrival event depends on the departure event. Consequently, it should only be created and scheduled after that the departure event is executed. This can be simulated with the following code:

```java
public static void main(String[] args) {
	// This is the delay before the car starts its travel
	final long departureTime = 3 * Simulator.HOUR;
	// This is the distance from town A to town B in km
	final int distance = 160;
	// This is the speed of the car in km/h
	final int speed = 80;

	//create a simulator with empty configuration
	Simulator simulator = new Simulator(new Config());

	//create the departure event
	Event departureEvent = new DepartureEvent(distance, speed);

	//schedule the departure event
	simulator.schedule(departureTime, departureEvent);

	//start the simulation!
	simulator.start(Math.round(simulator.getConfig().getDouble("MaximumRunTime", 0d) * Simulator.SECOND));

	//optional, though recommended: we don't need the simulator, so let's free it
	simulator.free();
}

// departure event class
static class DepartureEvent extends EventImpl {
	private int distance;
	private int speed;

	public DepartureEvent(int distance, int speed) {
		super();
		this.distance = distance;
		this.speed = speed;
	}

	@Override
	public void process() {
		// let the world know that we are starting to drive 
		Simulator.getSimulator().getLogger().log("I'm starting to drive from town A!");

		// create the arrival event
		Event arrivalEvent = new ArrivalEvent();

		// compute travel time based on the distance and speed
		long travelTime = Math.round(((double) distance / speed) * Simulator.HOUR);

		//schedule the arrival event
		Simulator.getSimulator().schedule(travelTime, arrivalEvent);
	}
}

// arrival event class
static class ArrivalEvent extends EventImpl {
	@Override
	public void process() {
		// let the world know that we reached our destination
		Simulator.getSimulator().getLogger().log("I reached town B!");
	}
}
```

In the previous code, we first create the simulator object. Then, we create and schedule the departure event before launching the simulation.
Once the simulation is started, the simulator looks for all pending events, and then executes the `process()` method of each of them.
In our scenario, we schedule, at first, only one event, namely the departure event. So, it is processed first and another event is scheduled during this process (i.e. after the departure event), namely the arrival event. Finally, once the arrival event is processed, there is no event left in the simulator's queue, so the simulation ends.

Note that inside the `DepartureEvent` and the `ArrivalEvent` classes, the simulator variable is not accessible. Thus, we use `Simulator.getSimulator()` to have access to the simulator of the current thread. 

After executing the previous code, the following output is produced:

```
0s > Simulation started.
3h:0m:0s > I'm starting to drive from town A!
5h:0m:0s > I reached town B!
5h:0m:0s > Simulation stopped. Total execution time: 0.012s.
5h:0m:0s > SIMULATION ENDED.
```

Each line contains the simulation time, followed by a status message. You can use the `log()` method, to print status messages, just like we did in this example.

# What to remember?
 - After starting the simulator using the `start()` method, the simulator will process all events and will stop only after there is no remaining events;
 - You can access current simulator using: `Simulator.getSimulator()`;
 - You can schedule events before the simulation has started, or inside other events using `Simulator.getSimulator().schedule()`.


-->
