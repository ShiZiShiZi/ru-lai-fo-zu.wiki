-- 建库
create database nybikedb;
use nybikedb;

***


create table tb_raw_sample(
status string
);

***


-- 从HFDS上导入数据
LOAD DATA INPATH 'hdfs://master:8020/nybike/test/station_status_sample.txt'
INTO TABLE tb_raw_sample;

***


-- 创建表 用于后续将输入导入HBase
CREATE EXTERNAL TABLE tb_status_sample(
rk string comment 'rowkey for hbase',
s_id int comment 'station_id',
nba smallint comment 'num_bikes_available',
nbd smallint comment 'num_bikes_disabled',
nda smallint comment 'num_docks_available',
ndd smallint comment 'num_docks_disabled',
abi double comment 'available_bike_index',
adi double comment 'available_bike_index',
gmt_created bigint
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';

***


-- 注意将fastjson.jar添加到hive安装目录的lib目录下


-- 添加udtf 注意，这里需要把fastjson的jar包拷贝到hive的lib目录下
add jar /opt/udtf.jar;

-- 指定属性类，创建function
create temporary function func as 'cn.hfut.udtf.ParseRawData';

-- 使用udtf处理原始数据，结果保存在新表 tb_status_51中
INSERT OVERWRITE TABLE tb_status_sample 
select func(status) from tb_raw_sample;

-- tb_raw_619:原始数据
-- tb_status_619:处理后的数据

create table tb_raw_619(
status string
);

***


LOAD DATA INPATH 'hdfs://master:8020/nybike/test/data619'
INTO TABLE tb_raw_619;

CREATE EXTERNAL TABLE tb_status_619(
rk string comment 'rowkey for hbase',
s_id int comment 'station_id',
nba smallint comment 'num_bikes_available',
nbd smallint comment 'num_bikes_disabled',
nda smallint comment 'num_docks_available',
ndd smallint comment 'num_docks_disabled',
abi double comment 'available_bike_index',
adi double comment 'available_bike_index',
gmt_created bigint
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';

add jar /opt/udtf1.jar;

-- 指定属性类，创建function
create temporary function func as 'cn.hfut.udtf.ParseRawData';

-- 使用udtf处理原始数据，结果保存在新表 tb_status_51中
INSERT OVERWRITE TABLE tb_status_619 
select func(status) from tb_raw_619;


-- 在hive上建表，关联hbase表,该操作也会在HBase上建表
`CREATE TABLE hbase_station_status_sample
(
rk string,
s_id int,
nba smallint,
nbd smallint,
nda smallint,
ndd smallint,
abi double,
adi double,
gmt_created bigint
)
STORED BY 'org.apache.hadoop.hive.hbase.HBaseStorageHandler'
WITH SERDEPROPERTIES
("hbase.columns.mapping" = ":key,
status:s_id,
status:nba,
status:nbd,
status:nda,
status:ndd,
status:abi,
status:adi,
status:gmt_c") TBLPROPERTIES ("hbase.table.name"="station_status");`

***


-- 将tb_status_619表中的数据存入hbase_station_status
INSERT INTO TABLE hbase_station_status_sample 
select * from tb_status_sample; -- tb_status_6
