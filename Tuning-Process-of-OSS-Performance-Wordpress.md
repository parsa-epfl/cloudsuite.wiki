### Steps
- Fix the CPU frequency and config network. This step is required by the official to run the workload. 
- Isolate the database server (mariaDB), the web server (hhvm + nginx), and the client (siege) by making them run on different NUMA nodes/machines.
- Core assignment. Based on the research goal, you should only vary the number of cores of a specific server, while keeping other servers using a constant number of cores and not being the bottleneck of the system. 
- Measure the zero-load latency with only 1 client user thread. The zero-load latency should be similar when varying the number of cores used by any servers.
- Sweep the number of concurrent client users and record the throughput and the **average** latency. Different from the data caching workload where we can change the load randomly, the client can only generate a closed load. In this case, the average latency should go up linearly against the number of concurrent users. For more details, please check [Mark's slide](https://drive.google.com/file/d/1Ua9BEOwy4AFf4Wyl9atnHiFp8wWQaRr0/view).

### Artefact

https://github.com/Xusine1131/cloudsuite-tuning/tree/cs4/oss-performance

Not ready to be published, but can be useful for batching sweeping.

### Reference Result (HHVM)

Configuration: PARSA clusters, Xeon X5670 @ 2.93GHz, 23GB DRAM

Node n125: running database server, without any constraints.
Node n133: Running HHVM and siege. They are in different NUMA nodes. 

Zero-load latency: 23ms

Research target: web server container. No limitation for database.

Workload running over HHVM: WordPress, which is generally believed to have no pressure on the database, since most of the operations are read.

The number of HHVM threads is also varied.

![](oss-wordpress-hhvm/1core.svg)

![](oss-wordpress-hhvm/2cores.svg)

![](oss-wordpress-hhvm/4cores.svg)

![](oss-wordpress-hhvm/6cores.svg)


### Reference Result (FastCGI)

Configuration: PARSA clusters, Xeon X5670 @ 2.93GHz, 23GB DRAM

Node n125: running database server, without any constraints.
Node n133: Running FastCGI and siege. They are in different NUMA nodes. 

Zero-load latency: 23.9ms

Research target: web server container. No limitation for database.

We try to vary the number of threads that can be used by the FastCGI, but it does not influence the result.

![](oss-wordpress-fastcgi/1core.svg)

![](oss-wordpress-fastcgi/2cores.svg)

![](oss-wordpress-fastcgi/4cores.svg)

![](oss-wordpress-fastcgi/6cores.svg)


### Reference Result (FPM)

Configuration: PARSA clusters, Xeon X5670 @ 2.93GHz, 23GB DRAM

Node n125: running database server, without any constraints.
Node n133: Running FastCGI and siege. They are in different NUMA nodes. 

Zero-load latency: 23.5ms

Research target: web server container. No limitation for database.

![](oss-wordpress-fpm/1core-wordpress.svg)

![](oss-wordpress-fpm/2core-wordpress.svg)

![](oss-wordpress-fpm/4core-wordpress.svg)

![](oss-wordpress-fpm/6core-wordpress.svg)
