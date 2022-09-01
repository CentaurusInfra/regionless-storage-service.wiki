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

## Features of smart caching
// todo

## Papers that might be interesting
1. [Interest-based cooperative caching in multi-hop wireless network](https://core.ac.uk/download/pdf/234899272.pdf)
1. [Caching on the Move: A User Interest-Driven Caching Strategy for D2D Content Sharing](https://ieeexplore.ieee.org/abstract/document/8627946)