# MySQL on TerarkDB 兼容性测试报告

## 与 MyRocks 不兼容的部分

根据目前测试，针对 MyRocks 的功能测试，只有少数 MyRocks 官方原版可以通过但 Terark 不能通过的测试。

### Bloom Filter 相关的测试
TerarkDB 不需要 Bloom Filter，但 RocksDB 原版需要 Bloom Filter，这些测试不影响 TerarkDB 的功能。

- rocksdb.bloomfilter2
- rocksdb.bloomfilter