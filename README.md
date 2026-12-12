# 双人订阅统计 skill（公开脱敏版）

一个双人订阅统计空间的完整模板：iOS 玻璃风淡色系 UI、双用户切换、永久买断、打包订阅、空间内编辑、价格变更记录、到期日历、GitHub 双向同步。

## 怎么用

把本仓库链接发给你的 Muse，让它读 `SKILL.md` 并按 `templates/source-package.md` 逐字复刻空间，再对照 `references/ui-spec.md` 的示例截图自查。昵称、用户标识、同步仓库在模板里是占位符（用户A/用户B、`usera/userb`、`your-github-username/your-data-repo`），复刻时换成自己的。

## 数据放哪

本仓库**不含任何真实订阅数据**。两人共用时，订阅数据放在一个**私有**仓库的 `data/subscriptions.json`，空间内点「同步」双向同步（令牌只存空间服务端、不回显）。公开仓库只放 skill 包（源码模板+规格截图），截图为虚构示例数据。

## 更新

- UI 更新：维护方更新本仓库后，对方 Muse 拉最新版按模板更新空间，再点「从 GitHub 更新」拉数据。
- 数据更新：空间内点「上传到 GitHub」/「从 GitHub 更新」即可。
