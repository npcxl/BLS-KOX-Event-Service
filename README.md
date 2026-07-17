# BLS-KOX Event Service

BLS-KOX 事件中心微服务 — 安全审计、操作日志接收（Koa + TypeScript）。

## 仓库关系

本仓库是从 [BLS-KOX](https://github.com/npcxl/BLS-KOX) 总仓库拆分出的独立微服务子项目，对应总仓库中的 `bls-event-service` 目录。

| 独立仓库 | 说明 | 总仓库路径 |
|---------|------|-----------|
| [BLS-KOX-Admin](https://github.com/npcxl/BLS-KOX-Admin) | React 前端 | `bls-admin/` |
| [BLS-KOX-Koa](https://github.com/npcxl/BLS-KOX-Koa) | Koa 后端 | `bls-server/` |
| [BLS-KOX-Java](https://github.com/npcxl/BLS-KOX-Java) | Java 后端 | `bls-java-server/` |
| **BLS-KOX-Event-Service** (当前) | 事件微服务 | `bls-event-service/` |
| [BLS-KOX-Deploy](https://github.com/npcxl/BLS-KOX-Deploy) | 部署配置 | 根目录部署文件 |

## 快速开始

```bash
# 1. 安装依赖
npm install

# 2. 配置环境变量
cp .env.example .env
# 编辑 .env 填入数据库连接等信息

# 3. 启动开发服务器
npm run dev
```

## 功能说明

本服务作为 BLS-KOX 平台的独立事件微服务，负责：

- **事件接收**：统一接收来自各服务的安全审计事件和操作日志
- **安全审计**：记录用户操作行为，支持审计追踪
- **操作日志**：持久化存储操作日志，支持后续查询和分析

## 技术栈

- **Koa** + **TypeScript**
- **MySQL** (mysql2)
- **Zod** 参数校验
- **Prometheus** 指标采集 (prom-client)

## 目录结构

```
src/
├── app.ts             # 应用入口
├── config/            # 环境配置
├── core/              # 数据库、路由等基础能力
├── middleware/        # 中间件
├── observability/     # 可观测性（Prometheus 指标）
├── routes/            # 路由定义
├── schemas/           # Zod 校验模式
└── services/          # 业务服务层
```

## 与其他服务的关系

- **BLS-KOX-Koa** / **BLS-KOX-Java** 后端服务：通过 HTTP 将事件推送到本服务
- **BLS-KOX-Admin** 前端：通过 API 查询事件和日志记录
- **BLS-KOX-Deploy** 部署仓库：包含本服务的 Docker Compose 编排配置
