## 数据准备
1. 下载 Wiki 建表脚本
2. 下载 Wikipedia 的 `page meta` 数据: [下载地址](https://meta.wikimedia.org/wiki/Data_dump_torrents)，找到其中的 :  `enwiki-{date}-pages-meta-current.xml.bz2` 即可
3. 下载数据导入工具 mwdumper.jar, [下载地址](https://code.google.com/archive/p/wikitrust/downloads)


## 导入数据

` java -jar mwdumper.jar --format=sql:1.25 pages_full.xml.bz2 |`
    `mysql -u <username> -p <databasename>`

