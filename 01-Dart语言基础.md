# 01｜Dart 语言基础

[返回目录](README.md) · [下一章：Dart 高级](02-Dart语言高级.md)

## 1. 程序结构与变量

```dart
void main() {
  final String name = 'Flutter'; // 运行时赋值一次
  const int year = 2026;         // 编译期常量
  var count = 1;                 // 推断为 int，之后不能赋 String
  Object anything = 'text';      // 所有非空对象的基类
  dynamic unchecked = 1;         // 跳过静态检查，谨慎使用
  print('$name, $year, ${count + 1}, $anything, $unchecked');
}
```

常用类型：`int`、`double`、`num`、`bool`、`String`、`Record`、`List<T>`、`Set<T>`、`Map<K,V>`、`Object`、`Never`、`void`。

## 2. 空安全

```dart
String? nickname;              // 可空
final length = nickname?.length ?? 0;
nickname ??= 'guest';
final definitely = nickname!;  // 断言非空；错了会在运行时异常

String label(String? input) {
  if (input == null || input.isEmpty) return '未命名';
  return input; // 类型提升为 String
}
```

原则：优先建模成非空；`!` 不是“转成非空”，只是把风险推到运行时；`late` 仅用于生命周期保证稍后赋值的场景。

```dart
class ControllerOwner {
  late final String token;
  void initialize(String value) => token = value;
}
```

## 3. 运算与控制流

```dart
if (score >= 60) {
  print('pass');
} else {
  print('retry');
}

for (final item in ['a', 'b']) print(item);
for (var i = 0; i < 3; i++) print(i);

final message = switch (statusCode) {
  200 => 'ok',
  404 => 'not found',
  >= 500 => 'server error',
  _ => 'unknown',
};
```

## 4. 函数

```dart
int add(int a, int b) => a + b;

// 命名参数：调用可读；required 表示必须提供。
String greet({required String name, String prefix = '你好'}) {
  return '$prefix，$name';
}

// 可选位置参数
String join(String a, [String b = '']) => '$a$b';

final doubled = [1, 2, 3].map((value) => value * 2).toList();
```

Flutter 公共 API 优先使用命名参数；回调的函数类型要写清：`ValueChanged<String>` 等价于 `void Function(String)`。

## 5. 集合

```dart
final list = <int>[1, 2, 3];
final set = <String>{'dart', 'flutter'};
final map = <String, int>{'alice': 90};

final visible = true;
final menu = <String>[
  '首页',
  if (visible) '个人中心',          // collection-if
  for (final n in [1, 2]) '项目$n', // collection-for
];

final copy = [...list, 4];
final nullable = <int>?[5];
final merged = [...?nullable];
```

常用操作：

```dart
final adults = users.where((u) => u.age >= 18).toList();
final names = users.map((u) => u.name).toList();
final found = users.any((u) => u.id == targetId);
final total = prices.fold<double>(0, (sum, p) => sum + p);
```

`map/where` 返回惰性 `Iterable`；需要快照或交给 UI 时通常 `.toList()`。不要在大集合上反复链式遍历而不评估开销。

## 6. 类与构造器

```dart
class User {
  const User({required this.id, required this.name, this.age = 0});

  final String id;
  final String name;
  final int age;

  User copyWith({String? name, int? age}) => User(
        id: id,
        name: name ?? this.name,
        age: age ?? this.age,
      );

  @override
  String toString() => 'User($id, $name, $age)';
}

final user = User(id: '1', name: 'Lin');
final older = user.copyWith(age: 20);
```

其他构造形式：

```dart
class Point {
  const Point(this.x, this.y);
  const Point.origin() : x = 0, y = 0; // 命名构造器
  factory Point.fromJson(Map<String, Object?> json) =>
      Point(json['x'] as num, json['y'] as num);
  final num x;
  final num y;
}
```

## 7. 继承、接口、mixin、枚举

```dart
abstract interface class Repository<T> {
  Future<T> getById(String id);
}

mixin Loggable {
  void log(String text) => print(text);
}

class UserRepository with Loggable implements Repository<User> {
  @override
  Future<User> getById(String id) async {
    log('load $id');
    return User(id: id, name: 'Demo');
  }
}

enum LoadState { idle, loading, success, failure }
```

`extends` 复用实现并继承；`implements` 只承诺接口；`with` 组合可复用行为。优先组合而不是深继承。

## 8. 异常

```dart
Future<User> loadUser() async {
  try {
    return await repository.getById('1');
  } on TimeoutException catch (e, stack) {
    logger.error(e, stack);
    rethrow;
  } catch (e, stack) {
    throw AppException('加载用户失败', cause: e, stackTrace: stack);
  } finally {
    controller.close();
  }
}
```

只捕获能处理的异常；保留 stack trace；业务可预期失败可用显式结果类型建模，不要全部靠异常。

## 9. 包、导入与 pubspec

```yaml
name: study_app
environment:
  sdk: '>=3.9.0 <4.0.0'
dependencies:
  flutter:
    sdk: flutter
dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: any
```

```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'src/user.dart' show User;
```

```bash
dart pub add http
dart pub add --dev test
flutter pub get
flutter pub outdated
```

## 10. 基础练习

实现命令行记账本：不可变 `Transaction` 模型、收入/支出枚举、按月过滤、`fold` 汇总、JSON 序列化、输入校验。验收：无 `dynamic` 滥用、无不必要 `!`、格式化与分析通过，并给汇总函数写 5 个单元测试。

