# Listmonk for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。

## 应用信息

- 上游项目：https://listmonk.app/
- Docker 镜像：`listmonk/listmonk:v7.0.0-beta.3`（linux/amd64 与 linux/arm64）
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

官方 Compose 由 `app` 与 PostgreSQL 17 两个服务组成：宿主 `10033` 映射到 Web 端口 `9000`，`/data/uploads` 持久化上传文件，`/data/postgres` 持久化数据库；首次启动自动执行幂等安装和升级。可通过 `LISTMONK_ADMIN_USER` 与 `LISTMONK_ADMIN_PASSWORD` 在首次启动时创建管理员，也可以首次访问 Web 页面后设置。

请按上游文档配置持久化目录和端口；仓库不包含密码、令牌或私钥。

## 状态

- 本地说明材料已按官方 Compose 补齐端口、PostgreSQL 依赖和持久化路径。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
