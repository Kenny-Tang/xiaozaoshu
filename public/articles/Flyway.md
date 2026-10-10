# Spring Boot + Flyway 数据库版本控制实战指南

Flyway 是一个轻量级的数据库版本控制工具，能让你像管理代码一样管理数据库变更。下面从零开始讲清楚怎么用。

---

## 1. 核心概念

Flyway 的思路很简单：把每次数据库变更写成一个 SQL 文件，按版本号顺序执行。它会在数据库里建一张 `flyway_schema_history` 表来记录哪些脚本已经跑过了，下次启动时只跑新的。

**命名规则**是关键：`V{版本号}__{描述}.sql`（注意是两个下划线）

```
V1__create_user_table.sql
V1.1__add_email_column.sql
V2__create_order_table.sql
R__refresh_views.sql          ← 可重复执行的脚本（Repeatable）
```

---

## 2. 引入依赖

**Maven：**

```xml
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>

<!-- MySQL 8+ 需要额外加这个 -->
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-mysql</artifactId>
</dependency>

<!-- 数据库驱动 -->
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

**Gradle：**

```groovy
implementation 'org.flywaydb:flyway-core'
implementation 'org.flywaydb:flyway-mysql'     // MySQL 8+
runtimeOnly 'com.mysql:mysql-connector-j'
```

Spring Boot 的 starter 会自动配置 Flyway，引入依赖后开箱即用。

---

## 3. 配置 application.yml

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mydb?useUnicode=true&characterEncoding=utf-8&serverTimezone=Asia/Shanghai
    username: root
    password: your_password
    driver-class-name: com.mysql.cj.jdbc.Driver

  flyway:
    enabled: true                              # 启用 Flyway（默认就是 true）
    locations: classpath:db/migration           # SQL 脚本位置
    baseline-on-migrate: true                   # 对已有数据库做基线标记
    baseline-version: 0                         # 基线版本号
    encoding: UTF-8
    table: flyway_schema_history                # 历史记录表名
    validate-on-migrate: true                   # 迁移前校验已执行脚本是否被修改
    out-of-order: false                         # 是否允许乱序执行
    clean-disabled: true                        # 生产环境务必设为 true，防止误清库
```

---

## 4. 创建迁移脚本

在 `src/main/resources/db/migration/` 目录下创建 SQL 文件：

**V1__create_user_table.sql**

