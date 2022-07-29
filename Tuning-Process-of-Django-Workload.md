## Steps
- Fix the CPU frequency and config the network. Here we use the same configuration as the one we use on tuning HHVM workload. (Set CPU power mode to Performance, andd modify sysctl.conf to improve TCP socket reuse.)
- Application deployment:
  - Memcache: n120, NUMA 0
  - Cassandra: n121, NUMA 0
  - uWSGI (Web server): n125, NUMA 1
  - Graphite (Monitor): n125, NUMA 0
  - Siege (Load generator): n133, NUMA 0
- Sweep the number of concurrent users and measure both the throughput and latency.

## Reference Result

Configuration: PARSA cluster, Xeon X5670 @ 2.93GHz, 23GB DRAM

Operation ratio:
  - feed_timeline:26%
  - timeline:25%
  - bundle_tray:25%
  - inbox:19%
  - seen:5%

Zero-load latency: 0.03s

1 Server Core:

![](django-workload/1cpu.svg)

2 Server Cores:

![](django-workload/2cpu.svg)

4 Server Cores:

![](django-workload/4cpu.svg)

6 Server Cores:

![](django-workload/6cpu.svg)