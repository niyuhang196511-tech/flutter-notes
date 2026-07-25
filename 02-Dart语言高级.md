# 02｜Dart 语言高级

[返回目录](README.md) · [上一章](01-Dart语言基础.md) · [下一章：Flutter 基础](03-Flutter基础.md)

## 1. Future 与 async/await

```dart
Future<User> fetchUser(String id) async {
  final response = await client.get(Uri.parse('/users/$id'))
      .timeout(const Duration(seconds: 10));
  if (response.statusCode != 200) throw HttpException('bad status');
  return User.fromJson(jsonDecode(response.body) as Map<String, Object?>);
}

final results = await Future.wait([
  fetchProfile(),
  fetchSettings(),
]);
```

- `await` 让当前异步函数让出执行权，不会阻塞 UI 线程。
- 相互独立的请求先创建 Future，再 `Future.wait`；有依赖才串行。
- `Future` 默认不可主动取消；需要取消语义时使用客户端提供的 cancel token 或封装任务生命周期。
- UI 销毁后不要盲目 `setState`，先检查 `mounted`。

## 2. Stream

```dart
Stream<int> countdown(int from) async* {
  for (var i = from; i >= 0; i--) {
    yield i;
    await Future<void>.delayed(const Duration(seconds: 1));
  }
}

final subscription = countdown(3).listen(
  print,
  onError: logger.error,
  onDone: () => print('done'),
);
await subscription.cancel();
```

单订阅流只允许一个监听者；广播流适合独立监听者，但晚加入者不会收到历史事件。管理 `StreamSubscription`、`StreamController` 的取消/关闭。

## 3. Isolate 与并行计算

Dart isolate 不共享可变内存，通过消息传递。CPU 密集工作会卡 UI，应移出主 isolate；网络 I/O 通常不需要。

```dart
final parsed = await Isolate.run(() => parseLargeJson(rawJson));
```

Flutter 中短任务也可使用 `compute`。传输超大对象仍有成本；先测量再并行，长期任务使用 `ReceivePort/SendPort` 管理协议和退出。

## 4. 泛型与边界

```dart
sealed class Result<T> {
  const Result();
}
final class Success<T> extends Result<T> {
  const Success(this.value);
  final T value;
}
final class Failure<T> extends Result<T> {
  const Failure(this.error);
  final Object error;
}

T maxBy<T, K extends Comparable<K>>(
  Iterable<T> values,
  K Function(T) key,
) => values.reduce((a, b) => key(a).compareTo(key(b)) >= 0 ? a : b);
```

泛型让错误在编译期暴露。避免到处传 `Map<String, dynamic>`；在系统边界尽快解析成强类型模型。

## 5. Patterns、Records 与 switch

```dart
({String name, int age}) parsePerson(Map<String, Object?> json) {
  if (json case {'name': String name, 'age': int age}) {
    return (name: name, age: age);
  }
  throw const FormatException('invalid person');
}

String render(Result<User> result) => switch (result) {
  Success(value: final user) => user.name,
  Failure(error: final e) => '失败：$e',
};
```

`sealed` + 穷尽 `switch` 很适合页面状态。Record 适合局部、多返回值；跨层公共模型仍用命名类，便于文档、演进与序列化。

## 6. 扩展与 extension type

```dart
extension StringValidation on String {
  bool get isEmail => contains('@') && contains('.');
}

extension type UserId(String value) {
  bool get isValid => value.isNotEmpty;
}
```

扩展不改变原类，适合小而稳定的领域操作。不要用扩展隐藏副作用或制造同名冲突。

## 7. 类修饰符

- `abstract`：不可直接实例化。
- `base`：库外只能继承，不能仅实现，保持实现继承约束。
- `interface`：库外可实现但不可继承实现。
- `final`：库外不能继承/实现。
- `sealed`：直接子类型限制在同一库，可做穷尽匹配。
- `mixin` / `mixin class`：定义混入能力。

库作者应刻意选择；普通应用不必给每个类加修饰符。

## 8. 不可变性与相等性

状态对象推荐 `final` 字段、`const` 构造、`copyWith`。Dart 默认 `==` 是身份相等；值对象需正确实现 `==` 和 `hashCode`，或使用经团队评估的代码生成工具。

```dart
@override
bool operator ==(Object other) =>
    identical(this, other) || other is UserId && other.value == value;
@override
int get hashCode => value.hashCode;
```

## 9. JSON 与代码生成

手写解析适合少量模型；复杂项目可用 `json_serializable` 等：

```bash
dart pub add json_annotation
dart pub add --dev build_runner json_serializable
dart run build_runner build --delete-conflicting-outputs
```

生成文件与工具版本按项目约定提交。CI 应运行生成或检查生成结果无差异。服务端字段必须做缺失、null、类型变化兼容。

## 10. FFI 与原生边界

FFI 用于调用 C ABI 动态/静态库，适合高性能算法或既有 C/C++/Rust 核心；调用 Android/iOS UI/API 通常用插件或 Platform Channel。FFI 要处理 ABI、内存所有权、线程、结构体对齐和各架构产物。

## 11. 元数据、typedef 与 callable object

```dart
typedef JsonMap = Map<String, Object?>;
typedef Decoder<T> = T Function(JsonMap json);

class Validator {
  bool call(String value) => value.trim().isNotEmpty;
}
```

注解为分析器和生成器提供元数据，如 `@override`、`@Deprecated`、序列化注解。不要只因“高级”而使用元编程；优先保证可读性。

## 12. 测试

```dart
void main() {
  group('parsePerson', () {
    test('parses valid input', () {
      expect(parsePerson({'name': 'A', 'age': 18}), (name: 'A', age: 18));
    });
    test('rejects invalid input', () {
      expect(() => parsePerson({'name': 'A'}), throwsFormatException);
    });
  });
}
```

重点测边界、错误分支、并发顺序和取消后的行为。异步测试必须 `await`，避免测试提前结束。

## 13. 高级练习

把上一章记账本升级为：`sealed Result<T>`、JSON 数据源、Repository 接口、异步读写、Stream 实时汇总、Isolate 解析大文件。为损坏 JSON、并发保存失败、空数据和超大数据写测试。

