# 启动项目测试 SkuService 方案

## 1. 项目概述

mall4j 是一个基于 Spring Boot 3.4.7 和 Java 17 开发的电商项目，采用多模块架构设计。SkuService 是项目中的核心服务之一，负责商品库存单元（SKU）的管理和业务逻辑处理。

## 2. 必要前提

### 2.1 技术环境

| 技术 | 版本要求 | 用途 | 必要性 |
|------|----------|------|--------|
| JDK | 17 或更高 | 项目开发和运行环境 | **必须** |
| Maven | 3.6 或更高 | 依赖管理和项目构建 | **必须** |
| MySQL | 5.7 或更高 | 数据存储 | **必须** |
| Redis | 5.0 或更高 | 缓存和分布式锁 | **必须** |
| Docker | 可选 | 快速部署依赖服务 | 可选 |

### 2.2 必要服务列表

启动测试 SkuService 时，以下服务必须全部启动并正常运行：

| 服务名称 | 端口 | 用途 | 启动方法 |
|----------|------|------|----------|
| MySQL | 3306 | 数据存储，存储商品和SKU信息 | Docker 或本地安装 |
| Redis | 6379 | 缓存和分布式锁，用于库存操作 | Docker 或本地安装 |
| API 服务 | 8086 | 提供 SkuService 的 HTTP 接口 | Maven 或 Java 命令 |

### 2.2 项目结构

```
ymall4j/
├── yami-shop-api/           # API 接口层（启动模块）
├── yami-shop-service/       # 业务逻辑层（包含 SkuService）
├── yami-shop-admin/         # 后台管理系统
├── yami-shop-common/        # 公共组件
├── yami-shop-bean/          # 实体类
├── yami-shop-security/      # 安全框架
├── db/                      # 数据库脚本
└── docker-compose.yml       # Docker 配置文件
```

SkuService 相关文件位置：
- 接口定义：`yami-shop-service/src/main/java/com/yami/shop/service/SkuService.java`
- 实现类：`yami-shop-service/src/main/java/com/yami/shop/service/impl/SkuServiceImpl.java`
- API 控制器：`yami-shop-api/src/main/java/com/yami/shop/api/controller/SkuController.java`

## 3. 启动步骤

### 3.1 服务启动顺序

**重要：必须按照以下顺序启动服务**

1. MySQL 服务（必须）
2. Redis 服务（必须）
3. API 服务（必须）

### 3.2 方式一：使用 Docker 快速启动所有必要服务（推荐）

1. 确保已安装 Docker 和 Docker Compose

2. 在项目根目录执行以下命令启动所有必要服务：

```bash
docker-compose up -d mall4j-mysql mall4j-redis
```

3. 验证服务启动状态：

```bash
docker ps
```

确保以下容器状态为 `Up`：
- mall4j-mysql
- mall4j-redis

4. 服务启动完成后，这些服务会：
- MySQL 容器：运行在端口 3306，自动初始化数据库（执行 `db/yami_shop.sql` 脚本）
- Redis 容器：运行在端口 6379，就绪状态

### 3.3 方式二：手动安装配置所有必要服务

#### 3.3.1 启动 MySQL 服务（必须）

1. 安装 MySQL 5.7 或更高版本
2. 启动 MySQL 服务
3. 验证 MySQL 服务状态：
   ```bash
   # Windows 命令
   netstat -ano | findstr :3306
   
   # Linux/Mac 命令
   sudo netstat -tlnp | grep 3306
   ```
4. 创建数据库：
   ```sql
   CREATE DATABASE yami_shops DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
   ```
5. 执行数据库初始化脚本：`db/yami_shop.sql`
6. 配置数据库连接：确保用户名和密码与 `application-dev.yml` 中的配置一致

#### 3.3.2 启动 Redis 服务（必须）

1. 安装 Redis 5.0 或更高版本
2. 启动 Redis 服务
3. 验证 Redis 服务状态：
   ```bash
   # Windows 命令
   netstat -ano | findstr :6379
   
   # Linux/Mac 命令
   sudo netstat -tlnp | grep 6379
   ```
