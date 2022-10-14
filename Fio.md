Notes on fio.

# NUMA
It is advisable to use the same NUMA node for the fio threads as the node that is used for the storage devices used.
This can be done with `numactl -N <x> -m <x> -C <x> fio ....` with x the node(s). However, while monitoring fio it was noticed that this is not always respected and threads spawned outside of the specified nodes. Therefore, it is recommended to set numa nodes from within fio (as well). This can be done with:
* numa_cpu_nodes: set the allowed NUMA nodes that fio can use for forks/threads.
* numa_mem_policy: set NUMA memory policy (m in numactl). You can try to use the default policy for a node, prefer using memory of one node, interleave nodes or bind nodes. In general bind is easier to reason about, because it limits fio to a few (or one) NUMA nodes.
For example, say the NVMe device you use, is on NUMA node 0. Then you can try `--numa_cpu_nodes=0 --numa_mem_policy=bind:0`.

# io_uring
Io_uring comes with a number of options, which can make a significant difference:
* hipri: use polling mode. In general, enable for fast devices.
* sqthread_poll: use a separate kernel thread for polling. This is easy to spot in e.g. `htop`. Each thread will require one extra kernel thread, so be careful with the number of available cores.
* sqthread_poll_cpu: define what cpu(s) to use for the kernel polling thread. This gives more fine-grained control over the kernel thread behaviour, but you need to be careful that you set it properly.
* fixedbufs: reuse buffers for direct I/O. Think about not needing to free/malloc each time. Not sure why this is not default.
*registerfiles: Register files beforehand, removing some overhead. 

# How to use ZNS within Fio
Fio allows for ZNS by setting `--zonemode=zbd`. Be careful, if you do not set this mode and use `--direct=0` the device will hang and you will have to wait very long for the device to become usable again or restart the machine.
So you always have to specify `--zonemode=zbd --direct=0` if you want to be safe. Then the device will be treated _like_ ZNS. Other ZNS modes like "strided" do exist, but are probably not what you want.
There are a few things to know about:
* You can NOT use a high queue depth for writes, unless you use a scheduler. When using QD>1 ensure that you the sheduler is `mq-deadline` and not `none`.
* You MUST reset zones manually before starting the test. This is not done by fio and fio will not know what to do. Fio does not keep track of zones that are already open. Therefore, it will think that fewer zones are open/active than truly are there. The result is that the max can be reached and threads will fail (sometimes silently).
* You can specify the maximum number of open zones manually with `max_open_zones`. This only is used from WITHIN Fio, so it is an arbitrary constraint, but can generally not be more than is allowed by the device. You can use this to force fio to use less zone. You can further limit this to each job with `job_max_open_zones`, so that some jobs will have access to less/more zones. You can also try to break the device by doing `--ignore_zone_limits=1`.
* You can try to use an ordinary block device like a ZNS device. Then you must set `max_open_zones`, but also the zone size and capacity `zonesize` `zonecapacity`.
* Reads are always a bit special. It is recommend to write before you read, because devices can be smart and ignore the request (if it is empty). This can be partially circumvented by setting `read_beyond_wp=1`. This allows reading the empty parts of zones as well.
* You can create GC like patterns. By default FIO only resets zones sporadically. In order, to be accurate to applications that use GC, this can be faked. You can set `zone_reset_threshold` to indicate the minimum treshold (lba to dataset size) before GC kicks in and `zone_reset_frequency` to control the frequency of resets (1/zone_reset_frequency).  
* There is a new unit. Use it, it makes your life easier. You can use a size unit for zones `z`, apart from only `%` and `K`,`M`,`G`. 

# Fio, ZNS and SPDK
When the SPDK plugin is used, ZNS can be used as well. SPDK comes with more options for zone devices, but there are some things to think about:
* You can not set a scheduler, so you can never write with QD > 1.
* You can use appends. SPDK is the only io_engine at the moment, that does so. With appends, you _can_ set QD > 1.
* You do not need to reset the zones of the device beforehand manually. There is an option `initial_zone_reset`. This operation resets all zones before the test starts and this will not be timed (and therefore not interfere).

# How does Fio use ZNS
Fio has something known as "zonemode". One of these modi is `zbd`, which is confusing. It is namely an in-house wrapper in fio instead. Internally it uses blkzoned.h from the kernel. Many parts of ZNS seem to be sort of emulated. We could only spot a few true ZNS-like actions.
Fio itself uses a sort of sub-engine that makes sure that it is valid ZNS. This allows using "ZBD" also from say libaio or io_uring. That is because fio does the actual zone management and makes sure a command is valid/invalid.

On a write or read fio itself makes sure that it is valid for ZNS. If a read passes a border, it is cut (yes really cut, not split!). If a write crosses a border idem. I/O is then aligned to the block size and internally fio maintains state for _each_ zone. That is the `wp`, its state, the capacity, etc. This allows storage engines to not care about ZNS at all. 

Still some zone management is needed. Fio does this on the background and wraps many calls by adding extra operations.
For example on file deletion, Fio might decide to reset the zone as well. And on a start, Fio needs to get the state from the device (report zone). How does Fio ZBD do each of the raw zone operations:
* Reset zone(s): this is done through blkzoned.h. It simply resets the zone.
* Open and close zones: this is very important. It does not actually do this explicitly! Internally Fio maintains a list of zone states. Zones are never truly closed or opened. Instead a zone is implicitly opened by e.g. writing. Therefore, you will not be able to measure close or open performance.
* Report zone: this is done 

In short, Fio has its own _custom_ ZNS behaviour. That is something to be aware of.
