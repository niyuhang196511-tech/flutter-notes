# 03｜Flutter 基础

[返回目录](README.md) · [下一章：组件](04-Flutter组件.md)

## 1. 运行模型

- Widget：不可变配置，描述“想要什么”。
- Element：Widget 在树中的实例，维持父子关系和状态位置。
- RenderObject：布局、绘制、命中测试。
- State：`StatefulWidget` 的可变生命周期数据。

重建 Widget 不等于整屏重绘。优化前先用 DevTools 测量，不要为了减少 `build` 牺牲结构清晰度。

## 2. 最小应用

```dart
void main() {
  WidgetsFlutterBinding.ensureInitialized();
  runApp(const App());
}

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) => MaterialApp(
        title: 'Study',
        theme: ThemeData(colorSchemeSeed: Colors.teal, useMaterial3: true),
        home: const CounterPage(),
      );
}
```

## 3. StatefulWidget 生命周期

顺序常见为：`createState` → `initState` → `didChangeDependencies` → `build`；父配置变化可能调用 `didUpdateWidget`；离开树调用 `deactivate`，最终 `dispose`。

```dart
class SearchPageState extends State<SearchPage> {
  late final TextEditingController controller;
  @override
  void initState() {
    super.initState();
    controller = TextEditingController();
  }
  @override
  void dispose() {
    controller.dispose();
    super.dispose();
  }
}
```

在 `dispose` 释放 controller、focus node、animation、subscription。不要在 `build` 发网络请求。

## 4. 布局约束

核心口诀：父传约束，子选尺寸，父定位置。遇到溢出先检查约束链。

```dart
Row(
  children: [
    const Icon(Icons.info),
    const SizedBox(width: 8),
    Expanded(child: Text(longText, maxLines: 2, overflow: TextOverflow.ellipsis)),
  ],
)
```

- `Expanded`：占满剩余主轴空间；`Flexible`：允许但不强制占满。
- `ListView` 放在 `Column` 中通常需要 `Expanded`。
- 不要在无界高度的滚动容器里随意放 `Expanded`。
- 响应式用 `LayoutBuilder` 看可用空间，而非仅看设备型号。

## 5. 状态提升

局部临时状态留在最小共同祖先。子组件通过值 + 回调变成可复用受控组件。

```dart
class QuantityPicker extends StatelessWidget {
  const QuantityPicker({super.key, required this.value, required this.onChanged});
  final int value;
  final ValueChanged<int> onChanged;
  @override
  Widget build(BuildContext context) => Row(children: [
    IconButton(onPressed: value > 0 ? () => onChanged(value - 1) : null, icon: const Icon(Icons.remove)),
    Text('$value'),
    IconButton(onPressed: () => onChanged(value + 1), icon: const Icon(Icons.add)),
  ]);
}
```

## 6. BuildContext 与 inherited data

`BuildContext` 是 Element 位置。`Theme.of(context)`、`MediaQuery.of(context)` 沿树查找依赖。要在新创建的 `Scaffold` 下拿 context，可用 `Builder` 或拆子组件。异步间隙后使用 context：

```dart
await save();
if (!context.mounted) return;
Navigator.of(context).pop();
```

## 7. 导航

小应用可 `Navigator.push`；有深链接、Web URL、嵌套路由时使用 Router API 或成熟路由包。

```dart
final result = await Navigator.of(context).push<String>(
  MaterialPageRoute(builder: (_) => const EditPage()),
);
if (!context.mounted) return;
```

设计路由时明确：路径参数、查询参数、认证重定向、404、浏览器返回、状态恢复。

## 8. 表单

```dart
final formKey = GlobalKey<FormState>();
Form(
  key: formKey,
  child: TextFormField(
    controller: emailController,
    keyboardType: TextInputType.emailAddress,
    autofillHints: const [AutofillHints.email],
    validator: (v) => (v?.contains('@') ?? false) ? null : '请输入有效邮箱',
  ),
)
```

提交：隐藏键盘 → validate → 防重复提交 → await → 展示结果。密码不要写日志或长期明文缓存。

## 9. 资源、字体和主题

```yaml
flutter:
  uses-material-design: true
  assets:
    - assets/images/
```

通过 `ThemeData` 和 `ColorScheme` 集中管理视觉语义；不要在页面散落颜色和字号。暗色、高对比度、大字体均需真机验证。

## 10. Keys

- 无列表重排时通常不需要 Key。
- 重排列表项使用稳定 `ValueKey(id)`，不要用 index。
- `GlobalKey` 成本和耦合较高，只用于表单、跨位置状态等确需场景。

## 11. 基础验收

- [ ] 3 个页面，支持返回与结果传递。
- [ ] 表单校验、加载、空、错误、成功状态齐全。
- [ ] 横竖屏、窄屏、200% 字体不溢出。
- [ ] 所有 controller/subscription 正确释放。