4. 测试 Redis 连接：
   ```bash
   # 进入 Redis 命令行
   redis-cli
   
   # 测试连接
   ping
   ```
   应返回 `PONG`

#### 3.3.3 构建项目

在项目根目录执行以下命令构建项目：

```bash
mvn clean install -DskipTests
```

#### 3.3.4 启动 API 服务（必须）

1. 进入 API 模块目录：
   ```bash
   cd yami-shop-api
   ```

2. 使用 Maven 启动服务：
   ```bash
   mvn spring-boot:run
   ```

   或使用 Java 命令直接运行：
   ```bash
   java -jar target/yami-shop-api-0.0.1-SNAPSHOT.jar
   ```

3. 验证 API 服务启动状态：
   ```bash
   # Windows 命令
   netstat -ano | findstr :8086
   
   # Linux/Mac 命令
   sudo netstat -tlnp | grep 8086
   ```

4. 服务将在 `http://localhost:8086` 启动

5. 测试 API 服务是否就绪：
   ```bash
   curl http://localhost:8086/doc.html
   ```
   应返回 HTML 内容



## 4. 测试 SkuService 方法

### 4.1 测试前检查

**重要：在测试前必须确保所有必要服务都已正常启动**

1. 检查 MySQL 服务：确保端口 3306 可访问
2. 检查 Redis 服务：确保端口 6379 可访问
3. 检查 API 服务：确保 `http://localhost:8086` 可访问

### 4.2 通过 API 接口测试

项目集成了 Knife4j 接口文档，可以通过以下地址访问：

```
http://localhost:8086/doc.html
```

在接口文档中，找到 `sku-controller` 即可测试 SkuService 的所有方法。

### 4.3 通过单元测试

1. 确保所有必要服务已启动
2. 编写单元测试类，继承 Spring Boot 测试框架
3. 注入 SkuService 进行测试

示例测试类：

```java
@SpringBootTest
@RunWith(SpringRunner.class)
public class SkuServiceTest {
    
    @Autowired
    private SkuService skuService;
    
    @Test
    public void testGetSkuBySkuId() {
        Sku sku = skuService.getSkuBySkuId(1L);
        assertNotNull(sku);
    }
    
    // 其他测试方法...
}
```



## 5. SkuService 主要方法说明

| 方法名 | 功能描述 | 参数说明 | 返回值 |
|--------|----------|----------|--------|
| getSkuBySkuId | 根据 SKU ID 获取 SKU 信息 | skuId: SKU 唯一标识 | Sku 对象 |
| getSkuByProdId | 根据商品 ID 获取所有 SKU | prodId: 商品唯一标识 | List<Sku> |
| updateStockNum | 更新 SKU 库存数量 | skuId: SKU ID<br>stockNum: 库存数量 | 布尔值 |
| updatePrice | 更新 SKU 价格 | skuId: SKU ID<br>price: 价格 | 布尔值 |
| reduceStock | 减少 SKU 库存 | skuId: SKU ID<br>num: 减少数量 | 布尔值 |
| addStock | 增加 SKU 库存 | skuId: SKU ID<br>num: 增加数量 | 布尔值 |
| getSkuListBySkuIds | 根据多个 SKU ID 获取 SKU 列表 | skuIds: SKU ID 列表 | List<Sku> |
| getSkuAndProdById | 获取 SKU 及其关联的商品信息 | skuId: SKU ID | Sku 对象（包含商品信息） |

## 6. 常见问题及解决方案

### 6.1 数据库连接失败

- 检查 MySQL 服务是否启动
- 检查数据库连接配置是否正确（`application-dev.yml`）
- 检查数据库用户名和密码是否正确

### 6.2 Redis 连接失败

- 检查 Redis 服务是否启动
- 检查 Redis 连接配置是否正确
- 检查防火墙是否允许 Redis 端口访问

### 6.3 端口占用

- 检查 8086 端口是否被其他进程占用
- 可以在 `application-dev.yml` 中修改服务端口

### 6.4 Maven 依赖下载失败

