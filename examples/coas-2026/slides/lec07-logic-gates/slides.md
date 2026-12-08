# Lec7 Logic Gates

来源：`COAS_7.pdf`（18 页）

> 图片按 110 dpi 渲染；文字为自动提取，顺序可能与版面不同，以图为准。

## 第 1 页

![第 1 页](img/01.jpg)

Lec.6: LOGIC GATES 逻辑门

## 第 2 页

![第 2 页](img/02.jpg)

BOOLEAN ALGEBRA 布尔代数
Class Goals（课程目标）
❑ Explain how Boolean expressions are implemented as physical digital circuits.
❑ Define integrated circuits (ICs) and explain their role in computer hardware.
❑ Distinguish combinational circuits from sequential circuits.
❑ Explain the operation of half-adders, full-adders, decoders, multiplexers, and a simple ALU.
❑ Describe flip-flops, clock signals, registers, counters, and memory.
❑ Explain the basic steps and challenges involved in digital circuit design.

## 第 3 页

![第 3 页](img/03.jpg)

BOOLEAN ALGEBRA 布尔代数
3.4 Digital Components / 数字组件
•Logic Diagrams and Boolean Expressions / 逻辑电路图与布尔表达式
•Integrated Circuits (ICs) / 集成电路
3.5 Combinational Circuits / 组合逻辑电路
•Half-Adders and Full-Adders / 半加器与全加器
•Decoders and Multiplexers / 译码器与多路选择器
•Parity Generators and Checkers / 奇偶校验生成器与检测器

## 第 4 页

![第 4 页](img/04.jpg)

Universal Gates 通用逻辑门
Boolean Identities 布尔恒等式
NAND and NOR, which produce complementary output to AND and OR, respectively. Each gate has two different logic symbols that can 
be used for gate representation. (It is left as an exercise to prove that the symbols are logically equivalent. Hint: Use DeMorgan’s Law.) 
NAND（与非门） 和 NOR（或非门），它们分别产生 AND（与门） 和 OR（或门） 的互补输出。
每种逻辑门都有两种不同的逻辑符号可以用来表示该逻辑门。（证明这两种符号在逻辑上等价的任务留作练习。提示：使用德
摩根定律（De Morgan’s Law）。
Here, the truth tables to explain the functional behavior of each gate.
重点理解
•NAND（与非门）：先进行 AND（与）运算，再将结果取反。
•NOR（或非门）：先进行 OR（或）运算，再将结果取反。
•Complementary output（互补输出）：将原本的输出结果取反，0 
变成 1，1变成 0。
•De Morgan’s Law（德摩根定律）：可用来证明不同的逻辑门符号表
示的是相同的逻辑功能

## 第 5 页

![第 5 页](img/05.jpg)

Universal Gates 通用逻辑门
Boolean Identities 布尔恒等式
Why not simply use the AND, OR, and NOT gates we already know exist? There are two reasons to investigate using 
only NAND gates to build any given circuit. First, NAND gates are cheaper to build than the other gates. Second, 
complex integrated circuits are often much easier to build using the same building block (i.e., several NAND gates) 
rather than a collection of the basic building blocks (i.e., a combination ofAND, OR, and NOT gates).
为什么不直接使用我们已经知道的与门、或门和非门呢？研究仅使用与非门来构建任意电路有两个原因。第一，
与非门的制造成本低于其他门。第二，复杂的集成电路通常使用相同的构建模块（即多个与非门）来构建，比
使用基本构建模块的集合（即与门、或门和非门的组合）要容易得多。

## 第 6 页

![第 6 页](img/06.jpg)

Universal Gates 通用逻辑门
Boolean Identities 布尔恒等式
Exclusive-OR (XOR) gate, represented by the Boolean expression: x y. XOR is false if both of the input 
values are equal and true otherwise. Figure 3.2 illustrates the truth table for XOR as well as the logic diagram 
that specifies its behavior.
异或门（XOR gate），用布尔表达式表示为：x ⊕ y。当两个输入值相同时，XOR 为假；否则为真。图
3.2 展示了 XOR 的真值表以及描述其行为的逻辑图。

## 第 7 页

![第 7 页](img/07.jpg)

Universal Gates 通用逻辑门
Boolean Identities 布尔恒等式
Exclusive-OR (XOR) gate, represented by the Boolean expression: x y. XOR is false if both of the input 
values are equal and true otherwise. Figure 3.2 illustrates the truth table for XOR as well as the logic diagram 
that specifies its behavior.
异或门（XOR gate），用布尔表达式表示为：x ⊕ y。当两个输入值相同时，XOR 为假；否则为真。图
3.2 展示了 XOR 的真值表以及描述其行为的逻辑图。

## 第 8 页

![第 8 页](img/08.jpg)

Universal Gates 通用逻辑门
Boolean Identities 布尔恒等式
The XNOR gate is the logical complement of the XOR gate and outputs TRUE (1) only when its inputs are 
identical, acting as an equality detector.
XNOR 门是 XOR（异或）门的逻辑补运算，只有当输入相同时才输出 TRUE（1），因此它可以用作相等
检测器 。
x y XNOR
0 0 1
0 1 0
1 0 0
1 1 1
x ⊙ y

## 第 9 页

![第 9 页](img/09.jpg)

