# uniapi-allinone

uni-api 完整版 All-in-One 单镜像：把 uni-api 网关、uni-api-web console 前端、
analytics-api（账号/统计后端）和 PostgreSQL 16 压进一个镜像，nginx 在单一
对外端口（`APP_PORT`，默认 8000）分流，supervisord 拉起全部进程。
为 Altare 这类单 app 单镜像单端口的平台准备，也可跑在任意 Docker 环境。

## 路由

| 路径 | 去向 |
|---|---|
| `/v1/*`、`/healthz`、`/readyz` | uni-api（Base URL = `https://<域名>/v1`） |
| `/analytics/*` | analytics-api（console 账号与历史统计） |
| 其余 | console 前端静态页 |

多用户两层：console 账号（用户名/密码，存 PostgreSQL）+
每用户独立 sk-uni（在 `api.yaml` 里限模型/限速/限额度）。

## 镜像

push 到 `main` 或手动触发 workflow 时，GitHub Actions 自动构建并推送：

```
ghcr.io/<owner>/uniapi-allinone:latest
```

本地构建：`docker build -t uniapi-allinone .`
可用 build args 固定上游版本：`UNI_API_WEB_REF`、`UNI_API_IMAGE`。

## 运行要点

- 以非 root（uid 1000）运行，数据在 `/home/container/data`
  （`pgdata/` + `api.yaml`），可用 `DATA_DIR` 改路径；务必落在持久卷上。
- 必填环境变量：`POSTGRES_PASSWORD`、`CONTROL_MASTER_KEY`（≥32 字符，
  丢失则库内加密数据解不开）、`ADMIN_PASSWORD`（12–72 字节）。
  可选：`APP_PORT`、`ADMIN_USERNAME`（默认 admin）、`PUBLIC_ORIGIN`。
- 首次启动自动初始化数据库并生成 `api.yaml` 占位模板，真实 Key
  只填进数据目录的 `api.yaml`，不进镜像/仓库。

详细部署、首次配置、实测与风险见 [DEPLOY.md](DEPLOY.md)。
