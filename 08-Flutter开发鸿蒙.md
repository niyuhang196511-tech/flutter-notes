# 08｜Flutter 开发鸿蒙 / OpenHarmony（重点）

[返回目录](README.md) · [上一章：iOS](07-Flutter开发iOS.md) · [下一章：Web](09-Flutter开发Web.md)

> 重要边界：截至本笔记日期，Flutter 官方“支持平台”文档列出 Android、iOS、Web 等平台，并不把 OpenHarmony 当作与它们同等的官方 Flutter 目标。鸿蒙 Flutter 通常使用 OpenHarmony SIG 或 CPF-Flutter 的适配 SDK/Engine。它们有独立分支、补丁和插件生态，不能直接把官方 Flutter SDK 的 `flutter build` 结论照搬到鸿蒙生产环境。

## 1. 选择路线与锁版本

常见路线：

1. **OpenHarmony SIG Flutter 适配仓库**：见 [Gitee 仓库](https://gitee.com/openharmony-sig/flutter_flutter)。
2. **CPF-Flutter 适配仓库**：见 [GitCode 仓库](https://gitcode.com/CPF-Flutter/flutter_flutter)，页面说明包含 OpenHarmony 适配分支；不同分支对应不同 Flutter 版本。
3. 纯 ArkUI/ArkTS 项目嵌入 Flutter：适合既有鸿蒙宿主与渐进迁移，需看对应 add-to-app 示例与工程约束。

开始前记录一张兼容矩阵：

| 项目 | 必须锁定 |
|---|---|
| Flutter-ohos SDK/Engine | 仓库、分支、提交/tag |
| Dart | SDK 内置版本 |
| DevEco Studio | 版本与 Node/Java 要求 |
| OpenHarmony SDK/API | API Level、设备/模拟器版本 |
| NDK/clang | 适配仓库要求 |
| 插件 | 是否有 `ohos` 实现、对应分支 |

不要在未确认矩阵时执行全局 `flutter upgrade`。升级先复制项目、跑官方/社区示例、编译最小壳，再升级业务。

## 2. 环境准备

1. 安装 DevEco Studio 与 OpenHarmony SDK/模拟器，完成 SDK license。
2. 按适配仓库 README 安装其 Flutter SDK（通常是独立目录，不要覆盖官方 SDK）。
3. 将该 SDK 的 `bin` 放在当前终端 PATH 前面，确认：

```bash
flutter --version
flutter doctor -v
flutter devices
```

4. 连接 OpenHarmony 真机/模拟器，确认 `hdc` 设备可见；授权、开发者模式和签名按 DevEco 文档设置。

> 具体命令和项目目录会随适配分支变化，遇到 `ohos` 目录生成、Engine 下载或工具找不到时，优先以所选仓库该分支 README 为准。

## 3. 创建与运行最小项目

在支持 ohos 的 SDK 中执行（命令名可能是仓库提供的 Flutter wrapper）：

```bash
flutter create --org com.acme --platforms=ohos harmony_demo
cd harmony_demo
flutter pub get
flutter devices
flutter run -d <ohos-device-id>
```

若模板没有 `ohos/`：不要手工复制 Android 目录；切换到仓库要求的适配分支，或按其“新建项目/迁移项目”章节生成。先运行官方/社区 hello world，再迁移业务。

## 4. DevEco 与 HAP

鸿蒙宿主工程通常有 ArkTS/Stage 模型、`module.json5`、签名配置和 HAP/HSP 产物。概念流程：

1. 在 DevEco 打开适配生成的 `ohos/` 工程，配置 SDK/API 与签名。
2. 解决 ohos 模块依赖、资源、权限、包名和设备 profile。
3. 通过 DevEco/命令行编译 HAP，连接设备安装并查看 hilog。
4. Release 使用签名 profile 生成可发布 HAP，按鸿蒙应用市场流程上传。

不要把 Android 的 AAB、Gradle 签名、Manifest 权限直接当作 HAP 流程。鸿蒙发布签名、module.json5 权限、分发证书和市场要求完全独立。

## 5. 插件兼容策略

Flutter 插件可能只有 Android/iOS 实现。逐项检查：

- `pubspec.yaml` 是否声明 `ohos` platform。
- 原生实现是否在仓库 ohos 分支/目录。
- 权限、后台、文件路径、通知、WebView 是否符合 OpenHarmony API。
- 是否有真机/模拟器测试，而非仅能编译。

缺少实现时三种选择：找已有 ohos fork；自己维护 federated plugin；把能力留在 ArkTS 宿主，通过 Platform Channel 暴露最小协议。不要用 Android Kotlin 代码硬套。

## 6. Flutter ↔ ArkTS 原生通道

Dart 侧仍可按适配 SDK 支持的 `MethodChannel`/`EventChannel` 使用：

```dart
const channel = MethodChannel('com.acme.ohos.device');
final value = await channel.invokeMethod<String>('deviceModel');
```

ArkTS 侧接口注册方式由适配 Engine/插件模板决定，常见是 Flutter Engine 提供的 binary messenger + ArkTS bridge。务必使用该分支示例，不要从 Android/Kotlin 代码猜 API。通道协议应定义：方法名、参数 JSON/Codec 类型、成功值、错误码、权限、线程、版本和超时。

## 7. 兼容与性能

- 屏幕、字体、SafeArea、返回手势、权限弹窗按 OpenHarmony 真机重新设计。
- 资源路径、沙箱目录、文件 URI、相册/媒体 API 不等同 Android。
- 检查 arm64、模拟器架构、动态库打包与 native plugin ABI。
- 大量 Platform View、WebView、地图和动画必须 profile 真机；社区 Engine 版本差异可能影响渲染。
- 记录 Engine/SDK 提交号，崩溃同时收集 Flutter 日志与 `hilog`。

## 8. 发布前 PoC 门槛

在承诺鸿蒙支持前，用最小 PoC 验证：启动、路由、网络、图片、文件、权限、推送/通知、深链接、后台恢复、原生通道、签名 HAP、升级安装。任一关键插件无实现，就在产品矩阵中标注“不支持/需替代”。

## 9. 鸿蒙清单

- [ ] 记录适配仓库、分支、提交、DevEco/API/NDK 版本。
- [ ] Flutter SDK 与官方 SDK 分目录，CI 使用固定路径。
- [ ] 关键插件逐项验证 ohos 实现和真机行为。
- [ ] HAP 签名、权限、包名、市场分发流程已跑通。
- [ ] 原生通道有协议、超时、错误码和 ArkTS/Flutter 双端测试。

