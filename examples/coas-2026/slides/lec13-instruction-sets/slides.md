# Lec13 Instruction Sets

来源：`COAS_13.pdf`（17 页）

> 图片按 110 dpi 渲染；文字为自动提取，顺序可能与版面不同，以图为准。

## 第 1 页

![第 1 页](img/01.jpg)

Lec. 13: Instruction Sets 指令系统

## 第 2 页

![第 2 页](img/02.jpg)

Memory Organization and Addressing 存储器组织与寻址
❑ 指令系统概述 — ISA Overview
❑ 指令格式 — Instruction Formats
❑ 寻址方式 — Addressing Modes
❑ 指令类型 — Instruction Types
Outlines:

## 第 3 页

![第 3 页](img/03.jpg)

Memory Organization and Addressing 存储器组织与寻址
1.Define an ISA and identify its main components. 定义 ISA 并指出其主要组成部分。
2.Explain how instructions are encoded. 解释指令是如何编码的。
3.Compare zero-, one-, two-, and three-address instructions. 比较零地址、一地址、二地址和三
地址指令。
4.Distinguish major instruction categories. 区分主要指令类别。
5.Explain and calculate effective addresses using common addressing modes. 解释并使用常见
寻址模式计算有效地址。
Class Objectives

## 第 4 页

![第 4 页](img/04.jpg)

Memory Organization and Addressing 存储器组织与寻址
More specifically, instruction sets are differentiated by the following features: 更具
体地说，指令集通过以下特征加以区分
▪ Operand storage in the CPU (data can be stored in a stack structure or in registers) /CPU 中的
操作数存储（数据可以存储在栈结构中或寄存器中）
▪ Number of explicit operands per instruction (zero, one, two, and three being the most 
common) / 每条指令的显式操作数数量（最常见的是零个、一个、两个和三个）
▪ Operand location (instructions can be classified as register-to-register, register-to-memory or 
memory-to-memory, which simply refer to the combinations of operands allowed per 
instruction) / 操作数位置（指令可以分为寄存器到寄存器、寄存器到存储器或存储器到
存储器，这仅仅是指每条指令允许的操作数组合）
▪ Operations (including not only types of operations but also which instructions can access 
memory and which cannot) / 操作（不仅包括操作类型，还包括哪些指令可以访问存储器
以及哪些不能）
▪ Type and size of operands (operands can be addresses, numbers, or even characters) / 操作数
的类型和大小（操作数可以是地址、数字，甚至字符）

## 第 5 页

![第 5 页](img/05.jpg)

Memory Organization and Addressing 存储器组织与寻址
What is chapter 5 about? 第5章讲的是什么？
This chapter explains how a computer's processor understands and executes machine 
instructions. It focuses on how instructions are designed, how data is stored, how the CPU 
accesses data from memory, and how processors improve execution speed.
本章阐述了计算机处理器如何理解并执行机器指令。重点探讨了指令的设计方式、数据的存储方式、
CPU 如何从内存中访问数据，以及处理器如何提升执行速度。

## 第 6 页

![第 6 页](img/06.jpg)

Memory Organization and Addressing 存储器组织与寻址

## 第 7 页

![第 7 页](img/07.jpg)

Little versus Big Endian 小端序与大端序
The endian refers to a computer architecture's "byte order," or the way computer stores bytes of 
a multiple-byte data element. 
“端序”一词指的是计算机架构的“字节顺序”，即计算机存储多字节数据元素各字节的方式。

## 第 8 页

![第 8 页](img/08.jpg)

Little versus Big Endian 小端序与大端序
Little Endian 小端序
Intel x86 processors store a two-byte integer with the least significant byte first, followed by the 
most significant byte. Intel x86 处理器存储两字节整数时，最低有效字节在前，最高有效字节在后。
This is called little-endian byte ordering. 这称为小端序字节顺序。
Big Endian 大端序
In big endian byte order, the most significant byte is stored at the lowest memory address, and the 
least significant byte is stored at the highest memory address. 在大端序中，最高有效字节存储在最低内
存地址，最低有效字节存储在最高内存地址。

## 第 9 页

![第 9 页](img/09.jpg)

Little versus Big Endian 小端序与大端序
In Big Endian, the MSB of the data is placed at the byte with the lowest address. 数据的最高有效字
节（MSB）被放在地址最低的字节处。
In Little Endian, the LSB of the data is placed at the byte with the lowest address.数据的最低有效字
节（LSB）被放在地址最低的字节处

## 第 10 页

![第 10 页](img/10.jpg)

Little versus Big Endian 小端序与大端序

## 第 11 页

![第 11 页](img/11.jpg)

Little versus Big Endian 小端序与大端序
On a big endian machine, this long integer would then be 
stored as:
Base Address + 0 = Byte3
Base Address + 1 = Byte2
Base Address + 2 = Byte1
Base Address + 3 = Byte0

## 第 12 页

![第 12 页](img/12.jpg)

Little versus Big Endian 小端序与大端序
Endian.. Refers to a computer architecture's "byte order", or the way computer stores the bytes of a 
multiple-byte data element.
Store the most significant Bytes at the 
Lower address
Store the most significant Bytes at the 
Higher address
Lower 
address
High 
address
Byte 3 Byte 2 Byte 1 Byte 0
High 
address
Lower 
address
Byte 3 Byte 2 Byte 1 Byte 0
Big endian Little endian

## 第 13 页

![第 13 页](img/13.jpg)

Little versus Big Endian 小端序与大端序
Ex. The Hex Value 12345678 Stored in Both Big and Little 
Endian Format
M L

## 第 14 页

![第 14 页](img/14.jpg)

## 第 15 页

![第 15 页](img/15.jpg)

Stacks versus Registers 栈与寄存器
Once byte ordering in memory is determined, the hardware designer must make some decisions on how the 
CPU should store data. This is the most basic means to differentiate ISAs. There are three choices:
1. A stack architecture
2. An accumulator architecture
3. A general purpose register (GPR) architecture
Internal Storage in the CPU: CPU 内部存储
一旦确定了内存中的字节顺序，硬件设计者就必须就 CPU 应如何存储数据做出一些决定。这是区分
ISA 的最基本方式。有三种选择：
1.栈架构
2.累加器架构
3.通用寄存器（GPR）架构

## 第 16 页

![第 16 页](img/16.jpg)

Stacks versus Registers 栈与寄存器
Internal Storage in the CPU: CPU 内部存储

## 第 17 页

![第 17 页](img/17.jpg)

Class is over 
Thanks!
