### Steps
The methodology are exactly the same as the ![Wordpress](./Tuning-Process-of-OSS-Performance-Wordpress.md).

### Reference Result

Configuration: PARSA cluster node n125, Xeon X5670 @ 2.93GHz, 23GB DRAM

Zero-load latency: 20ms

Research target: web server container. 4 cores are assigned to the database server. 

Workload running over HHVM: Mediawiki.

The number of HHVM threads is also varied.

![](oss-mediawiki/1core.svg)

![](oss-mediawiki/2cores.svg)

![](oss-mediawiki/4cores.svg)

![](oss-mediawiki/8cores.svg)

