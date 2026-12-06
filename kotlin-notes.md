Kotlin notes for java developer.
--------
# 1. Control flow

## 1.1 Conditionals

### 1.1.1 if/else

kotlin的if/else 是一个expression叫**conditional expression**,是可以赋值给一个变量的。

```kotlin

    val healthStatus = if (healthPoints == 100) {
        "is in excellent condition!"
    } else if (healthPoints >= 90) {
        "has a few scratches."
    } else if (healthPoints >= 75) {
        if (isBlessed) {
            "has some minor wounds but is healing quite quickly!"
        } else {
            "has some minor wounds."
        }
    } else if (healthPoints >= 15) {
        "looks pretty hurt."
    } else {
        "is in awful condition!"
    }

    // Player status
    println(name + " " + healthStatus)
```

而且是可以省略花括号的。

### 1.1.2 when expression

```kotlin
 val healthStatus = when (healthPoints) {
        100 -> "is in excellent condition!"
        in 90..99 -> "has a few scratches."
        in 75..89 -> if (isBlessed) {
            "has some minor wounds but is healing quite quickly!"
        } else {
            "has some minor wounds."
        }
        in 15..74 -> "looks pretty hurt."
        else -> "is in awful condition!"
    }
```

### 1.1.3 String Templates

```kotlin
fun main(args: Array<String>) {
    ...
    // Player status
    println(name + " " + healthStatus)
    println("$name $healthStatus")
}
```

# 4.  Functions

## 4.1  Default value

kotlin的函数是可以有默认值的。

```kotlin
private fun castFireball(numFireballs: Int = 2) {
    println("A glass of Fireball springs into existence. (x$numFireballs)")
}
```

## 4.2 Single-Expression Functions

这个是java里没有的。

```kotlin
private fun formatHealthStatus(healthPoints: Int, isBlessed: Boolean) =
        when (healthPoints) {
            100 -> "is in excellent condition!"
            in 90..99 -> "has a few scratches."
            in 75..89 -> if (isBlessed) {
                "has some minor wounds, but is healing quite quickly!"
            } else {
                "has some minor wounds."
            }
            in 15..74 -> "looks pretty hurt."
            else -> "is in awful condition!"
        }


 private fun castFireball(numFireballs: Int = 2) =
    println("A glass of Fireball springs into existence. (x$numFireballs)")
```

# delegation 跟继承有什么区别呀?

delegated properties 有什么用? 这个语法糖没看懂.

lazy(), 这个内置函数可以让一个属性变成lazy的,lazy的属性是只初始化一次.然后再读的时候就都是计算后的值了

Observable  

Delegates.observable() ,可以监控属性的变化,其实就是就是setter.

## Providing a delegate (since 1.1)

One of the possible use cases of provideDelegate is to check property consistency when the property is created, not only in its getter or setter.

# Function

## Infix notation

把一个函数变成操作符了!

```kotlin
// Define extension to Int
infix fun Int.shl(x: Int): Int { ...
}
// call extension function using infix notation
1 shl 2
// is the same as 1.shl(2)
```

in Kotlin, there is a convention that if the last parameter to a function is a function, and you're passing a lambda expression as the corresponding argument, you can specify it outside of parentheses:

```kotlin
fun <T> lock(lock: Lock, body: () -> T): T {
    lock.lock()
    try {
        return body()
    } finally {
        lock.unlock()
    }
}

lock (lock) {
    sharedResource.operation()
}
```

** it: implicit name of a single parameter **

```kotlin
ints.map { it * 2 }
```

Underscore for unused variables (since 1.1)

```kotlin
map.forEach { _, value -> println("$value!") }
```

### Closures

A lambda expression or anonymous function (as well as a local function and an object expression) can access its closure, i.e. the variables declared in the outer scope. **Unlike Java, the variables captured in the closure can be modified**:

```kotlin
var sum = 0
ints.filter { it > 0 }.forEach {
    sum += it 
}
print(sum)
```

### Function Literals with Receiver

這章要好好看看,沒看太懂

Kotlin provides the ability to call a function literal with a specified receiver object. Inside the body of the function literal, you can call methods on that receiver object without any additional qualifiers. 

可以给函数指定一个接收者:

```kotlin
//不带接收者的是这样:
sum : (other: Int) -> Int

//这是带的
sum : Int.(other: Int) -> Int
```

也就是说这个函数只能通过接收者来调用.

```kotlin
1.sum(2)
```

Lambda expressions can be used as function literals with receiver when the receiver type can be inferred from context.

```kotlin
class HTML {
    fun body() { ... }
}

fun html(init: HTML.() -> Unit): HTML {
    val html = HTML() // create the receiver object
    html.init() // pass the receiver object to the lambda return html
}

html { // lambda with receiver begins here
    body() // calling a method on the receiver object
}
```

## Inline Functions

c++的内链函数也来了!!

**inline**函数很好理解,不多说.

*** noinline ***

In case you want only some of the lambdas passed to an inline function to be inlined, you can mark some of your function parameters with the `noinline` modifier:

```kotlin
inline fun foo(inlined: () -> Unit, noinline notInlined: () -> Unit) { 
    // ...
}
```

**Non-local returns**
In Kotlin, we can only use a normal, unqualified return to exit a named function or an anonymous function. This means that to exit a lambda, we have to use a label, and a bare return is forbidden inside a lambda, because a lambda can not make the enclosing function return:

普通的`return`只能用在有名字和匿名函数里,不能用在lambda函数里.在lambda函数里只能使用 `qualified return`,带label的.

```kotlin
fun foo() { 
    ordinaryFunction {
        return // ERROR: can not make `foo` return here 
    }
}
```

But if the function the lambda is passed to is inlined, the return can be inlined as well, so it is allowed:    
但是如果传的lambda是inlined的,那就可以使用普通的return了.

```kotlin
fun foo() { 
    inlineFunction {
        return // OK: the lambda is inlined
    }
}
```

**crossinline**
Note that some inline functions may call the lambdas passed to them as parameters not directly from the function body, but from another execution context, such as a local object or a nested function. In such cases, non-local control flow is also not allowed in the lambdas. To indicate that, the lambda parameter needs to be marked with the crossinline modifier:

```kotlin
inline fun f(crossinline body: () -> Unit) { 
    val f = object: Runnable {
        override fun run() = body() 
    }
    // ...
}
```

这个真没看懂

**Reified type parameters**

这个真心没看懂,我感觉跟IDE的整合有关,没想到什么情况下能用到这个.

# Coroutines

## @RestrictsSuspension annotation

