# GoBao

GoBao 是一个面向 PC 端的精品电子商品演示商城，采用 Go 微服务 + React 双前端的 Monorepo（单仓多模块）架构，所有后端微服务、双前端、公共库、契约定义与部署编排均统一维护在本仓库中。

当前已包含两套前端：

- `gobao-web`：用户端精品电子商城
- `gobao-admin-web`：后台管理控制台

当前服务链路为：

`gobao-web / gobao-admin-web -> gobao-gateway -> gobao-user / gobao-admin / gobao-product / gobao-order / gobao-payment -> MySQL / Redis / NATS`

当前项目已落地的核心能力：

- 用户注册、登录、资料维护、头像上传、邮箱验证码改密
- 后台管理员登录、超级管理员账号体系
- 商品组 / 商品版本 / 类目 / 库存 / 媒体管理
- 购物车、下单、支付 mock、订单流转
- 收藏、地址簿、个人中心
- Docker Compose 一键部署
- MySQL / Redis / NATS 持久化
- 开发联调态 / 生产展示态一键切换

## 项目结构

本项目采用单仓多模块（Go Workspace + 多前端目录）组织方式，各目录职责如下：

```text
GoBao/
├── gobao-web/         # 用户端精品电子商城前端
├── gobao-admin-web/   # 后台管理控制台前端
├── gobao-gateway/     # 统一 HTTP 入口与购物车聚合层
├── gobao-user/        # 用户、认证与资料服务
├── gobao-admin/       # 后台账号、后台认证与超级管理员服务
├── gobao-product/     # 商品组、商品版本、类目、库存与媒体服务
├── gobao-order/       # 订单与结算链路服务
├── gobao-payment/     # 支付 mock 与支付状态流转服务
├── gobao-proto/       # gRPC 契约与生成代码
├── gobao-pkg/         # 公共基础库
├── gobao-deploy/      # Docker Compose、SQL 初始化、监控与联调脚本
├── scripts/           # 环境初始化、一键部署、模式切换与清理脚本
├── docs/              # 部署运维文档与 API 文档
├── go.work            # Go Workspace 配置
└── Makefile           # 构建、测试、代码检查与部署快捷命令
```

所有 Go 服务均通过根目录 `go.work` 及本地相对路径 `replace` 引用 `gobao-pkg` 与 `gobao-proto`，clone 本仓库后即可直接进行本地开发、单测与一键容器化部署，无需额外拉取任何外部子仓库。

## 一键部署

首次使用建议按下面顺序执行：

```bash
bash scripts/bootstrap.sh
bash scripts/deploy.sh
```

本仓库已包含全部源码与部署配置文件，clone 后即可直接运行，无需再额外拉取其他仓库。

`bootstrap.sh` 会检查 Docker / Docker Compose，并生成默认 `.env`。

默认会使用 `gobao-deploy/docker-compose.yml` 拉起依赖与后端服务。
该 Compose 也会构建并启动两个前端容器：

- 用户端前端：`http://localhost:5173`
- 后台前端：`http://localhost:5174`

如需切换环境模式：

```bash
bash scripts/switch-env-mode.sh dev --restart-gateway
bash scripts/switch-env-mode.sh prod --restart-gateway
```

说明：

- `dev`：开启网关开发验证码接口，并显示个人页“获取验证码（开发）”按钮
- `prod`：关闭该接口，并隐藏该按钮
- 该脚本会修改根目录 `.env` 与 `gobao-web/.env.local`

前端开发模式也可以单独启动，适合需要热更新调试页面时使用：

```bash
cd gobao-web
npm install
npm run dev
```

后台前端单独启动：

```bash
cd gobao-admin-web
npm install
npm run dev
```

默认访问地址：

- 用户端前端：`http://localhost:5173`
- 后台前端：`http://localhost:5174`
- Gateway：`http://localhost:18000`
- Prometheus：`http://localhost:9090`

说明：

- 如果本地 `5173` 或 `5174` 已被占用，Vite 会自动顺延到下一个可用端口
- 如果你刚切换了 `dev/prod` 环境模式，需要重启对应前端进程，新的前端变量才会生效
- 容器化前端使用 Nginx 提供静态文件，并把 `/api/`、`/media/`、`/avatars/` 反代到 Compose 内部服务

## 数据持久化

当前部署默认已持久化以下状态数据：

- 六个 MySQL 数据库
- Redis
- NATS JetStream
- 用户头像目录
- 商品媒体目录

日常重启建议：

```bash
docker compose -f gobao-deploy/docker-compose.yml down
docker compose -f gobao-deploy/docker-compose.yml up -d --build
```

不要使用：

```bash
docker compose -f gobao-deploy/docker-compose.yml down -v
```

因为这会删除命名卷，导致持久化数据被清空。

## 文档入口

- 快速启动：`docs/deploy/quick-start.md`
- 环境变量说明：`docs/deploy/env-reference.md`
- 持久化与备份：`docs/deploy/persistence-and-backup.md`
- Prometheus 说明：`docs/deploy/prometheus.md`
- 模块独立运行：`docs/deploy/module-deploy.md`
- 常见问题：`docs/deploy/troubleshooting.md`
- 前端接口文档：`docs/api/frontend-api.md`
- 内部接口文档：`docs/api/internal-api.md`

## 常用命令

```bash
make build
make test
bash scripts/switch-env-mode.sh dev --restart-gateway
bash scripts/switch-env-mode.sh prod --restart-gateway
bash scripts/stop.sh
bash scripts/reset.sh
```

说明：

- `stop.sh`：停止当前 Compose 栈，但保留数据卷
- `reset.sh`：删除 Compose 栈和卷，回到干净环境

## 端口摘要

- `5173`：用户端前端开发服务器
- `5174`：后台前端开发服务器
- `18000`：Gateway
- `18001`：User
- `18002`：Product
- `18003`：Order
- `18004`：Payment
- `18005`：Admin
- `19001`：User gRPC
- `19002`：Product gRPC
- `19005`：Admin gRPC
- `3307`：User MySQL
- `3312`：Admin MySQL
- `3308`：Product MySQL
- `3309`：Order MySQL
- `3310`：Payment MySQL
- `3311`：Gateway MySQL
- `6379`：Redis
- `4222`：NATS
- `8222`：NATS Monitor
- `9090`：Prometheus
