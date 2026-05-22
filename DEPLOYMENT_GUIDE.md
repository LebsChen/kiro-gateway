# 一号一代理功能部署指南

## 📋 功能概述

本分支为 kiro-gateway 添加了**一号一代理**功能，允许每个 Kiro 账号使用独立的代理 IP。

### 适用场景
- ✅ 多账号避免速率限制
- ✅ 不同账号使用不同地区的代理
- ✅ 代理服务器负载均衡
- ✅ 提高账号安全性和隐私性

## 🚀 快速开始

### 方案1：使用 GitHub 构建的 Docker 镜像（推荐）

1. **Fork 原仓库到你的 GitHub 账号**
   ```bash
   # 在 GitHub 网页上点击 Fork 按钮
   # 或使用 GitHub CLI
   gh repo fork jwadow/kiro-gateway --clone=false
   ```

2. **推送本地分支到你的 Fork**
   ```bash
   cd /tmp/kiro-gateway-fork
   git remote add myfork https://github.com/LebsChen/kiro-gateway.git
   git push myfork feature/per-account-proxy
   ```

3. **在 GitHub 上启用 Actions**
   - 访问 `https://github.com/LebsChen/kiro-gateway/actions`
   - 点击 "I understand my workflows, go ahead and enable them"

4. **触发构建**
   ```bash
   # 推送到 main 分支会自动触发构建
   git checkout main
   git merge feature/per-account-proxy
   git push myfork main
   ```

5. **等待构建完成**
   - 访问 Actions 页面查看构建进度
   - 构建完成后镜像会发布到 `ghcr.io/lebschen/kiro-gateway:latest`

6. **使用你的镜像**
   ```bash
   docker pull ghcr.io/lebschen/kiro-gateway:latest
   docker run -d -p 8000:8000 --env-file .env ghcr.io/lebschen/kiro-gateway:latest
   ```

### 方案2：本地构建 Docker 镜像

```bash
cd /tmp/kiro-gateway-fork
docker build -t kiro-gateway:per-account-proxy .
docker run -d -p 8000:8000 --env-file .env kiro-gateway:per-account-proxy
```

### 方案3：直接运行 Python

```bash
cd /tmp/kiro-gateway-fork
pip install -r requirements.txt
python main.py
```

## ⚙️ 配置说明

### 1. 启用账号系统

在 `.env` 文件中添加：
```env
ACCOUNT_SYSTEM=true
PROXY_API_KEY="your-secret-password"
```

### 2. 配置 credentials.json

创建 `credentials.json` 文件，为每个账号配置独立代理：

```json
[
  {
    "type": "json",
    "path": "~/.aws/sso/cache/account1.json",
    "proxy_url": "http://127.0.0.1:7890",
    "enabled": true
  },
  {
    "type": "json",
    "path": "~/.aws/sso/cache/account2.json",
    "proxy_url": "socks5://127.0.0.1:1080",
    "enabled": true
  },
  {
    "type": "sqlite",
    "path": "~/.local/share/kiro-cli/data.sqlite3",
    "proxy_url": "http://proxy3.example.com:8080",
    "enabled": true
  },
  {
    "type": "refresh_token",
    "refresh_token": "eyJhbGc...",
    "profile_arn": "arn:aws:codewhisperer:us-east-1:...",
    "proxy_url": "http://127.0.0.1:7891",
    "enabled": true
  },
  {
    "type": "json",
    "path": "~/.aws/sso/cache/account5.json",
    "enabled": true
    // 不设置 proxy_url 则使用全局 VPN_PROXY_URL 或直连
  }
]
```

### 3. 代理 URL 格式

支持的格式：
- `http://127.0.0.1:7890`
- `socks5://127.0.0.1:1080`
3. **直连** (不使用代理)

## 🔍 验证功能

### 1. 检查日志

启动后查看日志，确认每个账号使用的代理：

```bash
# Docker
docker logs -f kiro-gateway

# 直接运行
python main.py
```

你应该看到类似的日志：
```
2026-05-22 14:00:00 | INFO | kiro.auth:_get_proxy_config:265 - Using proxy: http://127.0.0.1:7890
2026-05-22 14:00:01 | INFO | kiro.auth:_get_proxy_config:265 - Usint": "Hello"}]
  }'
```

### 3. 检查代理日志

在你的代理服务器上查看访问日志，确认不同账号使用了不同的代理。

## 📝 代码变更说明

### 修改的文件

1. **kiro/auth.py**
   - 添加 `proxy_url` 参数到 `__init__()`
   - 添加 `_get_proxy_config()` 方法
   - 修改 `_refresh_token_kiro_desktop()` 使用账号代理
   - 修改 `_refresh_token_aws_sso_oidc()` 使用账号代理

2. **kiro/account_manager.py**
   - 从 `credentials.json` 读取 `proxy_url`
   - 传递 `proxy_url` 到 `KiroAuthManager`

3. **README.md**
   - 添加一号一代理配置示例
   - 更新文档说明

4. **.github/workflows/docker-build.yml** (新增)
   - 自动构建 Docker 镜像
   - 支持多架构 (amd64, arm64)
   - 推送到 GitHub Container Registry

## 🔄 更新维护

### 同步上游更新

```bash
cd /tmp/kiro-gateway-fork

# 添加上游仓库
git remote add upstream https://github.com/jwadow/kiature/per-account-proxy
```

### 重新生成补丁

如果需要将修改应用到新版本：

```bash
cd /tmp/kiro-gateway-fork
git diff main feature/per-account-proxy > per-account-proxy.patch

# 应用到新版本
git checkout main
git pull upstream main
git checkout -b feature/per-account-proxy-new
git apply per-account-proxy.patch
```

## 🐛 故障排查

### 问题1：n
**解决方案**：
1. 确认 `ACCOUNT_SYSTEM=true` 已设置
2. 检查 `credentials.json` 格式是否正确
3. 查看日志确认 `proxy_url` 是否被读取

### 问题3：GitHub Actions 构建失败

**症状**：Actions 页面显示构建错误

**解决方案**：
1. 检查 `.github/workflows/docker-build.yml` 语法
2. 确认 GitHub Actions 已启用
3. 查看构建日志定位具体错误

## 📚 相关资源

- [原项目仓库](https://github.com/jwadow/kiro-gateway)
- [Docker Hub](https://hub.docker.com/)
- [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [httpx 代理文档](https://www.python-httpx.org/advanced/#http-proxying)

## 💡 最佳实践

1. **代理服务器选择**
   - 使用稳定的代理服务
   - 不同账号使用不同地区的代理
   - 定期检查代理可用性

2. **安全建议**
   - 不要在 `credentials.json` 中硬编码敏感信息
   - 使用环境变量存储代理认证信息
   - 定期轮换代理 IP

3. **性能优化**
   - 选择低延迟的代理服务器
   - 使用 SOCKS5 代理获得更好的性能
   - 监控代理服务器负载

## 📞 支持

如有问题，请：
1. 查看本文档的故障排查部分
2. 检查项目 Issues
3. 提交新的 Issue 并附上详细日志

---

**版本**: v1.0.0  
**更新时间**: 2026-05-22  
**作者**: LebsChen
