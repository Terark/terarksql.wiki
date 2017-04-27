### 1. 编译安装并运行 MySQL-on-TerarkDB
由源代码[编译安装](https://github.com/Terark/mysql-on-terarkdb/wiki/Installation)，或者使用预先编译好的[二进制文件安装](https://github.com/Terark/mysql-on-terarkdb/wiki/Binary-Installation)并运行。
- NOTE: 编译时需要指定环境变量：`export WITH_LZ4=/path/to/liblz4.so`

测试时所使用的配置如下：(MyRocks 部分设置使用官方[推荐配置](https://github.com/facebook/mysql-5.6/wiki/my.cnf-tuning))
```
[mysqld]
rocksdb
default-storage-engine=rocksdb
skip-innodb
default-tmp-storage-engine=MyISAM
binlog_format=ROW
collation-server=latin1_bin
transaction-isolation=READ-COMMITTED

datadir=path/to/myrocks/data
port=3306
user=mysql

rocksdb_max_open_files=-1
rocksdb_base_background_compactions=1
rocksdb_max_background_compactions=8
rocksdb_max_total_wal_size=4G
rocksdb_max_background_flushes=4
rocksdb_block_size=16384
rocksdb_block_cache_size=32G
rocksdb_table_cache_numshardbits=6

# rate limiter
rocksdb_bytes_per_sync=4194304
rocksdb_wal_bytes_per_sync=4194304
rocksdb_rate_limiter_bytes_per_sec=104857600 #100MB/s

# triggering compaction if there are many sequential deletes
rocksdb_compaction_sequential_deletes_count_sd=1
rocksdb_compaction_sequential_deletes=199999
rocksdb_compaction_sequential_deletes_window=200000

# read free replication

rocksdb_default_cf_options= \
    write_buffer_size=1g; \
    target_file_size_base=1g; \
    max_bytes_for_level_base=512m; \
    level0_file_num_compaction_trigger=4; \
    level0_slowdown_writes_trigger=10; \
    level0_stop_writes_trigger=15; \
    max_write_buffer_number=4; \
    compression_per_level=kNoCompression \
                         :kNoCompression \
                         :kNoCompression \
                         :kLZ4Compression \
                         :kLZ4Compression \
                         :kLZ4Compression; \
    bottommost_compression=kZlibCompression; \
    compression_opts=-14:1:0; \
    block_based_table_factory={ \
        cache_index_and_filter_blocks=1; \
        filter_policy=bloomfilter:10:false; \
        whole_key_filtering=0 \
        }; \
    level_compaction_dynamic_level_bytes=true; \
    optimize_filters_for_hits=true; \
    memtable_prefix_bloom_size_ratio=0.05; \
    prefix_extractor=capped:12

rocksdb_override_cf_options= \
    cf_link_pk={prefix_extractor=capped:20}; \
    rev:cf_link_id1_type={prefix_extractor=capped:20}
```

### 2. 创建测试所需的数据库以及表
```bash
mysql -uroot -h127.0.0.1
create database ycsb;
use ycsb;
create table usertable( \
    YCSB_KEY varchar(255) primary key, \
    productproductId varchar(255), \
    reviewuserId varchar(255), \
    reviewprofileName varchar(255), \
    reviewhelpfulness varchar(255), \
    reviewscore varchar(255), \
    reviewtime varchar(255), \
    reviewsummary text, \
    reviewtext text \
    );
```

### 3. 下载、处理测试所需数据
我们测试使用的是 [Amazon movie data](https://snap.stanford.edu/data/web-Movies.html)，下载存为 movies.txt

使用以下命令处理下载下来的 movies.txt，将列名中的 / 去掉：
<<<<<<< HEAD
```
=======
```bash
>>>>>>> 725590f064be1857f2bd52abfd97f6eed803385b
sed 's,^\(\w*\)/,\1,' movies.txt > movies_ycsb.txt
```

### 4. 获取并编译 Terark 修改版的 YCSB
```bash
git clone git@github.com:Terark/YCSB.git
cd YCSB
mvn clean package
```

解压编译生成的可执行文件
```bash
cd jdbc/target
tar -zxvf ycsb-jdbc-binding-0.10.0-SNAPSHOT.tar.gz
cd ycsb-jdbc-binding-0.10.0-SNAPSHOT
```
### 5. 下载 mysql-connector-java-x.x.xx-bin.jar
下载 [mysql-connector-java-x.x.xx-bin.jar](https://dev.mysql.com/downloads/connector/j/5.1.html)，并置于 `lib/` 下

### 6. 配置测试以及连接信息
编辑 conf/db.properties 配置连接信息
```
jdbc.driver=com.mysql.jdbc.Driver

#指定 MySQL server 所在的地址以及测试所用数据库
db.url=jdbc:mysql://127.0.0.1:3306/ycsb

# 测试所使用用户
db.user=root

# 用户对应密码（无则留空）
db.passwd=
```

编辑 workloads/workloadc 配置测试信息
```
# 插入记录总数
recordcount=7911684

# 请求操作数
operationcount=10000000

workload=com.yahoo.ycsb.workloads.CoreWorkload

# 是否读写所有的字段
readallfields=true
writeallfields=true


# 读操作比例
readproportion=1

# 更新操作比例
updateproportion=0

# 扫描操作比例
scanproportion=0

# 插入操作比例
insertproportion=0


# request 阶段时请求分布（uniform/zipform）
requestdistribution=zipfian


# 是否使用 movie 数据
movie=true

# movie 数据所在目录
movie_path=path/to/movies_ycsb.txt

# 为 false 时使用 movie 中的数据更新表
sourcefromself=false

# 测试表字段数
fieldcount=8
```

### 7. 加载数据
<<<<<<< HEAD
```
bin/ycsb load jdbc \
        -P workloads/workloadc \
        -P conf/db.properties \
        -threads 16 \
=======
```bash
bin/ycsb load jdbc \
    -P workloads/workloadc \
    -P conf/db.properties \
    -threads 16 \
>>>>>>> 725590f064be1857f2bd52abfd97f6eed803385b
    > movies_load_thread_16.txt
```
`-threads 16` 指定线程数为 16

### 8. 进行测试
<<<<<<< HEAD
```
bin/ycsb run jdbc -s \
        -P workloads/workloadc \
        -P conf/db.properties \
        -threads 16 \
=======
```bash
bin/ycsb run jdbc \
    -s -P workloads/workloadc \
    -P conf/db.properties \
    -threads 16 \
>>>>>>> 725590f064be1857f2bd52abfd97f6eed803385b
    > workloadc_read_thread_16.txt
```
