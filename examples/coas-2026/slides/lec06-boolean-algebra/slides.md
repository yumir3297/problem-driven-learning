# Lec6 Boolean Algebra

来源：`COAS_6.pdf`（20 页）

> 图片按 110 dpi 渲染；文字为自动提取，顺序可能与版面不同，以图为准。

## 第 1 页

![第 1 页](img/01.jpg)

Lec.6: Boolean Algebra and Digital Logic
布尔代数与数字逻辑

## 第 2 页

![第 2 页](img/02.jpg)

BOOLEAN ALGEBRA 布尔代数
•Explain what Boolean algebra is and why it is useful in digital computing 解释什么是布尔代数，以及它在数字计算中的
用途。
•Recognize and use the three basic operators: AND, OR, and NOT 认识并使用三种基本逻辑运算符：与、或、非。
•Read and construct truth tables for Boolean expressions 阅读并构建布尔表达式的真值表。
•Apply Boolean identities and laws to simplify expressions 运用布尔恒等式和布尔定律化简表达式。
Class Goals（课程目标）

## 第 3 页

![第 3 页](img/03.jpg)

John Vincent Atanasoff applied Boolean algebra to computing while developing a machine to solve linear 
algebraic equations. Atanasoff identified four key breakthroughs for his new machine. Two described in the 
passage were:
1) Use electricity instead of mechanical movements, with vacuum tubes making this possible.
2) Use binary (base 2) instead of decimal (base 10), since binary matched electrical switches that were 
either “on” or “off,” creating a digital rather than analog machine.
John Vincent Atanasoff（约翰·文森特·阿塔纳索夫） 在开发一台用于求解线性代数方程的机器时，将 Boolean 
algebra（布尔代数） 应用于计算领域。阿塔纳索夫为他的新机器确定了四项关键突破。以下是文段中提到的
两项:
1) 使用电力（电气方式）代替机械运动，而 vacuum tubes（真空管） 使这一点成为可能。
2) 使用 binary（二进制，基数为 2） 代替 decimal（十进制，基数为 10），因为二进制与电气开关的工作
方式相匹配——开关只有“on（开）”或“off（关）”两种状态，从而创造出一台 digital（数字式） 而非
analog（模拟式） 的机器。
BOOLEAN ALGEBRA 布尔代数
Boolean Expressions 布尔表达式

## 第 4 页

![第 4 页](img/04.jpg)

Boolean algebra is an algebra for the manipulation of objects that can take on only two values, typically true and 
false, although it can be any pair of values. 
Because computers are built as collections of switches that are either “on” or “off,” Boolean algebra is a very 
natural way to represent digital information. In reality, digital circuits use low and high voltages, but for our level of 
understanding, 0 and 1 will suffice. It is common to interpret the digital value 0 as false and the digital value 1 as 
true.
布尔代数是一种用于运算和处理只能取两个值的对象的代数，这两个值通常表示为真和假，当然也可以是任
意一对值。
由于计算机是由大量只能处于“开”或“关”两种状态的开关组成的，因此布尔代数是一种非常自然的表示数
字信息的方法。实际上，数字电路使用低电压和高电压来表示不同的状态，但对于我们目前的理解程度来说，
使用 0 和 1 就足够了。通常，人们将数字值 0 解释为假，将数字值 1 解释为真。
BOOLEAN ALGEBRA 布尔代数
Boolean Expressions 布尔表达式

## 第 5 页

![第 5 页](img/05.jpg)

The Truth Table for AND
The logical operator AND is typically represented by either a dot or no symbol at all. For example, the Boolean 
expression xy is equivalent to the expression x · y and is read “x and y”.
逻辑运算符“与”通常用一个圆点表示，也可以省略符号。例如，布尔表达式 𝑥𝑦 等价于表达式 𝑥. 𝑦, 读作“𝑥
与 𝑦”。该运算符的运算规律可以通过表 3.1 所示的真值表来表示.
BOOLEAN ALGEBRA 布尔代数
Boolean Expressions 布尔表达式

## 第 6 页

![第 6 页](img/06.jpg)

