# 04｜Flutter 组件

[返回目录](README.md) · [下一章：进阶](05-Flutter进阶.md)

## 1. 组件选择表

| 需求 | 首选 | 常见陷阱 |
|---|---|---|
| 单子布局 | `Padding/Align/Center/SizedBox` | 用 `Container` 堆所有能力 |
| 线性布局 | `Row/Column/Flex` | 文本未放 `Expanded` 导致溢出 |
| 层叠 | `Stack/Positioned` | 用绝对位置实现普通页面 |
| 可滚动列表 | `ListView.builder` | 一次性创建全部子项 |
| 多类滚动区域 | `CustomScrollView + Sliver*` | 嵌套多个滚动容器 |
| 网格 | `GridView` / `SliverGrid` | 固定列数不响应宽度 |
| 简单切页 | `PageView` | controller 未释放 |
| 弹层 | `showDialog/showModalBottomSheet` | 忽略安全区、键盘和返回 |

## 2. 布局组件

```dart
LayoutBuilder(builder: (context, constraints) {
  final wide = constraints.maxWidth >= 840;
  return wide
      ? Row(children: [SizedBox(width: 280, child: nav), Expanded(child: content)])
      : content;
})
```

`SafeArea` 避开刘海/系统区；`AspectRatio` 保持媒体比例；`FittedBox` 缩放子项但不可替代响应式布局；`Wrap` 适合标签自动换行。

## 3. 文本与图标

用主题文本样式，再 `copyWith` 做局部变化。`Text.rich` 混合样式；可点击片段需要可访问性与手势生命周期。图标按钮必须有 tooltip/semantic label。

```dart
IconButton(
  tooltip: '删除',
  onPressed: onDelete,
  icon: const Icon(Icons.delete_outline),
)
```

## 4. 图片

```dart
Image.network(
  url,
  fit: BoxFit.cover,
  frameBuilder: (context, child, frame, sync) => frame == null ? placeholder : child,
  errorBuilder: (_, __, ___) => const Icon(Icons.broken_image),
)
```

固定图片容器尺寸避免加载后跳动；缩略图按展示尺寸解码（`cacheWidth/cacheHeight`）；处理失败、缓存、鉴权、Web CORS。

## 5. 列表

```dart
ListView.separated(
  itemCount: items.length,
  itemBuilder: (context, index) {
    final item = items[index];
    return ListTile(key: ValueKey(item.id), title: Text(item.title));
  },
  separatorBuilder: (_, __) => const Divider(height: 1),
)
```

分页需要：首次加载、下拉刷新、加载更多、无更多、重试、避免重复请求、请求结果乱序保护。复杂标题吸顶用 `SliverAppBar`。

## 6. Material 与 Cupertino

Material 组件适合跨端一致品牌体验；Cupertino 组件遵循 iOS 视觉/交互。不是简单按平台替换全部控件：产品设计、可访问性、导航习惯和维护成本共同决定。可使用 `.adaptive` 构造器的控件需逐项验证。

## 7. 输入、焦点、键盘

- 配置 `textInputAction`、`keyboardType`、`autofillHints`。
- 使用 `FocusNode` 控制下一项，记得释放。
- 底部按钮受键盘影响时检查 `MediaQuery.viewInsets.bottom`。
- 输入法组合文本期间不要粗暴重写 controller，避免中文输入异常。

## 8. 手势

`InkWell` 提供 Material 水波纹；`GestureDetector` 提供原始手势。组件重叠时注意命中测试；可点击区域建议至少约 48x48 逻辑像素。拖动与滚动冲突由 gesture arena 协调，不要同时注册不必要手势。

## 9. 动画

- 隐式：`AnimatedContainer`、`AnimatedOpacity`、`TweenAnimationBuilder`。
- 显式：`AnimationController + Tween + AnimatedBuilder`。
- 页面共享元素：`Hero`。

```dart
class FadeState extends State<Fade> with SingleTickerProviderStateMixin {
  late final AnimationController controller;
  @override void initState() { super.initState(); controller = AnimationController(vsync: this, duration: const Duration(milliseconds: 250)); }
  @override void dispose() { controller.dispose(); super.dispose(); }
}
```

尊重系统“减少动态效果”设置；避免动画布局大范围反复重算。

## 10. 可访问性

使用语义明确的原生组件；图片提供语义标签或标为装饰；颜色对比度合格；焦点顺序合理；按钮不只靠颜色区分状态。用 TalkBack、VoiceOver、键盘完成核心流程。

## 11. 自定义组件原则

先组合内置 Widget，再考虑 `CustomPainter`，最后才是自定义 RenderObject。组件 API 应提供语义参数而非暴露内部布局细节，并覆盖 loading/disabled/error/empty 状态。

