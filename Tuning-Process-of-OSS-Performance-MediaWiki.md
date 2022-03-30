### Steps
The methodology are exactly the same as the ![Wordpress](./Tuning-Process-of-OSS-Performance-Wordpress.md).

### Reference Result

Configuration: PARSA clusters, Xeon X5670 @ 2.93GHz, 23GB DRAM

Node n125: running database server, without any constraints.
Node n133: Running HHVM and siege. They are in different NUMA nodes. 

Zero-load latency: 27ms

Research target: web server container. No limitation for database.

Workload running over HHVM: Mediawiki.

The number of HHVM threads is also varied.

![](oss-mediawiki/1core.svg)

![](oss-mediawiki/2cores.svg)

![](oss-mediawiki/4cores.svg)

![](oss-mediawiki/6cores.svg)

