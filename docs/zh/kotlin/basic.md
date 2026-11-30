# Kotlin基础语法

## 变量

```kotlin
val name = "Tom"        // 不可变(类似 Java 的 final)
var age = 20            // 可变
val score: Int = 95     // 显式指定类型
age = 21                // var 可以重新赋值
```

Kotlin支持**类型推断**，优先使用`val`

## 基础类型

```kotlin
val i: Int = 1
val l: Long = 100L
val d: Double = 3.14
val f: Float = 2.5f
val b: Boolean = true
val c: Char = 'A'
val s: String = "Hello"
```

字符串模板：

```kotlin
val name = "Kotlin"
println("Hello, $name")
println("长度是 ${name.length}")
```

多行字符串

```kotlin
val text = """
    第一行
    第二行
""".trimIndent()
```

## 函数

```kotlin
fun add(a: Int, b: Int): Int {
    return a + b
}

// 表达式函数体
fun multiply(a: Int, b: Int) = a * b

// 默认参数 + 命名参数
fun greet(name: String, greeting: String = "你好") {
    println("$greeting, $name")
}

greet("小明")
greet(name = "小红", greeting = "嗨")
```

无返回值的函数返回`Unit`（可省略）

## 空安全

```kotlin
var a: String = "abc"
// a = null            // 编译错误

var b: String? = "abc" // 可空类型
b = null

b?.length              // 安全调用:b 为 null 则结果为 null
b?.length ?: 0         // Elvis 运算符:提供默认值
b!!.length             // 非空断言:为 null 则抛异常(慎用)

b?.let { println(it) } // 非空时才执行
```

## 条件语句

```kotlin
// if 是表达式,可以有返回值
val max = if (a > b) a else b

// when 替代 switch,功能更强
when (x) {
    1 -> println("一")
    2, 3 -> println("二或三")
    in 4..10 -> println("4 到 10")
    is String -> println("是字符串")
    else -> println("其他")
}
```

## 循环

```kotlin
for (i in 1..5) { }          // 1 到 5(含 5)
for (i in 1 until 5) { }     // 1 到 4
for (i in 5 downTo 1) { }    // 递减
for (i in 1..10 step 2) { }  // 步长为 2

for (item in list) { }
for ((index, value) in list.withIndex()) { }

while (x > 0) { x-- }
```

## 类与对象

```kotlin
class Person(val name: String, var age: Int) {
    fun introduce() {
        println("我是 $name,今年 $age 岁")
    }
}

val p = Person("Tom", 20)   // 不需要 new
p.introduce()
```

**继承**（类默认是`final`，需要`open`）

```kotlin
open class Animal {
    open fun sound() = println("...")
}

class Dog : Animal() {
    override fun sound() = println("汪汪")
}
```

**数据类**（自动生成`qeuals`、`hashCode`、`toString`、`copy`）

```kotlin
data class User(val id: Int, val name: String)

val u1 = User(1, "Tom")
val u2 = u1.copy(name = "Jerry")
```

**单例**

```kotlin
object Config {
    val version = "1.0"
}
```

**伴生对象**（类似Java的`static`）

```kotlin
class Util {
    companion object {
        fun hello() = println("hello")
    }
}
Util.hello()
```

## 集合

```kotlin
val list = listOf(1, 2, 3)               // 不可变
val mutableList = mutableListOf(1, 2, 3) // 可变
val set = setOf(1, 2, 2)
val map = mapOf("a" to 1, "b" to 2)

mutableList.add(4)
println(map["a"])
```

常用函数式操作

```kotlin
val nums = listOf(1, 2, 3, 4, 5)

nums.filter { it % 2 == 0 }     // [2, 4]
nums.map { it * 2 }             // [2, 4, 6, 8, 10]
nums.sum()                      // 15
nums.any { it > 4 }             // true
nums.first { it > 2 }           // 3
```

## Lambda与高阶函数

```kotlin
val square = { x: Int -> x * x }
println(square(5))  // 25

fun operate(a: Int, b: Int, op: (Int, Int) -> Int): Int {
    return op(a, b)
}

operate(3, 4) { x, y -> x + y }  // 7
```

## 扩展函数

给已有类添加方法，无需继承

```kotlin
fun String.isEmail(): Boolean = this.contains("@")

println("a@b.com".isEmail())  // true
```

