# Motivation
The move of the SIF infrastructure specification to REST has been a key enabler for information exchange in the school sector: it is now straightforward for vendors, as SIF REST clients to exchange information with school authorities acting as SIF REST servers. Systemic authorities, which can deploy SIF REST servers, are benefitting from this advance to realise data hubs which are transforming data exchange for those domains.

However, there are several issues which are impeding takeup of SIF and REST in the school sector by a greater number of stakeholders, for data exchanges that do not involve systemic school authorities:

1.	Participants often need to exchange data with each other, either pairwise or within a consortium, but each vendor is reluctant or unable to take on the added load of acting as a SIF REST server.
2.	Participants often need to exchange data electronically that is not in the SIF standard (e.g. xAPI).
3.	Participants often have data in file formats (e.g. CSV), and do not have the capacity to represent it as SIF.
4.	Participants can need to match data encoded across multiple data standards about the same entity (e.g. both LISS and SIF, both xAPI and SIF).
5.	Participants need to be able to query remote data sources about data across a range of records, without accessing remote records and storing them locally.
6.	Participants need their representation of the resources they track remotely to be kept up to date, without having to resort to either brokered event/publishing models (push) or frequent recurring polling (pull).
7.	Participants need to be able to query data at more granular levels than is allowed by the object breakdown of the SIF data model.
8.	Participants need assurance that sensitive data has not been tampered with.
9.	Participants need to be able to align their data with each other without being concerned about choreographing the sequence in which data is received.
10.	Participants need to be able to transform and manipulate data without needing to re-fetch it and check it for integrity.
11.	Participants need to be able to deploy the infrastructure with minimal technical support.

# Approach
In order to address these issues, we propose infrastructure that can sidestep the constraints of the current Server/Client SIF/XML REST model. Instead of requiring a client/server model, which in turn requires a well-resourced and sophisticated partner to deploy a SIF server, this infrastructure offers users the option of sharing information through a peer-to-peer network of nodes, synchronising with each other through metadata about the currency state of their data. Each participant in a SIF exchange can join such a peer-to-peer network, in order to both publish and subscribe to a common representation of information. The infrastructure also keeps the option of server/client transfer, as well as blockchain-based data transfer as an even more decentralised transport.

The nodes in the network natively store information as a stream of highly granular tuples, which can be serialised to and from arbitrary data formats, including but not limited to SIF: this allows data to be taken in from a range of information models. Because information is stored in the most granular form possible, synchronising the state of data across a distributed network becomes much more straightforward than for more complex data artefacts. Because data is stored in a stream of tuples as a write model, command/read separation (CQRS) becomes easy, and the system can cope with eventual concurrency; isolating, replaying and undoing updates; and transforming data on the fly, for dynamic model changes.

In order to make business use of the ingested information, the tuples in the streaming write model are fed into a number of parallel read models. This allows different information models and different storage mechanisms to be brought to bear on the same data for specific questions, without needing to enforce a single, brittle information model across the enterprise.  The different read models are exposed to external queries via GraphQL, as a single unifying API layer.

The proposed approach addresses the requirements given above as follows:
1.	Participants often need to exchange data with each other, either pairwise or within a consortium, but each vendor is reluctant or unable to take on the added load of acting as a SIF REST server.
  * A peer-to-peer network obviates the need for a node to act as the server, with the added responsibility and technical responsibility that imposes. Because all participants use the same open source infrastructure as a sidecar, no participant has more of a technical impost than any other.
2.	Participants often need to exchange data electronically that is not in the SIF standard (e.g. xAPI).
  * Data on the network is natively represented in a highly granular fashion (tuples). Data can be mapped to and from tuples from any well-formed data format; the granularity of the mapping removes some of the longstanding problems in data marshalling between formats, since data does not need to be chunked into objects in order to be exchanged. (Note that xAPI is already in tuple format.)
3.	Participants often have data in file formats (e.g. CSV), and do not have the capacity to represent it as SIF.
  * As above; the nodes include a file-reader module that converts well-formed file formats like CSV into the network's native tuples.
4.	Participants can need to match data encoded across multiple data standards about the same entity (e.g. both LISS and SIF, xAPI and SIF).
  * The different data standards of data can be represented within a read model as different graphs of tuples. So long as the identifiers of the entities in the different data standards can be matched (with recurring use of persistent identifiers), the graphs can be merged around the nodes which they have in common (the matching identifiers). Alternatively, a read model can map directly from multiple data standard representations of facts to its own representation; because the read models are parallelised and domain-specific, mappings can be done for specific purposes and with a restricted domain, without committing to single mapping across the enterprise.
