# 14｜Android 原生开发与 Flutter 互操作

[返回目录](README.md) · [Android 平台基础](06-Flutter开发Android.md)

本章的目标不是只会调用一个 `batteryLevel`，而是能判断什么时候使用 Kotlin/Java、如何组织插件、如何处理 Android 生命周期、权限、后台任务和原生 View。

## 1. Android 工程结构

```text
android/
├─ app/
│  ├─ build.gradle(.kts)       # applicationId、SDK、签名、构建类型
│  └─ src/main/
│     ├─ AndroidManifest.xml    # 权限、Activity、Service、intent-filter
│     ├─ kotlin/.../MainActivity.kt
│     └─ res/                   # 原生 XML、图标、values
├─ build.gradle(.kts)           # 根项目插件管理
├─ gradle.properties
└─ gradle/wrapper/              # Gradle wrapper
```

共享 UI 和业务尽量留在 `lib/`；只有 Android SDK、厂商 SDK、后台服务、特殊 View 或性能关键代码才下沉到 `android/`。下沉后必须为其他平台定义替代行为或明确不支持。

## 2. 选择互操作方式

| 场景 | 方式 | 说明 |
|---|---|---|
| 一次性方法调用 | `MethodChannel` | 简单、动态、协议需自己维护 |
| 连续事件 | `EventChannel` | 传感器、位置、连接状态；必须取消监听 |
| 高吞吐二进制 | FFI / 自定义 codec | 处理 ABI、内存所有权和线程 |
| 类型很多、多人维护 | Pigeon | 生成 Dart/Kotlin/Swift 类型接口 |
| 嵌入地图/WebView/播放器 | Platform Views | 评估混合合成、手势和性能 |
| 既有原生 App | Add-to-App | Flutter 作为一个页面/模块嵌入 |

不要为了“原生”而把普通业务搬出 Dart；优先插件，只有平台能力不存在或性能/合规确有要求才写原生。

## 3. MethodChannel 完整协议

### Dart 侧

```dart
class AndroidDeviceApi {
  static const _channel = MethodChannel('com.acme.device/v1');

  Future<int> batteryLevel() async {
    try {
      final value = await _channel.invokeMethod<int>('batteryLevel');
      if (value == null || value < 0 || value > 100) {
        throw const FormatException('invalid battery level');
      }
      return value;
    } on PlatformException catch (e, stack) {
      throw DeviceException(code: e.code, message: e.message, stackTrace: stack);
    } on MissingPluginException {
      throw const DeviceException(code: 'unavailable');
    }
  }
}
```

### Kotlin 侧（FlutterActivity）

```kotlin
class MainActivity : FlutterActivity() {
  private val channelName = "com.acme.device/v1"

  override fun configureFlutterEngine(engine: FlutterEngine) {
    super.configureFlutterEngine(engine)
    MethodChannel(engine.dartExecutor.binaryMessenger, channelName)
      .setMethodCallHandler { call, result ->
        when (call.method) {
          "batteryLevel" -> {
            // 不要在主线程做慢 I/O；这里只是轻量读取示例。
            result.success(readBatteryLevel())
          }
          else -> result.notImplemented()
        }
      }
  }
}
```

协议应写成文档：通道名、方法名、参数类型、返回类型、错误码、权限、线程、超时、版本兼容。`result.success/error/notImplemented` 三条路径都要测试；不要在 native 异常时让 Dart Future 永久等待。

## 4. Java 写法与插件化

Java 项目使用同样的 `MethodChannel` API：在 `configureFlutterEngine` 中创建通道，调用 `call.argument("key")` 读取参数，并通过 `result.error("CODE", "message", details)` 返回结构化错误。不要把业务代码全部放进 Activity；新建 `DevicePlugin : FlutterPlugin`，在 `onAttachedToEngine` 注册通道，在 `onDetachedFromEngine` 清理引用。

插件目录建议：

```text
my_device_plugin/
├─ lib/my_device_plugin.dart
├─ android/src/main/kotlin/.../MyDevicePlugin.kt
├─ ios/Classes/...
├─ web/...
└─ pubspec.yaml
```

插件要声明 Android 最低版本、权限、Gradle/AGP 要求和平台支持矩阵。应用只依赖 Dart API，不直接依赖插件内部 Activity。

## 5. Android 权限的完整流程

1. 在 `AndroidManifest.xml` 声明权限。
2. 解释用途后请求运行时权限。
3. 处理 granted、denied、`shouldShowRequestPermissionRationale`、永久拒绝。
4. 永久拒绝时提供打开系统设置的入口。
5. 在 Android API 版本矩阵中验证权限变化（通知、蓝牙、定位、媒体/存储）。
6. 在 Flutter `dispose` 取消权限相关监听。

原生插件不要偷偷申请权限；Dart API 应明确返回“不可用/被拒绝/暂时失败”，而不是返回空数据掩盖原因。

## 6. Activity、进程和配置变化

Flutter 页面可能经历 Activity 重建、后台/前台、进程被系统杀死、深链接和通知点击。不要把 Activity 字段当永久状态；把需要恢复的数据交给 Flutter 状态恢复或持久化层。原生回调通过通道发送前，确认 Engine 仍连接；Engine 销毁时注销 listener。

Android 侧需要处理：

- `onNewIntent`：将深链接/通知点击转成 Dart 事件，并用 ID 去重。
- `onSaveInstanceState`：只保存轻量恢复信息，不能依赖进程一定存活。
- `onPause/onStop`：暂停相机、传感器、播放器或高耗电任务。
- `onDestroy`：取消 coroutine、BroadcastReceiver、LocationListener、Channel handler。

## 7. 原生 Service、WorkManager 与后台

后台同步优先使用 WorkManager，并把任务结果写入持久化存储，Flutter 下一次启动读取；不要期待 Dart isolate 在应用被杀后继续运行。前台服务需要通知、用户可见和合规权限。原生 Service 与 Flutter 的连接可能断开，必须设计“无 Dart 连接也能安全完成”的任务协议。

## 8. 原生 Android View

地图、WebView、广告、播放器等可使用 Platform Views。选择 AndroidView/Hybrid Composition 前评估：

- 滚动和手势是否与 Flutter 冲突。
- 纹理/混合合成在低端设备的帧率。
- View 创建、复用、销毁和 Activity 重建。
- 原生 View 的可访问性和状态同步。

如果只是绘制图表或自定义 UI，优先 Flutter `CustomPainter`，避免 Platform View 的额外合成成本。

## 9. 原生测试与调试

- Kotlin/Java 单测：协议解析、权限状态机、错误码。
- Android instrumented test：Manifest、Activity、Service、真实 SDK。
- Flutter channel test：用 `TestDefaultBinaryMessengerBinding` 注入假响应。
- 真机：`adb logcat`、Android Studio Profiler、Release/Profile 包。

检查 R8/ProGuard、反射类、厂商 SDK、ABI 和网络安全配置；Debug 能运行不代表 Release 能运行。

## 10. Android Add-to-App

既有原生 App 引入 Flutter module 时，先决定 Engine 复用、路由入口、返回栈、Plugin 注册、主题/字体、内存预算和升级策略。建议先嵌入一个只读页面，再加入通道和登录态；不要一开始同时迁移导航、推送和支付。

