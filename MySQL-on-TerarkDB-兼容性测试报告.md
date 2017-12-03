# MySQL on TerarkDB 兼容性测试报告

MySQL on TerarkDB 基于 MyRocks，使用了基于 Terark 可检索压缩专利技术的 RocksDB 作为存储引擎，故其兼容性取决于 MyRocks 的兼容性。

因 MyRocks 在官方 MySQL（5.6.35） 的基础上添加了引擎，并做了大量的修改，MySQL 自带的测试不适用于 MyRocks。

MyRocks 针对自身特点提供了一系列的测试。这些测试共有五类：rocksdb，rocksdb_hotbackup，rocksdb_rpl，rocksdb_stress，rocksdb_sys_vars，以下是 MySQL on TerarkDB 的测试结果。

| suite | total | succes | fail |
| ----- | ----- | ----- | ----- |
| rocksdb |
| rocksdb_hotbackup |
| rocksdb_rpl |
| rocksdb_stress |
| rocksdb_sys_vars | 

## 与 MyRocks 不兼容的部分

根据目前测试，针对 MyRocks 的功能测试，只有少数 MyRocks 官方原版可以通过但 Terark 不能通过的测试。

### rocksdb
#### 1. rocksdb.show_engine

相关语句：`SELECT * FROM INFORMATION_SCHEMA.ROCKSDB_CF_OPTIONS;` MySQL on TerarkDB 在 INFORMATION_SCHEMA 数据库的表 ROCKSDB_CF_OPTIONS 中添加了 TABLE_FACTORY_NAME 相关的记录，用于显示所使用的 `table factory`，以及 故与 MyRocks 预期结果不一致。

添加内容如下：
```
select * from information_schema.ROCKSDB_CF_OPTIONS where OPTION_TYPE='TABLE_FACTORY_NAME';
+------------+--------------------+----------------+
| CF_NAME    | OPTION_TYPE        | VALUE          |
+------------+--------------------+----------------+
| __system__ | TABLE_FACTORY_NAME | TerarkZipTable |
| default    | TABLE_FACTORY_NAME | TerarkZipTable |
+------------+--------------------+----------------+
```

#### 2. rocksdb.mysqldump2

相关语句：`select case when variable_value - @a > 100 then 'true' else 'false' end from information_schema.global_status where variable_name='rocksdb_block_cache_add';
 case when variable_value - @a > 100 then 'true' else 'false' end`

预期结果：```true```

测试结果：```false```

与 cache 相关，当前版本 MyRocks 也不能通过。

#### 3. rocksdb.cardinality

相关语句：`show index in t1;`

预期结果：
```
Table	Non_unique	Key_name	Seq_in_index	Column_name	Collation	Cardinality	Sub_part	Packed	Null	Index_type	Comment	Index_comment
t1	0	PRIMARY	1	id	A	100000	NULL	NULL		LSMTREE		
t1	1	t1_1	1	id	A	100000	NULL	NULL		LSMTREE		
t1	1	t1_1	2	i1	A	100000	NULL	NULL	YES	LSMTREE		
t1	1	t1_2	1	i1	A	100000	NULL	NULL	YES	LSMTREE		
t1	1	t1_2	2	i2	A	100000	NULL	NULL	YES	LSMTREE		
t1	1	t1_3	1	i2	A	11111	NULL	NULL	YES	LSMTREE		
t1	1	t1_3	2	i1	A	100000	NULL	NULL	YES	LSMTREE		
t1	1	t1_4	1	c1	A	100000	NULL	NULL	YES	LSMTREE		
t1	1	t1_4	2	c2	A	100000	NULL	NULL	YES	LSMTREE		
t1	1	t1_5	1	c2	A	11111	NULL	NULL	YES	LSMTREE		
t1	1	t1_5	2	c1	A	100000	NULL	NULL	YES	LSMTREE
```

测试结果：
```
Table	Non_unique	Key_name	Seq_in_index	Column_name	Collation	Cardinality	Sub_part	Packed	Null	Index_type	Comment	Index_comment
t1	0	PRIMARY	1	id	A	100595	NULL	NULL		LSMTREE		
t1	1	t1_1	1	id	A	100595	NULL	NULL		LSMTREE		
t1	1	t1_1	2	i1	A	100595	NULL	NULL	YES	LSMTREE		
t1	1	t1_2	1	i1	A	100595	NULL	NULL	YES	LSMTREE		
t1	1	t1_2	2	i2	A	100595	NULL	NULL	YES	LSMTREE		
t1	1	t1_3	1	i2	A	11177	NULL	NULL	YES	LSMTREE		
t1	1	t1_3	2	i1	A	100595	NULL	NULL	YES	LSMTREE		
t1	1	t1_4	1	c1	A	100595	NULL	NULL	YES	LSMTREE		
t1	1	t1_4	2	c2	A	100595	NULL	NULL	YES	LSMTREE		
t1	1	t1_5	1	c2	A	11177	NULL	NULL	YES	LSMTREE		
t1	1	t1_5	2	c1	A	100595	NULL	NULL	YES	LSMTREE
```
Cardinality 为估计值，且需要在数据写入 SST 后才能计算得出，对功能不影响。

#### 4. rocksdb.optimize_table

错误日志：
```
At line 67: command "perl suite/rocksdb/optimize_table_check_sst.pl $MYSQL_TMP_DIR/sst_size.dat" failed

Output from before failure:
checking sst file reduction on optimize table from 0 to 1..
sst file reduction was not enough. 7140->7140 (minimum 1000kb)
```

MySQL on TerarkDB 对 `optimize table tablename;` 进行了更改，不能使用其主动触发 compact，故导致占用空间不压缩。MySQL on TerarkDB 使用 `set global rocksdb_compact_cf='default';` 主动触发 compact。将测试中 `optimize table tablename;` 替换成 `set global rocksdb_compact_cf='default';` 可通过测试 。（-----------标记-----------）

#### 5. rocksdb.rocksdb_cf_per_partition

相关语句：`EXPLAIN PARTITIONS SELECT  * FROM t2 WHERE col3 = 0x4 AND col2 = 0x34567;`
预期结果：
```
id	select_type	table	partitions	type	possible_keys	key	key_len	ref	rows	Extra
1	SIMPLE	t2	custom_p2	ref	col3	col3	258	const	1	Using where
```
测试结果：
```
id	select_type	table	partitions	type	possible_keys	key	key_len	ref	rows	Extra
1	SIMPLE	t2	custom_p2	ref	col3	col3	258	const	2	Using where
```
其中 rows 为估计值，对于功能不造成影响。

#### 6. rocksdb.add_index_inplace

#### 7. rocksdb.drop_table2

MySQL on TerarkDB 对于少量数据不会执行 compact，在测试中主动对多个 cf 进行 compact 即可通过。

### Bloom Filter 相关的测试
TerarkDB 不需要 Bloom Filter，但 RocksDB 原版需要 Bloom Filter，这些测试不影响 TerarkDB 的功能。

1. rocksdb.bloomfilter2
2. rocksdb.bloomfilter