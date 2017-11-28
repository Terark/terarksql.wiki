[[中文 | 常见问题]]

# MySQL on TerarkDB FAQ

## What is the best workload for MySQL on TerarkDB?
The best workloads are random read heavy on text rich data, but still works pretty good on other workloads.

## What is the compatibility of MySQL on TearkDB with the official MySQL ?
MySQL on TerarkDB uses [MyRocks](https://github.com/facebook/mysql-5.6/wiki/) as the adapter layer.

MySQL on TerarkDB supports all the features that MyRocks has, and MyRocks also has some limits on MySQL(so does MySQL on TerarkDB).

[MyRocks Limits](https://github.com/facebook/mysql-5.6/wiki/MyRocks-limitations)


## How do you load a huge data file into MySQL by `load data infile`?

Since MySQL on TerarkDB is using MyRocks, and MyRocks configurations are optimized for short transactions, and not for data loading. 

MyRocks has a couple of special session variables to speed up data loading dramatically [MyRocks Data Loading Details](https://github.com/facebook/mysql-5.6/wiki/data-loading).

Here's the most important two variables:

```
SET session sql_log_bin=0;              -- disable log
SET rocksdb_commit_in_the_middle=1;     -- commit transaction every 1000(default value) inserts
```
## How to execute compact?

```
set global rocksdb_compact_cf='default';
```