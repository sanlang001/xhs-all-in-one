# GitHub + Render 最简上线

当前仓库默认的 [render.yaml](C:/Users/Administrator/Desktop/XHS_ALL_IN_ONE-master/render.yaml) 已切换为免费演示版。

- 免费演示版：`render.yaml`
- 付费稳定版：`render-paid.yaml`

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

## 2. 免费部署

1. 打开 [Render Dashboard](https://dashboard.render.com/)
2. 点 `New +`
3. 点 `Blueprint`
4. 连接你的 GitHub
5. 选择这个仓库
6. Render 会自动识别根目录里的 `render.yaml`
7. 直接创建

这个默认会走免费档。

## 3. 免费版限制

- 15 分钟无访问会休眠
- 文件系统是临时的
- 重启、重新部署后，SQLite、上传文件、导出文件可能丢失
- 只适合演示、测试，不适合正式长期运营

## 4. 付费稳定部署

如果后面你要升级正式版：

1. 打开 [Render Dashboard](https://dashboard.render.com/)
2. 点 `New +`
3. 点 `Blueprint`
4. 连接你的 GitHub
5. 选择这个仓库
6. 部署时改用仓库里的 `render-paid.yaml`
7. 这样会启用持久化磁盘

## 5. 这份配置已经帮你做好了什么

- 使用项目根目录 `Dockerfile` 构建
- 后端和前端一起部署成一个服务
- 自动把前端静态文件交给后端服务
- 健康检查路径是 `/api/health`

付费稳定版另外会：

- 自动创建持久化磁盘
- SQLite 数据库保存到持久化磁盘
- 媒体文件和导出文件也保存到持久化磁盘

## 6. 首次部署后要检查

打开你的 Render 域名，确认：

- 首页能打开
- 能注册和登录
- 账号绑定页面能正常进入
- 数据抓取能返回结果

## 7. 需要手动补的环境变量

部署创建后，建议在 Render 后台补这两个变量：

- `FERNET_KEY`
- `BACKEND_CORS_ORIGINS`

说明：

- `FERNET_KEY` 用来加密保存 Cookie，建议你自己生成后填入
- `BACKEND_CORS_ORIGINS` 只有在你以后要分离前后端域名时才需要；如果前后端同域部署，当前可以先不填

## 8. 最简单的正式用法

建议先保持：

- 单个 Render Web Service
- SQLite
- Render Persistent Disk

这是最省事、最容易成功的方案。

## 9. 如果要继续让我代做

我可以继续帮你做两步：

1. 直接把本地仓库初始化并提交好
2. 你给我 GitHub 仓库地址后，我继续帮你绑定 remote 并推送
