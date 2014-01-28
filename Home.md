Welcome to the MiCA wiki.

# Example Composite Protocol
* Leader election protocol: [MinAddressLeaderElection.java](https://github.com/lprincehouse/MiCA/blob/master/src/org/princehouse/mica/lib/MinAddressLeaderElection.java)
* Spanning tree overlay protocol: [SpanningTreeOverlay.java](https://github.com/lprincehouse/MiCA/blob/master/src/org/princehouse/mica/lib/SpanningTreeOverlay.java)
* Tree node-counting protocol: [TreeCountNodes.java](https://github.com/lprincehouse/MiCA/blob/master/src/org/princehouse/mica/example/TreeCountNodes.java)
* Tree node-labeling layer: [TreeLabelNodes.java](https://github.com/lprincehouse/MiCA/blob/master/src/org/princehouse/mica/example/TreeLabelNodes.java)
* Putting it all together: Merging and running a simulation of the composite protocol. [ExampleCompositeProtocolTest.java](https://github.com/lprincehouse/MiCA/blob/master/src/org/princehouse/mica/test/ExampleCompositeProtocolTest.java)

# Important Library Classes Javadocs (documentation is in the comments)
* [BaseProtocol]() - Base class for protocols
* [Distribution]() - Used for representing views. Probability-weighted collection of objects.
* [MergeCorrelated]() - Correlated merge operator for protocol composition
* [MergeIndependent]() - Independent merge operator for protocol composition
* [Overlay]() - "Smart view" object used to delegate views to other protocol layers
* [TestHarness]() - Launch a simulation of one or many MiCA nodes for testing, either in a simulated network or on a local machine using many protocol instances communicating with TCP/IP in the same JVM.
* [MicaOptions]() - Command line options for TestHarness specify number of nodes, network topology, etc.
* [Launcher]() - Launch a single MiCA node from the command line.

# Tutorials and Reference
* [Installing MiCA](http://lonnie.princehouse.org/mica/)
* [Debugging and logging HOWTO](wiki/Logging) and collecting debug information