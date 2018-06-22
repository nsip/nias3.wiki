_For full details of the approach taken, and the motivation behind the product, refer to https://github.com/nsip/nias3/wiki/Design-specification-(historical). This document gives the design choices made for the current product, which diverge somewhat from the original specification._

# Motivation, Approach

These are unchanged from the original design specification.

# Components

## Overall Integration

The integration of components is slightly different to the original specification:

![Design spec diagram](https://raw.githubusercontent.com/nsip/nias3/master/NIAS%20Design%20Specification%202.png) 

Currently NIAS3 is distributed as two binaries. The Feed–Decompose flow and the Compose–Query flow for XML are distributed in the https://github.com/nsip/nias3 repository. The Streams–Store–Metadata–Security–Synchronisation flows are distributed in the https://github.com/nsip/nias3-engine repository, and the Compose-Query flow for JSON/GraphQL is expected to be included in that repository as well. 

The [nias3](https://github.com/nsip/nias3) binary is effectively a SIF/XML REST interface into the tuple-based [nias3-engine](https://github.com/nsip/nias3-engine) binary. Since streaming is handled within nias3-engine, the input to decomposition is raw XML within the nias3 client, rather than an incoming stream (though this will likely change back to stream-based processing, particularly for new modes of input). In addition, state information is being stored in the Hexastore.

## Feed

The system has a conventional SIF/REST endpoint, and a dropbox mode for ingesting content. The front end is not currently a full implementation of the SIF Infrastructure standard, and it does not implement authorisation & authentication, but it does support CRUD operations.

**Implementation Status**

* Implemented in nias3/webserver
* SIF Server: GET ONE, GET MANY, PUT ONE (with partial object replacement), PUT ONE (with full object replacement), POST ONE, DELETE ONE
* SIF Client: GET MANY
* Dropbox: SIF documents: Create

**To Do**

* Dropbox: SIF documents: Update
* Dropbox: Other formats
* SIF Server: Paging
* SIF Server: PUT MANY, POST MANY, DELETE MANY
* SIF Server: Authentication & Authorisation
* REST Server: Other formats

## Compose/Decompose

Mapping between tuples and SIF/XML takes place via the following tools:
* NSIP's [SIFXML2Go](https://github.com/nsip/sifxml2go) library, which maps between SIF/XML and Golang Structs
* Charles Banning's [MXJ](https://github.com/clbanning/mxj) library , which maps between Golang Structs and Golang Maps (via JSON), and between Golang Maps and individual leaf nodes of the map.

The triples generated out of a SIF/XML Object, and mapped back to XML, have the following structure:
* Context: "SIF" (may be refined at a later date)
* Subject: SIF/XML Object RefId
* Predicate: the MXJ dot-notated path from the Object map root to the object leaf node, for each leaf node in the map representation of an object. 
* Object: the leaf node value

NOTE: the predicate contains positional information for repeating elements in the map; e.g. `StaffPersonal.PersonInfo. OtherNames.Name[2].FamilyName`. The positional information is required in order to roundtrip the tuples for a hierarchical structure, e.g. to keep the Family Name and the Given Name for the second OtherNames entry together in the same container. This impedes the ability to use the predicate for triple queries, which should ignore the position of the leaf node in its container; triple queries will need to take place in a separate view model of the Hexastore contents, which strips out positional information.

NOTE: While it is possible to use the MXJ library in isolation to marshal and unmarshal triples into XML, we have noted in the [design specification](https://github.com/nsip/nias3/wiki/Design-specification-(historical)#composedecompose) that the default MXJ marshalling ignores element ordering, and therefore will not generate valid SIF/XML; hence the use of SIFXML2Go to marshal and unmarshal SIF/XML. Different modes of input may use MXJ directly, particularly for JSON instead of XML.

The nias3/xml2triples module communicates with Nias3-Engine via a REST API exposed by Nias3-Engine. HTTP may not be sufficiently performant for communication between two binaries deployed on the same machine, and may be replaced in future iterations by a more efficient channel, such as injection directly into the Nias3-Engine streaming service.

**Implementation Status**

* Implemented in nias3/xml2triples
* Mapping of SIF/XML to SIF Context triples
* Mapping of SIF Context triples to valid SIF/XML (with option to strip empty elements in output XML) 
* Communication of triples with Nias3-Engine via Nias3-Engine REST API

**To Do**
* Use of enhancements to the Nias3-Engine REST API (multiple objects per payload, restriction to context, flow control)
* Use of more efficient channel to Nias3-Engine
* Extension to generic XML, generic JSON, generic CSV

## Hexastore API

Nias3-Engine exposes an API which allows clients to feed tuples into the Hexastore (via streaming), and read tuples from the Hexastore (directly). The API is currently implemented in REST, and may change significantly in future operations. The API is not intended to be accessed by external clients.

The API currently consists of the following:


**Implementation Status**

**To Do**
* Use of more efficient channel than REST
* Restriction of queries to a nominated Context
* Multiple tuples in response payloads
* Authorisation and authentication