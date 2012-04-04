By default, every MiCA runtime generates a log file in the **mica_log** directory within the current working directory.  Every line in a log file is automatically-generated JSON, which can be easily read from most languages if you want to do any scripted analysis of the logs.  Each log line represents one event, with a **timestamp**, an **address** of the originating runtime, and an **event_type** field. 

Timestamps are created by the local clock.  Clocks may not be synchronized, so by themselves timestamps are not a reliable way to order events from different nodes.  Timestamps are in milliseconds since the local runtime began.

There are three standard event types that are automatically written to the logs: 

* **state** 

State events contain an "event" field which is a JSON-serialized version of the protocol instance.  State events are written as the first line of the log (to show initial state), and after each gossip update.  You can track the modification of protocol instances by watching the state events evolve over time. Example:

{"timestamp":1,"address":"localhost/127.0.0.1:8000","event_type":"state","event":{"overlay":{"view":[{},{},{},{}]},"sendQueues":{},"received":[],"name":"broadcast-0"}}

* **select**

Shows which node was chosen to gossip with.  The **event** field is either an address or null. Example:

{"timestamp":1220,"address":"localhost/127.0.0.1:8000","event_type":"select","event":"localhost/127.0.0.1:8021"}

* **rate**

Shows the rate of gossip (i.e., number of gossips per round for this instance).  By default, this will always be 1.0, unless you explicitly override it. Example:

{"timestamp":196,"address":"localhost/127.0.0.1:8000","event_type":"rate","event":1.0}

You can put customized event types into the log with the logJson method.  Usage:
* logJson(String event_type, Object event);

The event object will be automatically serialized to JSON. At its simplest, event can simply be used to write a string into the log. This is much cleaner than printing to the console, since each instance has its own log.  Examples:

* * logJson("user-exception", "An exception occurred");
* * logJson("message-received", message);
* * logJson("custom-event", customEventObject);
