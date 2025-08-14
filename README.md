# Docker 开发环境项目

## 📋 项目概述

这是一个基于 Docker Compose 的完整开发环境项目，**专门为 macOS 系统设计**，集成了搜索、消息队列、数据库、缓存、对象存储、服务发现等核心组件，为微服务应用提供基础设施支持。

> 💡 **macOS 专用**: 本项目针对 macOS 系统进行了优化，包含 macOS 特定的路径配置和性能调优。

## 🏗️ 架构组件

### 🔍 搜索与分析 (ELK Stack)
- **Elasticsearch 8.12.0** - 分布式搜索引擎
- **Kibana 8.12.0** - 数据可视化平台
- **Logstash 8.12.0** - 日志收集与处理
- **IK 分词器 8.12.0** - 中文分词插件

### 📨 消息队列
- **Kafka 2.8.1** - 分布式流处理平台
- **Zookeeper 3.8.0** - 分布式协调服务
- **Kafka Manager 1.3.3.22** - Kafka 管理界面
- **RabbitMQ 3.12.6** - 消息中间件

### 🗄️ 数据库
- **MySQL 8.0.33** - 关系型数据库
- **MongoDB 4.2.1** - 文档型数据库

### 💾 缓存
- **Redis 6.2.6** - 内存数据库/缓存

### ☁️ 对象存储
- **MinIO** - 对象存储服务

### 🔧 服务治理
- **Nacos** - 服务发现与配置管理
- **Nginx** - 反向代理服务器

## 📁 项目结构

```
docker/
├── docker-base.yml              # 主配置文件（整合所有服务）
├── yml/                         # 分服务配置文件（可单独启动）
│   ├── docker-es.yml           # Elasticsearch 配置（包含 ES、Kibana、Logstash）
│   ├── docker-kafka.yml        # Kafka 配置（包含 Kafka、Zookeeper、Kafka Manager）
│   ├── docker-mongo.yml        # MongoDB 配置
│   ├── docker-mysql.yml        # MySQL 配置
│   ├── docker-rabbitmq.yml     # RabbitMQ 配置
│   ├── docker-redis.yml        # Redis 配置
│   ├── docker-minio.yml        # MinIO 配置
│   ├── docker-nacos.yml        # Nacos 配置
│   └── docker-nginx.yml        # Nginx 配置
├── mydata/                      # 数据持久化目录
│   ├── es/                     # Elasticsearch 数据
│   ├── kafka/                  # Kafka 数据
│   ├── mongodb/                # MongoDB 数据
│   ├── mysql/                  # MySQL 数据
│   ├── rabbitmq/               # RabbitMQ 数据
│   ├── redis/                  # Redis 数据
│   ├── minio/                  # MinIO 数据
│   └── zookeeper/              # Zookeeper 数据
├── elasticsearch/              # Elasticsearch 配置
│   └── node1/
│       ├── logs/               # 日志目录
│       └── plugins/            # 插件目录（包含 IK 分词器）
├── logstash/                   # Logstash 配置
│   ├── config/                 # 配置文件
│   ├── pipeline/               # 管道配置
│   └── logs/                   # 日志目录
├── mongodb/                    # MongoDB 配置
│   ├── conf/                   # 配置文件
│   └── log/                    # 日志目录
├── mysql/                      # MySQL 配置
│   └── conf/                   # 配置文件
├── rabbitmq/                   # RabbitMQ 配置
│   ├── conf/                   # 配置文件
│   └── log/                    # 日志目录
├── redis/                      # Redis 配置
│   └── redis.conf              # Redis 配置文件
├── nacos/                      # Nacos 配置
│   ├── conf/                   # 配置文件
│   └── logs/                   # 日志目录
└── nginx/                      # Nginx 配置
    ├── conf/                   # 配置文件
    ├── html/                   # 静态文件
    ├── logs/                   # 日志目录
    └── ssl/                    # SSL 证书
```

## 🚀 快速开始

### 环境要求

- **Docker**: 20.10.5+
- **Docker Compose**: 1.29.0+
- **操作系统**: macOS (仅支持 macOS 系统)
- **内存**: 建议 8GB+
- **磁盘空间**: 建议 20GB+

