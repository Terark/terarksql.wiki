[[English | Docker Installation]]

## Docker 镜像

### 1. 创建 Docker 镜像

您可以从这里下载 `Dockerfile`: 

[https://github.com/Terark/docker-images/blob/master/terark_mysql/Dockerfile](https://github.com/Terark/docker-images/blob/master/terark_mysql/Dockerfile)

**Note: 如果您的 CPU 支持 BMI2，你可以按照`Dockerfile`中的说明选择下载支持　bmi2 的版本，默认是非　bmi2 版本　**


然后把 Dockerfile 文件放在任意目录下, 如 `terark_mysql`:

```
/home/terark_mysql
                 \__Dockerfile
```


通过 Dockerfile　创建景象，如:

```
cd /home/terark_mysql
docker build -t terark/mysql .
```

这条命令会创建一个名为　`terark/mysql`　的镜像.

### 2. 创建并运行 docker　容器

```
docker run -it terark/mysql /bin/bash
```

执行完毕后，会自动进入docker容器，找到　`/home/mysql-on-terarkdb-xxx`　目录:

```
# Start MySQL
cd /home/mysql-on-terarkdb-5.4-bmi2-1
./start.sh

cd bin
./mysql

# 验证 TerarkDB 引擎启用
select * from information_schema.ROCKSDB_CF_OPTIONS
  where OPTION_TYPE='TABLE_FACTORY_NAME';
```

