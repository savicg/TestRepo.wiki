<!----- Conversion time: 5.17 seconds.


Using this Markdown file:

1. Cut and paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β17
* Fri Jan 17 2020 03:02:01 GMT-0800 (PST)
* Source doc: https://docs.google.com/open?id=1VjdTGDyQJCWmlG2WA33Z-67Fp1cm8YXLfKknTKab17Y

ERROR:
undefined internal link to this URL: "#heading=h.20j3xcs6f9pp".link text: Caching
?Did you generate a TOC?

* This document has images: check for >>>>>  gd2md-html alert:  inline image link in generated source and store images to your server.

WARNING:
You have 14 H1 headings. You may want to use the "H1 -> H2" option to demote all headings by one level.

----->


<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 1; WARNINGs: 1; ALERTS: 3.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p><a href="#gdcalert1">alert1</a>
<a href="#gdcalert2">alert2</a>
<a href="#gdcalert3">alert3</a>

<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>



# Knowledge Blocks


[TOC]


→▲▼

{lev:0, part-of:’system architecture’}


# Key System Characteristics {#key-system-characteristics}

{sem: ’comp-of’}

List of system key characteristics that significantly influences system design is:



*   Scalability (Elasticity)
*   Failure resilience (Availability, Reliability)
*   Performance
*   Best practices

{lev:0, part-of:’key system characteristics’}


## Scalability {#scalability}

{sem:def}

Scalability is the capability of a system to grow and manage increased demand (data amount or processing power).

{sem:exampl}

Exit festival: 9k tickets in first 1h (average 2.5 ticket/s or 1.5k req/s; peak 20 ticket/s or 12k req/s)

{sem:exampl}

Online shop traffic example that has to be ‘Black Friday Ready’

{sem:exampl}

The film ‘Toy Story’ = 3 h/frame -> Entire movie = 36 year / computer

{sem:why}

Scaling can be performed for two reasons:



*   Failure
*   Performance

**_Scaling for failure_** allows us to have one application instance take over in case of a failure of another instance.

**_Scaling for performance_** allows us to split the workload over several machines in case of an increased load.

{sem:war}

Why is scalability so hard? Two main reasons:



*   It cannot be an after-thought. System has to be designed well initially
*   It must handle heterogeneity that occurs throughout time (new hardware and software with different protocols, hardware capacities and architecture styles)

{sem:types}

Scaling can be achieved by adding hardware resources in two ways:



*   Vertical (scale out / scale in)
*   Horizontal (scale up / scale down)

**_Vertical scaling_** means that we use hardware with more power, in order to be able to have higher load, on a single instance. Vertical scaling does not give failure tolerance, if the instance is down, there is no other instance to take over. Usually involves downtime and hardware constraints (e.g. up to 256MB RAM per server).

{level: 2, sem:rem}

More hardware capacities bring costs that grows faster than linearly and hardware utilization decreases, making inefficiency twofold.

**_Horizontal scaling_** means that we use more smaller instances and split the load between them. This way of scaling also gives us failure tolerance.Easy to do it dynamically.

For horizontal scaling, we use **_load balancers_, **in front of our instances, in order to evenly distribute the load by an algorithm.

{level: 2, sem:war}

Load balancer can be a single point of failure, just the same as database instance shared among micro services.

{sem:rem}

The system has a **performance problem** if it is slow for a single user.

The system has a **scalability problem** if it is fast for a single user, but slow for multiple users.

{sem:expl}

**Elasticity has almost the same meaning as scalability -** it is the degree to which a system is able to adapt to workload changes by provisioning and de-provisioning resources in an autonomic manner, such that at each point in time the available resources match the current demand as closely as possible.

{lev:0, part-of:’key system characteristics’}


## Failure resilience: Availability and Reliability {#failure-resilience-availability-and-reliability}

{sem:def}

Availability is the time a system remains operational, and reliability is the probability that a system will fail in a given period.

{sem:exampl}

In August 2013, Amazon went down for 15 minutes (both web and mobile services), and ended up losing over $66000 per minute. 

{sem:types}

There are two types of downtimes:



*   scheduled and 
*   unscheduled. 

Ideal case: 24/7 availability

Hard but possible to achieve: ‘five 9s’ (99.999 percent) availability

{sem:rem}

Basic principle to achieve high failure resilience is remove system components that are single point of failure.

{sem:caus}

Availability / Reliability ▲ → system outage ▼ → cost ▲▲

{sem:caus}

System components ▲ → complexity ▲ → availability / reliability ▼ 

{sem:warn}

A decision must be made on whether the extra uptime is truly worth the amount of money that has to go into it. It must be clear how damaging potential downtimes can be for the company and how important system services are in running a business. This is important also for planning scheduled outages.

{sem:expl}

How to achieve it:



*   Multiple application servers (processing reliability)
*   Data distribution and recovery strategy (storage reliability)
*   Load balancing (processing and storage distribution)
*   Establishing issue detection and automated issue recovery mechanisms

{sem:rem}

