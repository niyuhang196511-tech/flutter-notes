# 09｜Flutter 开发 Web（重点）

[返回目录](README.md) · [上一章：鸿蒙](08-Flutter开发鸿蒙.md) · [下一章：综合项目](10-综合项目与发布检查表.md)

> Flutter Web 适合应用型、交互型体验；需要极强 SEO、首屏 HTML 内容或复杂文档站时，应评估传统 Web 框架或 Flutter 与静态内容混合。

## 1. 从零开始

```bash
flutter config --enable-web
flutter devices
flutter create --org com.acme --platforms=web web_demo
cd web_demo
flutter run -d chrome
```

Edge/Chrome 开发者工具检查 Console、Network、Application、性能和无障碍树。Safari/Firefox 必须单独回归，不能只测 Chrome。

## 2. 构建发布

```bash
flutter build web
```

产物在 `build/web`，部署整个目录。当前官方文档也提供 WebAssembly 相关构建入口：

```bash
flutter build web --wasm
```

Wasm 仍需检查依赖和浏览器兼容；不支持/不适合 Wasm 的插件要保留 JavaScript 构建路径。不要仅凭“构建成功”判断所有浏览器都可用。

## 3. 本地验证静态产物

```bash
cd build/web
python3 -m http.server 8080
```

访问 `http://localhost:8080`，验证资源相对路径、刷新深链接、缓存头和压缩。不要用 `file://` 判断发布行为。

## 4. 部署到 Firebase（示例）

```bash
npm install -g firebase-tools
firebase login
firebase init hosting
# public directory 选择 build/web；SPA rewrite 按向导选择
flutter build web --release
firebase deploy
```

其他静态托管（Nginx、对象存储/CDN、GitHub Pages、Cloudflare）都要配置 SPA fallback：未知路径返回 `index.html`，但静态资源 404 不能被错误重写成 HTML。

## 5. base href、路由与深链接

根路径部署默认 `<base href="/">`。部署到子目录时：

```bash
flutter build web --base-href /my-app/
```

路由要处理浏览器前进/后退、直接刷新、404、查询参数、登录回跳、页面标题。服务端必须把应用路由 fallback 到 `index.html`。静态资源、manifest、favicon 的路径要与 base href 一起验证。

## 6. 浏览器兼容差异

- Safari 的存储、自动播放、WebGL/WebAssembly 和权限策略与 Chromium 不同。
- Web 不具备移动端所有原生 API；插件的 Web 实现可能是空实现或能力降级。
- CORS 是服务端响应头问题，不是 Flutter 客户端简单“关闭检查”能解决的。
- HTTPS、Service Worker、Push、剪贴板和摄像头通常要求安全上下文。

## 7. JS 互操作

优先使用有 Web 实现的插件。需要自定义 JS 时，使用 `dart:js_interop`/适配 SDK 推荐方式，并把浏览器 API 封装在平台接口后：

```dart
abstract interface class ClipboardService {
  Future<void> write(String text);
}
```

实现侧处理浏览器拒绝、权限、异步 Promise、类型转换和 SSR/非浏览器测试替身。不要在业务层到处写 `kIsWeb`。

## 8. PWA 与资源

检查 `web/manifest.json`、图标、主题色、Service Worker 策略和离线缓存。缓存策略要考虑版本更新：旧 JS 与新 `index.html` 混合会导致白屏。大图片、字体和初始 bundle 分析后再拆分/懒加载。

## 9. SEO、性能、无障碍

Flutter Canvas/渲染树不等同传统 HTML 文档。SEO 关键页面可使用预渲染/静态内容或选择 HTML 技术栈。性能重点是首屏、字体、图片、网络、长列表和布局抖动；用 Lighthouse 与 DevTools 验证。键盘焦点、语义、缩放和读屏必须测试。

## 10. Web 发布清单

- [ ] Chrome/Edge/Safari/Firefox 核心流程通过。
- [ ] 根路径与子路径部署都能刷新深链接。
- [ ] HTTPS、CORS、缓存、压缩、Service Worker 策略明确。
- [ ] 插件逐项确认有 Web 实现/降级行为。
- [ ] `flutter build web --release` 与必要的 `--wasm` 均做兼容验证。

## 11. 深入操作：托管、缓存与路由

VS Code 路径是 `Flutter: Select Device` → `Chrome` → `F5`；设备列表没有 Chrome 时执行 `flutter config --enable-web` 并重启 VS Code。

Nginx 单页应用的核心思路：

```nginx
location / { try_files $uri $uri/ /index.html; }
location /assets/ {
  try_files $uri =404;
  add_header Cache-Control "public, max-age=31536000, immutable";
}
```

`index.html` 不应长期不可更新缓存；带 hash 的静态资源才适合长期缓存。子目录部署要同步：

```bash
flutter build web --base-href /my-app/
```

发布后刷新 404，依次检查 SPA fallback、base href、资源路径和 CDN MIME type。白屏时打开 Console，确认 `index.html`、`flutter.js`、chunk 是否来自同一版本；必要时注销旧 Service Worker 和清理 CDN 缓存。不要把带敏感信息的 API 响应放进 Service Worker 长期缓存。

浏览器能力（剪贴板、通知、摄像头、分享、文件选择）都可能被拒绝或不可用；业务代码应通过平台接口提供降级，不要到处散落 `kIsWeb`。Safari/Firefox、键盘焦点、大字体、窗口缩放和鼠标 hover 必须单独回归。
