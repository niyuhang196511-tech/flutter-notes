# 05｜Flutter 进阶

[返回目录](README.md) · [下一章：Android](06-Flutter开发Android.md)

## 1. 推荐分层

```text
presentation/  页面、Widget、状态协调
domain/        实体、用例、仓储接口（可选，按复杂度）
data/          API、数据库、DTO、仓储实现
core/          日志、错误、主题、路由、通用设施
```

依赖指向稳定的业务抽象。小项目不要机械堆层；当测试替换、多人协作或多数据源确有价值时再抽象。

## 2. 状态管理决策

- 组件内部瞬时状态：`setState` / `ValueNotifier`。
- 少量祖先共享：`InheritedWidget`/`ChangeNotifier`。
- 中大型项目：选择团队熟悉且可测试的 Riverpod、Bloc 等之一。
- 不要混用多个全局方案；业务状态不可直接依赖 BuildContext。

页面状态建议穷尽建模：idle/loading/data(empty)/error/refreshing，而不是多个互相矛盾的 bool。

## 3. 网络层

流程：构造请求 → 超时/取消 → 状态码判断 → DTO 校验 → 映射领域模型 → 统一错误。必须考虑认证刷新并发、幂等重试、分页去重、离线、日志脱敏和证书策略。

```dart
abstract interface class ArticleRepository {
  Future<Result<List<Article>>> list({String? cursor});
}
```

只对可安全重试且符合策略的请求指数退避；不要自动重试支付或非幂等写请求。

## 4. 本地存储

| 数据 | 方案思路 |
|---|---|
| 少量偏好 | 平台偏好存储 |
| Token/密钥 | Keychain/Keystore 等安全存储插件 |
| 结构化离线数据 | SQLite/成熟数据库方案 |
| 文件/图片 | app documents/cache 目录 |

设计 schema version 与迁移；敏感数据加密但密钥不能硬编码；退出登录清理身份数据。

## 5. 路由与深链接

为每条外部 URL 定义解析、鉴权、无效参数、登录后恢复和 404。Android App Links、iOS Universal Links、Web History 路由均需域名侧配置，Flutter 内部路由只是其中一层。

## 6. 国际化

```yaml
flutter:
  generate: true
```

使用 ARB/生成的本地化类；不要拼接可翻译句子；处理复数、日期、数字、货币、RTL、文本膨胀。切换语言后测试布局与原生权限文案。

## 7. 测试金字塔

```bash
flutter test                         # 单元 + Widget
flutter test integration_test       # 集成测试（需目标设备）
flutter test --coverage
```

- 单元：用例、解析、状态机。
- Widget：布局、交互、语义、错误状态。
- 集成：登录、支付前流程、离线恢复、深链接。
- Golden：视觉回归，但需固定字体、平台与尺寸。

依赖时间、随机数、存储、网络均注入，保证可控。

## 8. 性能

用 Profile/Release 测真机。检查：首帧、慢帧、CPU、内存、图片解码、shader、列表构建、网络瀑布。

- `const` 能表达不变就用，但不是万能优化。
- 大列表用 builder；缩小监听/重建范围。
- CPU 重任务移 isolate；避免 build 中解析 JSON。
- 图片按目标尺寸解码并缓存；谨防无限图片缓存。
- `RepaintBoundary` 只有测量证明有用才加。

## 9. 插件选择与维护

检查最近发布、issue、许可证、各平台实现、最低系统版本、Web/鸿蒙支持和维护者。把第三方插件包装在自有接口后，便于替换与测试。插件升级必须做目标平台真机回归。

## 10. Platform Channel

```dart
const channel = MethodChannel('com.example.device/info');
final level = await channel.invokeMethod<int>('batteryLevel');
```

通道名要带反向域名；参数只传 codec 支持类型；定义方法、参数、返回、错误码、线程与版本协议。事件流用 `EventChannel`；大吞吐或强类型接口考虑 Pigeon；C ABI 用 FFI。

## 11. Add-to-App

既有原生应用可嵌 Flutter module。生产要决定 Engine 预热/复用、路由边界、原生与 Flutter 导航栈、插件注册、内存、包体、版本升级与崩溃归属。先做单页面 PoC 再扩大。

## 12. 安全

- 客户端无法保守秘密，API secret 不应写入包。
- 日志、崩溃、分析事件必须脱敏并取得必要同意。
- 校验服务端证书与响应；敏感业务由服务端授权。
- Web 注意 XSS/CSP/CORS；移动端注意导出组件、URL scheme、备份和截图策略。

## 13. CI 基线

每次合并运行 format check、analyze、test、代码生成一致性；主分支产出签名外的可验证包。签名密钥放 CI secret/专用密钥系统，禁止进 Git。为 Android/iOS/Web/OpenHarmony 分开矩阵并锁定工具链。

