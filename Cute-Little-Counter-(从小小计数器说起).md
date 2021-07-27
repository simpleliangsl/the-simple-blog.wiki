解决现实问题的方法之一是将其映射到计算机世界，让我们在计算机的世界里创建一个小小模型：计数器(Counter)，以对应现实世界的计数器，它可以是存钱罐，它可以表示电影院的进场人数等等。来吧~
- [问题域](#问题域)
- [形式设计](#形式设计)
- [实现](#实现)：[面向对象](#面向对象) & [带状态的过程](#带状态的过程闭包)
- [运行](#运行)

> ### 问题域
当我们谈论计数器时，我们在谈论什么呢？我们在谈论它的外在行为(behaviors)。它的内在状态(state)，如形状，材质等等不重要，重要的是三个行为：
* 初始化，以某个数字n作为计数的起点
* 累计一次数
* 获得当前总计数

我们可以写用例(Use Cases)来定义它的行为准则：
* 给定一个起点为1的计数器，当不做什么操作，那么当前总计数为1
* 给定一个起点为0的计数器，当累计1次数，那么当前总计数为1
* 给定一个起点为12的计数器，当累计30次数，那么当前总计数为42

这就是一个计数器的全部。

> ### 形式设计
将以上的文字描述形式化为一些格子：
|Counter|
|:------|
|*Counter(n)*|
|increment()|
|tally()|

进一步细化这个盒子模型：(int表示整数integer，void表示"空，没有")
|Counter|
|:------|
|*Counter(n: ```int```)*|
|increment(): ```void```|
|tally(): ```int```|

定义**抽象数据类型**(Abstract Data Type)的**API** (Application Programming Interface):   
**Counter:**  
*Counter(```int``` n)*  
```void``` increment()  
```int``` tally()  

粗体的类(class)名下，是其所有方法(methods)的陈列：与类同名的特殊方法```Counter```被称为构造器(constructor)，用于初始化一个个计数器实体(实例, instance)；其余的```increment```和```tally```均为一般方法(methods)。

用例的形式化：
- **given** counter = new Counter(1), **when** do nothing, **then** assertEquals(1, counter.tally())
- **given** counter = new Counter(0), **when** counter.increment(), **then** assertEquals(1, counter.tally())
- **given** counter = new Counter(12), **when** do(30, {counter.increment()}), **then** assertEquals(42, counter.tally())

**given**句式称为前置条件Pre-conditions, 是一系列数据准备; **when**引导一系列动作Actions; **then**称为后置条件Post-conditions，是一系列的验证。

所以还可以写成：  
**Case1 "Do Nothing":**  
```Preconditions:```  
    counter = new Counter(1)  
```Actions:```  
```Posconditions:```  
    assertEquals(1, counter.tally())

或者  
**Case2 "Increment Once":**  
```Setup:```  
    counter = new Counter(0)  
```Actions:```  
   counter.increment()  
```Verify:```  
    assertEquals(1, counter.tally())

或者直接简写成：  
**Case3 "Increment 30 Times":**  
counter = new Counter(12)  
do(30, {counter.increment()})  
assertEquals(42, counter.tally())  

> ### 实现
任何一个事物都是一个系统。实现一个系统，我们就要转向构建它的内部结构(data structure)，并由此来实现它的外部行为(algorithms)。 
系统 = 内部结构 + 外部行为 => 事物(对象) = 内在状态 + 外在行为，编程就是对象建模。
|系统领域(System)|事物(Thing)|内部状态(State)|外部行为(Behaviors)|
|:----|:----|:---|:---|
|统一建模语言(UML)|类(Class)|属性(Properties)|操作(Operations)|
|面向对象编程(OOP)|**对象(Object)**|**属性，字段(Properties, Fields)**|**方法(Methods)**|
|面向过程编程(POP)|模拟对象(Ojbect)|数据结构体(Data Structure)|函数(Functions)|
|计算机器(Machine)||字节序列(Bytes, Bits)|指令序列(Instructions)|
|数学(Math)||数字(Numbers)|运算(Operations)|
|实现细节(Implementations)|**程序(Programs)**|**数据结构(Data Structures)**|**算法(Algorithms)**|

我们可以通过以下许多编程语言来实现这个小小计数器，静态语言(Java, C#, C++, C)和动态语言(Python, JavaScript, LISP)，纯面向对象编程方式(Java)和其它风格(C, LISP)。面向对象编程方式相对来说直观一些，当中的动态语言又比静态语言简洁。静态语言如磐石般牢靠，动态语言如流水般灵动。C使用"结构体+函数"的方式来模拟对象，LISP利用函数的闭包特性来实现对象的消息传递风格。

不管选取哪种语言，其背后的思维都是一致的：Counter的内部数据结构仅由一个整数变量number构成(就这，太简单了)，那么实现increment的算法仅有一句话"对number累加1"，实现tally的算法也仅有一句话"返回number的值"。  

|Counter|
|:------|
|*Counter(n)*: ```this.number = n```|
|increment(): ```this.number = this.number + 1```|
|tally(): ```return this.number```|

&#x1f4a1; **一点疑问**  
乍一看，Counter所做的全部事情无非就是一个整数累加1而已，直接操作number++就好了，为什么要"小题大做"写一个类呢？因为我们真切想要的是"计数器"这个完整概念，而不是赤裸裸的一个整数，后者仅仅是前者的实现细节(可替换的实现方式之一)，是"内脏"，不该被计数器的使用者感知。利用抽象机制去**封装**实现细节，我们得以从低层面概念(比如"整数"类型, "加"运算)解脱出来，在更高层面上安全自如地运用问题域概念。构建大型软件系统的本质，就是利用**抽象机制**一步步**控制复杂度**，这也是工程师的职责与威力所在。```不以善小而不为，不以恶小而为之。``` 编程语言的好坏很大程度取决于能否辅助工程师更简洁更有效率地表达问题和解决方案。这个小小计数器可不简单了，它可以用于各种实验，比如记录抛硬币(Flips)正反面次数(heads, tails)，投骰子(Rolls)各面次数(sides)等等。基于计数器这个概念，我们还可以进一步去讨论它的计数起点可否负数(比如倒计时)，给它加一个重置方法reset等等。

另一个例子，要统计一段代码所消耗的时间，我们可以在代码开始处记录一个时间，在代码结束处将当前时间减去开始时间，如下：
``` python
start = now()
...
elapsed_time = now() - start
```
尽管变量名已经很棒，一目了然，但"start", "now", "相减"运算这些都是实现细节，我们可以构建一个秒表Stopwatch来丰富词汇表：
``` python
stopwatch = Stopwatch()
...
elapsed_time = stopwatch.elapsed_time()
```
这样我们就可以拿着秒表跑来跑去啦~


**请好好活在问题领域!!!** `注：下表来自"Code Complete 2"`
|🟪 高层问题领域(High-Level Problem-Domain Terms)：用户视角|
|:---------|
|🟦 底层问题领域(Low-Level Problem-Domain Terms)：问题域相关的原语，词汇表和构件，业务对象层，服务层|
|🟩 底层实现结构(Low-Level Implementation Structures)：基本算法和数据结构，排序算法，查找算法，栈，链表等|
|🟨 编程语言结构和工具(Programming-Language Structures and Tools)：语言的基础数据类型，控制结构等|
|⬛ 操作系统操作和机器指令(Operating-System Operations and Machine Instructions)|
------------------
> #### 面向对象

> Counter.java (Java)
``` java
public class Counter {

    private int number;

    public Counter(int n) {
        this.number = n; 
    }

    public void increment() {
        this.number++; // this.number = this.number + 1;
    }

    public int tally() {
        return this.number;
    }
}

// Use it:
Counter counter = new Counter(0);
counter.increment();
int number = counter.tally();
System.out.println("The number is " + number); // The number is 1
```

> Counter.cs (C#)
``` C#
// 与Java几乎没有区别，支持缺省参数(如n=0)
public class Counter 
{

    public Counter(int n=0) 
    {
        this.number = n; 
    }

    ...
}

// Use it:
Counter counter = new Counter();
counter.increment();
int number = counter.tally();
Console.WriteLine("The number is {0}", number); // The number is 1
```

> Counter.cpp (C++)
``` C++
#include <iostream>
using namespace std;

class Counter
{
    public:
        Counter(int n);
        void increment();
        int tally();
    private:
        int number;
   
};

Counter::Counter(int n=0) 
{
    this.number = n;
}

Counter::increment()
{
    this.number++;
}

Counter::tally()
{
    return this.number;
}

// Use it:
Counter counter = new Counter();
counter.increment();
int number = counter.tally();
cout << "The number is " << number << endl; // The number is 1
```

> counter.c (C)
``` c
#include <stdio.h>

typedef struct counter {
    int number;
} Counter;

void increment(Counter *counter) {
    counter->number++;
}

void tally(Counter *counter) {
    return counter->number;
}

// Use it:
Counter counter;
counter.number = 0;
increment(&counter);
int number = tally(&counter);
printf("The number is %s", number); // The number is 1
```

> counter.py (Python)
``` python
class Counter:
    def __init__(self, n=0):
        self.__number = n

    def increment(self):
        self.__number = self.number + 1

    def tally(self):
        return self.__number

# Use it:
counter = Counter()
counter.increment()
counter.increment()
number = counter.tally()
print("The number is {}".format(number)) # The number is 2
```

> Counter.js (JavaScript)
``` javascript
class Counter {

    constructor(n=0) {
        this.number = n
    }

    increment() {
        this.number = this.number + 1;
    }

    tally() {
        return this.number
    }
} 

// Use it:
let counter = new Counter()
counter.increment()
counter.increment()
counter.increment()
let number = counter.tally()
console.log(`The number is ${number}`) // The number is 3
```

> make-counter.ss (Scheme, LISP)
``` scheme
(define (make-counter number)
    (define (increment) (set! number (+ number 1)))

    (define (tally) number)

    (define (dispatch message)
        (cond [(eq? 'increment) increment]
              [(eq? 'tally) tally]
              [else (error #f "unknown message")]
        )
    )

    dispatch
)

; Use it:
(define counter (make-counter 0))
((counter 'increment))
(define number ((counter 'tally)))
(display (format "The number is ~a" number)) ; The number is 1
```

> #### 带状态的过程(闭包)
你可能已经察觉到，上面LISP代码所呈现的面向对象编程风格有点独特。没错，这就是对象的消息传递风格，它根本没有类的概念，make-counter作为构造器，每次构造并返回一个新的dispatch"对象"，但其实只是一个普通的过程(函数)。因为闭包特性，dispatch"持有了"make-counter执行期的变量increment和tally(以及number)。dispatch如同消息分发中心，(dispatch 'increment)可以调用increment，(dispatch 'tally)可以调用tally。动态语言(LISP, JavaScript, Python)都具有闭包特性，以"带状态的过程"的方式写出更简短的版本，如下。

这些独特的风格并非茴字几种写法般的无用炫技，而是展现了藏在语言背后的世界观：计算过程才是编程的核心。无状态的计算过程支持函数式编程，带状态的计算过程支持面向对象编程。"面向"一词是指"以...为导向"，"创建和运用..."。面向过程的C语言有极其简易的创建和运用计算过程(函数)的能力，但因为函数没有状态，模拟对象比较迂回。纯面向对象的Java则能轻松直接地创建类和使用对象，但计算过程沦为对象的附属，无需状态的计算过程也被迫关联着一个类和对象，计算过程也不能直接作为参数和返回值进行传递，要被包装在一个对象中间接传递，导致了代码的臃肿。Python为了兼顾两者，有一个小缺陷，类中没有隐含的this变量代表实例，而要从外部把实例传给方法的第一个参数(通常命名为self)，以保证方法的独立性。JavaScript相当有趣，披着Java的语法外衣，怀着一颗LISP的内心，把闭包和匿名函数发挥得淋漓尽致，函数是一等公民，用于创建对象的构造器不过是一个函数，内含this变量指向当前实例。它以原型链作为面向对象编程的内核机制，到了ES6才披上class(类)的语法外衣。我喜爱Java的标准编程方式，曾把JavaScript的原型机制视为一种缺陷。等我感受到了Scheme (LISP)的美妙，也领会了JavaScript的独特用心。我常常抱有偏见而不自知，唯有持续拓宽自己的视界，才能打破旧有的执念。

> make-counter.ss (Scheme, LISP)
``` scheme
(define (make-counter n)
    (lambda ()
        (set! n (+ n 1))
        n
    )
)

; Use it:
(define count (make-counter 0))
(define number (count))
(display (format "The number is ~a" number)) ; The number is 1
```

> make-counter.js (JavaScript)
``` JavaScript
function makeCounter(n=0) {
    return () => ++n;
}

// Use it:
let count = makeCounter()
count()
count()
let number = count()
console.log(`The number is ${number}`) // The number is 3
```

> make_counter.py (Python)
``` python
def make_counter(n=0):

    def increment():
        nonlocal n
        n = n + 1
        return n

    return increment

# Use it:
count = make_counter()
count()
number = count()
print("The number is {}".format(number)) # The number is 2
```

> ### 运行
完了吗，快完了。我们写下的代码仅仅是一堆符号堆砌的文本而已，但比自然语言写下的一段话更明确更简洁有力。自然语言写的文本，人能读懂，能替你操作。编程语言写的文本，训练有素的人能解释，能替你一步一步进行操作，可以想象一个人拿着笔和纸，从上到下一边读一边写点什么，...答题完毕-图灵机。编程语言的语义与它的具体实现应予以分离，编程语言独立于解释者而存在，可以被多个不同的解释者实现。解释器可以将这些文本变成可运行的程序，将人从枯燥无聊的操作中解放出来。任何编程语言都可以相互编写出任何编程语言的解释器和编译器(图灵完备)，比如C++编写Python的解释器，也可以LISP编写Python的解释器，甚至是Python编写Python的解释器(被称为元循环)，Python编写Java的解释器... 就这样吧，再会