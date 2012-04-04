By default, every MiCA runtime generates a log file in the **mica_log** directory within the current working directory.  Every line in a log file is automatically-generated JSON, which can be easily read from most languages if you want to do any scripted analysis of the logs.  Each log line represents one event, with a **timestamp**, an **address** of the originating runtime, and an **event_type** field. 

There are three standard event types that are automatically written to the logs: 
* **state** 
State events contain an "event" field which is a JSON-serialized version of the protocol instance.  State events are written as the first line of the log (to show initial state), and after each gossip update.  You can track the modification of protocol instances by watching the state events evolve over time.
* * {"timestamp":1,"address":"localhost/127.0.0.1:8000","event_type":"state","event":{"overlay":{"view":[{},{},{},{}]},"sendQueues":{},"received":[],"name":"broadcast-0"}}
* **select**
Shows which node was chosen to gossip with.  The **event** field is either an address or null.
{"timestamp":1220,"address":"localhost/127.0.0.1:8000","event_type":"select","event":"localhost/127.0.0.1:8021"}
* **rate**
Shows the rate of gossip (i.e., number of gossips per round for this instance).  By default, this will always be 1.0, unless you explicitly override it.
{"timestamp":196,"address":"localhost/127.0.0.1:8000","event_type":"rate","event":1.0}


The logJson function can be used within the update or select functions to 