5.	Participants need to be able to query remote data sources about data across a range of records, without accessing remote records and storing them locally.
  * The data being queried is already available locally, through synchronisation between nodes; the granular tuples can be exposed to more meaningful, data-rich queries than in the usual object-oriented CRUD model of REST, by feeding them into richer, business-aware read models.
6.	Participants need their representation of the resources they track remotely to be kept up to date, without having to resort to either brokered event/publishing models (push) or frequent recurring polling (pull).
  * Synchronisation of data is made possible in the peer-to-peer network by shared metadata about each node's state (i.e. the currency of their data). A node pulls data to synchronise with other nodes with more recent state-but only when it is ready to process the newer information. This combines the guarantee of currency in push-models, with the control of pull-models: metadata is pushed, but the data itself is still pulled. 
  * NOTE: Matt, still accurate?
7.	Participants need to be able to query data at more granular levels than is allowed by the object breakdown of the SIF data model.
  * The granular tuple model allows queries to be formulated independent of any object model: elements of disparate objects can be recombined to any read model required in a query. The identity of the source entities is preserved in the write model, which acts as the source of truth, and uses the entity identifier as the subject of all its associated tuples.
8.	Participants need assurance that sensitive data has not been tampered with.
  * All transfers of tuples between nodes use digital signatures to guarantee data integrity: these will immediately alert participants to man-in-the-middle attacks, as well as straightforwardly establishing data provenance. All transfers of tuples between nodes are simultaneously encrypted with the public key of the intended recipients: that also guarantees that traffic on the network cannot be read by parties it is not intended for.
  * NOTE: Matt, still accurate?
9.	Participants need to be able to align their data with each other without being concerned about choreographing the sequence in which data is received.
  * The write model for the infrastructure is a data stream, which can be rewound and replayed as needed. The data is broken down into tuples, and any dependencies between data objects do not need to be resolved immediately: data streaming relies on a notion of eventual concurrency.  
10.	Participants need to be able to transform and manipulate data without needing to re-fetch it and check it for integrity.
  * Multiple streams of data can be spawned from the stream of data coming into the node, feeding into different read models and serving different business purposes. Any updates to the incoming stream can be fed in as transactions, and propagated to the downstream read models.
11.	Participants need to be able to deploy the infrastructure with minimal technical support.
  * The software will be released as an integrated binary (with all components built in), and with well-defined interfaces to any local systems (e.g. filedrop locations, local config files, RESTful API). The software is released with commodity components, but is designed so that enterprise components can be swapped in with low disruption.

