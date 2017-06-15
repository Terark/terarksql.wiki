## 数据准备
1. 下载 Wikipedia 的 `page meta` 数据: [下载地址](https://meta.wikimedia.org/wiki/Data_dump_torrents)，找到其中的 :  `enwiki-{date}-pages-meta-current.xml.bz2` 即可，这组数据原始数据 103 GB 左右，压缩包 25 GB 左右
2. 下载数据导入工具 mwdumper.jar, [下载地址](https://code.google.com/archive/p/wikitrust/downloads)
3. 创建测试数据库表, [下载地址](https://gist.github.com/royguo/0f2fa48dd69d4cfbe671313cc315533a)




## 导入数据
### MySQL 数据库

```
java -jar mwdumper.jar --format=sql:1.25 pages_full.xml.bz2 | mysql -u <username> -p <databasename>
```

### 其他数据库

```
java -jar mwdumper.jar --format=sql:1.25 pages_full.xml.bz2 | 执行数据库命令
```
