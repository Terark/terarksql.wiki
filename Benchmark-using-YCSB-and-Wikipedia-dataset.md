[[中文|使用 YCSB 测试 MySQL on TerarkDB]]

### 1. Install MySQL on TerarkDB under Docker

[Docker Installation](https://github.com/Terark/mysql-on-terarkdb/wiki/Docker-Installation)

### 2. Create test tables and init data

- Download YCSB and test data(sql format)

```bash
wget http://terark-downloads.oss-cn-qingdao.aliyuncs.com/docker_assets/ycsb-mysql-on-terarkdb-test.tar.gz
tar zxvf ycsb-mysql-on-terarkdb-test.tar.gz
```

- create tables

```bash
mysql -uroot -h127.0.0.1 < ycsb-mysql-on-terarkdb-test/mediawiki_table.sql
```

### 3. Init data(wikipedia)

- Download wikipedia dataset

```bash
wget http://dumps.wikimedia.your.org/enwiki/20170820/enwiki-20170820-pages-meta-current.xml.bz2 
```

- Import wikipedia into database

```bash
cd ycsb-mysql-on-terarkdb-test/mwdumper
java -server -classpath mysql-connector-java-5.1.42-bin.jar:mwdumper-1.25.jar \
    org.mediawiki.dumper.Dumper \
    --output=mysql://127.0.0.1/my_wiki?user=root\&characterEncoding=latin1 \
    --format=sql:1.5 /path/to/enwiki-20170820-pages-meta-current.xml.bz2
```
Please use `nohup` for data loading, it may take quite a while(depending on your hardware).

### 4. Begin the tests

The downlaoded `ycsb-mysql-on-terarkdb-test.tar.gz` includes the compiled YCSB program：
```bash
cd ycsb-mysql-on-terarkdb-test/ycsb-jdbc-binding-0.13.0-SNAPSHOT
```

If you want you can compile it yourself([Source](https://github.com/Terark/YCSB/tree/dev)):

```bash
git clone https://github.com/Terark/YCSB.git
cd YCSB
mvn -pl com.yahoo.ycsb:jdbc-binding -am clean package
```

If you are going to use `wikipedia` dataset(from `mediawiki`), the original database has a lot of tables. But the table `text` takes about 77% of of data, so we decide to only test on `text` table. 

The whole test process(after data loading), has two phases:

- Random read test(read-only)
- Read-Write Mixed

#### 4.1. Prepare For the tests

We need two different config files for the two steps, e.g.:

`wikipedia_read.conf`,`wikipedia_readwrite.conf`

The complte config params are listed [here](https://github.com/brianfrankcooper/YCSB/wiki/Core-Properties)

Here's a brief introduction of them:

```
workload：Name of the tests, e.g. `MySQLReadByKeyFromFileWorkload`
keyfile：the path of the key file
fieldnames：All field names in the test table, seperated by `,`
writerate：read-write ratio
mysql.upsert=true：When running read-write mixed test, the program will first random read the record and then insert it into a temp table, this may cause primary key conflict. So use `upsert = true` will use `replace into` for the insert.
```

#### 4.2. Generate key file for random read

We can easily export the primary key `old_id` of `text` table, and shuffle it as the key file for later use.

```bash
mysql -uroot -h127.0.0.1
use my_wiki
select old_id from text into outfile "/path/to/wikipedia_text_old_ids.txt";
shuf /path/to/wikipedia_text_old_ids.txt > /path/to/wikipedia_text_old_ids_shuf.txt
```

#### 4.3. Random Read

Config file `wikipedia_read.conf`：

```
# wikipedia_read.conf
workload=com.yahoo.ycsb.workloads.MySQLReadByKeyFromFileWorkload

# Total operates, define it yourself
operationcount=64000000

# Test table
table=text
# Table fields
fieldnames=old_id,old_text,old_flags
# Table primary key
primarykey=old_id

# Key file
keyfile=/path/to/wikipedia_text_old_ids_shuf.txt

jdbc.driver=com.mysql.jdbc.Driver
db.url=jdbc:mysql://127.0.0.1/my_wiki
db.user=root
db.passwd=

```

Start script：

```bash
./bin/ycsb run jdbc -s -P wikipedia_read.conf -threads 8 > read_wikipedia_thread_8.txt
```

#### 4.4. Read-Write Mixed Test

When running read-write test, the program will first read a record and then insert it into another temp table, you can create the temp table like this:

```sql
CREATE TABLE `text_for_write` (`old_id` int(10) unsigned NOT NULL AUTO_INCREMENT, `old_text` mediumblob NOT NULL, `old_flags` tinyblob NOT NULL, PRIMARY KEY (`old_id`) ) ENGINE=ROCKSDB;
```

Please truncate the table before each test:

```sql
truncate table text_for_write;
```


Config file `wikipedia_readwrite.conf `：

```
# wikipedia_readwrite.conf
workload=com.yahoo.ycsb.workloads.MySQLReadByKeyFromFileWorkload

# Total operates
operationcount=64000000

# Test table
table=text
# Write temp table
writetable=text_for_write
# Table fields
fieldnames=old_id,old_text,old_flags
# Table primary key
primarykey=old_id

# Key file
keyfile=/path/to/wikipedia_text_old_ids_shuf.txt

# Write ratio, 0.05 means 5%
writerate=0.05

jdbc.driver=com.mysql.jdbc.Driver
db.url=jdbc:mysql://127.0.0.1/my_wiki
db.user=root
db.passwd=
mysql.upsert=true
```

Start script：

```bash
./bin/ycsb run jdbc -s -P wikipedia_readwrite.conf -threads 8 > readwrite_wikipedia_thread_8.txt
```