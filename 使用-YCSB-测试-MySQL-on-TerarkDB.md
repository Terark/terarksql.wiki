### 1. 安装并启动 MySQL on TerarkDB

[Docker Installation](https://github.com/Terark/mysql-on-terarkdb/wiki/Docker-Installation)

### 2. 创建测试所需的数据库以及表

- 下载测试程序以及创建测试所需要表的 SQL 脚本

```bash
wget http://terark-downloads.oss-cn-qingdao.aliyuncs.com/docker_assets/ycsb-mysql-on-terarkdb-test.tar.gz
tar zxvf ycsb-mysql-on-terarkdb-test.tar.gz
```

- 创建测试表

```bash
mysql -uroot -h127.0.0.1 < ycsb-mysql-on-terarkdb-test/mediawiki_table.sql
```

- 下载 wikipedia 数据

```bash
wget http://dumps.wikimedia.your.org/enwiki/20170820/enwiki-20170820-pages-meta-current.xml.bz2 
```

- 将 wikipedia 数据导入到数据库中
```bash
cd ycsb-mysql-on-terarkdb-test/mwdumper
java -server -classpath mysql-connector-java-5.1.42/mysql-connector-java-5.1.42-bin.jar:mwdumper-1.25.jar org.mediawiki.dumper.Dumper --output=mysql://127.0.0.1:3307/my_wiki?user=root\&characterEncoding=latin1 --format=sql:1.5 enwiki-20160204-pages-meta-current.xml.bz2
```