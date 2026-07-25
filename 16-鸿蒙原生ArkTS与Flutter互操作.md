# 16｜鸿蒙原生 ArkTS 与 Flutter 互操作

[返回目录](README.md) · [鸿蒙 Flutter 适配](08-Flutter开发鸿蒙.md)

> OpenHarmony Flutter 通常来自社区适配 SDK/Engine。ArkTS API、Engine 插件接口、DevEco 工程结构会随适配分支变化，本章讲稳定的工程方法；具体类名和构建命令必须以锁定仓库的 README/示例为准。

## 1. 何时使用 ArkTS

适合：OpenHarmony 专属系统 API、Stage 生命周期、权限/Ability、分布式能力、系统服务、既有 ArkUI 页面和市场要求的原生能力。普通跨端业务仍放 Dart。每个原生能力先设计 Dart 抽象接口，再实现 `ohos` 版本。

## 2. 工程结构概念

```text
ohos/
├─ AppScope/                 # 应用级资源与配置
├─ entry/src/main/
│  ├─ ets/                   # ArkTS Ability、页面、插件桥接
│  ├─ module.json5           # 模块、权限、Ability、入口
│  └─ resources/             # rawfile、media、profile
├─ build-profile.json5      # SDK、签名、构建配置
└─ hvigorfile.ts             # Hvigor 构建脚本
```

社区 Flutter 适配可能使用不同目录；以实际模板为准。不要把 Android Manifest、Gradle 或 Kotlin 类复制到 `ohos/`。

## 3. 权限与 Ability

鸿蒙权限通常要在 `module.json5` 声明，并在运行时按 API/Ability 模型请求。完整流程：声明 → 用户可理解的用途说明 → 请求 → granted/denied → 设置/降级 → 记录审计。不同 API Level 和设备形态可能有差异，必须真机验证。

Ability 生命周期可能先于 Flutter Engine 初始化，也可能在 Engine 销毁后继续收到事件。将系统事件放入有界 pending queue，Engine 准备后再转给 Dart；应用终止时清理监听和临时文件。

## 4. 通道协议

Dart 侧可以使用适配 SDK 支持的 `MethodChannel`/`EventChannel`；ArkTS 侧桥接 API 由分支提供。协议设计和 Android/iOS 相同：

```text
channel: com.acme.ohos.share/v1
method: shareText
args: { text: string }
success: { accepted: boolean }
errors: denied | unavailable | invalid_argument | system_error
```

不要根据 Android/Kotlin API 猜 ArkTS bridge；先复制适配仓库的 hello/plugin 示例，再替换业务逻辑。所有原生回调都要处理 Dart Engine 未连接、超时、重复事件和版本不兼容。

## 5. ArkUI/Flutter 混合页面

既有 ArkUI 应用嵌 Flutter 时先确定：谁负责导航、状态栏、安全区、返回键、主题、生命周期和内存。一个页面只保留一个状态源；不要让 ArkTS 和 Dart 各自缓存同一份登录态而没有同步协议。Flutter Platform View 也要验证触摸、滚动、字体和旋转。

## 6. HAP 构建与签名

1. DevEco 打开适配生成的 `ohos/` 工程。
2. 选择匹配的 OpenHarmony SDK/API 和设备。
3. 配置包名、模块权限、签名 profile、证书和分发配置。
4. 构建 Debug HAP，连接设备安装，使用 DevEco 日志/hilog 验证。
5. 构建 Release HAP，验证升级、权限、崩溃收集后再提交市场。

HAP 的签名和分发不等同 Android AAB。证书、profile、私钥不进 Git；CI 使用受限 secret，并记录 DevEco/SDK/Engine/适配分支。

## 7. 插件迁移

把现有 Flutter plugin 拆为平台接口和实现：Dart API → Android/iOS/Web/OHOS 实现。OHOS 实现逐项替换：文件路径、网络、媒体、通知、WebView、后台、权限、加密、设备信息。若插件没有 OHOS 实现，明确 `MissingPluginException` 的降级 UI，而不是返回假成功。

## 8. 调试与测试

同时收集 Flutter 日志、ArkTS 日志和 `hilog`；记录设备/API/Engine 提交号。测试冷启动、Ability 重建、后台恢复、权限拒绝、深链接、HAP 升级、断网、低内存和多窗口/折叠形态。社区 Engine 版本差异可能导致渲染、Platform View 和字体问题，必须 Profile 真机。

