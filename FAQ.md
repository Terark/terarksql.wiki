# MySQL on TerarkDB FAQ

## What is the best workload for MySQL on TerarkDB?
The best workloads are random read heavy on text rich data, but still works pretty good on other workloads.

## What is the compatibility of MySQL on TearkDB with the official MySQL ?
MySQL on TerarkDB uses [MyRocks](https://github.com/facebook/mysql-5.6/wiki/) as the adapter layer.

MySQL on TerarkDB supports all the features that MyRocks has, and MyRocks also has some limits on MySQL(so does MySQL on TerarkDB).

[MySQL on TerarkDB Limits](https://github.com/facebook/mysql-5.6/wiki/MyRocks-limitations)