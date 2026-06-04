# GitHub + Render 最简上线

这个项目已经补好 `render.yaml`，现在按下面做就能得到公网地址。

## 1. 推到 GitHub

在项目根目录执行：

```powershell
git init
git add .
git commit -m "Prepare Render deployment"
git branch -M main
git remote add origin 你的 GitHub 仓库地址
git push -u origin main
```

示例仓库地址：

```text
https://github.com/你的用户名/XHS_ALL_IN_ONE.git
```

如果你是第一次在这台电脑提交 Git：

```powershell
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

## 2. 在 Render 部署

1. 打开 [Render Dashboard](https://dashboard.render.com/)
2. 点 `New +`
3. 点 `Blueprint`
4. 连接你的 GitHub
5. 选择这个仓库
6. Render 会自动识别根目录里的 `render.yaml`
7. 直接点创建

## 3. 这份配置已经帮你做好了什么

- 使用项目根目录 `Dockerfile` 构建
- 后端和前端一起部署成一个服务
- 自动把前端静态文件交给后端服务
- 健康检查路径是 `/api/health`
- 自动创建持久化磁盘
- SQLite 数据库保存到持久化磁盘
- 媒体文件和导出文件也保存到持久化磁盘

## 4. 首次部署后要检查

打开你的 Render 域名，确认：

- 首页能打开
- 能注册和登录
- 账号绑定页面能正常进入
- 数据抓取能返回结果

## 5. 需要手动补的环境变量

部署创建后，建议在 Render 后台补这两个变量：

- `FERNET_KEY`
- `BACKEND_CORS_ORIGINS`

说明：

- `FERNET_KEY` 用来加密保存 Cookie，建议你自己生成后填入
- `BACKEND_CORS_ORIGINS` 只有在你以后要分离前后端域名时才需要；如果前后端同域部署，当前可以先不填

## 6. 最简单的正式用法

建议先保持：

- 单个 Render Web Service
- SQLite
- Render Persistent Disk

这是最省事、最容易成功的方案。

## 7. 如果要继续让我代做

我可以继续帮你做两步：

1. 直接把本地仓库初始化并提交好
2. 你给我 GitHub 仓库地址后，我继续帮你绑定 remote 并推送
