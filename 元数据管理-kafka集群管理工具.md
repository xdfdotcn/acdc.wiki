
## 创建集群
```
 sh acdc-api-kafka-cluster.sh  --api-server http://localhost:8080 --create  --bootstrap-server kafka:29092 --cluster-type INNER  --security-protocol PLAINTEXT  --token xxx.xxx.xxx-xxx

```
### 命令参数

- --create 创建
- bootstrap-server kafka server地址
- cluster-type INNER acdc所有的connector使用的kafka集群, TICDC 作为接收ticdc消息使用的kafka集群
- security-protocol "SASL_PLAINTEXT", "PLAINTEXT"  
- [sasl-mechanism] "SCRAM-SHA-512", "SCRAM-SHA-256", "PLAIN" 
- token 登录命令返回的token
### 返回结果
```
{
	"id": 1.0,
	"name": "INNER",
	"bootstrapServers": "kafka.:29092",
	"code": 200
}
```
## 查看集群
```
 sh acdc-api-kafka-cluster.sh  --api-server http://localhost:8080 --get  --bootstrap-server kafka:29092  --token xxx

```
### 命令参数

- --get 查询
- bootstrap-server kafka server地址
- token 登录命令返回的token
### 返回结果
```
{
	"id": 1.0,
	"name": "INNER",
	"bootstrapServers": "kafka.:29092",
	"code": 200
}
```
## 删除kafka 集群
```
 sh acdc-api-kafka-cluster.sh  --api-server http://localhost:8080 --delete  --bootstrap-server kafka:29092  --token xxx 

```

### 命令参数

- --delete 删除
- bootstrap-server kafka server地址
- token 登录命令返回的token

### 返回结果
```
{"code":200}
```
## 
