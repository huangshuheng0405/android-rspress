# 属性委托

属性委托就是:**把属性的 getter / setter 逻辑交给另一个对象去处理**

```kotlin
class Example {
    var name: String by Delegate()
}
```

`by` 后面的对象叫**委托对象**。读取 `name` 时调用它的 `getValue`,赋值时调用它的 `setValue`。

## 手写

委托对象只需要提供`getValue`（`val`属性），`var`属性还要提供`setValue`

```kotlin
import kotlin.reflect.KProperty

class LogDelegate {
    private var value: String = ""

    operator fun getValue(thisRef: Any?, property: KProperty<*>): String {
        println("读取 ${property.name}")
        return value
    }

    operator fun setValue(thisRef: Any?, property: KProperty<*>, newValue: String) {
        println("设置 ${property.name} = $newValue")
        value = newValue
    }
}

class User {
    var name: String by LogDelegate()
}

fun main() {
    val u = User()
    u.name = "Tom"      // 设置 name = Tom
    println(u.name)     // 读取 name,然后输出 Tom
}
```

参数含义:

- `thisRef`:属性所在的对象(这里是 `User` 实例)
- `property`:属性的元数据,可以拿到属性名等信息
- `newValue`:赋的新值

## lazy

lazy：延迟初始化

```kotlin
val config: String by lazy {
    println("初始化中...")
    "加载完成"
}

println(config)  // 第一次访问才执行 lambda,输出"初始化中..."和"加载完成"
println(config)  // 之后直接返回缓存的值
```

特点:

- 只能用于 `val`
- 默认**线程安全**

## observable

监听变化

```kotlin
import kotlin.properties.Delegates

var age: Int by Delegates.observable(0) { property, oldValue, newValue ->
    println("${property.name}: $oldValue -> $newValue")
}

age = 18   // age: 0 -> 18
age = 20   // age: 18 -> 20
```

## Compose 里的 by

`State` 对象提供了 `getValue` / `setValue` 扩展，所以可以直接用 `by` 委托，写起来像普通变量：

```kotlin
var count by remember { mutableStateOf(0) }
count++   // 而不是 count.value++
```

`State`对象提供了`getValue`/`setValue`扩展，所以可以用`by`简化

没有`by`的写法：

```kotlin
val count = remember { mutableStateOf(0) }
count.value++
```