![Design spec diagram](https://raw.githubusercontent.com/nsip/nias3/master/NIAS%20Design%20Specification%20Nov2018.png) 

# Components
## Feed
The system will have a conventional SIF/REST endpoint, permitting other authorised clients to post data to it. 

In order to lower the barrier to entry for participants, the system will also incorporate a dropbox model allowing ingest from the desktop of files in various formats (notably CSV). This is a model that has already been used successfully with NIAS in the NAPLAN context.

NIAS will be format and standards agnostic, as discussed further below. It will be important for it to ingest from both file mode and online mode data in multiple standards and encodings-the latter including JSON and CSV as well as XML. 

NIAS also needs to be flexible in the sizes of payload it accepts, from individual records in online mode, to large database dumps in file mode. NIAS processing of data needs to be performant for the latter, which will rely on data streaming.

## Streams
The backbone of data mobility within NIAS are data streams, and NIAS will rely on a streaming server as its internal bus. All data transformations in NIAS (such as privacy filtering, format changes, and tuple decomposition) are treated as output streams spawned from input streams, which can in turn feed into other data transformations. 

Any data ingested into NIAS is fed into an initial data stream, which feeds into other downstream processing. NIAS already employs ancillary streams associated with the ingest stream, to provide transaction handling and data chunking, and to retain data ordering.

Streams need to be logged and rewindable, in order to deliver the benefits of the **Command Query Responsibility Segregation (CQRS)** design pattern (https://martinfowler.com/bliki/CQRS.html) -- segregating data reads from data writes, and not requiring them to be kept in constant synchronisation, which increases the efficiency of throughput. 

The constant stream of updates to the state of data makes it impractical to insist that the data be internally consistent with referential integrity at all times; streaming instead dispenses with the need for constant referential integrity checks, and instead works to an expectation of eventual concurrency: the data is monitored periodically to check whether there are still integrity issues, and is timestamped as stable when those issues are resolved. Again, this means that throughput is much faster than in conventional systems. The very small payload size on streams (individual records, individual triples) improves throughput even further.

Apache Kafka is the best known stream server, but we have found problems with Apache Zookeeper that compromise its stability. We have used **NATS.io** (https://nats.io) as the streaming server for NIAS with success.

## Compose/Decompose
The internal store of data on NIAS is highly granular (attribute-level), and the ability to compose and decompose objects from incoming XML or JSON streams is critical. Golang already provides native support for XML and JSON marshalling and unmarshalling into native Golang structs. However, since we are intending to map XML and JSON data into atomic tuples, we will be using Charles Banning's **MXJ** library (https://github.com/clbanning/mxj), which decodes XML to string maps instead of structs, and which is highly performant. 

Because performance comes at the expense of losing the ordering of XML elements, MXJ in its default mode will not marshal XML back into well-formed SIF. We will need to consider either using MXJ in order-preserving mode (which will degrade performance and add more complexity to element access), or else marshal the XML from tuples using not MXJ but explicit Go SIF structs and the associated XML encodings, generated by NSIP from specgen input through the **SIFXML2Go** library (https://github.com/nsip/sifxml2go ). The latter approach would mean that NIAS3 is optimised for processing SIF/XML against arbitrary XML: the validity of arbitrary XML would only be preserved through the order-preserving mode of MXJ, whereas SIF/XML would be kept valid through struct casting.

Depending on how receivers' SIF clients are configured to process the XML they receive, it may be possible to leave validly ordered XML output as a configuration option for a node. If a node does not routinely service requests for SIF/XML, but only ingests XML, the extra steps of ensuring the XML is round-tripped in valid order are unnecessary. That is the case if the node is read-only, or if it uses other mechanisms to the exclusion of SIF/XML for responding to queries (such as GraphQL). Clients may also be able to extract information from SIF/XML without requiring it to be in valid order. 

## Write Model: Stream
NIAS depends on decomposition of incoming object data to the element level, for maximum flexibility of queries and data mappings. This naturally translates to a set of triples: the subject is the entity described in the data object (e.g. a student RefId for StudentPersonal); the predicate is the element name, and the object is the element value. The information about an entity in various data schemes can be gathered by querying all triples with the same subject; graph traversal of the triples allows entities with an identifier in common to be identified and aggregated, which makes it possible to do crosswalks across different standards.

Conventional triple stores developed for the Semantic Web have had serious scalability and performance issues (not to mention the additional complexity of dealing with RDF encodings and query languages), and have typically still been wedded to relational database models, which leads to inefficient representation. NIAS has been pursuing graph databases such as Redis instead, in which triples are represented by convention (subject is a node, objects are all nodes related to the subject, predicates are sets of nodes, as a way of labelling graph edges).

## Read Models

xxx

### Hexastore
The **Hexastore** architecture (http://www.vldb.org/pvldb/1/1453965.pdf) addresses the performance concerns by indexing all six possible permutations of a triple (so time performance at the expense of space performance). This has the advantage of permitting more generic queries than just queries for which the predicate value is known. Our previous work with graph databases in NIAS has already highlighted the advantages of allowing queries about which entities relate to each other, regardless of what predicate connects them. Using hexastores allows triples to be queried for information explicitly rather than through graph database convention, without losing the efficiencies underlying graph databases (such as avoiding expensive join operations).

The main benefit of using a Hexastore over a pure graph database, then, is a well-defined query language vs writing queries as raw graph database traversals. NIAS will likely minimise any end-user exposure to such direct queries over the store, since they will instead be accessing the store via GraphQL or SIF. However it is still useful to allow recourse to a well-defined query language on the store as a backup strategy; and a well-defined query language on the store will make implementation of the end-user queries much more efficient, without forcing opinionated design on the graph database (as was the case in previous iterations of NIAS). 

We have explored several Hexastore implementations, including **factis** (Node + JSON) https://www.npmjs.com/package/factis, **Walrus** (Python + Redis) https://github.com/coleifer/walrus , **Redis Graph** (OpenCypher + Redis) http://redisgraph.io , **LevelGraph** (Node + LevelDB) https://github.com/levelgraph/levelgraph , **SeisDb** (Go + BoltDb) https://github.com/dahernan/seisdb . 

All of these implementations allow queries to be formulated straightforwardly in a query language without the complexity of SPARQL, but with the queries still being identifiably triple-based rather than simple graph queries. All solutions decouple the hexastore query component from the data store (a graph database or key/value database). In most of them it is possible to decouple the query component and the data store, which allows a further design decision of which data store to choose.

### Store Implementation choices

There are four considerations on a triple store that are in play:

1. The data store is accessible on all likely NIAS3 platforms, including Windows
2. The data store supports timestamping of triples (see discussion below)
3. The data store supports a well-defined graph query language
4. The data store supports open-ended queries, which are optimised for retrieval through Hexastore permutations

A well-defined graph query language is desirable because it will increase the expressive potential of queries to the data store—in the first instance to NIAS developers retrieving data to address the outward-facing query engines on NIAS; but ultimately as functionality available to end users as well. Support for open-ended queries is important for the same reason.

However neither requirement outweighs the requirement that the data store be deployable on desktop PCs in schools, which is critical. Moreover, in the short term we anticipate NIAS3 will address fairly simple queries for data retrieval: bulk retrieval of SIF records (for NIAS3 as a vendor-to-vendor adaptor), simple queries on single objects by attribute (SIF Query By Example, GraphQL), simple preconfigured object joins (GraphQL). All of these queries are constrained by object type, which makes them amenable to more fixed graph structures; while the ability to escape object types is a key selling point of triples, it is also not an immediate priority for development.

Of the solutions investigated, the best language support is given by RedisGraph, which supports Cypher as a fully-fledged query language. However RedisGraph is tightly integrated with Redis, and Redis does not have Windows support. The data store of choice for Windows is LevelDB, which in turn is tightly integrated with LevelGraph; while its language is lightweight, its feature support is quite good. (The only feature where it lags from Cypher is update operations.) But LevelGraph is a node.pm tool; integrating it into a Golang codebase will require either a Javascript interpreter (e.g. https://github.com/robertkrimen/otto), or porting the language component from node into Go.

In the short term, we will use LevelDB as a pure graph database, writing queries in code as graph operations (as we did with the original https://github.com/nsip/nias), without using a query language. (We will still store permutations of triples, as with Hexastore.) If and when the requirement emerges for an explicit query language, we will look into LevelGraph node integration or porting LevelGraph.

### Time Series Store

### Triple Store

### Document Store

### Relational Database



## Query and API
NIAS will continue to support REST protocols such as SIF 3 for querying the data held on the node as triples; however REST is inefficient in that it is strongly bound to an object model, and involves object-level transactions: it does not straightforwardly allow queries to join across multiple objects, or to constrain the amount of information presented per object. As a result, REST-based queries force the user to download a large amount of objects and replicate the graph structure of the source data, if they are to discover information that involves object joins across the database. This makes for massive amounts of transaction traffic getting between the user and the data.

APIs take a different approach to generic REST protocols, of constraining the range of queries that a user can access, but allowing those queries to be richer. **GraphQL** (http://graphql.org) is showing particular promise as an API formalism that packages well-documented queries (with a simple JSON-like schema), that can return a large number of records reflecting object joins, and that permits the user to constrain how many attributes they retrieve from each object. 

While the predefined queries restrict the user's flexibility in what they can query, the API offers a much more straightforward way of clients accessing rich, crosswalked data, while reducing payload traffic and the need to replicate source data locally before interrogating it. Predefined queries are particularly appropriate for corporate customers, who will except reports out of NIAS. Queries can also be shared among node participants, since they are part of an open source infrastructure.

NIAS has already implemented a GraphQL interface to its current graph database, using Go structs reflecting SIF structure; this interface would need to be ported to a triples-driven structure coming out of the hexastore. Instead of the structures being opinionated in the data store as they are now, the GraphQL interface into the hexastore will need to detect potential objects among the triples, based on entity predicates, and identify the correct linkages automatically; with that done, the queries themselves will be straightforward to author.

GraphQL exposes write operations (mutations) as well as read operations (queries) on source data; this would become one more mechanism of feeding triples into the hexastore.

# Connectivity
## Synchronisation Overview

Synchronisation between nodes takes the following steps:
* Each node formulates metadata about the currency of its triples, based on timestamps
* Each node advertises its metadata to all other nodes through a gossip protocol
* If a node identifies that another node has more recent data, they perform a synchronisation
* To synchronise, the node generates a sequence of update operations that will advance the receiver's state to match it. 
  * Those update operations can be sourced from the node's own transaction log. 
  * The update operations need to happen outside of gossip, as a high-volume transaction. 
  * Scalability concerns may also mean that NIAS instead looks at ongoing research into optimising the generation of update operations.
* The goal of the synchronisation operations is for all nodes to have strong eventual consistency: if any two nodes receive the same set of updates, they will end up in the same state. The peer-to-peer network aims to ensure that all nodes eventually receive the same set of updates.

## Achieving consistency for distributed data 
### CRDT 
We envision NIAS running as a peer-to-peer network of nodes, with the information on each node replicating that on the others. This eliminates the need for complex server/client or event/subscribe protocols; but nodes still need to synchronise their data efficiently and automatically. Significantly, because there is no master node in the configuration, the nodes will not necessarily have the same synchronised information at the same time. They will however have **eventual consistency** (https://en.wikipedia.org/wiki/Eventual_consistency): updates will propagate across the node network, so that the data on each node will converge into being consistent. The updates also need to avoid conflict between updates as different sources of truth attempt to update the same data (i.e. the data on each node is a **conflict-free replicated data type (CRDT)** (https://en.wikipedia.org/wiki/Conflict-free_replicated_data_type). This requires **strong eventual consistency**: if two nodes receive the same set of updates, they will end up in the same state. 

There are two types of CRDT: State-based and Operation-based. 

**State-based CRDTs** publish their full local state to the other replicas on the network, and that state is merged with the other replicas locally. This is more straightforward to implement, and it can handle duplicate and out-of-order messages; but since the full local state needs to be communicated, the communication payloads between nodes are prohibitively large. 

**Operation-based CRDTs**, by contrast, infer from the local current state a series of update operations, and publish only those operations to the other replicas. That means that the nodes have to perform expensive introspection, rather than simply dumping out their current state; and they need to ensure that the update operations are commutative (can be executed in any order). It also makes guaranteed delivery of the updates to the other nodes essential. On the other hand, such an approach massively reduces the amount of traffic required online, from the full local state to only a handful of data element updates. 

Operation-based CRDTs still need to do extensive state analysis on the local node to make updates commutative-making the update operations much more prolix for non-atomic types such as maps and sets. Note that by using very granular data (tuples), NIAS would minimise the amount of state that needs to be exchanged: ideally the synchronisation would consist of only transactions involving atomic data.

**Pure Operation-based CRDTs** (https://arxiv.org/abs/1710.04469) have been proposed recently as a means of ignoring the local state for synchronising Operation-based CRDTs: they depend only on analysing the transaction log, and make use of timestamping (provided by the messaging middleware rather than by analysing the node itself), to allow updates to be ordered correctly without analysing local state. They are "pure" because they publish only operations, and no state data. They additionally use a notion of obsolescence to ignore old-enough messages, which could disrupt the stability of the node by redoing redundant updates-something we have already seen realised as the minimum of the boundary function. As a result of these constraints, the metadata required to communicate updates is substantially reduced. 

So Pure Operation-based CRDTs can be realised by publishing transactions on the local node as timestamped update operations to replicas. There are no Pure Operation-based CRDTs in production at the moment, but we take from them the following design choices:

* timestamping on the messaging middleware, to regulate the ordering of updates received by replicas;
* minimising state data transfer in favour of operations (transaction log entries) as the basis of synchronisation, as much as possible; 
* using boundary functions (minimal and maximum thresholds on states to be processed), to reduce the complexity and increase the stability of replica updates.

### Timestamps 
Synchronisation in a peer-to-peer network depends on each node being able to advertise metadata about itself, indicating how up to date its data is-so that nodes can discover other nodes that are more up to date with their data, and fetch data updates from them. Those updates in turn depend critically on maintaining the ordering of the data received, so that data integrity is preserved.

Coordinating data synchronisation in a distributed computer network thus relies on a mechanism for establishing the state of each node as it ingests and processes data. **Lamport clocks** (https://en.wikipedia.org/wiki/Lamport_timestamps) are a simple mechanism for doing so, that does not depend on the nodes' time clocks being synchronised:

* Each node has a incrementing timestamp, representing its state.
* Each atomic data transaction on the node increments the timestamp.
* Each message from the node to other nodes contains its current timestamp.
* When a node receives a message and processes it, it increments its timestamp so that it is greater than the timestamp on the received message. That means its state is now more recent than the state on the node that sent the message.

Lamport clocks establish the relative currency of one node against another: if a node's timestamp advances, it is either because it has processed more data, or because it has synchronised data with another node. If two sets of data (e.g. local data and received data) have different timestamps, the larger timestamp will always reflect more recent information than the smaller timestamp, and the data should be processed accordingly. The timestamps allow state to remain consistent even if a node resynchronises after being offline (as will likely be the case for desktop computer deployments of NIAS.)

Because the data to be synchronised is granular down to the triple level, each triple needs to be timestamped with a Lamport timestamp; so timestamping is applied on the feed into the Hexastore of each node, at the level of individual triples: every triple in the store ends up version-controlled. The state of the node data is arrived at by inspecting over the timestamps of the triples involved in any synchronisation.

### Boundary Functions
The Lamport algorithm assumes that synchronisation happens quickly, because nodes are continually online, and are relatively few in number; so there is not a massive amount of conflict resolution necessary. If there is a very large number of nodes online (e.g. cloud instances), or if nodes are often offline, conflict resolution becomes a more pressing issue. To reduce the effort involved in conflict resolution with nodes that only occasionally synchronise, the Lamport algorithm has been enhanced with a **boundary function** (http://gun.js.org/distributed/matters.html): a node defines a minimum and maximum timestamp that it will process at any time for received data:

* If an update is received timestamped below the minimum state, it is considered of historical interest only, and is archived but not actioned.
* If an update is received timestamped above the maximum state, it is queued, and not actioned until the node advances its boundary function to that state (so as to.)
* An update within the boundary function advances the minimum state to that of the received payload, as in normal Lamport clocks. 
* The maximum state of the node advances independently of the minimum state, and arbitrarily; this could be in response to local node operations, as in normal Lamport clocks, or simply clock ticks.

The boundary function solves two different classes of problem:

* The minimum threshold reduces redundancy in synchronisation: the nodes do not try to react to a synchronisation request     
  * As we saw in the Pure Op-CRDT work, a minimum threshold also reduces the risk of obsolete requests destabilising the data store state.
* The maximum threshold minimises the amount of conflict resolution that leapfrogging to that new state would generate: we defer any requests from a peer in a state far in advance of our node (because the two nodes have fallen out of sync over a long period); so our node is given the opportunity to converge more gradually and steadily on the future state, with peers that are less advanced. 
  * The maximum threshold also averts attacks on the network by a malicious agent forcing its future state through as authoritative; the sigchain approach we take to establishing message provenance (see below) makes this requirement less pressing.

The thinking around boundary functions is taken from **gunDB** (http://gun.js.org), a distributed database system in Javascript that implements a consensus algorithm between nodes using Lamport clocks and boundary functions. GunDB also has a mechanism of conflict resolution in case the timestamps coincide, by making a repeatable arbitrary choice (lexical sort), to ensure that the feeds on each node remain internally consistent. gunDB is not a candidate implementation for timestamping, as it has not been tried against large amounts of data.

## State metadata
### Metadata Vector
The metadata that each node on the network needs to share about its current state is a series of tuples containing the following information:

* The identifier of the node
* The context of the node whose state is described (accepting that the data in each node can be segmented into contexts)
* The timestamp of the context on the node, which is the most recent Lamport clock timestamp on a triple within the context on that node

Any two nodes that seek to synchronise on a context need to be aware of each other's context timestamp, so that the less recent node can pull updates from the more recent node-subject to the destination node's boundary function, and the source node authorising access by the destination node.

In addition, nodes need to share information among each other about which nodes are currently authorised to access which contexts. 

These are both lightweight package of metadata to be synchronised. While the state vector can be represented as atomic data, the authorisation vector is not: node membership of context can be fluid, and can change non-monotonically. Synchronising both kinds of metadata across a network requires a state-based CRDT, with all nodes fully replicating their data state across all replicas. The metadata is small enough for this to be quite feasible.

### Peer-to-Peer Sharing of Metadata
Without a centralised driver, nodes on a distributed network can only share information about their metadata in pairwise, peer-to-peer interactions. Such dissemination of metadata uses a https://en.wikipedia.org/wiki/Gossip_protocol: communication between nodes is randomised, infrequent, pairwise, and small payloads, and redundant. (The same small metadata payloads are communicated to every node the node contacts, and the full state of each node's metadata is replicated to all other nodes, as a state-based CRDT.)

Gossip protocols can be used to share metadata (dissemination protocols); the requirement for small payloads prevents them from being useful for sharing data proper, and when two nodes actually need to synchronise (based on metadata shared via gossip), their interaction will need to move away from gossip-unless the volume of data used for synchronisation can be drastically reduced.

We will be investigating two Gossip protocol implementations; **Mesh** (https://github.com/weaveworks/mesh) and **Secure Scuttlebutt (SSB)** (http://ssbc.github.io/secure-scuttlebutt/ https://www.scuttlebutt.nz)

* Mesh provides functionality for membership, broadcast, and encryption, and deals with partial connectivity; it does not make assumptions about what data will be exchanged between nodes on gossip, and allows users to implement their own logic. 
* SSB additionally presupposes that what will be exchanged are transaction logs as feeds between nodes, which will be used to synchronise data state between nodes. SSB adds infrastructure to ensure that the feeds are unforgeable (with digital signature chains); and it carries out the synchronisation between nodes. 

SSB has more built-in functionality than Mesh, and its design is well aligned with the approach to synchronisation we have sketched, based on transactions rather than open-ended data state. However its implementation is potentially in conflict with the requirements of NIAS. If SSB is not judged to be fit for purpose, NIAS would revert to using something like Mesh, whose business logic is more open-ended, but it would still use design ideas from SSB to complement the business logic of Mesh. 

Issues with SSB include the following:

* All information on an SSB is shared among all nodes, which are assumed to filter out the information not relevant to them. NIAS may want to segregate feeds by context in advance, so that information belonging to different contexts is not published to all nodes. That would force NIAS to use a different SSB instance for each context, and would limit the ability to share data across contexts.
* More generally, SSB is based on notions of trust and reputation for its security model, rather than explicit authorisation; and its notion of trust is opt-out rather than opt-in. Given the sensitivity of data and the unfamiliarity of this mode of computing in education, an opt-out notion of trust would be politically untenable.
* While SSB is based on a notion of transaction updates, it has been designed for the exchange of richer data than we envision-typically posts, rather than atomic tuples. Making SSB work with tuples might be more trouble than it is worth.

Whichever gossip protocol implementation is used, a NIAS node joins a peer-to-peer network of NIAS by announcing its availability through gossip. Other nodes can request access to it, by requesting authorisation; authorisation may be specific to contexts of data (e.g. different consortia of vendors, different use cases). The node then broadcasts its state metadata on gossip, in the form of Lamport clock timestamps. The acceptance or rejection by other nodes of the node's content would also be broadcast on gossip, and can be used by receiving nodes to undo updates received from it. 

Any two nodes may also need to compartmentalise their data exchanges according to context, and may not initiate synchronisation if the contexts they have in common do not have any updates. That means that nodes would have a different timestamp for each context they operate with, established by segmenting the data they have. 

## Node Updates
### Formulate Update Operations
Once two nodes have established that they need to synchronise, they then need to work out what information to exchange in order to synchronise, and that information needs to be reasonably compact for performance.

One alternative is to use anti-entropy protocols, which are a subset of gossip protocols. Anti-entropy protocols repair discrepancies between replicas as a form of error correction. SSB incorporates anti-entropy protocols, and it exchanges updates in the form of timestamped transaction log changes: if a node follows an SSB network and provides logged updates to the network model, the exchange of state between the nodes automatically triggers synchronisation with the rest of the network. 

The kinds of update SSB realises are consistent with the approach sketched out above, of reducing synchronisation to timestamped operations on atomic data. But we have already noted that the opinionated transaction log model of SSB may prove not to be applicable to NIAS. The scalability of data involved in the exchange may also prove an issue for SSB: if too much information is pushed through gossip, the granularity of the updates and their timestamps will be compromised. 
* Constraining the data state gossiped about by context mitigates the anti-entropy problem for gossip: it reduces the amount of synchronisation traffic between any two nodes, as they only exchange information relevant to both, rather than replicating all information on the sending node.

The other alternative is to switch from gossip to normal network exchange, and to update replicas using a stream of update data. Mesh has a network update overlay, which allows it to move from gossip interaction into consensus mode, upgrading the connection to TCP. Although this is not documented, the actual update exchanges in SSB work through TCP as well. 

If a node is designated as having read-only access to the network, then it can consume update operations from other nodes into its hexastore passively, with no further need of state reconciliation. If the node can also alter its own state, it will need to reconcile its state with others', by tracking its own timestamps for data, doing conflict resolution, and posting its own updates to other nodes.

The update mechanism for the node can be explicitly CRDT-based. For a state-CRDT, that involves sharing state on the stream; for an operation-CRDT, that involves exchanging update operations with some state; for a pure Op-CRDT, that involves exchanging only timestamped operations. While pure op-CRDT systems are not in production yet, operation-based CRDTs can be used off-the-shelf (such as **Riak** (https://en.wikipedia.org/wiki/Riak) or **Redis**. 

Under the approach we have proposed above, a state CRDT synchronisation mechanism should not be needed between nodes for their data at all: all data exchanged is atomic (so update operations on them are idempotent); updates are filtered by a boundary function and ordered by timestamp; and we are aiming for consistent rather than convergent replication (presupposing guaranteed delivery of all update messages). So long as the middleware and the data obey those constraints, the update process effectively becomes a pure op-CRDT replication, consisting only of pull-based reconciliation of logs: in effect, it becomes the same system used by Git to resolve update streams. We would need to explore explicit op-CRDT systems like Riak only if we are forced to publish non-atomic data, or we cannot rely on the middleware to timestamp data at the level required.

### Pull Data
Whether via gossip (SSB) or TCP (Mesh), the synchronisation will take the form of update operations on triples in a feed-which should look identical to the triples update operations that are already being fed into the node's NATS stream as it breaks ingested records down into triples internally. The ingest and synchronisation feeds into NIAS will be treated identically, with backoff in order to allow rollback, and will be subject to the same internal consistency checks.

The synchronisation mechanism is always a pull for information, and not a push; nor do nodes need to listen for updates as a discrete activity (the gossip protocol automates that); this alleviates the burden on nodes having to do networking operations. A request to synchronise can be satisfied by any node on the network that has more recent state, so long as they authorise the receiver to synchronise; that means that no one none needs to be burdened more than the others.

We expect that nodes will join the peer-to-peer network opportunistically, rather than staying online all the time. Nodes will publish state updates whenever is most convenient to them, and will be able to synchronise based on state periodically, without having to manage reconciliations constantly.

We will be looking to use **Jepsen** (https://github.com/jepsen-io/jepsen) as the test harness for the peer-to-peer network.

## Security
### Encryption
NIAS in a peer-to-peer network will be transacting sensitive data, without the centralised controls familiar in an enterprise server/client setup; so payloads will need to be encrypted as a matter of course. 

* SSB has built-in support for public key encryption, which affords the most control over interactions, and which allows data to be broadcast but targeted at a single recipient. Each node has a private and a public key. Whenever two nodes synchronise, the sending node decrypts the payload using its private key, and encrypts the payload using the recipient's public key.
* Mesh uses shared-key encryption, which has a greater presumption of goodwill between nodes, and that they will not leak the shared key to third parties (or other nodes). 

### Privacy
NIAS will implement privacy filtering on the data it makes available, in line with the increased focus on privacy around SIF. While NIAS can implement privacy filtering based on SIF content, a more general solution is to implement privacy filtering on individual subjects, objects and predicates, so that downstream content in any object model is filtered in the same way.

### Integrity
Because data is transmitted without centralised control on a peer-to-peer network, data is more susceptible to a man-in-the-middle attack-even if the data is encrypted. Tampering can be warded off through the use of digital signatures, which can be confirmed even with an encrypted payload. SSB in particular uses a notion of a sigchain (https://keybase.io/docs/sigchain) to establish the provenance of messages: each message contains a sequence number and the digital signature of the preceding message sent from the same node. If the digital signature of the message cannot be verified, the payload is rejected.

A sigchain is attached to every message on the network, including requests and responses authorising nodes to join the network. So while the contents of data exchanges are encrypted, every node on the network is made aware of what kinds of data exchanges (identified by context) are taking place between any two nodes: nodes exchanging data become accountable to the rest of the network.

At the level of the overall node integrity, blockchains can be used as a ledger of the metadata for each node, which then becomes open for audit, and which can be persisted as nodes go offline, without needing to persist the entire data model. Blockchains can also be used to refresh the public key authorisations to nodes on the network.

### Offloading
The increasing concern with individuals being able to control their own data in general, and the ongoing need to cater for student mobility in particular, means that there will be increasing call for data about an individual to be exported for release to that individual, in a digital form that will permit it to be reingested elsewhere-but which is also accessible for scrutiny by the individual. NIAS will explore the use of **Perkeep** (https://en.wikipedia.org/wiki/Perkeep) as a personal data store.

## Peer-To-Peer Implementation

The following diagram captures the desired functionality of the peer-to-peer component of NIAS3 as a state machine, with candidate components nominated for different states.

![Design spec diagram](https://raw.githubusercontent.com/nsip/nias3/master/nias3%20state%20analysis%20MESH.png) 

In the first instance, we will be proceeding with an implementation based on Mesh for all Gossip components. Default Golang libraries will be used for encryption and digital signatures. Custom code will need to be written for:

* managing authorisation
* the boundary function
* establishing the local state vector (most recent Lamport timestamp, as recovered from stream log or hexastore, and authorisations)
* extracting relevant update transactions from the stream log

All of these look to be very light-weight to implement.