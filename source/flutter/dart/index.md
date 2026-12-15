---
title: Dart 入门：用一份学习清单练习空安全、集合和异步
title_en: "Learn Dart by Building a Study Checklist"
layout: column_article
column: flutter
code: FL-02
order: 2
date: 2026-12-15 10:02:00
read_time: 7 min
summary: 写一个可运行的清单程序，统计已完成数量、找出下一项，并测试空列表、缺失标题和读取失败。
tags: [Dart, Flutter, async]
---

{% callout key "目标 / Goal" %}
输入三条任务，输出 `1/3 · Dart`。清单全做完时显示 `All done`，没有任务时显示 `Empty`。 / Turn three tasks into a progress label and handle completed and empty lists.
{% endcallout %}

## 1. 先写一条任务 / Start with one task

{% zh %}
安装 Flutter 后，终端里已经有 `dart`。新建一个空目录，把下面的代码保存为 `study.dart`，执行 `dart run study.dart`。入口函数 `main` 会打印 `Dart`。
{% endzh %}
{% en %}
With Flutter on your path, save this snippet as `study.dart` in an empty directory and run `dart run study.dart`. Execution starts in `main` and prints `Dart`.
{% enden %}

```dart
void main() {
  const fallback = 'Untitled';
  final names = <String, String>{'next': ' Dart '};
  String? raw = names['next'];
  var title = raw?.trim() ?? fallback;
  if (title.isEmpty) title = fallback;
  print(title);
}
```

{% zh %}
`const` 要求编译时能确定值。`final` 只允许给变量赋值一次，仍可以往这个 Map 添加键。`var` 让编译器推断类型，这里的 `title` 推断为 `String`，后面可以改成另一个字符串。
{% endzh %}
{% en %}
A `const` value must be known at compile time. A `final` variable cannot be reassigned, though this map still permits new entries. With `var`, Dart infers `String` for `title` and permits another string assignment.
{% enden %}

{% zh %}
把键换成 `'missing'`，Map 查找会返回 `null`。`String?` 表示值可以缺失，`?.` 在值缺失时跳过方法调用，`??` 提供默认值。再试试三个空格，去掉首尾空白后得到空字符串，只有最后的 `isEmpty` 检查能处理它。
{% endzh %}
{% en %}
Look up `'missing'` to get `null`. The question mark allows absence, `?.` skips the call on null, and `??` supplies a fallback. Try three spaces next. Trimming produces an empty string, which only the `isEmpty` check catches.
{% enden %}

## 2. 把任务和统计分开 / Model and count

{% zh %}
用下面的完整程序替换文件内容。`Task` 管一条任务，`progress` 只计算文字，`loadTasks` 模拟一次读取。这样即使手机离线，也能单独测试进度计算。
{% endzh %}
{% en %}
Replace the file with this complete program. A `Task` holds one item, `progress` computes the label, and `loadTasks` simulates reading data. You can test the calculation offline.
{% enden %}

```dart
class Task {
  final String? title;
  final bool done;

  const Task(this.title, {this.done = false});

  String get label {
    final text = title?.trim() ?? '';
    return text.isEmpty ? 'Untitled' : text;
  }
}

String progress(List<Task> tasks) {
  if (tasks.isEmpty) return 'Empty';
  final pending = tasks.where((t) => !t.done).toList();
  final count = tasks.length - pending.length;
  final next = pending.isEmpty ? 'All done' : pending.first.label;
  return '$count/${tasks.length} · $next';
}

Future<List<Task>> loadTasks({bool fail = false}) async {
  await Future<void>.delayed(const Duration(milliseconds: 200));
  if (fail) throw StateError('Offline');
  return const [
    Task('SDK', done: true),
    Task(' Dart '),
    Task('UI'),
  ];
}

Future<void> main() async {
  try {
    final tasks = await loadTasks();
    print(progress(tasks));
  } on StateError catch (error) {
    print('Retry: ${error.message}');
  }
}
```

{% zh %}
`this.title` 按位置传参，`done` 是带默认值的命名参数。`label` 是 getter，调用时写 `task.label`。字段都是 `final`，要标记任务完成，可以用 `Task(old.title, done: true)` 创建替代对象。
{% endzh %}
{% en %}
The title is positional. The named parameter `done` defaults to false. Read the getter as `task.label`. The fields are final, so create a replacement with `Task(old.title, done: true)` to mark an item complete.
{% enden %}

{% zh %}
`where` 会在遍历时筛选，箭头函数对每个任务返回一个布尔值。这里用 `toList()` 保存筛选结果，因为后面既要看数量又要取第一项。先判断 `isEmpty`，否则全部完成时读取 `first` 会抛出异常。
{% endzh %}
{% en %}
The arrow function tells `where` which tasks to keep. Filtering is lazy. Collect the results once with `toList()` for counting and reading the first item. Guard `first` when every task is complete.
{% enden %}

## 3. 观察等待与失败 / Follow the asynchronous path

```bash
dart format study.dart
dart analyze study.dart
dart run study.dart
```

{% zh %}
`Future<List<Task>>` 表示将来可能拿到一个任务列表，也可能收到错误。`await` 暂停当前函数，期间事件循环可以处理其他工作。把 `main` 里的调用改成 `await loadTasks(fail: true)`，输出就会变成 `Retry: Offline`。这里仅捕获示例主动抛出的 `StateError`。
{% endzh %}
{% en %}
The future can complete with a list or an error. Awaiting it suspends this function while the event loop handles other work. Change the call in `main` to `await loadTasks(fail: true)` to print `Retry: Offline`. The handler catches the deliberate `StateError`.
{% enden %}

## 4. 用边界条件检查结果 / Test the edge cases

{% zh %}
在同一目录新建 `check.dart`。执行 `dart --enable-asserts run check.dart`，让每个断言都参与运行。把任一预期数字改错，观察报错位置。
{% endzh %}
{% en %}
Save this as `check.dart` alongside the program. Run `dart --enable-asserts run check.dart` with assertions enabled. Change an expected number to see which line fails.
{% enden %}

```dart
import 'study.dart' show Task, progress;

void main() {
  assert(progress([]) == 'Empty');
  assert(progress([Task(null)]) == '0/1 · Untitled');
  assert(progress([Task('  ')]) == '0/1 · Untitled');
  assert(progress([Task('UI', done: true)]) == '1/1 · All done');
  assert(progress([Task(' Dart '), Task('UI')]) == '0/2 · Dart');
  print('5 checks passed');
}
```

{% callout tip "接入 Flutter / Try it in Flutter" %}
把 `study.dart` 放进 Flutter 项目的 `lib/`，在 `main.dart` 中写 `import 'study.dart' show Task, progress;`。用下面的组件替换计数器页面显示数字的 `Text`。 / Copy the file into `lib/`, import the two names in `main.dart`, and replace the counter text with this widget.
{% endcallout %}

```dart
Text(progress(const [Task('SDK', done: true), Task('Dart')]))
```

{% zh %}
这时界面应显示 `1/2 · Dart`。下一步可以把列表放进 State，点击时在 `setState` 中替换一项，让 Flutter 重新计算文本。原来的计数器测试也要跟着换成清单断言。
{% endzh %}
{% en %}
Expect `1/2 · Dart`. Next, store the list in State and replace an item inside `setState` on tap. Update the original counter test to check the new label.
{% enden %}

[环境配置 / Setup](/flutter/setup/) · [Dart 空安全 / Null safety](https://dart.dev/null-safety/understanding-null-safety) · [异步 / Asynchrony](https://dart.dev/language/async)
