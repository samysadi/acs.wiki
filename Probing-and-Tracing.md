[Home](Home) > [Core layer](Core) > Probing and Tracing

# Overview
The probing and tracing functionality offered by ACS is used to retrieve and store simulation output.

The following interfaces are defined by ACS to this extent:
  * The [Probe](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/tracing/Probe.html) interface which is used to access and watch modifications on a given information (value of the probe).
  * The [Probed](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/tracing/Probed.html) interface which defines an object which may contain one or multiple probes, and defines methods to add/remove probes and to access those probes.
  * The [Trace](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/tracing/Trace.html) interface which gathers information from its parent probe, and offers methods to access and save this information.

In other words, a probe for bandwidth usage can return at any single moment of the simulation the value of the bandwidth usage of the probed object (for example: a host).
If you additionally, define a trace on this probe, then it will keep all bandwidth usage changes from the start of the simulation until it ends.