In order to determine overall system availability, it is important to know all its external systems availabilities

{lev:0, part-of:’key system characteristics’}


## Performance {#performance}

{sem:def}

Performance shows the response of the system to perform certain actions for a certain period.

{sem:expl}

There are two ways to measure performance:



*   Latency / response time / execution time: the time required to perform some action or to produce some result, usually in milliseconds or seconds,
*   Throughput / Channel capacity / bandwidth: the number of such actions executed or results produced per unit of time; it exploits parallelism; usually request/sec, Mbps, Iops

{sem:exampl}

Consider data transfer performance. Sending set of physical hard disks by DHL to another city might have a much better throughput than network transfer but much worse latency

{sem:exampl}

Consider transportation of people 10 miles

Car: capacity = 5, speed = 60 miles/hour

Bus: capacity = 60, speed = 20 miles/hour

Latency: Car is 3 times faster than bus (car = 10 min, bus = 30 min)

Throughput: Bus is 4 times faster than car (car = 15 PPH (count return trip), bus = 60 PPH)

{sem:rem}

Short latency is especially important in online services type of system and high throughput is important in batch processing systems.

{lev:0, part-of:’key system characteristics’}


## Best practices {#best-practices}

{sem:def}

Besides scalability, reliability and performance,there is a lot of other characteristics that are important in system design making resulting system better. 

Here is a list of those that has to be taken into consideration:



*   Security
*   Maintainability (extensibility, documentation)
*   Set of proven best practices for particular tech stack.



{lev:0, part-of:’system architecture’}

Typical Enterprise System Architecture