More information on how actual async/await functions work in kotlinx.coroutines can be found [here](https://github.com/Kotlin/kotlinx.coroutines/blob/master/coroutines-guide.md#composing-suspending-functions).

In some cases the library author needs to prevent the user from adding **new ways** of suspending a coroutine.   
To achieve this, the @RestrictsSuspension annotation may be used. 

在某些情况下库的作者需要阻止用户添加新的挂起一个coroutine的方式,这可以通过@RestrictsSuspension annotation来实现.

# Other

## Destructuring Declarations

```kotlin
 val name = person.component1()
 val age = person.component2()
```

componentN是怎么回事?好好再看看.

The component1() and component2() functions are another example of the principle of conventions widely used in Kotlin (see operators like + and * , for-loops etc.)

Note the difference between declaring two parameters and declaring a destructuring pair instead of a parameter:    

```kotlin
{ a -> ... } // one parameter
{ a, b -> ... } // two parameters
{ (a, b) -> ... } // a destructured pair
{ (a, b), c -> ... } // a destructured pair and another parameter
```

## Operator overloading

这很好理解

## Type-Safe Builders

这章有意思,要仔细看看,DSL

### Type aliases

Kotlin支持类型别名了.



Kotlin Native的GC更新
https://blog.jetbrains.com/kotlin/2021/05/kotlin-native-memory-management-update/



# Mixing Java and Kotlin in one project – tutorial
https://kotlinlang.org/docs/mixing-java-kotlin-intellij.html



# AI 问答
-----
## 1.  为什么Kotlin合适做DSL语言？

Kotlin 被广泛认为是构建 **DSL（领域特定语言，Domain-Specific Language）** 的绝佳选择，主要是因为它在语言设计之初就引入了一系列极其灵活的语法特性。这些特性组合在一起，使得开发者可以用 Kotlin 编写出**高度可读、接近自然语言或声明式结构（类似 XML/JSON）的代码，同时还能保持强类型语言的编译期安全**。

Kotlin 适合编写 DSL 的核心原因在于以下几个关键语法特性的完美配合：

### 1. 带接收者的 Lambda 表达式 (Lambda with Receiver)
这是 Kotlin 能够实现 DSL 的**最核心特性**。
在普通的 Lambda 中，如果你想修改一个对象的属性，通常需要通过参数传入（比如 `it`）。但在 Kotlin 中，你可以为 Lambda 指定一个“接收者”（Receiver），在 Lambda 内部，这个接收者就变成了 `this`，你可以直接调用它的成员函数和属性，而不需要加任何前缀。

```kotlin
// 定义一个带接收者的函数类型：StringBuilder.() -> Unit
fun buildString(action: StringBuilder.() -> Unit): String {
    val builder = StringBuilder()
    builder.action() // 调用传入的 Lambda，把 builder 作为上下文
    return builder.toString()
}

// 使用：
val myString = buildString {
    append("Hello, ") // 直接调用 StringBuilder 的方法，不需要 it.append
    append("DSL!")
}
```

### 2. 尾随 Lambda (Trailing Lambda)
如果一个函数的最后一个参数是 Lambda 表达式，Kotlin 允许将这个 Lambda 提取到圆括号外面。如果该函数只有一个 Lambda 参数，甚至可以省略圆括号。这使得代码看起来就像是语言原生的代码块（如 `if` 或 `for`），非常适合构建嵌套的层级结构。

```kotlin
// 常规写法
html({ body() }) 

// 尾随 Lambda 写法，看起来像原生的语法结构
html { 
    body {
        p("Hello")
    }
}
```

### 3. 扩展函数 (Extension Functions)
扩展函数允许你在不修改原有类代码的情况下，为它添加新的方法。在 DSL 中，我们可以利用扩展函数为现有的类（比如 `String`, `Int` 甚至是第三方库的类）增加具有特定业务语义的方法，从而让代码更流畅。

```kotlin
// 为 Int 添加表示时间的扩展属性
val Int.days: Duration
    get() = Duration.ofDays(this.toLong())

// 使用起来就像自然语言
val timeout = 5.days 
```

### 4. 中缀调用 (Infix Functions)
使用 `infix` 关键字修饰的单参数函数，可以省略点（`.`）和圆括号进行调用。这在编写测试框架的 DSL 或数学/逻辑运算 DSL 时极其有用，能让代码读起来就像英语句子。

```kotlin
infix fun String.shouldBe(expected: String) {
    if (this != expected) throw AssertionError("$this != $expected")
}

// 极其自然的 DSL 语法
"Kotlin" shouldBe "Kotlin"
```
（Kotlin 标准库中的 `mapOf("key" to "value")` 里的 `to` 就是一个中缀函数）。

### 5. 操作符重载 (Operator Overloading)
Kotlin 允许重载加减乘除、数组访问 `[]`、甚至函数调用 `()` 等操作符。这使得 DSL 的表达能力更强，尤其是在处理集合、矩阵运算或路由配置时。

```kotlin
// 允许像数组一样访问 JSON 对象
operator fun JsonNode.get(key: String): JsonNode { ... }

val name = json["user"]["name"]
```

### 6. `@DslMarker` 控制作用域防泄漏
在使用类似 Groovy 等动态语言编写 DSL 时，经常会遇到一个痛点：在内层代码块中意外调用了外层对象的方法（作用域泄漏）。
Kotlin 作为强类型语言，引入了 `@DslMarker` 注解。它可以在编译期强制限制你的作用域，防止你在 `<body>` 标签里面意外调用 `<html>` 的 `head()` 方法。

```kotlin
@DslMarker
annotation class HtmlTagMarker

@HtmlTagMarker
class HTML {
    fun head(init: Head.() -> Unit) { ... }
    fun body(init: Body.() -> Unit) { ... }
}

html {
    body {
        // head { } // 如果取消注释，这里在编译期就会报错，因为 head 属于外层的 HTML 作用域
    }
}
```

### 7. 命名参数和默认参数
在配置复杂的对象时，不需要像 Java 那样写冗长的 Builder 模式。结合命名参数和默认参数，可以直接在初始化时进行清晰的配置。

---

### 总结：对比 Java 和 Kotlin 的差异

如果你要配置一个 UI 按钮，在 **Java** 中你通常会这样写（Builder 模式）：
```java
Button button = new Button.Builder()
    .setText("Click Me")
    .setColor(Color.RED)
    .onClick(new OnClickListener() { ... })
    .build();
```

但在 **Kotlin DSL** 中，你可以这样写：
```kotlin
button {
    text = "Click Me"
    color = Color.RED
    onClick {
        // do something
    }
}
```

### 实际应用中的 Kotlin DSL 案例
正因为上述特性的完美融合，Kotlin 在实际工程中产生了大量著名的 DSL：
1. **Gradle Kotlin DSL**：用 `.gradle.kts` 替代 Groovy 编写构建脚本，拥有完美的 IDE 自动补全和类型检查。
2. **Jetpack Compose / Declarative UI**：Android 的现代 UI 框架，本质上就是一个庞大的 UI DSL。
3. **Ktor**：JetBrains 开发的 Web 框架，其路由配置是典型的 DSL (`get("/") { ... }`)。
4. **HTML/XML Builders**：可以用 Kotlin 代码直接生成前端 HTML 标签，完全类型安全（如 kotlinx.html）。
5. **Kotest**：强大的测试框架，支持类似 `StringSpec` 的行为驱动开发 (BDD) DSL。 

简而言之，Kotlin 适合 DSL 是因为**它能在不破坏强类型和编译期检查的前提下，提供极度接近声明式语言（如 HTML/JSON）和自然语言的语法表现力。**



# Kotlin vs Java 语法差异全解

## 第一部分：差异概览列表

### 一、变量与类型

|序号|差异点|一句话说明|
|---|---|---|
|1|val vs var|Kotlin用val声明不可变变量，var声明可变变量|
|2|类型推导|Kotlin可省略变量类型，编译器自动推断|
|3|可空类型|Kotlin用`?`标记可空类型，`?.`安全调用，`!!`非空断言|
|4|基本数据类型|Kotlin无"基本类型"，一切皆对象，无装箱开销|
|5|常量声明|Kotlin用`const val`声明编译时常量|
|6|延迟初始化|Kotlin用`lateinit`延迟初始化，`by lazy`懒加载|

### 二、函数定义

|序号|差异点|一句话说明|
|---|---|---|
|7|函数声明|Kotlin用`fun`关键字，返回类型放参数后|
|8|单表达式函数|Kotlin可用`= expr`简写函数体|
|9|默认参数|Kotlin函数支持默认参数值，无需重载|
|10|命名参数|Kotlin调用函数时可使用命名参数|
|11|可变参数|Kotlin用`vararg`声明可变参数|
|12|扩展函数|Kotlin可为已有类添加新函数|
|13|中缀函数|Kotlin用`infix`定义中缀运算|
|14|尾递归函数|Kotlin用`tailrec`优化递归为迭代|

### 三、Lambda表达式

|序号|差异点|一句话说明|
|---|---|---|
|15|Lambda语法|Kotlin用`{ params -> body }`定义Lambda|
|16|it参数|Kotlin单参数Lambda可用`it`代替参数名|
|17|函数引用|Kotlin用`::`引用函数作为值|
|18|带接收者的Lambda|Kotlin Lambda可持有隐式receiver|
|19|高阶函数|Kotlin函数可接收/返回函数|

### 四、类与对象

|序号|差异点|一句话说明|
|---|---|---|
|20|类声明|Kotlin类默认final，需用`open`允许继承|
|21|主构造函数|Kotlin支持直接在类名后定义主构造函数|
|22|次构造函数|Kotlin用`constructor`定义次构造函数|
|23|init块|Kotlin用`init`块定义主构造函数体|
|24|伴生对象|Kotlin用`companion object`替代静态成员|
|25|数据类|Kotlin用`data class`自动生成equals/hashCode等|
|26|密封类|Kotlin用`sealed class`限制子类继承|
|27|枚举类|Kotlin枚举支持类成员和函数|
|28|对象声明|Kotlin用`object`定义单例|
|29|嵌套类|Kotlin嵌套类默认static，需用`inner`变为内部类|
|30|接口默认方法|Kotlin接口支持默认方法和属性|

---

## 第二部分：继续列表

### 五、控制流

|序号|差异点|一句话说明|
|---|---|---|
|31|if表达式|Kotlin if/when是表达式，可返回值|
|32|when表达式|Kotlin when替代switch，支持任意条件|
|33|循环|Kotlin的for-in支持区间和迭代器|
|34|区间|Kotlin用`..`和`until`定义数字区间|

### 六、修饰符与访问控制

|序号|差异点|一句话说明|
|---|---|---|
|35|访问修饰符|Kotlin用`public/protected/private/internal`|
|36|可见性默认|Kotlin默认public，无default包级别|
|37|修饰符位置|Kotlin修饰符放关键字前|

### 七、泛型

|序号|差异点|一句话说明|
|---|---|---|
|38|泛型声明|Kotlin泛型用`<T>`，支持协变`out`/逆变`in`|
|39|星号投影|Kotlin用`*`表示未知类型投影|
|40|reified泛型|Kotlin可用`reified`在运行时保留泛型类型|

### 八、异常处理

|序号|差异点|一句话说明|
|---|---|---|
|41|Checked Exception|Kotlin不区分受检异常，所有异常可省略声明|
|42|try表达式|Kotlin try-catch是表达式，可返回值|
|43|Nothing类型|Kotlin用`Nothing`表示永不返回|

### 九、字符串与模板

|序号|差异点|一句话说明|
|---|---|---|
|44|字符串模板|Kotlin用`$var`或`${expr}`嵌入变量|
|45|多行字符串|Kotlin用`"""`定义原始字符串，支持stripMargin|
|46|正则表达式|Kotlin Regex类，功能更强大|

### 十、集合操作

|序号|差异点|一句话说明|
|---|---|---|
|47|集合字面量|Kotlin用`listOf/setOf/mapOf`创建集合|
|48|可变集合|Kotlin区分只读和可变集合(`mutableListOf`)|
|49|集合操作|Kotlin提供丰富的链式操作(map/filter/reduce等)|
|50|解构声明|Kotlin可用解构从对象/集合提取多个值|

---

## 第三部分：继续列表

### 十一、接口与抽象类

|序号|差异点|一句话说明|
|---|---|---|
|51|接口属性|Kotlin接口可声明抽象属性和实现|
|52|抽象类|Kotlin用`abstract class`，默认open|

### 十二、操作符与约定

|序号|差异点|一句话说明|
|---|---|---|
|53|操作符重载|Kotlin用`operator`关键字重载运算符|
|54|invoke约定|Kotlin可像函数一样调用对象`obj()`|
|55|get/set约定|Kotlin可通过`[]`访问属性|

### 十三、协程 vs 线程

|序号|差异点|一句话说明|
|---|---|---|
|56|并发模型|Kotlin协程是轻量级线程，用`launch/async`|
|57|挂起函数|Kotlin用`suspend`标记可挂起函数|

### 十四、类型系统

|序号|差异点|一句话说明|
|---|---|---|
|58|Unit类型|Kotlin用`Unit`替代void|
|59|Any/Any?|Kotlin所有类继承Any，含null需Any?|
|60|类型转换|Kotlin用`as`显式转换，`is`检查类型|

### 十五、其他语法

|序号|差异点|一句话说明|
|---|---|---|
|61|包声明|Kotlin不要求目录与包名一致|
|62|导入别名|Kotlin可用`as`给导入起别名|
|63|类型别名|Kotlin用`typealias`定义类型别名|
|64|解包函数|Kotlin用`inline`内联消除lambda开销|
|65|带标签的break/continue|Kotlin支持标签跳出多层循环|

---

现在开始逐条详细解释...

---

### 一、变量与类型

#### 1. val vs var

```java
// Java
final String name = "Tom";      // 不可变
String address = "Beijing";     // 可变
```


```kotlin
// Kotlin
val name: String = "Tom"        // 不可变，相当于final
var address: String = "Beijing" // 可变
```

**解释:** Kotlin用`val`声明只读变量（类似Java的final），`var`声明可变变量。推荐优先使用val，提高代码不可变性。

---

#### 2. 类型推导

```java
// Java 必须声明类型
String name = "Tom";
int age = 25;
List<String> list = new ArrayList<>();
```


```kotlin
// Kotlin 可省略类型（编译器自动推断）
val name = "Tom"        // 推断为String
val age = 25            // 推断为Int
val list = ArrayList<String>()  // 仍需指定泛型
val map = mapOf("a" to 1, "b" to 2)  // 推断Map<String, Int>
```

**解释:** Kotlin编译器能根据赋值自动推断变量类型。但对于泛型集合或复杂类型，仍需显式指定。

---

#### 3. 可空类型与安全调用


```java
// Java 所有对象引用都可能为null
String name = null;
// 调用前必须判空
if (name != null) {
    System.out.println(name.length());
}
```


```kotlin
// Kotlin 可空类型用?标记
var name: String? = null

// 安全调用?.
name?.length  // 如果name为null，返回null

// 非空断言!!（慎用）
name!!.length // 如果name为null，抛NPE

// Elvis操作符 ?:
val len = name?.length ?: 0  // null时使用默认值

// 安全转换 as?
val str: String? = anything as? String
```

**解释:** Kotlin从语法层面解决NPE问题。类型系统区分可空和非空，编译期检查，大幅减少空指针异常。

---

#### 4. 基本数据类型


```java
// Java 有基本类型和包装类型
int a = 1;          // 基本类型，栈分配
Integer b = 2;     // 包装类型，对象堆分配
// 自动装箱有性能开销
List<Integer> list = new ArrayList<>();
list.add(a);       // 自动装箱
```



```kotlin
// Kotlin 一切皆对象，无基本类型
val a: Int = 1     // 实际上是java.lang.Integer
val b: Int = 2
val list = listOf(1, 2, 3)  // 自动装箱，无额外开销
// Kotlin编译器优化，Int在底层仍是基本类型
```

**解释:** Kotlin没有Java的基本类型概念，一切都是对象。但编译器会优化，在不需要装箱时使用基本类型。

---

#### 5. const val 编译时常量


```java
// Java 用static final
public class Constants {
    public static final String APP_NAME = "MyApp";
    public static final int MAX_COUNT = 100;
}
```



```kotlin
// Kotlin 编译时常量
const val APP_NAME = "MyApp"  // 编译时替换
const val MAX_COUNT = 100

// 区别：const val必须是基本类型或String
// 普通val是运行时常量
val timestamp = System.currentTimeMillis()  // 运行时常量
```

**解释:** `const val`在编译时内联值，适用于字符串字面量和基本类型。`val`在运行时求值。

---

#### 6. 延迟初始化


```java
// Java 通常在构造器中初始化
public class User {
    private String name;
    public User() {
        this.name = "Default";
    }
}
```


```kotlin
// Kotlin lateinit 延迟初始化（非空类型）
class User {
    lateinit var name: String  // 延迟初始化
    
    fun init() {
        name = "Tom"  // 稍后赋值
    }
}

// by lazy 懒加载（只读）
class Config {
    val settings by lazy {
        loadSettings()  // 首次访问时执行
    }
}
```

**解释:** `lateinit`用于var延迟初始化非空属性。`by lazy`用于val懒加载，线程安全。

---

### 二、函数定义

#### 7. 函数声明语法

```java
// Java 返回类型在前
public int add(int a, int b) {
    return a + b;
}

// 无返回值
public void print(String msg) {
    System.out.println(msg);
}
```


```kotlin
// Kotlin 用fun关键字，返回类型在后
fun add(a: Int, b: Int): Int {
    return a + b
}

// Unit相当于void
fun print(msg: String): Unit {
    println(msg)
}

// Unit可省略
fun print(msg: String) {
    println(msg)
}
```

---

#### 8. 单表达式函数


```java
// Java 必须用花括号
public int add(int a, int b) {
    return a + b;
}
```


```kotlin
// Kotlin 可用 = 简写
fun add(a: Int, b: Int): Int = a + b

// 类型可推断
fun add(a: Int, b: Int) = a + b

// 表达式函数自动推导返回值
fun max(a: Int, b: Int) = if (a > b) a else b
```

---

#### 9. 默认参数

```java
// Java 需要重载
public void greet(String name) {
    greet(name, "Hello");
}

public void greet(String name, String prefix) {
    System.out.println(prefix + ", " + name);
}
```

```kotlin
// Kotlin 直接支持默认参数
fun greet(name: String, prefix: String = "Hello") {
    println("$prefix, $name")
}

fun main() {
    greet("Tom")              // Hello, Tom
    greet("Tom", "Hi")        // Hi, Tom
    greet(name = "Tom", prefix = "Hi")  // 命名参数
}
```

---

#### 10. 命名参数

```java
// Java 无法使用命名参数
createUser("Tom", 25, "Beijing");
```

```kotlin
// Kotlin 支持命名参数
fun createUser(name: String, age: Int, city: String)

// 调用时可指定参数名
createUser(name = "Tom", age = 25, city = "Beijing")
createUser("Tom", age = 25, city = "Beijing")  // 混合使用
```

---

#### 11. 可变参数

```java
// Java 用...
public void printAll(String... args) {
    for (String arg : args) {
        System.out.println(arg);
    }
}
```

```kotlin
// Kotlin 用vararg
fun printAll(vararg args: String) {
    for (arg in args) {
        println(arg)
    }
}

// 数组传入需展开
val array = arrayOf("a", "b", "c")
printAll(*array)  // *展开运算符

// 命名参数形式
printAll(args = *array)
```

---

#### 12. 扩展函数

```java
// Java 需要用工具类
public class StringUtils {
    public static String reverse(String s) {
        return new StringBuilder(s).reverse().toString();
    }
}
StringUtils.reverse("hello");
```


```kotlin
// Kotlin 可为任意类添加函数
fun String.reverse(): String {
    return this.reversed()
}

// 使用时像原生方法一样
"hello".reverse()  // "olleh"

// 扩展函数本质是静态方法
// 不会修改原类，只是语法糖
```

**扩展属性:**

```kotlin
// 也可扩展属性
val String.lastChar: Char
    get() = this[this.length - 1]

"abc".lastChar  // 'c'
```

---

#### 13. 中缀函数

```java
// Java 无法自定义中缀运算
map.put("key", "value");
```

```kotlin
// Kotlin 用infix定义中缀函数
infix fun String.to(value: Int): Pair<String, Int> {
    return Pair(this, value)
}

// 调用时省略点号和括号
val map = "one" to 1
val pair = "hello" to "world"

// 自定义中缀
infix fun Int.plus(other: Int) = this + other
val sum = 5 plus 3  // 8
```

---

#### 14. 尾递归函数


```java
// Java 递归可能导致栈溢出
public long factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}
```


```kotlin
// Kotlin 用tailrec优化尾递归
tailrec fun factorial(n: Long, acc: Long = 1): Long {
    return if (n <= 1) acc 
           else factorial(n - 1, n * acc)
}

// 编译器将递归转换为迭代，无栈溢出风险
```

**解释:** 尾递归是指函数最后一步返回递归调用的结果。`tailrec`让编译器优化为循环。

---

### 三、Lambda表达式

#### 15. Lambda语法

```java
// Java 8+
List<Integer> list = Arrays.asList(1, 2, 3);
list.stream()
    .filter(x -> x > 1)       // Lambda表达式
    .map(x -> x * 2)
    .collect(Collectors.toList());
```


```kotlin
// Kotlin Lambda用大括号
val list = listOf(1, 2, 3)
list.filter { x -> x > 1 }    // Lambda
    .map { it * 2 }           // 单参数可用it
    .toList()

// 完整语法
{ x: Int, y: Int -> x + y }

// 有返回值的Lambda
val sum = { x: Int, y: Int -> 
    val result = x + y
    result  // 最后表达式为返回值
}
```

---

#### 16. it参数

```java
// Java 需要显式声明参数
list.forEach(x -> System.out.println(x));
```

```kotlin
// Kotlin 单参数Lambda可用it
list.forEach { println(it) }
list.map { it * 2 }

// 多参数时必须声明
list.map { x, y -> x + y }
```

---

#### 17. 函数引用

```java
// Java ::方法引用
list.stream()
    .map(String::toUpperCase)  // 方法引用
    .collect(Collectors.toList());
```

```kotlin
// Kotlin ::同样支持
list.map(String::toUpperCase)

// 构造函数引用
val createUser: (String, Int) -> User = ::User

// 扩展函数引用
val length: String.() -> Int = String::length
```

---

#### 18. 带接收者的Lambda

**Java**

```java
// Java 无直接对应概念
// 需要使用builder模式
```

**Kotlin**

```kotlin
// with函数
val result = with(StringBuilder()) {
    append("Hello")
    append(" ")
    append("World")
    toString()
}

// apply函数
val sb = StringBuilder().apply {
    append("Hello")
    append(" ")
    append("World")
}

// Lambda持有隐式this
```

---

#### 19. 高阶函数

```java
// Java 函数式接口
@FunctionalInterface
interface Function<T, R> {
    R apply(T t);
}

// 使用
Function<Integer, String> intToString = x -> x.toString();
```

```kotlin
// Kotlin 函数是头等公民
fun interface Transform<T, R> {
    fun transform(t: T): R
}

// 函数类型
val transform: (Int) -> String = { it.toString() }

// 函数作为参数
fun operate(x: Int, op: (Int) -> Int): Int {
    return op(x)
}

operate(5) { it * 2 }  // 10
```

---

## 四、类与对象

#### 20. 类声明与继承

```java
// Java 类默认可继承
public class Animal {
    public void eat() {}
}

// 继承
public class Dog extends Animal {
    @Override
    public void eat() {}
}
```

```kotlin
// Kotlin 类默认final
open class Animal {  // 需用open允许继承
    open fun eat() {}  // 需用open允许重写
}

class Dog : Animal() {  // 继承用冒号
    override fun eat() {}  // override必填
}
```

---

#### 21. 主构造函数

```java
// Java 在类体内定义构造器
public class User {
    private String name;
    private int age;
    
    public User(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

```kotlin
// Kotlin 可直接在类名后定义主构造函数
class User(val name: String, var age: Int) {
    // 主构造函数
}

// 使用
val user = User("Tom", 25)

// 带修饰符
class Person @Inject constructor(val name: String)
```

---

#### 22. 次构造函数

```java
// Java 多个构造器重载
public class User {
    private String name;
    private int age;
    
    public User(String name) {
        this(name, 0);
    }
    
    public User(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```


```kotlin
// Kotlin 用constructor定义次构造函数
class User(val name: String) {
    var age: Int = 0
    
    constructor(name: String, age: Int) : this(name) {
        this.age = age
    }
}
```

---

#### 23. init块

```java
// Java 在构造器中初始化
public class User {
    private String name;
    private int age;
    
    public User(String name) {
        if (name.isEmpty()) {
            throw IllegalArgumentException("Name不能为空");
        }
        this.name = name;
        this.age = 18;
    }
}
```


```kotlin
// Kotlin 用init块执行主构造函数体逻辑
class User(val name: String) {
    var age: Int = 0
    
    init {
        require(name.isNotEmpty()) { "Name不能为空" }
        age = 18
    }
}
```

---

#### 24. 伴生对象（替代静态成员）

```java
// Java 用static
public class User {
    public static final String TAG = "User";
    public static User create(String name) {
        return new User(name);
    }
}
```

```kotlin
// Kotlin 用companion object
class User(val name: String) {
    companion object {
        const val TAG = "User"
        
        fun create(name: String): User {
            return User(name)
        }
    }
}

// 调用
User.create("Tom")
User.TAG

// companion object可实现接口
class MyClass {
    companion object Factory : FactoryInterface {
        override fun create(): MyClass = MyClass()
    }
}
```

---

#### 25. 数据类

```java
// Java 需要手动编写
public class User {
    private String name;
    private int age;
    
    public User(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    @Override
    public boolean equals(Object o) {...}
    
    @Override
    public int hashCode() {...}
    
    @Override
    public String toString() {...}
    
    // getter/setter
    public String getName() {...}
    public void setName(String name) {...}
    public int getAge() {...}
    public void setAge(int age) {...}
}
```

```kotlin
// Kotlin 用data class自动生成
data class User(val name: String, val age: Int)

// 自动生成：
// - equals()/hashCode()
// - toString()
// - copy()
// - componentN()函数（解构）

val user1 = User("Tom", 25)
val user2 = User("Tom", 25)
user1 == user2  // true

// copy
val user3 = user1.copy(age = 30)

// 解构
val (name, age) = user1
```

---

#### 26. 密封类


```java
// Java 用抽象类 + 内部类模拟
public abstract class Result {
    private Result() {}
    
    public static final class Success extends Result {
        public final Object data;
        public Success(Object data) { this.data = data; }
    }
    
    public static final class Error extends Result {
        public final String message;
        public Error(String message) { this.message = message; }
    }
}
```


```kotlin
// Kotlin 用sealed class
sealed class Result {
    data class Success(val data: Any) : Result()
    data class Error(val message: String) : Result()
    object Loading : Result()
}

// when表达式必须处理所有子类
fun handle(result: Result) = when(result) {
    is Result.Success -> println(result.data)
    is Result.Error -> println(result.message)
    Result.Loading -> println("Loading...")
    // 无需else分支，编译器保证完整性
}
```

---

#### 27. 枚举类

```java
// Java 枚举较简单
public enum Color {
    RED, GREEN, BLUE
}
```

```kotlin
// Kotlin 枚举支持类成员和函数
enum class Color(val rgb: Int) {
    RED(0xFF0000) {
        override fun hex() = "#" + String.format("%06X", rgb)
    },
    GREEN(0x00FF00) {
        override fun hex() = "#" + String.format("%06X", rgb)
    },
    BLUE(0x0000FF) {
        override fun hex() = "#" + String.format("%06X", rgb)
    };
    
    abstract fun hex(): String
}

// 使用
Color.RED.hex()  // "#FF0000"
```

---

#### 28. 对象声明（单例）

```java
// Java 用枚举或懒汉/饿汉单例
public class Singleton {
    private static final Singleton INSTANCE = new Singleton();
    
    private Singleton() {}
    
    public static Singleton getInstance() {
        return INSTANCE;
    }
}
```

**Kotlin:**

```kotlin
// Kotlin 用object直接定义单例
object Singleton {
    val name = "Tom"
    fun hello() = println("Hello")
}

// 使用
Singleton.hello()
Singleton.name
```

---

#### 29. 嵌套类与内部类

```java
// Java 嵌套类默认是静态内部类
public class Outer {
    class Inner {  // 非static，等同于Kotlin inner
    }
    
    static class StaticInner {  // 静态内部类
    }
}
```


```kotlin
// Kotlin 嵌套类默认是static
class Outer {
    class StaticInner  // 静态，等同于Java static class
    
    inner class Inner  // 非static，内部类
}

// 内部类可访问外部类成员
class Outer {
    val value = 10
    inner class Inner {
        fun access() = value  // 可访问
    }
}
```

---

#### 30. 接口默认方法
```java
// Java 8支持default方法
public interface Drawable {
    void draw();
    
    default void onDraw() {
        System.out.println("Drawing...");
    }
}
```

```kotlin
// Kotlin 接口支持默认实现和属性
interface Drawable {
    val name: String  // 抽象属性
    
    fun draw()  // 抽象方法
    
    // 默认实现
    fun onDraw() {
        println("Drawing $name")
    }
    
    // 属性默认实现
    val color: String get() = "Red"
}

class Circle : Drawable {
    override val name: String = "Circle"
    
    override fun draw() = println("Drawing circle")
}
```

---

## 五、控制流

#### 31. if表达式

```java
// Java if是语句，无返回值
int max;
if (a > b) {
    max = a;
} else {
    max = b;
}

// 三元运算符
int max = a > b ? a : b;
```


```kotlin
// Kotlin if是表达式，可返回值
val max = if (a > b) a else b

// 可带代码块
val max = if (a > b) {
    println("a is greater")
    a  // 最后一行作为返回值
} else {
    println("b is greater")
    b
}
```

---

#### 32. when表达式

```java
// Java switch有限制（Java 14+支持switch表达式）
String result;
switch (status) {
    case 1: result = "success"; break;
    case 2: result = "error"; break;
    default: result = "unknown";
}
```

```kotlin
// Kotlin when替代switch，功能强大
val result = when (status) {
    1 -> "success"
    2 -> "error"
    else -> "unknown"
}

// 类型检测
when (x) {
    is String -> x.length
    is Int -> x * 2
    else -> 0
}

// 条件匹配
when (age) {
    in 0..18 -> "未成年"
    in 19..60 -> "成年人"
    else -> "老年人"
}

// 带subject
val result = when {
    x > 0 && y > 0 -> "第一象限"
    x < 0 && y > 0 -> "第二象限"
    else -> "其他"
}
```

---

#### 33. 循环

```java
// Java for-each
for (String item : list) {
    System.out.println(item);
}

// 传统for
for (int i = 0; i < 10; i++) {}
```

```kotlin
// Kotlin for-in遍历
for (item in list) {
    println(item)
}

// 区间循环
for (i in 0..9) {  // 0到9，包含9
    println(i)
}

for (i in 0 until 10) {  // 0到9，不包含10
    println(i)
}

for (i in 0..10 step 2) {  // 步长2
    println(i)
}

for (i in 10 downTo 0) {  // 倒序
    println(i)
}
```

---

#### 34. 区间

```java
// Java 无直接区间概念
for (int i = 0; i <= 10; i++) {}  // 手写
```

```kotlin
// Kotlin 区间表达式
val range = 1..10  // 闭区间 [1, 10]
val untilRange = 1 until 10  // 半开区间 [1, 10)

val charRange = 'a'..'z'
val stringRange = "aa".."az"

// in检查
if (5 in 1..10) println("in range")

// 区间反转
val reversed = 10 downTo 1
```

---

## 六、修饰符与访问控制

#### 35. 访问修饰符

```java
// Java: public, protected, private, (default)
public class Person {      // 公开
    private String name;   // 私有
    protected int age;     // 子类可见
    String city;           // 包可见(default)
}
```

```kotlin
// Kotlin: public, protected, private, internal
class Person {
    public var name: String  // 公开（默认）
    private var age: Int     // 仅本类
    protected var city: String  // 本类+子类
    internal var id: String  // 模块内可见
}
```

---

#### 36. 可见性默认


```java
// Java 默认包可见（default/package-private）
class Person {  // 包可见
    void test() {}  // 包可见
}
```


```kotlin
// Kotlin 默认public
class Person {  // 公开
    fun test() {}  // 公开
}
```

---

#### 37. 修饰符顺序

```java
// Java 修饰符顺序: public protected private abstract...
public abstract class Person { ... }
```

```kotlin
// Kotlin 修饰符顺序: public protected private internal...
public abstract class Person { ... }
```

---

## 七、泛型

#### 38. 泛型声明与变型

```java
// Java 泛型
List<String> list = new ArrayList<>();
List<? extends Number> covariant = new ArrayList<Integer>();
List<? super Integer> contravariant = new ArrayList<Number>();
```

```kotlin
// Kotlin 泛型
val list: List<String> = ArrayList()

// 协变 out (Producer)
val covariant: List<out Number> = List<Int>()

// 逆变 in (Consumer)
val contravariant: List<in Int> = List<Number>()

// 声明处变型
interface Producer<out T> {
    fun produce(): T
}

interface Consumer<in T> {
    fun consume(item: T)
}
```

---

#### 39. 星号投影

```java
// Java ?表示未知类型
List<?> list = new ArrayList<String>();
```

```kotlin
// Kotlin 用*表示
val list: List<*> = listOf("a", "b", "c")

// 具体例子
val map: Map<*, *> = mapOf("key" to 1, "value" to 2)
```

---

#### 40. reified泛型

```java
// Java 泛型在运行时被擦除
List<String> list = new ArrayList<>();
// 无法获取T的实际类型
```


```kotlin
// Kotlin inline + reified 保留泛型类型
inline fun <reified T> getType(): Class<T> {
    return T::class.java
}

val type: Class<String> = getType<String>()  // 可行
```

---

## 八、异常处理

#### 41. Checked Exception

```java
// Java区分受检异常
public void readFile() throws IOException {
    // 必须声明或捕获
    throw new IOException("Error");
}
```


```kotlin
// Kotlin 不区分受检异常
fun readFile() {
    throw IOException("Error")  // 无需声明
}

// 可选择捕获
try {
    readFile()
} catch (e: IOException) {
    println(e.message)
}
```

---

#### 42. try表达式

```java
// Java try-catch不是表达式
int result;
try {
    result = Integer.parseInt(str);
} catch (NumberFormatException e) {
    result = 0;
}
```


```kotlin
// Kotlin try-catch是表达式
val result = try {
    str.toInt()
} catch (e: NumberFormatException) {
    0
}
```

---

#### 43. Nothing类型

```java
// Java 无对应概念
```

```kotlin
// Kotlin Nothing表示永不返回
fun fail(message: String): Nothing {
    throw IllegalStateException(message)
}

// Nothing?是null的唯一类型
val x: Nothing? = null  // 唯一合法赋值
```

---

## 九、字符串与模板

```java
// Java 用+拼接
String msg = "Hello, " + name + "!";
```


```kotlin
// Kotlin 用$嵌入变量
val msg = "Hello, $name!"

// 表达式用${}
val msg = "Hello, ${name.uppercase()}!"
val msg = "Length: ${name.length}"
```

---

#### 45. 多行字符串
```java
// Java 需手动换行+转义
String sql = "SELECT * FROM user\n" +
              "WHERE id = 1\n" +
              "ORDER BY name";
```


```kotlin
// Kotlin 用三引号原始字符串
val sql = """
    SELECT * FROM user
    WHERE id = 1
    ORDER BY name
""".trimIndent()

// stripMargin去除前缀
val text = """
    |First line
    |Second line
    |Third line
""".trimMargin()
```

---

#### 46. 正则表达式
```java
// Java Pattern/Matcher
Pattern pattern = Pattern.compile("\\d+");
Matcher matcher = pattern.matcher("abc123");
if (matcher.find()) {
    String result = matcher.group();
}
```

```kotlin
// Kotlin Regex更简洁
val regex = Regex("\\d+")
val match = regex.find("abc123")

// 一行搞定
"abc123".contains(Regex("\\d+"))
"abc123".replace(Regex("\\d+"), "X")

// 分组捕获
val pattern = Regex("(\\d{4})-(\\d{2})-(\\d{2})")
val (year, month, day) = pattern.find("2024-01-15")!!.destructured
```

---

## 十、集合操作

#### 47. 集合字面量

```java
// Java 需要new
List<String> list = Arrays.asList("a", "b", "c");
Map<String, Integer> map = new HashMap<>();
map.put("a", 1);
map.put("b", 2);
```

```kotlin
// Kotlin 工厂函数
val list = listOf("a", "b", "c")
val map = mapOf("a" to 1, "b" to 2)
val set = setOf(1, 2, 3)

// 可变集合
val mutableList = mutableListOf("a", "b")
val mutableMap = mutableMapOf("a" to 1)
```

---

#### 48. 只读 vs 可变集合

```java
// Java List可修改
List<String> list = Arrays.asList("a", "b");
// list.add("c");  // 可修改
```

```kotlin
// Kotlin 区分只读和可变
val readOnly: List<String> = listOf("a", "b")
val mutable: MutableList<String> = mutableListOf("a", "b")

readOnly.add("c")  // 编译错误！
mutable.add("c")  // 正常
```

---

#### 49. 丰富的集合操作

```java
// Java 需用Stream API
list.stream()
    .filter(x -> x > 5)
    .map(x -> x * 2)
    .collect(Collectors.toList());
```

```kotlin
// Kotlin 直接在集合上操作
list.filter { it > 5 }
    .map { it * 2 }
    .toList()

// 更多操作
list.distinct()
list.sorted()
list.sortedBy { it.name }
list.groupBy { it.category }
list.associate { it.name to it.age }
list.reduce { acc, s -> acc + s }
list.fold(0) { acc, s -> acc + s }
list.any { it > 0 }
list.all { it > 0 }
list.none { it < 0 }
list.first { it > 5 }
list.take(5)
list.drop(5)
```

---

#### 50. 解构声明

```java
// Java 需要手动提取
Map.Entry<String, Integer> entry = map.entrySet().iterator().next();
String key = entry.getKey();
Integer value = entry.getValue();
```

```kotlin
// Kotlin 解构
val (key, value) = map.entries.iterator().next()

// 数据类自动支持
data class User(val name: String, val age: Int)
val user = User("Tom", 25)
val (name, age) = user

// Lambda解构
map.forEach { (key, value) -> println("$key: $value") }

// 忽略不需要的值
val (_, age) = user
```

---

## 十一、接口与抽象类

#### 51. 接口属性

```java
// Java 接口只能有常量
public interface Drawable {
    String NAME = "Drawable";  // 隐式public static final
    
    void draw();  // 抽象方法
}
```

```kotlin
// Kotlin 接口可以有属性
interface Drawable {
    val name: String  // 抽象属性
    
    val color: String get() = "Red"  // 带默认实现
    
    fun draw()  // 抽象方法
    
    fun onDraw() = println("Drawing")  // 默认实现
}

class Circle : Drawable {
    override val name: String = "Circle"  // 必须override
    
    override fun draw() = println("Drawing circle")
}
```

---

#### 52. 抽象类

```java
// Java 抽象类
public abstract class Animal {
    public abstract void eat();
    
    public void sleep() {
        System.out.println("Sleeping");
    }
}
```

```kotlin
// Kotlin 抽象类用abstract
abstract class Animal {
    abstract fun eat()  // 抽象方法
    
    fun sleep() {  // 具体方法，默认open
        println("Sleeping")
    }
}

class Dog : Animal() {
    override fun eat() = println("Eating bone")
}
```

---

## 十二、操作符与约定

#### 53. 操作符重载

```java
// Java 无法重载运算符
BigInteger a = new BigInteger("1");
BigInteger b = new BigInteger("2");
BigInteger c = a.add(b);  // 只能用方法
```

```kotlin
// Kotlin 用operator定义操作符重载
data class Point(val x: Int, val y: Int) {
    operator fun plus(other: Point): Point {  // +运算符
        return Point(x + other.x, y + other.y)
    }
    
    operator fun minus(other: Point): Point = Point(x - other.x, y - other.y)
    
    operator fun times(scale: Int): Point = Point(x * scale, y * scale)
    
    operator fun unaryMinus(): Point = Point(-x, -y)
}

// 使用
val p1 = Point(1, 2)
val p2 = Point(3, 4)
val p3 = p1 + p2  // Point(4, 6)
val p4 = p1 * 3   // Point(3, 6)
val p5 = -p1      // Point(-1, -2)
```

**可重载的操作符：**

|操作符|函数名|
|---|---|
|+a|unaryPlus()|
|-a|unaryMinus()|
|a + b|plus(b)|
|a - b|minus(b)|
|a * b|times(b)|
|a / b|div(b)|
|a % b|rem(b)|
|a++|inc()|
|a--|dec()|
|a == b|equals(b)|
|a > b|compareTo(b)|
|a[i]|get(i)|
|a[i] = v|set(i, v)|

---

#### 54. invoke约定


```java
// Java 无法像函数一样调用对象
```



```kotlin
// Kotlin 用invoke约定
class Greeter(val greeting: String) {
    operator fun invoke(name: String): String {
        return "$greeting, $name!"
    }
}

val greeter = Greeter("Hello")
greeter("Tom")  // 像函数一样调用，返回 "Hello, Tom!"

// 常用场景：策略模式/回调
class Handler {
    var callback: (() -> Unit)? = null
    
    operator fun invoke() {
        callback?.invoke()
    }
}

val handler = Handler()
handler.callback = { println("Done") }
handler()  // 调用invoke，触发callback
```

---

#### 55. get/set约定

```java
// Java 用getXxx/setXxx方法
map.get("key");
map.put("key", "value");
```

```kotlin
// Kotlin 用[]访问
map["key"]       // get("key")
map["key"] = "value"  // put("key", "value")

// 自定义类的get/set
class Matrix {
    private val data = Array(3) { IntArray(3) }
    
    operator fun get(row: Int, col: Int): Int = data[row][col]
    
    operator fun set(row: Int, col: Int, value: Int) {
        data[row][col] = value
    }
}

val m = Matrix()
m[0, 0] = 1  // set(0, 0, 1)
val x = m[0, 0]  // get(0, 0)
```

---

## 十三、协程 vs 线程
```java
// Java 用线程
ExecutorService executor = Executors.newFixedThreadPool(4);
Future<String> future = executor.submit(() -> {
    Thread.sleep(1000);
    return "Done";
});
String result = future.get();
```


```kotlin
// Kotlin 用协程
import kotlinx.coroutines.*

// launch创建协程
launch {
    delay(1000)  // 挂起，非阻塞
    println("Done")
}

// async并行执行
val deferred1 = async { compute1() }
val deferred2 = async { compute2() }
val result = deferred1.await() + deferred2.await()

// 协程调度器
launch(Dispatchers.IO) {  // IO线程池
    val data = fetchFromNetwork()
}

launch(Dispatchers.Default) {  // CPU密集
    processData()
}

launch(Dispatchers.Main) {  // 主线程（Android）
    updateUI()
}
```

---

#### 57. 挂起函数

```java
// Java 异步需要回调或Future
```


```kotlin
// Kotlin 用suspend标记挂起函数
suspend fun fetchUser(id: Int): User {
    // 协程中可调用其他suspend函数
    val user = api.getUser(id)
    return user.copy(name = user.name.uppercase())
}

// suspend函数只能在协程中调用
launch {
    val user = fetchUser(123)
    println(user.name)
}

// withContext切换线程
suspend fun getData(): Data {
    return withContext(Dispatchers.IO) {
        database.query()
    }
}
```

---

## 十四、类型系统

#### 58. Unit类型


```java
// Java void无返回值
public void greet(String name) {
    System.out.println("Hello, " + name);
}
```

```kotlin
// Kotlin 用Unit替代void
fun greet(name: String): Unit {
    println("Hello, $name")
}

// Unit可省略
fun greet(name: String) {
    println("Hello, $name")
}

// Unit是实际类型，可作为泛型参数
val unit: Unit = Unit
fun process(action: () -> Unit) { action() }
```

---

#### 59. Any/Any?

```java
// Java 所有类继承Object
Object obj = "Hello";
obj = 123;  // 自动装箱为Integer
obj = new ArrayList<>();
```

```kotlin
// Kotlin 所有类继承Any（不含null）
val any: Any = "Hello"
any = 123  // 自动装箱为Int
any = listOf(1, 2, 3)

// Any? 包含null
val anyNull: Any? = null
anyNull = "Hello"
anyNull = 123

// 注意：Any的方法
any.toString()
any.hashCode()
any.equals(null)
```

---

#### 60. 类型转换

```java
// Java 强制转换
String str = (String) obj;
if (obj instanceof String) {
    String s = (String) obj;
}
```

```kotlin
// Kotlin 用as显式转换
val str = obj as String

// 安全转换 as?
val str: String? = obj as? String  // 失败返回null

// 类型检查 is
if (obj is String) {
    // 智能转换为String
    println(obj.length)  // 无需as
}

// 强制转换
val num = 5
val d: Double = num.toDouble()  // 扩展函数

// 数值类型转换
val i: Int = 5
val l: Long = i.toLong()
val s: String = i.toString()
```

---

## 十五、其他语法

#### 61. 包声明与目录结构

```java
// Java 包名必须与目录结构一致
// 文件必须在 src/com/example/App.java
package com.example;
```


```kotlin
// Kotlin 不要求目录与包名一致
package com.example.app

// 文件可放在任意目录
// 仍建议保持一致
```

---

#### 62. 导入别名

```java
// Java 无别名功能
import com.example.foo;
import com.example.bar;
```


```kotlin
// Kotlin 用as给导入起别名
import com.example.foo as Foo
import com.example.bar as Bar

// 解决命名冲突
import java.util.Date as UtilDate
import java.sql.Date as SqlDate
```

---

#### 63. 类型别名

```java
// Java 无类型别名
// 用继承或包装类模拟
class UserId extends String { ... }
```

```kotlin
// Kotlin 用typealias
typealias UserId = String
typealias UserMap = Map<String, User>
typealias ClickListener = (View) -> Unit

// 使用
val id: UserId = "12345"
val map: UserMap = emptyMap()
```

---

#### 64. 内联函数

```java
// Java 内联由JVM/JIT控制
```

```kotlin
// Kotlin 用inline内联函数
inline fun <T> measureTime(block: () -> T): T {
    val start = System.currentTimeMillis()
    val result = block()
    println("Took ${System.currentTimeMillis() - start}ms")
    return result
}

// 调用时lambda代码会内联到调用处
// 消除lambda带来的性能开销

// noinline 排除某些lambda内联
inline fun foo(inlined: () -> Unit, noinline notInlined: () -> Unit) {
    inlined()
    notInlined()  // 不会内联
}

// crossinline 允许非局部返回
inline fun foo(crossinline block: () -> Unit) {
    bar { block() }  // 允许调用
}
```

---

#### 65. 带标签的break/continue


```java
// Java 用标签跳出多层循环
outer:
for (int i = 0; i < 10; i++) {
    for (int j = 0; j < 10; j++) {
        if (condition) break outer;
    }
}
```

**Kotlin:**

```kotlin
// Kotlin 用标签
loop@ for (i in 1..10) {
    for (j in 1..10) {
        if (condition) break@loop
        if (condition) continue@loop
    }
}

// return配合标签
fun foo() {
    list.forEach label@{
        if (it == 0) return@label  // 跳出lambda而非函数
        println(it)
    }
    println("After forEach")
}
```

---

## 总结：Kotlin核心优势


```
┌─────────────────────────────────────────────────────────────────┐
│                    Kotlin相对Java的优势                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. 空安全       → 编译期消除NPE                                  │
│  2. 数据类      → 自动生成样板代码                                 │
│  3. 扩展函数    → 无需继承即可增强类功能                            │
│  4. Lambda      → 更简洁的函数式编程                              │
│  5. 默认参数    → 减少方法重载                                    │
│  6. 协程        → 轻量级并发，比线程高效                           │
│  7. 密封类      → 类型安全枚举                                    │
│  8. 表达式      → if/when/try可返回值                             │
│  9. 伴生对象    → 替代静态成员                                    │
│ 10. 只读集合    → 不可变数据，提升可靠性                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

