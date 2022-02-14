### Steps
- Fix the CPU frequency of the machine that will run the data caching server. Follow this [link](https://github.com/facebookarchive/oss-performance/blob/master/cpufreq.md). 
- Isolate the server and client containers. E.g. If you have a dual-socket system, bind the server container to one NUMA node, and the client container to another NUMA node.
- Set a proper number of cores to the server container.
- Measure the zero-load latency by applying a small load (around 1000 rps). The zero-load latency should be similar when varying the number of cores used by the server.
- Sweep the load and record the throughput and latency on each applied load. Usually, 100x zero latency is the range we are interested in.

### Artefact

https://github.com/Xusine1131/cloudsuite-tuning/tree/cs4/data-caching

Not ready to be published, but can be useful for batching sweeping.

### Reference Result

Configuration: PARSA cluster node n125, Xeon X5670 @ 2.93GHz, 23GB DRAM

Zero-load latency: 100us.

1 Server Core: 10x SLO: 72K rps; 20x SLO: 84K r/s; 50x SLO: 122K rps

![](data-caching/1core.svg)

2 Server Cores: 10x SLO: 150K rps; 20x SLO: 180K r/s; 50x SLO: 290K rps

![](data-caching/2cores.svg)

4 Server Cores: 10x SLO: 300K rps; 20x SLO: 375K r/s; 50x SLO: 475K rps

![](data-caching/4cores.svg)

8 Server Cores: 10x SLO: 300K rps; 20x SLO: 380K r/s; 50x SLO: between 450K rps to 460K rps. Peak throughput appears 500K rps.

![](data-caching/8cores.svg)

12 Server Cores: 10x SLO: 350K rps; 20x SLO: 435K r/s; 50x SLO: between 475K rps to 485K rps. Peak throughput appears 500K rps.

![](data-caching/12cores.svg)

