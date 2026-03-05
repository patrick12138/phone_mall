# Phone Mall

English | [简体中文](README.zh-CN.md)

A Jingdong-style e-commerce demo built with Spring Boot.

## Overview

This repository contains two major modules:

- `phone-mall`: customer-facing storefront built with Spring Boot + Thymeleaf.
- `phone-mall-admin`: admin management system based on RuoYi (Spring Boot + Vue).

## Tech Stack

### Storefront (`phone-mall`)

- **Backend:** Spring Boot, MyBatis-Plus, Lombok
- **Frontend:** Thymeleaf, HTML5, CSS/SCSS, jQuery
- **Database:** MySQL 8, Redis

### Admin (`phone-mall-admin`)

- **Backend:** Spring Boot, Spring Security, MyBatis-Plus
- **Frontend:** Vue, Element-UI, Axios

## Environment

- Java 8+
- Maven 3.6+
- MySQL 8+
- Redis 6+
- Node.js (for admin frontend development)

## Quick Start

### 1) Initialize database

Import SQL scripts from:

- `phone-mall/sql`
- `phone-mall-admin/sql`

### 2) Configure application settings

Update database/Redis settings in:

- `phone-mall/src/main/resources/application.yml`
- `phone-mall-admin/phone-admin/src/main/resources/application-druid.yml`

### 3) Run storefront

```bash
cd phone-mall
mvn spring-boot:run
```

### 4) Run admin backend

```bash
cd phone-mall-admin
mvn -pl phone-mall-admin spring-boot:run
```

### 5) Run admin frontend (optional for development)

```bash
cd phone-mall-admin/phone-mall-ui
npm install
npm run dev
```

## Notes

- This project is intended for learning and demo purposes.
- You can switch to Chinese documentation via the language link at the top.
