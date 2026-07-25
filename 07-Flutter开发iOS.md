# 07｜Flutter 开发 iOS（重点）

[返回目录](README.md) · [上一章：Android](06-Flutter开发Android.md) · [下一章：鸿蒙](08-Flutter开发鸿蒙.md)

> Flutter 官方支持 iOS，但只能在 macOS + Xcode 上编译、签名和发布。Windows/Linux 可开发共享 Dart 代码，却不能替代 Mac 发布机。

## 1. 从零开始

1. 安装 Xcode，首次启动完成组件与许可；选择正确的 Command Line Tools。
2. 安装 Flutter stable、CocoaPods（项目需要时）。
3. 插入 iPhone 或启动 Simulator：

```bash
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -runFirstLaunch
flutter doctor -v
flutter config --enable-ios
flutter devices
flutter create --org com.acme --platforms=ios ios_demo
cd ios_demo
flutter run -d <device-id>
```

真机需 Apple ID/开发者团队、信任设备、签名配置。Simulator 不能验证相机、推送、蓝牙等全部能力。

## 2. Xcode 工程要点

打开 `ios/Runner.xcworkspace`（有 Pods 时不要打开 `.xcodeproj`）。检查：

- Bundle Identifier：唯一且与 Apple Developer/App Store Connect 一致。
- Team、Signing & Capabilities、Deployment Target。
- `Info.plist` 的权限用途文案（相机、定位、相册、麦克风等）。
- AppIcon、Launch/启动画面、URL Types、Associated Domains、推送 capability。

改原生依赖后运行：

```bash
flutter pub get
cd ios
pod install
cd ..
```

## 3. Debug/Profile/Release

```bash
flutter run --debug
flutter run --profile
flutter run --release
flutter build ios --release       # 生成 Xcode 工程产物
flutter build ipa --release       # 生成 IPA
```

版本在 `pubspec.yaml`：`version: 1.2.3+45`，同步到 CFBundleShortVersionString/CFBundleVersion。Build number 每次上传递增。

## 4. 证书、签名、归档

推荐让 Xcode 管理签名，CI 使用 App Store Connect API Key/受控证书。步骤：

1. Apple Developer 注册 Bundle ID、证书、设备（开发阶段）。
2. App Store Connect 创建应用记录，Bundle ID 必须一致。
3. Xcode 选择 Team，先在真机运行，解决 provisioning。
4. `Product → Archive`，在 Organizer 校验并上传；或：

```bash
flutter build ipa --release
```

5. 上传后在 TestFlight 内测，验证权限、推送、深链接、订阅和崩溃。

不要把 `.p12`、`.mobileprovision`、`.p8` 私钥提交 Git；CI 将它们放密钥库并限制权限。证书失效、Bundle ID 不同、Profile capability 缺失是最常见失败原因。

## 5. 原生 Swift 通道

```dart
const channel = MethodChannel('com.acme.device');
final result = await channel.invokeMethod<int>('batteryLevel');
```

```swift
import Flutter
import UIKit

@main
@objc class AppDelegate: FlutterAppDelegate {
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    let controller = window?.rootViewController as! FlutterViewController
    let channel = FlutterMethodChannel(
      name: "com.acme.device", binaryMessenger: controller.binaryMessenger)
    channel.setMethodCallHandler { call, result in
      guard call.method == "batteryLevel" else { result(FlutterMethodNotImplemented); return }
      result(UIDevice.current.batteryLevel)
    }
    return super.application(application, didFinishLaunchingWithOptions: launchOptions)
  }
}
```

示例仅说明协议；真实代码需启用 batteryMonitoring、处理权限/不可用和 Double/Int 类型一致性。耗时原生任务切后台线程，回调回主线程更新 UI。复杂项目优先 Pigeon/federated plugin。

## 6. iOS 特有兼容点

- 安全区、刘海、动态岛、横竖屏、键盘和 Split View。
- App Transport Security（ATS）限制明文网络；生产使用 HTTPS 与合理例外。
- 相册/相机/定位权限文案必须解释用途；权限拒绝后的设置引导要可返回。
- Universal Links 需 Associated Domains + `apple-app-site-association`。
- 推送需 capability、APNs 环境、token 生命周期和通知点击路由。
- 后台执行受严格系统策略约束；不要把 Android 后台模型照搬。

## 7. App Store 发布

上传构建 → TestFlight 内测 → 元数据、隐私营养标签、截图、年龄分级 → 审核 → 分阶段发布。审核关注登录测试账号、权限用途、支付、内容和崩溃。每次发布保留可回滚版本与符号文件。

## 8. 常见问题

- CocoaPods 锁定/架构错误：检查 Ruby/CocoaPods、Podfile、Apple Silicon 模拟器设置；先按插件 README 处理。
- 真机无法安装：Bundle ID、Team、设备信任、Profile capability。
- Archive 与 Debug 行为不同：检查编译条件、环境变量、ATS、代码裁剪和初始化顺序。
- 键盘/安全区错位：使用 SafeArea、viewInsets、真机多尺寸回归，不用硬编码状态栏高度。

## 9. iOS 发布清单

- [ ] Mac/Xcode 与 Flutter 版本固定并记录。
- [ ] Bundle ID、Team、证书、Profile、capabilities 一致。
- [ ] IPA/TestFlight 真机完成登录、权限、推送、深链接、购买流程。
- [ ] 隐私文案、隐私标签、截图、崩溃符号文件准备好。

## 10. 深入操作：Simulator、Pods 与导出

Simulator 适合 UI，真机才是证书、推送、相机、蓝牙、定位、后台与性能的最终依据：

```bash
xcrun simctl list devices available
open -a Simulator
flutter devices
flutter run -d <ios-simulator-id>
```

有 Pods 时始终打开 `ios/Runner.xcworkspace`。原生依赖变化后：

```bash
flutter pub get
cd ios
pod install
cd ..
```

开发、Ad Hoc、App Store 的导出方式不同；本地优先用 Xcode Organizer Archive → Validate → Distribute，CI 再使用受控的 `ExportOptions.plist`。证书、Profile、Bundle ID、Team、Capabilities 必须同一套配置。

### 权限实施清单

每项相机、定位、相册、麦克风、通知能力都记录：Dart 调用、Info.plist 用途 key、系统版本差异、用户拒绝后的界面、设置页回跳、隐私政策说明。不要首次启动无上下文地请求全部权限；Simulator 的“允许”不代表真机和审核通过。
