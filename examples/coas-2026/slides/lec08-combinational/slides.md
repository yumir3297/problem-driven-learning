# Lec8 Combinational Circuits

来源：`COAS_8.pdf`（16 页）

> 图片按 110 dpi 渲染；文字为自动提取，顺序可能与版面不同，以图为准。

## 第 1 页

![第 1 页](img/01.jpg)

Lec. 8: Combinational Circuits 
组合逻辑电路

## 第 2 页

![第 2 页](img/02.jpg)

BOOLEAN ALGEBRA 布尔代数
•Decoders and Multiplexers / 译码器与多路选择器
•Parity Generators and Checkers / 奇偶校验生成器与检测器
OUTLINES

## 第 3 页

![第 3 页](img/03.jpg)

Boolean Identities 布尔恒等式
• Explain the operation of decoders. / 解释译码器的工作原理。
• Explain how multiplexers select inputs. / 解释多路选择器如何选择输入。
• Understand parity generators and parity checkers. / 理解奇偶校验生成器与检测器。
• Describe the basic functions of an Arithmetic Logic Unit (ALU). / 描述算术逻辑单元的基本功能。
Learning objectives / 学习目标

## 第 4 页

![第 4 页](img/04.jpg)

Combinational Circuits 组合逻辑电路
Boolean Identities 布尔恒等式
Key concept / 核心概念
A combinational circuit is a digital circuit whose outputs depend only on its current inputs.
组合逻辑电路的输出只取决于当前输入，不依赖于之前的输入或状态。
Examples例子: decoders, multiplexers, parity circuits, and ALUs 译码器、多路选择器、奇偶校验
电路和算术逻辑单元

## 第 5 页

![第 5 页](img/05.jpg)

Combinational Circuits 组合逻辑电路
Boolean Identities 布尔恒等式
A decoder is a combinational circuit that converts an n-bit binary input into a maximum of 2ⁿ output 
lines. 译码器将 n 位二进制输入转换为最多 2ⁿ 条输出线中的一条有效输出。
Example: 2-to-4 Decoder / 二进制 2-4 译码器
▪ Inputs输入: A and B 
▪ Outputs输出: D₀, D₁, D₂, D₃
▪ For each input combination, exactly one output is active (assuming 
an active-high decoder).
对于每一种输入组合，只有一条输出线有效（假设使用高电平有效译码器）。
Decoder 译码器

## 第 6 页

![第 6 页](img/06.jpg)

Combinational Circuits 组合逻辑电路
Boolean Identities 布尔恒等式
A B D₀ D₁ D₂ D₃
0 0 1 0 0 0
0 1 0 1 0 0
1 0 0 0 1 0
1 1 0 0 0 1
Boolean equations / 布尔方程
D₀ = A̅B̅
D₁ = A̅B
D₂ = AB̅
D₃ = AB
A decoder activates the output corresponding to 
its binary input.译码器根据二进制输入激活对
应的输出线。
Only on output active at a time
Decoder 译码器

## 第 7 页

![第 7 页](img/07.jpg)

Combinational Circuits 组合逻辑电路
Boolean Identities 布尔恒等式
Multiplexers (MUX) 多路选择器
A multiplexer selects one of several input signals and routes the selected signal to a single output.
多路选择器从多个输入信号中选择一个，并将其传送到单一输出端。

## 第 8 页

![第 8 页](img/08.jpg)

Combinational Circuits 组合逻辑电路
Boolean Identities 布尔恒等式
Multiplexers (MUX) 多路选择器
A multiplexer selects one of several input signals and routes the selected signal to a single output.
多路选择器从多个输入信号中选择一个，并将其传送到单一输出端。
𝑆1 𝑆0 Y
0 0 I0
0 1 I1
1 0 I2
1 1 I3

## 第 9 页

![第 9 页](img/09.jpg)

Combinational Circuits 组合逻辑电路
Feature / 特征 Decoder / 译码器 Multiplexer / 多路选择器
Main function / 主要功能 Activates a corresponding output / 激活对应的输出 Selects one input / 选择一个输入
Inputs / 输入 Binary code / 二进制编码 Data inputs and selection lines / 数据输入和选择线
Outputs / 输出 Multiple output lines / 多条输出线 Usually one data output / 通常只有一个数据输出
Example / 示例 2-to-4 decoder / 2-4 译码器 4-to-1 MUX / 4 选 1 多路选择器
Typical use / 典型用途 Memory chip selection / 存储芯片选择 Data routing / 数据选择与传输
Decoder vs. Multiplexer 译码器与多路选择器的区别

## 第 10 页

![第 10 页](img/10.jpg)

