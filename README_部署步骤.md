# 民法心流翻卡刷记 · PWA 与安卓 APK 部署清单（v1.6）

把本压缩包里的**所有文件和文件夹**（包含隐藏目录 `.github/`）上传到你自己的一个 GitHub 仓库后，会自动完成两件事：

1. **生成在线 PWA 链接**（iPhone / 安卓 / 电脑都能“添加到主屏幕”离线秒开）
2. **云端自动编出安卓 `.apk` 安装包**（不需要在电脑安装 Android Studio）

## 操作步骤（约 3 分钟）

### 第一步：新建仓库并上传文件
1. 登录 [GitHub](https://github.com/)，点右上角 `+` → **New repository**，起名如 `minfa-flow`，勾选 **Public**（免费使用 GitHub Pages）。
2. 把解压后的**全部文件**上传到仓库根目录：
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/`（内含 3 个图标）
   - `package.json`
   - `capacitor.config.json`
   - `.github/workflows/pages-and-apk.yml`（⚠️ 网页上传时有时会漏掉 `.github` 隐藏文件夹，建议用 GitHub Desktop 或命令行推送，或在网页上点 **Add file → Create new file** 手动粘贴 `.github/workflows/pages-and-apk.yml`）。

### 第二步：开启 GitHub Pages（获取手机 PWA 链接）
1. 进入仓库 **Settings → Pages**。
2. **Source** 选择 **GitHub Actions**。
3. 切到仓库顶部 **Actions** 页签，等待 `发布 PWA 到 GitHub Pages` 变绿，就会显示你的专属网址（形如 `https://你的用户名.github.io/minfa-flow/`）。

### 第三步：手机安装为 App
- **iPhone（Safari）**：打开上述网址 → 点底部分享按钮 → **添加到主屏幕** → 桌面出现「民法刷记」图标，全屏无地址栏、离线可用。
- **安卓手机（PWA）**：用 Chrome / Edge 打开网址 → 菜单 → **安装应用 / 添加到主屏幕**。
- **安卓手机（真 `.apk` 安装包）**：在 GitHub 仓库顶部点 **Actions** → 点进最新一次变绿的运行记录 → 拉到底部 **Artifacts** → 下载 **`minfa-flow-android-apk`** → 解压后把 `app-debug.apk` 发到手机安装即可。

## 日常更新版本
以后我给你更新新版网页时，只需要替换仓库里的 **`index.html`**（并同步改一下 `sw.js` 第一行的缓存版本号），push 上去后 GitHub 会自动更新 PWA 和重编 APK。刷题进度保存在手机本机，**更新不会丢进度**（换手机请用右上角 `☁️` 同步口令或备份）。
