# superbrain-deploy-skill

把本地 HTML 一句话部署到超脑域名下的 AI 工具包。给 AI agent（Claude Code / Cursor / Codex 等）用的 skill。

**只做部署，不做内容生成。** 输入是本地 HTML 文件或目录，输出是公网 URL。

> 想用预设风格模板把 Markdown / 文字描述做成网页？再装一个配套的 [superbrain-page-skill](https://github.com/wangjialiang678/superbrain-page-skill)。

支持：
- 2 台服务器（日本 Tokyo 默认 / 新加坡）
- 4 个域名通配（`*.superbrain-ai.com` / `*.ai-opc.studio` / `*.super-opc.cn` / `*.superbrain-ai.cn`）
- 任意子域名自动建 Nginx + Let's Encrypt SSL
- 单文件上传到下载站

## 谁能用

需要 SSH 密钥才能部署。Michael 决定发给谁——通常是超脑同事或长期合作伙伴。

不是超脑同事？请用其他公开方案：[vibe-deploy](https://github.com/wangjialiang678/vibe-deploy)（同样的 rsync 模式，但用你自己的 VPS），或者 GitHub Pages / Vercel / Netlify。

## 安装（5 分钟，一次性）

```bash
# 1. clone 到 Claude 的 skills 目录，以 skill 名命名
git clone https://github.com/wangjialiang678/superbrain-deploy-skill.git \
  ~/.claude/skills/deploy-to-superbrain

# 2. 放好 SSH 密钥（Michael 单独发给你）
mv ~/Downloads/deploy_key ~/.ssh/deploy_key       # 日本 Tokyo（必需）
mv ~/Downloads/sg-dev-key ~/.ssh/sg-dev-key       # 新加坡（如需自定义域名）
chmod 600 ~/.ssh/deploy_key ~/.ssh/sg-dev-key

# 3. 验证
ssh -i ~/.ssh/deploy_key -p 799 deploy@43.133.21.26 "list"
```

第 3 步应返回服务器上当前已部署的项目列表（`weiguang` 等）。报错就联系 Michael。

## 使用

```
你：把 ~/Desktop/spring-camp/ 部署到 spring-camp.superbrain-ai.com
AI：🌐 网址: https://spring-camp.superbrain-ai.com
    🖥️ 服务器: 日本 Tokyo
    OK 吗？
你：好
AI：[rsync → ssh deploy → 验证]
    ✅ https://spring-camp.superbrain-ai.com 上线
```

跟 `superbrain-page-skill` 配合：

```
你：把 ~/Desktop/活动文案.md 做成网页并部署到 spring-camp
AI:
  Step 1: [make-styled-page] 生成 /tmp/styled-page-spring-camp/index.html
  Step 2: [deploy-to-superbrain] 部署到 spring-camp.superbrain-ai.com
  ✅ https://spring-camp.superbrain-ai.com 上线
```

## 后续更新

```bash
cd ~/.claude/skills/deploy-to-superbrain && git pull
```

## 服务器一览

| 代号 | 地区 | IP | 用户 / 密钥 | 默认域名 |
|------|------|----|-------------|----------|
| japan（默认） | 日本 Tokyo | 43.133.21.26 | `deploy@` / `~/.ssh/deploy_key`（受限 shell） | `*.superbrain-ai.com` |
| singapore | 新加坡 | 101.32.248.235 | `dev@` / `~/.ssh/sg-dev-key` | `*.sg.superbrain-ai.com` |

新加坡可自定义域名（通配 DNS 已配置）：
- `*.ai-opc.studio` / `*.super-opc.cn` / `*.superbrain-ai.cn`

## 不能做什么

- 后端服务、API、数据库——超出 skill 范围，超脑也不允许在这两台上跑非授权服务
- 修改 Nginx 全局配置、新建用户——deploy 用户没权限
- 部署到非超脑域名——只能上面 4 个通配
- 删除/管理别人的项目——只能用 `list` 看，不能改

## 出问题怎么办

| 现象 | 处理 |
|------|------|
| `Permission denied (publickey)` | 检查 key 路径和权限（`chmod 600`） |
| `deploy: command not found` | 项目名含非法字符，只能 `[a-z0-9-]` |
| `Could not get certificate` | 等 30-60 秒重试，或 DNS 还没生效 |
| 网站打开 502 / 404 | 检查 `/var/www/<项目>/index.html` 上传成功了吗 |

实在搞不定就找 Michael。
