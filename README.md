# Nowhere Deploy

[Nowhere](https://github.com/NodePassProject/Nowhere) Portal 一键部署脚本（适配 Nowhere 3.6+）。

域名解析到本机后，输入域名和端口，自动申请 Let's Encrypt 证书并启动 Portal 服务。

当前默认 Morph 设置：`morph=1&grade=core&cipher=aes`。

## 安装

```bash
curl -fsSL -o /tmp/install.sh "https://raw.githubusercontent.com/msharp1895/nowhere-deploy/main/install.sh?$(date +%s)" && sudo bash /tmp/install.sh
```

## 更新

```bash
curl -fsSL -o /tmp/update.sh "https://raw.githubusercontent.com/msharp1895/nowhere-deploy/main/update.sh?$(date +%s)" && sudo bash /tmp/update.sh
```

## 卸载

```bash
curl -fsSL -o /tmp/uninstall.sh "https://raw.githubusercontent.com/msharp1895/nowhere-deploy/main/uninstall.sh?$(date +%s)" && sudo bash /tmp/uninstall.sh
```

## 注意

- 分享链接已显式包含 `grade=core&cipher=aes`，匹配 3.6+ 默认值。
- UDP 从 3.5 及更早版本升级到 3.6+ 时，两端需同步升级（协议有变化）。
- 如需兼容旧客户端，可在 portal URL 和分享链接中改回 `grade=full&cipher=chacha`。
