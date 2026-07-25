# 15｜iOS 原生开发与 Flutter 互操作

[返回目录](README.md) · [iOS 平台基础](07-Flutter开发iOS.md)

## 1. iOS 工程结构与工具

打开 `ios/Runner.xcworkspace`。重要位置：`AppDelegate.swift`、`Runner/Info.plist`、`Runner.xcodeproj` 配置、Signing & Capabilities、Podfile。Xcode 负责编译 Swift/Objective-C、链接 Pods、签名、Archive 和上传；Flutter CLI 负责生成/驱动 Flutter 部分。

## 2. Swift MethodChannel

### Dart 侧

```dart
static const _channel = MethodChannel('com.acme.device/v1');

Future<String> deviceModel() async {
  try {
    return await _channel.invokeMethod<String>('deviceModel') ?? 'unknown';
  } on PlatformException catch (e, stack) {
    throw DeviceException(code: e.code, message: e.message, stackTrace: stack);
  }
}
```

### Swift 侧

```swift
import Flutter
import UIKit

@main
@objc class AppDelegate: FlutterAppDelegate {
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions options: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    guard let controller = window?.rootViewController as? FlutterViewController else {
      return false
    }
    let channel = FlutterMethodChannel(
      name: "com.acme.device/v1",
      binaryMessenger: controller.binaryMessenger
    )
    channel.setMethodCallHandler { call, result in
      switch call.method {
      case "deviceModel": result(UIDevice.current.model)
      default: result(FlutterMethodNotImplemented)
      }
    }
    return super.application(application, didFinishLaunchingWithOptions: options)
  }
}
```

真实项目不要强制把 rootViewController 转型后不检查；多 Engine、Add-to-App 或自定义导航时，应从 FlutterEngine 的 binaryMessenger 注册插件。耗时任务放后台队列，回调 `result` 时保证只调用一次。

## 3. Objective-C 互操作

Objective-C 使用 `FlutterMethodChannel`、`setMethodCallHandler` 和 `FlutterResult`，协议与 Swift 完全相同。需要 Swift/ObjC 混编时配置 Bridging Header，并把平台实现藏在插件类中；不要让 Dart 依赖 Objective-C 类型或 Xcode 内部类名。

## 4. Info.plist 与权限

相机、麦克风、定位、相册、蓝牙、日历等能力都要在 `Info.plist` 写用途说明，并在调用前解释场景。完整流程：Dart 请求 → iOS 弹系统授权 → 返回 granted/denied/restricted → Flutter 展示下一步。拒绝后不要循环弹窗；可提供设置页链接并处理用户返回。

每一项 capability 同时检查：Bundle ID、Signing & Capabilities、Entitlements、隐私用途文案、审核说明、真机行为。Simulator 的授权状态可重置，不等同于新用户。

## 5. iOS 生命周期、通知与深链接

AppDelegate/SceneDelegate 可能收到启动 URL、Universal Link、远程通知点击、后台刷新和 scene 激活。先在原生侧保存 pending intent，待 Flutter Engine/路由准备好后发送；发送成功后清除，使用唯一 ID 去重。不要在 `didFinishLaunching` 里假设 Flutter 页面已经完成构建。

### Universal Links

1. Xcode 添加 Associated Domains capability。
2. 添加 `applinks:example.com`。
3. 网站部署 `apple-app-site-association`，Bundle ID 与 team ID 正确。
4. 原生接收链接并转为 Dart 路由。
5. 真机从信息、邮件、Safari 测试，不要只复制到模拟器。

## 6. 原生 UIViewController 与 Platform Views

需要地图、相机预览、支付或既有 UIKit 页面时，可使用 Flutter Platform Views 或 Add-to-App。明确谁拥有 ViewController、返回栈和生命周期；避免 Flutter 和原生同时操作同一 navigation controller。Platform View 要实现 dispose、屏幕旋转、Safe Area、无障碍、手势冲突和内存释放。

## 7. CocoaPods 与原生依赖

```bash
flutter pub get
cd ios
pod install
pod outdated
cd ..
```

Pod 升级要锁定版本并检查最低 iOS、模拟器架构、隐私清单、静态/动态链接和许可证。不要直接修改 `Pods/` 目录；将变更写进 Podfile 或插件配置。

## 8. Swift 并发与通道线程

UIKit 必须在主线程；网络、文件、数据库和大 JSON 解析放后台。通道回调要回主线程更新 UI，并在任务取消时释放 continuation、delegate、NotificationCenter observer。原生异常映射成稳定错误码，不要把用户隐私写进 NSLog。

## 9. iOS 测试与发布

- Swift 单元测试：权限状态机、URL 解析、错误映射。
- XCTest/UI Test：冷启动、权限、深链接、推送点击、旋转。
- Flutter channel 测试：伪造平台响应，覆盖 `PlatformException`/插件缺失。
- TestFlight：真实证书、Release 优化、推送环境、订阅、审核账号。

保留 dSYM、Archive、构建号和依赖锁文件；崩溃上报必须能符号化。

