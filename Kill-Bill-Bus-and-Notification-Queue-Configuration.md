# Bus Events

## Overview

The notification across Kill Bill core services rely on a proprietary [bus event](http://killbill.io/blog/persistent-bus-in-kill-bill/). There are actually 2 buses, the **main** bus which is used by core services and an **external** bus which is used by plugins. The main reason for having 2 buses is that the main bus is critical for internal operations to work, and so we want to prevent plugin code that could interact with 3rd party system to block on long operations and impact the rest of the system.

There are 2 sets of two tables to manage those bus events:
* For the **main** bus, a `bus_events` and a `bus_events_history` table
* For the **external** bus, a `bus_ext_events` and a `bus_ext_events_history` table

Events are moved from the bus_events to the bus_events_history as they are processed. That allows to keep a history of what happened in the system and avoid to have the bus_events to grow too much. The bus_events_history is only there for debugging but is never used by the system.


## Bus Event Modes

The bus event can be run in multiple modes (`instanceName` below is either `main` or `external`):
* **Polling mode** is the default; The bus will poll the database for new available entries and dispatch them to one of the node. In addition, if the `org.killbill.persistent.bus.instanceName.sticky` property is specified, the dispatching occurs on the same node where the entry was posted.
* **BlockingQueue mode** can be turned on by setting the property `org.killbill.persistent.bus.instanceName.useInflightQ` to true. In that mode the property `org.killbill.persistent.bus.instanceName.sticky` must be set to true. The bus now behaves as a blocking queue where entries are dispatched as soon as they have been committed to disk. This is a much more efficient mechanism both in terms of latency (because entries are picked right away) and throughput (because there is no time for entries to accumulate).

## Deployment

In a cloud environment, where nodes are more prone to appear and disappear, the following choices are available:

1. Use the **Polling mode**, that is, the default configuration (polling mode and non sticky)
2. Use the sticky property, either by still relying on **Polling mode** or leveraging the **BlockingQueue mode**. In that scenario, you need to be cautious of Kill Bill instances restarting on different a different node:

* Each instance can be started with a specific system property `org.killbill.queue.creator.name=<MY_VIRTUAL_INSTANCE_NAME>`, which overrides the `creating_owner` value string associated with each entry which defaults to the hostname of the machine. When using that property, an instance that restarts on a different node but with the same property will continue processing the same entries.

* Or, alternatively if failover don't occur too often, run a query to update rows associated with the instance that failed over so they get picked by an other node. Note that event are never lost because they are persistent, but in that case, they may linger until updated. The query to update the rows is the following (only showed for bus_events table, but similar query needs to happen for bus_events_history):

```
update bus_events set creating_owner='MY_NEW_NODE_HOSTNAME', processing_available_date=NULL, processing_state = 'AVAILABLE', processing_owner=NULL where creating_owner='MY_INSTANCE_NAME_THAT_FAILED';
```

## Configuration

The following [properties](https://github.com/killbill/killbill-commons/blob/master/queue/src/main/java/org/killbill/bus/api/PersistentBusConfig.java) can be used to modify the behavior of the bus_event:

* Property 'org.killbill.persistent.bus.${instanceName}.sticky': Whether a node should only pick entries it inserted (Default: false)
* Property 'org.killbill.persistent.bus.${instanceName}.max.failure.retry': Number of retries for a given event when an exception occurs (Default: 3)
* Property 'org.killbill.persistent.bus.${instanceName}.claimed': Number of bus events to fetch from the database at once (Default: 5)
* Property 'org.killbill.persistent.bus.${instanceName}.claim.time': Time after which the event may be picked again if the dispatch did not complete (Default: 5m)
* Property 'org.killbill.persistent.bus.${instanceName}.nbThreads': Number of threads to use (Default: 3)
* Property 'org.killbill.persistent.bus.${instanceName}.useInflightQ': Whether to use the inflight queue, that is the BlockingQueue mode (Default: false)

Only Valid in Polling mode:
* Property 'org.killbill.persistent.bus.${instanceName}.sleep': Time in milliseconds to sleep between runs  (Default: 3000)

Only Valid in BlockingQueue mode:
* Property 'org.killbill.persistent.bus.${instanceName}.queue.capacity': Description: Size of the inflight queue (Default: 3000)
* Property 'org.killbill.persistent.bus.${instanceName}.inflight.claimed': Number of bus events to dispatch from the inflightQ at once (Default: 5)

# Future Notifications

## Overview

In addition to the bus events, which are dispatched immediately, Kill Bill also manages future notifications. The mechanism is very similar to the **Polling mode**, but the main difference is that those notifications are dispatched when the `effective_date` of the notification has been reached.

There future notifications also rely on two tables: The `notifications` and `notifications_history`, and the mechanism to move processed entries is similar to what we described for the bus event.

## Configuration

The [properties](https://github.com/killbill/killbill-commons/blob/master/queue/src/main/java/org/killbill/notificationq/api/NotificationQueueConfig.java) are very similar to the one described for the bus. Their root prefix is 'org.killbill.notificationq.main.*'.