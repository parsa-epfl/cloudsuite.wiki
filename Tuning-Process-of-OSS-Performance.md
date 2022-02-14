### Steps
- Fix the CPU frequency and config network. This step is required by official to run the workload. 
- Isolate the database server (mariaDB), the web server (hhvm + nginx), and the client (siege) by making them running on different NUMA nodes / machines.
- Core assignment. Based on the research goal, you should only vary the number of cores of a specific a server, while keeping other servers using constant number of cores and not being the bottleneck of the system. 
- Measure the zero-load latency with only 1 client user threads. The zero-load latency should be similar when varying the number of cores used by any servers.
- Sweep the number of concurrent client users and record the throughput and the **average** latency. Different from the data caching workload where we can change the load randomly, the client can only generate closed load. In this case, the average latency should goes up linearly against the number of concurrent users. For more details, please check [Mark's slide](https://drive.google.com/file/d/1Ua9BEOwy4AFf4Wyl9atnHiFp8wWQaRr0/view).

### Artefact

https://github.com/Xusine1131/cloudsuite-tuning/tree/cs4/oss-performance

Not ready to be published, but can be useful for batching sweeping.

### Reference Result

Configuration: PARSA cluster node n125, Xeon X5670 @ 2.93GHz, 23GB DRAM

Zero-load latency: 16ms

Research target: web server container. 4 cores are assigned to the database server. 

Workload running over HHVM: wordpress, which generally believe should have no pressure on the database, since most of the operations are read.

Number of HHVM threads is also varied.

![](oss-performance/1core.svg)

![](oss-performance/2cores.svg)

![](oss-performance/4cores.svg)

![](oss-performance/8cores.svg)

Notes:
- Experiments assigning more than 1 core to web server did not attain the point where 10x SLO is violated. More loads are necessary.
- Experiments with 8 cores assigned to web server exhibits a non-proportional peak throughput. Currently doubting that the database server can be a bottleneck.


