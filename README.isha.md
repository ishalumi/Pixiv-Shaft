# Shaft (ishalumi fork)

基于上游 **classic** 分支。当前同步基线：`4.9.15`（上游 classic `97762d3b`，2026-12-18）。

## 与上游的差异（本 fork 的私有改动）

1. **作者页暂停全局过滤**（`UserIllustFeedFragment` / `UserNovelFeedFragment` 及其按标签子页）
   - 画师本人作品页不再套用发现面的过滤（R-18 / 屏蔽 AI / 屏蔽标签 / 屏蔽画师 / 小说垃圾过滤）。
   - 用户主动点进作者页就该看到其作品；只保留 pixiv 侧「不可见作品」（isUnavailable）的短路。
2. **小说 AI 灌水 / 引流过滤**（`SpamNovelFilter` + 「其他条件 → 小说垃圾过滤」开关 + 可编辑额外词）
3. **CI / 签名**：`.github/workflows/gradle.yml` 用 fork 自己的 workflow（上游的只在 CeuiLiSA 仓库跑）。
4. `app_name` release 版本显示 `Shaft-Isha`，`versionName` 带 `-isha.N` 后缀。

> 旧的 fork 补丁（喜欢！数本地过滤、小说相关作品、小说直进正文、V3 关注按钮等）上游已实现，
> 同步后不再保留 fork 版本。

## 签名 / CI

Secrets: `SHAFT_KEYSTORE_BASE64` `SHAFT_KEYSTORE_PASSWORD` `SHAFT_KEY_ALIAS` `SHAFT_KEY_PASSWORD`

推 `master` → debug APK artifact；打 `v*-isha.*` tag → release APK。

本地 keystore: `/opt/pixiv-shaft-secrets/isha-shaft.jks`（不进 git）
