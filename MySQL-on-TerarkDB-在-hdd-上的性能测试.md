### MySQL-on-TerarkDB ops test use ycsb on hdd

此次测试为测试 MySQL-on-TerarkDB 在机械硬盘上的性能表现。

测试分为三阶段：写、随机读、读写混合

测试平台如下：

```bash
CPU: Interl(R) Xeon(R) CPU E5-2630 v3 @ 2.4GHz x2 (16 核共 32 线程)
Memory: DDR4 16G @ 1866 MHz x12 (共 192 G)
HDD: ST6000DM001-1XY17Z 7200 rpm
OS: CentOS 7
```

使用测试程序为修改版的 [YCSB](https://github.com/Terark/YCSB) 的 dev 分支，测试使用的配置文件如下：

```bash
workload=com.yahoo.ycsb.workloads.FileWorkload

recordcount=38508221
operationcount=200000

fieldnames=cur_id,cur_namespace,cur_title,cur_text,cur_comment,cur_user,cur_user_text,cur_timestamp,cur_restrictions,cur_counter,cur_is_redirect,cur_minor_edit,cur_random,cur_touched,inverse_timestamp
usecustomkey=true
keyfield=0,1,2
fieldnum=15

datafile=/data/publicdata/wikipedia/wikipedia.txt.no.tab
keyfile=/data/publicdata/wikipedia/wikipedia_key_shuf.txt.no.tab
writerate=0
threadcount=16

jdbc.driver=com.mysql.jdbc.Driver
db.url=jdbc:mysql://127.0.0.1/ycsb
db.user=root
db.passwd=
mysql.upsert=true
```

MySQL-on-TerarkDB 配置文件如下：
```bash
[mysqld]
rocksdb
default-storage-engine=rocksdb
#rocksdb_validate_tables=2
skip-innodb
default-tmp-storage-engine=MyISAM
collation-server=latin1_bin

user = terark
bind-address = 0.0.0.0
port = 3306

back_log = 600
max_connections = 6000

basedir = /newssd1/temp/mysql-on-terarkdb-4.8-bmi2-0
log_error        = /newssd1/temp/mysql-on-terarkdb-4.8-bmi2-0/log/mysql_error.log
#general_log_file = /newssd1/temp/mysql-on-terarkdb-4.8-bmi2-0/log/mysql.log
#general_log      = 1

datadir = /disk2/mysql-on-terarkdb-data
#datadir = /newssd1/temp/mysql-on-terarkdb-4.8-bmi2-0/data
#log-bin = /newssd1/temp/mysql-on-terarkdb-4.8-bmi2-0/log/mysql-bin.log

binlog-format=ROW
secure_file_priv=""
```

其中 /disk2 即为测试所用的机械硬盘，general_log 和 log-bin 都被关闭。其他选项均为默认值。

TerarkZipTable 配置如下：

```bash
TerarkZipTable_localTempDir=$PWD/terark-temp
TerarkZipTable_keyPrefixLen=4
TerarkZipTable_softZipWorkingMemLimit=32G
TerarkZipTable_hardZipWorkingMemLimit=64G
TerarkZipTable_offsetArrayBlockUnits=128
TerarkZipTable_indexCacheRatio=0.001
```

以上配置即为此次测试的默认配置，以下测试中未特殊说明的配置都为以上列出配置或者默认配置。

#### 测试结果总览

![mysql-on-terarkdb test on hdd](img/MySQL-on-TerarkDB-HDD-Result.png)

#### 1. 写入测试

所有的写测试都使用 16 个线程

##### 1.1. 关闭 write ahead log 
为了使数据尽快的导入到磁盘中，首先将 write ahead log 关闭，并将 TerarkDB 的临时目录放在另外的 ssd 盘中。

**测试时间为 56 分钟，共执行了 38508221 次写操作，平均 ops 为 11373 。** 

具体测试结果如下：
```bash
[OVERALL], RunTime(ms), 3385796.0
[OVERALL], Throughput(ops/sec), 11373.461661600404
[TOTAL_GCS_PS_Scavenge], Count, 365.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 25934.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.7659646357902248
[TOTAL_GCS_PS_MarkSweep], Count, 7.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 879.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.02596139873754946
[TOTAL_GCs], Count, 372.0
[TOTAL_GC_TIME], Time(ms), 26813.0
[TOTAL_GC_TIME_%], Time(%), 0.7919260345277743
[CLEANUP], Operations, 16.0
[CLEANUP], AverageLatency(us), 318.1875
[CLEANUP], MinLatency(us), 113.0
[CLEANUP], MaxLatency(us), 2591.0
[CLEANUP], 95thPercentileLatency(us), 472.0
[CLEANUP], 99thPercentileLatency(us), 2591.0
[INSERT], Operations, 3.8508221E7
[INSERT], AverageLatency(us), 1390.6873037837815
[INSERT], MinLatency(us), 107.0
[INSERT], MaxLatency(us), 3702783.0
[INSERT], 95thPercentileLatency(us), 4847.0
[INSERT], 99thPercentileLatency(us), 10295.0
[INSERT], Return=OK, 38508221
```

##### 1.2. 开启 write ahread log

因为机械硬盘的性能较差，这里只写入部分数据，压测时间均在 30 分钟以上。

##### 1.2.1. TerarkDB 的临时目录和数据库在同一个机械硬盘中

**测试时间为 47 分钟，共执行了 250000 次写操作，平均 ops 为 89。**

具体测试结果如下：
```bash
[OVERALL], RunTime(ms), 2811852.0
[OVERALL], Throughput(ops/sec), 88.9093736085683
[TOTAL_GCS_PS_Scavenge], Count, 12.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 1342.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.047726551753079466
[TOTAL_GCS_PS_MarkSweep], Count, 1.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 129.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.004587723678202125
[TOTAL_GCs], Count, 13.0
[TOTAL_GC_TIME], Time(ms), 1471.0
[TOTAL_GC_TIME_%], Time(%), 0.05231427543128159
[CLEANUP], Operations, 16.0
[CLEANUP], AverageLatency(us), 337.625
[CLEANUP], MinLatency(us), 114.0
[CLEANUP], MaxLatency(us), 2211.0
[CLEANUP], 95thPercentileLatency(us), 552.0
[CLEANUP], 99thPercentileLatency(us), 2211.0
[INSERT], Operations, 250000.0
[INSERT], AverageLatency(us), 179602.026688
[INSERT], MinLatency(us), 63648.0
[INSERT], MaxLatency(us), 2705407.0
[INSERT], 95thPercentileLatency(us), 300287.0
[INSERT], 99thPercentileLatency(us), 383999.0
[INSERT], Return=OK, 250000
```

测试过程中一段时间磁盘IO情况如下(每 30s 记录一次):

```bash
Device:         rrqm/s   wrqm/s     r/s     w/s    rkB/s    wkB/s avgrq-sz avgqu-sz   await r_await w_await  svctm  %util
sdb               0.00    23.47    0.00   35.80     0.00  1161.20    64.87     0.99   27.76    0.00   27.76  27.76  99.37
sdb               0.00    22.20    0.00   35.77     0.00   858.00    47.98     1.00   27.77    0.00   27.77  27.79  99.41
sdb               0.00    24.13    0.00   36.40     0.00  1299.07    71.38     0.99   27.35    0.00   27.35  27.30  99.38
sdb               0.00    23.87    0.00   36.00     0.00  1214.00    67.44     0.99   27.57    0.00   27.57  27.61  99.39
sdb               0.00    23.77    0.00   35.70     0.00  1216.80    68.17     0.99   27.67    0.00   27.67  27.82  99.32
sdb               0.00    23.77    0.00   35.70     0.00  1006.67    56.40     0.99   28.02    0.00   28.02  27.84  99.38
sdb               0.00    23.73    0.00   35.70     0.00   576.93    32.32     1.00   27.85    0.00   27.85  27.89  99.56
sdb               0.00    25.03    0.03   35.47     0.13   997.07    56.18     0.99   28.04   15.00   28.05  27.98  99.35
sdb               0.00    27.23    0.00   59.03     0.00 14754.53   499.87    16.25  275.34    0.00  275.34  16.84  99.40
sdb               0.00    23.80    0.00   36.03     0.00  1151.87    63.93     1.00   27.71    0.00   27.71  27.57  99.36
sdb               0.00    24.00    0.00   36.23     0.00  1218.53    67.26     0.99   27.47    0.00   27.47  27.42  99.37
sdb               0.00    23.70    0.00   35.73     0.00  1189.87    66.60     0.99   27.70    0.00   27.70  27.81  99.36
sdb               0.00    23.53    0.00   35.60     0.00  1234.67    69.36     0.99   28.01    0.00   28.01  27.90  99.34
sdb               0.00    23.70    0.00   35.70     0.00  1234.53    69.16     0.99   27.72    0.00   27.72  27.81  99.29
sdb               0.00    23.77    0.00   35.70     0.00  1225.60    68.66     0.99   27.88    0.00   27.88  27.82  99.32
sdb               0.00    23.63    0.00   35.60     0.00  1192.13    66.97     0.99   27.95    0.00   27.95  27.90  99.31
sdb               0.00    24.03    0.00   36.17     0.00  1187.47    65.67     0.99   27.45    0.00   27.45  27.46  99.32
sdb               0.00    23.67    0.00   35.60     0.00  1155.60    64.92     0.99   27.89    0.00   27.89  27.90  99.34
```

##### 1.2.2. TerarkDB 临时目录与数据库在不同的机械硬盘中

**测试时间为 46 分钟，共执行了 250000 次写操作，平均 ops 为 89。**

具体测试结果如下：
```bash
[OVERALL], RunTime(ms), 2808644.0
[OVERALL], Throughput(ops/sec), 89.01092484487177
[TOTAL_GCS_PS_Scavenge], Count, 12.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 1196.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.042582826445786655
[TOTAL_GCS_PS_MarkSweep], Count, 1.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 126.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.004486150612181537
[TOTAL_GCs], Count, 13.0
[TOTAL_GC_TIME], Time(ms), 1322.0
[TOTAL_GC_TIME_%], Time(%), 0.047068977057968184
[CLEANUP], Operations, 16.0
[CLEANUP], AverageLatency(us), 542.0
[CLEANUP], MinLatency(us), 78.0
[CLEANUP], MaxLatency(us), 3717.0
[CLEANUP], 95thPercentileLatency(us), 1228.0
[CLEANUP], 99thPercentileLatency(us), 3717.0
[INSERT], Operations, 250000.0
[INSERT], AverageLatency(us), 179378.202944
[INSERT], MinLatency(us), 61280.0
[INSERT], MaxLatency(us), 2482175.0
[INSERT], 95thPercentileLatency(us), 300287.0
[INSERT], 99thPercentileLatency(us), 383487.0
[INSERT], Return=OK, 250000
```

测试过程中一段时间磁盘IO情况如下(每 30s 记录一次):

```bash
Device:         rrqm/s   wrqm/s     r/s     w/s    rkB/s    wkB/s avgrq-sz avgqu-sz   await r_await w_await  svctm  %util
sdb               0.00    20.67    0.00   54.60     0.00 12721.60   465.99    17.95  361.07    0.00  361.07  18.22  99.48
sda               0.00     0.00    6.93    0.00   887.47     0.00   256.00     0.01    1.16    1.16    0.00   0.92   0.64
sdb               0.00    23.80    0.00   36.27     0.00  1216.80    67.10     0.99   27.43    0.00   27.43  27.41  99.40
sda               0.00     0.00    6.63    0.00   849.07     0.00   256.00     0.00    0.60    0.60    0.00   0.60   0.40
sdb               0.00    23.93    0.00   35.90     0.00  1168.80    65.11     0.99   27.71    0.00   27.71  27.67  99.33
sda               0.00     0.00    6.53    0.00   836.27     0.00   256.00     0.00    0.52    0.52    0.00   0.52   0.34
sdb               0.00    23.63    0.00   35.57     0.00  1235.87    69.50     0.99   27.90    0.00   27.90  27.92  99.30
sda               0.00     0.00    6.83    0.00   874.67     0.00   256.00     0.00    0.42    0.42    0.00   0.42   0.29
sdb               0.00    23.63    0.00   35.83     0.00  1230.93    68.70     0.99   27.76    0.00   27.76  27.73  99.38
sda               0.00     0.00    6.33    0.00   810.67     0.00   256.00     0.00    0.54    0.54    0.00   0.54   0.34
sdb               0.00    23.90    0.00   35.90     0.00  1232.27    68.65     0.99   27.65    0.00   27.65  27.68  99.37
sda               0.00     0.00    7.13    0.00   913.07     0.00   256.00     0.01    0.71    0.71    0.00   0.70   0.50
sdb               0.00    24.13    0.00   36.33     0.00  1236.53    68.07     0.99   27.37    0.00   27.37  27.35  99.37
sda               0.00     0.00    6.63    0.00   849.07     0.00   256.00     0.00    0.69    0.69    0.00   0.69   0.46
sdb               0.00    24.00    0.00   36.13     0.00  1200.80    66.46     0.99   27.49    0.00   27.49  27.51  99.41
sda               0.00     0.00    7.07    0.00   904.53     0.00   256.00     0.01    0.81    0.81    0.00   0.81   0.57
sdb               0.00    23.60    0.00   35.53     0.00  1123.87    63.26     0.99   27.97    0.00   27.97  27.97  99.38
sda               0.00     0.00    7.37    0.00   942.93     0.00   256.00     0.00    0.66    0.66    0.00   0.61   0.45
sdb               0.00    23.93    0.00   35.90     0.00  1127.33    62.80     0.99   27.71    0.00   27.71  27.67  99.35
```

其中 sdb 为数据库目录所在机械硬盘，sda 为临时目录所在机械硬盘。因未触发 compact，sda 基本没有被使用。

#### 2. 随机读测试

wikipedia 数据经过压缩后大大小为 22G。为了测试 MySQL-on-TerarkDB 在机械硬盘上的随机读性能，这里使用 cgroup 将其能使用内存限制为 16G，此时设置 TerarkZipTable_softZipWorkingMemLimit 为 2G、TerarkZipTable_hardZipWorkingMemLimit 为 4G。

随机读测试分别使用了 16 个和 8 个线程进行测试。

#### 2.1. 16 线程

**测试时间为 26 分钟，共进行了 3850822 次随机读操作，平均 ops 为 2435。** 

具体测试结果如下：

```bash
[OVERALL], RunTime(ms), 1581169.0
[OVERALL], Throughput(ops/sec), 2435.427206073481
[TOTAL_GCS_PS_Scavenge], Count, 202.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 5850.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.3699794266141064
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 202.0
[TOTAL_GC_TIME], Time(ms), 5850.0
[TOTAL_GC_TIME_%], Time(%), 0.3699794266141064
[READ], Operations, 3850822.0
[READ], AverageLatency(us), 6536.370804986572
[READ], MinLatency(us), 114.0
[READ], MaxLatency(us), 6488063.0
[READ], 95thPercentileLatency(us), 41055.0
[READ], 99thPercentileLatency(us), 115199.0
[READ], Return=OK, 3850822
[CLEANUP], Operations, 16.0
[CLEANUP], AverageLatency(us), 361.4375
[CLEANUP], MinLatency(us), 117.0
[CLEANUP], MaxLatency(us), 2371.0
[CLEANUP], 95thPercentileLatency(us), 582.0
[CLEANUP], 99thPercentileLatency(us), 2371.0
```

测试过程中一段时间磁盘IO情况如下(每 30s 记录一次):

```bash
Device:         rrqm/s   wrqm/s     r/s     w/s    rkB/s    wkB/s avgrq-sz avgqu-sz   await r_await w_await  svctm  %util
sdb               0.00     0.00  528.00    0.00  2112.00     0.00     8.00    15.15   29.82   29.82    0.00   1.89 100.00
sdb               0.00     0.00  527.00    0.00  2108.00     0.00     8.00    15.35   28.52   28.52    0.00   1.90 100.00
sdb               0.00     0.00  475.00    0.00  1900.00     0.00     8.00    15.40   31.31   31.31    0.00   2.11 100.00
sdb               0.00     0.00  518.00    0.00  2072.00     0.00     8.00    15.31   30.72   30.72    0.00   1.93 100.00
sdb               0.00     0.00  538.00    0.00  2152.00     0.00     8.00    15.35   28.77   28.77    0.00   1.86 100.00
sdb               0.00     0.00  494.00    0.00  1976.00     0.00     8.00    15.27   30.57   30.57    0.00   2.02 100.00
sdb               0.00     0.00  552.00    0.00  2208.00     0.00     8.00    15.31   27.78   27.78    0.00   1.81 100.00
sdb               0.00     0.00  532.00    0.00  2128.00     0.00     8.00    15.31   29.05   29.05    0.00   1.88 100.00
sdb               0.00     0.00  515.00    0.00  2060.00     0.00     8.00    15.36   30.16   30.16    0.00   1.94 100.00
sdb               0.00     0.00  523.00    0.00  2092.00     0.00     8.00    15.35   29.00   29.00    0.00   1.91 100.00
sdb               0.00     0.00  547.00    0.00  2188.00     0.00     8.00    15.05   27.44   27.44    0.00   1.83 100.00
sdb               0.00     0.00  511.00    0.00  2044.00     0.00     8.00    15.34   29.82   29.82    0.00   1.96 100.00
sdb               0.00     0.00  547.00    0.00  2188.00     0.00     8.00    15.30   28.22   28.22    0.00   1.83 100.00
sdb               0.00     0.00  580.00    0.00  2320.00     0.00     8.00    15.29   26.08   26.08    0.00   1.72 100.00
sdb               0.00     0.00  518.00    0.00  2072.00     0.00     8.00    15.26   29.21   29.21    0.00   1.93 100.00
sdb               0.00     0.00  536.00    0.00  2144.00     0.00     8.00    15.36   29.07   29.07    0.00   1.87 100.00
```

#### 2.2. 8 线程

**测试时间为 30 分钟，共进行了 3850822 次随机读操作，平均 ops 为 2125。**

具体测试结果如下：

```bash
[OVERALL], RunTime(ms), 1812125.0
[OVERALL], Throughput(ops/sec), 2125.0311098848038
[TOTAL_GCS_PS_Scavenge], Count, 204.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 5437.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.3000344898944609
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 204.0
[TOTAL_GC_TIME], Time(ms), 5437.0
[TOTAL_GC_TIME_%], Time(%), 0.3000344898944609
[READ], Operations, 3850822.0
[READ], AverageLatency(us), 3749.5292638818414
[READ], MinLatency(us), 110.0
[READ], MaxLatency(us), 1473535.0
[READ], 95thPercentileLatency(us), 23519.0
[READ], 99thPercentileLatency(us), 62495.0
[READ], Return=OK, 3850822
[CLEANUP], Operations, 8.0
[CLEANUP], AverageLatency(us), 459.625
[CLEANUP], MinLatency(us), 107.0
[CLEANUP], MaxLatency(us), 2183.0
[CLEANUP], 95thPercentileLatency(us), 2183.0
[CLEANUP], 99thPercentileLatency(us), 2183.0
```

测试过程中一段时间磁盘IO情况如下(每 30s 记录一次):

```bash
Device:         rrqm/s   wrqm/s     r/s     w/s    rkB/s    wkB/s avgrq-sz avgqu-sz   await r_await w_await  svctm  %util
sdb               0.00     0.00  454.00    0.00  1816.00     0.00     8.00     7.19   15.91   15.91    0.00   2.20 100.00
sdb               0.00     0.00  422.00    0.00  1688.00     0.00     8.00     7.31   17.11   17.11    0.00   2.37 100.00
sdb               0.00     0.00  439.00    0.00  1756.00     0.00     8.00     7.31   16.59   16.59    0.00   2.28 100.00
sdb               0.00     0.00  422.00    0.00  1688.00     0.00     8.00     7.25   16.86   16.86    0.00   2.37 100.00
sdb               0.00     0.00  428.00    0.00  1712.00     0.00     8.00     7.35   17.36   17.36    0.00   2.34 100.00
sdb               0.00     0.00  435.00    0.00  1740.00     0.00     8.00     7.17   16.66   16.66    0.00   2.29  99.80
sdb               0.00     0.00  387.00    0.00  1548.00     0.00     8.00     7.38   18.82   18.82    0.00   2.58 100.00
sdb               0.00     0.00  407.00    0.00  1628.00     0.00     8.00     7.25   18.02   18.02    0.00   2.46 100.00
sdb               0.00     0.00  435.00    0.00  1740.00     0.00     8.00     7.31   17.06   17.06    0.00   2.30 100.00
sdb               0.00     0.00  451.00    0.00  1812.00     0.00     8.04     7.29   16.48   16.48    0.00   2.22 100.10
sdb               0.00     0.00  410.00    0.00  1640.00     0.00     8.00     7.20   17.18   17.18    0.00   2.42  99.30
sdb               0.00     0.00  433.00    0.00  1748.00     0.00     8.07     7.29   16.48   16.48    0.00   2.31 100.10
sdb               0.00     0.00  458.00    0.00  1832.00     0.00     8.00     7.36   16.55   16.55    0.00   2.18 100.00
sdb               0.00     0.00  400.00    0.00  1600.00     0.00     8.00     7.36   18.32   18.32    0.00   2.50 100.00
sdb               0.00     0.00  424.00    0.00  1696.00     0.00     8.00     7.22   17.13   17.13    0.00   2.36 100.00
sdb               0.00     0.00  450.00    0.00  1800.00     0.00     8.00     7.15   15.86   15.86    0.00   2.21  99.50
sdb               0.00     0.00  434.00    0.00  1768.00     0.00     8.15     7.36   16.97   16.97    0.00   2.30 100.00
```

#### 3. 读写混合测试

所有的读写混合测试都使用 16 个线程

##### 3.1. 读写比例 0.05

**测试时间为 38 分钟，共执行了 1000000 次随机读操作、50339 次插入操作，平均 ops 为 433。**

具体测试结果如下：

```bash
[OVERALL], RunTime(ms), 2308003.0
[OVERALL], Throughput(ops/sec), 433.27500007582313
[TOTAL_GCS_PS_Scavenge], Count, 192.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 3114.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.13492183502361133
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 192.0
[TOTAL_GC_TIME], Time(ms), 3114.0
[TOTAL_GC_TIME_%], Time(%), 0.13492183502361133
[READ], Operations, 1000000.0
[READ], AverageLatency(us), 21584.214466
[READ], MinLatency(us), 152.0
[READ], MaxLatency(us), 3686399.0
[READ], 95thPercentileLatency(us), 130623.0
[READ], 99thPercentileLatency(us), 218751.0
[READ], Return=OK, 1000000
[CLEANUP], Operations, 16.0
[CLEANUP], AverageLatency(us), 389.9375
[CLEANUP], MinLatency(us), 121.0
[CLEANUP], MaxLatency(us), 2145.0
[CLEANUP], 95thPercentileLatency(us), 1131.0
[CLEANUP], 99thPercentileLatency(us), 2145.0
[INSERT], Operations, 50339.0
[INSERT], AverageLatency(us), 298817.5065853513
[INSERT], MinLatency(us), 72064.0
[INSERT], MaxLatency(us), 959999.0
[INSERT], 95thPercentileLatency(us), 459263.0
[INSERT], 99thPercentileLatency(us), 525823.0
[INSERT], Return=OK, 50339
```

测试过程中一段时间磁盘IO情况如下(每 30s 记录一次):

```bash
Device:         rrqm/s   wrqm/s     r/s     w/s    rkB/s    wkB/s avgrq-sz avgqu-sz   await r_await w_await  svctm  %util
sdb               0.00     5.00   73.00    9.00   292.00    72.00     8.88     9.50  116.51  117.47  108.78  12.20 100.00
sdb               0.00     6.00   57.00    9.00   248.00   116.00    11.03     9.02  109.64  112.72   90.11  15.15 100.00
sdb               0.00    10.00   96.00   15.00   384.00   160.00     9.80     9.83  103.45  107.12   79.93   9.01 100.00
sdb               0.00     6.00   82.00    9.00   400.00    76.00    10.46    10.90  114.66  115.89  103.44  10.99 100.00
sdb               0.00     5.00   68.00    9.00   272.00    84.00     9.25    10.19  124.23  127.60   98.78  12.99 100.00
sdb               0.00     8.00   83.00   12.00   428.00   116.00    11.45     9.66  103.43  105.93   86.17  10.53 100.00
sdb               0.00     8.00   95.00   12.00   380.00   116.00     9.27    11.75  108.72  111.57   86.17   9.35 100.00
sdb               0.00     7.00  102.00   12.00   408.00   108.00     9.05    11.15  105.35  107.40   87.92   8.77 100.00
sdb               0.00     6.00   71.00    9.00   304.00    80.00     9.60    10.90  128.74  131.52  106.78  12.50 100.00
sdb               0.00     5.00   91.00    9.00   364.00    76.00     8.80    12.37  124.34  127.74   90.00  10.00 100.00
sdb               0.00     6.00   41.00    9.00   168.00    88.00    10.24     7.73  128.02  130.95  114.67  20.00 100.00
sdb               0.00     8.00   74.00   12.00   332.00   176.00    11.81     8.73  112.15  115.36   92.33  11.63 100.00
sdb               0.00     7.00   97.00   12.00   388.00   116.00     9.25    11.38  104.11  106.52   84.67   9.17 100.00
sdb               0.00     6.00  100.00   12.00   444.00   100.00     9.71    12.12  114.17  117.43   87.00   8.93 100.00
sdb               0.00     5.00   55.00    9.00   220.00    76.00     9.25     9.24  127.55  132.18   99.22  15.62 100.00
sdb               0.00     8.00   85.00   12.00   340.00   116.00     9.40     9.92  107.12  110.36   84.17  10.31 100.00
sdb               0.00     8.00   95.00   12.00   380.00   108.00     9.12    11.06  103.66  105.58   88.50   9.35 100.00
```

##### 3.2 读写比例 0.1

**测试时间为 49 分钟，共进行了 1000000 次随机读操作、100067 次写操作，平均 ops 为 336。**

具体测试结果如下：

```bash
[OVERALL], RunTime(ms), 2974802.0
[OVERALL], Throughput(ops/sec), 336.156826571987
[TOTAL_GCS_PS_Scavenge], Count, 205.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 3417.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.11486478763964796
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 205.0
[TOTAL_GC_TIME], Time(ms), 3417.0
[TOTAL_GC_TIME_%], Time(%), 0.11486478763964796
[READ], Operations, 1000000.0
[READ], AverageLatency(us), 18938.891436
[READ], MinLatency(us), 144.0
[READ], MaxLatency(us), 2904063.0
[READ], 95thPercentileLatency(us), 120959.0
[READ], 99thPercentileLatency(us), 202751.0
[READ], Return=OK, 1000000
[CLEANUP], Operations, 16.0
[CLEANUP], AverageLatency(us), 316.875
[CLEANUP], MinLatency(us), 107.0
[CLEANUP], MaxLatency(us), 2247.0
[CLEANUP], 95thPercentileLatency(us), 343.0
[CLEANUP], 99thPercentileLatency(us), 2247.0
[INSERT], Operations, 100067.0
[INSERT], AverageLatency(us), 282428.5252081106
[INSERT], MinLatency(us), 69888.0
[INSERT], MaxLatency(us), 732671.0
[INSERT], 95thPercentileLatency(us), 428031.0
[INSERT], 99thPercentileLatency(us), 475391.0
[INSERT], Return=OK, 100067
```

测试过程中一段时间磁盘IO情况如下(每 30s 记录一次):

```bash
Device:         rrqm/s   wrqm/s     r/s     w/s    rkB/s    wkB/s avgrq-sz avgqu-sz   await r_await w_await  svctm  %util
sdb               0.00    11.77   92.37   18.20   369.47   223.47    10.73     6.98   63.13   64.82   54.55   9.04 100.00
sdb               0.00    11.57   90.23   17.90   360.93   208.13    10.53     6.91   63.94   65.54   55.83   9.25  99.99
sdb               0.00    11.70   92.90   18.23   371.60   258.80    11.34     7.05   63.47   65.18   54.73   9.00 100.00
sdb               0.00    11.60   91.23   18.13   364.93   219.33    10.68     7.01   64.12   65.92   55.03   9.14  99.99
sdb               0.00    11.83   91.70   18.07   366.80   219.47    10.68     7.15   65.13   67.10   55.12   9.11  99.96
sdb               0.00    11.47   94.17   17.83   376.67   219.07    10.64     7.29   64.93   66.68   55.70   8.93 100.00
sdb               0.00    11.47   90.77   17.87   363.07   240.00    11.10     7.09   65.42   67.24   56.18   9.20  99.99
sdb               0.00    11.80   92.20   18.23   368.80   207.87    10.44     7.11   64.34   66.25   54.67   9.06 100.00
sdb               0.00    11.50   90.17   18.03   360.67   222.53    10.78     7.00   64.46   66.30   55.25   9.24 100.00
sdb               0.00    11.47   85.87   17.83   343.47   211.20    10.70     6.78   65.35   67.34   55.80   9.64  99.98
sdb               0.00    11.77   88.83   18.17   355.33   228.13    10.91     6.86   64.37   66.24   55.20   9.35 100.00
sdb               0.00    11.67   94.60   18.03   378.40   203.87    10.34     7.22   63.96   65.64   55.15   8.88 100.00
sdb               0.00    11.70   88.40   18.13   353.60   210.00    10.58     6.83   64.24   66.11   55.11   9.38  99.98
sdb               0.00    11.77   90.53   18.20   362.13   223.60    10.77     6.95   63.82   65.66   54.71   9.20  99.99
sdb               0.00    11.47   92.07   17.70   368.27   200.00    10.35     7.30   66.54   68.50   56.34   9.11 100.00
sdb               0.00    11.77   91.00   18.23   364.00   245.47    11.16     7.12   65.05   67.19   54.37   9.15  99.99
sdb               0.00    11.63   90.80   18.57   363.20   255.87    11.32     6.87   62.99   64.81   54.07   9.14 100.00
sdb               0.00    12.03   74.90   19.23   299.60   223.33    11.11     5.69   60.37   62.57   51.82  10.62  99.98
```

##### 3.3 读写比例 0.5

**测试时间为 34 分钟，共执行了 250000 次随机读操作、124832 次插入操作，平均 ops 为 128。**

具体测试结果如下：

```bash
[OVERALL], RunTime(ms), 2016954.0
[OVERALL], Throughput(ops/sec), 123.94928193701988
[TOTAL_GCS_PS_Scavenge], Count, 26.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 728.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.036094030900060185
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 26.0
[TOTAL_GC_TIME], Time(ms), 728.0
[TOTAL_GC_TIME_%], Time(%), 0.036094030900060185
[READ], Operations, 250000.0
[READ], AverageLatency(us), 10596.699152
[READ], MinLatency(us), 186.0
[READ], MaxLatency(us), 4771839.0
[READ], 95thPercentileLatency(us), 67583.0
[READ], 99thPercentileLatency(us), 148351.0
[READ], Return=OK, 250000
[CLEANUP], Operations, 16.0
[CLEANUP], AverageLatency(us), 362.125
[CLEANUP], MinLatency(us), 134.0
[CLEANUP], MaxLatency(us), 2861.0
[CLEANUP], 95thPercentileLatency(us), 514.0
[CLEANUP], 99thPercentileLatency(us), 2861.0
[INSERT], Operations, 124832.0
[INSERT], AverageLatency(us), 235040.94539861573
[INSERT], MinLatency(us), 54144.0
[INSERT], MaxLatency(us), 799743.0
[INSERT], 95thPercentileLatency(us), 375807.0
[INSERT], 99thPercentileLatency(us), 479999.0
[INSERT], Return=OK, 124832
```

测试过程中一段时间磁盘IO情况如下(每 30s 记录一次):
```bash
Device:         rrqm/s   wrqm/s     r/s     w/s    rkB/s    wkB/s avgrq-sz avgqu-sz   await r_await w_await  svctm  %util
sdb               0.00    16.83   30.50   25.47   122.00   347.33    16.77     2.29   41.08   42.54   39.32  17.81  99.68
sdb               0.00    16.27   30.27   24.70   121.07   352.67    17.24     2.17   39.43   38.75   40.26  18.14  99.69
sdb               0.00    16.27   32.17   24.47   128.67   354.27    17.05     2.33   41.13   41.43   40.74  17.60  99.70
sdb               0.00    16.57   28.97   25.10   115.87   334.00    16.64     2.17   40.18   40.46   39.86  18.44  99.68
sdb               0.00    16.00   29.73   24.13   118.93   334.40    16.83     2.25   41.68   42.08   41.18  18.51  99.69
sdb               0.00    16.30   33.53   24.70   134.13   344.40    16.44     2.35   40.30   40.25   40.36  17.12  99.69
sdb               0.00    15.57   31.67   23.60   126.67   326.67    16.41     2.27   41.17   40.43   42.18  18.04  99.72
sdb               0.00    16.07   32.27   24.30   129.07   317.47    15.79     2.23   39.31   38.11   40.90  17.63  99.71
sdb               0.00    15.97   33.13   24.20   132.53   344.00    16.62     2.38   41.60   41.88   41.21  17.38  99.67
sdb               0.00    16.53   29.67   24.90   118.67   353.33    17.30     2.21   40.51   40.97   39.96  18.27  99.70
sdb               0.00    16.27   31.77   24.60   127.07   325.87    16.07     2.29   40.48   40.50   40.44  17.69  99.69
sdb               0.00    16.83   32.10   25.63   128.40   378.00    17.54     2.21   38.27   37.81   38.85  17.26  99.65
sdb               0.00    16.07   31.30   24.50   125.20   342.27    16.76     2.25   40.31   40.09   40.59  17.86  99.68
sdb               0.00    15.87   31.10   23.93   124.40   316.27    16.01     2.26   41.16   40.73   41.72  18.11  99.68
sdb               0.00    16.13   32.73   24.50   130.93   352.80    16.90     2.31   40.27   40.04   40.59  17.41  99.66
sdb               0.00    16.10   32.17   24.20   128.67   316.80    15.81     2.28   40.40   39.82   41.19  17.68  99.68
```
