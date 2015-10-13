# Distributed Systems
##[CAP THEOREM](https://en.wikipedia.org/wiki/CAP_theorem)
Availability is for any request received by a server will respond, instead of 'high availability'
* In practice, 'P' cannot be sacrificed
* Either lose 'A' : if the server cannot communicate to peer, stop serving requests
* Or lose 'C' : if the server cannot communicate to peer, still serving traffic but keep local changes for recovery (eventual consistency)