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
  * The different data standards of data can be represented within a read model as different graphs of tuples. So long as the identifiers of the entities in the different data standards can be matched (via recurring use of persistent identifiers), the graphs can be merged around the nodes which they have in common (the matching persistent identifiers; note that these may *not* be the primary key identifiers of the entities, e.g. the SIF RefIDs, which are transport-specific). Alternatively, a read model can map directly from multiple data standard representations of facts to its own representation; because the read models are parallelised and domain-specific, mappings can be done for specific purposes and with a restricted domain, without committing to single mapping across the enterprise.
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
NIAS is format- and standards-agnostic. It needs to ingest data from both files and online interactions, in multiple standards and encodings. It needs to be able to cope with data in JSON and CSV, as well as XML, and large binary files as well as small structured data records. 

The infrastructure accordingly allows data to be fed in from a variety of sources:

* A conventional REST endpoint, to which XML and JSON data can be posted by authorised clients. In order to establish the **context** of data (what information model or standard and business concern it belongs to), different contexts are expected to use different endpoints; SIF/XML for example is expected to use a different URL than xAPI/JSON.
* A dropbox for files in various formats (notably CSV). This model lowers the barrier to entry for participants, and has already been used successfully with NIAS2 in the NAPLAN context.
* A gRPC https://grpc.io feed, enabling authenticated bidirectional data flows and remote procedure calls. (This allows the infrastructure to pull data as well as having it pushed in.)
* References to binary files. The files themselves are locally managed in an IPFS https://ipfs.io store, which makes all files in its store addressable, enables the local node to control how long the files persist in the store, and distributes files securely and under encryption. An IPFS file store service is run as a sidecar to NIAS.

## Compose/Decompose
NIAS depends on decomposition of incoming object data to the element level, for maximum flexibility of queries and data mappings. This naturally translates to a set of triples: 

* the subject is the entity described in the data object, as identified within the data format (e.g. a student RefId for SIF/XML StudentPersonal); 
* the object is the element value; this is empty, if the triple is to be deleted. (Explicit null object values need to be modelled differently.)
*  the predicate is the name (and location) of the element in the data object. The structure of the source element needs be be preserved, so that the structure of the data object can be reconstructed from the triples it has been decomposed into; for that reason, the predicate take the form of a full XPath to the element node in XML, and a full JSON Path in JSON. 

In the NIAS write model, a collision occurs if two nodes assert a triple with the same subject and same predicate, but different objects. The need to detect such collisions means that a subject–predicate pair can only be associated with one object at a time: multiple object values must be modelled as a list.

In NIAS, Charles Banning's **MXJ** library (https://github.com/clbanning/mxj) is used to map between XML and string maps. In order to recompose tuples into SIF XML, and preserve the ordering of elements as well-formed objects, the **SIFXML2Go** library of Go Structs (https://github.com/nsip/sifxml2go ) is used.

## State Management

The discussion in https://github.com/nsip/nias3/wiki/Achieving-consistency-for-distributed-data has more on the theory behind how synchronisation is achieved, and how this informs the selection of data used in exchange between nodes.  

Any ingested tuple, whether it is ingested locally or received from another NIAS node, is assigned a Version attribute. This acts as a Lamport clock https://en.wikipedia.org/wiki/Lamport_timestamps on each tuple, which is used to prevent update collisions between multiple sources of information. The version is assigned to a tuple by inspecting whether a triple with the same subject and same predicate has been seen before by the current node; if it has, the new tuple is assigned one version higher than the latest seen tuple instance. A Count-Min-Sketch filter is used to store seen tuple versions for retrieval efficiently.

Any ingested tuple, whether it is ingested locally or received from another NIAS node, is encrypted and becomes the payload of a message. The message adds the following metadata:

* The Context of the data object: this acts as a semantic namespace for the triple, and ensures that it is interpreted consistent with a particular information model and business requirement. All SIF data objects, for example, are decomposed into tuples labelled with a SIF context.
* The Namespace: the public key on the network of the owner of the context. Used to authorise adding tuples to a context.
* The Sender ID: the public key on the network of the original sender of the tuple. Used to determine the authorisation to access the payload in a context, in conjunction with Namespace. (The context owner has to have approved the sender to add tuples to their context.)
* The Dispatcher ID: the public key on the network of the current node sending the tuple. Used to encrypt the tuple for transmission.

All the available data about a single entity in a given context is gathered by querying all triples with the same subject. Graph traversal of the triples allows entities with an identifier in common to be identified and aggregated, which makes it possible to do crosswalks across different standards.