Multiple Input Gates多输入门
Boolean Identities 布尔恒等式
In our examples thus far, all gates have accepted only two inputs. Gates are not limited to two input values, however. 
There are many variations in the number and types of inputs and outputs allowed for various gates.
在我们目前的例子中，所有门都只接受两个输入。然而，门并不限于两个输入值。各种门在允许的输入和
输出数量及类型上有许多变化

## 第 10 页

![第 10 页](img/10.jpg)

Digital Circuits and Their Relationship to Boolean Algebra 
数字电路及其与布尔代数的关系
DIGITAL COMPONENTS 数字组件
What is the connection between Boolean functions and digital circuits? 
A simple Boolean operation (such as AND or OR) can be represented by a simple logic gate. 
More complex Boolean expressions can be represented as combinations of AND, OR, and NOT gates, resulting in a 
logic diagram that describes the entire expression.
布尔函数与数字电路之间有什么联系？我们已经看到，一个简单的布尔运算（如与运算或或运算）可以用一
个简单的逻辑门来表示。更复杂的布尔表达式可以表示为与门、或门和非门的组合，从而形成描述整个表达
式的逻辑图。这个逻辑图代表了给定表达式的物理实现，也就是实际的数字电路。
𝐹(𝑥, 𝑦, 𝑧) = 𝑥 + ത𝑦𝑧

## 第 11 页

![第 11 页](img/11.jpg)

Integrated Circuits 集成电路
DIGITAL COMPONENTS 数字组件

## 第 12 页

![第 12 页](img/12.jpg)

Integrated Circuits 集成电路
COMBINATIONAL CIRCUITS 组合电路
数字逻辑芯片组合起来可以构成有用的电
路。这些逻辑电路可以分为组合逻辑和时
序逻辑两类。本节介绍组合逻辑
Digital logic chips are combined to give us useful circuits. 
These logic circuits can be categorized as either 
combinational logic or sequential logic. 
Here, introduces combinational logic

## 第 13 页

![第 13 页](img/13.jpg)

Typical Combinational Circuits 典型组合电路
COMBINATIONAL CIRCUITS 组合电路
Let’s begin with a very simple 
combinational circuit called a half-
adder. Consider the problem of 
adding two binary digits together. 
We need to specify two outputs, 
not just one, because we have a 
sum and a carry to address. 
让我们从一个非常简单的组合电
路——半加器开始。考虑将两个
二进制数字相加的问题。我们需
要指定两个输出，而不仅仅是一
个，因为我们要处理一个和以及
一个进位。
𝑺𝒖𝒎 = ҧ𝑥𝑦 + 𝑥 ത𝑦
= 𝑥⨁𝑦
ҧ𝑥𝑦 + 𝑥 ത𝑦
𝑪𝒂𝒓𝒓𝒚 = 𝑥𝑦
𝑪 = 𝑥𝑦
1. Half-adder

## 第 14 页

![第 14 页](img/14.jpg)

Typical Combinational Circuits 典型组合电路
COMBINATIONAL CIRCUITS 组合电路
=  x ⊕ y ⊕ 𝑐𝑖𝑛
S = ҧ𝑥 ത𝑦𝑐+ ҧ𝑥𝑦 ҧ𝑐 + 𝑥 ത𝑦 ҧ𝑐 + 𝑥𝑦𝑐
ҧ𝑥 ( ത𝑦𝑐+ y ҧ𝑐) + 𝑥 (𝑦𝑐 + yc)
C = ҧ𝑥𝑦𝑐 + 𝑥 ത𝑦𝑐 + 𝑥𝑦 ҧ𝑐 + 𝑥𝑦𝑐
= ( ҧ𝑥𝑦 + 𝑥 ത𝑦) 𝑐 + 𝑥𝑦( ҧ𝑐 + 𝑐)
= (𝑥 ⊕ 𝑦) . 𝑐 + xy
Note that this full-adder is composed of two half-adders and an OR gate
2. Full-adder

## 第 15 页

![第 15 页](img/15.jpg)

Typical Combinational Circuits 典型组合电路
COMBINATIONAL CIRCUITS 组合电路
=  (𝑥 ⊕ 𝑦) . 𝑐 + xy
x ⊕ y + 𝑥𝑦

## 第 16 页

![第 16 页](img/16.jpg)

Typical Combinational Circuits 典型组合电路
COMBINATIONAL CIRCUITS 组合电路
Given this full-adder, you may be wondering how this circuit can add binary numbers, since it is capable of adding 
only three bits. The answer is, it can’t. However, we can build an adder capable of adding two 16-bit words, for 
example, by replicating the above circuit 16 times, feeding the Carry Out of one circuit into the Carry In of the circuit 
immediately to its left. Figure 3.13 illustrates this idea.
给定这个全加器，你可能会好奇这个电路如何能相加二进制数，因为它只能相加三个位。答案是，它不能。
然而，我们可以通过将上述电路复制16次，并将一个电路的进位输出馈入其左侧相邻电路的进位输入，来构
建一个能够相加两个16位字的加法器。图3.13说明了这一思路
FIGURE 3.13 The Logic Diagram for a Ripple-Carry Adder

## 第 17 页

![第 17 页](img/17.jpg)

Assignment
COMBINATIONAL CIRCUITS 组合电路
𝐹0 = ҧ𝐴 ത𝐵 + 𝐴𝐵
How to derive the logic equation and truth table from a logic circuit/如何从逻辑电路推导逻辑方程和
真值表。

## 第 18 页

![第 18 页](img/18.jpg)

Class is over 
Thanks
