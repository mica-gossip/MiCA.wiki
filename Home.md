# Reference
* [Installing MiCA](https://github.com/mica-gossip/MiCA/blob/master/README.md)
* [Introduction video](https://youtu.be/sXGxgxzQzX8)
* [The MiCA paper (PDF)](http://princehouse.org/mica/mica_paper.pdf)
* [Debugging and logging HOWTO](wiki/Logging) and collecting debug information
* [Javadocs](http://lonnie.princehouse.org/mica/doc/)

# Example Composite Protocol Code
Example implementation of four simple protocols, composition into a composite protocol using the correlated merge operator, and running a simulation of the composite using the TestHarness class.
* Leader election protocol: [MinAddressLeaderElection.java](https://github.com/mica-gossip/MiCA/blob/master/src/main/java/org/princehouse/mica/lib/MinAddressLeaderElection.java)
* Spanning tree overlay protocol: [SpanningTreeOverlay.java](https://github.com/mica-gossip/MiCA/blob/master/src/main/java/org/princehouse/mica/lib/SpanningTreeOverlay.java)
* Tree node-counting protocol: [TreeCountNodes.java](https://github.com/mica-gossip/MiCA/blob/master/src/main/java/org/princehouse/mica/example/TreeCountNodes.java)
* Tree node-labeling layer: [TreeLabelNodes.java](https://github.com/mica-gossip/MiCA/blob/master/src/main/java/org/princehouse/mica/example/TreeLabelNodes.java)
* Putting it all together: Merging and running a simulation of the composite protocol. [ExampleCompositeProtocolTest.java](https://github.com/mica-gossip/MiCA/blob/master/src/main/java/org/princehouse/mica/more_examples/ExampleCompositeProtocolTest.java)

# Important Library Classes Javadocs
* [BaseProtocol](http://princehouse.org/mica/doc/org/princehouse/mica/base/BaseProtocol.html) - Base class for protocols
* [Distribution](http://princehouse.org/mica/doc/org/princehouse/mica/util/Distribution.html) - Used for representing views. Probability-weighted collection of objects.
* [MergeCorrelated](http://princehouse.org/mica/doc/org/princehouse/mica/lib/abstractions/MergeCorrelated.html) - Correlated merge operator for protocol composition
* [MergeIndependent](http://princehouse.org/mica/doc/org/princehouse/mica/lib/abstractions/MergeIndependent.html) - Independent merge operator for protocol composition
* [Overlay](http://princehouse.org/mica/doc/org/princehouse/mica/lib/abstractions/Overlay.html) - "Smart view" object used to delegate views to other protocol layers
* [TestHarness](http://princehouse.org/mica/doc/org/princehouse/mica/util/harness/TestHarness.html) - Launch a simulation of one or many MiCA nodes for testing, either in a simulated network or on a local machine using many protocol instances communicating with TCP/IP in the same JVM.
* [MicaOptions](https://github.com/mica-gossip/MiCA/blob/master/src/main/java/org/princehouse/mica/base/model/MicaOptions.java) - Command line options for TestHarness specify number of nodes, network topology, etc.
* [Launcher](http://princehouse.org/mica/doc/org/princehouse/mica/util/Launcher.html) - Launch a single MiCA node from the command line.