The Truth Table for OR
The Boolean operator OR is typically represented by a plus sign. Therefore, the expression 𝑥 + 𝑦 is read “𝑥 𝑜𝑟 𝑦.” The 
result of 𝑥 + 𝑦 is 0 only when both of its input values are 0. The expression 𝑥 + 𝑦 is often referred to as a Boolean sum.
布尔运算符“或”通常用加号表示。因此，表达式 𝑥 + 𝑦 读作“𝑥 或 𝑦”。只有当两个输入值都为 0 时，𝑥 + 𝑦 的结
果才为 0。表达式 𝑥 + 𝑦 通常称为布尔和。“或”运算的真值表如表 3.2 所示。
BOOLEAN ALGEBRA 布尔代数
Boolean Expressions 布尔表达式

## 第 7 页

![第 7 页](img/07.jpg)

The Truth Table for NOT
The remaining logical operator NOT, is represented typically by either an overscore or 
a prime. Therefore, both ҧ𝑥 and 𝑥′ are read as “NOT 𝑥”
剩下的逻辑运算符“非”通常用上划线或撇号表示。因此, ҧ𝑥 和 𝑥′ 都读作“非 𝑥”。
BOOLEAN ALGEBRA 布尔代数
Boolean Expressions 布尔表达式

## 第 8 页

![第 8 页](img/08.jpg)

How do we know which operator to apply first? 
The rules of precedence for Boolean operators give NOT top priority, followed by AND, and 
then OR. For our previous function F, we would negate y first, then perform the AND of 
ത𝑦 and z, and lastly OR this result with x. We can also use a truth table to represent this 
expression. Inputs Outputs
x y z ത𝑦 ത𝑦z x + ത𝑦z
0 0 0 1 0 0
0 0 1 1 1 1
0 1 0 0 0 0
0 1 1 0 0 0
1 0 0 1 0 1
1 0 1 1 1 1
1 1 0 0 0 1
1 1 1 0 0 1
BOOLEAN ALGEBRA 布尔代数
Boolean Expressions 布尔表达式

## 第 9 页

![第 9 页](img/09.jpg)

BOOLEAN ALGEBRA 布尔代数
Boolean Expressions 布尔表达式
x y z ҧ𝑥 ҧ𝑥z F = y+ ҧ𝑥z
0 0 0
0 0 1
0 1 0
0 1 1
1 0 0
1 0 1
1 1 0
1 1 1
Example:
已知布尔函数：
F = y+ഥ𝒙z
请回答以下问题：
1.运算优先级： 应该先进行哪一种运算？
2.计算中间结果： 分别计算 ഥ𝒙 和 ഥ𝒙z
3.完成真值表： 根据计算结果，填写真值表，
并求出输出 𝐹 的值 。

## 第 10 页

![第 10 页](img/10.jpg)

Boolean expressions can be simplified using Boolean laws, similar to how regular algebra simplifies expressions.
The Duality Principle means most Boolean laws have both an AND (product) form and an OR (sum) form.
布尔表达式可以使用布尔定律进行化简，这与普通代数中化简表达式的方式类似。
对偶原理意味着，大多数布尔定律都有两种形式：一种是“与”（乘积）形式，另一种是“或”（求和）形式。
- Identity Law: AND with 1 or OR with 0 keeps the variable
 Basic Identities of Boolean Algebra
Boolean Identities 布尔恒等式
Boolean Laws 布尔定律

## 第 11 页

![第 11 页](img/11.jpg)

Boolean Identities 布尔恒等式
Truth Tables for the AND Form of DeMorgan’s Law
Absorption Law and DeMorgan’s Law can be verified using truth tables. If both sides of an equation 
produce the same outputs, the expressions are equivalent.
Double Complement Law: A double negation cancels out.
吸收律和德摩根定律可以通过真值表来验证。如果一个等式两边产生相同的输出结果，那么这两个表达式就
是等价的。
双重补运算律： 双重取反会相互抵消，恢复原来的值。
Important: A common beginner mistake is assuming that the complement of an AND expression equals the 
AND of the complements. This is incorrect. DeMorgan’s Law states:
重要提示： 初学者常犯的一个错误是认为，“与”表达式的补等于各个变量取反后再进行“与”运算。这是不正
确的。德摩根定律指出
Boolean Laws 布尔定律

## 第 12 页

![第 12 页](img/12.jpg)

EXAMPLE 3.1 Suppose we have the function F(x,y) = xy + xy. Using the OR form of the Idempotent Law and 
treating the expression xy as a Boolean variable, we simplify the original expression to xy. Therefore, 
F(x,y) = xy + xy = xy.
The algebraic identities we studied in algebra class allow us to reduce algebraic expressions (such as 10x + 2y x + 3y) 
to their simplest forms (9x + 5y). The Boolean identities can be used to simplify Boolean expressions in a similar 
fashion.
We apply these identities in the following examples.
Simplification of Boolean Expressions 布尔表达式的化简
Boolean Identities 布尔恒等式