**⚠️ 重要说明**: 本项目专门为 macOS 系统设计，配置文件和路径都基于 macOS 环境。如果您使用其他操作系统，需要相应调整配置。

### 安装步骤

1. **克隆项目**
   ```bash
   git clone <repository-url>
   cd docker
   ```

2. **启动所有服务**
   ```bash
   docker-compose -f docker-base.yml up -d
   ```

3. **启动特定服务**
   ```bash
   # 启动 ELK 栈
   docker-compose -f docker-base.yml up -d elasticsearch kibana logstash
   
   # 启动数据库服务
   docker-compose -f docker-base.yml up -d mysql mongodb redis
   
   # 启动消息队列
   docker-compose -f docker-base.yml up -d kafka zookeeper rabbitmq
   ```

### 单独启动服务

如果您需要单独启动某个服务，可以使用 `yml/` 目录下的独立配置文件：

```bash
# 进入 yml 目录
cd yml/

# 启动 Elasticsearch
docker-compose -f docker-es.yml up -d

# 启动 Kafka 集群
docker-compose -f docker-kafka.yml up -d

# 启动 MySQL
docker-compose -f docker-mysql.yml up -d

# 启动 MongoDB
docker-compose -f docker-mongo.yml up -d

# 启动 Redis
docker-compose -f docker-redis.yml up -d

# 启动 RabbitMQ
docker-compose -f docker-rabbitmq.yml up -d

# 启动 MinIO
docker-compose -f docker-minio.yml up -d

# 启动 Nacos
docker-compose -f docker-nacos.yml up -d

# 启动 Nginx
docker-compose -f docker-nginx.yml up -d
```

**注意**: 使用独立配置文件时，请确保修改配置文件中的绝对路径为您自己的路径。

## 📁 yml 目录详细说明

### 独立配置文件用途

`yml/` 目录包含了各个服务的独立 Docker Compose 配置文件，这些文件可以单独使用来启动特定的服务组合。

### 配置文件说明

| 配置文件 | 包含服务 | 端口 | 用途 |
|---------|---------|------|------|
| `docker-es.yml` | Elasticsearch, Kibana, Logstash | 9200, 5601, 5044, 5001, 9600 | ELK 日志分析栈 |
| `docker-kafka.yml` | Kafka, Zookeeper, Kafka Manager | 9092, 2181, 9010 | 消息队列和流处理 |
| `docker-mysql.yml` | MySQL | 3306 | 关系型数据库 |
| `docker-mongo.yml` | MongoDB | 27017 | 文档型数据库 |
| `docker-redis.yml` | Redis | 6379 | 缓存和内存数据库 |
| `docker-rabbitmq.yml` | RabbitMQ | 5672, 15672 | 消息中间件 |
| `docker-minio.yml` | MinIO | 9000, 9001 | 对象存储 |
| `docker-nacos.yml` | Nacos | 8848 | 服务发现和配置管理 |
| `docker-nginx.yml` | Nginx | 80, 443 | 反向代理和负载均衡 |

### 路径配置说明

**重要**: 这些配置文件中的绝对路径基于 macOS 系统设计，需要根据您的实际 macOS 环境进行调整。

#### 需要修改的路径示例

```yaml
# 示例：docker-es.yml 中的路径配置
volumes:
  # 数据目录：存储索引和文档数据
  - /Users/guopeng/docker/mydata/es/data:/usr/share/elasticsearch/data
  # 日志目录：存储 Elasticsearch 日志文件
  - /Users/guopeng/docker/elasticsearch/node1/logs:/usr/share/elasticsearch/logs
  # 插件目录：存储 Elasticsearch 插件
  - /Users/guopeng/docker/elasticsearch/node1/plugins:/usr/share/elasticsearch/plugins
```

#### 路径修改步骤

1. **确定您的 macOS 项目根目录**
   ```bash
   # 例如：/Users/yourname/docker/project
   pwd
   ```

2. **修改配置文件中的路径**
   ```bash
   # 使用 sed 命令批量替换路径（macOS 版本）
   sed -i '' 's|/Users/guopeng/docker|/Users/yourname/docker/project|g' yml/*.yml
   ```

3. **验证路径配置**
   ```bash
   # 检查修改后的路径
   grep -n "mydata" yml/*.yml
   ```

**注意**: macOS 的 `sed` 命令需要额外的空字符串参数 `''`，这是 macOS 特有的语法。

