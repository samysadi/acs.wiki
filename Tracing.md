[Home](Home) > Tracing layer

# Overview
The tracing layer contains several [probe](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/core/tracing/Probe.html) definitions.

This includes probes definitions for power consumption, different resources’ utilization (computing, storage transfer rate and bandwidth), memory usage and also billable dollar cost.
All the aforementioned parameters are accessible at different levels (job, VM, host, Cloud or user level).
For instance, power consumption can be computed for the whole Cloud or for one specific host.
Regarding bandwidth usage, both upload and download bandwidth can be evaluated. Also, for a specific host, this layer provides capabilities to estimate bandwidth usage inside the Cloud infrastructure and outside the Cloud (i.e. outgoing communications to the Internet).

For more details,  have a look at the ACS' [Java Doc](http://samysadi.github.io/acs/javadoc/) under the package `com.samysadi.acs.tracing`.


