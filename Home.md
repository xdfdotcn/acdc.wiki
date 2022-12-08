# 快速开始

## 环境准备

- **linux** 或 **mac os**
- **docker** 20.10.5 以上版本
- **docker-compose** v2.1.1 以上版本
## docker&docker-compose安装
[Docker及Docker Compose 安装](https://github.com/xdfdotcn/acdc/wiki/Docker-%E5%8F%8A-Docker-Compose-%E5%AE%89%E8%A3%85)
## 本地部署

### 下载源码

```
git clone https://github.com/xdfdotcn/acdc.git
```

### 进入部署目录执行脚本
```
cd acdc/deployment/quick-start
sh start.sh
```
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669871207897-bbf7b474-a539-4c65-83ae-9caa92d97975.png#averageHue=%231b1c1e&clientId=u9c8d3cba-a326-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=601&id=u26f88610&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1202&originWidth=2874&originalType=binary&ratio=1&rotation=0&showTitle=false&size=520846&status=done&style=none&taskId=ua876f896-3ddd-42cf-9059-6474f71f2f6&title=&width=1437)
### 等待脚本启动完成,进入ACDC系统
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669871320787-05d0cf54-ec93-4190-a9ee-ccac2ad5c721.png#averageHue=%231b1c1e&clientId=u9c8d3cba-a326-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=114&id=u85005d6d&margin=%5Bobject%20Object%5D&name=image.png&originHeight=228&originWidth=2848&originalType=binary&ratio=1&rotation=0&showTitle=false&size=65082&status=done&style=none&taskId=u7d03b661-f568-4af4-8fb4-408080bad7f&title=&width=1424)

### 登录ACDC系统
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669871381775-0c9ae8e9-8ba5-42e3-a9f8-354f13bb716b.png#averageHue=%23040404&clientId=u9c8d3cba-a326-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=676&id=u0c844bbe&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1352&originWidth=2874&originalType=binary&ratio=1&rotation=0&showTitle=false&size=287603&status=done&style=none&taskId=u3c2ff3e1-4f0b-4c36-a5ad-f83fa9cccd6&title=&width=1437)

### 创建源数据和目标端数据库


 1. 进入ACDC 元数据管理容器

```
docker exec -it acdc_meta_db sh
```

2. 登录到mysql数据库

```
mysql -h 0.0.0.0 -uroot -proot
```

3. 创建测试的数据库和数据表
- **source库,source表**
- **sink库,sink表**
```
CREATE DATABASE source;
USE source;
CREATE TABLE `source_message` (
  `id` int(11) NOT NULL,
  `content` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
CREATE DATABASE sink;
USE sink;
CREATE TABLE `sink_message` (
  `id` int(11) NOT NULL,
  `content` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669872522964-9b47c0b2-1288-4c5f-b825-0b25b6df4903.png#averageHue=%231c1d1f&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=822&id=uedf02744&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1644&originWidth=2878&originalType=binary&ratio=1&rotation=0&showTitle=false&size=721537&status=done&style=none&taskId=u56356b08-4cf0-40fb-8c21-66a26b67727&title=&width=1439)

### **创建源端元数据**

- 项目
- 数据库集群 **注意**: **集群名只能为英文**
- 数据库实例

![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669872675629-c7d03b02-7119-48ef-b8f4-e1dd7e4262ca.png#averageHue=%23100f0f&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=817&id=u6d944a5d&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1634&originWidth=2872&originalType=binary&ratio=1&rotation=0&showTitle=false&size=288491&status=done&style=none&taskId=uadcde12f-adfc-4b99-bfb7-1f9e92b5b8b&title=&width=1436)

![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669872721050-e6d85bd6-80e6-47c1-9a03-98da1c4e118f.png#averageHue=%23100f0f&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=464&id=uc09bcd87&margin=%5Bobject%20Object%5D&name=image.png&originHeight=928&originWidth=2878&originalType=binary&ratio=1&rotation=0&showTitle=false&size=258666&status=done&style=none&taskId=u95a204ec-7fbb-4ff6-a319-56fd35c6671&title=&width=1439)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669872739417-08afb7bf-593d-4f39-b939-282b84037aab.png#averageHue=%230d0d0d&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=580&id=u71adb411&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1160&originWidth=2878&originalType=binary&ratio=1&rotation=0&showTitle=false&size=249946&status=done&style=none&taskId=u9da7ae26-51c9-4dde-9034-a7ec3bbbc8c&title=&width=1439)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669872760249-45753154-03b8-44f0-8ed8-01b6931d0026.png#averageHue=%231a1a1a&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=535&id=ud90680a1&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1070&originWidth=2878&originalType=binary&ratio=1&rotation=0&showTitle=false&size=150408&status=done&style=none&taskId=u2d7d55d7-24d4-4be7-ae70-561717b2c04&title=&width=1439)

![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669872873347-572e47fa-2c04-4215-b88c-3306c1d7ce32.png#averageHue=%23151313&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=813&id=u4cd6c36f&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1626&originWidth=2878&originalType=binary&ratio=1&rotation=0&showTitle=false&size=235839&status=done&style=none&taskId=udf2b17eb-f9b0-4d69-91f6-c99e1af4cda&title=&width=1439)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669872922967-b463a59e-6a4b-4278-abf4-54faaac107a2.png#averageHue=%23191818&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=428&id=uc47dd0e0&margin=%5Bobject%20Object%5D&name=image.png&originHeight=856&originWidth=2848&originalType=binary&ratio=1&rotation=0&showTitle=false&size=170539&status=done&style=none&taskId=ubb6f0428-92cf-4c1a-9ae0-742330203f5&title=&width=1424)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669872963077-2f05a9fb-1a2c-46c2-8c8f-bf39891b461d.png#averageHue=%231b1b1b&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=518&id=u7df19439&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1036&originWidth=2864&originalType=binary&ratio=1&rotation=0&showTitle=false&size=178852&status=done&style=none&taskId=ua04b74bb-5d97-41d1-b83b-b16bce87f10&title=&width=1432)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669873042959-7b9ddcdb-3b09-409e-aa2a-9e4cefe6c788.png#averageHue=%23191919&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=497&id=u9a324975&margin=%5Bobject%20Object%5D&name=image.png&originHeight=994&originWidth=2872&originalType=binary&ratio=1&rotation=0&showTitle=false&size=205667&status=done&style=none&taskId=u2cdf3a7a-83b0-48ad-b8c3-e0a399ae6d1&title=&width=1436)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669873086970-224662fe-e0dd-4786-bdd8-bb39deab26b6.png#averageHue=%231a1a1a&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=485&id=ufd190df6&margin=%5Bobject%20Object%5D&name=image.png&originHeight=970&originWidth=2850&originalType=binary&ratio=1&rotation=0&showTitle=false&size=170472&status=done&style=none&taskId=u0ef0b80b-0f88-4238-92ff-2b30bf57a25&title=&width=1425)

### **创建目标端元数据**

- 项目
- 数据库集群 **注意**: **集群名只能为英文**
- 数据库实例

![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669873156928-83943e16-2754-4de9-87fc-f617f4ba4e95.png#averageHue=%230d0d0d&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=580&id=KtG1U&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1160&originWidth=2864&originalType=binary&ratio=1&rotation=0&showTitle=false&size=262823&status=done&style=none&taskId=u641fde50-3e1f-4768-a961-7a776cd6bf7&title=&width=1432)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669873225837-8f36f128-1551-431b-b795-fc748f1f65b7.png#averageHue=%230f0f0f&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=820&id=u6c417682&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1640&originWidth=2878&originalType=binary&ratio=1&rotation=0&showTitle=false&size=268408&status=done&style=none&taskId=u62e8d31b-1b3f-43c0-baac-cab42771439&title=&width=1439)

![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669873339950-ffa4fd2a-86bb-4f2e-a11e-cd1d2d46c91d.png#averageHue=%230f0f0e&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=546&id=ua43f1e3a&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1092&originWidth=2860&originalType=binary&ratio=1&rotation=0&showTitle=false&size=286235&status=done&style=none&taskId=u8034d4e1-bd82-456d-a335-5d23e26431b&title=&width=1430)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669873362607-0e5336ba-f02c-4c22-9c13-4fe3ed6dc616.png#averageHue=%231b1a1a&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=460&id=u53cb97de&margin=%5Bobject%20Object%5D&name=image.png&originHeight=920&originWidth=2868&originalType=binary&ratio=1&rotation=0&showTitle=false&size=153391&status=done&style=none&taskId=u206f3d9c-1e4e-4b1c-b429-c92b3c42674&title=&width=1434)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669873393546-a092a087-c677-4f22-bdd1-1b6eef91de49.png#averageHue=%23131313&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=809&id=u931cdbcd&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1618&originWidth=2878&originalType=binary&ratio=1&rotation=0&showTitle=false&size=197845&status=done&style=none&taskId=u76c2f2cc-b0b6-4ac0-8905-f443f6b6fe0&title=&width=1439)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669873422312-75c63103-7286-4041-ac3e-2cca9dc3bb92.png#averageHue=%23171717&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=691&id=u5c891f95&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1382&originWidth=2868&originalType=binary&ratio=1&rotation=0&showTitle=false&size=197916&status=done&style=none&taskId=u8121d9e4-8705-4cee-b94a-0039dcf4fd4&title=&width=1434)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669873442129-6c970c0e-b276-4ffb-9de0-83b7c5700b68.png#averageHue=%23181717&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=580&id=uf1cd157a&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1160&originWidth=2878&originalType=binary&ratio=1&rotation=0&showTitle=false&size=174848&status=done&style=none&taskId=udb5f9618-48ab-4e06-bdb8-0b3db92668a&title=&width=1439)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669873481248-617658da-2949-4157-9d19-08c13ac1da58.png#averageHue=%23191919&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=536&id=u61bc011c&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1072&originWidth=2878&originalType=binary&ratio=1&rotation=0&showTitle=false&size=195484&status=done&style=none&taskId=u3319eb5d-a6b4-44b3-a986-038d217c111&title=&width=1439)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669873607203-ba9718c4-c65c-4a41-960e-facf255b7c9e.png#averageHue=%23171717&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=737&id=ua80d61e3&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1474&originWidth=2870&originalType=binary&ratio=1&rotation=0&showTitle=false&size=209434&status=done&style=none&taskId=u64ac1bd8-a71f-4904-bfa5-74a8bd61a2a&title=&width=1435)
### 创建链路

- 选择 源端项目 -> 源端集群 -> 源端数据库 -> 源端数据集
- 选择 目标端项目 -> 目标端集群 -> 目标端数据库 -> 目标端实例  -> 目标端数据集

![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669873815294-19e7bd6d-a76e-4957-8864-75f43df272e0.png#averageHue=%230d0c0c&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=570&id=u7ae33b84&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1140&originWidth=2872&originalType=binary&ratio=1&rotation=0&showTitle=false&size=224580&status=done&style=none&taskId=u9d861145-2bfb-4c0c-9cb4-74e6e7398b1&title=&width=1436)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669873891574-5673bcbe-cb96-49b0-8f4d-f4f92d9fc43f.png#averageHue=%231d1d1d&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=565&id=ubb257364&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1130&originWidth=2870&originalType=binary&ratio=1&rotation=0&showTitle=false&size=299679&status=done&style=none&taskId=u3b7777a7-2a6f-4f87-8296-72f10eb4e3e&title=&width=1435)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669873922826-0c0c37ce-8cb7-4d44-a52b-726fdfd2c6a0.png#averageHue=%231d1d1d&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=629&id=u57cdca8b&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1258&originWidth=2868&originalType=binary&ratio=1&rotation=0&showTitle=false&size=282832&status=done&style=none&taskId=uc07f0468-809e-489c-a24f-22802adbccc&title=&width=1434)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669873956763-36e31c5f-734f-49dc-8377-92361205e0f6.png#averageHue=%231d1c1c&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=529&id=u11ae04d7&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1058&originWidth=2760&originalType=binary&ratio=1&rotation=0&showTitle=false&size=330669&status=done&style=none&taskId=uf1d5c5da-9d1c-4aa0-b625-4209b196a7e&title=&width=1380)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669874012682-13f673b2-ac59-46ac-86c3-74c145fd277c.png#averageHue=%231c1c1c&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=674&id=ub9530e66&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1348&originWidth=2868&originalType=binary&ratio=1&rotation=0&showTitle=false&size=311419&status=done&style=none&taskId=u8bd7ed97-5767-40bd-a4a2-eae0e7a6122&title=&width=1434)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669874030517-bed112d2-b586-4e59-bb45-bcef15bab155.png#averageHue=%23212121&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=342&id=u4912a83a&margin=%5Bobject%20Object%5D&name=image.png&originHeight=684&originWidth=2812&originalType=binary&ratio=1&rotation=0&showTitle=false&size=217713&status=done&style=none&taskId=uad2ff04b-1bf8-410f-86c5-5ba3e2eec11&title=&width=1406)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669874060621-2e08fe58-e489-4ea0-8db1-964e7b9449bf.png#averageHue=%23212020&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=722&id=uf531b898&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1444&originWidth=2852&originalType=binary&ratio=1&rotation=0&showTitle=false&size=326247&status=done&style=none&taskId=uca6add96-d3e1-4ce3-bc44-48a521a64a6&title=&width=1426)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669874103751-152a9f8d-7ed5-4881-9b3f-600057f098e7.png#averageHue=%230c0b0b&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=517&id=ud44c1a8f&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1034&originWidth=2874&originalType=binary&ratio=1&rotation=0&showTitle=false&size=258926&status=done&style=none&taskId=u15f999c4-5c25-4719-83a0-69cfef6e6d7&title=&width=1437)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669874133895-64d932eb-813c-4fcb-9387-74da66faf7ec.png#averageHue=%23101010&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=640&id=u350b5aed&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1280&originWidth=2864&originalType=binary&ratio=1&rotation=0&showTitle=false&size=385095&status=done&style=none&taskId=u9ae261ba-fc0f-4efc-94cc-03704f1fb60&title=&width=1432)

### 启动链路

- 需要等待一会,可以点击刷新按钮查看当前任务的最新状态
- 链路状态为**运行中**代表启动完成

![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669874172951-ce713752-d47a-483c-a91a-c6618e715597.png#averageHue=%23100f0f&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=604&id=ubc1b4d4e&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1208&originWidth=2866&originalType=binary&ratio=1&rotation=0&showTitle=false&size=367226&status=done&style=none&taskId=ua6cabacd-6dfe-45c6-b65b-d6e558a0ca3&title=&width=1433)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669874253207-5ca5e09c-f6ef-4343-b104-1ec5242482ba.png#averageHue=%23111010&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=555&id=u28637cff&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1110&originWidth=2872&originalType=binary&ratio=1&rotation=0&showTitle=false&size=374574&status=done&style=none&taskId=u64b08bd3-97d8-4a93-8943-7040c776703&title=&width=1436)
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669875041037-71c0aea4-3a6f-4ad0-baba-6e99b848ff53.png#averageHue=%23111111&clientId=ua3df54bd-7621-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=558&id=u8bdbe3e5&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1116&originWidth=2878&originalType=binary&ratio=1&rotation=0&showTitle=false&size=369879&status=done&style=none&taskId=ufc7b7c6d-48ec-4342-9705-18f8b47c6c3&title=&width=1439)

### 体验ACDC

- **变更源端数据集信息,增加一条数据**
- **目标端数据集会实时同步上游数据的变更,增加一条数据**
```
USE source;
INSERT INTO source_message VALUES (1,'hello acdc');
USE sink;
SELECT * FROM sink_message;
```

![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669874631990-d072b59c-7923-4df6-92ea-a2bd4b936bc8.png#averageHue=%231b1c1e&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=225&id=u4c60c882&margin=%5Bobject%20Object%5D&name=image.png&originHeight=450&originWidth=2712&originalType=binary&ratio=1&rotation=0&showTitle=false&size=149542&status=done&style=none&taskId=ucb58e4cf-9f9a-4924-82ca-1e7731c8c2c&title=&width=1356)

- **变更源端数据集信息,修改一条数据**
- **目标端数据集会实时同步上游数据的变更,需改一条数据**
```
USE source;
UPDATE source_message SET content='hello a cdc' WHERE id=1;
USE sink;
SELECT * FROM sink_message;
```
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1669874791949-4a20966c-5cd5-43c4-bf91-acc81e48cd96.png#averageHue=%231b1c1e&clientId=u1729f0b4-ab29-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=217&id=u9c5c8a73&margin=%5Bobject%20Object%5D&name=image.png&originHeight=434&originWidth=2868&originalType=binary&ratio=1&rotation=0&showTitle=false&size=139320&status=done&style=none&taskId=u302fbe73-adcb-4da4-89d3-0df32456bd1&title=&width=1434)


## grafana 监控地址

- 如果为虚拟机部署,请修改 'docker-compose.yml' grafana 配置的相关地址, 把对应的 '127.0.0.1' 替换成物理机对应的真实ip地址

```
  api:
    image: xdfdotcn/acdc-devops-backend-api:1.0.0-Alpha-SNAPSHOT
    container_name: acdc_api
    ports:
      - "9602:9602"
    networks:
      - acdcnet
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 4G
    restart: on-failure
    depends_on:
      - meta_db
    environment:
      - "SPRING_DATASOURCE_URL=jdbc:mysql://meta_db:3306/acdc?useUnicode=true&characterEncoding=utf8&useSSL=false&useLegacyDatetimeCode=false&createDatabaseIfNotExist=true"
      - "SPRING_DATASOURCE_USERNAME=root"
      - "SPRING_DATASOURCE_PASSWORD=root"
      - "SPRING_PROFILES_ACTIVE=dev"
      - "SERVER_PORT=9602"
      - "ACDC_APPROVAL_POLICY=SKIP_ALL"
      - "ACDC_UI_CONFIG_GRAFANA_URL_CONNECTIONFOROPERATOR=http://127.0.0.1:3000/d/XtztcTk4z/connection-for-operation?orgId=1&refresh=30s&kiosk=tv"
      - "ACDC_UI_CONFIG_GRAFANA_URL_TIDBSOURCECONNECTOR=http://127.0.0.1:3000/d/_9i0l1z4z/tidb-source-connector?orgId=1&refresh=30s&kiosk=tv"
      - "ACDC_UI_CONFIG_GRAFANA_URL_CONNECTIONFORUSER=http://127.0.0.1:3000/d/LE5t0bR4k/connection-for-user?orgId=1&refresh=30s&kiosk=tv"
      - "ACDC_UI_CONFIG_GRAFANA_URL_MYSQLSOURCECONNECTOR=http://127.0.0.1:3000/d/72ubUJk4z/mysql-source-connector?orgId=1&refresh=30s&kiosk=tv"
      - "ACDC_UI_CONFIG_GRAFANA_URL_CONNECTORS=http://127.0.0.1:3000/d/q2M9dhGVz/connectors?orgId=1&refresh=30s&kiosk=tv"
      - "SPRING_MAIL_HOST=place_holder"
      - "SPRING_MAIL_PORT=6666"
      - "SPRING_MAIL_USERNAME=place_holder"
      - "SPRING_MAIL_PASSWORD=place_holder"
      - "ACDC_HIVE_JDBC_URL=place_holder"
      - "ACDC_HIVE_JDBC_USER=place_holder"
      - "ACDC_HIVE_JDBC_PASSWORD=place_holder"
      - "ACDC_MAIL_FROMEMAILADDRESS=place_holder"
      - "ACDC_MAIL_CCEMAILADDRESS=place_holder"
      - "YOUR_HOST=place_holder"
```