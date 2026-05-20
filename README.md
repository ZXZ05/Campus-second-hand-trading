# Campus Second-hand Trading

基于 SSM + JSP 的校园二手交易平台，面向校园闲置物品发布、浏览、购买、发货和后台管理场景。项目采用 Maven 管理依赖，后端使用 Spring、Spring MVC、MyBatis-Plus，前端由 JSP、jQuery、Bootstrap、Layui、Vue 等页面资源组成，数据库使用 MySQL。

## 项目简介

本项目提供校园二手商品交易的基础业务流程：用户和商家可以围绕商品信息进行发布、查看、购买、支付和发货，管理员可以通过后台维护用户、商家、商品类型、商品信息、订单、发货、留言、客服咨询、轮播图和公告信息等数据。

主要角色：

- 管理员：管理用户、商家、商品类型、商品信息、购买记录、发货记录、留言、客服咨询、轮播图和公告信息。
- 用户：注册登录后浏览商品、购买商品、支付订单、查看发货信息。
- 商家：注册登录后发布和维护商品，处理购买商品和商品发货。

## 技术栈

- Java 8
- Spring 5.0.0.RELEASE
- Spring MVC
- MyBatis-Plus 2.3
- MySQL 5.x
- Druid 1.1.0
- JSP / JSTL
- jQuery / Bootstrap / Layui / Vue
- Maven
- Tomcat 9

## 目录结构

```text
.
├── pom.xml                         # Maven 配置
├── src/main/java/com               # Java 后端源码
│   ├── controller                  # 控制器接口
│   ├── dao                         # MyBatis DAO
│   ├── entity                      # 实体、VO、Model、View
│   ├── service                     # 业务接口与实现
│   ├── interceptor                 # 登录鉴权拦截器
│   └── utils                       # 通用工具类
├── src/main/resources
│   ├── config.properties           # 数据库连接配置
│   ├── mapper                      # MyBatis XML 映射
│   ├── spring                      # Spring / Spring MVC / MyBatis 配置
│   └── doc/sys_user.sql            # 示例 SQL 脚本
└── src/main/webapp
    ├── index.jsp                   # 后台入口
    ├── jsp                         # 后台 JSP 页面
    ├── front                       # 前台 JSP 页面与静态资源
    ├── resources                   # 后台静态资源
    └── upload                      # 示例上传资源
```

## 功能模块

- 登录注册：管理员、用户、商家分角色登录，用户和商家支持注册。
- 用户管理：用户资料维护、列表查询、详情查看。
- 商家管理：商家资料维护、列表查询、详情查看。
- 商品类型管理：维护校园二手商品分类。
- 商品信息管理：商品发布、修改、查询、详情展示和推荐排序。
- 购买商品管理：记录用户购买行为，支持支付相关页面。
- 商品发货管理：商家处理发货，用户查看发货信息。
- 留言板管理：用户留言与后台回复。
- 客服咨询：用户与客服咨询记录管理。
- 公告信息：后台发布和维护公告。
- 系统配置：轮播图、文件上传下载、统计查询等通用能力。

## 环境要求

- JDK 1.8
- Maven 3.x
- MySQL 5.x 或兼容版本
- Tomcat 9.x

## 快速开始

1. 创建数据库：

```sql
CREATE DATABASE jspmuo472 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
```

2. 导入 SQL：

```bash
mysql -uroot -p jspmuo472 < src/main/resources/doc/sys_user.sql
```

当前仓库保留的 SQL 脚本主要是 `sys_user` 示例表。若部署完整业务流程，请根据实体类和 mapper 补充业务表结构与初始化数据。

3. 修改数据库连接：

编辑 `src/main/resources/config.properties`：

```properties
jdbc_url=jdbc:mysql://127.0.0.1:3306/jspmuo472?useUnicode=true&characterEncoding=UTF-8&tinyInt1isBit=false
jdbc_username=root
jdbc_password=123456
```

4. 构建项目：

```bash
mvn clean package
```

5. 部署运行：

将 `target/jspmuo472.war` 部署到 Tomcat，或在 IDE 中配置 Tomcat 运行 Maven Web 项目。

访问地址示例：

```text
http://localhost:8080/jspmuo472/
```

## 主要接口路径

- `/users`：管理员账号接口
- `/yonghu`：用户接口
- `/shangjia`：商家接口
- `/shangpinleixing`：商品类型接口
- `/shangpinxinxi`：商品信息接口
- `/goumaishangpin`：购买商品接口
- `/shangpinfahuo`：商品发货接口
- `/messages`：留言板接口
- `/chat`：客服咨询接口
- `/news`：公告信息接口
- `/config`：系统配置接口
- `/file`：文件上传下载接口

## 说明

- `target/` 为 Maven 构建产物，已加入 `.gitignore`，不需要提交到仓库。
- 项目中部分注释存在历史编码问题，但不影响主要源码结构识别和 Maven 构建。
- 默认数据库账号密码仅适合本地开发，请在正式环境中改为安全配置。
