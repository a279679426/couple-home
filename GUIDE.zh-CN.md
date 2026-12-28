# 情侣小屋 · 开发与使用说明

[返回项目首页](README.md)

构建前需补齐 `deploy/node/environment.example`。

## 自定义与二次开发

想换网站名称、配色、宠物形象，或修改成长、装饰和相册规则，先看[自定义修改指南](自定义修改指南.md)。指南包含设置入口、源码位置、修改示例、独立测试数据预览和验证命令。

## 独立部署与本地使用

独立 Node.js 版不需要 ChatGPT 登录、D1 或 R2，适合自己的电脑及阿里云 / Linux 服务器。
需要 Node.js 22.18 或更新版本，以及 pnpm 11.25.0。

```sh
git clone https://github.com/a279679426/couple-home.git
cd couple-home
pnpm install --frozen-lockfile
pnpm run build:node
node --test tests/home-domain.test.mjs
pnpm run start:node
```

打开 http://127.0.0.1:3000，首次页面设置自己的两位成员密码。成员一拥有管理员权限，创建后自动进入小屋设置。原有小屋不能再次初始化覆盖数据。

构建得到的 `dist-node/` 可单独部署，运行时不需要安装依赖。公网 HTTPS 首次创建需要部署者提供初始化码，具体见部署说明。

- [部署方式总览](deploy/README.md)
- [阿里云 / Linux 部署](deploy/node/部署说明.md)
- [Cloudflare 接入及 Workers 限制](deploy/cloudflare.md)
- [自己的电脑 + Cloudflare Tunnel](deploy/cloudflare-tunnel.md)
- [使用 AI 工具协助部署](deploy/AI工具部署指南.md)
- [本地使用与迁移](本地使用说明.md)
- [验证记录](deploy/node/验证结果.md)

默认 SQLite 数据库、照片和备份保存在 `dist-node/data/`、`dist-node/backups/`。正式服务器应配置独立的持久化路径并定期校验备份，不要将真实数据提交到仓库。

## 备份、恢复与安全

完整备份由管理员下载，包含记录、照片与宠物状态，不包含登录密码、会话或恢复码。备份可能包含未到期未来信和未揭晓问答，请私下保存。恢复前先下载当前备份；照片始终合并，版本变化时会阻止覆盖，避免另一台设备的新记录丢失。

网页导出会检查照片类型和 JPEG 文件头，导入时在上传之前检查所有照片的文件头与已有校验和；这不能保证发现每一种文件损坏。网页 JSON 导入上限为 1GB，超过该大小请使用服务器快照或部署平台提供的备份方案。

个人恢复码是备用钥匙，每次使用后轮换。新码支持小写、空格和分隔线输入；旧码仍可用，重新生成后旧码失效。原有密码不会被自动更改。密码使用随机盐与 PBKDF2-SHA256（600,000 次迭代），接口保留会话校验、来源限制与尝试次数限制。

仓库只包含源码及虚构测试数据，不包含真实回忆、照片、密码哈希、恢复码、会话或云资源配置。请勿提交环境变量、密钥、数据库导出及真实相册，也不要将这些数据贴进公开 Issue。

## 贡献与许可

欢迎提交 Issue 或 Pull Request，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。原创代码采用 [MIT License](LICENSE)；第三方依赖和 vendor 文件继续适用各自许可证，见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
