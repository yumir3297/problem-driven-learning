# Lec2 Data Representation

来源：`COAS2.pdf`（18 页）

> 图片按 110 dpi 渲染；文字为自动提取，顺序可能与版面不同，以图为准。

## 第 1 页

![第 1 页](img/01.jpg)

Lec.2: Data Representation
计算机数据表示

## 第 2 页

![第 2 页](img/02.jpg)

Class Objectives
▪ Why data representation is fundamental to computer organization
▪ How positional numbering systems work and why computers use binary
▪ How to convert between decimal, binary, octal, and hexadecimal
▪ How to represent signed integers (negative numbers) in computers
▪ How floating-point numbers are represented and their limitations

## 第 3 页

![第 3 页](img/03.jpg)

The connection is that bits 位, bytes 字节, and prefixes 前缀 describe how information 信息 is represented 表示 and 
stored 存储, and this helps us understand the difference between computer architecture 计算机体系结构 and 
computer organization 计算机组成.
Unit单位 Sym符号 Meaning 含义 / 意义 Approximate Size 大约大小 / 近似大小
Bit Bit 0 or 1 Smallest unit
Byte B 8 bits 8 bits
Kilobyte KB 1,024 bytes ≈ 1 thousand bytes
Megabyte MB 1,024 KB ≈ 1 million bytes
Gigabyte GB 1,024 MB ≈ 1 billion bytes
Terabyte TB 1,024 GB ≈ 1 trillion bytes
Petabyte PB 1,024 TB ≈ 1 quadrillion bytes
Bits, bytes, and prefixes

## 第 4 页

![第 4 页](img/04.jpg)

The Role of Data Representation
➢ It refers to the method of encoding 编码
numbers, text, images, and other information 
into binary format 二进制格式 (0s and 1s) that a 
computer processor 计算机处理器 and memory 
内存 can store 存储 and execute 执行.

## 第 5 页

![第 5 页](img/05.jpg)

The numeric systems 数字系统
The set of valid numerals 有效数字/数码 for a positional numbering system 位值计数系统 is equal in size to 
the radix 基数（进制） of that system. For example, there are 10 digits in the decimal system 十进制系统, 0 
through 9, and 3 digits for the ternary (base 3) system 三进制（3为基数）, 0, 1, and 2. The largest valid 
number in a radix system 进制系统 is one smaller than the radix, so 8 is not a valid numeral in any radix system 
smaller than 9. To distinguish among numbers in different radices 进制/基数, we use the radix as a subscript 下
标, such as in 3310 to represent the decimal number 十进制数 33.

## 第 6 页

![第 6 页](img/06.jpg)

The four key number systems四种关键数字系统
Decimal 十进制 10 0–9
Binary 二进制 2 0–1
Octal 八进制 8 0–7
Hexadecimal 十六进制 16 0–9, A–F

## 第 7 页

![第 7 页](img/07.jpg)

What is a radix (base)? 什么是基数 (进制)?
Base 10
0–9
Base 2
0–1
Base 8
0–7
Base 16
0–9, A–F
The largest valid digit is one less than the radix.
Example: base 3 uses 0, 1, and 2.
A radix can be written as a subscript to distinguish number systems.

## 第 8 页

![第 8 页](img/08.jpg)

The four key number systems四种关键数字系统
We usually focus on these four number systems 数字系统 because they are the most useful for understanding 
how computers represent and process data:
1) Decimal 十进制 — The number system humans use in everyday life. It helps us understand and 
interpret numerical values. 
2) Binary 二进制 — The fundamental number system of computers. Digital electronic circuits work 
naturally with two states, such as ON/OFF 开/关 or 1/0. 
3) Octal 八进制 — A more compact way to represent binary numbers. One octal digit 八进制位 represents 
exactly 3 binary bits 二进制位, making long binary numbers easier to read.
4) Hexadecimal 十六进制 — Another compact representation of binary numbers. One hexadecimal digit 
十六进制位 represents exactly 4 binary bits 二进制位. It is widely used in memory addresses 内存地址, 
machine code 机器码, and color codes 颜色代码.

## 第 9 页

![第 9 页](img/09.jpg)

