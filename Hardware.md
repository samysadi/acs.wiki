[Home](Home) > Hardware layer

# Overview
The hardware layer defines several entities related to hardware simulation.
It includes entities for networking, memory, storage and computing simulation.

You can see all available entities in the [Java Doc](http://samysadi.github.io/acs/javadoc/) under the package `com.samysadi.acs.hardware`.

Most notable entities are:
  * The [NetworkInterface](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/hardware/network/NetworkInterface.html) entity.
  * The [NetworkDevice](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/hardware/network/NetworkDevice.html) defines a device that can have one or more network interfaces and communicate through the network.
  * The [NetworkLink](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/hardware/network/NetworkLink.html) connects two network interfaces.
  * The [Switch](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/hardware/network/Switch.html) entity defines a network switch which is a network device that can route data to other network devices. 
  * The [Host](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/hardware/Host.html) entity defines a special network device that can have storage disks, processing units, Ram memory and can contain one or more [virtual machines](Virtualization).
  * The [ProcessingUnit](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/hardware/pu/ProcessingUnit.html) entity.
  * The [Ram](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/hardware/ram/Ram.html) entity defines a random access memory.
  * The [Storage](http://samysadi.github.io/acs/javadoc/com/samysadi/acs/hardware/storage/Storage.html) entity defines a storage disk.
