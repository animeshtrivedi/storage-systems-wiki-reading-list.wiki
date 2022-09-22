#### WAL designs 
  * https://db.in.tum.de/~leis/papers/rethinkingLogging.pdf (see https://github.com/leanstore/leanstore) 
  * FoundationDB https://dl.acm.org/doi/abs/10.1145/3542700.3542707 
  * Append is Near, https://www.ssrc.ucsc.edu/media/pubs/8698b15f3152427d1285a995af615fbe7be26c7b.pdf
  * Black-box Concurrent Data Structures for NUMA Architectures https://cs.brown.edu/people/irina/papers/asplos2017-final.pdf 

#### Open questions 
  * https://dl.acm.org/doi/full/10.1145/3502846 - how does it differ from ZoneFS? 
  * How does the design differ from ZenFS use as a simple WAL, how does ZenFS uses append? 
  * 