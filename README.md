# Flutter 全栈学习笔记

> 更新日期：2026-07-25。以 Flutter 3.44 / Dart 3.x 的概念为主；实际项目请以 `flutter --version` 和对应平台官方文档为准。

这套笔记按“语言 → UI → 工程化 → 平台发布”组织。不要只读：每章的检查点都应在自己的练习项目中完成。

## 学习地图

```text
Dart 基础 → Dart 高级 → Flutter 基础 → 组件 → Flutter 进阶
                                      ↓
                  Android / iOS / OpenHarmony / Web
                                      ↓
                            综合项目与发布检查
```

| 顺序 | 章节 | 学完能够做到 |
|---:|---|---|
| 0 | [路线与环境](00-学习路线与环境.md) | 安装、诊断工具链，建立学习节奏 |
| 0.5 | [官方快速开始逐步实操](13-官方快速开始逐步实操.md) | 按中文官方页面从 VS Code 安装到 F5、热重载、Inspector |
| 1 | [Dart 语言基础](01-Dart语言基础.md) | 写类型安全的 Dart 程序，掌握空安全、集合、函数和类 |
| 2 | [Dart 语言高级](02-Dart语言高级.md) | 掌握异步、泛型、模式匹配、扩展、并发与代码生成 |
| 3 | [Flutter 基础](03-Flutter基础.md) | 理解 Widget/Element/RenderObject，完成页面、状态与导航 |
| 4 | [Flutter 组件](04-Flutter组件.md) | 能正确选择布局、输入、滚动、Material/Cupertino 组件 |
| 4.1 | [Widget 组件百科](18-Widget组件百科.md) | 按组件家族逐个学习参数、约束、组合、状态和常见错误 |
| 4.2 | [布局、响应式与自适应](19-布局响应式与自适应.md) | 处理约束、断点、SafeArea、键盘、横竖屏和大字体 |
| 4.3 | [交互资源导航动画无障碍国际化](20-交互资源导航动画无障碍国际化.md) | 覆盖手势、资源、路由、动画、a11y 与 i18n |
| 5 | [Flutter 进阶](05-Flutter进阶.md) | 架构、状态管理、网络、缓存、测试、性能、国际化 |
| 6 | [Android 专题](06-Flutter开发Android.md) | 从零运行、签名、打 AAB/APK、上架、兼容、调用 Kotlin/Java |
| 7 | [iOS 专题](07-Flutter开发iOS.md) | 配置证书、真机、IPA/TestFlight/App Store、调用 Swift/ObjC |
| 8 | [鸿蒙专题](08-Flutter开发鸿蒙.md) | 识别社区工具链边界，构建 HAP、适配插件、调用 ArkTS |
| 9 | [Web 专题](09-Flutter开发Web.md) | 构建部署、路由、SEO/无障碍、浏览器兼容、JS 互操作 |
| 6.1 | [Android 原生开发](14-Android原生开发与Flutter互操作.md) | Kotlin/Java、Manifest、Service、原生 View、插件、Add-to-App |
| 7.1 | [iOS 原生开发](15-iOS原生开发与Flutter互操作.md) | Swift/ObjC、Info.plist、生命周期、原生 View、Pods、Add-to-App |
| 8.1 | [鸿蒙 ArkTS 原生开发](16-鸿蒙原生ArkTS与Flutter互操作.md) | ArkTS、Ability、module.json5、HAP、插件迁移与通道 |
| 9.1 | [Web 原生开发](17-Web原生JavaScript与Flutter互操作.md) | JS/TS、浏览器 API、DOM、Service Worker、CSP 与安全 |
| 21 | [官方文档全目录补全](21-官方文档全目录补全.md) | 按官方导航补齐数据后端、架构、插件、测试、性能、部署、工具和迁移 |
| 10 | [综合项目与检查表](10-综合项目与发布检查表.md) | 用一个项目串联开发、测试、CI 和多端发布 |
| 11 | [工具链与项目结构](12-工具与项目结构.md) | 认识模板、目录、pubspec、DevTools 和日常工作流 |
| 12 | [故障排查速查](11-故障排查速查.md) | 按证据定位常见安装、构建和运行问题 |

## 使用方式

1. 新建一个长期练习仓库，每章至少提交一次。
2. 命令默认在项目根目录运行；`<...>` 表示必须替换的值，不要原样输入。
3. 每次升级 Flutter 后执行 `flutter doctor -v`、完整测试、四端冒烟测试。
4. `android/`、`ios/`、`ohos/`、`web/` 是平台工程，不是“生成后永远不管”的目录。
5. 鸿蒙不是 Flutter 官方支持平台。生产前必须验证所选社区 SDK、Engine、DevEco Studio、API Level 与插件版本的组合。

## 常用命令速查

```bash
flutter --version
flutter doctor -v
flutter devices
flutter create --org com.example my_app
cd my_app
flutter pub get
flutter analyze
flutter test
flutter run
flutter clean
dart format .
```

## 版本管理原则

- 团队固定 Flutter 版本，推荐 FVM 或在 CI 中固定 SDK 版本。
- 提交 `pubspec.lock`（应用项目），库项目按团队策略处理。
- 升级时先阅读 breaking changes，再单独建分支执行 `flutter upgrade` / `flutter pub upgrade`。
- 不要用 `dependency_overrides` 长期掩盖依赖冲突。

## 权威资料

- [Flutter 官方文档](https://docs.flutter.dev/)
- [Dart 官方文档](https://dart.dev/language)
- [Flutter 支持平台说明](https://docs.flutter.dev/reference/supported-platforms)
- [Flutter 平台集成总览](https://docs.flutter.dev/platform-integration)
- [Android 构建与发布](https://docs.flutter.dev/deployment/android)
- [iOS 构建与发布](https://docs.flutter.dev/deployment/ios)
- [Web 构建与发布](https://docs.flutter.dev/deployment/web)
- [Flutter Platform Channels](https://docs.flutter.dev/platform-integration/platform-channels)
- [pub.dev 包仓库](https://pub.dev/)
- [OpenHarmony SIG Flutter 适配仓库](https://gitee.com/openharmony-sig/flutter_flutter)
- [CPF-Flutter 适配仓库](https://gitcode.com/CPF-Flutter/flutter_flutter)