1) Decimal 十进制 — The number system humans use in everyday life. 
It helps us understand and interpret numerical values. 
2) Binary 二进制 — The fundamental number system of computers. 
Digital electronic circuits work naturally with two states, such as 
ON/OFF 开/关 or 1/0. 
3) Octal 八进制 — A more compact way to represent binary numbers. 
One octal digit 八进制位 represents exactly 3 binary bits 二进制位, 
making long binary numbers easier to read.
4) Hexadecimal 十六进制 — Another compact representation of 
binary numbers. One hexadecimal digit 十六进制位 represents 
exactly 4 binary bits 二进制位. It is widely used in memory 
addresses 内存地址, machine code 机器码, and color codes 颜色
代码.

## 第 10 页

![第 10 页](img/10.jpg)

Gottfried Leibniz 戈特弗里德·莱布尼
茨 (1646–1716) was the first to 
generalize the idea of the (positional) 
decimal system （位值）十进制系统
to other bases 进制. 
Until the first binary digital computers 
二进制数字计算机 were built in the 
late 1940s, this system remained 
nothing more than a mathematical 
curiosity 数学上的奇趣/理论研究. 
Today, it lies at the heart of virtually 
every electronic device 电子设备 that 
relies on digital controls 数字控制.
DECIMAL TO BINARY CONVERSIONS 十进制到二进制的转换
Binary place values 二进制位值

## 第 11 页

![第 11 页](img/11.jpg)

Convert 14710 to binary.
2 |147   73 times with a remainder of 1
2 |73     36 times with a remainder of 1
2 |36     18 times with a remainder of 0
2 |18     9 times with a remainder of 0
2 |9       4 times with a remainder of 1
2 |4       2 times with a remainder of 0
2 |2       1 time with a remainder of 0
2 |1       0 times with a remainder of 1
Reading the remainders from bottom to top, we have: 14710= 100100112
▪ Decimal – Binary conversion
Binary place values

## 第 12 页

![第 12 页](img/12.jpg)

Binary place values 二进制位值
Standard conversion from binary to decimal

## 第 13 页

![第 13 页](img/13.jpg)

Binary place values
1
128
0
64
1
32
1
16
0
8
1
4
1
2
0
1
10110110₂ = 128 + 32 + 16 + 4 + 2 = 182₁₀
A 1 means that place value contributes; a 0 means it does not.
▪ Binary – Decimal conversion 二进制到十进制的转换

## 第 14 页

![第 14 页](img/14.jpg)

Octal place values 八进制位值
1. Octal → Decimal 八进制 → 十进制
• Use the positional-value method 位值法.
• Each octal digit is multiplied by a power of 8:
• Example: Convert 𝟏𝟓𝟕𝟖 to decimal
𝟏𝟓𝟕𝟖 = 𝟏 ∗ 𝟖𝟐 + 𝟓 ∗ 𝟖𝟏 + 𝟕 ∗ 𝟖𝟎
= 𝟔𝟒 ∗ 𝟒𝟎 ∗ 𝟕
𝟏𝟓𝟕𝟖 = 𝟏𝟏𝟏𝟏𝟎

## 第 15 页

![第 15 页](img/15.jpg)

Octal place values 八进制位值
2. Decimal → Octal 十进制→八进制
Use the division–remainder method
𝟏𝟓𝟕𝟖 = 𝟏 ∗ 𝟖𝟐 + 𝟓 ∗ 𝟖𝟏 + 𝟕 ∗ 𝟖𝟎
= 𝟔𝟒 ∗ 𝟒𝟎 ∗ 𝟕
𝟏𝟓𝟕𝟖 = 𝟏𝟏𝟏𝟏𝟎
Calculation Quotient Remainder
111 | 8 13 7
13   | 8 1 5
1     | 8 0 1

## 第 16 页

![第 16 页](img/16.jpg)

Hexadecimal digits
0
0
1
1
2
2
3
3
4
4
5
5
6
6
7
7
8
8
9
9
A
10
B
11
C
12
D
13
E
14
F
15
❑ Hexadecimal uses 0–9 and A–F for values 10–15.
❑ One hexadecimal digit corresponds to four binary bits.
Hexadecimal place values

## 第 17 页

![第 17 页](img/17.jpg)

Why hexadecimal is convenient?
1 1 0 1 0 1 1 0
1101 0110
D 6
11010110₂ = D6₁₆
Group binary digits into 4-bit 
nibbles. Convert each nibble to 
one hexadecimal digit. This 
produces a shorter, easier-to-
read form.

## 第 18 页

![第 18 页](img/18.jpg)

Class is over 
Thanks
