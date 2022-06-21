### Steps
The methodology are exactly the same as the ![Wordpress](./Tuning-Process-of-OSS-Performance-Wordpress.md).

### Reference Result (HHVM)

Configuration: PARSA clusters, Xeon X5670 @ 2.93GHz, 23GB DRAM

Node n125: running database server, without any constraints.
Node n133: Running HHVM and siege. They are in different NUMA nodes. 

Zero-load latency: 27ms

Research target: web server container. No limitation for database.

The number of HHVM threads is also varied.

![](oss-mediawiki-hhvm/1core.svg)

![](oss-mediawiki-hhvm/2cores.svg)

![](oss-mediawiki-hhvm/4cores.svg)

![](oss-mediawiki-hhvm/6cores.svg)

### Reference Result (FastCGI, PHP7)

Configuration: PARSA clusters, Xeon X5670 @ 2.93GHz, 23GB DRAM

Node n125: running database server, without any constraints.
Node n133: Running FastCGI and siege. They are in different NUMA nodes. 

Zero-load latency: 40.1ms

Research target: web server container. No limitation for database.

We try to vary the number of threads that can be used by the FastCGI, but it does not influence the result :(.

![](oss-mediawiki-fastcgi/1core.svg)

![](oss-mediawiki-fastcgi/2cores.svg)

![](oss-mediawiki-fastcgi/4cores.svg)

![](oss-mediawiki-fastcgi/6cores.svg)

### Reference Result (FPM, PHP7)

Configuration: PARSA clusters, Xeon X5670 @ 2.93GHz, 23GB DRAM

Node n125: running database server, without any constraints.
Node n133: Running FastCGI and siege. They are in different NUMA nodes. 

Zero-load: 37.9ms

Research target: web server container. No limitation for database.

![](oss-mediawiki-fpm/1core-mediawiki.svg)

![](oss-mediawiki-fpm/2core-mediawiki.svg)

![](oss-mediawiki-fpm/4core-mediawiki.svg)

![](oss-mediawiki-fpm/6core-mediawiki.svg)

