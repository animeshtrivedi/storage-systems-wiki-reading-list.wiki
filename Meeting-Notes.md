# Meeting Notes

## 23 Sep, 2022

### Wiebe

Use page table to accelerate metadata lookup for small tables.

Filesystem metadata can be stored in NVM storage, then metadata lookup does not need to access the disk.

### Niels

Benchmarking time-series databases.

Time-series database benchmarking: SciTS: A Benchmark for Time-Series Databases in Scientific Experiments and Industrial Internet of Things

Google's in memory time-series database: Monarch: Google’s Planet-Scale In-Memory Time Series Database

### Nick

F2FS on ZNS

Track the location of files on ZNS device. (Custom printk to log file locations etc.)

File classifications:

* Static: Initial write (Warm)
* Dynamic: After GC (if not updated, cold)
* Use hints(fcontorl)


Q: What if a bad classification is chosen?

With RocksDB:

* What hints are used, at what level the hints are passed?
* Classification of DB files.
* Is other info passed down, such as flags?

Q: What is the classification before BG GC and after BG GC?

Q: What does the layout look like? where do the different files end up?

Q: Overall goal to answer: When does the passing of better hints at file creation time benefit the performance

Q: What other application can be used to test the files ystem's performance?

## Storage Meeting Notes Oct 7

### Niels

Influx DB: https://cs.ulb.ac.be/public/_media/teaching/influxdb_2017.pdf. Store arrays in rows.

ClickHouse DB has better performance.

Facebook 2015: Hbase

Use B+ tree? Where to build the tree?

Deploy the databases mentioned above and run benchmarks.

### Weibe

(TODO: Find the paper) Use tree structure to find a file.

User-space file systems are easier to implement and debug. So try 

ufs exposes a set of calls to user space, and a large par of it is implemented in user space, such as page tables. A possible solution is to expose kernel API to user space.

Implement fs in user space as much as possible?

TODO: Make a slide in two weeks, one or two page.

### Nick

File allocation for RocksDB: Check wiki page for detailed description.

There are 6 lifetime hints, only 3 are used: short, medium, extreme for hot, warm and cold.

SST structures ends in different segments(cold or warm segment). Check what and where happens(In rocks DB or f2fs?).

Hints:

* Hotness classfication
* Lifecycle

### Krijn

Test SPDK performance on ZNS, use callback for trace.

Use BPF: Check te wiki doc for more details.

## Nov 11

### Niels

draft for intor, background.

Find more papers on stream processing.

### Nick

two-- more hot data setcion, round robin by block, implemented.

round robin with number, no good results.

512 qd 4k, 4g file

### weibe

spearation of the fs design,

hashtable logging strucuters, kernel base

some papers about hashing structures

next week: finsh deisgn section, more papers, about metadata, atomic 

how to ensure mmap in kernel

paper about: failure atomic

hotstorage 2022 bye block and hello byte? (Check the exact name later)

### Peter

Implement

latency test: host -> dpu 187 us  dpu-nfs 133 us

git rep: micro-arch benchmark

search for pci latency

Design Guidelines for High Performance RDMA Systems ATC16

### Krijn

Test lower frame work, how many write are happening

something are wrong

without buffering, 

may be inefficient buffering

set up of bpf and spdk

### Zebin

realated work

