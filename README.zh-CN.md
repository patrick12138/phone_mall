# 手机商城（Phone Mall）

[English](README.md) | 简体中文

一个基于 Spring Boot 的仿京东商城示例项目。

## 项目概览

仓库包含两个主要模块：

- `phone-mall`：面向用户的前台商城（Spring Boot + Thymeleaf）。
- `phone-mall-admin`：后台管理系统（基于若依，Spring Boot + Vue）。

## 技术栈

### 前台商城（`phone-mall`）

- **后端：** Spring Boot、MyBatis-Plus、Lombok
- **前端：** Thymeleaf、HTML5、CSS/SCSS、jQuery
- **数据库：** MySQL 8、Redis

### 后台管理（`phone-mall-admin`）

- **后端：** Spring Boot、Spring Security、MyBatis-Plus
- **前端：** Vue、Element-UI、Axios

## 运行环境

- Java 8+
- Maven 3.6+
- MySQL 8+
- Redis 6+
- Node.js（后台前端开发时需要）

## 快速开始

### 1）初始化数据库

导入以下目录中的 SQL 脚本：

- `phone-mall/sql`
- `phone-mall-admin/sql`

### 2）配置应用参数

修改以下配置文件中的数据库与 Redis 连接：

- `phone-mall/src/main/resources/application.yml`
- `phone-mall-admin/phone-admin/src/main/resources/application-druid.yml`

### 3）启动前台商城

```bash
cd phone-mall
mvn spring-boot:run
```

### 4）启动后台后端

```bash
cd phone-mall-admin
mvn -pl phone-mall-admin spring-boot:run
```

### 5）启动后台前端（可选）

```bash
cd phone-mall-admin/phone-mall-ui
npm install
npm run dev
```

## 说明

- 本项目主要用于学习与演示。
- 通过文档顶部语言链接可在中英文 README 之间切换。