## Write Model: Stream
NIAS relies on a streaming server as its write model and its internal bus. All data transformations in NIAS (such as privacy filtering, format changes, and tuple decomposition) are treated as output streams spawned from input streams, which can in turn feed into other data transformations. Streams need to be logged and rewindable, in order to deliver the benefits of the **Command Query Responsibility Segregation (CQRS)** design pattern (https://martinfowler.com/bliki/CQRS.html) -- segregating data reads from data writes, and not requiring them to be kept in constant synchronisation, which increases the efficiency of throughput.  

Any data ingested into NIAS is fed into an initial data stream, which feeds into other downstream processing. NIAS already employs ancillary streams associated with the ingest stream, to provide approval handing, transaction handling, data chunking, and data ordering.

The constant stream of updates to the state of data makes it impractical to insist that the data be internally consistent with referential integrity at all times. Streaming instead dispenses with the need for constant referential integrity checks, and instead works to an expectation of eventual concurrency: the data is monitored periodically to check whether there are still integrity issues, and is timestamped as stable when those issues are resolved. Again, this means that throughput is much faster than in conventional systems. The very small payload size on streams (individual records, individual triples) improves throughput even further.

Apache Kafka is the best known stream server, but we have found problems with Apache Zookeeper that compromise its stability. We have used **NATS.io** (https://nats.io) as the streaming server for NIAS with success.

## Read Models

The write model encodes incoming information in a deliberately shallow fashion: the tuples are kept very close to their source encoding, and do not allow multiple tuples with the same SP but different O.


NIAS has been pursuing graph databases such as Redis instead, in which triples are represented by convention (subject is a node, objects are all nodes related to the subject, predicates are sets of nodes, as a way of labelling graph edges).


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

The discussion in https://github.com/nsip/nias3/wiki/Achieving-consistency-for-distributed-data has more on the theory behind how synchronisation is achieved, and how this informs the selection of data used in exchange between nodes.  

## Network

A NIAS node joins a peer-to-peer network of NIAS by announcing its availability through gossip. Other nodes can request access to it, by requesting authorisation; authorisation may be specific to contexts of data (e.g. different consortia of vendors, different use cases). The node then broadcasts its state metadata on gossip, in the form of Lamport clock timestamps. The acceptance or rejection by other nodes of the node's content would also be broadcast on gossip, and can be used by receiving nodes to undo updates received from it. 

Any two nodes may also need to compartmentalise their data exchanges according to context, and may not initiate synchronisation if the contexts they have in common do not have any updates. That means that nodes would have a different timestamp for each context they operate with, established by segmenting the data they have. 


## Pull Data
Synchronisation will take the form of update operations on triples in a feed-which should look identical to the triples update operations that are already being fed into the node's NATS stream as it breaks ingested records down into triples internally. The ingest and synchronisation feeds into NIAS will be treated identically, with backoff in order to allow rollback, and will be subject to the same internal consistency checks.

The synchronisation mechanism is always a pull for information, and not a push; nor do nodes need to listen for updates as a discrete activity (the gossip protocol automates that); this alleviates the burden on nodes having to do networking operations. A request to synchronise can be satisfied by any node on the network that has more recent state, so long as they authorise the receiver to synchronise; that means that no one none needs to be burdened more than the others.

We expect that nodes will join the peer-to-peer network opportunistically, rather than staying online all the time. Nodes will publish state updates whenever is most convenient to them, and will be able to synchronise based on state periodically, without having to manage reconciliations constantly.

We will be looking to use **Jepsen** (https://github.com/jepsen-io/jepsen) as the test harness for the peer-to-peer network.

# Security
## Encryption
NIAS in a peer-to-peer network will be transacting sensitive data, without the centralised controls familiar in an enterprise server/client setup; so payloads will need to be encrypted as a matter of course. 

* SSB has built-in support for public key encryption, which affords the most control over interactions, and which allows data to be broadcast but targeted at a single recipient. Each node has a private and a public key. Whenever two nodes synchronise, the sending node decrypts the payload using its private key, and encrypts the payload using the recipient's public key.
* Mesh uses shared-key encryption, which has a greater presumption of goodwill between nodes, and that they will not leak the shared key to third parties (or other nodes). 

## Privacy
NIAS will implement privacy filtering on the data it makes available, in line with the increased focus on privacy around SIF. While NIAS can implement privacy filtering based on SIF content, a more general solution is to implement privacy filtering on individual subjects, objects and predicates, so that downstream content in any object model is filtered in the same way.

## Integrity
Because data is transmitted without centralised control on a peer-to-peer network, data is more susceptible to a man-in-the-middle attack-even if the data is encrypted. Tampering can be warded off through the use of digital signatures, which can be confirmed even with an encrypted payload. SSB in particular uses a notion of a sigchain (https://keybase.io/docs/sigchain) to establish the provenance of messages: each message contains a sequence number and the digital signature of the preceding message sent from the same node. If the digital signature of the message cannot be verified, the payload is rejected.

A sigchain is attached to every message on the network, including requests and responses authorising nodes to join the network. So while the contents of data exchanges are encrypted, every node on the network is made aware of what kinds of data exchanges (identified by context) are taking place between any two nodes: nodes exchanging data become accountable to the rest of the network.

At the level of the overall node integrity, blockchains can be used as a ledger of the metadata for each node, which then becomes open for audit, and which can be persisted as nodes go offline, without needing to persist the entire data model. Blockchains can also be used to refresh the public key authorisations to nodes on the network.

## Offloading
The increasing concern with individuals being able to control their own data in general, and the ongoing need to cater for student mobility in particular, means that there will be increasing call for data about an individual to be exported for release to that individual, in a digital form that will permit it to be reingested elsewhere-but which is also accessible for scrutiny by the individual. NIAS will explore the use of **Perkeep** (https://en.wikipedia.org/wiki/Perkeep) as a personal data store.

# Implementation

The following diagram captures the desired functionality of the peer-to-peer component of NIAS3 as a state machine, with candidate components nominated for different states.

![Design spec diagram](https://raw.githubusercontent.com/nsip/nias3/master/nias3%20state%20analysis%20MESH.png) 

In the first instance, we will be proceeding with an implementation based on Mesh for all Gossip components. Default Golang libraries will be used for encryption and digital signatures. Custom code will need to be written for:

* managing authorisation
* the boundary function
* establishing the local state vector (most recent Lamport timestamp, as recovered from stream log or hexastore, and authorisations)
* extracting relevant update transactions from the stream log

All of these look to be very light-weight to implement.