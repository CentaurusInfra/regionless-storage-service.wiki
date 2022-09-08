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
* accepts rkv client request of RLW and returns response as if it was a rkv server (after the caching is ready);
* accepts rkv client request of opening/closing interests, and responds the status of cached data of interests;

## Smart caching API
### RLW set
<br/>same as rkv RLW API.
<br/>key MUST be expressed as interesting and cache status is ready; otherwise 501(not registered as interest) or 503 (cache not ready) is returned.
### Interest set
<br/> HTTP restful style
* Opening interest
  * request: 
    <br/>  PUT /interests
    <br/>      body {"key-path":"full-or-partial-key-path", "rev-from":"optional-current-rev-default", "rev-to":"optional-latest-default"}
  * response:
    <br/>  201 interest-id

* Querying interest cache status
<br/> GET /interests/{interest-id}
      <br/> response: 200, body {"status": "ready" | "pending"}; or 404 if not exists or deleted

* Renewing interest
<br/> PUT /interests/{interest-id}
      <br/> body: optional, e.g. {"expire-after": "30s"}

* Closing interest
<br/> DELETE /interests/{interest-id}

## Design proposal
// todo

## Papers that might be interesting
1. [Interest-based cooperative caching in multi-hop wireless network](https://core.ac.uk/download/pdf/234899272.pdf)
1. [Caching on the Move: A User Interest-Driven Caching Strategy for D2D Content Sharing](https://ieeexplore.ieee.org/abstract/document/8627946)