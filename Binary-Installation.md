## Binary Installation

#### 1.Download mysql-on-terarkdb
Download [mysql-on-terarkdb](#), and unzip it:
```
xz -d mysql-on-terarkdb-Linux-x86_64-g++-5.4-bmi2-1.tar.xz
tar -xvf mysql-on-terarkdb-Linux-x86_64-g++-5.4-bmi2-1.tar
```
#### 2.Set up my.cnf
To enable RocksDB storage engine, you need to set at least the following parameters in my.cnf.
```
[mysqld]
rocksdb
default-storage-engine=rocksdb
skip-innodb
default-tmp-storage-engine=MyISAM
collation-server=latin1_bin #(or utf8_bin, binary)

log-bin
binlog-format=ROW
```
and there a example of my.cnf:
```
[mysqld]
rocksdb
default-storage-engine=rocksdb
skip-innodb
default-tmp-storage-engine=MyISAM
collation-server=latin1_bin

user = mysql
bind-address = 0.0.0.0

back_log=600
max_connections = 6000

datadir = /usr/local/mysql-on-terarkdb/data
log-bin = /usr/local/mysql-on-terarkdb/data/mysql

binlog-format=ROW
secure_file_priv=""
```

#### 3.Run mysql-on-terarkdb
```
cd mysql-on-terarkdb
sudo env TerarkZipTable_localTempDir=$PWD/terark-tempdir support-files/mysql.server start \
--defaults-file=path/to/my.cnf
```
To enable Terark algorithms, you need to set the environment variables. Only `TerarkZipTable_localTempDir` are required, the rest of them could be left as default, it shall works good in most cases and more options can be found [here](https://github.com/Terark/terarkdb/wiki/Try-TerarkDB-With-Minimal-Effort#33enable-terark-algorithms).

#### 4.Check whether TerarkDB works
```
mysql -uroot -h0.0.0.0
select * from information_schema.ROCKSDB_CF_OPTIONS where OPTION_TYPE='TABLE_FACTORY_NAME';
```
If the output is:
```
+------------+--------------------+----------------+
| CF_NAME    | OPTION_TYPE        | VALUE          |
+------------+--------------------+----------------+
| __system__ | TABLE_FACTORY_NAME | TerarkZipTable |
| default    | TABLE_FACTORY_NAME | TerarkZipTable |
+------------+--------------------+----------------+
```
it means TerarkDB works.

And you can run
```
select * from information_schema.ROCKSDB_TF_OPTIONS;
```
in mysql client commandline to check the TerarkZipTable options you set before.