'Structure and Interpretation of Computer Programs': A powerful programming language is more than just a means for instructing a computer to perform tasks. The language also serves as a framework within which we organize our ideas about **processes**. Every powerful language has three mechanisms for accomplishing this:

- **primitive** expressions, which represent the simplest entities the language is concerned with,
- means of **combination**, by which compound elements are built from simpler ones, and
- means of **abstraction**, by which compound elements can be named and manipulated as units.

Thus, any powerful programming language should be able to describe primitive **data** and primitive **procedures** and should have methods for **combining** and **abstracting** procedures and data

'计算机程序的构造和解释': 一个强有力的程序设计语言，不仅是一种指挥计算机执行任务的方式，它还应该成为一种框架，是我们能够在其中组织自己有关**计算过程**的思想。每一种强有力的语言都为此提供了三种机制：
- **基本**表达式：用于表示语言所关心的最简单的个体。
- **组合**的方式：通过它们可以从较简单的东西出发构造出复合的元素。
- **抽象**的方法：通过它们可以为复合对象命名，并将它们当作单元去操作。

任何强有力的程序设计语言都必须表述基本的**数据**和基本的**过程**，还需要提供对过程的和数据进行**组合**和**抽象**的方法。

---
我的简单编程模型图：除去原始字符流⚪，3种基本数据🟦🟧🟥，3种组合数据🟨🟩🟪，4种命令或语句⬜，2种数据结构⬛ 。

**`原始`**：⚪比特序列(bits)，或字节序列(bytes)  
**基本**：🟦数字(number) 🟥文字(character)  🟧逻辑值(boolean)  
**组合**：🟨函数(lambda) 🟩元组(tuple) 🟪对象(object)   
**抽象**：⬜命名(define)  
**`控制`**：⬜选择(selection, if-else) ⬜迭代(iteration, loop)  
**`读写`**：⬜IO(input/output, read/write)  
**`结构`**：⬛列表(list) ⬛映射(map: keys=>values, hash table)

`注：`元组(tuple)又可称为数组(array)，一种定长序列(sequence)，元组是离散数学的概念，强调其元素不可变性，而数组的元素是可变的，比如在Python中两者明确区分开来。而列表(list)则是更为灵活的可伸缩序列(sequence)，Lisp将其作为统一的数据组合的方式，从而获得了整体的和谐性和极为强大的表达力。因此也可以选用列表(list)替代元组(array)作为组合方式。当然也可以不区分tuple, array和list，直接考虑更抽象的序列sequence。对象(object)可简易实现为映射(mapping: names=>values)，甚至数组也不过是键值为自然数的映射而已，比如JavaScript。

![simple-programming-model.png](https://github.com/simpleliangsl/the-simple-blog/raw/main/other/simple-programming-model.png)