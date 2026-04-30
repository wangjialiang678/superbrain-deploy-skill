---
name: deploy-to-superbrain
description: 把本地 HTML 文件或目录部署到超脑服务器（superbrain-ai.com / ai-opc.studio / super-opc.cn / superbrain-ai.cn 域名），自动配 Nginx + SSL，返回公网 URL。触发词：部署到超脑、部署到 superbrain-ai.com、上线到超脑、上线超脑、deploy to superbrain、上传到超脑服务器、发布到超脑、推到超脑、push to superbrain。需要 ~/.ssh/deploy_key（日本）或 ~/.ssh/sg-dev-key（新加坡）。
---

# deploy-to-superbrain — 部署到超脑服务器

把本地 HTML / 静态目录部署到超脑域名下。自动 rsync + Nginx + Let's Encrypt SSL。

支持的域名通配：
- `*.superbrain-ai.com`（日本服务器，默认）
- `*.sg.superbrain-ai.com`（新加坡服务器）
- `*.ai-opc.studio` / `*.super-opc.cn` / `*.superbrain-ai.cn`（新加坡，自定义域名）

## 不适用场景（勿触发）

- 用户要从内容（Markdown / 描述）生成网页 → 先用 make-styled-page skill 生成 HTML，再用本 skill 部署
- 部署后端服务、API、数据库 → 不在范围
- 部署到非超脑域名 → 用户自己处理（GitHub Pages / Vercel / 自己的 VPS）
- 本地开发环境配置（`npm run dev` 等）→ 不是公网部署

## 前提条件

向 Michael 索要 SSH 密钥：

```bash
mv ~/Downloads/deploy_key ~/.ssh/deploy_key       # 日本 Tokyo
mv ~/Downloads/sg-dev-key ~/.ssh/sg-dev-key       # 新加坡（如需）
chmod 600 ~/.ssh/deploy_key ~/.ssh/sg-dev-key
```

验证连得通：

```bash
ssh -i ~/.ssh/deploy_key -p 799 deploy@43.133.21.26 "list"
```

## 工作流

### Step 1：确认输入

收集：
- **本地源**：HTML 文件路径或目录路径（必须含 index.html）
- **项目名**：用于子域名，只能 `[a-z0-9-]`，不以 `-` 开头结尾

### Step 2：确认部署方案（⚠️ 必须等用户确认）

```
部署方案确认：

🌐 网址: https://<项目名>.superbrain-ai.com
   自定义域名可选：ai-opc.studio · super-opc.cn · superbrain-ai.cn
   （指定后变为 https://<项目名>.<自定义域名>，仅新加坡服务器支持）

🖥️ 服务器: 日本 Tokyo（默认）
   也可选：新加坡（dev@ + sg-dev-key）

OK 吗？
```

### Step 3：上传 + 部署

可用服务器（SSH 端口均为 **799**）：

| 代号 | 地区 | IP | 用户 / 密钥 | 默认域名 |
|------|------|----|-------------|----------|
| japan（默认） | 日本 Tokyo | 43.133.21.26 | `deploy@` / `~/.ssh/deploy_key`（受限 shell） | `*.superbrain-ai.com` |
| singapore | 新加坡 | 101.32.248.235 | `dev@` / `~/.ssh/sg-dev-key` | `*.sg.superbrain-ai.com` |

> **日本** deploy 用户为受限 shell，只允许 `rsync 上传`、`deploy <项目名>`、`list`。
> **新加坡** dev 用户有完整 shell 权限。

```bash
# 1. 上传文件
rsync -avz --delete \
  -e "ssh -i <KEY> -p 799 -o StrictHostKeyChecking=no" \
  <本地目录>/ <USER>@<HOST>:/var/www/<项目名>/

# 2. 触发 Nginx + SSL 自动配置
# 默认域名：
ssh -i <KEY> -p 799 -o StrictHostKeyChecking=no \
  <USER>@<HOST> "deploy <项目名>"

# 自定义域名（仅新加坡 dev@）：
ssh -i ~/.ssh/sg-dev-key -p 799 -o StrictHostKeyChecking=no \
  dev@101.32.248.235 "sudo deploy-static <项目名> /var/www/<项目名> --domain <自定义域名>"

# 自定义域名 SSL 证书：
ssh -i ~/.ssh/sg-dev-key -p 799 -o StrictHostKeyChecking=no \
  dev@101.32.248.235 "sudo certbot --nginx -d <项目名>.<自定义域名> --non-interactive --agree-tos -m admin@<自定义域名>"
```

### Step 4：DNS 备忘

- 日本：通配符 `*.superbrain-ai.com → 43.133.21.26`，新子域名**无需操作**
- 新加坡（默认）：通配符 `*.sg.superbrain-ai.com → 101.32.248.235`
- 新加坡（自定义域名）：通配符 `*.ai-opc.studio` / `*.super-opc.cn` / `*.superbrain-ai.cn` → `101.32.248.235`，子域名 SSL 部署时单独申请

### Step 5：验证

```bash
curl -sI https://<项目名>.superbrain-ai.com | head -3
```

应返回 `HTTP/2 200`。

**标准输出**：
```
✅ 已部署到公网

公网地址: https://<项目名>.superbrain-ai.com
服务器: 日本 Tokyo
```

## 场景 B：上传单个文件到下载站

不需要生成 HTML，只想把一个文件放到公网拿直链（APK / tar.gz / PDF）。

### 日本（downloads.superbrain-ai.com）

```bash
rsync -avz \
  -e "ssh -i ~/.ssh/deploy_key -p 799 -o StrictHostKeyChecking=no" \
  <本地文件> deploy@43.133.21.26:/var/www/downloads/

# 下载地址
# https://downloads.superbrain-ai.com/<文件名>
```

### 新加坡（downloads.sg.superbrain-ai.com）

```bash
scp -P 799 -i ~/.ssh/sg-dev-key \
  <本地文件> dev@101.32.248.235:/var/www/downloads/

# 或在服务器上 wget
ssh -p 799 -i ~/.ssh/sg-dev-key -o StrictHostKeyChecking=no \
  dev@101.32.248.235 "wget -q -O /var/www/downloads/<文件名> <公网URL>"

# 下载地址
# https://downloads.sg.superbrain-ai.com/<文件名>
```

两台都有 Nginx autoindex + HTTPS，文件放进去即可直接下载。

## 错误处理

| 问题 | 处理 |
|------|------|
| `Permission denied (publickey)` | 检查 key 路径和权限 `chmod 600` |
| `deploy: command not found` | 项目名含非法字符，只能 `[a-z0-9-]` |
| `Could not get certificate` | 等 30-60 秒重试，或 DNS 还没生效 |
| 网站打开 502 / 404 | 检查 `/var/www/<项目>/index.html` 是否上传成功 |
| SSH 连接失败 | 端口必须 799 |

## 与 make-styled-page skill 配合

典型工作流：

```
你：把这份 .md 做成网页并部署到 weiguang.superbrain-ai.com
AI:
  Step 1: [make-styled-page skill] 生成 /tmp/styled-page-weiguang/index.html
  Step 2: [deploy-to-superbrain skill] 部署到 weiguang.superbrain-ai.com
  ✅ https://weiguang.superbrain-ai.com 上线
```

两个 skill 通过本地 HTML 文件作为交接。
