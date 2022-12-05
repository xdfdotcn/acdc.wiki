## 环境准备
- kafka 集群
- tidb kafka 集群 (如果需要使用TIDB source)
- mysql 数据库 (ACDC 管理后台依赖)

## 部署顺序
- acdc-schema-registry
- acdc-schema-registry-ui
- acdc-connect
- acdc-api
- acdc-controller
- acdc-ui
## 可选部署
acdc-connect-source-tidb
acdc-connect-sink-hive
acdc-connect-sink-kafka
## 
应用部署
### acdc-schema-registry 
**deployment**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: acdc-schema-registry
  namespace: acdc
  labels:
    k8s-app: acdc-schema-registry
spec:
  replicas: 1
  selector:
    matchLabels:
      k8s-app: acdc-schema-registry
  template:
    metadata:
      labels:
        k8s-app: acdc-schema-registry
        app.kubernetes.io/component: acdc-schema-registry
        app.kubernetes.io/name: acdc-schema-registry
        app.kubernetes.io/part-of: acdc
    spec:
      containers:
        - name: acdc-schema-registry
          image: confluentinc/cp-schema-registry
          env:
            - name: SCHEMA_REGISTRY_HOST_NAME
              valueFrom:
                fieldRef:
                  apiVersion: v1
                  fieldPath: status.podIP
            - name: SCHEMA_REGISTRY_LISTENERS
              value: http://$(SCHEMA_REGISTRY_HOST_NAME):8081
            - name: SCHEMA_REGISTRY_KAFKASTORE_BOOTSTRAP_SERVERS
              value: kafka:9093
            - name: SCHEMA_REGISTRY_KAFKASTORE_GROUP_ID
              value: acdc-schema-registy
            - name: SCHEMA_REGISTRY_MASTER_ELIGIBILITY
              value: 'true'
            - name:  SCHEMA_REGISTRY_KAFKASTORE_SECURITY_PROTOCOL
              value: SASL_PLAINTEXT
            - name: SCHEMA_REGISTRY_KAFKASTORE_SASL_MECHANISM
              value: SCRAM-SHA-512
            - name: SCHEMA_REGISTRY_KAFKASTORE_SASL_JAAS_CONFIG
              value: org.apache.kafka.common.security.scram.ScramLoginModule required username="admin" password="admin_password";
          resources:
            limits:
              cpu: '1'
              memory: 2Gi
            requests:
              cpu: '1'
              memory: 2Gi

```

- **SCHEMA_REGISTRY_KAFKASTORE_BOOTSTRAP_SERVERS** kafka集群地址
- **admin**  kafka集群 admin 账号
- **admin_password** kafka集群 admin 账号密码
### acdc-schema-registry-ui
**deployment**
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: acdc-schema-registry-ui
  namespace: acdc
  labels:
    k8s-app: acdc-schema-registry-ui
spec:
  replicas: 1
  selector:
    matchLabels:
      k8s-app: acdc-schema-registry-ui
  template:
    metadata:
      labels:
        k8s-app: acdc-schema-registry-ui
        app.kubernetes.io/component: acdc-schema-registry-ui
        app.kubernetes.io/name: acdc-schema-registry-ui
        app.kubernetes.io/part-of: acdc
    spec:
      containers:
        - name: acdc-schema-registry-ui
          image: landoop/schema-registry-ui
          env:
            - name: SCHEMAREGISTRY_URL
              value: http://schema_registry:8081
            - name: PROXY
              value: 'true'
          resources:
            limits:
              cpu: '1'
              memory: 1Gi
            requests:
              cpu: '1'
              memory: 1Gi

```

- **SCHEMAREGISTRY_URL** 之前部署好的acdc-schema-registry服务地址

### connect集群部署
 建议不同类型的 connector 服务, 单独部署一套connect集群, 建议如下命名规则

- acdc-connect-source-mysql
- acdc-connect-source-tidb
- acdc-connect-sink-jdbc
- acdc-connect-sink-hive
- acdc-connect-sink-kafka

**deployment**
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: acdc-connect-source-mysql
  namespace: acdc
  labels:
    k8s-app: acdc-connect-source-mysql