- 检查网络连接
- 可以配置国内 Maven 镜像加速依赖下载

## 7. 启动测试后运行的服务

### 7.1 不同启动方式下运行的服务

#### 7.1.1 使用 Docker 启动方式

当使用 Docker 方式启动时，启动测试后会运行以下服务：

| 服务名称 | 容器名称 | 状态 | 端口 | 验证方法 |
|----------|----------|------|------|----------|
| MySQL | mall4j-mysql | Up | 3306 | `docker ps` 查看状态<br>`mysql -h localhost -P 3306 -u root -p` 连接测试 |
| Redis | mall4j-redis | Up | 6379 | `docker ps` 查看状态<br>`redis-cli ping` 测试连接 |
| API 服务 | 本地进程 | 运行中 | 8086 | `netstat -ano | findstr :8086`<br>`curl http://localhost:8086/doc.html` |

#### 7.1.2 手动安装配置方式

当使用手动安装方式启动时，启动测试后会运行以下服务：

| 服务名称 | 运行方式 | 状态 | 端口 | 验证方法 |
|----------|----------|------|------|----------|
| MySQL | 系统服务 | 运行中 | 3306 | `netstat -ano | findstr :3306`<br>`mysql -h localhost -P 3306 -u root -p` 连接测试 |
| Redis | 系统服务/本地进程 | 运行中 | 6379 | `netstat -ano | findstr :6379`<br>`redis-cli ping` 测试连接 |
| API 服务 | 本地进程 | 运行中 | 8086 | `netstat -ano | findstr :8086`<br>`curl http://localhost:8086/doc.html` |

### 7.2 服务状态说明

启动测试后，所有必要服务应处于以下状态：

1. **MySQL 服务**：
   - 状态：运行中
   - 数据库：yami_shops 已创建且初始化完成
   - 端口：3306 可访问

2. **Redis 服务**：
   - 状态：运行中
   - 端口：6379 可访问
   - 连接测试：`redis-cli ping` 返回 `PONG`

3. **API 服务**：
   - 状态：运行中
   - 端口：8086 可访问
   - 接口文档：`http://localhost:8086/doc.html` 可访问
   - 服务日志：无错误信息

### 7.3 服务依赖关系

启动测试后，各服务之间的依赖关系如下：

- **API 服务** 依赖于 **MySQL 服务**：用于数据存储和查询
- **API 服务** 依赖于 **Redis 服务**：用于缓存和分布式锁
- **SkuService** 运行在 **API 服务** 中，依赖于上述两个服务

## 8. 总结

### 8.1 必要服务启动清单

**启动项目测试 SkuService 时，必须启动以下所有服务：**

| 服务名称 | 必要性 | 端口 | 启动顺序 |
|----------|--------|------|----------|
| MySQL | **必须** | 3306 | 1 |
| Redis | **必须** | 6379 | 2 |
| API 服务 | **必须** | 8086 | 3 |

### 8.2 启动流程

1. **准备技术环境**：安装 JDK 17+ 和 Maven 3.6+
2. **启动依赖服务**：
   - 方式一（推荐）：使用 Docker 快速启动 MySQL 和 Redis
   - 方式二：手动安装并启动 MySQL 和 Redis
3. **验证服务状态**：确保所有必要服务都已正常启动
4. **构建项目**：执行 `mvn clean install -DskipTests`
5. **启动 API 服务**：进入 yami-shop-api 目录执行 `mvn spring-boot:run`
6. **测试验证**：通过 Knife4j 接口文档或单元测试验证 SkuService 功能

### 8.3 重要提示

- **服务启动顺序至关重要**：必须先启动 MySQL，再启动 Redis，最后启动 API 服务
- **服务状态检查**：在测试前必须确保所有必要服务都已正常运行
- **数据库初始化**：首次启动时必须执行数据库初始化脚本 `db/yami_shop.sql`
- **环境配置**：确保 `application-dev.yml` 中的数据库连接配置正确

通过以上步骤，可以确保 SkuService 的所有方法都能在完整的服务环境中进行测试，验证其功能的正确性和稳定性。