## Circuit vs. Consul

Circuit and consul look mostly the same with one major difference.

### Similarities

* Both are truly distributed
* Both support host membership and health information in real-time
* Both afford a simple configuration-less start command (for hardware provisioning engineers)
* Both afford real-time execution, communication and synchronization primitives, which
are abstractly attached to a globally-visible programmable namespace.
* Both support programmability (for the operations engineers) of any host via the local 
server daemon on any other host.

### Differences

Terminology equation: Circuit elements and their paths are Consul values and their keys.
I'll use the key/value language below.

* Circuit uniformly treats processes, channels, data, etc. as values of different types -- i.e.
with different sets of methods -- but placed in the same global namespace.
(I am not certain what is the case with Consul.)

* Every key/value pair is stored and maintained by exactly one circuit server.
This is a far-reaching difference:

   * Circuit exposes the physical placement (which circuit server maintains the object)
of a value as part of its key name (it is the first
subdirectory of root on the path to the key). 