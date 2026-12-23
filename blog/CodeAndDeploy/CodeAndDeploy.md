---
title: "开发及上线规范"
author: "谭建伟"
toc: true
toc-depth: 3
numbersections: true
CJKmainfont: "Noto Serif CJK SC"
pdf-engine: xelatex
fontsize: 12pt
geometry: a4paper
---

<!--
构建说明：
  pandoc 开发及上线规范.md -o 开发及上线规范.pdf --pdf-engine=xelatex
  文中的 PlantUML 代码块需要 pandoc 的 PlantUML filter（如 pandoc-plantuml-filter）才能渲染为图片；
  CJKmainfont 请按本机已安装的中文字体调整（macOS 可用 "Songti SC"，Linux 可用 "Noto Serif CJK SC"）。
章节编号由 --number-sections / numbersections 自动生成，标题中无需手写编号。
-->

## Git

### Git 使用规范

- 开发工作在独立分支上进行，不直接向主干分支（`master`）提交。代码审查时检查目标分支和合并内容是否符合约定。
- Git 不跟踪空目录。如需保留目录，可在其中添加 `.gitkeep` 等占位文件并提交；占位文件的名称没有特殊要求。
- 多人协作时，各自在自己的分支提交代码，通过合并请求将变更合入约定的测试分支。不要通过互相传文件的方式合并代码，以免遗漏变更或覆盖他人的修改。
- 提交前使用 `git diff` 检查工作区变更，使用 `git diff --cached` 检查暂存区中即将提交的内容，确认没有误改或无关文件。
- 代码审查时重点检查删除和覆盖的代码，确认这些变更符合需求；发现异常时与提交者核实。
- 不提交密码、密钥、令牌等敏感信息；一旦误提交，应立即更换相关凭据，而不是仅从最新提交中删除。

### 提交信息规范

提交信息使用"类型: 简要说明"的格式，说明部分用一句话描述本次变更的内容和原因：

| 类型 | 含义 | 示例 |
| --- | --- | --- |
| `feat` | 新功能 | `feat: 新增合同复用功能` |
| `fix` | 缺陷修复 | `fix: 修复登录超时未跳转的问题` |
| `refactor` | 重构（不改变功能） | `refactor: 拆分品类复用服务` |
| `docs` | 文档变更 | `docs: 补充打包命令说明` |
| `chore` | 构建、配置、依赖等杂项 | `chore: 升级 Maven 插件版本` |

一次提交只做一件事，避免把无关改动混在同一个提交中。

### Git 分支建立

分支分为需求分支、测试分支和紧急修复分支。以下名称中的 `/` 是分支名的一部分，并非实际目录。

- 需求分支：研发人员用于日常开发，命名为 `feature/YYYYMMDD-description`，其中 `description` 使用简短英文描述。需求分支从最新的 `master` 创建。
- 测试分支：用于集成和测试。没有并行发布任务时，使用 `release/release-test`；有并行任务时，分别创建 `release/YYYYMMDD-description`，避免互相影响。
- 紧急修复分支：用于处理线上紧急问题，命名为 `hotfix/YYYYMMDD-description`，从最新的 `master` 创建。修复验证后，将变更合入 `master` 及相关测试分支。

分支名示例如下：

```text
master
feature/20250102-reuse-category-item
feature/20250202-reuse-contract
release/release-test
release/20250102-reuse-category-item
hotfix/20250102-fix-login
```

### 合并与审查

- 所有合入测试分支和 `master` 的变更，都通过合并请求完成，且至少经过一名其他成员审查通过。
- 合并方式由团队统一约定（保留合并记录，或压缩为单个提交），同一仓库内不要混用。
- 合并请求应说明变更内容、影响范围和自测情况。

### 开发流程

1. 开发：从最新的 `master` 创建需求分支，编写并提交代码，完成自测和联调。
2. 测试：通过合并请求将需求分支合入测试分支，部署测试环境并验证。测试期间控制新增变更；如需合入测试分支的新变更，应重新执行受影响范围的测试。测试发现缺陷时，在需求分支修复后重新合入测试分支。
3. 上线：从测试通过的提交构建镜像并部署。上线验证无误后，将已上线的变更合入 `master`，在 `master` 上打版本标签（tag），并记录实际部署的提交或镜像版本。
4. 清理：变更合入 `master` 后，删除已完成的需求分支，并清理不再使用的测试分支。

```plantuml
@startuml
|开发 dev|
start
:feature
基于Master创建需求分支;
:feature
开发功能,研发自测;
:feature
联调测试;

|#antiquewhite|测试 test|
:合并开发代码至测试分支;
:release
第一轮测试;

|开发 dev|
:feature
Bug修复;

|#antiquewhite|测试 test|
:合并开发代码至测试分支;
:release
第二轮测试;
:release
测试报告;

|生产 prod|
:release
发布生产镜像,上线;
:验证通过,合并release代码至master;
:master
打版本标签,删除已完成的需求分支;
stop
@enduml
```

## 项目打包发布

以下以 Maven 项目为例，`pom.xml` 与 `src` 目录位于同一级：

