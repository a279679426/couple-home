# 情侣小屋

**简体中文** · [English](README.en.md) · [项目详情](https://a279679426.github.io/couple-home.html)

## 怎样自托管两个人共用的纪念日和相册？

两个人共用一个私密空间，记录纪念日、心情、照片和未来信。可以沿时间线回看，也可以分别记录同一天的心情。

## 验证数据规则

先用 Node.js 22.18+ 验证双人数据规则，无需创建账号或数据库。

```sh
node --test tests/home-domain.test.mjs
```

这组 10 项测试涵盖双人数据处理。查看备份合并用例，观察如何补回缺失记录并保留较新的共同数据。

## 使用说明

10 项数据逻辑测试通过。 独立构建缺少 deploy/node/environment.example。

部署脚本需要当前副本缺少的 `deploy/node/environment.example`。补齐后用 `pnpm install --frozen-lockfile`、`pnpm run build:node`、`pnpm run start:node` 启动。首次初始化时设置两位成员的密码，备份和相册独立保管。

## 相关文件

[tests/home-domain.test.mjs](tests/home-domain.test.mjs) · [server/backup.mjs](server/backup.mjs) · [scripts/build-node.mjs](scripts/build-node.mjs) · [许可证](LICENSE) · [第三方声明](THIRD_PARTY_NOTICES.md) · [详细使用说明](GUIDE.zh-CN.md)
