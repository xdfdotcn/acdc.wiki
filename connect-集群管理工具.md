## 创建集群
```
 sh acdc-api-connect.sh  --api-server http://localhost:8080 --create --cluster-type SOURCE_MYSQL --security-protocol SASL_PLAINTEXT --sasl-mechanism SCRAM-SHA-512 --cluster-server http://localhost:8083 --schema-registry-url localhost:8081  --token xxx.xxx.xxx-xxx

```
### 命令参数

- --create 创建一个 connect 集群
- --cluster-type "SOURCE_MYSQL", "SOURCE_TIDB", "SINK_MYSQL", "SINK_TIDB", "SINK_HIVE", "SINK_KAFKA"
- [security-protocol] "SASL_PLAINTEXT", "PLAINTEXT"  可选参数,只有当集群类型为SOURCE_MYSQL和SOURCE_TIDB, 必须指定
- [sasl-mechanism] "SCRAM-SHA-512", "SCRAM-SHA-256", "PLAIN" 可选参数,当security-protocol为SASL_PLAINTEXT 时候指定
- cluster-server connect 集群地址
- schema-registry-url schema-registry 地址
- token 登录命令返回的token
### 返回结果
```
{
	"id": 14.0,
	"server": "http://localhost:8083",
	"defaultConfig": {
		"connector.class": "io.debezium.connector.mysql.MySqlConnector",
		"database.history.producer.sasl.mechanism": "SCRAM-SHA-512",
		"transforms.unwrap.delete.handling.mode": "rewrite",
		"tasks.max": "1",
		"database.history.producer.security.protocol": "SASL_PLAINTEXT",
		"time.precision.mode": "connect",
		"transforms": "route,unwrap",
		"database.history.consumer.security.protocol": "SASL_PLAINTEXT",
		"value.converter.schema.registry.url": "localhost:8081",
		"transforms.route.type": "org.apache.kafka.connect.transforms.RegexRouter",
		"transforms.route.regex": "([^.]+)\\.([^.]+)\\.([^.]+)",
		"transforms.unwrap.add.fields": "op,table",
		"producer.compression.type": "lz4",
		"transforms.unwrap.type": "io.debezium.transforms.ExtractNewRecordState",
		"value.converter": "io.confluent.connect.avro.AvroConverter",
		"transforms.route.replacement": "$1-$3",
		"key.converter": "io.confluent.connect.avro.AvroConverter",
		"key.converter.schema.registry.url": "localhost:8081",
		"database.history.consumer.sasl.mechanism": "SCRAM-SHA-512",
		"snapshot.mode": "schema_only"
	},
	"code": 200
}
```

## 查询 connect 集群列表
```
 sh acdc-api-connect.sh  --api-server http://localhost:8080 --list --token xxx.xxx.xxx-xxx

```
### 命令参数

- --list  查询列表
- token 登录命令返回的token

### 返回结果
```
{
	"clusters": [{
		"id": 14.0,
		"server": "http://localhost:8083",
		"connectorType": "SOURCE",
		"dataSystemType": "MYSQL",
		"defaultConfig": {
			"connector.class": "io.debezium.connector.mysql.MySqlConnector",
			"database.history.producer.sasl.mechanism": "SCRAM-SHA-512",
			"transforms.unwrap.delete.handling.mode": "rewrite",
			"tasks.max": "1",
			"database.history.producer.security.protocol": "SASL_PLAINTEXT",
			"time.precision.mode": "connect",
			"transforms": "route,unwrap",
			"database.history.consumer.security.protocol": "SASL_PLAINTEXT",
			"transforms.route.type": "org.apache.kafka.connect.transforms.RegexRouter",
			"value.converter.schema.registry.url": "localhost:8081",
			"transforms.route.regex": "([^.]+)\\.([^.]+)\\.([^.]+)",
			"producer.compression.type": "lz4",
			"transforms.unwrap.add.fields": "op,table",
			"transforms.unwrap.type": "io.debezium.transforms.ExtractNewRecordState",
			"value.converter": "io.confluent.connect.avro.AvroConverter",
			"transforms.route.replacement": "$1-$3",
			"key.converter": "io.confluent.connect.avro.AvroConverter",
			"database.history.consumer.sasl.mechanism": "SCRAM-SHA-512",
			"key.converter.schema.registry.url": "localhost:8081",
			"snapshot.mode": "schema_only"
		}
	}],
	"code": 200
}
```

## 查询集群

```
 sh acdc-api-connect.sh  --api-server http://localhost:8080 --get  --cluster-server http://localhost:8083  --token xxx.xxx.xxx-xxx

```
### 命令参数

- --get  查询
- cluster-server connect 集群地址
- token 登录命令返回的token
### 返回结果
```
{
	"cluster": {
		"id": 14.0,
		"connectorType": "SOURCE",
		"dataSystemType": "MYSQL",
		"server": "http://localhost:8083",
		"defaultConfig": {
			"database.history.producer.sasl.mechanism": "SCRAM-SHA-512",
			"connector.class": "io.debezium.connector.mysql.MySqlConnector",
			"transforms.unwrap.delete.handling.mode": "rewrite",
			"tasks.max": "1",
			"database.history.producer.security.protocol": "SASL_PLAINTEXT",
			"time.precision.mode": "connect",
			"transforms": "route,unwrap",
			"database.history.consumer.security.protocol": "SASL_PLAINTEXT",
			"transforms.route.type": "org.apache.kafka.connect.transforms.RegexRouter",
			"value.converter.schema.registry.url": "localhost:8081",
			"transforms.route.regex": "([^.]+)\\.([^.]+)\\.([^.]+)",
			"transforms.unwrap.add.fields": "op,table",
			"producer.compression.type": "lz4",
			"transforms.unwrap.type": "io.debezium.transforms.ExtractNewRecordState",
			"value.converter": "io.confluent.connect.avro.AvroConverter",
			"transforms.route.replacement": "$1-$3",
			"database.history.consumer.sasl.mechanism": "SCRAM-SHA-512",
			"key.converter.schema.registry.url": "localhost:8081",
			"key.converter": "io.confluent.connect.avro.AvroConverter",
			"snapshot.mode": "schema_only"
		}
	},
	"code": 200

```

## 修改默认配置
```
 sh acdc-api-connect.sh  --api-server http://localhost:8080 --update-default-config --key  tasks.max --value 100  --cluster-server http://localhost:8083  --token xxx.xxx.xxx-xxx

```
### 命令参数

- update-default-config  修改集群默认配置项
- cluster-server connect 集群地址
- key 配置项名称
- value 配置项值
- token 登录命令返回的token
### 返回结果
```
{
	"key": "tasks.max",
	"oldValue": "1",
	"newValue": "100",
	"code": 200
}
```
## 删除集群
```
 sh acdc-api-connect.sh  --api-server http://localhost:8080 --delete  --cluster-server http://localhost:8083  --token xxx.xxx.xxx-xxx
```
### 命令参数

- delete  删除
- cluster-server connect 集群地址
- token 登录命令返回的token
### 返回结果
```
{"code":200}
```
## 