```text
project/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   └── ...                         # Java 源代码
        └── resources/
            ├── application.properties      # 默认配置模板；当前方案不参与打包
            ├── common.properties           # 各环境共用的资源示例
            ├── dev/
            │   └── application.properties  # 开发环境配置
            ├── test/
            │   └── application.properties  # 测试环境配置
            └── prod/
                └── application.properties  # 生产环境配置
```

各部分的作用如下：

| 路径 | 作用 |
| --- | --- |
| `pom.xml` | 定义项目依赖、构建配置，以及下文的 `dev`、`test`、`prod` 三个 Maven Profile。 |
| `src/main/java/` | 存放 Java 源代码。Maven 编译后将类文件写入 `target/classes/`。环境 Profile 的选择不改变这里的源代码目录。 |
| `src/main/resources/` | 存放公共资源和各环境的资源目录。构建时会排除三个环境子目录及根目录的 `application.properties`，再复制所选环境的资源。 |
| `src/main/resources/dev/`、`test/`、`prod/` | 分别存放开发、测试、生产环境的资源，只在选择对应 Profile 时使用。每个环境目录中的 `application.properties` 应包含该环境运行所需的完整配置。 |
| `src/main/resources/application.properties` | 仅作为默认配置模板供维护者参考。为避免同名文件覆盖顺序不明确，构建配置明确排除它。 |

### Maven 资源配置

三个 Profile 只负责设置属性 `env`，资源配置只写一份，通过 `${env}` 指向对应的环境目录。先复制根目录的公共资源（排除环境子目录和根目录的 `application.properties`），再复制所选环境目录。这样输出目录中只会有一份 `application.properties`，无需依赖同名文件的覆盖顺序；新增环境时，只需增加一个 Profile 和一个资源目录。

```xml
<properties>
    <!-- 默认环境；被下方 Profile 覆盖 -->
    <env>dev</env>
</properties>

<profiles>
    <profile>
        <id>dev</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
        <properties>
            <env>dev</env>
        </properties>
    </profile>
    <profile>
        <id>test</id>
        <properties>
            <env>test</env>
        </properties>
    </profile>
    <profile>
        <id>prod</id>
        <properties>
            <env>prod</env>
        </properties>
    </profile>
</profiles>

<build>
    <resources>
        <!-- 公共资源：排除模板配置和各环境目录 -->
        <resource>
            <directory>src/main/resources</directory>
            <excludes>
                <exclude>application.properties</exclude>
                <exclude>dev/**</exclude>
                <exclude>test/**</exclude>
                <exclude>prod/**</exclude>
            </excludes>
        </resource>
        <!-- 所选环境的资源 -->
        <resource>
            <directory>src/main/resources/${env}</directory>
        </resource>
    </resources>
</build>
```

使用时注意：

- `<properties>`、`<profiles>`、`<build>` 都应放在已有项目 `pom.xml` 的 `<project>` 节点内；若已存在同名节点，请合并而不是重复添加。
- 若项目还有其他资源目录或特殊打包规则（例如 `src/main/webapp`），需要一并纳入 `<resources>` 配置。
- `filtering` 默认为 `false`，上面的配置不需要显式声明；如果将来要在资源文件中使用 `${...}` 占位符，再按需开启。
- `activeByDefault` 在显式激活其他 Profile 时会失效。CI/CD 流水线中应始终显式写出 `-P`，不要依赖默认值。

### 打包命令与结果

| 环境 | 命令 | 配置文件来源 |
| --- | --- | --- |
| 开发 | `mvn clean package` 或 `mvn clean package -P dev` | `src/main/resources/dev/application.properties` |
| 测试 | `mvn clean package -P test` | `src/main/resources/test/application.properties` |
| 生产 | `mvn clean package -P prod` | `src/main/resources/prod/application.properties` |

以选择 `test` 为例：`src/main/resources/test/application.properties` 会复制为 `target/classes/application.properties`，而不是保留在 `target/classes/test/` 下；`common.properties` 也会复制到 `target/classes/`；`dev/` 和 `prod/` 下的资源不会进入本次构建结果。打包产物位于 `target/`，具体文件名和格式由项目的 `pom.xml` 决定。

构建后应检查 `target/classes/application.properties`，确认内容来自预期环境；若项目打成 JAR，还应检查包内只包含所选环境的配置文件。

### 配置安全

- 生产环境配置文件中不应保存数据库密码、第三方密钥等敏感信息，应通过环境变量、配置中心或密钥管理服务在运行时注入。
- 配置文件中可保留占位写法（如 `${DB_PASSWORD}`），并在部署文档中说明需要提供哪些变量。
- 提交前确认 `prod/` 目录下没有包含真实凭据。

### Maven Profile 与 Spring Profile

Maven Profile 决定**构建时复制哪些资源**；Spring Boot 的 `spring.profiles.active` 决定**运行时激活哪些 Spring 配置**。二者是不同机制。若同时使用，应明确它们各自的用途，避免构建环境与运行环境不一致。

Spring Boot 也可以把各环境配置命名为 `application-{profile}.properties`（如 `application-prod.properties`）统一打入同一个包，在运行时通过 `spring.profiles.active` 切换。如果团队选择这种方式，本章的资源目录方案可以大幅简化，只需保留一份构建产物。团队应在两种方案中选定一种并保持一致。
