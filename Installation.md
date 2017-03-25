### Installing on Ubuntu 16.04.2 LTS
#### 1.Setting up prerequisites
Install deps
```
sudo apt-get update
sudo apt-get install g++ cmake libbz2-dev libaio-dev bison \
zlib1g-dev libsnappy-dev 
sudo apt-get install libgflags-dev libreadline6-dev libncurses5-dev \
libssl-dev liblz4-dev gdb git
```

#### 2.Clone the project and submodules
```
git clone https://github.com/facebook/mysql-5.6.git
cd mysql-5.6
git submodule init
git submodule update
```

#### 3.Get TerarkDB package
Download our package and unzip it, it will looks like:
```
total 16
drwxrwxr-x 4 terark terark 4096 3月   8 10:03 ./
drwxrwxr-x 6 terark terark 4096 3月   8 09:46 ../
drwxrwxr-x 2 terark terark 4096 3月   8 09:48 libdivsufsort/
drwxrwxr-x 2 terark terark 4096 3月   8 10:03 terark-zip-rocksdb/
```
Then run 
```
export WITH_TEROCKS=path/to/terark-package/terark_zip_table
```
 export WITH_TEROCKS to enviroment variables in order to add static terark library when compile. 

Add libdivsufsort to PATH:
```
export PATH=path/to/terark-package/libdivsufsort:$PATH
```


#### 4.Make and install
```
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo -DWITH_SSL=system \
-DWITH_ZLIB=bundled -DMYSQL_MAINTAINER_MODE=0 \
-DENABLED_LOCAL_INFILE=1 -DENABLE_DTRACE=0 \
-DCMAKE_CXX_FLAGS="-march=native" \
-DCMAKE_INSTALL_PREFIX=/usr/local/mysql-on-terarkdb
make
sudo make install
```

#### 5.And mysql user and mysql group
Create mysql user and user group if there not exist in the os:

```
groupadd mysql
useradd -g mysql mysql
```

#### 6.Set up my.cnf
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


#### 7.Initlize MySQL
```
scripts/mysql_install_db --basedir=/usr/local/mysql-on-terarkdb \
--datadir=/usr/local/mysql-on-terarkdb/data \
--user=mysql --log-bin=/usr/local/mysql-on-terarkdb/data/terark-1-bin
```

#### 8.Add TerarkZipTable_localTempdir enviroment variables to enable TerarkZipTable:
To enable Terark algorithms, we need to set the environment variables. Only `TerarkZipTable_localTempDir` are required, the rest of them could be left as default, it shall works good in most cases:
```
cd /usr/local/mysql-on-terarkdb
mkdir terark-datadir
sudo env TerarkZipTable_localTempDir=$PWD/terark-tempdir \
support-files/mysql.server start \ 
--defaults-file=path/to/my.cnf
```
More options can be found [here](https://github.com/Terark/terarkdb/wiki/Try-TerarkDB-With-Minimal-Effort#33enable-terark-algorithms).