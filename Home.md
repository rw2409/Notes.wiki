# Distributed Systems
##[CAP THEOREM](https://en.wikipedia.org/wiki/CAP_theorem)
Availability is for any request received by a server will respond, instead of 'high availability'
* Either lose 'A' : if the server cannot communicate to peer, stop serving requests
* Or lose 'C' : if the server cannot communicate to peer, still serving traffic but keep local changes for recovery (eventual consistency)
* Or lose 'P': the node has to to be there, therefore not tolerant to network partition. In practice, 'P' cannot be sacrificed

##[CONSISTENT HASHING](https://en.wikipedia.org/wiki/Consistent_hashing)
* Requirement: When one of many cache notes is removed from fleet, not all cache keys need a remap
* Implementation: Circular Hashing (Map key to a circle range)

##AWS Solutions?
* Dynamo
* SQS
* SWF
* S3