```sql
CREATE TABLE `user` (
    `id`          BIGINT       NOT NULL AUTO_INCREMENT,
    `username`    VARCHAR(50)  NOT NULL COMMENT '用户名',
    `email`       VARCHAR(100) NOT NULL COMMENT '邮箱',
    `password`    VARCHAR(255) NOT NULL COMMENT '密码',
    `created_at`  DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `updated_at`  DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`),
    UNIQUE KEY `uk_username` (`username`),
    UNIQUE KEY `uk_email` (`email`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户表';
```

**V2__create_order_table.sql**

```sql
CREATE TABLE `order` (
    `id`          BIGINT        NOT NULL AUTO_INCREMENT,
    `user_id`     BIGINT        NOT NULL COMMENT '用户ID',
    `order_no`    VARCHAR(32)   NOT NULL COMMENT '订单编号',
    `amount`      DECIMAL(10,2) NOT NULL DEFAULT 0.00 COMMENT '订单金额',
    `status`      TINYINT       NOT NULL DEFAULT 0 COMMENT '0-待支付 1-已支付 2-已取消',
    `created_at`  DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`),
    UNIQUE KEY `uk_order_no` (`order_no`),
    KEY `idx_user_id` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='订单表';
```

**V3__add_phone_to_user.sql**

```sql
ALTER TABLE `user`
    ADD COLUMN `phone` VARCHAR(20) DEFAULT NULL COMMENT '手机号' AFTER `email`;
```

---

## 5. 项目结构

```
src/main/resources/
└── db/
    └── migration/
        ├── V1__create_user_table.sql
        ├── V2__create_order_table.sql
        ├── V3__add_phone_to_user.sql
        └── R__init_dict_data.sql        ← 可重复执行，每次内容变了都会重跑
```

启动项目后，Flyway 自动按版本号顺序执行未跑过的脚本。

---

## 6. 多环境管理

可以按环境拆分脚本目录：

```yaml
# application-dev.yml
spring:
  flyway:
    locations: classpath:db/migration,classpath:db/dev

# application-prod.yml
spring:
  flyway:
    locations: classpath:db/migration
    clean-disabled: true
```

`db/migration` 放通用的表结构变更，`db/dev` 放开发环境的测试数据。

---

## 7. Java 回调（高级用法）

如果某些迁移逻辑用纯 SQL 搞不定，可以写 Java 回调：

```java
@Component
public class FlywayMigrationCallback implements Callback {

    @Override
    public boolean supports(Event event, Context context) {
        return event == Event.AFTER_MIGRATE;
    }

    @Override
    public boolean canHandleInTransaction(Event event, Context context) {
        return true;
    }

    @Override
    public void handle(Event event, Context context) {
        // 迁移完成后的自定义逻辑，比如刷新缓存
        System.out.println("Flyway 迁移完成！");
    }

    @Override
    public String getCallbackName() {
        return "MyCallback";
    }
}
```

也可以用 Java-based Migration（实现 `BaseJavaMigration`）：

```java
@Component
public class V4__SeedInitialData extends BaseJavaMigration {

    @Override
    public void migrate(Context context) throws Exception {
        try (var stmt = context.getConnection().createStatement()) {
            stmt.execute("INSERT INTO `user`(username, email, password) " +
                         "VALUES('admin', 'admin@example.com', 'hashed_pwd')");
        }
    }
}
```

---

## 8. 常见问题及解决

| 问题 | 原因 | 解决 |
|---|---|---|
| **Checksum 校验失败** | 已执行的 SQL 被修改了 | `flyway repair` 修复，或在配置中设置 `validate-on-migrate: false`（不推荐） |
| **版本号冲突** | 两人提交了相同版本号 | 用时间戳做版本号，如 `V20260614001__xxx.sql` |
| **已有数据库接入** | 老项目第一次用 Flyway | 设置 `baseline-on-migrate: true`，从当前状态打基线 |
| **想回滚** | 社区版不支持 undo | 写一个新的 V 脚本来反向操作（如 drop column） |

---

## 9. Maven 插件（可选）

在 CI/CD 中独立执行迁移，不依赖应用启动：

```xml
<plugin>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-maven-plugin</artifactId>
    <configuration>
        <url>jdbc:mysql://localhost:3306/mydb</url>
        <user>root</user>
        <password>${db.password}</password>
        <locations>
            <location>classpath:db/migration</location>
        </locations>
    </configuration>
</plugin>
```

常用命令：

```bash
mvn flyway:migrate    # 执行迁移
mvn flyway:info       # 查看迁移状态
mvn flyway:validate   # 校验脚本
mvn flyway:repair     # 修复历史记录表
mvn flyway:baseline   # 创建基线
```

---

## 10. 最佳实践总结

**版本号用时间戳**避免团队冲突：`V20260614001__create_xxx.sql`。**每个脚本保持原子性**，一个文件只做一件事。**已执行的脚本永远不要修改**，新变更写新文件。**生产环境必须 `clean-disabled: true`**。把迁移脚本和代码一起提交到 Git，通过 Code Review 审核数据库变更。



# 已有项目中引入 Flyway

这是最常见也最需要小心的场景——生产库已经在跑，要把 Flyway "插入"进来而不影响现有数据。下面给你一套完整的接入步骤。

---

## 整体思路

核心就一句话：**把当前数据库的完整结构导出为 V1 基线脚本，然后告诉 Flyway "V1 已经执行过了，从 V2 开始管"。**

```
现有数据库状态  ──导出──▶  V1__baseline.sql（记录当前全量结构）
                           │
Flyway baseline ──────────▶  标记 V1 已执行（不会真正跑这个 SQL）
                           │
后续新变更 ────────────────▶  V2__xxx.sql, V3__xxx.sql ...（正常迁移）
```

---

## 第一步：加依赖

在 `pom.xml` 中加入：

```xml
<!-- Flyway 核心 -->
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>

<!-- MySQL 项目加这个 -->
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-mysql</artifactId>
</dependency>

<!-- SQLite 项目不需要额外 flyway 模块，但确保有驱动 -->
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
</dependency>
```

> SQLite 项目只需要 `flyway-core` + `sqlite-jdbc`，不需要像 MySQL 那样加额外的 `flyway-mysql`。

---

## 第二步：导出当前数据库结构作为基线

这一步至关重要——把现有的表结构"快照"下来。

**MySQL 项目：**

```bash
# 只导出结构，不导数据，不导 routines 以外的东西
mysqldump -u root -p \
  --no-data \
  --skip-comments \
  --routines \
  --databases mydb \
  --result-file=V1__baseline.sql
```

导出后打开文件，**清理掉**这些内容：
- `CREATE DATABASE` / `USE` 语句（Flyway 连的就是目标库，不需要这些）
- 文件头尾的注释和 SET 语句（如 `SET @@SESSION...`）
- 确保每个 `CREATE TABLE` 带上 `IF NOT EXISTS`（安全起见）

**SQLite 项目：**

```bash
sqlite3 mydb.db ".schema" > V1__baseline.sql
```

将清理好的文件放到：

```
src/main/resources/db/migration/V1__baseline.sql
```

---

## 第三步：配置 application.yml

**MySQL 项目：**

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mydb?useUnicode=true&characterEncoding=utf-8&serverTimezone=Asia/Shanghai
    username: root
    password: your_password

  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true    # 关键！对已有库自动打基线
    baseline-version: 1          # 把 V1 标记为已执行
    table: flyway_schema_history
    encoding: UTF-8
    clean-disabled: true         # 生产环境必须 true，防止误删库
    validate-on-migrate: true
```

**SQLite 项目：**

```yaml
spring:
  datasource:
    url: jdbc:sqlite:path/to/mydb.db
    driver-class-name: org.sqlite.JDBC

  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true
    baseline-version: 1
    table: flyway_schema_history
    clean-disabled: true
```

---

## 第四步：理解 baseline 机制

`baseline-on-migrate: true` + `baseline-version: 1` 这两个配置配合起来的效果：

```
第一次启动时：
  1. Flyway 发现数据库里没有 flyway_schema_history 表
  2. 检测到数据库已经有其他表（非空库）
  3. 自动创建 flyway_schema_history 表
  4. 插入一条 baseline 记录，版本号 = 1
  5. 跳过 V1__baseline.sql（认为已执行）
  6. 执行 V2 及以后的脚本（如果有的话）

后续启动时：
  flyway_schema_history 已存在 → 正常增量迁移
```

所以**第一次部署时不会对现有数据造成任何影响**。

---

## 第五步：验证

先在**开发/测试环境**跑一遍：

```bash
mvn spring-boot:run
```

启动后检查数据库：

```sql
-- 应该能看到一条 baseline 记录
SELECT * FROM flyway_schema_history;
```

预期结果：

| installed_rank | version | description | type     | success |
|---------------|---------|-------------|----------|---------|
| 1             | 1       | \<\<Flyway Baseline\>\> | BASELINE | 1       |

确认无误后，就可以开始写新的迁移脚本了。

---

## 第六步：写第一个真正的迁移

比如要给 user 表加个字段：

**V2__add_avatar_to_user.sql**

```sql
ALTER TABLE `user` ADD COLUMN `avatar` VARCHAR(255) DEFAULT NULL COMMENT '头像URL' AFTER `email`;
```

提交代码，下次启动时 Flyway 自动执行。

---

## 多项目管理建议

既然你有多个项目（MySQL 的和 SQLite 的），建议这样组织：

```
project-a/                          ← MySQL 项目
├── pom.xml                          (flyway-core + flyway-mysql)
└── src/main/resources/
    └── db/migration/
        ├── V1__baseline.sql         ← 从这个项目的 MySQL 导出
        └── V2__xxx.sql

project-b/                          ← SQLite 项目
├── pom.xml                          (flyway-core + sqlite-jdbc)
└── src/main/resources/
    └── db/migration/
        ├── V1__baseline.sql         ← 从这个项目的 SQLite 导出
        └── V2__xxx.sql
```

每个项目独立管自己的迁移脚本，版本号各算各的，互不影响。

---

## 注意事项

**SQL 方言差异**：MySQL 用反引号 `` ` ``，SQLite 不用；MySQL 有 `AUTO_INCREMENT`，SQLite 用 `AUTOINCREMENT`。写迁移脚本时注意区分，不要混用。

**版本号规范**：团队协作建议用日期前缀避免冲突，如 `V20260614001__add_avatar.sql`。

**黄金法则**：已经执行过的脚本永远不要改。改了会导致 checksum 校验失败，应用启动直接报错。需要变更就写新的 V 脚本。

**如果用了 JPA/Hibernate**：把 `spring.jpa.hibernate.ddl-auto` 改成 `validate` 或 `none`，让 Flyway 全权管理表结构，避免两边打架。

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate   # 只校验不自动改表，表结构交给 Flyway
```