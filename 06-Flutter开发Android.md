# 06｜Flutter 开发 Android（重点）

[返回目录](README.md) · [上一章](05-Flutter进阶.md) · [下一章：iOS](07-Flutter开发iOS.md)

> Flutter 官方支持 Android。以下命令以当前 stable 模板为准，不要直接覆盖模板的 Gradle/Kotlin 版本；先读项目生成的文件和 Flutter migration guide。

## 1. 从零开始

### 1.1 工具

安装 Android Studio、Android SDK、Build-Tools、Platform Tools、模拟器；执行：

```bash
flutter config --enable-android
flutter doctor --android-licenses
flutter doctor -v
flutter devices
```

### 1.2 新建与运行

```bash
flutter create --org com.acme --platforms=android android_demo
cd android_demo
flutter run -d <device-id>
```

真机：USB 调试、OEM/驱动、授权弹窗；模拟器：开启硬件加速，必要时降低分辨率。`flutter devices` 的设备 ID 不要凭感觉猜，先复制实际输出。

### 1.3 Android 工程重点

| 文件 | 作用 |
|---|---|
| `android/app/build.gradle(.kts)` | namespace、applicationId、SDK、签名、构建类型 |
| `android/app/src/main/AndroidManifest.xml` | 权限、组件、intent-filter、meta-data |
| `android/app/src/main/kotlin/.../MainActivity.kt` | 宿主 Activity、通道注册 |
| `android/gradle/...` | Gradle wrapper/插件版本 |
| `pubspec.yaml` | Flutter 依赖、资源、版本 |

不要随意手改 `compileSdk`/AGP/Kotlin；某个插件要求升级时整体评估 Gradle wrapper、JDK、AGP、compileSdk。

## 2. 权限与系统能力

在 Manifest 声明权限只是第一步；危险权限还要运行时申请，并处理拒绝、永久拒绝、系统设置返回、Android 版本差异。相机、定位、通知、蓝牙、存储权限的模型随 API level 变化，优先使用成熟插件并阅读其 Android 实现。

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

应用链接：配置 intent-filter、数字资产链接域名和验证文件；不要只在 Flutter 内部测试 URL。

## 3. Debug/Profile/Release

```bash
flutter run --debug
flutter run --profile
flutter run --release
flutter build apk --debug
flutter build appbundle --release
flutter build apk --release
```

Profile 用于性能，Release 用于最终行为。不要用 Debug 包体、性能和签名结论代表发布包。

## 4. 签名与发布 AAB

### 4.1 创建上传密钥（示例）

```bash
keytool -genkey -v -keystore ~/upload-keystore.jks \
  -storetype JKS -keyalg RSA -keysize 2048 -validity 10000 -alias upload
```

Windows PowerShell 可使用 `$env:USERPROFILE\upload-keystore.jks`。备份密钥和密码；丢失上传密钥需走 Google Play 申诉/重置流程。

### 4.2 读取密钥

在 `android/key.properties`（不要提交）保存：

```properties
storePassword=<密码>
keyPassword=<密码>
keyAlias=upload
storeFile=<绝对或项目相对路径>
```

在 Gradle 的 `signingConfigs.release` 读取这些属性，将 `buildTypes.release.signingConfig` 指向 release。以当前模板生成的 Kotlin DSL/Groovy 语法为准；不要把密码写入源码。

### 4.3 构建与验收

```bash
flutter clean
flutter pub get
flutter build appbundle --release
# 产物通常位于 build/app/outputs/bundle/release/app-release.aab
```

上传 Play Console 内测轨道；测试升级、首次安装、回滚、深链接、通知、不同 ABI。AAB 由 Play 按设备生成 APK；需要线下分发时才构建 APK。

## 5. 版本与兼容

`pubspec.yaml` 的 `version: 1.2.3+45` 对应 versionName/versionCode。versionCode 必须递增。确认：minSdk、targetSdk、compileSdk、NDK、ABI（arm64-v8a 等）、Android 13 通知、Android 14/15 行为变化、边到边显示和预测返回手势。

