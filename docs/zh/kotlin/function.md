# Function

在Koltin里，函数可以像普通值一样赋值给变量、当参数传递、当返回值返回

```kotlin
val double: (Int) -> Int = { x -> x * 2 }     // 函数赋给变量
println(double(5))                             // 10

fun apply(x: Int, op: (Int) -> Int) = op(x)    // 函数作为参数
apply(5, double)                               // 10
apply(5) { it + 1 }                            // 6
```

函数类型的写法`(参数类型) -> 返回类型`

| 写法                       | 含义                         |
| -------------------------- | ---------------------------- |
| `() -> Unit`               | 无参数、无返回值(如点击回调) |
| `(Int) -> Int`             | 一个 Int 进,一个 Int 出      |
| `(String, Int) -> Boolean` | 两个参数,返回 Boolean        |
| `(Int) -> Unit`            | 只关心结果的回调             |
| `suspend () -> Unit`       | 挂起函数类型                 |
| `((Int) -> Int)?`          | 可空的函数类型               |

## Lambda

Lambda是“有名字的函数”，写在花括号里

```kotlin
val sum = { a: Int, b: Int -> a + b }
```

几条简化的规则（很常用）

1. 单参数可以用`it`：

   ```kotlin
   listOf(1, 2, 3).map { it * 2 }                 // 等价于 { x -> x * 2 }
   ```

2. Lambda是最后一个参数时，可以写在括号外面（尾随lambda）：

   ```kotlin
   list.filter({ it > 1 })                        // 完整写法
   list.filter { it > 1 }                         // 惯用写法
   ```

3. 函数只有一个lambda参数时，括号可以省略

4. 用不到的参数可以用`_`，比如`map.forEach { (_, value) -> ...}`

5. 函数引用`::`

## 高阶函数

**参数或返回值是函数的函数**，叫高阶函数

```kotlin
fun <T> List<T>.myFilter(predicate: (T) -> Boolean): List<T> {
    val result = mutableListOf<T>()
    for (item in this) if (predicate(item)) result.add(item)
    return result
}

listOf(1, 2, 3, 4).myFilter { it % 2 == 0 }     // [2, 4]
```

好处：把**变化的部分**抽成参数，固定的流程（遍历、重试、计时、加锁）只写一次

```kotlin
// 通用的"计时"函数
inline fun <T> measure(label: String, block: () -> T): T {
    val start = System.currentTimeMillis()
    val result = block()
    println("$label 耗时 ${System.currentTimeMillis() - start}ms")
    return result
}

val notes = measure("加载笔记") { repo.loadAll() }
```

## 集合操作

转换与过滤

```kotlin
val notes = listOf(
    Note(1, "买菜", pinned = false),
    Note(2, "写代码", pinned = true),
    Note(3, "读书", pinned = true)
)

notes.map { it.title }                          // 转换:["买菜", "写代码", "读书"]
notes.filter { it.pinned }                      // 过滤
notes.filterNot { it.pinned }
notes.mapNotNull { it.summary }                 // 转换并丢掉 null
notes.flatMap { it.tags }                       // 展开嵌套集合,合并成一个
```

查找与判断

```kotlin
notes.first { it.pinned }                       // 找不到会抛异常
notes.firstOrNull { it.id == 2 }                // 找不到返回 null(更安全)
notes.find { ... }                              // 等同 firstOrNull
notes.any { it.pinned }                         // 是否存在满足条件的
notes.all { it.title.isNotEmpty() }             // 是否全部满足
notes.none { it.pinned }
notes.count { it.pinned }
```

排序

```kotlin
notes.sortedBy { it.title }
notes.sortedByDescending { it.createdAt }
notes.sortedWith(compareBy({ !it.pinned }, { it.title }))   // 多条件:先置顶,再按标题
```

分组与聚合

```kotlin
notes.groupBy { it.pinned }                     // Map<Boolean, List<Note>>
notes.associateBy { it.id }                     // Map<Long, Note>(按 id 建索引)
notes.partition { it.pinned }                   // 分成两个列表:(满足, 不满足)
notes.sumOf { it.wordCount }
notes.maxByOrNull { it.wordCount }
notes.fold(0) { acc, n -> acc + n.wordCount }   // 带初始值的累积
notes.distinctBy { it.title }                   // 去重
notes.chunked(10)                               // 分块
notes.take(5) / drop(5)                         // 取前 5 / 跳过前 5
notes.zip(others)                               // 两个列表按位置配对
```

一个例子

```kotlin
val summary = notes
    .filter { it.pinned }
    .sortedByDescending { it.createdAt }
    .take(3)
    .joinToString("、") { it.title }
```

一句话：过滤出置顶的、按时间倒序、取前三条、拼成字符串

## 作用域函数

`let`、`run`、`with`、`apply`、`also`，五个区别在于**对象叫什么**（`it`还是`this`）和**返回什么**

| 函数    | 对象引用 | 返回值        | 典型用途                           |
| ------- | -------- | ------------- | ---------------------------------- |
| `let`   | `it`     | lambda 的结果 | 判空后处理、把结果转换成别的       |
| `run`   | `this`   | lambda 的结果 | 对象配置后算出一个结果             |
| `with`  | `this`   | lambda 的结果 | 对同一对象调用多个方法(非扩展函数) |
| `apply` | `this`   | **对象本身**  | **初始化/配置对象**                |
| `also`  | `it`     | **对象本身**  | 附加副作用(打日志、校验)           |

```kotlin
// let:可空对象的安全处理
user?.let { println(it.name) }

// apply:配置对象,返回对象本身
val intent = Intent(this, DetailActivity::class.java).apply {
    putExtra("id", 100)
    flags = Intent.FLAG_ACTIVITY_NEW_TASK
}

// also:不打断链条地附加副作用
val list = mutableListOf<Int>().also { println("创建了列表") }

// run:配置后算结果
val length = "hello".run { trim().length }
```

**选择口诀**:要**返回对象本身**(配置、链式)→ `apply` / `also`;要**返回计算结果** → `let` / `run`;对象是**可空**的 → `?.let`。