### 使用建议

- **开发环境**: 使用 `docker-base.yml` 启动所有服务
- **测试环境**: 使用独立的 yml 文件启动需要的服务
- **生产环境**: 根据实际需求选择性地使用独立配置文件

## 📊 服务详情

### 🔍 Elasticsearch 8.12.0
- **端口**: 9200 (HTTP), 9300 (Transport)
- **访问地址**: http://localhost:9200
- **功能**: 分布式搜索引擎，支持全文搜索、数据分析
- **插件**: IK 中文分词器 8.12.0

### 📈 Kibana 8.12.0
- **端口**: 5601
- **访问地址**: http://localhost:5601
- **功能**: 数据可视化、索引管理、监控面板

### 📝 Logstash 8.12.0
- **端口**: 5044 (Beats), 5001 (TCP), 9600 (API)
- **功能**: 日志收集、过滤、转换、输出
- **插件**: json_lines 编解码器

### 📨 Kafka 2.8.1
- **端口**: 9092
- **功能**: 分布式流处理平台，高吞吐量消息队列
- **管理界面**: Kafka Manager (端口 9010)

### 🐘 Zookeeper 3.8.0
- **端口**: 2181
- **功能**: 分布式协调服务，Kafka 集群管理

### 🐰 RabbitMQ 3.12.6
- **端口**: 5672 (AMQP), 15672 (管理界面)
- **访问地址**: http://localhost:15672
- **默认账户**: admin/123456
- **功能**: 消息中间件，支持多种消息模式

### 🗄️ MySQL 8.0.33
- **端口**: 3306
- **默认账户**: root/root
- **功能**: 关系型数据库，支持 ACID 事务

### 🍃 MongoDB 4.2.1
- **端口**: 27017
- **功能**: 文档型数据库，支持复杂数据结构

### 💾 Redis 6.2.6
- **端口**: 6379
- **功能**: 内存数据库，缓存、会话存储、消息队列

### ☁️ MinIO
- **端口**: 9000 (API), 9001 (控制台)
- **访问地址**: http://localhost:9001
- **默认账户**: minioadmin/minioadmin
- **功能**: 对象存储，兼容 S3 API

### 🔧 Nacos
- **端口**: 8848
- **访问地址**: http://localhost:8848/nacos
- **默认账户**: nacos/nacos
- **功能**: 服务发现、配置管理、动态配置

### 🌐 Nginx
- **端口**: 80, 443
- **功能**: 反向代理、负载均衡、静态文件服务

## ⚙️ 配置说明

### 网络配置
项目使用多个自定义网络，确保服务间安全通信：
- `elasticsearch` - ELK 栈网络
- `kafka` - Kafka 集群网络
- `mongodb` - MongoDB 网络
- `mysql` - MySQL 网络
- `rabbitmq` - RabbitMQ 网络
- `redis` - Redis 网络
- `minio` - MinIO 网络

### 数据持久化
所有数据通过 Docker 卷挂载到 `mydata/` 目录，确保数据持久化：
```yaml
volumes:
  - ./mydata/es/data:/usr/share/elasticsearch/data
  - ./mydata/mysql/data:/var/lib/mysql
  - ./mydata/mongodb/data:/var/lib/mongodb
  # ... 其他服务数据目录
```

### 安全配置
- **Elasticsearch**: 开发环境禁用安全功能
- **MySQL**: 默认 root 密码为 "root"
- **RabbitMQ**: 默认管理员账户 admin/123456
- **MinIO**: 默认管理员账户 minioadmin/minioadmin
- **Nacos**: 默认账户 nacos/nacos

## 🛠️ 常用命令

### 服务管理
```bash
# 启动所有服务
docker-compose -f docker-base.yml up -d

# 停止所有服务
docker-compose -f docker-base.yml down

# 重启特定服务
docker-compose -f docker-base.yml restart elasticsearch

# 查看服务状态
docker-compose -f docker-base.yml ps

# 查看服务日志
docker-compose -f docker-base.yml logs elasticsearch
```

### 数据管理
```bash
# 备份数据
cp -r mydata/ mydata_backup_$(date +%Y%m%d)

# 清理数据（谨慎使用）
docker-compose -f docker-base.yml down
rm -rf mydata/*

# 查看数据目录大小
du -sh mydata/*
```

