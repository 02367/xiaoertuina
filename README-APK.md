# 小儿推拿 · Android APK 构建说明

这个工程把单文件版应用包进一个最小 Android WebView 壳：

- 完全离线，不申请联网权限
- 没有浏览器地址栏，打开就是应用
- 保留 `confirm / alert` 对话框、WebView 返回键、DOM Storage（错题本、最高分）
- 桌面图标、棕色状态栏、竖屏

**不需要在电脑上安装 Android Studio。** 把工程传到 GitHub，用免费的 GitHub Actions 云端编译，下载 APK 即可。

> 当前这台电脑没有 JDK / Android SDK，外网下载也被限制，所以无法在这里直接生成 APK；GitHub Actions 是无需本地环境的打包方式。

---

## 一、准备

- 一个 GitHub 账号（免费）
- 一台 Android 7.0 及以上手机
- 仓库建议设为 **Public**：公开仓库的 Actions 额度免费且充足，工程里没有任何密钥

---

## 二、六步生成 APK

### 1. 新建仓库

浏览器打开 <https://github.com/new>：

- Repository name 随便填，例如 `xiaoertuina`
- 选择 **Public**
- **不要**勾选 “Add a README file”
- 点 **Create repository**

### 2. 上传工程

把本文件夹里的**全部内容**上传到仓库根目录：

- 可以解压 `小儿推拿_Android_APK构建包.zip`，把里面的文件/文件夹拖到 GitHub 上传页
- 必须包含：`settings.gradle`、`build.gradle`、`gradle.properties`、`app/`、`.github/`
- **不要只上传压缩包**，GitHub 不会自动解压

### 3. 确认 Workflow 文件

打开仓库，确认存在：

```text
.github/workflows/build-apk.yml
```

如果网页上传时漏掉了 `.github`（隐藏目录），手动补：

1. 仓库页 **Add file → Create new file**
2. 文件名输入 `.github/workflows/build-apk.yml`（输入 `/` 会自动建目录）
3. 把仓库根目录 `build-apk.yml` 的内容整个粘贴进去
4. **Commit changes**

### 4. 运行编译

- 打开仓库顶部 **Actions**
- 左侧选择 **Build Android APK**
- 点右侧 **Run workflow → Run workflow**

上传文件时如果触发了 push，也会自动开始编译；两种方式任选。

### 5. 等待并下载

约 3～6 分钟，运行记录出现绿色对勾后：

1. 点进这次运行
2. 页面底部 **Artifacts**
3. 下载 **xiaoertuina-apk**
4. 解压下载的 zip，得到 `xiaoertuina.apk`

### 6. 安装到手机

把 `xiaoertuina.apk` 传到手机（微信文件传输、USB、网盘均可）：

1. 在手机文件管理器中点开 APK
2. 系统提示“未知来源”时，允许该来源安装
3. 安装完成后，桌面出现“小儿推拿”图标

> 这是使用固定个人测试签名的 debug 包，仅适合自己和同学侧载安装，不能直接上架应用商店。
>
> 工程内包含固定签名文件 `signing/xiaoertuina.p12`（别名 `xiaoertuina`，密码 `android`）。因此每次 GitHub Actions 构建的签名一致，**覆盖安装可以保留错题本和最高分**。这个私钥是公开的测试密钥，只用于自用；不要用于上架或正式分发。不要删除或随意替换该文件，否则旧版本无法覆盖安装。

---

## 三、以后怎么更新内容

应用内容来自：

```text
app/src/main/assets/index.html
```

更新步骤：

1. 用新的单文件版覆盖 `app/src/main/assets/index.html`
2. 提交（Commit）
3. GitHub Actions 会自动重新编译；也可以手动 Run workflow
4. 重新下载 APK 覆盖安装（签名一致，可直接覆盖，数据保留）

> 工作流会把 `versionCode` 自动设为 GitHub 构建序号，方便覆盖安装；不需要手动改版本号。

---

## 四、常见问题

**Actions 里看不到 Build Android APK？**

- 确认 `.github/workflows/build-apk.yml` 路径和文件名完全一致
- 仓库 **Settings → Actions → General**，确认 Actions 已启用
- YAML 对缩进敏感，直接使用工程里的文件，不要手改空格

**编译报 SDK license 错误？**

- 工作流已经执行 `yes | sdkmanager --licenses`；如果仍失败，点开日志看是哪一步，重新 Run workflow 一次

**编译报 Gradle / AGP 版本错误？**

- 工程固定 AGP `8.5.2` + Gradle `8.7` + JDK `17`，三者是配套版本
- 不要单独升级其中一个

**安装时提示“应用未安装 / 签名冲突”？**

- 手机上装过其他签名的同名包，先卸载旧版再装
- 卸载会清空旧版的本地数据（错题本、最高分）

**打开白屏？**

- 确认 `app/src/main/assets/index.html` 存在且不是空的
- 这个文件必须是单文件版 HTML，不能只放一个外链

**错题本数据会丢吗？**

- 正常升级/覆盖安装会保留
- 卸载重装、清除应用数据会丢失

---

## 五、为什么不用本地 Android Studio？

本地打包需要 JDK 17、Android SDK、Gradle 和网络下载依赖。当前电脑不具备这些环境，所以用 GitHub 的云端构建机完成同样的事情，你只需要一个 GitHub 仓库。

如果不想注册 GitHub，也可以先用 PWA 安装到桌面（见 `pwa/安装说明.md`），或部署后用 PWABuilder 在线生成 Android 包。

---

## 六、文件说明

| 文件 | 作用 |
| --- | --- |
| `settings.gradle` | 工程名与模块 |
| `build.gradle` | AGP 8.5.2 仓库与插件 |
| `gradle.properties` | 编码、内存、AndroidX 配置 |
| `app/build.gradle` | 包名、SDK 版本、Java 17 |
| `app/src/main/AndroidManifest.xml` | 入口 Activity、图标、主题，无联网权限 |
| `app/src/main/java/com/mingz/xtn/MainActivity.java` | WebView 壳、JS 对话框、返回键 |
| `app/src/main/assets/index.html` | 应用本体（单文件版） |
| `app/src/main/res/values/` | 应用名、主题、状态栏颜色 |
| `app/src/main/res/mipmap-*/` | 各密度桌面图标 |
| `signing/xiaoertuina.p12` | 固定个人测试签名（密码 `android`） |
| `.github/workflows/build-apk.yml` | 云端编译与 APK 上传 |
| `build-apk.yml` | 备用 workflow（网页手动创建时粘贴） |
