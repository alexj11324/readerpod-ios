# 在本地运行 ReaderPod

用 Xcode 打开 `ios/ReaderPod.xcodeproj`，选择 `ReaderPodApp` 和 iOS 18 或更高版本的模拟器。首次构建时，Xcode 会下载 Swift 包。项目已生成，只有修改 `ios/project.yml` 后才需要运行 `(cd ios && xcodegen generate)`。

## 测试本地阅读组件

`ReaderPodCore` 的测试使用仓库内的样本，不需要登录或连接 ReaderPod 服务。在仓库根目录运行以下命令。

```sh
swift test --package-path ios/Packages/ReaderPodCore --sanitize=thread
```

## 构建模拟器版本

本地构建脚本会将构建产物放在本仓库的 `DerivedData/` 下。项目和缓存所在的磁盘都需要至少 30 GiB 可用空间。

```sh
scripts/readerpod-xcodebuild.sh -scheme ReaderPodApp -configuration Debug \
  -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
```

## 连接开发服务

Debug 默认使用无效的示例地址，未配置登录、分析或订阅服务。要测试在线推荐和同步，请在 `ios/Config/Local.xcconfig` 中填写有权使用的开发 API 地址和匹配的 Clerk 客户端配置。以下地址仅展示 Xcode 的 URL 写法，需换成实际地址。

```xcconfig
API_BASE_URL = https:/$()/api.example.invalid/v1
CLERK_PUBLISHABLE_KEY =
```

如需验证分析或订阅功能，可在同一文件里设置 `POSTHOG_PROJECT_TOKEN` 或 `REVENUECAT_PUBLIC_API_KEY`。Git 会忽略本地配置。不要把服务端密钥放进客户端。
