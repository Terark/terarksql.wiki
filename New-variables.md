start.sh

```
TerarkZipTable_oldOffsetOf=0 # 开启查询优化器评估函数优化
TerarkZipTable_enable_partial_remove=1 # 只在必要的时候执行两遍扫描，提升 Compact 速度
                                       # 使用间断式执行 universal compaction，优化 Compact 空间占用
                                       # Compact 策略优化：减小数据导入时同时执行后台 compact 对性能的影响
                                       # drop table 空间延迟释放问题

Terark_enableChecksumVerify=0 # 关闭 checksum verify 提升启动速度
TerarkZipTable_max_subcompactions=1 # 允许的最大子 compaction 数
TerarkZipTable_warmUpIndexOnOpen=0 # 不预读 index，提升启动速度
```

my.cnf

```
rocksdb_default_cf_options=memtable=rbtree [skiplist] # memtable 使用 rbtree，提升插入速度
rocksdb_bulk_load_index_type=rbtree [skiplist] # batch write with index 使用 rbtree，提升插入速度
```

1. mysql 查询优化器评估函数优化，这个预计可提高性能 3 倍以上
2. 插入速度慢：由 rocksdb 默认的 memtable SkipList 导致，使用 rbtree 解决，这个优化预计提高 5 倍性能
3. Compact 速度慢：只在必要的时候执行两遍扫描，这个优化在 index 较多的时候，预计可提高 1 倍性能
4. Compact 过程中空间占用过大的问题：通过间断式执行 universal compaction，可将空间放大问题从 100% 减小到 10~20% 以内
5. Compact 策略优化：减小数据导入时同时执行后台 compact 对性能的影响，从而不需要 start_for_bulk_load.sh，只需要 start.sh
6. drop table 空间延迟释放问题
7. 整数列的 secondary index 优化