## 第 13 页

![第 13 页](img/13.jpg)

EXAMPLE 3.2 Given the function F(x,y,z) = ҧ𝑥yz + ҧ𝑥y ҧ𝑧 + xz, we simplify as follows:
F(x,y,z) = ҧ𝑥yz + ҧ𝑥y ҧ𝑧 + xz
= ҧ𝑥y(z + ҧ𝑧) + xz (Distributive)
= ҧ𝑥y(1) + xz (Inverse)
= ҧ𝑥y + xz (Identity)
At times, the simplification is reasonably straightforward, as in the preceding examples. However, using 
the identities can be tricky, as we see in this next example.
Simplification of Boolean Expressions 布尔表达式的化简
Boolean Identities 布尔恒等式

## 第 14 页

![第 14 页](img/14.jpg)

利用恒等律
利用分配律: 展开括号：
整理后：
最终结果：
Simplification of Boolean Expressions 布尔表达式的化简
Boolean Identities 布尔恒等式

## 第 15 页

![第 15 页](img/15.jpg)

Universal Gates 通用逻辑门
Boolean Identities 布尔恒等式
Two other common gates are NAND and NOR, which produce complementary output to AND and OR, respectively. Each gate has two 
different logic symbols that can be used for gate representation. (It is left as an exercise to prove that the symbols are logically equivalent. 
Hint: Use DeMorgan’s Law.)
另外两种常见的逻辑门是 NAND（与非门） 和 NOR（或非门），它们分别产生 AND（与门） 和 OR（或门） 的互补输出。
每种逻辑门都有两种不同的逻辑符号可以用来表示该逻辑门。（证明这两种符号在逻辑上等价的任务留作练习。提示：使用德摩
根定律（De Morgan’s Law）。
重点理解
•NAND（与非门）：先进行 AND（与）运算，再将结果取反。
•NOR（或非门）：先进行 OR（或）运算，再将结果取反。
•Complementary output（互补输出）：将原本的输出结果取反，0 变成 1，1变成 0。
•De Morgan’s Law（德摩根定律）：可用来证明不同的逻辑门符号表示的是相同的逻辑功能。

## 第 16 页

![第 16 页](img/16.jpg)

Universal Gates 通用逻辑门
Boolean Identities 布尔恒等式

## 第 17 页

![第 17 页](img/17.jpg)

Universal Gates 通用逻辑门
Boolean Identities 布尔恒等式
The NAND gate is commonly referred to as a universal gate, because any electronic circuit can be constructed 
using only NAND gates.
NAND gate与非门 通常被称为 Universal Gate 通用逻辑门，因为任何电子电路都可以仅使用与非门来构建。

## 第 18 页

![第 18 页](img/18.jpg)

Universal Gates 通用逻辑门
Boolean Identities 布尔恒等式
The NAND gate is commonly referred to as a universal gate, because any electronic circuit can be constructed 
using only NAND gates.
NAND gate与非门 通常被称为 Universal Gate 通用逻辑门，因为任何电子电路都可以仅使用与非门来构建。

## 第 19 页

![第 19 页](img/19.jpg)

Universal Gates 通用逻辑门
Boolean Identities 布尔恒等式
Gates of an AND, an OR, and a NOT using only NAND gates. Why not simply use theAND, OR, and NOT gates we already know 
exist? There are two reasons to investigate using only NAND gates to build any given circuit.
First, NAND gates are cheaper to build than the other gates. Second, complex integrated circuits (which are discussed in the 
following sections) are often much easier to build using the same building block (i.e., several NAND gates) rather than a 
collection of the basic building blocks (i.e., a combination ofAND, OR, and NOT gates). 仅使用与非门（NAND gates）来实现与
门（AND）、或门（OR）和非门（NOT）。既然我们已经知道与门、或门和非门都存在，为什么不直接使用它们呢？研
究如何仅使用与非门来构建任意电路，主要有两个原因。
第一， 与其他逻辑门相比，与非门的制造成本更低。
第二， 复杂的集成电路（Integrated Circuits，后续章节将会讨论）通常更容易使用相同的基本构建单元来实现，也就是
使用多个与非门，而不是混合使用各种基本逻辑门，例如与门、或门和非门。

## 第 20 页

![第 20 页](img/20.jpg)

Class is over 
Thanks
