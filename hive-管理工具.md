## hdfs 集群录入
```
INSERT INTO `hdfs`
VALUES
	( 1, 'mycluster', -- hdfs 集群名称
	 'org.apache.hadoop.hdfs.server.namenode.ha.ConfiguredFailoverProxyProvider', -- 固定值,不做任何修改
		'2022-03-11 14:38:13.000', -- 创建时间
		'2022-03-11 14:38:15.000'-- 修改时间
 );
```

## hfs name node 录入

- 如果是多个name node 则可以录入多个,但是对应的hdfs集群id都是同一个
- name node 的**名称**/**地址/端口**要与hadoop中配置文件中相对应

```
INSERT INTO `hdfs_namenode`
VALUES
	(
		1,
		'nn1', -- name node 名称
		'xdp-m7-nn-rm-01', -- name node 地址
		'8020',-- name node 端口
		'2022-03-11 14:38:58.000', -- 创建时间
		'2022-03-11 14:39:01.000', -- 修改时间
		1 -- hdfs 集群id
	);
```

## 录入 hive 配置
```
INSERT INTO `hive`
VALUES
	(
		1, -- id
		'myhive', -- hive 集群名称, 可以自己随意指定
		'thrift://meta01:9083,thrift://meta02:9083', -- hive metastore
		'hive', -- 访问 hdfs 的 hive 账户, 默认是hive
		'2022-03-09 10:28:29.000', -- 创建时间
		'2022-03-09 10:28:32.000',-- 修改时间
	1  -- hdfs 集群 id
	);
```

## hive 关联到 项目上
```
INSERT INTO `rel_hive__project`
VALUES
	( 1, -- project id
	 1   -- hive id
	 );
```

## hive 库录入
```
INSERT INTO `hive_database`
VALUES
	(
		85, -- 主键
		'tmp', -- 库名
		'2022-03-17 16:53:09.552', -- 创建时间
		'2022-03-17 16:53:09.552', -- 修改时间
		1, -- hive id
	  0 -- 是否删除 1:已删除,0:未删除
	);
```

## hive 表录入
```
INSERT INTO `hive_table`
VALUES
	(
		8680, -- 主键
		'tmp', -- 表名
		'2022-03-17 16:53:10.755', -- 创建时间
		'2022-03-17 16:53:10.755', -- 修改时间
		85, -- hive 数据库 id 
	  0 -- 是否删除 1:已删除,0:未删除
	);
```
