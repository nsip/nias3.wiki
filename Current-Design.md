_For full details of the approach taken, and the motivation behind the product, refer to https://github.com/nsip/nias3/wiki/Design-specification-(historical). This document gives the design choices made for the current product, which diverge somewhat from the original specification._

# Motivation, Approach

These are unchanged from the original design specification.

# Components

## Overall Integration

The integration of components is slightly different to the original specification:

![Design spec diagram](https://raw.githubusercontent.com/nsip/nias3/master/NIAS%20Design%20Specification%202.png) 

Currently NIAS3 is distributed as two binaries. The Feed–Decompose flow and the Compose–Query flow for XML are distributed in the https://github.com/nsip/nias3 repository. The Streams–Store–Metadata–Security–Synchronisation flows are distributed in the https://github.com/nsip/nias3-engine repository, and the Compose-Query flow for JSON/GraphQL is expected to be included in that repository as well. 

The https://github.com/nsip/nias3 binary is effectively a SIF/XML REST interface into the tuple-based https://github.com/nsip/nias3-engine binary. Since streaming is handled within nias3-engine, the input to decomposition is raw XML within the nias3 client, rather than an incoming stream (though this will likely change back to stream-based processing, particularly for new modes of input). In addition, state information is being stored in the Hexastore.