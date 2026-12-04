# Widget 基础

Flutter 里**一切皆 Widget**：按钮是 Widget，居中、内边距也是 Widget。UI 是一棵 Widget 树，像 Vue 的组件树。

## 两种 Widget

| 类型               | 说明                                                         |
| ------------------ | ------------------------------------------------------------ |
| `StatelessWidget`  | 无状态，属性变了就重建。像 Vue 里只接收 props 的纯展示组件   |
| `StatefulWidget`   | 有状态，`setState` 触发重建。像 Vue 里有 `data` 的组件       |

```dart
class Greeting extends StatelessWidget {
  final String name;
  const Greeting({super.key, required this.name});

  @override
  Widget build(BuildContext context) {
    return Text('你好，$name');   // $ 字符串插值，和 Kotlin 一样
  }
}
```

```dart
class Counter extends StatefulWidget {
  const Counter({super.key});

  @override
  State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  int count = 0;

  @override
  Widget build(BuildContext context) {
    return TextButton(
      onPressed: () => setState(() => count++),   // 触发重建
      child: Text('点了 $count 次'),
    );
  }
}
```

- `build` 是声明式的：描述当前状态下的 UI，状态变了就重新 build。
- 改状态必须包在 `setState` 里，否则界面不更新。

## 入口与骨架

```dart
void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: '我的应用',
      home: Scaffold(               // 页面骨架，对应 Compose M3 的 Scaffold
        appBar: AppBar(title: const Text('首页')),
        body: const Center(child: Text('Hello')),
      ),
    );
  }
}
```

- `MaterialApp`：应用根组件，管主题、路由、语言。
- `Scaffold`：页面骨架（顶栏/底栏/FAB/抽屉），没有它页面组件也能渲染，但布局能力全靠它。

## 布局 Widget（对应 CSS flex）

| Widget                    | 作用                                    |
| ------------------------- | --------------------------------------- |
| `Column`                  | 垂直排列 ≈ `flex-direction: column`     |
| `Row`                     | 水平排列                                |
| `Stack`                   | 叠放 ≈ `position: absolute`             |
| `Padding` / `Center` / `SizedBox` | 内边距 / 居中 / 固定尺寸          |
| `Expanded` / `Spacer`     | 弹性占满 / 留白 ≈ `flex: 1`             |

```dart
Row(
  children: [
    const Icon(Icons.person),
    const SizedBox(width: 8),                    // 间距
    const Expanded(child: Text('用户名')),       // 占满剩余宽度
  ],
)
```

没有 CSS：样式都是 Widget。间距用 `SizedBox` / `Padding`，居中用 `Center` / `Align`。

## 常用基础组件

| 组件                                | 用途                                     |
| ----------------------------------- | ---------------------------------------- |
| `Text`                              | 文字，`style: TextStyle(fontSize, color)` |
| `ElevatedButton` / `TextButton` / `OutlinedButton` | 按钮，`onPressed` + `child`  |
| `Icon`                              | 图标，内置 Material 图标库 `Icons.xxx`   |
| `TextField`                         | 输入框，用 `controller` 或 `onChanged`   |
| `Image`                             | 图片：`Image.network(url)` / `Image.asset(...)` |
| `Container`                         | 万能盒子：背景色/圆角/阴影/内边距        |

## 常见坑

**1. `setState` 之后界面没更新**：检查是不是改了非状态字段，或 `setState` 里的赋值没生效。

**2. build 里做耗时操作**：`build` 会被频繁调用，网络请求放 `initState` 或按钮回调。

**3. 黄色条纹 overflow**：`Column` 内容超出屏幕，用 `Expanded` 或 `SingleChildScrollView` 解决。

**4. 忘了 `const`**：不影响功能，但 IDE 会提示，加上能省重建开销。
