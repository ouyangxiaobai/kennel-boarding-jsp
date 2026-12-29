# 犬舍寄养与预约管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/52636) · [GitHub](https://github.com/ouyangxiaobai/kennel-boarding-jsp) · [Gitee](https://gitee.com/asdfasdasdfe/kennel-boarding-jsp)

站点展示寄养场地与服务类型，用户可查询详情和预约。TypeController 维护分类，BusinessController 管理商家信息，OrderController 组织预约记录。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 犬舍展示

![犬舍展示](docs/1.png)

### 寄养详情

![寄养详情](docs/2.png)

### 管理入口

![管理入口](docs/3.png)

### 预约日历

![预约日历](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 7 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE db_pethotel CHARACTER SET utf8mb4;
USE db_pethotel;
SOURCE schema.sql;
~~~

## 部署应用

将 src 设为源码与资源目录，WebRoot 设为站点根目录，编辑 [数据库参数](src/database.properties) 的 url、user 和 password。使用 JDK 8 和 Tomcat 8.5，确认 [首页](WebRoot/index.jsp) 可访问。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/pethotel`，访问 `http://localhost:8080/pethotel/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

建立一项测试寄养服务，选择起止日期并提交预约。核对日历与订单列表中的寄养时段。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
aopalliance-1.0.jar
classmate-1.1.0.jar
com.springsource.org.aspectj.weaver-1.6.8.RELEASE.jar
commons-fileupload-1.3.1.jar
commons-io-2.2.jar
commons-logging-1.1.3.jar
fastjson-1.2.6.jar
hibernate-validator-5.2.4.Final.jar
jboss-logging-3.2.1.Final.jar
jsqlparser-0.9.5.jar
jstl-1.2.jar
log4j-1.2.17.jar
mybatis-3.2.8.jar
mybatis-generator-core-1.3.5.jar
mybatis-spring-1.1.1.jar
mysql-connector-java-5.1.0-bin.jar
pagehelper-5.0.1.jar
spring-aop-4.2.0.RC1.jar
spring-beans-4.2.0.RC1.jar
spring-context-4.2.0.RC1.jar
spring-core-4.2.0.RC1.jar
spring-expression-4.2.0.RC1.jar
spring-jdbc-4.2.0.RC1.jar
spring-tx-4.2.0.RC1.jar
spring-web-4.2.0.RC1.jar
spring-webmvc-4.2.0.RC1.jar
validation-api-1.1.0.Final.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
