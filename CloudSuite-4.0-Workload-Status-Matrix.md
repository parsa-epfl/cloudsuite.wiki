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
web-search*|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_multiplication_x: | Faban (close) | :heavy_check_mark: | :heavy_check_mark:|:heavy_multiplication_x:
web-serving*|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:running:|:heavy_check_mark:|:heavy_check_mark: | Faban | :running: | :heavy_multiplication_x: |:heavy_multiplication_x:

[*] are online services workloads.

Software Package|Build on x86|Build on ARM|Build on RISC-V|Required by
-|-|-|-|-
twitter-dataset-graph|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|graph-analytics
movielens-dataset|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|-
java:openjdk11|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|hadoop:2.10.1 cassandra:3.11.6 django:graphite-statsd siege:4.0.3rc3 spark:2.4.5 faban:1.4 web-serving web-search
hadoop:2.10.1|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|data-analytics
cassandra:3.11.6|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|data-caching data-serving django-workload:cassandra
django:graphite-statsd|:heavy_check_mark:|:heavy_check_mark:|:construction:|django-workload:graphite
memcached:1.6.15|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|django-workload:memcached web-serving data-caching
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

Comparison Between CS3 and CS4
|Software|CS3|CS4|
-|-|-
OS|Ubuntu 16.04|Debian Buster
data-analytics|Hadoop 2.7.4 (2017) <br /> Mahout 0.12.2 (2016) <br /> dataset: enwiki-latest-pages-articles1.xml-p10p30302.bz2 |Hadoop 2.10.1 (2020) <br /> Mahout 0.13.0 (2017) <br /> dataset: enwiki-latest-pages-articles1.xml-p1p41242.bz2
data-caching|Memcached 1.4.24 (2015) | Memcached 1.6.15 (2022)
data-serving|Cassandra 2.1.12 (2015) <br /> YCSB 0.3.0 (2015) | Cassandra 3.11.6 (2020) <br /> YCSB 0.14.0 (2018)
django-workload|-|Added in CS4
fb-oss-performance|-|Added in CS4
graph-analytics|Spark 2.1.0 (2016) <br /> Scala 2.10.4 (2017)| Spark 2.4.5 (2020) <br /> Scala 2.11.12 (2017)
in-memory-analytics|Spark 2.1.0 (2016) <br /> Scala 2.10.4 (2017)| Spark 2.4.5 (2020) <br /> Scala 2.11.12 (2017)
media-streaming|datasets: raw plain text files <br /> no encryption | dataset: real videos <br /> TLSv3 encryption <br /> bug fixes
web-search|client: openjdk7<br /> server: Solr 5.2.1 (2015), java: openjdk7 | client: openjdk11 <br /> server: Solr 6.6.6 (2019), java: adoptopenjdk8
web-serving| Ubuntu 14.04 <br /> Elgg 1.9.3 (2014) <br /> Php 5 (2016) <br /> MySQL 5.5.62 (2018) <br /> Memcached 1.4.14 (2012) | Ubuntu 20.04 <br /> Elgg 4.3 (2022) <br /> Php 8.1 (2022) <br /> MariaDB 10.3.29 (2021) <br /> Memcached 1.6.15 (2022)