A parity Bit 奇偶校验位
In digital signal processing, an additional bit either 0 or 1 is added to the original binary or digital code to 
detect and correct any kind of errors in the data that can occur during transmission. This additional bit is 
called a parity bit. 在数字信号处理中，会向原始二进制或数字代码中添加一个额外的位（0 或 1），
用于检测和纠正数据传输过程中可能出现的任何类型的错误。这个额外的位称为奇偶校验位。
The addition of a parity bit to the original digital code makes the total number of 1s in the code either even 
or odd. Thus, on the basis of number 1s in the data, the parity can be classified into two types namely, 
even parity and odd parity. 向原始数字代码添加奇偶校验位会使代码中 1 的总数变为偶数或奇数。因
此，根据数据中 1 的数量，奇偶校验可以分为两种类型，即偶校验和奇校验。
Combinational Circuits 组合逻辑电路

## 第 11 页

![第 11 页](img/11.jpg)

Parity Generator 奇偶校验生成器
A parity generator is a transmitter circuit that adds a redundant parity bit to binary data, while a parity checker 
is a receiver circuit that verifies the data to detect single-bit transmission errors.
奇偶校验生成器是一种发送端电路，用于向二进制数据添加冗余奇偶校验位；而奇偶校验检查器是一种
接收端电路，用于验证数据以检测单比特传输错误。
Combinational Circuits 组合逻辑电路

## 第 12 页

![第 12 页](img/12.jpg)

Parity Generator 奇偶校验生成器
Parity Generator 奇偶校验生成器
Purpose / 作用
A parity generator produces a parity bit that is added to a binary word to help detect 
transmission errors. 奇偶校验生成器产生一个校验位，并将其添加到二进制数据中，
以帮助检测传输错误。
Two types of parity / 两种奇偶校验方式
•Even parity: the total number of 1s, including the parity bit, is even.
•Odd parity: the total number of 1s, including the parity bit, is odd.
•偶校验：包括校验位在内，所有位中 1 的总数为偶数。
•奇校验：包括校验位在内，所有位中 1 的总数为奇数。
Combinational Circuits 组合逻辑电路

## 第 13 页

![第 13 页](img/13.jpg)

Odd-Parity Generator / 奇校验生成器示例
x y z Parity Bit
0 0 0 1
0 0 1 0
0 1 0 0
0 1 1 1
1 0 0 0
1 0 1 1
1 1 0 1
1 1 1 0
Parity Generator
Example: 
Suppose the data bits are x, y, and z. /假设数据位为 x、y 和 z。
The parity bit P must make the total number of 1s odd/ 校验位 P 必须
使所有位中 1 的总数为奇数。
P = (x ⊕ y ⊕ z)
Here, ⊕ represents XOR.
其中，⊕ 表示异或运算。
Important / 重点
Parity generators are typically constructed using XOR functions and an inverter when odd parity is required.
奇偶校验生成器通常使用异或逻辑；实现奇校验时，可在异或结果后增加一个非门。
Combinational Circuits 组合逻辑电路

## 第 14 页

![第 14 页](img/14.jpg)

Even Parity Generator / 偶校验生成器
x y z Parity Bit
0 0 0 0
0 0 1 1
0 1 0 1
0 1 1 0
1 0 0 1
1 0 1 0
1 1 0 0
1 1 1 1
Parity Generator
1. What is even parity? / 什么是偶校验？
Even parity means that the total number of 1s, including the parity bit, must be even.
偶校验是指：包括校验位在内，所有二进制位中 1 的总数必须为偶数。
2. Example with three data bits / 三个数据位的示例
Let the data bits be (𝑥, 𝑦, 𝑧), and let (𝑃) be the parity bit/ 设数据位为 (𝑥, 𝑦, 𝑧)，校验
位为 (𝑃)。
The parity bit is chosen so that the total number of 1s is even/ 通过选择合适的校验
位 (P)，使所有位中 1 的总数为偶数
Boolean algebra P= x ⊕ y ⊕ z
Combinational Circuits 组合逻辑电路

## 第 15 页

![第 15 页](img/15.jpg)

x y z P Error Detected?
0 0 0 0 1
0 0 0 1 0
0 0 1 0 0
0 0 1 1 1
0 1 0 0 0
0 1 0 1 1
0 1 1 0 1
0 1 1 1 0
1 0 0 0 0
1 0 0 1 1
1 0 1 0 1
1 0 1 1 0
1 1 0 0 1
1 1 0 1 0
1 1 1 0 0
1 1 1 1 1
x y z Parity Bit
0 0 0 1
0 0 1 0
0 1 0 0
0 1 1 1
1 0 0 0
1 0 1 1
1 1 0 1
1 1 1 0
Combinational Circuits 组合逻辑电路

## 第 16 页

![第 16 页](img/16.jpg)

Class is over 
Thanks
