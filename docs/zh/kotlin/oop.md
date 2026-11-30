# 面向对象

## 类与对象

```kotlin
class Person(val name: String, var age: Int) {     // 主构造函数,同时声明了属性

    init {                                          // 初始化块,创建对象时执行
        require(age >= 0) { "年龄不能为负" }
    }

    fun introduce() = "我是$name,今年${age}岁"       // 方法:对象的行为
}

val p = Person("小明", 18)     // 创建对象(Kotlin 不需要 new)
println(p.introduce())
```

## Encapsulation

把内部细节隐藏起来，只保留必要的接口，保证数据只能通过受控的方式被修改

```kotlin
class BankAccount {
    var balance: Int = 0
        private set                      // 外部只能读,不能直接改

    fun deposit(amount: Int) {
        require(amount > 0)
        balance += amount
    }

    fun withdraw(amount: Int): Boolean {
        if (amount > balance) return false
        balance -= amount
        return true
    }
}
```

外部无法写`account.balance = -999`，只能走`deposit`/`withdraw`，规则（余额不能为负）集中在一处

## Inheritance

子类继承父类的属性和方法，并可以扩展或修改

```kotlin
open class Animal(val name: String) {              // open:允许被继承
    open fun speak() = "..."                       // open:允许被重写
}

class Dog(name: String) : Animal(name) {           // 冒号表示继承
    override fun speak() = "汪!"
}

class Cat(name: String) : Animal(name) {
    override fun speak() = "喵~"
}
```

类和方法默认是`final`的（不能被继承/重新）,必须显示写`open`

- Kotlin 只支持**单继承**(一个类只能有一个父类),但可以实现**多个接口**。
- 调用父类实现:`super.speak()`。

## Polymorphism

同一个接口/父类型，不同的对象有不同的行为。调用方只面向抽象，不关心具体类型

```kotlin
val animals: List<Animal> = listOf(Dog("旺财"), Cat("咪咪"))
animals.forEach { println(it.speak()) }            // 汪! 喵~  同样的调用,不同的行为
```

## Abstraction

提取共性、忽略细节，只关注“做什么”而不是“怎么做”。Kotlin有两种工具

**抽象类**：可以有状态和部分实现，不能直接实例化

```kotlin
abstract class Shape {
    abstract fun area(): Double                    // 子类必须实现
    fun describe() = "面积是 ${area()}"             // 已有的实现
}

class Circle(private val r: Double) : Shape() {
    override fun area() = Math.PI * r * r
}
```

**接口**：定义“能做什么”

```kotlin
interface Clickable {
    fun onClick()                                  // 抽象方法
    fun onLongClick() { println("长按") }           // 可以有默认实现
}

class MyButton : Clickable {
    override fun onClick() { println("点击") }
}
```

**抽象类 vs 接口**:

|                                | 抽象类              | 接口                                    |
| ------------------------------ | ------------------- | --------------------------------------- |
| 能否多继承                     | 只能继承一个        | 可以实现多个                            |
| 能否保存状态(有幕后字段的属性) | 能                  | 不能(属性只能声明,不能带 backing field) |
| 有构造函数                     | 有                  | 没有                                    |
| 表达的关系                     | "是什么"(is-a)      | "能做什么"(can-do)                      |
| 优先选择                       | 需要共享状态/实现时 | **默认优先选接口**                      |

## object

单例

```kotlin
object Logger {
    fun log(msg: String) = println(msg)
}
Logger.log("hi")                                   // 整个程序只有一个实例
```

`companion object`相当于Java的静态成员（`static`）：

```kotlin
class User private constructor(val name: String) {
    companion object {
        fun create(name: String) = User(name.trim())
    }
}
val u = User.create(" Tom ")
```

## sealed class/interface

受限的继承层级

```kotlin
sealed interface UiState {
    data object Loading : UiState
    data class Success(val notes: List<Note>) : UiState
    data class Error(val message: String) : UiState
}

fun render(state: UiState) = when (state) {        // 编译器知道只有这三种,不需要 else
    is UiState.Loading -> "加载中"
    is UiState.Success -> "共 ${state.notes.size} 条"
    is UiState.Error -> state.message
}
```

子类型在编译器就全部已知，`when`漏写一种直接报错。UI状态建模、导航路由、网络结果封装都用这个

## enum class

```kotlin
enum class Priority(val level: Int) { LOW(1), MEDIUM(2), HIGH(3) }
```

