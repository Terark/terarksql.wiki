## Docker Installation

### 1. Create Docker Image

You can download `Dockerfile` directly from here: 

[https://github.com/Terark/docker-images/blob/master/terark_mysql/Dockerfile](https://github.com/Terark/docker-images/blob/master/terark_mysql/Dockerfile)


Then place this file into a directory, e.g. `terark_mysql`:

```
/home/terark_mysql
                 \__Dockerfile
```


Create docker image from Dockerfile:

```
cd /home/terark_mysql
docker build -t terark/mysql .
```

Then wait for a moment, it will create an image named `terark/mysql`.

### 2. Create and run docker container

```
docker run -it terark/mysql /bin/bash
```

Then you will enter the container's shell, our program is located at `/home/mysql-on-terarkdb`, to start and validate mysql:

```
# Start MySQL
cd /home/mysql-on-terarkdb
./start.sh

# Enter mysql client shell
cd bin
./mysql

# Validate TerarkDB engine
select * from information_schema.ROCKSDB_CF_OPTIONS
  where OPTION_TYPE='TABLE_FACTORY_NAME';
```

