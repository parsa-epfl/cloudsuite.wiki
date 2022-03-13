### Steps
The methodology are exactly the same as the ![Wordpress](./Tuning-Process-of-OSS-Performance-Wordpress.md).


### Log

On running, one error message in the log:

```
PHP Fatal error:  Uncaught Error: Class 'DOMDocument' not found in /tmp/hhvm-nginx5aJUeQ/drupal-8.0.0-beta11/core/lib/Drupal/Component/Utility/Ht
ml.php:286
```

However, the sanity check did pass. 

### Reference Result (With Page Cache)

Configuration: PARSA cluster node n125, Xeon X5670 @ 2.93GHz, 23GB DRAM

Zero-load latency: 3.1ms

Research target: web server container. 4 cores are assigned to the database server. 

Workload running over HHVM: Drupal8 with Page Cache.

The number of HHVM threads is also varied so that the maximum throughput is found.

![](oss-drupal8-page-cache/1core.svg)

![](oss-drupal8-page-cache/2cores.svg)

![](oss-drupal8-page-cache/4cores.svg)

![](oss-drupal8-page-cache/8cores.svg)


### Reference Result (Without Page Cache)

Same configuration as the one enabling page cache.

Zero-load latency: 27.3ms


![](oss-drupal8-no-cache/1core.svg)

![](oss-drupal8-no-cache/2cores.svg)

![](oss-drupal8-no-cache/4cores.svg)

![](oss-drupal8-no-cache/8cores.svg)




