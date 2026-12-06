Rust编程语言学习心得备忘
----------------
## What's new?

Rust 1.65.0 稳定版发布，泛型关联类型 ([GATs](https://github.com/rust-lang/rust/pull/96709/)) 正式稳定

[The Rust Programming Language - The Rust Programming Language](https://doc.rust-lang.org/book/index.html)


## 一些教程
[Comprehensive Rust ](https://github.com/google/comprehensive-rust) google推出的rust教程。

[rust-course](https://github.com/sunface/rust-course)  这个教程特别好，上面的Google的教程有点太简洁了，不够细。

## 类型的大小

我感觉要理解Rust，一定要理解**类型的大小**也就是size，对rust来说是非常重要的。为了让类型的大小在编译期可知，rust做了好多工作。

## 5.1 Expressions vs. Statements

从根本上来说，rust是基于expression的一门语言。它只有两种类型的statement，其它的全是expression。

那 Expressions和Statements有什么区别？ Expressions有返回值而Statements没有。

在大多数的语言里`if`是Statement，没有返回值。因此 let x = if ...这样的语句没有意义。但是在Rust里，`if`是Expression,可以有返回值，可以用它来初始化变量。

赋值语句（Rust术语叫bindings）是Rust的两种Statement里的一种，准确地说是`声明语句`。目前为止，let是我们见到的唯一的`声明语句`，那我们就再多说点。

在大多数的语言里，变量赋值是可以写成Expressions的，如：

```js
x = y = 5;
```

在Rust语言里，用let赋值的语句是Statement，下面的代码会产生一个编译错误：

```rust
let x = (let y = 5i); // expected identifier, found keyword `let`
```

编译器告诉我们，它需要一个Expression，但发现了一个let开头的Statement.

注意：给已经初始化过的变量赋值（如：y = 5i），仍然是Expression，尽管它的返回值不是那么常用。不像C语言，在C语言里赋值语句返回的是被赋的值，y = 5i，返回值是5i。在Rust里，它的返回值是unit type()，这个我们接下来会详细解释。

Rust里的另外一种的Statement叫`expression statement`(真头大;))。它的作用是把任何的expression转成statement。实际上，Rust的语法是一个接一个的statement的。这意味着你要用分号`;`来分隔一个个的Expression。这也意味着你要像写其它语言的代码一样，在每行的后面跟一个分号`;`，在接下来的你看到Rust代码里，几乎每一行都以分号`;`结尾。

为什么我们要说*几乎每一行*？

```rust
let x = 5i;

let y: int = if x == 5i { 10i } else { 15i };
```

我声明y为int类型，我期望它会被赋个int。

这样写结果就不一样了，无法编译了：

```rust
let x = 5i;

let y: int = if x == 5i { 10i; } else { 15i; };
```

请注意，我们在10和15后面加了一个分号`;`，Rust会给我们报下面的错误：

```
error: mismatched types: expected `int` but found `()` (expected int but found ())
```

我们想要一个Int，却发现一个`()`,`()`读做`unit`，是Rust的一种特殊类型。因为是不同的类型，所以上面的代码会报错。
还记得我们是怎么说的吗？Statement不能返回值？`unit`就是用来处理这种情况的。分号`;`把Expression的求值的结果抛弃掉，返回`unit类型，这样就实现了把任何的Expression转成了Statement。

# 5.2 Function

需要注意的是rust有一种叫`Diverging functions`的函数，它不返回值。

```rust
fn diverges() -> ! {
    panic!("This function never returns!");
}
```

因为这个函数会引发一个crash，所以它永远不会返回，所以它的返回值只是摆设了，Rust给它一个标识`!`。`Diverging functions`可以用于任何类型，这个设计真奇怪。

```rust
let x: i32 = diverges();
let x: String = diverges();
```

## 5.12 Struct

跟其它语言的没有什么太大区别，有两个地方要注意`Tuple structs`和`Unit-like structs`

**Tuple structs**

一种混杂了tuple和struct的数据结构。先看看定义吧

```rust
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);

struct Point1 { x:i32, y:i32};
```

跟tuple比，它是有名字的。跟struct比，它没有field,而且是用圆括号()不是用花括号{}来定义body。

有种情况下它非常有用，那tuple struct只有一个field的时候。我们管它叫`新类型`模式。
效果相当于C语言里的typedef或宏,其它语言里的type alias.

```rust
struct Inches(i32);

let length = Inches(10);

let Inches(integer_length) = length;
println!("length is {} inches", integer_length);
```

还有一种特殊的struct叫`Unit-like structs`,它就是只有名字，没有任何field的struct.

```rust
struct Electron;
```

它定义了一个新类型。什么情况下会用到它呢？
有些library会要求创建一个struct，然后实现xxx,yyy等trait。如果你的struct里没有什么数据可存的，就可以定义一个这样的struct.

## 5.13 enum

Rust的enum跟其它语言不太一样。它的每一个变体都可以关联数据，它的变体的定义语法非常像struct的定义语法。

```rust
enum Message {
    Quit,                            // 像unit-like struct
    ChangeColor(i32, i32, i32),      // 像tuple struct
    Move { x: i32, y: i32 },         // 这就是一个struct
    Write(String),                   // 另一个tuple struct.
}
```

跟C语言enum太不一样了，跟java的enum也差别很大。它更像是一个小的namespace,里面有着几个类（struct等）。

主要用在match语句中比较多。

其它没什么了。

## 5.14 Match

Rust没有switch，它用了match来代替switch。当然match的功能要比switch强大多了。

```rust
let x = 5;

match x {
    1 => println!("one"),
    2 => println!("two"),
    3 => println!("three"),
    4 => println!("four"),
    5 => println!("five"),
    _ => println!("something else"),
}
```

`match` enforces ‘exhaustiveness checking’.强制进行全面检查，要求所有的可能性都要考虑到。

如果我们把上面代码里的`_`这个分支去掉，就会报错，Rust会认为你没有考虑所有的可能性。

## 5.23 Trait Objects

Rust里区分`static dispatch`和`dynamic dispatch`.

`static dispatch` 相当于用类来调用方法，而`dynamic dispatch`相当于通过接口来调用方法。

```rust
trait Foo {
    fn method(&self) -> String;
}
//We’ll also implement this trait for u8 and String:

impl Foo for u8 {
    fn method(&self) -> String { format!("u8: {}", *self) }
}

impl Foo for String {
    fn method(&self) -> String { format!("string: {}", *self) }
}
```

Foo是一个trait，u8和String 相当于是实现了这个trait的类。

先来看`static dispatch` 。

```rust
//注意参数不是&或Box<T>
fn do_something<T: Foo>(x: T) {
    x.method();
}

fn main() {
    let x = 5u8;
    let y = "Hello".to_string();

    do_something(x);
    do_something(y);
}
```

**dynamic dispatch**

```rust
fn do_something(x: &Foo) {
    x.method();
}

fn main() {
    let x = 5u8;
    do_something(&x as &Foo);
}
```

or by coercing:

```rust
fn do_something(x: &Foo) {
    x.method();
}

fn main() {
    let x = "Hello".to_string();
    do_something(&x);
}
```

上面函数do_something的参数是&Foo,是一个引用。这很关键，这就会使用dynamic dispatch。

具体实现区别涉及到指针和vtable等,请看官方文档。（有时间补充上）

## 5.24 Closures 闭包

有一种是stack closure,是在栈上的closure。

```rust
fn factory() -> (Fn(i32) -> Vec<i32>) {
    let vec = vec![1, 2, 3];

    |n| vec.push(n)
}

let f = factory();

let answer = f(4);
assert_eq!(vec![1, 2, 3, 4], answer);
```

## Borrow 和 AsRef

Choose Borrow when you want to abstract over different kinds of borrowing, or when you’re building a datastructure that treats owned and borrowed values in equivalent ways, such as hashing and comparison.
当你想`owned`和`borrowed`的值同样对待时，比如在设计你的函数参数时，你就要用Borrow.

Choose AsRef when you want to convert something to a reference directly, and you’re writing generic code.

## 5.8 Ownership

rust的ownership系统是它区别与其它语言的最主要的特征。只有理解了ownership系统，才能真正算是入门。

Variable bindings have a property in Rust: they ‘have ownership’ of what they’re bound to. This means that when a binding goes out of scope, the resource that they’re bound to are freed. For 

Rust的绑定变量有一个属性：获得它所绑定资源的所有权。这意味着当绑定变量超出作用域时，它所绑定资源的资源就会释放。

```rust
fn foo() {
    let v = vec![1, 2, 3];
}
```

绑定变量v的作用域是函数foo的函数体，创建v时，先会在栈上分配空间来保存v这个变量 ，然后会在堆上分配空间以保存它的3个元素。当v超出作用域时，Rust会清除栈和堆上这些资源。

有一点要注意：**Rust确保有且只有一个变量绑定到给定的资源**。

```rust
let v = vec![1, 2, 3];  //创建一个vector,并绑定到一个变量

let v2 = v;   //把它赋给另一个变量。

println!("v[0] is: {}", v[0]);   //使用原来的那个绑定变量。
```

运行上面的代码会报错。

```
error: use of moved value: `v`
println!("v[0] is: {}", v[0]);
```

```
let v2= v;
```

这行代码是把v赋给v2,它们都指向同一个vector，这违反了Rust安全承诺。所以在这个赋值后Rust不允许再使用变量v。在编译器优化时，可以会把它释放掉。看起来就像v的所有都转移(move)到v2了。

下面我们再看一个例子，这回我们把类型从vector换成i32.

```rust
let v  = 1;

let v2 = v;

println!("v is: {}", v);
```

 这个代码就可以运行，为什么？因为这个例子里v的类型是i32，它实现了`Copy` trait，所以`let v2 = v;`这行代码执行时，rust会把v的值深度copy一份，然后给v2，所以v在赋值后可以用的。
 v2和v拥有不同的资源，分别是各自资源的owner。

**move还是copy ?**

当一个局部变量用做右值时，它可能会被move或copy，取决于它的类型，如果它实现了`Copy`这个trait，那它就会被copied，否则就会被moved. 

```rust
let v = vec![1, 2, 3];

let v2 = v;
```

vector没有实现`Copy` trait，所以在赋值后`v`就不可以用了。

如果我们写了一个函数，以vector为参数，为了能让函数调用后原来的变量能正常使用，我们必须手动归还这个ownership。

```rust
fn foo(v1: Vec<i32>, v2: Vec<i32>) -> (Vec<i32>, Vec<i32>, i32) {
    // do stuff with v1 and v2

    // hand back ownership, and the result of our function
    (v1, v2, 42)
}

let v1 = vec![1, 2, 3];
let v2 = vec![1, 2, 3];

let (v1, v2, answer) = foo(v1, v2); //调用并归还
```

这简直太变态，无法接受啊！     

所以rust引入了`borrowing` 来解决这个问题。

## 5.9 References and Borrowing

在Ownership一节，我们给出了一个手动归还Ownership例子，手动归还实在太不方便。

Rust使用`reference` 来解决这个问题。这是reference版本的。

```rust
fn foo(v1: &Vec<i32>, v2: &Vec<i32>) -> i32 {
    // do stuff with v1 and v2

    // return the answer
    42
}

let v1 = vec![1, 2, 3];
let v2 = vec![1, 2, 3];

let answer = foo(&v1, &v2);

// we can use v1 and v2 here!
```

reference是什么？官方文档是这样解释的。

```
We call the &T type a ‘reference’, and rather than owning the resource, it borrows ownership.
```

borrow,借，也就是所有权是没变的。我借你的书看，书还是你的（所有权归你），但是我现在在用它。
引用也是这个意思,引用可以使用资源，但是不拥有所有权。

默认的References不可变的，跟绑定一样.

```rust
fn foo(v: &Vec<i32>) {
     v.push(5);
}

let v = vec![];

foo(&v);
```

会报错：

```
error: cannot borrow immutable borrowed content `*v` as mutable
v.push(5);
^
```

不可变的引用，不能修改资源的内容。如果要修改资源的内容，我们先取得`可变引用`。

```rust
let mut x = 5;
{
    let y = &mut x;
    *y += 1;
}
println!("{}", x);
```

x的值被修改了。你会奇怪，我们为什么要把修改的代码放在{}块里。如果我们把这两个花括号去掉会报错。

```
error: cannot borrow `x` as immutable because it is also borrowed as mutable
    println!("{}", x);
                   ^
note: previous borrow of `x` occurs here; the mutable borrow prevents
subsequent moves, borrows, or modification of `x` until the borrow ends
        let y = &mut x;
                     ^
note: previous borrow ends here
fn main() {

}
```

为什么？
我们先来说说Rust对references规定吧。

1. 所有的引用的作用域必须小于所有者(owner)的作用域。
2. 你可以有多个不可变的引用(&T)，但
3. 同时只能有一个可变的引用(&mut T)

Here’s the rules about borrowing in Rust:

First, any borrow must last for a smaller scope than the owner.     

Second, you may have one or the other of these two kinds of borrows, but not both at the same time:

* 0 to N references (&T) to a resource.
* exactly one mutable reference (&mut T)

我们还是举例子来说明吧。

第一种情况，两个 immutable reference.

```rust
fn main() {
    let x = 5;


    let z = & x;
    let y = & x;
    println!("y: {},z:{}",y,z);

}
```

这种情况是OK的。

一个 immutable reference和mutable reference的情况。

```rust
fn main() {
    let mut x = 5;


    let z = & x;
    let y = &mut x;
    println!("y: {},z:{}",y,z);

}
```

会报错：

```
cannot borrow `x` as mutable because it is also borrowed as immutable,the immutable borrow prevents subsequent moves or mutable borrows of `x` until the borrow ends.
```

我们先borrow一个mutable reference然后再borrow一个immutable的可以吗？

```rust
fn main() {
    let mut x = 5;

    let y = &mut x;
    let z = & x;
    println!("y: {},z:{}",y,z);

}
```

你会发现结果是一样的。

在一个scope里，可能多个immutable borrow，但是一旦有mutable borrow就不一样了。immutable borrow和mutable borrow在同一个scope里不能同时存在。也就是官方文档里说的：`but not both at the same time`。

我们再来看上边的例子:

```rust
let mut x = 5;

let y = &mut x;    // -+ 可变引用 y 开始生效
                   //  |
*y += 1;           //  |
                   //  |
println!("{}", x); // -+ - 试图使用原来的可变绑定
                   // -+ 可变引用 y 离开作用域
```

我们无法在可变引用y的作用域里使用x. 因为它违反了同时只能有一个可变引用的这条规则。

了解了引用我们下面再来学习Liftetime.

# Lifetime

Lifetime是刚接触rust时特别容易产生迷惑的一个概念，所以我在这里花了比较大的篇章来说明它，基于我自己的理解，希望能给大家讲明白。

在上一节里我们讲了引用和借用
把资源的引用借给他人使用其结果可能会很复杂。假如：

1. 我有一个资源
2. 我把这个资源的引用借给你
3. 我释放这个资源(我不关心你那儿还有一个引用，因为我是这个资源的owner,我有权释放它)。然后
4. 你要使用这个引用。

第4步，当你使用引用时，它所指向的资源已经不在了！这将导致不可预知的问题。

如何避免上述情况的发生？

一种解决方案就是: 当还有一个指向资源的引用存在时，资源就不能被释放。 没有指向资源的引用时，才能释放它。

这个方案下第3步就不会释放资源,第4步就是安全的。

在这种情况下资源怎么释放呢？有两种方案，引用计数(ARC)和垃圾回收器GC. Objective-C和Swift使用的是ARC,java和.net使用的是GC.

rust没有使用ARC也没有使用GC.  onwer使用完了资源（通常是owner超出作用范围自动销毁）就会释放资源。

那第4步怎么办？

Rust使用某种机制来保证第4步不会发生！

你会说怎么不会发生？ 我代码就要这样写，那当然会发生啊，比如：

```rust
struct Foo {
    f:Box<i32>,
}

fn main() {
    let y : &Foo;

    {
        let mut x = Foo{f : Box::new(18)};   // 这相当于第1步,获得资源。

        y = &x;                              // 这相当于第2步， 借出 reference.
    }                                        // 这相当于第3步 onwer超出作用范围，释放资源

    println!("{}",y.f);                      // 这相当于第4步。 通过reference来使用资源。

}
```

好像第4步发生了呀。 不好意思，这段代码无法成功编译。Rust compiler会检查引用的lifetime和
owner的lifetime。它发现引用的生命期比资源的owner的长时，它编译时就报错了，根本就不会到
运行这一步。所以第4步是不会发生的。

因此在Rust里，你必须在owner释放资源之前使用它(借出)的引用。就也是上述的第4步应该发生在第3步之前。

1  我有一个资源

2  我把这个资源的引用借给你

4  你使用这个引用。

3  我释放这个资源。

上述的代码如果用java或swift来实现肯定可以编译通过。 我们已经习惯写这样的代码了，我们理所当然
地认为这样的代码可以运行。但是在rust里，你不能这样写代码，因为rust不允许你这样写。

如何保证第4步发生在第3步之前呢？rust是通过**保证资源owner活得比它的任何一个引用更长来实现的。**

Rust的ownership系统通过叫`lifetime`的概念来实现。

```
The ownership system in Rust does this through a concept called lifetimes, which describe the scope that a reference is valid for.
```

下面我们举些例子来说明lifetime,在这之前，请记住：**有引用才有lifetime,lifetime是跟引用关联的**.

```rust
struct Foo {
    f : Box<i32>,
}

struct Bar {
    foo : &Foo,  //struct包含引用，就必须明确指定lifetime.
}

fn main() {
    let mut a = Foo {f: Box::new(14)};

    let y : &Foo;

    {
        let x = &a;
        y = x;
    }
    a.f = Box::new(1);
    println!("{}" ,  a.f);
}
```

上面的代码会在第2个struct: Bar 处报错`error: missing lifetime specifier`。而第1个struct  Foo就不报错这个错误，因为它没有用包含引用。

好，我们现在给它加上lifetime。

```rust
struct Foo {
    f : Box<i32>,
}

struct Bar<'a> {
    foo : &'a Foo
}

fn main() {
    let mut a = Foo {f: Box::new(14)};

    let y : &Foo;

    {
        let x = &a;
        y = x;
    }
    a.f = Box::new(1);
    println!("{}" ,  a.f);
}
```

OK,可以编译通过了。

很多人会被`Bar<'a>`和`foo : &'a Foo`里面的`'a`搞懵了，不明白它是干什么的，它如何起作用．

`'a` 是`Named lifetime`,中文可译为`带名生命期`。它实际上是告诉编译器，struct Bar有引用，这个引用的lifetime我们把它命名为：a.

做为开发人员我们不用关心`'a`是怎么生效的。因为我们不会直接用到它。开发人员要就做的就是给引用加上一个带名生命期。然后由编译器来使用它。

当我们的struct包含了一个引用，那我们**struct的实例不能比它包含的引用活得更长**。

如果不能理解这句话，请翻到前面看开头的那个４步的说明．

那什么是lifetime ? lifetime是rust用来度量引用生命期的一个辅助标识。编译器用它来计算引用的寿命有多长。  很多人认为`lifetime`这个词选择不太好，容易产生误解[1]。

`'a`这种东西只是用来计算生命期的标识，好理解了吧？

下面我们看一个struct包含多个引用时的情况,这时`带名生命期`的作用就更容易理解。

```rust
struct Foo {
    f : Box<i32>,
}

struct Bar<'a,'b> {
    foo : &'a Foo,
    doo : &'b Foo
}

fn main() {
    let mut a = Foo {f: Box::new(14)};

    let d : &Foo;

    { // block1
        let mut b = Foo {f: Box::new(13)};

        let bar = Bar{ foo : &a,doo : &b};
        println!("{}" ,  bar.foo.f);

        d = bar.foo;
    } // end of block1

    //a.f = Box::new(1);
    println!("{}" ,  d.f);
}
```

首先如果一个struct有多个引用，那它的实例的寿命只能和最短命的那个引用一样长。 a的寿命是整个main函数，而b的寿命是block1,
所以bar的寿命只能是block1。

如果我们把block1的最后一行改成:

```rust
d = bar.doo;
```

就会无法编译:

```rust
struct Foo {
    f : Box<i32>,
}

struct Bar<'a,'b> {
    foo : &'a Foo,
    doo : &'b Foo
}

fn main() {
    let mut a = Foo {f: Box::new(14)};

    let d : &Foo;

    { // block1
        let mut b = Foo {f: Box::new(13)};

        let bar = Bar{ foo : &a,doo : &b};
        println!("{}" ,  bar.foo.f);

        d = bar.doo;
    } // end of block1

    //a.f = Box::new(1);
    println!("{}" ,  d.f);
}
```

好，接下来我们看看lifetime和函数的关系。

```rust
struct Foo {
    f : Box<i32>,
}

fn test(a : &Foo,b : &Foo) -> &Foo {
    println!("a : {} - b : {}",a.f,b.f);
    b;
}

fn main() {
    let  a = Foo {f: Box::new(14)};


    let  b = Foo {f: Box::new(13)};
    //println!("{}" ,  bar.foo.f);
    test(&a,&b);
}
```

函数test有两个类型为&Foo，无需为这个函数显式指定lifetime。如果函数返回一个引用，则必须为函数显式指定lifetime。

我们修改代码，让函数返回一个引用，我们先不给它加lifetime，看看编译器提示什么．

```rust
struct Foo {
    f : Box<i32>,
}

fn test(a : &Foo,b : &Foo) -> &Foo {
    println!("a : {} - b : {}",a.f,b.f);
    b;
}

fn main() {
    let  a = Foo {f: Box::new(14)};


    let  b = Foo {f: Box::new(13)};
    //println!("{}" ,  bar.foo.f);
    test(&a,&b);
}
```

```
<anon>:5:31: 5:35 error: missing lifetime specifier [E0106]
<anon>:5 fn test(a : &Foo,b : &Foo) -> &Foo {
                                       ^~~~
<anon>:5:31: 5:35 help: this function's return type contains a borrowed value, but the signature does not say whether it is borrowed from `a` or `b`
error: aborting due to previous error
playpen: application terminated with error code 101
```

我们的函数返回了一个引用，px 有两引用类参数，编译器不知道返回的引用是从哪个参数借来的．所以时我们必须显式指定lifetime．

```rust
fn test<'a> (a : &Foo,b : &'a Foo) -> &'a Foo {
    println!("a : {} - b : {}",a.f,b.f);
    b
}
```

可不可以返回值的lifetime与参数的不相关呢？

```rust
fn test<'a,'b> (a : &Foo,b : &'a Foo) -> &'b Foo ;
```

上面的函数可能实现吗？如何从函数里面返回一个带新的lifetime的引用？在函数里新创建一个Foo?这样它就有了一个新的lifetime？
问题是函数体内创建的实例会在函数返回时销毁，引用就会失效．

```rust
fn test<'a,'b> (a : &Foo,b : &'a Foo) -> &'b Foo {
    println!("a : {} - b : {}",a.f,b.f);
    &Foo{f : Box::new(12)}
}
```

可以看出来**函数返回值的lifetime一定是跟某个参数的一致的**．

函数返回一个引用时必须显示指定lifetime，因为这个返回的引用__延长了引用生命期__.

没有返回值的函数也能延长引用的生命期．

```rust
struct Foo {
    f : Box<i32>,
}

struct Link<'a> {
    link: &'a Foo,
}

fn store_foo<'a> (x: &mut Link<'a>, y: &'a Foo) {
    x.link = y;
}

fn main() {
    let a = Foo{f : Box::new(1)};

    let x = &mut Link{ link : &a };

    if false {
        let b = Foo { f: Box::new(2) };

        store_foo(x, &b);  //在这里试图延长b的引用的生命期，但是b会在if块后销毁，&b就会成为野引用，所以这行代码无法编译．
    }
}
```

Rust的Borrow和Lifetime虽然有一点难理解，但请相信，一旦弄懂并开始coding,你会爱上它，：D。



```rust
// 对应 C++ 的 CloseAudioChannel
pub fn close_audio_channel(&mut self) {
	// take() 方法会取出 Some(value) 中的 value，并留下 None
	// 当取出的 Box<EspWebSocketClient> 离开这个作用域时，
	// 它的 Drop trait 会被调用，从而自动释放内存（等同于 delete）
	if let Some(ws) = self.websocket.take() {
		log::info!("Closing and dropping websocket client.");
		// 你甚至可以显式调用 drop，但通常没有必要，因为上面调用的是 take，所以其实是把拥有了它的所有权。
		// drop(ws);
	}
	// self.websocket 现在一定是 None
}
```

# 5.23 Trait Object

Trait Object其实是Trait指针。  有了多态就要动态dispatch,所以有了Trait Object.

Trait objects, like` &Foo or Bo<Foo>.`

```
A trait object can be obtained from a pointer to a concrete type that implements the trait by casting it (e.g. \&x as \&Foo) or coercing it (e.g. using \&x as an argument to a function that takes \&Foo).
```

其实它就是Trait指针嘛

## 一些参考资料

[1] [RFC: rename `lifetime` to `scope` ](https://github.com/rust-lang/rfcs/pull/431)

[Rust Borrow and Lifetimes](http://arthurtw.github.io/2014/11/30/rust-borrow-lifetimes.html)

[Rust by example](http://rustbyexample.com/)

[Move and Copied Types](http://doc.rust-lang.org/nightly/reference.html#moved-and-copied-types)

[Error Handling in Rust](http://blog.burntsushi.net/rust-error-handling/) 对rust错误处理讲得比较详细



## debug trait 

字符串格式化，可以写一篇博客。
https://doc.rust-lang.org/std/fmt/index.html




## fmt   格式化打印
Utilities for formatting and printing `String`s.

This module contains the runtime support for the [`format!`](https://doc.rust-lang.org/std/macro.format.html "macro std::format") syntax extension. This macro is implemented in the compiler to emit calls to this module in order to format arguments at runtime into strings.

### Usage

The [`format!`](https://doc.rust-lang.org/std/macro.format.html "macro std::format") macro is intended to be familiar to those coming from C’s `printf`/`fprintf` functions or Python’s `str.format` function.

Some examples of the [`format!`](https://doc.rust-lang.org/std/macro.format.html "macro std::format") extension are:

```
format!("Hello");                 // => "Hello"
format!("Hello, {}!", "world");   // => "Hello, world!"
format!("The number is {}", 1);   // => "The number is 1"
format!("{:?}", (3, 4));          // => "(3, 4)"
format!("{value}", value=4);      // => "4"
let people = "Rustaceans";
format!("Hello {people}!");       // => "Hello Rustaceans!"
format!("{} {}", 1, 2);           // => "1 2"
format!("{:04}", 42);             // => "0042" with leading zeros
format!("{:#?}", (100, 200));     // => "(
                                  //       100,
                                  //       200,
                                  //     )"
```

From these, you can see that the first argument is a format string. It is required by the compiler for this to be a string literal; it cannot be a variable passed in (in order to perform validity checking). The compiler will then parse the format string and determine if the list of arguments provided is suitable to pass to this format string.

To convert a single value to a string, use the [`to_string`](https://doc.rust-lang.org/std/string/trait.ToString.html#tymethod.to_string "ToString::to_string") method. This will use the [`Display`](https://doc.rust-lang.org/std/fmt/trait.Display.html "trait std::fmt::Display") formatting trait.

#### Positional parameters

Each formatting argument is allowed to specify which value argument it’s referencing, and if omitted it is assumed to be “the next argument”. For example, the format string `{} {} {}` would take three parameters, and they would be formatted in the same order as they’re given. The format string `{2} {1} {0}`, however, would format arguments in reverse order.

Things can get a little tricky once you start intermingling the two types of positional specifiers. The “next argument” specifier can be thought of as an iterator over the argument. Each time a “next argument” specifier is seen, the iterator advances. This leads to behavior like this:

```
format!("{1} {} {0} {}", 1, 2); // => "2 1 1 2"
```


The internal iterator over the argument has not been advanced by the time the first `{}` is seen, so it prints the first argument. Then upon reaching the second `{}`, the iterator has advanced forward to the second argument. Essentially, parameters that explicitly name their argument do not affect parameters that do not name an argument in terms of positional specifiers.

A format string is required to use all of its arguments, otherwise it is a compile-time error. You may refer to the same argument more than once in the format string.

#### Named parameters

Rust itself does not have a Python-like equivalent of named parameters to a function, but the [`format!`](https://doc.rust-lang.org/std/macro.format.html "macro std::format") macro is a syntax extension that allows it to leverage named parameters. Named parameters are listed at the end of the argument list and have the syntax:

```
identifier '=' expression
```

For example, the following [`format!`](https://doc.rust-lang.org/std/macro.format.html "macro std::format") expressions all use named arguments:

```
format!("{argument}", argument = "test");   // => "test"
format!("{name} {}", 1, name = 2);          // => "2 1"
format!("{a} {c} {b}", a="a", b='b', c=3);  // => "a 3 b"
```


If a named parameter does not appear in the argument list, `format!` will reference a variable with that name in the current scope.

```
let argument = 2 + 2;
format!("{argument}");   // => "4"

fn make_string(a: u32, b: &str) -> String {
    format!("{b} {a}")
}
make_string(927, "label"); // => "label 927"
```

It is not valid to put positional parameters (those without names) after arguments that have names. Like with positional parameters, it is not valid to provide named parameters that are unused by the format string.

### Formatting Parameters

Each argument being formatted can be transformed by a number of formatting parameters (corresponding to `format_spec` in [the syntax](https://doc.rust-lang.org/std/fmt/index.html#syntax)). These parameters affect the string representation of what’s being formatted.

The colon `:` in format syntax divides identifier of the input data and the formatting options, the colon itself does not change anything, only introduces the options.

```
let a = 5;
let b = &a;
println!("{a:e} {b:p}"); // => 5e0 0x7ffe37b7273c
```

#### Width

```
// All of these print "Hello x    !"
println!("Hello {:5}!", "x");
println!("Hello {:1$}!", "x", 5);
println!("Hello {1:0$}!", 5, "x");
println!("Hello {:width$}!", "x", width = 5);
let width = 5;
println!("Hello {:width$}!", "x");
```

This is a parameter for the “minimum width” that the format should take up. If the value’s string does not fill up this many characters, then the padding specified by fill/alignment will be used to take up the required space (see below).

The value for the width can also be provided as a [`usize`](https://doc.rust-lang.org/std/primitive.usize.html "primitive usize") in the list of parameters by adding a postfix `$`, indicating that the second argument is a [`usize`](https://doc.rust-lang.org/std/primitive.usize.html "primitive usize") specifying the width.

Referring to an argument with the dollar syntax does not affect the “next argument” counter, so it’s usually a good idea to refer to arguments by position, or use named arguments.

#### Fill/Alignment

```
assert_eq!(format!("Hello {:<5}!", "x"),  "Hello x    !");
assert_eq!(format!("Hello {:-<5}!", "x"), "Hello x----!");
assert_eq!(format!("Hello {:^5}!", "x"),  "Hello   x  !");
assert_eq!(format!("Hello {:>5}!", "x"),  "Hello     x!");
```

The optional fill character and alignment is provided normally in conjunction with the [`width`](https://doc.rust-lang.org/std/fmt/index.html#width) parameter. It must be defined before `width`, right after the `:`. This indicates that if the value being formatted is smaller than `width` some extra characters will be printed around it. Filling comes in the following variants for different alignments:

- `[fill]<` - the argument is left-aligned in `width` columns
- `[fill]^` - the argument is center-aligned in `width` columns
- `[fill]>` - the argument is right-aligned in `width` columns

The default [fill/alignment](https://doc.rust-lang.org/std/fmt/index.html#fillalignment) for non-numerics is a space and left-aligned. The default for numeric formatters is also a space character but with right-alignment. If the `0` flag (see below) is specified for numerics, then the implicit fill character is `0`.

Note that alignment might not be implemented by some types. In particular, it is not generally implemented for the `Debug` trait. A good way to ensure padding is applied is to format your input, then pad this resulting string to obtain your output:

```
println!("Hello {:^15}!", format!("{:?}", Some("hi"))); // => "Hello   Some("hi")   !"
```

#### Sign/`#`/`0`

```
assert_eq!(format!("Hello {:+}!", 5), "Hello +5!");
assert_eq!(format!("{:#x}!", 27), "0x1b!");
assert_eq!(format!("Hello {:05}!", 5),  "Hello 00005!");
assert_eq!(format!("Hello {:05}!", -5), "Hello -0005!");
assert_eq!(format!("{:#010x}!", 27), "0x0000001b!");
```

These are all flags altering the behavior of the formatter.

- `+` - This is intended for numeric types and indicates that the sign should always be printed. By default only the negative sign of signed values is printed, and the sign of positive or unsigned values is omitted. This flag indicates that the correct sign (`+` or `-`) should always be printed.
    
- `-` - Currently not used
    
- `#` - This flag indicates that the “alternate” form of printing should be used. The alternate forms are:
    
    - `#?` - pretty-print the [`Debug`](https://doc.rust-lang.org/std/fmt/trait.Debug.html "trait std::fmt::Debug") formatting (adds linebreaks and indentation)
    - `#x` - precedes the argument with a `0x`
    - `#X` - precedes the argument with a `0x`
    - `#b` - precedes the argument with a `0b`
    - `#o` - precedes the argument with a `0o`
    
    See [Formatting traits](https://doc.rust-lang.org/std/fmt/index.html#formatting-traits) for a description of what the `?`, `x`, `X`, `b`, and `o` flags do.
    
- `0` - This is used to indicate for integer formats that the padding to `width` should both be done with a `0` character as well as be sign-aware. A format like `{:08}` would yield `00000001` for the integer `1`, while the same format would yield `-0000001` for the integer `-1`. Notice that the negative version has one fewer zero than the positive version. Note that padding zeros are always placed after the sign (if any) and before the digits. When used together with the `#` flag, a similar rule applies: padding zeros are inserted after the prefix but before the digits. The prefix is included in the total width. This flag overrides the [fill character and alignment flag](https://doc.rust-lang.org/std/fmt/index.html#fillalignment).
    

#### Precision

For non-numeric types, this can be considered a “maximum width”. If the resulting string is longer than this width, then it is truncated down to this many characters and that truncated value is emitted with proper `fill`, `alignment` and `width` if those parameters are set.

For integral types, this is ignored.

For floating-point types, this indicates how many digits after the decimal point should be printed.

There are three possible ways to specify the desired `precision`:

1. An integer `.N`:
    
    the integer `N` itself is the precision.
    
2. An integer or name followed by dollar sign `.N$`:
    
    use format _argument_ `N` (which must be a `usize`) as the precision.
    
3. An asterisk `.*`:
    
    `.*` means that this `{...}` is associated with _two_ format inputs rather than one:
    
    - If a format string in the fashion of `{:<spec>.*}` is used, then the first input holds the `usize` precision, and the second holds the value to print.
    - If a format string in the fashion of `{<arg>:<spec>.*}` is used, then the `<arg>` part refers to the value to print, and the `precision` is taken like it was specified with an omitted positional parameter (`{}` instead of `{<arg>:}`).

For example, the following calls all print the same thing `Hello x is 0.01000`:

```
// Hello {arg 0 ("x")} is {arg 1 (0.01) with precision specified inline (5)}
println!("Hello {0} is {1:.5}", "x", 0.01);

// Hello {arg 1 ("x")} is {arg 2 (0.01) with precision specified in arg 0 (5)}
println!("Hello {1} is {2:.0$}", 5, "x", 0.01);

// Hello {arg 0 ("x")} is {arg 2 (0.01) with precision specified in arg 1 (5)}
println!("Hello {0} is {2:.1$}", "x", 5, 0.01);

// Hello {next arg -> arg 0 ("x")} is {second of next two args -> arg 2 (0.01) with precision
//                          specified in first of next two args -> arg 1 (5)}
println!("Hello {} is {:.*}",    "x", 5, 0.01);

// Hello {arg 1 ("x")} is {arg 2 (0.01) with precision
//                          specified in next arg -> arg 0 (5)}
println!("Hello {1} is {2:.*}",  5, "x", 0.01);

// Hello {next arg -> arg 0 ("x")} is {arg 2 (0.01) with precision
//                          specified in next arg -> arg 1 (5)}
println!("Hello {} is {2:.*}",   "x", 5, 0.01);

// Hello {next arg -> arg 0 ("x")} is {arg "number" (0.01) with precision specified
//                          in arg "prec" (5)}
println!("Hello {} is {number:.prec$}", "x", prec = 5, number = 0.01);
```

While these:

```
println!("{}, `{name:.*}` has 3 fractional digits", "Hello", 3, name=1234.56);
println!("{}, `{name:.*}` has 3 characters", "Hello", 3, name="1234.56");
println!("{}, `{name:>8.*}` has 3 right-aligned characters", "Hello", 3, name="1234.56");
```

print three significantly different things:

```
Hello, `1234.560` has 3 fractional digits
Hello, `123` has 3 characters
Hello, `     123` has 3 right-aligned characters
```

When truncating these values, Rust uses [round half-to-even](https://en.wikipedia.org/wiki/Rounding#Rounding_half_to_even), which is the default rounding mode in IEEE 754. For example,

```
print!("{0:.1$e}", 12345, 3);
print!("{0:.1$e}", 12355, 3);
```

Would return:

```
1.234e4
1.236e4
```

#### Localization

In some programming languages, the behavior of string formatting functions depends on the operating system’s locale setting. The format functions provided by Rust’s standard library do not have any concept of locale and will produce the same results on all systems regardless of user configuration.

For example, the following code will always print `1.5` even if the system locale uses a decimal separator other than a dot.

```
println!("The value is {}", 1.5);
```

### Escaping

The literal characters `{` and `}` may be included in a string by preceding them with the same character. For example, the `{` character is escaped with `{{` and the `}` character is escaped with `}}`.

```
assert_eq!(format!("Hello {{}}"), "Hello {}");
assert_eq!(format!("{{ Hello"), "{ Hello");
```

### Syntax

To summarize, here you can find the full grammar of format strings. The syntax for the formatting language used is drawn from other languages, so it should not be too alien. Arguments are formatted with Python-like syntax, meaning that arguments are surrounded by `{}` instead of the C-like `%`. The actual grammar for the formatting syntax is:

```
format_string := text [ maybe_format text ] *
maybe_format := '{' '{' | '}' '}' | format
format := '{' [ argument ] [ ':' format_spec ] [ ws ] * '}'
argument := integer | identifier

format_spec := [[fill]align][sign]['#']['0'][width]['.' precision][type]
fill := character
align := '<' | '^' | '>'
sign := '+' | '-'
width := count
precision := count | '*'
type := '?' | 'x?' | 'X?' | 'o' | 'x' | 'X' | 'p' | 'b' | 'e' | 'E'
count := parameter | integer
parameter := argument '$'
```

In the above grammar,

- `text` must not contain any `'{'` or `'}'` characters,
- `ws` is any character for which [`char::is_whitespace`](https://doc.rust-lang.org/std/primitive.char.html#method.is_whitespace "method char::is_whitespace") returns `true`, has no semantic meaning and is completely optional,
- `integer` is a decimal integer that may contain leading zeroes and must fit into an `usize` and
- `identifier` is an `IDENTIFIER_OR_KEYWORD` (not an `IDENTIFIER`) as defined by the [Rust language reference](https://doc.rust-lang.org/reference/identifiers.html).

### Formatting traits

When requesting that an argument be formatted with a particular type, you are actually requesting that an argument ascribes to a particular trait. This allows multiple actual types to be formatted via `{:x}` (like [`i8`](https://doc.rust-lang.org/std/primitive.i8.html "primitive i8") as well as [`isize`](https://doc.rust-lang.org/std/primitive.isize.html "primitive isize")). The current mapping of types to traits is:

- _nothing_ ⇒ [`Display`](https://doc.rust-lang.org/std/fmt/trait.Display.html "trait std::fmt::Display")
- `?` ⇒ [`Debug`](https://doc.rust-lang.org/std/fmt/trait.Debug.html "trait std::fmt::Debug")
- `x?` ⇒ [`Debug`](https://doc.rust-lang.org/std/fmt/trait.Debug.html "trait std::fmt::Debug") with lower-case hexadecimal integers
- `X?` ⇒ [`Debug`](https://doc.rust-lang.org/std/fmt/trait.Debug.html "trait std::fmt::Debug") with upper-case hexadecimal integers
- `o` ⇒ [`Octal`](https://doc.rust-lang.org/std/fmt/trait.Octal.html "trait std::fmt::Octal")
- `x` ⇒ [`LowerHex`](https://doc.rust-lang.org/std/fmt/trait.LowerHex.html "trait std::fmt::LowerHex")
- `X` ⇒ [`UpperHex`](https://doc.rust-lang.org/std/fmt/trait.UpperHex.html "trait std::fmt::UpperHex")
- `p` ⇒ [`Pointer`](https://doc.rust-lang.org/std/fmt/trait.Pointer.html "trait std::fmt::Pointer")
- `b` ⇒ [`Binary`](https://doc.rust-lang.org/std/fmt/trait.Binary.html "trait std::fmt::Binary")
- `e` ⇒ [`LowerExp`](https://doc.rust-lang.org/std/fmt/trait.LowerExp.html "trait std::fmt::LowerExp")
- `E` ⇒ [`UpperExp`](https://doc.rust-lang.org/std/fmt/trait.UpperExp.html "trait std::fmt::UpperExp")



# Cargo


### 查看一个包的文档
```
cargo doc --open --package mipidsi
```


### **分析和诊断编译瓶颈**
from  https://www.cnblogs.com/gyc567/p/19153844

- **使用 `cargo build --timings`**  
    生成编译时间报告，分析哪些 crate 或模块耗时最多：
    
    ```bash
     cargo build --timings
    ```
    
    打开生成的 `cargo-timing.html` 查看详细报告。
    
- **分析依赖图**  
    使用 `cargo-tree` 检查依赖树，找出可能导致编译缓慢的大型依赖：
    
    ```bash
    cargo install cargo-tree
    cargo tree
    ```
    
- **启用编译器诊断**  
    设置 `RUSTFLAGS` 启用详细日志，分析编译器行为：
    
    ```bash
    export RUSTFLAGS="--emit=mir -Ztime-passes"
    ```




# Rust 宏

Kleene star 克林星号

`unwrap`
`Rc<T> and Arc<T>`





# unsafe

Code using unsafe has less restrictions than normal code does.

有两种应用场景

**1 标识函数为unsafe**

```rust
unsafe fn danger_will_robinson() {
    // scary stuff 
}
```

All functions called from FFI must be marked as unsafe, for example.

**2 unsafe块**   

```rust
unsafe {
    // scary stuff
}
```

In both unsafe functions and unsafe blocks, Rust will let you do three things that you normally can not do. Just three. Here they are:

1. Access or update a static mutable variable.
2. Dereference a raw pointer.
3. Call unsafe functions. This is the most powerful ability.

# 错误处理

Option,Result,Some,None.这些是要了解的

## blocking waiting for file lock on package cache卡住
1.出现问题的场景：

下载create出现timeout,之后更换了国内源下载create成功后,再次build或run时出现这个问题。

2.解决办法：

删除 ~/.cargo/.package-cache ，然后再次build或run

3. code

cd    ~/.cargo 
rm -f  .package-cache 



# Attributes

很奇怪，在The Rust programming language这本书中没有介绍Attributes，不过语言的reference里是有的。

[Attributes - The Rust Reference](https://doc.rust-lang.org/reference/attributes.html#attributes)
## String 和 str的区别
    主要是因为内存管理方式的不同。
[疯狂字符串](https://course.rs/difficulties/string.html)
[Exploring Strings in Rust](https://betterprogramming.pub/strings-in-rust-28c08a2d3130) 把string讲解得非常清楚



## Turbofish
https://doc.rust-lang.org/reference/glossary.html#turbofish


在您提供的 Rust 代码段中：

```rust
let _subscription = sys_loop.subscribe::<CustomEvent, _>(|event| {
        info!("[Subscribe callback] Got event: {event:?}");
    })?;
```

这里的 `::<CustomEvent, _>` 语法，通常被 Rust 社区昵称为 "turbofish"（涡轮鱼），它是一种显式地为函数或方法调用提供泛型类型参数的语法。

下面我们来分解这个语法，并解释双冒号 `::` 在这里的作用。

### Turbofish `::<>` 语法的含义

这个语法主要用于解决编译器无法自动推断出泛型类型时的歧义。

1.  **泛型函数/方法**: `subscribe` 方法是一个泛型方法。它的定义可能类似于：
    ```rust
    fn subscribe<T, F>(&self, callback: F) -> Result<Subscription, Error>
    where
        T: Event, // T 是一个泛型参数，代表事件类型
        F: Fn(T),   // F 是另一个泛型参数，代表回调闭包
    {
        // ...
    }
    ```
    这个方法需要知道两件事：
    *   `T`: 要订阅的事件类型是什么？
    *   `F`: 传入的回调闭包的具体类型是什么？

2.  **显式指定泛型参数**: `::<CustomEvent, _>` 的作用就是告诉编译器：
    *   第一个泛型参数 `T`，我们显式地指定为 `CustomEvent`。
    *   第二个泛型参数 `F`，我们使用 `_` (下划线) 作为占位符，让编译器自行推断。编译器可以通过你传入的闭包 `|event| { ... }` 的类型来准确地推断出 `F` 的类型。在许多情况下，显式写出闭包的类型是非常繁琐的，所以使用 `_` 很方便。

### 双冒号 `::` 在这里的作用

您说的很对，双冒号 `::` 通常是作为路径分隔符，用来访问模块、类型、或者关联函数/类型。例如 `std::collections::HashMap`。

在这个 "turbofish" 语法中，双冒号的用法可以理解为其基本语义的延伸，它起到**消除歧义**的作用，帮助解析器（Parser）区分**泛型参数**和**小于号 `<` 运算符**。

想象一下，如果没有 `::`，代码会是这样：
`sys_loop.subscribe<CustomEvent, _>(...)`

在某些复杂的表达式中，Rust 的解析器可能会把 `<` 误解为“小于”比较运算符。例如 `foo < a, b > (c)` 可能会被解析成 `(foo < a)` 和 `(b > c)` 两个比较操作。

为了从语法上明确地告诉编译器，这里的 `<...>` 不是一个比较操作，而是用于实例化泛型参数的，Rust 引入了 `::<>` 这种语法。双冒号在这里作为一个明确的信号，表示“我们正在为接下来的方法调用(`subscribe`)提供泛型参数列表”。

所以，`::` 在这里**并不是有了一个全新的特殊含义**，它仍然与“路径”和“标识符”相关联，可以看作是**在方法调用路径上附加泛型参数**的一种明确方式。它将泛型参数与方法名紧密地关联起来，消除了可能的语法歧义。

### 总结

*   **`::<...>` (Turbofish)**: 这是一种在调用函数或方法时，显式指定泛型类型参数的语法。
*   **为什么需要它?**: 当编译器无法从上下文（例如函数参数或返回值）中自动推断出所有泛型类型时，就需要使用这种语法来明确指定。
*   **`::` 的角色**: 双冒号在这里是为了帮助解析器消除歧义，明确 `<...>` 是泛型参数列表，而不是小于/大于比较运算符。它将泛型参数绑定到 `subscribe` 这个方法上。
*   **`_` (下划线)**: 它是一个类型占位符，意思是“让编译器自己推断这个位置的类型”。

因此，您的这行代码的完整意思是：调用 `sys_loop` 上的 `subscribe` 方法，并明确告诉编译器，我要订阅的事件类型是 `CustomEvent`，而回调函数的具体类型请你自行推断。



# Arc\<Mutex\<EspWifi>> 如何传递给需要 &mut EspWifi 参数的函数

我们核心问题是怎么把Mutex中的 EspWifi 取出来。为什么一个`*`号就可以实现解引用？

**Gemini:**
这是一个非常棒的问题！这触及到了 Rust 中 **智能指针 (Smart Pointers)** 和 **Deref (解引用)** 特性的核心机制。

简单来说，`*`（星号）的作用是 **“剥壳”**。

让我们像剥洋葱一样，一层层拆解 `&mut *wifi_guard` 这个表达式，看看发生了什么：

### 1. 第一层：`wifi_guard` 是什么？
当你调用 `wifi.lock().unwrap()` 时，你拿到的**不是** `EspWifi` 本身，而是一个叫 **`MutexGuard`** 的东西。

*   **`MutexGuard`** 是一个智能指针（Smart Pointer）。
*   你可以把它想象成一个 **“临时通行证”** 或者 **“代理人”**。
*   它手里握着锁，只要它还活着，锁就不会释放。
*   **关键点**：它**包裹**着真正的数据 `EspWifi`，但它**不是** `EspWifi`。

### 2. 第二层：`*` (星号) 做了什么？—— “剥壳”
`*` 是 **解引用操作符 (Dereference Operator)**。

在 Rust 中，`MutexGuard` 实现了 `Deref` 和 `DerefMut` 这两个 Trait。这意味着它允许你用 `*` 去访问它内部包裹的数据。

当你写 `*wifi_guard` 时，Rust 会在底层执行类似这样的操作：
> “嘿，MutexGuard，我知道你只是个包装壳，请把你里面保护的那个 `EspWifi` 露出来给我看看。”

从类型推导的角度看：
*   `wifi_guard` 的类型是 `MutexGuard<EspWifi>`
*   `*wifi_guard` 的类型变成了 `EspWifi` (代表了那个具体的值)

### 3. 第三层：`&mut` 做了什么？—— “借用”
现在 `*wifi_guard` 已经把里面的 `EspWifi` 露出来了。

但是！**你不能直接把 `EspWifi` 拿走（Move）**。
因为 `EspWifi` 被锁在 `Mutex` 里面，`Mutex` 拥有它的所有权。如果你把它拿走了，`Mutex` 里面就空了，这是不允许的。

所以，我们需要用 `&mut` 来 **“借用”** 这个露出来的 `EspWifi`。

*   `&mut` 意思是：“我不要拿走它的所有权，我只要一个指向它的**可变引用**（指针）。”

### 总结：连起来看

`&mut *wifi_guard` 的完整动作流程是：

1.  **`wifi_guard`**: 拿到锁的卫兵。
2.  **`*`**: 命令卫兵：“把你保护的东西露出来！”（通过 `DerefMut` 特性，从 `MutexGuard` 变成了 `EspWifi` 的**位置**）。
3.  **`&mut`**: 对着那个露出来的东西说：“好的，我不拿走，我只在这个位置上操作一下。”

最终结果就是：你得到了一个 `&mut EspWifi` 类型，正好满足那个函数的参数要求。

---

### 额外的小知识：Rust 的“自动魔法” (Deref Coercion)

其实，在很多情况下，Rust 编译器非常聪明，它支持 **Deref Coercion (自动解引用)**。

如果你的函数签名明确写了需要 `&mut EspWifi`：

```rust
fn configure_wifi(wifi: &mut EspWifi) { ... }
```

你甚至不需要写星号，直接传 `&mut wifi_guard` 也是可以的：

```rust
let mut guard = wifi.lock().unwrap();

// 写法 A (显式，最严谨):
configure_wifi(&mut *guard); 

// 写法 B (隐式，Rust 编译器自动帮你做了 * 的动作):
configure_wifi(&mut guard); 
```

**为什么有时候必须写 `*`？**
当编译器无法自动推断出你需要解引用多少层，或者在某些复杂的泛型/宏场景下，自动推导失效时，你就需要显式地加上 `*` 来告诉编译器：“别猜了，我就是要里面的那个东西”。
