# Achieving consistency for distributed data 
## CRDT 
NIAS can be run as a peer-to-peer network of nodes, with the information on each node replicating that on the others. This eliminates the need for complex server/client or event/subscribe protocols; but nodes still need to synchronise their data efficiently and automatically. Significantly, because there is no master node in the configuration, the nodes will not necessarily have the same synchronised information at the same time. They will however have **eventual consistency** (https://en.wikipedia.org/wiki/Eventual_consistency): updates will propagate across the node network, so that the data on each node will converge into being consistent. The updates also need to avoid conflict between updates as different sources of truth attempt to update the same data (i.e. the data on each node is a **conflict-free replicated data type (CRDT)** (https://en.wikipedia.org/wiki/Conflict-free_replicated_data_type). This requires **strong eventual consistency**: if two nodes receive the same set of updates, they will end up in the same state. 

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

A NIAS node joins a peer-to-peer network of NIAS by announcing its availability through gossip. Other nodes can request access to it, by requesting authorisation; authorisation may be specific to contexts of data (e.g. different consortia of vendors, different use cases). The node then broadcasts its state metadata on gossip, in the form of Lamport clock timestamps. The acceptance or rejection by other nodes of the node's content would also be broadcast on gossip, and can be used by receiving nodes to undo updates received from it. 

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