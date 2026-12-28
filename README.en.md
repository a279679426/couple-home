# Couple Home

[简体中文](README.md) · **English** · [Project details](https://a279679426.github.io/en/couple-home.html)

## How do I self-host a shared anniversary calendar and photo journal?

Share a private timeline of anniversaries, photos, moods and letters to your future selves. Each partner can record a separate mood for the same day.

## Check the data model

Run the domain tests with Node.js 22.18+ before setting up accounts or a database.

```sh
node --test tests/home-domain.test.mjs
```

The suite contains ten tests. Inspect the backup merge case to see how it fills missing records while preserving newer shared data.

## Usage notes

10 data logic tests passed. The standalone build is incomplete.

The build expects `deploy/node/environment.example`, which is absent. Restore it, then run `pnpm install --frozen-lockfile`, `pnpm run build:node` and `pnpm run start:node`. Set both passwords at first launch and keep backups and photos private.

## Files and resources

[tests/home-domain.test.mjs](tests/home-domain.test.mjs) · [server/backup.mjs](server/backup.mjs) · [scripts/build-node.mjs](scripts/build-node.mjs) · [License](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Detailed guide (Chinese)](GUIDE.zh-CN.md)
