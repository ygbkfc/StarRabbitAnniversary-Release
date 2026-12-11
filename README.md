# StarRabbitAnniversary-Release（公开 · 只放发布物）

星兔纪念日的**公开更新库**。手机上的 App 通过读取本仓库的
[`version.json`](version.json)（原始地址
`https://raw.githubusercontent.com/ygbkfc/StarRabbitAnniversary-Release/main/version.json`）
来检测新版本，下载 APK 后调起系统安装器更新——不用每次手动下载安装。

**本仓库只放发布物，不放源码。** 源码在私有仓库
`ygbkfc/StarRabbitAnniversary`（`rebuild-from-zero` 开发分支），永远不
公开。

## 先建库（用户在 GitHub 上点几下）

连接器没有创建仓库的权限（`POST /user/repos` 返回 403），所以本仓库
目前只在本地准备好了骨架。请用户在 GitHub 网页上创建：

1. 打开 https://github.com/new ，Repository name 填
   `StarRabbitAnniversary-Release`，选 **Public**，不要勾选 Add a README
  （保持空库，后面直接推骨架）。
2. 点 Create repository。
3. 告诉 Muse 一声，Muse 会把本地骨架（`README.md` / `version.json` /
   `.gitignore`）推到这个公开库的 `main` 分支。
4. 在上传第一个正式版 APK 之前，**不要**在别处引用本仓库的
   `version.json`——当前占位内容不会让任何用户收到更新提示。

## 本仓库应有的内容

| 文件 | 说明 |
|---|---|
| `version.json` | 当前正式版信息：`versionCode` / `versionName` / `apkUrl` / `changelog` / `minVersionCode`。App 只在 `versionCode` 大于本地时才提示更新 |
| `README.md` | 本文件 |
| GitHub Release（`vX.Y.Z` 标签） | 每个正式版一个 Release，附件为该版 APK；`version.json` 里的 `apkUrl` 指向对应 Release 的附件地址 |

APK 不直接放进 git（`.gitignore` 已忽略 `*.apk`），只作为 Release 附件。

## 发布门禁（写死，不可绕过）

1. **开发版只推私有库** `StarRabbitAnniversary` 的 `rebuild-from-zero`
   分支，绝不写本仓库的 `version.json`、绝不发公开 Release。
2. 每次加新东西后，先在私有分支构建开发版，等用户自己在手机上检测、
   验收，**直到用户在聊天里明确说“没问题，允许正式版”**，才执行第 3 步。
3. 正式版发布（仅在第 2 步完成后）：
   - 把该版 APK 上传到本仓库的一个 GitHub Release，标签为 `v<versionName>`
    （例如 `v2.1.0`），Release 标题写版本号与更新内容；
   - 更新本仓库的 `version.json`：`versionCode` / `versionName` /
     `apkUrl`（指向刚建的 Release 附件）/ `changelog`；
   - 提交后 App 启动时静默检查到新版会弹出液态玻璃更新提示。

当前状态：`version.json` 指向 2.0.0（已验收版），但 2.0.0 的 APK 与
Release **尚未上传**（占位）。在上传完成前，App 不会提示任何更新。

## App 内更新流程

- 启动时静默检查一次；设置页有“检查更新”按钮可手动检查。
- 发现新版时弹出液态玻璃弹窗，显示版本号与更新内容。
- 点“立即更新”：用系统 DownloadManager 下载 APK 到缓存，下载完用
  FileProvider + `ACTION_VIEW` 调起系统安装器；首次更新需在系统设置里
  允许本 App“安装未知应用”（设置页有说明）。
- 下载/网络失败时只 Toast 提示，不弹窗报错、不白屏。