spec:
  replicas: 1
  selector:
    matchLabels:
      k8s-app: acdc-connect-source-mysql
  template:
    metadata:
      labels:
        k8s-app: acdc-connect-source-mysql
        app.kubernetes.io/component: acdc-connect-cluster
        app.kubernetes.io/name: acdc-connect-source-mysql
        app.kubernetes.io/part-of: acdc
      annotations:
        prometheus.io/path: /metrics
        prometheus.io/port: '8080'
        prometheus.io/scrape: 'true'
    spec:
      containers:
        - name: acdc-connect-source-mysql
          image: xdfdotcn/acdc-connect:1.9.5.Final-1.0.0-Alpha-SNAPSHOT-20221201094119
          env:
            - name: BOOTSTRAP_SERVERS
              value: kafka:9093
            - name: GROUP_ID
              value: source-mysql-cluster
            - name: CONFIG_STORAGE_TOPIC
              value: source-mysql-configs
            - name: OFFSET_STORAGE_TOPIC
              value: source-mysql-offsets
            - name: STATUS_STORAGE_TOPIC
              value: source-mysql-status
            - name: CONNECT_SECURITY_PROTOCOL
              value: SASL_PLAINTEXT
            - name: CONNECT_SASL_MECHANISM
              value: SCRAM-SHA-512
            - name: CONNECT_SASL_JAAS_CONFIG
              value: org.apache.kafka.common.security.scram.ScramLoginModule required username="admin" password="admin_password";
            - name: CONNECT_PRODUCER_SECURITY_PROTOCOL
              value: SASL_PLAINTEXT
            - name: CONNECT_PRODUCER_SASL_MECHANISM
              value: SCRAM-SHA-512
            - name: CONNECT_PRODUCER_SASL_JAAS_CONFIG
              value: org.apache.kafka.common.security.scram.ScramLoginModule required username="admin" password="admin_password";
            - name: CONNECT_CONSUMER_SECURITY_PROTOCOL
              value: SASL_PLAINTEXT
            - name: CONNECT_CONSUMER_SASL_MECHANISM
              value: SCRAM-SHA-512
            - name: CONNECT_CONSUMER_SASL_JAAS_CONFIG
              value: org.apache.kafka.common.security.scram.ScramLoginModule required username="admin" password="admin_password";
            - name: KAFKA_OPTS
              value: -javaagent:/kafka/etc/jmx_prometheus_javaagent.jar=8080:/kafka/etc/config.yml
            - name: TZ
              value: Asia/Shanghai
          resources:
            limits:
              cpu: '1'
              memory: 2Gi
            requests:
              cpu: '1'
              memory: 2Gi
          livenessProbe:
            httpGet:
              path: /
              port: 8083
              scheme: HTTP
            initialDelaySeconds: 60
            timeoutSeconds: 1
            periodSeconds: 5
            successThreshold: 1
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /
              port: 8083
              scheme: HTTP
            initialDelaySeconds: 60
            timeoutSeconds: 1
            periodSeconds: 5
            successThreshold: 1
            failureThreshold: 3

```

- **BOOTSTRAP_SERVERS** kafka集群地址
- **admin**  kafka集群 admin 账号
- **admin_password** kafka集群 admin 账号密码

### acdc-api
**deployment**
```
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: acdc
  name: acdc-api
  labels: {}
spec:
  replicas: 1
  selector:
    matchLabels:
      name: acdc-api
  template:
    metadata:
      labels:
        app: acdc-api
        name: acdc-api
        app.kubernetes.io/component: acdc-devops
        app.kubernetes.io/name: acdc-api
        app.kubernetes.io/part-of: acdc
    spec:
      containers:
        - name: acdc-api
          image: xdfdotcn/acdc-devops-backend-api:1.0.0-Alpha-SNAPSHOT
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
          env:
            - name: TZ
              value: Asia/Shanghai
            - name: SPRING_DATASOURCE_URL
              value: jdbc:mysql://meta_db:3306/acdc
            - name: SPRING_DATASOURCE_USERNAME
              value: root
            - name: SPRING_DATASOURCE_PASSWORD
              value: root
            - name: SERVER_PORT
              value: 8080
            - name: SPRING_PROFILES_ACTIVE
              value: prod
            - name: ACDC_APPROVAL_POLICY
              value: SKIP_ALL
            - name: ACDC_UI_CONFIG_GRAFANA_URL_CONNECTIONFOROPERATOR
              value: https://grafana/connection-connection-for-operator
            - name: ACDC_UI_CONFIG_GRAFANA_URL_TIDBSOURCECONNECTOR
              value: https://grafana/tidb-source-connector
            - name: ACDC_UI_CONFIG_GRAFANA_URL_CONNECTIONFORUSER
              value: https://grafana/connection-for-user
            - name: ACDC_UI_CONFIG_GRAFANA_URL_MYSQLSOURCECONNECTOR
              value: https://grafana/mysql-source-connector
            - name: ACDC_UI_CONFIG_GRAFANA_URL_CONNECTORS
              value: https://grafana/connectors
          resources:
            limits:
              cpu: 4000m
              memory: 16Gi
            requests:
              cpu: 4000m
              memory: 8Gi
          livenessProbe:
            httpGet:
              path: /api/v1/system/health-check
              port: 8080
              scheme: HTTP
            initialDelaySeconds: 60
            timeoutSeconds: 1
            periodSeconds: 5
            successThreshold: 1
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /api/v1/system/health-check
              port: 8080
              scheme: HTTP
            initialDelaySeconds: 60
            timeoutSeconds: 1
            periodSeconds: 5
            successThreshold: 1
            failureThreshold: 3

