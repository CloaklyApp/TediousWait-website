# GitHub Pages 部署指南 — Tedious Wait Website

参考 ShrinkPix-website（shrinkpix.cloakly.ai）的同一套配置，把本仓库发布到
`tediouswait.cloakly.ai`。

## 当前配置

```
CNAME 文件: tediouswait.cloakly.ai
仓库: CloaklyApp/TediousWait-website（main 分支）
```

## 步骤 1: 推送代码

```bash
git remote add origin git@github-cloakly:CloaklyApp/TediousWait-website.git
git branch -M main
git push -u origin main
```

> `github-cloakly` 是本机 `~/.ssh/config` 里的 Host 别名，指向 cloakly 密钥。

## 步骤 2: 开启 GitHub Pages

1. 仓库 Settings → Pages
2. Source 选择 `main` 分支 + `/ (root)`
3. Custom domain 填入 `tediouswait.cloakly.ai`
4. DNS 生效后勾选 **Enforce HTTPS**

## 步骤 3: DNS 配置（域名服务商）

在 cloakly.ai 的 DNS 管理面板添加 CNAME 记录：

```
类型: CNAME
名称: tediouswait
值: cloaklyapp.github.io   （CloaklyApp 组织的 Pages 域名）
TTL: 3600
```

> 注意：组织仓库的 Pages 值是 `cloaklyapp.github.io`。
> 如果 ShrinkPix 用的是个人账号 Pages，按其现有记录的「值」对齐即可。

### Cloudflare 操作路径
1. DNS → Add record
2. Type: `CNAME`，Name: `tediouswait`
3. Target: `cloaklyapp.github.io`
4. Proxy status: **DNS only**（灰色云朵，否则 HTTPS 证书签发会失败）

## 步骤 4: 验证

```bash
# DNS 是否生效（5-30 分钟）
dig tediouswait.cloakly.ai +short

# HTTP 状态
curl -I https://tediouswait.cloakly.ai
curl -I https://tediouswait.cloakly.ai/privacy.html
curl -I https://tediouswait.cloakly.ai/support.html
```

SSL 证书由 GitHub Pages 自动签发（Let's Encrypt），DNS 生效后几分钟到几小时。

## 常见问题

| 现象 | 处理 |
|---|---|
| 404 | CNAME 文件在仓库根目录？Pages 已启用？DNS 已传播？ |
| HTTPS 不可用 | 等 Let's Encrypt 签发；确认 Cloudflare 是 DNS only |
| 改动未生效 | Pages 缓存几分钟；强刷或等 5 分钟 |

## App Store Connect 对应字段

| 字段 | 填写 |
|---|---|
| Privacy Policy URL | `https://tediouswait.cloakly.ai/privacy.html` |
| Support URL | `https://tediouswait.cloakly.ai/support.html` |
| Marketing URL | `https://tediouswait.cloakly.ai/` |
| License Agreement (EULA) | `https://tediouswait.cloakly.ai/privacy.html#terms`（或 App 内 Paywall 链接） |

同时把 Privacy Policy 与 Terms 两个链接加进 App 内 Paywall 页脚（Apple 3.1.2 要求）。