按 API level 做真机矩阵；不要只测模拟器。插件支持矩阵要写入项目文档。

## 6. 原生 Kotlin/Java 互操作

Flutter → Kotlin：

```dart
const deviceChannel = MethodChannel('com.acme.device');
final int? battery = await deviceChannel.invokeMethod<int>('batteryLevel');
```

```kotlin
class MainActivity : FlutterActivity() {
  private val channelName = "com.acme.device"
  override fun configureFlutterEngine(engine: FlutterEngine) {
    super.configureFlutterEngine(engine)
    MethodChannel(engine.dartExecutor.binaryMessenger, channelName)
      .setMethodCallHandler { call, result ->
        when (call.method) {
          "batteryLevel" -> result.success(readBatteryLevel())
          else -> result.notImplemented()
        }
      }
  }
}
```

生产协议必须定义参数、返回、错误码、权限和主线程要求。多个插件/宿主逻辑建议封装成 federated plugin；强类型通道可使用 Pigeon。原生 View（地图、WebView）使用 Platform Views，但要评估混合合成性能、手势和纹理。

## 7. Android 生命周期与通知

处理 Activity 重建、后台/前台、进程被杀、旋转、深链接和通知点击。不要把一次性 intent 只读一次后丢失；在 Dart 和原生两侧设计去重 ID。后台任务受 Doze、后台启动、厂商电量策略限制，不要承诺“永久运行”。

## 8. 常见问题

- Gradle 下载失败：检查代理、Gradle/JDK/AGP 兼容，不要盲目删除缓存。
- `minSdk` 冲突：查插件声明，升级或选替代插件，再评估用户覆盖率。
- Release 崩溃：用 mapping/符号化，比较 debug 与 release 权限、R8、混淆和资源。
- 白屏：检查首屏异步、主题/splash、崩溃日志和 release 初始化异常。
- 包体过大：AAB、资源压缩、ABI 拆分、移除未用资源；用 `apkanalyzer` 定位。

## 9. Android 发布清单

- [ ] applicationId、图标、应用名、版本号已确认。
- [ ] Release keystore 不在仓库，CI 可读取。
- [ ] AAB 在内测轨道安装/升级/回滚成功。
- [ ] 权限拒绝、通知、深链接、后台恢复、系统返回已测。
- [ ] arm64 真机、低端设备、最新 API level 回归。

## 10. 深入操作：SDK、设备与构建变体

Android Studio → Settings → Languages & Frameworks → Android SDK：确认 SDK Location；在 SDK Platforms 安装项目要求的 API，在 SDK Tools 安装 Build-Tools、Platform-Tools、Command-line Tools。Device Manager 创建模拟器并启动后，再执行 `flutter devices`。

```bash
flutter run --flavor staging -t lib/main_staging.dart
flutter install -d <device-id>
adb devices
adb logcat | findstr flutter       # Windows
adb logcat | grep -i flutter       # macOS/Linux
```

应用版本 `1.2.3+45` 中，`1.2.3` 是用户可见 versionName，`45` 是必须递增的 versionCode。AAB 适合 Play 分发；线下 APK 可用：

```bash
flutter build apk --release --split-per-abi
```

用 Android Studio APK Analyzer 检查 ABI、重复资源和 native `.so`。如果只在 Release 崩溃，保留 mapping/符号文件，比较 R8、权限、环境变量和初始化顺序，不要只用 Debug 结论。

### Gradle 签名的安全边界

生成的模板可能是 Kotlin DSL，也可能是 Groovy；以本项目文件为准。`key.properties`、`.jks`、密码不能提交 Git。Play App Signing 的上传密钥和应用签名密钥不是同一概念；CI 应从密钥库注入，而不是在脚本中硬编码。

### Android 兼容矩阵

至少列出：minSdk、targetSdk、compileSdk、AGP、Gradle、JDK、NDK、arm64、Android 版本、插件版本。逐项验证 Android 13 通知、Android 14/15 行为变化、边到边显示、预测返回、后台限制、深链接和权限永久拒绝。