{sem:comp-of, source-link: ‘[https://github.com/donnemartin/system-design-primer#design-a-system-that-scales-to-millions-of-users-on-aws](https://github.com/donnemartin/system-design-primer#design-a-system-that-scales-to-millions-of-users-on-aws)’, source-author: ‘Donne Martin’}

Every scalable enterprise architecture share a good portion of common types of elements and patterns that are shown in the diagram. Understanding them is important to be able to make good architectural decision in case of building new scalable system.

{sem:expl}

Every system architecture is composed of premade components and parts that are custom made to fit everything is one working environment. Good selection of premade components and their integration becomes extremely important skill. The better premade tools we choose, less custom effort is required which is the most expensive part.



{lev:0, part-of:’system architecture’}


# Architectural styles {#architectural-styles}

{sem:why}

There are different architectural styles depending on type of applied architectural structural principles or different ways how to and when to process data.

{sem:types}

Structural styles:



*   Monolith
*   Microservices
*   Modular monolith

{sem:types, source-link: ‘[https://learning.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/](https://learning.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/)’, source-author: ‘Martin Kleppmann’}

Styles that address different place where complexity and bottleneck is:



*   Data-intensive systems \
Data is primary challenge - quantity, complexity, speed, e.g. real time business reporting
*   Compute-intensive systems \
CPU cycles are bottleneck, not so frequent problem, e.g. Neural Networks

{sem:types}

Processing styles:



*   OLTP / service / online system
*   Batch processing system / offline systems
*   Stream processing system / near-real-time systems

{sem:comp, source-link: ‘[https://learning.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/ch03.html#sec_storage_dwh](https://learning.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/ch03.html#sec_storage_dwh)’, source-author: ‘Martin Kleppmann’, source-details: ‘Read entire section >transaction processing or analytics<’}



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Knowledge-Blocks0.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Knowledge-Blocks0.png "image_tooltip")


{part-of:’architectural styles’}


## Processing Styles {#processing-styles}

{part-of:’processing styles’}


### OLTP / service / online system {#oltp-service-online-system}

{sem:def, source-link: ‘[https://learning.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/ch10.html#ch_batch](https://learning.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/ch10.html#ch_batch)’, source-author: ‘Martin Kleppmann’}

A service waits for a request or instruction from a client to arrive. When one is received, the service tries to handle it as quickly as possible and sends a response back. Response time is usually the primary measure of performance of a service, and availability is often very important (if the client can’t reach the service, the user will probably get an error message).

{part-of:’architectural styles’}


### Batch processing system / offline systems {#batch-processing-system-offline-systems}

{sem:def, source-link: ‘[https://learning.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/ch10.html#ch_batch](https://learning.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/ch10.html#ch_batch)’, source-author: ‘Martin Kleppmann’, source-details: ‘Read entire section >Batch processing<’}

A batch processing system takes a large amount of input data, runs a job to process

it, and produces some output data. Jobs often take a while (from a few minutes to several days), so there normally isn’t a user waiting for the job to finish. Instead, batch jobs are often scheduled to run periodically (for example, once a day). The primary performance measure of a batch job is usually throughput (the time it takes to crunch through an input dataset of a certain size). We discuss batch processing in this chapter.

{part-of:’architectural styles’}


### Stream processing system / near-real-time systems  {#stream-processing-system-near-real-time-systems}

{sem:def, source-link: ‘[https://learning.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/ch10.html#ch_batch](https://learning.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/ch10.html#ch_batch)’, source-author: ‘Martin Kleppmann’}

Stream processing is somewhere between online and offline/batch processing (so it is sometimes called near-real-time or nearline processing). Like a batch processing system, a stream processor consumes inputs and produces outputs (rather than responding to requests). However, a stream job operates on events shortly after they happen, whereas a batch job operates on a fixed set of input data. This difference allows stream processing systems to have lower latency than the equivalent batch systems. As stream processing builds upon batch processing.


### Event driven architecture {#event-driven-architecture}


#### Domain events {#domain-events}


#### Event stream processing {#event-stream-processing}


#### Event sourcing {#event-sourcing}


#### SQRS {#sqrs}


#### Message broker and message queue (Messaging: Request-Reply, Point-to-Point, Publish-Subscribe, Fire-and-forget) {#message-broker-and-message-queue-messaging-request-reply-point-to-point-publish-subscribe-fire-and-forget}


#### Enterprise service bus {#enterprise-service-bus}


#### Actor model {#actor-model}


## Structural styles {#structural-styles}


### Monolith {#monolith}


### Microservices {#microservices}


#### Distributed transactions {#distributed-transactions}


### Modular monolith {#modular-monolith}


# Cloud {#cloud}


# Data Storage {#data-storage}

Two kinds of storage: RDBMS and NoSql.

RDBMS when we need transaction isolation, data has clear schema and it is not big data.

Else NoSQL.

NoSql:



*   Key-value stores - a pair of key(attribute) and its value; 
    *   Popular implementations: Redis, Riak, Amazon DynamoDB, Memcached, Microsoft Cosmos DB
    *   Use cases: store user preferences or session data, billion of rows TB in size 
*   Wide-Column stores - Instead of ‘tables,’ in columnar databases we have column families, which are containers for rows. Unlike relational databases, we don’t need to know all the columns up front and each row doesn’t have to have the same number of columns.
    *   Popular implementations: Cassandra, Microsoft Cosmos DB, HBase
    *   Use cases: heavy write requests like blogging platforms, billion of rows TB in size 
    *   Warning: Don’t mix wide-column stores with [column oriented databases](https://en.wikipedia.org/wiki/Column-oriented_DBMS)
*   Document-based databases - pair each key with a complex data structure known as a document. Documents can contain many different key-value pairs, or key-array pairs, or even nested documents; different records may have different columns; Document stores often use internal notations, which can be processed directly in applications, mostly JSON - this require client-side processing of the structures, which has the disadvantage that the features offered by document stores (such as secondary indexes) 
    *   Popular implementations: MongoDB, Amazon DynamoDB, Microsoft Azure Cosmos DB
    *   Use cases: e-commerce and blogging platforms
*   Graph databases - store information about various types of networks. It uses edges and nodes to represent and store data
    *   Popular implementations: Neo4J, Microsoft Cosmos DB
    *   Use cases: social network, fraud detection
*   Search engines
    *   Popular implementations: Elasticsearch
    *   Use cases: complex search expressions, full text search, stemming

NoSql use cases:



*   Big data, billion of rows TB in size 
*   Not fully structured data, each record/row can has different shape and can be changed adding columns when needed
*   Not required transactions, sacrifice ACID compliance for performance and scalability.
*   High ready/write performance where horizontal scalability is easy


## Caching {#caching}

Caching can be performed for two reasons:



*   Performance
*   Resilience

**_Caching for performance _**is the common technique for performance optimization. We store the result of an operation, in order to improve the response time for subsequent requests for the same operation.

**_Caching for resilience_** is used to provide a safety net in case of a downstream service failure. The client can decide to serve data from its cache, in such situation. This data is potentially stale. We could also use a reverse proxy, to serve stale data. For some cases is better to be available, and with stale data, than to be unavailable and not return any result at all.

Caching can be implemented on:



*   Client side
*   Server side
*   Proxy

In **_client side caching, _**the client stores the cached result. The client gets to decide when it should retrieve a fresh copy. The downstream service should provide hints to help the client understand what to do with the response, so it knows when and if to make a new request. Client-side caching can help reduce network calls drastically, and can be a fast way of reducing load on a downstream service. The client is in charge of the caching behavior, and if you want to make changes to how caching is done, rolling out changes to a number of consumers could be difficult. Invalidation of stale data can also be tricky. HTTP’s `cache-control` can be used very efficiently to control the state of cache on clients.

With **_server-side caching_**, the server handles caching responsibility, making use of a system like _Redis_ or _Memcached. _For simple cases, an in-memory cache can be used as well. With a cache near or inside a service boundary, it can be easier to reason about things like invalidation of data, or track and optimize cache hits. In a situation where there are multiple types of clients, a server-side cache could be the fastest way to improve performance.

With **_proxy caching_**, a proxy is placed between the client and the server. A great example of this is using a reverse proxy or content delivery network (CDN). If the proxy is designed to cache generic traffic, it can also cache more than one service; a common example is a reverse proxy like _Squid_ or _Varnish_, which can cache any HTTP traffic. Having a proxy between the client and server does introduce additional network hops, but, most of the time, the performance optimizations resulting from the caching itself outweigh any additional network costs.

**_Caching writes_** is useful when there are bursts of writes, or when there is a good chance that the same data will be written multiple times. With write-behind cache, data can be written to a local cache, and at some later point it will be flushed to a downstream source, probably the canonical source of data. When used to buffer and potentially batch writes, write-behind caches can be a useful further performance optimization. With a write-behind cache, if the buffered writes are suitably persistent, even if the downstream service is unavailable we could queue up the writes and send them through when it is available again.


# 


# Data distribution & database clustering {#data-distribution-&-database-clustering}


        Make distinction between the availability of the storage service and reliability / durability of the storage data. If we backup our data frequently, and the database goes down, we will have our data safely store, and nothing will be lost, but the data will not be accessible. 

There are two common ways data is distributed across multiple nodes: 



*   Replication and 
*   partitioning. 

They frequently goes together and brings different benefits.

To improve read performance we can use:



*   Read replicas
*   Caching

**_Read replicas_** are special instances of our database, which have copies of data from the primary instance. After the data is written to the primary instance, it is replicated to read replicas. Writing of data can be forwarded to the primary instance, but reads are evenly distributed to all read replicas. This kind of setup has a characteristic of eventual consistency. This characteristic gives a period of time when our system is reading stale data, between the data write moment and the moment when replication occurs.

**_Caching _**provides further improvements when reading data. It is easier to configure caching in the system than read replicas, so it is recommended to first try to improve performance by caching configuration, and only then try read replicas.


## Infrastructure {#infrastructure}


### DNS {#dns}


### Proxy server {#proxy-server}


### Load balancing {#load-balancing}


## Replication {#replication}

Replication means keeping a copy of the same data on multiple machines that are connected via a network.

There are several reasons why you might want to replicate data:



*   To keep data geographically close to your users (and thus reduce latency)
*   To allow the system to continue working even if some of its parts have failed (and thus increase availability)
*   To scale out the number of machines that can serve read queries (and thus increase read throughput)

If data is too big and cannot be stored on one machine, partitioning is applied.

Replication complexity lies in case when data is changed and different way how to synchronise it: sync/async, error handling, leader existence, consistency acceptability.

Data Replication 	→ Data Availability / Reliability ▲

			→ Latency ▼

			→ Read Throughput ▲ 


        → Error Resilience ▲ 


        → Cost ▲


## Partitioning / Sharding {#partitioning-sharding}

Splitting a big database into smaller subsets called partitions so that different partitions

can be assigned to different nodes (also known as shards).

Naming:

Partitioning 

= 

Sharding (MongoDB, Elasticsearch, SolrCloud) 

= 

region (HBase) 

= 

tablet (Bigtable)

 = 

vnode (Cassandra, Riak)

 = 

vBucket (Couchbase)

Usually each piece of data belongs to one partition that acts as little separate of its own database.

A node can have more partitiones. Partitioning can be done by partitioning ordered key range or hash partitioning.

**_Partitioning _**is a technique where data is logically split into several distinct, independent parts. Partitioning is done by applying the common criteria on the primary key, and assigning a partition based on this criteria. There are



*   **_Horizontal partitioning_**, which involves putting different rows into different tables. Horizontal partitioning with automatic partition assignment is the same as sharding.
*   **_Vertical partitioning_**, which involves creating tables with fewer columns and using additional tables to store the remaining columns 

Sharding improves writing performance, but makes querying data more difficult and does not improve data resiliency. 

Partitioning ▲ 	→ scalability ▲ 


        → complexity ▲▲


        Replication and Partitioning is much better supported in NoSql than RDBMS. Cassandra is performing data replication and partitioning by design.


## System of record vs derived data system {#system-of-record-vs-derived-data-system}

On a high level, systems that store and process data can be grouped into two broad

Categories:



*   **Systems of record** \
A system of record, also known as source of truth, holds the authoritative version of your data. When new data comes in, e.g., as user input, it is first written here.  \
Each fact is represented exactly once (the representation is typically normalized). If there is any discrepancy between another system and the system of record, then the value in the system of record is (by definition) the correct one.
*   **Derived data systems ** \
Data in a derived system is the result of taking some existing data from another system and transforming or processing it in some way. If you lose derived data, you can recreate it from the original source.  \
A classic example is a cache: data can be served from the cache if present, but if the cache doesn’t contain what you need, you can fall back to the underlying database. Denormalized values, indexes, and materialized views also fall into this category. In recommendation systems, predictive summary data is often derived from usage logs. \
Technically speaking, derived data is redundant, in the sense that it duplicates existing information. However, it is often essential for getting good performance on read queries. It is commonly denormalized. You can derive several different datasets from a single source, enabling you to look at the data from different “points of view.”


## App/Services Integration Options {#app-services-integration-options}

Enterprise integration is the task of making separate applications work together to produce a

unified set of functionality. Some applications may be custom developed in-house while others

are bought from third-party vendors. The applications probably run on multiple computers,

which may represent multiple platforms, and may be geographically dispersed.

Application integration options:



*   **File Transfer** — Have each application produce files of shared data for others to consume, and consume files that others have produced. Files are a universal storage mechanism, available from any enterprise language.
*   **Shared Database** — Have the applications store the data they wish to share in a common database.
*   **Remote Procedure Invocation** — Have each application expose some of its procedures so that they can be invoked remotely, and have applications invoke those to run behavior and exchange data.
*   **Messaging** — Have each application connect to a common messaging system, and exchange data and invoke behavior using messages.


## API synchronicity style  {#api-synchronicity-style}

Communication between services can be:



*   Synchronous
*   Asynchronous

With **_synchronous_** communication, a call is made to a remote server, which blocks until the operation completes. Synchronous communication can be easier to reason about. We know when things have completed successfully or not. Synchronous communication matches the _request/response_ communication style, where a client sends a request, and waits for the response.

With **_asynchronous_** communication, the caller returns immediately, and is later informed about the result of the operation. It is useful for long-running jobs, where keeping a connection open for a long period of time between the client and server is impractical. It also works very well when low latency is needed, where blocking a call while waiting for the result can slow things down. Asynchronous communication matches the _event-based_ communication style. A message is sent, carrying information about a specific event, and all listening parties are handling the event appropriately, if they are supposed to handle it. Asynchronous communication can be achieved also with request/response communication style, with the usage of callbacks.


## API communication styles {#api-communication-styles}

Depending on the decision on how do we want to have business flow implemented, we can decide on usage of one of the following communication styles:



*   Remote Procedure Call (RPC)
*   Representational State Transfer (REST)
*   Event based


### Remote Procedure Calls (RPC) {#remote-procedure-calls-rpc}

**_Remote procedure call_** refers to the technique of making a local call and having it execute on a remote service somewhere. RPC implementations that allow you to generate client and server stubs help you get started very fast. One of the main selling points of RPC is its ease of use. Invoking remote services and having it implemented through a local method call makes a big benefit of RPC. 

Drawback of RPC is that once implemented, usually, it couples the code base to a specific technology. Even though method calls for remote procedures feel like a local call, it is not, so there may be a hidden performance bottleneck (serialization and network calls). Another drawback of RPC is that it leads to a tight server/client coupling, and every change on the server has to be propagated to all clients. 


### Representational State Transfer (REST) {#representational-state-transfer-rest}

**_REpresentational State Transfer (REST)_** is an architectural style inspired by the Web. The server creates different representations of a resource on request. How a resource is shown externally is completely decoupled from how it is stored internally. The REST architectural style describes that actions should behave the same way on all resources, and the HTTP specification defines a set of methods that go along well with this requirement. HTTP also brings a large ecosystem of supporting tools and technology. There are many tools to easen working with systems who have their APIs exposed via REST, such as HTTP caching proxies like _Varnish_ and load balancers like _mod_proxy_, many monitoring tools already have lots of support for HTTP out of the box. These tools allow handling of large volumes of HTTP traffic and route them smartly, in a fairly transparent way. Also, with the use of client certificates, a layer of security can be added to REST.

REST over HTTP payloads can be quite compact because of support to alternative formats like JSON or even binary, but still it is not as compact as some RPC implementations which use binary protocols. The overhead of HTTP for each request may also be a concern for low-latency requirements. HTTP, while it can be suited well to large volumes of traffic, isn’t great for low-latency communications when compared to alternative protocols that are built on top of Transmission Control Protocol (TCP) or other networking technology.

For server-to-server communications, if extremely low latency or small message size is important, HTTP communications in general may not be a good idea. Choosing an underlying protocol, such as User Datagram Protocol (UDP), may help achieve the performance that is needed.


### Event Based Mechanisms {#event-based-mechanisms}

There are two main parts that need to be considered here: a way for microservices to emit events, and a way for consumers to find out those events have happened. Message brokers like _RabbitMQ_ try to handle both problems. 

Producers use an API to publish an event to the broker. The broker handles subscriptions, allowing consumers to be informed when an event arrives. These brokers can even handle the state of consumers. These systems are normally designed to be scalable and resilient, but in return, it can add complexity to the development process, because it is yet another system needed to run. Additional machines and expertise may also be required to keep this infrastructure up and running.

A general recommendation is that the middleware, queues used to propagate events between services, should be kept as dumb as possible, and business logic should be pushed in services.

Event-driven architectures seem to lead to significantly more decoupled, scalable systems. However, these programming styles do lead to an increase in complexity. This isn’t just the complexity required to manage publishing and subscribing to messages, but there are other problems.

For example, when considering long-running async request/response, it needs to be considered what to do when the response comes back. Does it come back to the same node that initiated the request? If so, what if that node is down? If not, does the information need to be stored somewhere so that the system can react accordingly?

In event based systems, with many services exchanging events, it is critical to have good monitoring, so that it is clear in which stage of processing a certain task is. It is also important to be able to track, and replay, failed messages. 


# Monitoring {#monitoring}


## Server metrics {#server-metrics}

**_Monitoring_** is collecting data from the system which helps us observing the system behavior and reacting if anything unusual happens. 

Monitoring can be performed for two reasons:



*   System health 
*   Capacity planning

By monitoring **_system health_**, we can react if anything unexpected occurs. Alarms and thresholds on core system metrics should be set, so that there is an automatic warning if there is suspicious activity.

We can use the metrics of our systems load/free capacity for **_capacity planning_**. When we monitor our system metrics, we can understand our usage patterns, and then we can make sure we have just enough infrastructure to serve our needs. The smarter we are in tracking our trends and knowing what to do with them, the more cost effective and responsive our systems can be. 

With distributed systems, we can monitor:



*   Single service, single server
*   Single service, multiple servers
*   Multiple services, multiple servers

When there is a **_single service, running on a single server_**, the things to monitor are:



*   **_Host-level metrics: CPU and memory_** - one should know thresholds for healthy service in order to be able to trigger a warning when things go off
*   **_Logs _**- logs should have all errors logged, so that it can be traced, if users report strange behavior. On a single server, it is OK if logs are local.
*   **_Application metrics_** - response times, number of errors

Horizontally scaling a service requires **_monitoring single service over multiple servers_**. It is important to track the same data as when the service is running on a single server. It should be possible to see the data aggregated across all hosts, as well as individual hosts. These metrics should be aggregated up, and still keep the original data to be able to drill down for individual hosts. Introduction of load balancer eases the tracking of response times, since it can take over tracking this metric. Also, it is needed to define the thresholds for healthy nodes at the load balancer, so that it can remove the critical ones. It is important to also keep track of the health of load balancer, so that there is a warning if it starts failing.


## Service metrics {#service-metrics}

Minimum that the service should have exposed is:



*   Response times
*   Error rates

Apart from monitoring the above, it is good to monitor user behavior, in order to determine which features are more and which ones are less used. That way the development can be focused on more used features, and the ones which are not being used can be removed. 


## Multi-service metrics {#multi-service-metrics}


### Correlation IDs {#correlation-ids}

With a large number of services interacting to provide any given end-user capability, a single initiating call can end up generating multiple more downstream service calls. It is needed is to see errors in the wider context of the initiating call and to trace the call chain upstream, just like a stack trace. For that purpose, it is good to use **_correlation IDs_**, which are passed along subsequent calls, making it possible to identify the chain of calls, starting from the initial, all the way up until the last one.

It is needed to ensure that each service knows to pass on the correlation ID. It is necessary to enforce standardization across the system,  but once it is done, it is possible to create tooling to track all sorts of interactions. Such tooling can be useful in tracking down event storms, odd corner cases, or even identifying especially costly transactions, as it is possible to view the whole cascade of calls.


### Cascade {#cascade}

When there are multiple services in the system, it is important to make sure that one service reports if it cannot access any of the services it invokes. Monitoring the integration points between systems is key. Each service instance should track and expose the health of its downstream dependencies, from the database to other collaborating services. It is critical to monitor response times of downstream services and detect errors, if any occur.


## Business Flow Coordination {#business-flow-coordination}

Business flow can be implemented by using:



*   Orchestration
*   Choreography

With **_orchestration_**, there is one central service which coordinates other services. The downside to this approach is that the coordinating service can become too much of a central governing authority. It can become a hub in the middle of a web, and a central point where logic starts to live. This approach can lead to a situation where all of the complexity lies in a single service, and all other services are overly simplified. Changes to such a system can be difficult, since most of the logic is in a single place. Monitoring the system, tracking business process, is usually much simpler than with choreography. 

With **_choreography_**, each service knows its job and based on event’s messages it receives, it determines its behavior. In this approach, a service emits an event, and if a service needs to react on it, it subscribes for receiving that event. This approach leads to a decoupled architecture, where each service contains business logic specific for itself. It is easier to change services in such system. The downside of this approach is that it’s business logic is implicit, and it might be difficult to follow the flow. Monitoring the business flow is difficult, since the logic is distributed among other services. Also, instead of monitoring one service, it is needed to monitor many of them, and be able to show the aggregated results, but also have the ability to drill down into each one of them.


# Security {#security}


## Authentication and Authorization {#authentication-and-authorization}

In the context of security, **_authentication_** is the process by which we confirm that a party is who it says it is. Generally, when talking abstractly about who or what is being authenticated, that party is referred to as the _principal_. **_Authorization_** is the mechanism which maps from a principal to the action it is being allowed to do.

For single, monolithic applications, it is common for the application itself to handle authentication and authorization. When it comes to distributed systems, it is needed to think of more advanced schemes. The aim is to have a single identity that is authenticated only once.


### Single Sign-On (SSO) {#single-sign-on-sso}

A common approach to authentication and authorization is to use some sort of single sign-on (SSO). This approach is applied in such a way that when a principal tries to access a resource (like a web-based interface), she is directed to authenticate with an identity provider. Identity provider may ask her to provide a username and password, or might use something more advanced like two-factor authentication. Once the identity provider is satisfied that the principal has been authenticated, it gives information to the service provider, allowing it to decide whether to grant her access to the resource.


### Single Sign-On Gateway {#single-sign-on-gateway}

Within a microservice setup, each service could decide to handle the redirection to, and handshaking with the identity provider. This could mean a lot of duplicated work. A shared library could help, but we’d have to be careful to avoid the coupling that can come from shared code. This also wouldn’t help if multiple technology stacks are used. Rather than having each service manage handshaking with the identity provider, one can use a gateway to act as a proxy, sitting between the services and the outside world. The idea is that we can centralize the behavior for redirecting the user and perform the handshake in only one place. If HTTP is used, headers can be populated with the information about principals, and sent downstream for all services behind the SSO Gateway.

One should be careful, since if this is the only way to implement security, it can become a single point of failure.


## Service-to-Service Authentication and Authorization {#service-to-service-authentication-and-authorization}


### Allow Everything Inside the Perimeter  {#allow-everything-inside-the-perimeter}

The first option could be to just assume that any calls to a service made from inside the perimeter are implicitly trusted. Depending on the sensitivity of the data, this might be fine. Some organizations attempt to ensure security at the perimeter of their networks, and therefore assume they don’t need to do anything else when two services are talking together. However, should an attacker penetrate the network, there will be little protection against a typical _man-in-the-middle_ attack.


### HTTP(S) Basic Authentication {#http-s-basic-authentication}

HTTP Basic Authentication allows for a client to send a username and password in a standard HTTP header. The server can then check these details and confirm that the client is allowed to access the service. The advantage here is that this is an extremely well-understood and well-supported protocol. The problem is that doing this over HTTP is highly problematic, as the username and password are not sent in a secure manner. Any intermediate party can look at the information in the header and see the data. HTTP Basic Authentication should normally be used over HTTPS, to prevent having username and password exposed to attackers.

The server needs to manage its own SSL certificates, which can become problematic when it is managing multiple machines. Some organizations take on their own certificate issuing process, which is an additional administrative and operational burden.

Another downside is that traffic sent via SSL cannot be cached by a reverse proxy. This means that if one needs to cache traffic, it will have to be done either inside the server or inside the client.


### SAML or Open ID Connect {#saml-or-open-id-connect}

If you are already using SAML or OpenID Connect as your authentication and authorization scheme, you could just use that for service-to-service interactions too. If you’re using a gateway, you’ll need to route all in-network traffic via the gateway too, but if each service is handling the integration itself, this approach should just work out of the box. The advantage here is that you’re making use of existing infrastructure, and get to centralize all your service access controls in a central directory server.

Clients have a set of credentials they use to authenticate themselves with the identity provider, and the service gets the information it needs to decide on any fine-grained authentication.

There are a couple of other downsides of this approach. First, just as with the Basic Authentication, we need to securely store our credentials: where do the username and password live? The client will need to find some secure way to store this data. The other problem is that some of the technology in this space to do the authentication is fairly complex to code for.


### Client Certificates {#client-certificates}

Another approach to confirm the identity of a client is to make use of capabilities in Transport Layer Security (TLS), the successor to SSL, in the form of client certificates. Here, each client has an X.509 certificate installed that is used to establish a link between client and server. The server can verify the authenticity of the client certificate, providing strong guarantees that the client is valid.


### HMAC Over HTTP {#hmac-over-http}

An alternative approach, as used extensively by Amazon’s S3 APIs for AWS and in parts of the OAuth specification, is to use a hash-based messaging code (HMAC) to sign the request.

With HMAC the body request along with a private key is hashed, and the resulting hash is sent along with the request. The server then uses its own copy of the private key and the request body to re-create the hash. If it matches, it allows the request. The nice thing here is that if a man in the middle messes with the request, then the hash won’t match and the server knows the request has been tampered with. And the private key is never sent in the request, so it cannot be compromised in transit! The added benefit is that this traffic can then more easily be cached, and the overhead of generating the hashes may well be lower than handling HTTPS traffic (although your mileage may vary).

There are three downsides to this approach:



1. Both the client and server need a shared secret that needs to be communicated somehow.
2. This is a pattern, not a standard, and thus there are divergent ways of implementing it.
3. Understand that this approach ensures that no third party has manipulated the request and that the private key itself remains private. Data in the request is still visible 


### API Keys {#api-keys}

API keys allow a service to identify who is making a call, and place limits on what they can do. Often the limits go beyond simply giving access to a resource, and can extend to actions like rate-limiting specific callers to protect the quality of service for other people. 

When it comes to using API keys to handle your own microservice-to-microservice approach, the exact mechanics of how it works will depend on the technology you use. Some systems use a single API key that is shared, and use an approach similar to HMAC as just described. A more common approach is to use a public and private key pair. Typically, you’ll manage keys centrally, just as we would manage identities of people centrally. The gateway model is very popular in this space.


## Securing Data at Rest {#securing-data-at-rest}

Many of the high-profile security breaches involve data at rest being acquired by an attacker, and that data being readable by the attacker. This is either because the data was stored in an unencrypted form, or because the mechanism used to protect the data had a fundamental flaw.

For encryption at rest, unless there is a very good reason for picking something else, one should pick a well-known implementation of AES-128 or AES-256 for platform on which the application runs. Keys for database encryption should be stored separately from the database itself.

One solution is to use a separate security appliance to encrypt and decrypt data. Another is to use a separate key vault that the service can access when it needs a key.


### Decrypt on Demand {#decrypt-on-demand}

Encrypt data when you first see it. Only decrypt on demand, and ensure that data is never stored anywhere. 


### Encrypt Backups  {#encrypt-backups}

Backups are good. We want to back up our important data, and almost by definition data we are worried enough about that we want to encrypt it is important enough to back up! So it may seem like an obvious point, but we need to make sure that our backups are also encrypted.


# Architectural Quantum {#architectural-quantum}

An **_architectural quantum_** is an independently deployable component with high functional cohesion, which includes all the structural elements required for the system to function properly. In a monolithic architecture, the quantum is the entire application; everything is highly coupled and therefore developers must deploy it en mass.

In a microservices architecture, the bounded context serves as the quantum boundary and includes dependent components such as database servers.

In evolutionary architecture, architects deal with architectural quanta, the parts of a system held together by hard-to-break forces. For example, transactions act like a strong nuclear force, binding together otherwise unrelated pieces. While it is possible for developers to break apart a transactional context, it is a complex process and often leads to incidental complications like distributed transactions. Similarly, parts of a business might be highly coupled, and breaking the application into smaller architectural components may not be desirable.

Regardless of which architecture pattern developers choose, architects should also explicitly define their quantum size. Small quanta implies faster change because of small scope. Generally, small parts are easier to work with than big ones. Quantum size determines the lower bound of the incremental change possible within an architecture.

The quantum size of an architecture largely determines how easy it will be for developers to make evolutionary changes. Large quanta like monoliths and ESB SOA are difficult to evolve because of the coordination required for each change. More decoupled architectures like broker event-driven and microservices offer many more avenues for easy evolution. The structural constraints on evolving architecture depend on how well developers have handled coupling and functional cohesion. Evolution is easier if developers have created a modular component system with well-defined integration points. For example, if developers build a monolith, but are diligent about good modularity and component isolation, that architecture will offer more opportunities to evolve because the size of the architectural quantum is smaller due to decoupling.


# Fitness Functions {#fitness-functions}

Fitness functions describe how close an architecture is to achieving an architectural aim. With fitness function-driven development we can write tests that measure a system’s alignment to architectural goals.

Regardless of the application architecture (monolith, microservices, or other), fitness function-driven development can introduce continuous feedback for architectural conformance and inform the development process as it happens, rather than after the fact.

Fitness functions should describe the intent of the “-ility.” It addresses it in terms of an objective metric that is meaningful to product teams or stakeholders. Monitoring critical qualities as fitness functions can help product teams avoid architectural drift and objectively measure technical debt.

We can monitor atomic fitness functions - the ones that measure the health of a single service, and holistic fitness functions - the ones that measure the health of a system as a whole. 

Sample fitness function would be the performance requirements. For example, one that measures the responsiveness of all services in the system (with requirement that each service responds in less than 100ms). 

Another one would be that measures the cyclomatic complexity of all codebase, and fails if it is more than a certain threshold.


# CAP theorem {#cap-theorem}



<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Knowledge-Blocks1.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Knowledge-Blocks1.png "image_tooltip")





# Disaster recovery strategies {#disaster-recovery-strategies}


# Deployment strategies (bare metal, VM, container, serverless function) {#deployment-strategies-bare-metal-vm-container-serverless-function}


# Parallel computing {#parallel-computing}


## Master-Worker {#master-worker}


## Map-Reduce {#map-reduce}



*   State management
    *   [Data distribution ](#structural-styles)
        *   Bulk of data distribution style
            *   Replication
            *   Partitioning / Sharding
            *   System of record vs derived data system
        *   App/Services integration options
            *   File transfer
            *   Shared database
            *   API calls
            *   (Messaging)
        *   API calls synchronicity style
            *   Synchronous
            *   Asynchronous
        *   API communication styles:
            *   Remote Procedure Call (RPC)
            *   Representational State Transfer (REST)
            *   Event based
    *   Storage
        *   RDBMS
            *   Denormalization
        *   NoSQL
            *   Graph
            *   Key-Value
            *   Document
            *   Wide-column
        *   Database scaling
        *   CAP and eventual consistency
        *   File and object storage
        *   

<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Caching"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Caching](#heading=h.20j3xcs6f9pp)

<!-- Docs to Markdown version 1.0β17 -->
