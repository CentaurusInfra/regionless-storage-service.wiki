This post records and keeps track of brainstorm ideas smart caching of rkv.

Caching is a well understood technology in modern systems. In essence, caching keeps data that is originally served by remote servers in temporary place and serves consecutive requests without client fetching from the remote if the data is in the temporary storage.

## Purpose of smart caching
First of all, we need ask the question: what problem this smart caching is to solve?
* to optimize latency of clients???
  * what kinds of ops? read, list/watch, or ~~write~~?
  * what kinds of data? 
    * key(specific key, or filter-based selection), 
    * revisions (specific, range, or just the latest), 
    * value (or reference)

Smart caching of rkv will serve rkv clients with read-list-watch related ops, not write related. In CRUDLW terms, smart caching helps to speed up RLW, excluding CUD.

![smart-caching-overall](https://user-images.githubusercontent.com/16367914/188491272-d86ad738-4d33-4909-8b4f-97e14117d06f.jpg)

Smart caching service positions as an external system of rkv. Its purposes to reduce RLW latency of rkv clients.

Multiple smart caching services can be deployed, ideally at places close to clients.

## Features of smart caching
Smart caching cooperates with rkv client and rkv server,
* accepts rkv client request of RLW and returns response as if it was a rkv server 
  * before the caching is ready - request will be forward to rkv server and its response will be sent back;
  * when the caching is ready - request will be served by smart cache directly;

## Smart caching API
### Data API (RLW set)
<br/>same as rkv RLW API.
### Cache control API
<br/> not mandatory for client to work with smart caching service, but supplementary to provide hints(interests) if client knows for sure; cache service would leverage the hints to further increase cache efficiency.
<br/> Cache control API is client session based gRPC bi-directional protocol. Clients sends stream of cache hint messages, and service sends stream of status of cache hint processing. Until tear-down of a client session, cache service will strive to keep up with rkv data sources.
| cache hint message type | request message body | response status |
| --- | --- | --- |
| request to cache | key path, revision range | pending/ready |
| request to stop | key-path | ACK (OK) |
| query of cache | key path, revision range | pending/ready/none |

## Non-functional requirements
* Performance - caching is all about performance.With cached data in place, smart caching - if deployed at vicinity of clients - should respond read request in less than 1 ms latency on top of the network cost.
* Consistency - cache guarantees sequential eventual consistency only.
* Scalability - typical client has one smart cache service only; however, there exists multiple caches in whole system to serve clients of diverse locations. Smart caching should be able to scale to massive number of caches without bringing rkv system to its knee.

## Design proposal
// todo

## Papers that might be interesting
1. [Interest-based cooperative caching in multi-hop wireless network](https://core.ac.uk/download/pdf/234899272.pdf)
1. [Caching on the Move: A User Interest-Driven Caching Strategy for D2D Content Sharing](https://ieeexplore.ieee.org/abstract/document/8627946)