```
  ACDC 元数据管理使用的是mysql数据库,所以需要指定的自己mysql数据库地址

- SPRING_DATASOURCE_URL mysql数据库jdbc链接
- SPRING_DATASOURCE_USERNAME  mysql数据库用户名
- SPRING_DATASOURCE_PASSWORD mysql数据库密码

### acdc-controller
```
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: acdc
  name: acdc-controller
  labels: {}
spec:
  replicas: 1
  selector:
    matchLabels:
      name: acdc-controller
  template:
    metadata:
      labels:
        app: acdc-controller
        name: acdc-scheduler
        app.kubernetes.io/component: acdc-devops
        app.kubernetes.io/name: acdc-controller
        app.kubernetes.io/part-of: acdc
    spec:
      containers:
        - name: acdc-controller
          image: xdfdotcn/acdc-devops-backend-controller:1.0.0-Alpha-SNAPSHOT
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
          env:
            - name: TZ
              value: Asia/Shanghai
            - name: SPRING_DATASOURCE_URL
              value: jdbc:mysql://meta_db:3306/acdc
            - name: SPRING_DATASOURCE_USERNAME
              value: root
            - name: SPRING_DATASOURCE_PASSWORD
              value: root
            - name: SERVER_PORT
              value: 8080
            - name: SPRING_PROFILES_ACTIVE
              value: prod
          resources:
            limits:
              cpu: 4000m
              memory: 16Gi
            requests:
              cpu: 4000m
              memory: 16Gi
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
              scheme: HTTP
            initialDelaySeconds: 60
            timeoutSeconds: 1
            periodSeconds: 5
            successThreshold: 1
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
              scheme: HTTP
            initialDelaySeconds: 60
            timeoutSeconds: 1
            periodSeconds: 5
            successThreshold: 1
            failureThreshold: 3

```

数据库地址与 acdc-api中的数据库链接地址保持一致

- SPRING_DATASOURCE_URL : mysql数据库jdbc链接
- SPRING_DATASOURCE_USERNAME  mysql数据库用户名
- SPRING_DATASOURCE_PASSWORD mysql数据库密码

### acdc-ui
**deployment**
```
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: acdc
  name: acdc-ui
  labels: {}
spec:
  replicas: 1
  selector:
    matchLabels:
      name: acdc-ui
  template:
    metadata:
      labels:
        app: acdc-ui
        name: acdc-ui
        app.kubernetes.io/component: acdc-devops
        app.kubernetes.io/name: acdc-ui
        app.kubernetes.io/part-of: acdc
    spec:
      containers:
        - name: acdc-ui
          image: xdfdotcn/acdc-devops-ui:1.0.0-Alpha-SNAPSHOT
          ports:
            - name: http
              containerPort: 80
              protocol: TCP
          env:
            - name: TZ
              value: Asia/Shanghai
        	  - name: LISTEN_PORT
  	          value: 80
          	- name: ACDC_API_URL
              value: http://api:9602
          resources:
            limits:
              cpu: 800m
              memory: 1Gi
            requests:
              cpu: 400m
              memory: 500Mi

