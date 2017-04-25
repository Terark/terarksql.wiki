# MySQL on TerarkDB

[中文](#中文)

## Introduction

**Warning: Without a license, `libterark-zip-rocksdb` is running on trial mode, it will expire after one month, DO NOT use it in production. For production use, please contact us to get a commercial license.**


MySQL on TerarkDB is a MySQL distribution that uses [TerarkDB](http://github.com/terark/terarkdb/wiki) as its storage engine, We integrated our TerarkDB into MySQL via `MyRocks`.

- [MyRocks](https://github.com/facebook/mysql-5.6) is a MySQL distribution that developed by Facebook, based on `MySQL-5.6` and uses RocksDB as storage engine. It has better performance and less memory cost than original MySQL.
- [TerarkDB](https://github.com/Terark/terarkdb) a RocksDB distribution that based on Terark's searchable compression technology, which gives MyRocks better compression ratio and random read performance.

## Advantages
TerarkDB is fully compatible with RocksDB, that means [MySQL on TerarkDB](https://github.com/Terark/mysql-on-terarkdb) has exactly the same API with original RocksDB.

As a storage engine of MySQL, RocksDB has already made a great improvement than InnoDB, but TerarkDB make it even better.

- TerarkDB has a **MUCH BETTER** compression ratio than original RocksDB
  - For disk file size, TerarkDB has much better compression ratio.
  - For memory usage, TerarkDB has even better advantages: searchable compression, solved double cache problem(can't be solved under block compression).
  - Comparing to the traditional storage engine, TerarkDB can handle more data under the same memory while others can only take a little part of the data.
- TerarkDB has a **MUCH FASTER** random read performance than original RocksDB
  - TerarkDB can search on compressed dataset without decompression while block compression needs decompression before reading.
  - Random reading improved 200X than original RocksDB at engine level, 10X at MySQL layer since MySQL has other performance bottleneck.

## Try MySQL on TerarkDB
- [[Binary Installation]]
- [[Build from Source|Installation]]


## Notes
### MyRocks
- MyRocks is based on MySQL-5.6 and backported some new features in MySQL-5.7
- MyRocks has some restrictions comparing to original MySQL-5.6: [MyRocks-limitations](https://github.com/facebook/mysql-5.6/wiki/MyRocks-limitations)

### TerarkDB
- TerarkDB has a slower compression speed than original RocksDB (Since it has heavier computing)
- TerarkDB's sequential reading speed is **a little bit slower** than original RocksDB
  - TerarkDB's sequential reading has no obvious advantage than random reading
  - Traditional engines like RocksDB/InnoDB has a much better performance in sequential reading comparing to random reading.

These workloads are not recommended:
- Heavy writing (e.g. 30% writing in total)
- OLAP ( which normally requires a lot of sequential reading)

## Contact US
- contact@terark.com
- [www.terark.com](http://www.terark.com)



<br/>
<br/>
<br/>

# 中文
## 产品介绍

**Warning: 当前发布的版本是试用版，将会在一个月后过期，如果您希望在生产环境使用，请联系我们获得商业授权。**


- [MyRocks](https://github.com/facebook/mysql-5.6) 是 Facebook 开发的基于 MySQL-5.6，使用 RocksDB 作为存储引擎的 MySQL发行版，占用空间更小、性能更高。
- [TerarkDB](https://github.com/Terark/terarkdb) 是基于 Terark 可检索压缩专利技术的 RocksDB 发行版，完全兼容 RocksDB，为 MyRocks 提供更高效的压缩率和随机读性能。

## 试用 MySQL on TerarkDB
- [[二进制安装包|Binary Installation]]
- [[自行编译|Installation]]

## 优势
TerarkDB 完全兼容 RocksDB，所以 [MySQL on TerarkDB](https://github.com/Terark/mysql-on-terarkdb) 在功能上完全等同于 MyRocks 官方发行版。

作为 MySQL 存储引擎，RocksDB 对比 InnoDB，已表现出巨大的优势，TerarkDB 则进一步扩大了这个优势。

- TerarkDB 的存储压缩率 **远高于** 官方 RocksDB
  - 即使单比较磁盘文件，TerarkDB 的压缩率也远高于官方 RocksDB
  - 进一步比较内存占用，TerarkDB 的对比优势更加明显：可检索压缩、解决双缓存问题（传统块压缩无法解决）
  - 相比传统存储引擎，使用相同的内存，TerarkDB 可以装入所有数据，而其它存储引擎只能装入一小部分数据
- TerarkDB 的随机读性能 **远高于** 官方 RocksDB
  - TerarkDB 的可检索压缩专利技术，直接在压缩的数据上执行搜索，无需预先解压（传统块压缩需要先解压数据块）
  - 引擎层面随机读性能相比官方 RocksDB 提升 200 倍以上，MySQL 层有固定的性能损耗，最终提升一般在 10 倍以上

## 注意事项
### MyRocks
- MyRocks 基于 MySQL-5.6，同时也 Back port 了部分 MySQL-5.7 特有的功能
- MyRocks 功能上相对原生 MySQL-5.6 有一些限制：[MyRocks-limitations](https://github.com/facebook/mysql-5.6/wiki/MyRocks-limitations)
### TerarkDB
- TerarkDB 的压缩速度低于官方 RocksDB（因为压缩过程中计算量更大）
- TerarkDB 的顺序读相比**略低于**官方 RocksDB
  - TerarkDB 的**顺序读**比 TerarkDB 自身的**随机读**无明显优势
  - RocksDB/InnoDB 等传统存储引擎的**顺序读**比它们自身的**随机读**要快几百倍，甚至几千倍以上

不推荐以下工作负载
- 综合写操作占比过大（例如 30% 以上）
- OLAP（需要大量顺序扫表）

## 联系我们
- contact@terark.com
- [www.terark.com](http://www.terark.com)