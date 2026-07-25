# 18｜Widget 组件百科

[返回目录](README.md)

本章按 Flutter 常用组件家族整理。组件的完整 API、所有命名参数和平台差异仍应以 [Widget catalog](https://docs.flutter.cn/ui/widgets) 与 API Reference 为最终依据；这里重点解释“什么时候用、怎么组合、哪里容易错”。

## 1. 组件分类总览

| 家族 | 代表组件 | 解决的问题 |
|---|---|---|
| 基础 | `Container`、`SizedBox`、`Padding`、`Align`、`Center` | 尺寸、间距、对齐、装饰 |
| 布局 | `Row`、`Column`、`Flex`、`Wrap`、`Stack`、`Flow` | 一维、换行、层叠、自定义布局 |
| 滚动 | `ListView`、`GridView`、`CustomScrollView`、Sliver | 长列表、网格、吸顶、懒加载 |
| 文本 | `Text`、`RichText`、`SelectableText`、`DefaultTextStyle` | 样式、选择、语义、溢出 |
| 输入 | `TextField`、`Form`、`Checkbox`、`Radio`、`Switch`、`Slider` | 表单和用户输入 |
| Material | `Scaffold`、`AppBar`、`NavigationBar`、`Dialog`、`SnackBar` | Material 3 应用骨架 |
| Cupertino | `CupertinoApp`、`CupertinoNavigationBar`、`CupertinoAlertDialog` | iOS 风格控件 |
| 媒体 | `Image`、`Icon`、`VideoPlayer`（插件） | 图片、图标、音视频 |
| 反馈 | `CircularProgressIndicator`、`Tooltip`、`Badge`、`RefreshIndicator` | 状态、提示、刷新 |
| 组合 | `Builder`、`FutureBuilder`、`StreamBuilder`、`InheritedWidget` | context、异步和依赖传播 |

## 2. 基础尺寸与装饰

### Container

`Container` 是组合便利组件，能够同时设置 `alignment`、`padding`、`color`、`decoration`、`constraints`、`margin`、`transform`。不要把所有东西都包进 Container：只需要间距用 `Padding/SizedBox`，只需要对齐用 `Align`，这样约束更容易读。

```dart
Container(
  constraints: const BoxConstraints(minHeight: 56),
  padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 12),
  decoration: BoxDecoration(
    color: Theme.of(context).colorScheme.surfaceContainer,
    borderRadius: BorderRadius.circular(12),
    border: Border.all(color: Theme.of(context).dividerColor),
    boxShadow: const [BoxShadow(blurRadius: 8, color: Colors.black12)],
  ),
  child: const Text('内容'),
)
```

注意：`color` 与 `decoration.color` 不能同时设置；`margin` 是外部间距，`padding` 是内部间距；给 Container 同时设置宽高和父级无界约束可能导致溢出。

### SizedBox、ConstrainedBox、FractionallySizedBox

- `SizedBox(width: 8)`：固定间距，最清晰。
- `SizedBox.expand`：填满父级约束，不能用于无界滚动轴。
- `ConstrainedBox`：添加最小/最大约束，不强制固定尺寸。
- `FractionallySizedBox`：按父级比例设置尺寸。
- `LimitedBox`：仅在父级无界时提供上限，常用于列表中的网络图片。

## 3. 一维布局

### Row / Column / Flex

`mainAxisAlignment` 控制主轴分布，`crossAxisAlignment` 控制交叉轴，`mainAxisSize` 决定包裹还是占满。`Expanded` 的 flex 子项必须位于有界主轴的 Flex 中。

```dart
Row(
  crossAxisAlignment: CrossAxisAlignment.start,
  children: [
    const CircleAvatar(child: Icon(Icons.person)),
    const SizedBox(width: 12),
    Expanded(
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(title, maxLines: 1, overflow: TextOverflow.ellipsis),
          Text(summary, maxLines: 2, overflow: TextOverflow.ellipsis),
        ],
      ),
    ),
    IconButton(tooltip: '更多', onPressed: onMore, icon: const Icon(Icons.more_vert)),
  ],
)
```

`Spacer` 是无 child 的 Expanded；`Flexible(fit: FlexFit.loose)` 允许子项小于剩余空间；文字在 Row 中没有 Expanded 是溢出的高频原因。

### Wrap

适合标签、筛选条件、颜色选择器。`spacing` 控制主轴间隔，`runSpacing` 控制行间隔，`runAlignment` 控制多行整体分布。大量动态子项优先考虑可滚动列表，Wrap 会一次创建全部 child。

### Stack / Positioned

适合角标、渐变遮罩、图片上的按钮。`Positioned` 不能同时指定互相冲突的 left/right/width；层叠内容要处理安全区、点击穿透和语义顺序。不要用 Stack 代替正常响应式布局。

## 4. 滚动组件

### ListView

- `ListView(children: ...)`：少量固定项目。
- `ListView.builder`：大量/动态项目，按需构建。
- `ListView.separated`：带分隔线。
- `ListView.custom`：自定义 SliverChildDelegate。

关键参数：`itemExtent`/`prototypeItem` 可减少测量；`cacheExtent` 会增加预构建成本；`physics` 控制滚动物理；`shrinkWrap: true` 会增加布局开销，只在确需嵌套场景使用。

### GridView

`GridView.count` 适合固定列数；`GridView.extent` 适合根据最小卡片宽度自适应列数；复杂页面用 `SliverGridDelegateWithFixedCrossAxisCount/MaxCrossAxisExtent`。

### CustomScrollView 与 Sliver

```dart
CustomScrollView(
  slivers: [
    SliverAppBar(pinned: true, expandedHeight: 180, flexibleSpace: FlexibleSpaceBar(title: Text(title))),
    SliverPadding(
      padding: const EdgeInsets.all(16),
      sliver: SliverList.builder(itemBuilder: (_, i) => ItemTile(item: items[i]), itemCount: items.length),
    ),
  ],
)
```

常用：`SliverAppBar`、`SliverToBoxAdapter`、`SliverList`、`SliverFixedExtentList`、`SliverGrid`、`SliverPersistentHeader`、`SliverFillRemaining`。同一个滚动轴中混合 sliver；不要在 `CustomScrollView` 内再随意放纵向 `ListView`。

## 5. 文本与语义

`Text` 重点参数：`style`、`maxLines`、`overflow`、`softWrap`、`textAlign`、`textScaler`、`semanticsLabel`。不要用 `textScaleFactor` 做新代码中的全局缩放；尊重系统文本缩放。`RichText/Text.rich` 适合局部样式，点击文本片段时要提供语义和键盘焦点。

`SelectableText` 适合复制内容；密码、Token 等敏感信息不要默认可复制。长文本详情页需要测试字体放大、RTL、窄屏和高对比度。

## 6. Material 应用骨架

### Scaffold

`Scaffold` 管理 `appBar`、`body`、`drawer`、`endDrawer`、`bottomNavigationBar`、`floatingActionButton`、`bottomSheet`、`persistentFooterButtons`。一个页面通常只用一个 Scaffold；嵌套 Scaffold 会造成 SnackBar、SafeArea、AppBar 行为混乱。

### AppBar / NavigationBar / NavigationRail

顶部导航用 `AppBar`；3–5 个顶级区域用 `NavigationBar`；宽屏侧边导航用 `NavigationRail`。自适应时根据可用宽度切换布局，不要只根据平台名称判断。

### Card / ListTile / Chip

`Card` 表示一个有边界的内容单元，不要把整页每个 section 都做成卡片。`ListTile` 的 leading/title/subtitle/trailing 有固定语义，长文本要处理密度和溢出。`Chip` 家族用于标签、过滤和输入 token，选择状态应有颜色之外的语义。

### Dialog / BottomSheet / SnackBar

弹层返回值用 `showDialog<T>` 的 Future；异步操作中检查 `context.mounted`。SnackBar 只放短暂反馈，不承载关键内容；撤销操作提供 action。BottomSheet 要处理键盘、拖动、SafeArea、滚动和返回手势。

## 7. 输入控件

| 控件 | 关键状态 | 常见参数 |
|---|---|---|
| `TextField` | controller、focus、输入法 | decoration、keyboardType、inputFormatters |
| `Checkbox` | bool/null | tristate、onChanged、semanticLabel |
| `Radio` | group value | value、toggleable、onChanged |
| `Switch` | bool | activeColor、thumbIcon、onChanged |
| `Slider` | double | min/max/divisions/label |
| `DropdownButton`/`DropdownMenu` | 当前值 | entries、initialSelection、onSelected |
| `SegmentedButton` | Set<T> | multiSelectionEnabled、segments |
| `Date/TimePicker` | DateTime | firstDate/lastDate、locale |

受控组件由父级持有值；controller 要在 State 中创建并 dispose。表单提交同时处理校验、加载、防重复、键盘收起和服务端错误。

## 8. 异步组合

`FutureBuilder` 不要在 `build` 内直接创建 Future，否则每次重建都会重新请求；在 `initState` 或状态层缓存。处理 `connectionState.waiting`、`hasError`、`data == null` 和刷新状态。`StreamBuilder` 要考虑断线、重连、订阅取消和最后一条数据。

## 9. Keys 与状态保留

列表增删/排序使用稳定 `ValueKey(model.id)`；index Key 会导致输入框和动画状态错位。`ObjectKey` 用对象身份，`UniqueKey` 每次都不同会强制丢状态。`GlobalKey` 可访问 FormState，但不要在大列表中大量使用。

