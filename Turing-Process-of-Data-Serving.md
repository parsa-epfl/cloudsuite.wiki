### Steps
- Fix the CPU frequency and config the network. Here we use the same configuration as the one we use on tuning HHVM workload. (Set CPU power mode to Performance, andd modify sysctl.conf to improve TCP socket reuse.)
- Deployed the workload. 
  - The Cassandra server is deployed on one socket
  - The YCSB client is deployed on another socket, occupying up to 6 cores, with 32 threads per core.
- Measure the zero-load latency. In our case, we observe an incomplete warm up effect: the latency results from applying the 100 rps load multiple times are different, and its result is stable after the third turns. 
- Sweep the number of cores in the server, and measure the throughput and load.

### Artefact

https://github.com/Xusine1131/cloudsuite-tuning/blob/cs4/data-serving/tuning.py

Not ready to be published (The load configuration file now is embedded in the script, and some functions including picking the workload is not decoupled from the code.). 

### Reference Result

Configuration: PARSA cluster n133, Xeon X5670 @ 2.93GHz, 23GB DRAM

Dataset size: 10GB, stored in the DRAM Filesystem.

Workload: A (50% Load, 50% Update), C (100% Load)

We highlight the region where both the server and the client is not overloaded and where the YCSB can be regarded as a open load generator. When the number of cores dedicated to the server is high, our load generator just cannot generate enough load to violate the 10x SLO. 

1 Server Core: 

![](data-serving/1server_10g_a.svg)

![](data-serving/1server_10g_c.svg)

2 Server Cores:

![](data-serving/2server_10g_a.svg)

![](data-serving/2server_10g_c.svg)

4 Server Cores:

![](data-serving/4server_10g_a.svg)

![](data-serving/4server_10g_c.svg)

6 Server Cores:

![](data-serving/6server_10g_a.svg)

![](data-serving/6server_10g_c.svg)

