
- MyRocks UT

- 基于之前版本创建的数据是否可以正常加载

- 创建包含大数据量的库，重启 MyRocks，查看是否所有 table 都已打开

- 建多个表，执行插入、查询
  - 查看性能是否符合预期
  - 查看内存使用情况
  - 查看插入情况，是否 compaction 导致了写限速
  - 数据足够大时，可以考虑执行一次 manual compaction
  - 执行 CompactRange
  - 执行删除操作，查看空间是否被回收


Note: 每个稳定版打 tag，基于该版本创建库给后来者用



