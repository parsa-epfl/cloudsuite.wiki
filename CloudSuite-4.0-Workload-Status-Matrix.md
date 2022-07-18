:heavy_check_mark:: Done  :heavy_multiplication_x::Failed  :construction:: Not Supported  :running::Being Tested

Benchmark|Build on x86|Run on x86|Build on ARM|Run on ARM|Build on RISC-V|Run on RISC-V|Load generator|Tuned?|Automated|Measurement| QFlex
-|-|-|-|-|-|-|-|-|-|-|-
data-analytics|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:x:(#330)|-| No|:heavy_check_mark:|:heavy_multiplication_x:
data-caching*|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:| open | [Link](https://github.com/parsa-epfl/cloudsuite/wiki/Tuning-Process-of-Data-Caching)|:heavy_check_mark:|:heavy_multiplication_x:
data-serving*|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_multiplication_x:[1] | YCSB (Close++) | [Link](https://github.com/parsa-epfl/cloudsuite/wiki/Turing-Process-of-Data-Serving)|:heavy_check_mark:|:heavy_multiplication_x:
django-workload*|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|graphite-webtier: :construction:|:construction: | Siege (Close) | No |:heavy_check_mark:|:heavy_multiplication_x:
in-memory-analytics|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:x:(#323) |- | No | :heavy_check_mark:|:heavy_multiplication_x:
fb-oss-performance*|:heavy_check_mark:|:heavy_check_mark:|:construction:|:construction:|:construction:|:construction: | Siege (close) | [Mediawiki](https://github.com/parsa-epfl/cloudsuite/wiki/Tuning-Process-of-OSS-Performance-MediaWiki), [Wordpress](https://github.com/parsa-epfl/cloudsuite/wiki/Tuning-Process-of-OSS-Performance-Wordpress), [Drupal8](https://github.com/parsa-epfl/cloudsuite/wiki/Tuning-Process-of-OSS-Performance-Drupal8) | :heavy_check_mark:|:heavy_multiplication_x:
graph-analytics|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark: |-|No|:heavy_check_mark:|:heavy_multiplication_x:
media-streaming*|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark: |httperf|:heavy_check_mark:|:heavy_check_mark:|:heavy_multiplication_x:
web-search*|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:construction:|:construction: | Faban (close) | :heavy_check_mark: | :heavy_check_mark:|:heavy_multiplication_x:
web-serving*|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:running:|:construction:|:construction: | Faban | :running: | :heavy_multiplication_x: |:heavy_multiplication_x:

[*] are online services workloads.

Dataset|Build on x86|Build on ARM|Build on RISC-V|Required by
-|-|-|-|-
twitter-dataset-graph|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|graph-analytics
movielens-dataset|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|-
java:openjdk11|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|hadoop:2.10.1 cassandra:3.11.6 django:graphite-statsd memcached:1.6.6 siege:4.0.3rc3 spark:2.4.5 faban:1.4 web-serving web-search
hadoop:2.10.1|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|data-analytics
cassandra:3.11.6|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|data-caching data-serving django-workload:cassandra
django:graphite-statsd|:heavy_check_mark:|:heavy_check_mark:|:construction:|django-workload:graphite
memcached:1.6.6|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|django-workload:memcached web-serving
siege:4.0.3rc3|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|django-workload:siege fb-oss-performance
spark:2.4.5|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|in-memory-analytics  graph-analytics
mysql:mariadb-10.3|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|web-serving fb-oss-performance
hhvm:3.30|:heavy_check_mark:|:construction:|:construction:|fb-oss-performance
java:adoptopenjdk8|:heavy_check_mark:|:heavy_check_mark:|:construction:|web-search
faban:1.4|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|web-search web-serving


[1]: Cannot parse address inside docker:
```
Exception (org.apache.cassandra.exceptions.ConfigurationException) encountered during startup: Unknown listen_address 'fec0::5054:ff:fe12:3456 10.0.2.15 172.17.0.1 fe80::5054:ff:fe12:3456 fe80::42:d8ff:feaf:1710'
ERROR [main] 2021-07-19 18:18:01,079 CassandraDaemon.java:774 - Exception encountered during startup: Unknown listen_address 'fec0::5054:ff:fe12:3456 10.0.2.15 172.17.0.1 fe80::5054:ff:fe12:3456 fe80::42:d8ff:feaf:1710'
Unknown listen_address 'fec0::5054:ff:fe12:3456 10.0.2.15 172.17.0.1 fe80::5054:ff:fe12:3456 fe80::42:d8ff:feaf:1710'
```