```
  

- LISTEN_PORT 监听的端口
- ACDC_API_URL 以上部署的acdc-api的服务地址

## 支持的配置项
### acdc-api
| 配置项 | 配置项说明 | 配置类型 |
| --- | --- | --- |
| SPRING_DATASOURCE_URL | ACDC 元数据管理,使用到到Mysql jdbc链接 | string |
| SPRING_DATASOURCE_USERNAME | ACDC 元数据管理,使用到到Mysql 用户名 | string |
| SPRING_DATASOURCE_PASSWORD | ACDC 元数据管理,使用到到Mysql 密码 | string |
| SPRING_PROFILES_ACTIVE | [dev,uat,prod] 开发,测试,生产 | string |
| SERVER_PORT | 服务端口 | int |
| ACDC_UI_CONFIG_GRAFANA_URL_CONNECTIONFOROPERATOR | 链路管理页面, 链路运行状态grafana监控地址(运维侧) | string |
| ACDC_UI_CONFIG_GRAFANA_URL_CONNECTIONFORUSER | 链路管理页面, 链路运行状态grafana监控地址(用户侧) | string |
| ACDC_UI_CONFIG_GRAFANA_URL_TIDBSOURCECONNECTOR | 链路管理页面, tidb source connector grafana监控地址 | string |
| ACDC_UI_CONFIG_GRAFANA_URL_MYSQLSOURCECONNECTOR | 链路管理页面, mysql source connector grafana监控地址 | string |
| ACDC_UI_CONFIG_GRAFANA_URL_CONNECTORS | connector grafana 监控地址(系统维度) | string |
| ACDC_APPROVAL_POLICY | 审批策略,[SKIP_ALL,DEFAULT]
SKIP_ALL: 无审批节点,链路申请完可以直接启动链路
DEFAULT: 两个审批节点,需要源端负责人审批,和DBA进行审批,审批通过之后才可以启动链路
具体请参考[链路审批](https://github.com/xdfdotcn/acdc/wiki/%E9%93%BE%E8%B7%AF%E5%AE%A1%E6%89%B9)
 | string |
| SPRING_MAIL_HOST | 系统邮件服务地址 | string |
| SPRING_MAIL_PORT | 系统邮件服务端口 | int |
| SPRING_MAIL_USERNAME | 系统邮件服务用户 | string |
| SPRING_MAIL_PASSWORD | 系统邮件服务密码 | string |
| ACDC_MAIL_FROMEMAILADDRESS | 系统邮箱地址, 用于发送审批邮件 | string |
| ACDC_MAIL_CCEMAILADDRESS | 发送邮件,默认的抄送人 | string |
| ACDC_APPROVAL_BASEURL | {HOST}connection/connectionRequisition/{connectionRequisitionId}/approval 1.只需要替换掉${HOST}内容 2. HOST: **acdc-ui**的服务地址 3. 申请链路,触发邮件审批,邮件模板中嵌入的系统访问链接'| string |
| ACDC_RUNTIME_HOST_RANGES | 1. 关系型数据库的**授权ip通配符**配置,acdc在录入关系型数据库实例时候预先进行权限校验,比如: binlog相关权限,查询相关权限等,如果开通的权限不足,会导致数据录入失败,防止后续链路启动失败 2. 判断这些ip段是否给acdc系统授权了必要权限 3. 这些ip段对应acdc系统部署的物理机ip段| list|
| ACDC_RUNTIME_HOST_IPS | 关系型数据库的**授权ip列表**配置 | list |
| ACDC_HIVE_JDBC_URL | hive 元数据库 mysql jdbc 地址 | string |
| ACDC_HIVE_JDBC_USER | hive 元数据库 mysql 用户名 | string |
| ACDC_HIVE_JDBC_PASSWORD | hive 元数据库 mysql 密码 | string |

### acdc-controller
| 配置项 | 配置项说明 | 配置类型 |
| --- | --- | --- |
| SPRING_DATASOURCE_URL | ACDC 元数据管理,使用到到Mysql jdbc链接 | string |
| SPRING_DATASOURCE_USERNAME | ACDC 元数据管理,使用到到Mysql 用户名 | string |
| SPRING_DATASOURCE_PASSWORD | ACDC 元数据管理,使用到到Mysql 密码 | string |
| SPRING_PROFILES_ACTIVE | [dev,uat,prod] 开发,测试,生产 | string |
| SERVER_PORT | 服务端口 | int |

### acdc-ui
| 配置项 | 配置项说明 | 配置类型 |
| --- | --- | --- |
| LISTEN_PORT | 监听的端口 | string |
| ACDC_API_URL | acdc-api的服务地址 | string |

