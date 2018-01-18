
Note: 每个稳定版打 tag，基于该版本创建库给后来者用

## 单元测试

MyRocks UT

## 兼容性测试

基于之前版本创建的数据是否可以正常加载

## 性能测试

给定以下参考配置

```
假定原始数据大小为160G，限制可使用内存 16G、磁盘大小 300G，

MemTableSize=, CompactMinWidth=, ComactMaxWidth=

建多个表及索引
```

### 插入阶段（大量插入、少量查询）

- 查看性能是否符合预期(TPS, QPS)
- 监控内存、磁盘使用情况，不会有 OOM，或者磁盘空间不足的情况发生
- 查看插入情况，是否 compaction 导致了写限速，最终多久插入完成
- 数据足够大时，可以考虑执行一次 manual compaction

### 插入完成后（查询及 DML）

- 进行重启，观察所需时间，查看是否所有 table 都已打开
- 查看性能是否符合预期(TPS, QPS)
- 执行删除操作，查看空间是否被回收




## 附注

表结构及索引如下：

```

CREATE TABLE `lineitem` (
  `YCSB_KEY` 		varchar(30) COLLATE utf8_bin NOT NULL DEFAULT '',
  `L_SUPPKEY` 		int(11) NOT NULL,
  `L_LINENUMBER`	int(11) NOT NULL,
  `L_QUANTITY`		decimal(15,2) NOT NULL,
  `L_EXTENDEDPRICE`	decimal(15,2) NOT NULL,
  `L_DISCOUNT` 		decimal(15,2) NOT NULL,
  `L_TAX`		decimal(15,2) NOT NULL,
  `L_RETURNFLAG` 	char(1) COLLATE utf8_bin NOT NULL,
  `L_LINESTATUS` 	char(1) COLLATE utf8_bin NOT NULL,
  `L_SHIPDATE` 		date NOT NULL,
  `L_COMMITDATE` 	date NOT NULL,
  `L_RECEIPTDATE` 	date NOT NULL,
  `L_SHIPINSTRUCT` 	char(25) COLLATE utf8_bin NOT NULL,
  `L_SHIPMODE` 		char(10) COLLATE utf8_bin NOT NULL,
  `L_COMMENT` 		varchar(1024) COLLATE utf8_bin NOT NULL,
  PRIMARY KEY (`YCSB_KEY`)
) DEFAULT CHARSET=utf8 COLLATE=utf8_bin

```

MyRocks 相关配置

```

```


