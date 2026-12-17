# 惠集邻里 · 本地生活服务平台

基于 Spring Boot 的本地生活服务后端，提供商家查询、优惠券秒杀、探店笔记、点赞关注与用户登录等接口，围绕 Redis 缓存、Lua 原子操作、多级缓存和限流进行实践。

## 技术栈

Java、Spring Boot 2.3.12、MyBatis-Plus、MySQL、Redis、Lua、Redisson、Kafka、Caffeine、Spring AOP。Java 版本：8。

## 主要功能

- 用户验证码登录、Token 校验与刷新。
- 商家查询、分类查询、探店笔记、点赞和关注。
- Redis + Lua 校验秒杀库存和重复下单，生成订单编号。
- Kafka 订单消息生产和消费处理代码。
- 商户缓存空值、逻辑过期与更新后删除缓存。
- 优惠券查询支持 MySQL、Redis、Caffeine 三种模式；Caffeine 模式按本地缓存 → Redis → MySQL 查询。
- 基于 AOP、注解和 Redis Lua 的滑动窗口限流，支持全局、IP、用户维度。

## 本地运行

1. 准备兼容的 JDK、Maven、MySQL、Redis 与 Kafka。数据库驱动为 MySQL Connector 5.1.47，请按本地数据库版本核对兼容性。
2. 创建独立演示数据库 `hmdp`，导入 `src/main/resources/db/hmdp.sql`。脚本包含删表语句，只应在空白演示库中执行。
3. 修改 `application.yaml` 中的数据库地址、Redis 和 Kafka 地址。数据库密码从环境变量读取。
4. 图片上传目录当前位于 `SystemConstants.IMAGE_UPLOAD_DIR`，使用上传接口前需调整至本机有效目录。

PowerShell 示例（在仓库根目录执行）：

```powershell
$env:DB_USERNAME = "root"
$env:DB_PASSWORD = "填写本机数据库密码"
mvn spring-boot:run
```

默认端口为 `8081`。构建命令：

```bash
mvn -DskipTests package
```

集成测试依赖数据库、Redis 等外部服务，配置完成后再执行 `mvn test`。秒杀流程需准备优惠券及 Redis 库存，并统一 Kafka 消息格式、启用消费监听。优惠券缓存默认为 `mysql`，可在配置中切换为 `caffeine`。
