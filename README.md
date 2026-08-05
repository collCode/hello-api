# hello-api — Devtron CI/CD Demo

最小 HTTP 服务，用于验证 **GitHub → Devtron CI → 镜像仓库 → K8s 部署** 全链路。

## 接口

| 路径 | 说明 |
|------|------|
| `GET /` | 返回欢迎文本 |
| `GET /healthz` | 健康检查 |
| `GET /readyz` | 就绪检查 |

## 环境变量

| 变量 | 默认 | 说明 |
|------|------|------|
| `HTTP_PORT` | `8080` | 监听端口 |
| `APP_ENV` | `demo` | 环境标识 |

## 本地构建（可选）

```bash
docker build -t hello-api:local .
docker run --rm -p 8080:8080 -e APP_ENV=local hello-api:local
curl http://127.0.0.1:8080/healthz
```

## 推送到 GitHub

在 GitHub 新建空仓库（如 `hello-api`），然后：

```bash
cd demo/hello-api
git init
git add .
git commit -m "feat: devtron cicd demo app"
git branch -M main
git remote add origin https://github.com/<你的用户名>/hello-api.git
git push -u origin main
```

详细 Devtron 配置见 [`docs/devtron-github-demo.md`](../../docs/devtron-github-demo.md)。
