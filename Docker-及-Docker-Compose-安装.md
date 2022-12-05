## 环境准备
- linux服务器 CentOS Linux release 7.9.2009 (linux版本仅供参考)
- 服务器可以正常链接互联网
## docker 安装
### 关闭防火墙
```
systemctl stop firewalld
```
### 安装docker 依赖组件
```
yum -y install yum-utils device-mapper-persistent-data lvm2
```

### 设置下载Docker的镜像源为阿里云
```
yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
```

### 安装Docker服务
```
yum -y install docker-ce
```

### 安装成功后，启动Docker并设置开机自启
```
# 启动Docker服务
systemctl start docker

# 设置开机自动启动
systemctl enable docker
```

### 测试Docker安装是否成功
```
docker version
```
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1662002200430-3b2a3b70-c398-4bb7-9f15-50c1579f095e.png#averageHue=%231c1d1f&clientId=u3461523c-6da8-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=1248&id=ue0c581c7&name=image.png&originHeight=1248&originWidth=2856&originalType=binary&ratio=1&rotation=0&showTitle=false&size=569415&status=done&style=none&taskId=u23e0fe27-c24f-4495-a6d0-d61c1c1fb57&title=&width=2856)

### 配置docker镜像下载地址
因为网络问题,有时候会经常下载镜像失败,可以修改一下docker镜像地址

创建daemon.json, 如果没有这个文件,则直接创建一个
```
vi /etc/docker/daemon.json
```
增加如下配置
```
{
  "registry-mirrors": ["https://reg-mirror.qiniu.com"]
}

```
重启docker让配置生效
```
sudo systemctl daemon-reload
sudo systemctl restart docker

```

**其他国内的镜像地址推荐**

网易
 [http://hub-mirror.c.163.com](http://hub-mirror.c.163.com)

daocloud
[http://f1361db2.m.daocloud.io](http://f1361db2.m.daocloud.io)

docker中国
[https://registry.docker-cn.com](https://link.segmentfault.com/?enc=PyxvibmxB27ngQ8kUG6D1Q%3D%3D.jG4hNndBBIb3HQt4o3BBrwYRUkoFOBuoIH7q%2BiCa%2BgU%3D)

## Docker Compose 安装
源码Git地址:  [https://github.com/docker/compose/releases/tag/v2.2.1](https://github.com/docker/compose/releases/tag/v2.2.1)

### 下载二进制文件
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1662019078085-1a3ad3f9-256e-4b1e-9ec7-0ea831e5d9a6.png#averageHue=%23070a0e&clientId=ue5dba304-137c-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=1406&id=ub3b51e41&name=image.png&originHeight=1406&originWidth=2850&originalType=binary&ratio=1&rotation=0&showTitle=false&size=1494968&status=done&style=none&taskId=u75f108aa-9253-4497-bac1-f1f1e49efad&title=&width=2850)

### 上传到服务器,设置为全局可执行的命令
```
# 把下载好的文件上传到服务器中
scp Downloads/docker-compose-linux-x86_64 root@192.168.56.2:/root/tmp

# 查看当前环境变量配置的路径
echo $PATH

# 把docker-compose 设置为全局可执行的命令
mv docker-compose-linux-x86_64 /usr/bin/docker-compose

# 设置可执行权限
chmod +x /usr/bin/docker-compose


```
### 检测是否安装成功
```
docker-compose --version
```
![image.png](https://cdn.nlark.com/yuque/0/2022/png/21604005/1662019959878-69e44598-cd9f-4412-a233-5792074fc971.png#averageHue=%231e1f21&clientId=ue5dba304-137c-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=23&id=uabfe5fc9&name=image.png&originHeight=90&originWidth=2878&originalType=binary&ratio=1&rotation=0&showTitle=false&size=60015&status=done&style=none&taskId=u673fa625-d3c9-4c81-935e-078d493864c&title=&width=747)

# Docker常用命令
## 