### 监控与维护
```bash
# 查看容器资源使用
docker stats

# 查看磁盘使用
df -h

# 查看网络连接
docker network ls
```

## 🔍 故障排除

### 常见问题

1. **端口冲突**
   ```bash
   # 检查端口占用
   lsof -i :9200
   
   # 修改配置文件中的端口映射
   ports:
     - "9201:9200"  # 改为其他端口
   ```

2. **内存不足**
   ```bash
   # 调整 JVM 内存设置
   environment:
     - "ES_JAVA_OPTS=-Xms256m -Xmx256m"
   ```

3. **数据权限问题**
   ```bash
   # 修复数据目录权限（macOS）
   sudo chown -R 1000:1000 mydata/
   
   # 或者使用 macOS 特定的用户组
   sudo chown -R $(whoami):staff mydata/
   ```

4. **服务启动失败**
   ```bash
   # 查看详细日志
   docker-compose -f docker-base.yml logs -f elasticsearch
   
   # 清理并重新启动
   docker-compose -f docker-base.yml down
   docker-compose -f docker-base.yml up -d
   ```

### 日志位置
- **应用日志**: 各服务容器的标准输出
- **数据日志**: `mydata/` 目录下各服务的日志文件
- **系统日志**: Docker 系统日志

## 📈 性能优化

### 内存配置
```yaml
# Elasticsearch
- "ES_JAVA_OPTS=-Xms512m -Xmx512m"

# Logstash
LS_JAVA_OPTS: "-Xmx256m -Xms256m"

# Redis (通过配置文件调整)
maxmemory 256mb
```

### 磁盘优化
- 使用 SSD 存储提高 I/O 性能
- 定期清理日志文件
- 监控磁盘使用情况

### 网络优化
- 使用自定义网络隔离服务
- 配置合适的连接池大小
- 启用网络压缩

## 🔒 安全建议

### 生产环境配置
1. **启用 Elasticsearch 安全功能**
   ```yaml
   - xpack.security.enabled=true
   - xpack.security.http.ssl.enabled=true
   ```

2. **修改默认密码**
   - MySQL: 修改 root 密码
   - RabbitMQ: 修改管理员密码
   - MinIO: 修改管理员密码

3. **网络隔离**
   - 使用防火墙限制端口访问
   - 配置 VPN 或内网访问

4. **数据加密**
   - 启用 TLS/SSL 加密
   - 配置数据备份加密

## 📚 相关文档

- [Elasticsearch 官方文档](https://www.elastic.co/guide/index.html)
- [Kafka 官方文档](https://kafka.apache.org/documentation/)
- [RabbitMQ 官方文档](https://www.rabbitmq.com/documentation.html)
- [MySQL 官方文档](https://dev.mysql.com/doc/)
- [MongoDB 官方文档](https://docs.mongodb.com/)
- [Redis 官方文档](https://redis.io/documentation)
- [MinIO 官方文档](https://docs.min.io/)
- [Nacos 官方文档](https://nacos.io/zh-cn/docs/)

## 🤝 贡献指南

1. Fork 项目
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开 Pull Request

## 📄 许可证

本项目采用 MIT 许可证。

### 许可证说明

MIT 许可证是一个宽松的开源许可证，允许您：

- ✅ **自由使用** - 商业和非商业用途
- ✅ **自由修改** - 修改源代码
- ✅ **自由分发** - 分发原始或修改后的代码
- ✅ **自由销售** - 将软件作为商业产品出售

### 唯一要求

在使用本软件时，您需要：

1. **保留版权声明** - 在软件的所有副本中包含版权声明
2. **保留许可证声明** - 在软件的所有副本中包含 MIT 许可证文本

### 免责声明

本软件按"原样"提供，不提供任何明示或暗示的保证。

查看完整的 [LICENSE](LICENSE) 文件了解详情。

## 📞 联系方式

- 项目维护者: [Perry Guo]
- 邮箱: [823532258@qq.com]
- 项目地址: [https://github.com/guopeng2258/docker-dev-environment]

---

**最后更新**: 2025-08-14  
**版本**: 1.0.0  
**状态**: ✅ 生产就绪  
**系统要求**: 🍎 macOS 专用
