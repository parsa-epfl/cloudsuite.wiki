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

Zero-load latency: 4.9ms

Research target: web server container.

Workload running over HHVM: Drupal8 with Page Cache.

The number of HHVM threads is also varied so that the maximum throughput is found.

![](oss-drupal8-page-cache/1core-pc.svg)

![](oss-drupal8-page-cache/2core-pc.svg)

![](oss-drupal8-page-cache/4core-pc.svg)

![](oss-drupal8-page-cache/6core-pc.svg)


### Reference Result (Without Page Cache)

Same configuration as the one enabling page cache.

Zero-load latency: 52ms


![](oss-drupal8-no-cache/1core-nc.svg)

![](oss-drupal8-no-cache/2core-nc.svg)

![](oss-drupal8-no-cache/4core-nc.svg)

![](oss-drupal8-no-cache/6core-nc.svg)




