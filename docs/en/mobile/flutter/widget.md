# Widget Basics

In Flutter **everything is a Widget**: buttons are Widgets, centering and padding are Widgets too. The UI is a Widget tree, much like a Vue component tree.

## Two kinds of Widgets

| Type               | Description                                                         |
| ------------------ | ------------------------------------------------------------------- |
| `StatelessWidget`  | Stateless; rebuilt when its properties change. Like a pure presentational Vue component that only receives props |
| `StatefulWidget`   | Stateful; `setState` triggers a rebuild. Like a Vue component with `data` |

```dart
class Greeting extends StatelessWidget {
  final String name;
  const Greeting({super.key, required this.name});

  @override
  Widget build(BuildContext context) {
    return Text('Hello, $name');   // $ string interpolation, same as Kotlin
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
      onPressed: () => setState(() => count++),   // triggers a rebuild
      child: Text('Clicked $count times'),
    );
  }
}
```

- `build` is declarative: it describes the UI for the current state, and when state changes it builds again.
- State changes must be wrapped in `setState`, otherwise the UI will not update.

## Entry point and skeleton

```dart
void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'My App',
      home: Scaffold(               // page skeleton, like Compose M3's Scaffold
        appBar: AppBar(title: const Text('Home')),
        body: const Center(child: Text('Hello')),
      ),
    );
  }
}
```

- `MaterialApp`: app root component; manages theme, routing and locale.
- `Scaffold`: page skeleton (top bar / bottom bar / FAB / drawer). Page components can render without it, but layout capability relies on it.

## Layout Widgets (equivalent to CSS flex)

| Widget                    | Purpose                                       |
| ------------------------- | --------------------------------------------- |
| `Column`                  | Vertical layout ≈ `flex-direction: column`    |
| `Row`                     | Horizontal layout                             |
| `Stack`                   | Overlay ≈ `position: absolute`                |
| `Padding` / `Center` / `SizedBox` | Padding / centering / fixed size      |
| `Expanded` / `Spacer`     | Fill remaining space / blank space ≈ `flex: 1` |

```dart
Row(
  children: [
    const Icon(Icons.person),
    const SizedBox(width: 8),                    // spacing
    const Expanded(child: Text('Username')),     // fill remaining width
  ],
)
```

There is no CSS: styles are all Widgets. Use `SizedBox` / `Padding` for spacing, and `Center` / `Align` for centering.

## Common basic components

| Component                           | Purpose                                  |
| ----------------------------------- | ---------------------------------------- |
| `Text`                              | Text, `style: TextStyle(fontSize, color)` |
| `ElevatedButton` / `TextButton` / `OutlinedButton` | Button, `onPressed` + `child` |
| `Icon`                              | Icon, built-in Material icon library `Icons.xxx` |
| `TextField`                         | Input field, use `controller` or `onChanged` |
| `Image`                             | Image: `Image.network(url)` / `Image.asset(...)` |
| `Container`                         | All-purpose box: background / radius / shadow / padding |

## Common pitfalls

**1. UI does not update after `setState`**: check whether you modified a non-state field, or whether the assignment inside `setState` took effect.

**2. Doing expensive work in build**: `build` is called frequently; put network requests in `initState` or button callbacks.

**3. Yellow-and-black overflow stripes**: `Column` content exceeds the screen; fix it with `Expanded` or `SingleChildScrollView`.

**4. Forgetting `const`**: does not affect functionality, but the IDE will hint at it; adding it saves rebuild overhead.
