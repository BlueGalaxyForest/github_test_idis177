# github-test

基于 Spring Boot 2 的演示工程，用于熟悉 GitHub 协作流程（Fork → 分支 → 提交 → 推送 → Pull Request）与 Git 提交规范。

## 技术栈

- Java 1.8
- Spring Boot 2.7.18
- Maven
- spring-boot-starter-web（Web 依赖）
- spring-boot-starter-test（测试依赖，test 作用域）

## 目录结构

```
github_test_idis177/
├── pom.xml                                  # Maven 构建配置
├── .gitignore                               # Git 忽略规则
├── contributions/
│   └── demo-pr-note.md                      # PR 流程演示说明
├── src/
│   ├── main/
│   │   ├── java/com/example/githubtest/
│   │   │   ├── GithubTestApplication.java   # 启动类
│   │   │   └── controller/
│   │   │       └── HelloController.java     # 示例接口
│   │   └── resources/
│   │       └── application.properties       # 应用配置（端口 8080）
│   └── test/
│       └── java/com/example/githubtest/
│           └── GithubTestApplicationTests.java
└── README.md
```

## 环境要求

- JDK 1.8（Eclipse Adoptium Temurin OpenJDK 1.8.0_432-b06）
- Maven 3.x（或使用 IDEA / Eclipse 内置 Maven）

## 快速开始

### 1. 编译打包

```bash
mvn clean package
```

### 2. 启动应用

```bash
mvn spring-boot:run
```

或运行启动类 `GithubTestApplication#main`。应用默认监听 **8080** 端口。

### 3. 访问示例接口

```bash
curl http://localhost:8080/hello
```

返回：

```
Hello, Spring Boot 2!
```

## 接口说明

| 方法 | 路径    | 说明           | 返回值                  |
| ---- | ------- | -------------- | ----------------------- |
| GET  | /hello  | 示例问候接口   | Hello, Spring Boot 2!   |

## 贡献流程

1. Fork 本仓库到自己的账号下；
2. 基于 `master` 创建特性分支，例如 `docs/add-readme`；
3. 在本地完成修改并提交，提交信息遵循 Conventional Commits 规范；
4. 推送分支到自己的 Fork；
5. 发起 Pull Request 到上游仓库。

## 提交信息规范

提交信息采用 Conventional Commits 格式：

```
<type>: <简述>
```

常用 `type`：

- `feat`：新功能
- `fix`：修复缺陷
- `docs`：文档变更
- `style`：代码格式（不影响逻辑）
- `refactor`：重构
- `test`：测试相关
- `chore`：构建流程、工具变更等

示例：

```
docs: 新增项目 README 说明文件
```
