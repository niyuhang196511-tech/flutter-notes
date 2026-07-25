# 17｜Web 原生 JavaScript/TypeScript 与 Flutter 互操作

[返回目录](README.md) · [Web 平台基础](09-Flutter开发Web.md)

## 1. 选择浏览器原生能力的边界

优先使用成熟 Flutter Web 插件；只有插件不存在、需要既有 JS SDK、支付/地图/分析脚本或浏览器特有 API 时才写 JS/TS。业务层依赖 Dart 接口，不要在页面到处调用 `dart:js_interop`。

## 2. JS 互操作基本原则

使用当前 Dart 版本推荐的 `dart:js_interop` API 和 `@JS` 声明；不要把旧版 `dart:js` 示例原样复制到新项目。封装以下问题：Promise 异步、undefined/null、浏览器类型、用户手势要求、权限拒绝、跨域和 API 不存在。

```dart
abstract interface class BrowserShare {
  Future<bool> share({required String title, required String url});
}
```

实现层检测 `navigator.share` 是否存在；不支持时回退复制链接或下载文件。测试时提供 Fake，不让单元测试依赖真实浏览器窗口。

## 3. 自定义 JS SDK 接入流程

1. 明确 JS SDK 的加载方式、版本、许可证和 CSP 要求。
2. 放置脚本：`web/index.html` 或打包器/插件方案，避免重复加载。
3. 定义最小 Dart facade：初始化、调用、结果、错误和 dispose。
4. 将 JS 异常/Promise reject 转为稳定 Dart 错误码。
5. 在 Chrome、Safari、Firefox 和无权限环境测试。
6. 检查 CSP、CORS、第三方 Cookie、弹窗阻止和移动浏览器差异。

## 4. index.html 与 DOM

Flutter Web 的渲染区域与普通 HTML DOM 不完全等价。需要文件选择、支付 iframe、广告或外部登录时，使用明确的 `HtmlElementView`/平台视图方案，并处理尺寸、焦点、销毁、CSP、跨域和无障碍。不要用 DOM 覆盖层解决所有布局问题，否则会产生滚动和命中测试冲突。

## 5. Service Worker、缓存和安全

Service Worker 缓存版本必须跟 `index.html`/JS 版本同步；发布时避免旧资源与新入口混合。不要缓存 token、个人资料或 API 响应；使用 HTTPS、合理 CSP、严格 CORS，第三方脚本采用固定版本和 SRI（若部署链路支持）。

## 6. Web 原生测试

- Dart 单测：浏览器能力 facade 的 Fake。
- Widget 测试：不依赖真实 DOM 的 loading/error/fallback。
- 浏览器 E2E：深链接刷新、键盘焦点、权限、剪贴板、上传下载。
- 发布验证：静态服务器、压缩、MIME、base href、Service Worker、CDN 缓存。

