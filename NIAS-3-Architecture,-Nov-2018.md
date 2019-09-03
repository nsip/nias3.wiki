# Table of contents

* [Motivation](#motivation)
* [Approach](#approach)
* [Components](#components)
  *  [Feed](#feed)
  *  [Compose/Decompose](#compose/decompose)
  *  [State Management](#state-management)
  *  [Write Model: Stream](#write-model:-stream)
  *  [Read models](#read-models)
  *  [Query and API](#query-and-api)
* [Connectivity](#connectivity)
* [Synchronisation overview](#synchronisation-overview)
  *  [Push data](#push-data)
  *  [Network](#network)
* [Security](#security)
  *  [Encryption](#encryption)
  *  [Privacy](#privacy)
  *  [Integrity](#integrity)
  *  [Offloading](#offloading)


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
  * Synchronisation of data happens with a push model, which minimises the burden on the client to maintain state, guarantees currency, and minimises traffic. The management of queues and synchronisation is built into the network nodes, and the data streaming service in each node acts as both a read queue and a write queue; so queue management does not impose an additional impost on nodes, the way it does on conventional event/subscribe clients: nodes can delay processing the events they subscribe to until they are ready to.
7.	Participants need to be able to query data at more granular levels than is allowed by the object breakdown of the SIF data model.
  * The granular tuple model allows queries to be formulated independent of any object model: elements of disparate objects can be recombined to any read model required in a query. The identity of the source entities is preserved in the write model, which acts as the source of truth, and uses the entity identifier as the subject of all its associated tuples.
8.	Participants need assurance that sensitive data has not been tampered with.
  * All transfers of tuples between nodes use digital signatures to guarantee data integrity: these will immediately alert participants to man-in-the-middle attacks, as well as straightforwardly establishing data provenance. All transfers of tuples between nodes are simultaneously encrypted with the public key of the intended recipient node: that also guarantees that traffic on the network cannot be read by parties it is not intended for.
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
* Other NIAS3 nodes on the network; see discussion on *Connectivity* below.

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

TODO: The Lamport clock on tuples may be implemented differently in future versions.

Any ingested tuple, whether it is ingested locally or received from another NIAS node, is encrypted and becomes the payload of a message. The message adds the following metadata:

* The Context of the data object: this acts as a semantic namespace for the triple, and ensures that it is interpreted consistent with a particular information model and business requirement. All SIF data objects, for example, are decomposed into tuples labelled with a SIF context.
* The Namespace: the public key on the network of the owner of the context. Used to authorise adding tuples to a context.
* The Sender ID: the public key on the network of the original sender of the tuple. Used to determine the authorisation to access the payload in a context, in conjunction with Namespace. (The context owner has to have approved the sender to add tuples to their context.)
* The Dispatcher ID: the public key on the network of the current node sending the tuple. Used to encrypt the tuple for transmission.

All the available data about a single entity in a given context is gathered by querying all triples with the same subject. Graph traversal of the triples allows entities with an identifier in common to be identified and aggregated, which makes it possible to do crosswalks across different standards.

## Write Model: Stream
NIAS relies on a streaming server as its write model and its internal bus. All data transformations in NIAS (such as privacy filtering, format changes, and tuple decomposition) are treated as output streams spawned from input streams, which can in turn feed into other data transformations. Streams need to be logged and rewindable, in order to deliver the benefits of the **Command Query Responsibility Segregation (CQRS)** design pattern (https://martinfowler.com/bliki/CQRS.html) -- segregating data reads from data writes, and not requiring them to be kept in constant synchronisation, which increases the efficiency of throughput.  

Any data ingested into NIAS is fed into an initial data stream, which feeds into other downstream processing. NIAS already employs ancillary streams associated with the ingest stream, to provide approval handing, transaction handling, data chunking, and data ordering. Because it is a stream, no data is ever deleted from the stream; deletion requests for tuples, as seen, are treated additively as an update to the given Subject–Predicate pair, with an empty Object value.

The constant stream of updates to the state of data makes it impractical to insist that the data be internally consistent with referential integrity at all times. Streaming instead dispenses with the need for constant referential integrity checks, and instead works to an expectation of eventual concurrency: the data is monitored periodically to check whether there are still integrity issues, and is timestamped as stable when those issues are resolved. Again, this means that throughput is much faster than in conventional systems. The very small payload size on streams (individual records, individual triples) improves throughput even further.

The project uses **NATS.io** (https://nats.io) as its underlying messaging server; it has been chosen as a more lightweight counterpart to Apache Kafka. The project uses **Liftbridge** (https://github.com/liftbridge-io/liftbridge) as the streaming layer over NATS; Liftbridge offers a performant API interface to streams, which preserves message ordering and copes with disruptions to connectivity.

## Read Models

The write model encodes incoming information in a deliberately shallow fashion: the tuples are kept very close to their source encoding, and permit only one object (= value) for each context (= namespace), subject (= "document"), and predicate (= key). In order to deliver business value, the tuples need to be recombined into information structures relevant to the questions that will be asked by the business. This is done by having different subscribers subscribe to the stream of tuples, and formulate their own read models based on those tuples. The read models are continuously updated as more tuples arrive, or are deleted.

Read models can take various forms as required by the business, and as the business is able to support: they can include graph databases (which are close to the source tuple representation, and readily allow crosswalks of different models), time series databases (which can capture the changes in tuple value efficiently over time), triple stores (which canonically map the tuple predicates to target ontologies, potentially adding intermediate modes), document databases (which reinflate the tuples into the objects they constitute), and relational databases. 

There are two core read models included with NIAS:

* The Hexastore (http://www.vldb.org/pvldb/1/1453965.pdf) stores the source tuples with all six permutations of subject, predicate and object as its keys. It is optimised for fast retrieval of tuples, and can be used as a simple, unopinionated graph database layer over the write model. Deleted tuples are tombstoned (http://thelastpickle.com/blog/2016/07/27/about-deletes-and-tombstones.html), and their Hexastore search keys are removed. The Hexastore is realised as a simple commodity key-value store, for performance.
** TODO: In nias3, I had already replaced at least some Hexastore queries with Influx queries, and I note that n3-transport only includes Influx. Do we want to remove the Hexastore from the distro?
* The InfluxDB time series database (https://www.influxdata.com) also stores the source tuples, in a time series database, so that the history of changes to tuples can be recovered easily. It can be used as a simple, unopinionated time series layer over the write model. 

The Hexastore and Time Series databases included with NIAS do not alter the information model of the tuples, but nothing prevents users adding different read models using the same technology, but with more opinionated mapping of tuples.


## Query and API
NIAS will continue to support REST protocols such as SIF for querying the data held on the node as triples; a critical use case for NIAS is to substitute SIF servers in contexts that cannot use them, but with clients maintaining their existing SIF setups. For that reason, NIAS needs a SIF/REST API (which is CRUD), and access to a read model that reconstructs the current state of SIF objects from the tuples in the node. (This has already been implemented in MongoDB, InfluxDB, and the NIAS Hexastore.)

However, NIAS is not committing to CRUD APIs, or to highly granular RESTful queries, as the main mechanism for it to expose data. Not only is REST inefficient in forcing the user to navigate a large number of objects, but CRUD REST is also tightly bound to particular information models, and can easily get in the way of the flexibility needed to expose heterogeneous read models, solving different kinds of business problem, across the same API interface. Instead, NIAS uses GraphQL (http://graphql.org) to define the queries it exposes in a public contract, and to make the data model it exposes specific to those queries, rather than to an underlying unified data model. Different queries will be addressed to different read models, depending on which read model best responds to the needs of that query; but the GraphQL view of queries will isolate the user from this.

While the predefined queries restrict the user's flexibility in what they can query, the API offers a much more straightforward way of clients accessing rich, crosswalked data, while reducing payload traffic and the need to replicate source data locally before interrogating it. Predefined queries are particularly appropriate for corporate customers, who will except reports out of NIAS. Queries can also be shared among node participants, since they are part of an open source infrastructure.

# Connectivity
## Synchronisation Overview

Synchronisation between nodes takes the following steps:
* Each node formulates metadata about the currency for each of its triples, based on Lamport clocks
* Each node pushes any updated triples it has to all other nodes authorised to receive that triple (based on the triple context). 
  * These triple updates capture the notion of triple deletion or triple addition, with update interpreted as overwriting a previous triple with a different object value. Because they are atomic, the updates do not capture any notion of patching.
* Each node receives a stream of triples as updates from other nodes.
* Triples are only updated in local state based on Lamport clocks, so that the most recent state of the triple wins.
* The goal of the synchronisation operations is for all nodes to have strong eventual consistency: if any two nodes receive the same set of updates, they will end up in the same state. The peer-to-peer network aims to ensure that all nodes eventually receive the same set of updates.

The discussion in https://github.com/nsip/nias3/wiki/Achieving-consistency-for-distributed-data has more on the theory behind how synchronisation is achieved, and how this informs the selection of data used in exchange between nodes.  

## Network

A NIAS node joins a peer-to-peer network of NIAS by requesting access to specific contexts, which delimit particular topics of data exchange (e.g. different consortia of vendors, different use cases); a node can belong to more than one context. Permission is requested of the context owner, which is an existing node on the NIAS network; successful grants of authorisation to contexts are published to the network through a separate approvals stream. Removal of authorisation is published to the same stream. The node's public key is used to identify it for access provision, as well as to encrypt and digitally sign data intended for it. 

In future version of NIAS, removal of authorisation for a node may result in rescinding any updates that have originated in that node.

## Push Data
Synchronisation takes the form of update operations on triples in a feed-which should look identical to the triples update operations that are already being fed into the node's data stream, as it breaks ingested records down into triples internally. The ingest and synchronisation feeds into NIAS are treated identically, with backoff in order to allow rollback, and are subject to the same internal consistency checks.

The synchronisation mechanism is always a push of information, done via a dispatcher, which coordinates pushes to all nodes in a context, with a dedicated worker for each node. Each dispatcher pushes out tuples belonging to a context to all nodes that it knows belong to that context, as established through the separate approvals stream. Collisions are averted through Lamport clocks on each tuple: if a tuple has already been received from one node, the same node received from another node will be ignored, as it will end up having the same Lamport clock (so it is known not to represent an update of information.) The push model means that all nodes are actively engaging with the network when online, but it also reduces the amount of data that needs to be transmitted, as no polling or establishing of synchronisation requirements is needed.

Nodes are able to join the peer-to-peer network opportunistically, rather than staying online all the time: the Liftbridge infrastructure persists queues of data to be sent out to particular nodes, so that they will receive them only when they are online and ready to consume them.

gRPC is the default mechanism for dispatchers to push updates to other nodes on the network. The default configuration of the network is peer-to-peer, although context ownership can be used to drive a hub-like topography, with all updates received at a central point. The Tendermint (https://tendermint.com) blockchain is available as an alternative mechanism for dispatchers, to allow more decentralised data exchange while preserving security and state consistency. Tendermint sets up and configures a blockchain for NIAS dispatchers to interact with; the business logic around that blockchain is abstracted out into Tendermint's Application BlockChain Interface (ABCI), as a separate API.

# Security
## Encryption
NIAS in a peer-to-peer network transacts sensitive data, without the centralised controls familiar in an enterprise server/client setup; so will need to be encrypted as a matter of course. NIAS adopts public key encryption, which affords the most control over interactions, and which allows data to be broadcast but targeted at a single recipient. Each node has a private and a public key. Whenever two nodes synchronise, the sending node decrypts the payload using its private key, and encrypts the payload using the recipient's public key.

NIAS applies encryption at very fine granularity: every tuple is encrypted. For that reason, encryption needs to be highly performant. NIAS uses the NaCl (https://github.com/kevinburke/nacl) library for encryption. 

## Privacy
NIAS will implement privacy filtering on the data it makes available, in line with the increased focus on privacy around SIF. While NIAS can implement privacy filtering based on SIF content, a more general solution is to implement privacy filtering on individual subjects, objects and predicates, so that downstream content in any object model is filtered in the same way.

## Integrity
Because data is transmitted without centralised control on a peer-to-peer network, data is more susceptible to a man-in-the-middle attack-even if the data is encrypted. Tampering can be warded off through the use of digital signatures, which can be confirmed even with an encrypted payload. The NaCl library is used to generate simultaneously digital signatures and encryption for each tuple to be sent to a node.

TODO: Are we still going to use sigchains? "A sigchain (https://keybase.io/docs/sigchain) is used to establish the provenance of messages: each message contains a sequence number and the digital signature of the preceding message sent from the same node. If the digital signature of the message cannot be verified, the payload is rejected. A sigchain is attached to every message on the network, including requests and responses authorising nodes to join the network. So while the contents of data exchanges are encrypted, every node on the network is made aware of what kinds of data exchanges (identified by context) are taking place between any two nodes: nodes exchanging data become accountable to the rest of the network."

## Offloading
The increasing concern with individuals being able to control their own data in general, and the ongoing need to cater for student mobility in particular, means that there will be increasing call for data about an individual to be exported for release to that individual, in a digital form that will permit it to be reingested elsewhere-but which is also accessible for scrutiny by the individual. NIAS will explore the use of **Perkeep** (https://en.wikipedia.org/wiki/Perkeep) as a personal data store.
