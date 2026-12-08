# Lec4–5 Complement Systems and Character Codes

来源：`COAS_4&5.pdf`（26 页）

> 图片按 110 dpi 渲染；文字为自动提取，顺序可能与版面不同，以图为准。

## 第 1 页

![第 1 页](img/01.jpg)

Lec.4: Data Representation (Complement systems)
计算机数据表示 (补码系统)

## 第 2 页

![第 2 页](img/02.jpg)

In computer architecture 计算机体系结构 and digital 
logic 数字逻辑, Complement Systems 补码系统 are 
mathematical techniques used by hardware to represent 
signed numbers 有符号数 and simplify arithmetic 
operations 算术运算. Since digital processors 数字处理器
are naturally optimized for addition 加法, building a 
completely separate hardware circuit for subtraction 减法
is inefficient and expensive. Complement systems 
elegantly solve this by transforming subtraction 减法 into 
an addition operation 加法运算, allowing the same 
physical adder 加法器 circuit to handle both tasks.
Complement Systems补码系统

## 第 3 页

![第 3 页](img/03.jpg)

Complement Systems补码系统
Original Complement
0 1
1 0
Therefore:
What is One’s Complement? (什么是反码？)

## 第 4 页

![第 4 页](img/04.jpg)

One’s Complement 反码
Original Complement
0 1
1 0
Therefore:
What is One’s Complement? (什么是反码？)

## 第 5 页

![第 5 页](img/05.jpg)

One’s Complement 反码
So, 
Important: We don't use a separate sign bit. 
The negative number itself is represented by 
its complement.
Example:
Example:
Why Do We Use It for Negative Numbers?

## 第 6 页

![第 6 页](img/06.jpg)

One’s Complement 反码
Example 2.16 + Decimal Analogy

## 第 7 页

![第 7 页](img/07.jpg)

One’s Complement 反码
Example 2.16 + Decimal Analogy

## 第 8 页

![第 8 页](img/08.jpg)

One’s Complement 反码

## 第 9 页

![第 9 页](img/09.jpg)

Two’s Complement (二进制补码)
Two’s complement is an example of a radix complement. Given a number N in base r having d digits, the 
radix complement of N is defined to be 𝑟𝑑 − N for N ≠ 0 and 0 for N = 0. The radix complement is often more 
intuitive than the diminished radix complement. Using our odometer example, the ten’s complement of going 
forward 2 miles is 102 − 2 = 998, which we have already agreed indicates a negative (backward) distance. 
Similarly, in binary, the two’s complement of the 4-bit number 00112 is 24 − 00112 = 100002 −00112 = 11012.
Two’s complement is simply one’s complement plus 1: flip all bits and add 1. This makes addition and 
subtraction easier because there is no end carry-around; any carry from the high-order bit is discarded. Only 
negative numbers need to be converted to two’s complement notation.
EXAMPLE:  Express 2310, −2310, and −910 in 8-bit binary two’s complement form.
2310 = +(000101112) = 000101112
−2310 = −(000101112) = 111010002 + 1 = 111010012
−910 = −(000010012) = 111101102 + 1 = 111101112

## 第 10 页

![第 10 页](img/10.jpg)

Two’s Complement (二进制补码)
Add 910 to −2310 using two’s complement arithmetic.
Example:
0 0 0 0 1 0 0 1       (9)
+   1 1 1 0 1 0 0 1    +(–23)
1 1 1 1 0 0 1 0       –1410

## 第 11 页

![第 11 页](img/11.jpg)

Two’s Complement (二进制补码)
Example: Find the sum of 2310 and −910 in binary using two’s complement arithmetic.
1 1  1      1  1  1 carries
0  0  0  1  0  1  1  1 (23)
+ 1  1  1  1  0  1  1  1 + (Discard 9)
0  0  0  0  1  1  1  0     1410
Discard 
carry
Overflow occurs when:
❑ Adding two positive numbers gives a negative result.
❑ Adding two negative numbers gives a positive result.
Overflow cannot occur when adding a positive and a negative number.
To detect overflow, compare the two carries around the sign bit (MSB):
❑ Carry in = Carry out → No overflow ✅
❑ Carry in ≠ Carry out → Overflow ⚠️

## 第 12 页

![第 12 页](img/12.jpg)

ASCII
While IBM was busy building its iconoclastic System/360, other equipment makers were trying to devise better 
ways for transmitting data between systems. The American Standard Code for Information Interchange (ASCII) is 
one outcome of these efforts. ASCII is a direct descendant of the coding schemes used for decades by teletype 
(telex) devices.
CHARACTER CODES (字符编码)

## 第 13 页

![第 13 页](img/13.jpg)

CHARACTER CODES (字符编码)
EBCDIC Code: Shows how 
characters, numbers, and 
symbols are represented using 
binary codes.

## 第 14 页

![第 14 页](img/14.jpg)

CHARACTER CODES (字符编码)
The EBCDIC Code (Values Given in Binary Zone-Digit Format)

## 第 15 页

![第 15 页](img/15.jpg)

CHARACTER CODES (字符编码)
Unicode 统一码
Unicode is a 16-bit alphabet that is downward compatible with ASCII and the Latin-1 character set. It is conformant 
with the ISO/IEC 10646-1 international alphabet. Because the base coding of Unicode is 16 bits, it has the capacity 
to encode the majority of characters used in every language of the world. If this weren’t enough, Unicode also 
defines an extension mechanism that will allow for the coding of an additional million characters. This is sufficient 
to provide codes for every written language in the history of civilization.

## 第 16 页

![第 16 页](img/16.jpg)

CHARACTER CODES (字符编码)
Unicode 统一码
ASCII Code: Shows the 
numeric codes used to 
represent letters, 
numbers, and symbols.

## 第 17 页

![第 17 页](img/17.jpg)

CHARACTER CODES (字符编码)
The ASCII Code (Values Given in Decimal)
 Unicode Codespace
ASCII Code: Shows the numeric codes used 
to represent letters, numbers, and symbols.
Unicode Codespace: Shows how Unicode assigns code 
ranges to different character groups, including 
Chinese, Japanese, and Korean characters.

## 第 18 页

![第 18 页](img/18.jpg)

❑ ASCII, EBCDIC, and Unicode represent characters unambiguously in computer memory.
❑ During data transmission 数据传输 and data recording 数据记录, long sequences of 0s and 1s can become 
blurred 信号失真 due to timing drift and physical limitations of storage media.
❑ Signal transitions 信号转换 between high and low states help maintain synchronization 同步.
❑ Therefore, character codes are often translated 转换 into other codes better suited for storage 存储 or 
transmission 传输.
❑ Data encoding 数据编码 is the process of converting character codes into a format optimized for reliable 
storage or transmission.
❑ Different coding methods are designed for different recording and communication systems 记录与通信系统
. 
CODES FOR DATA RECORDING AND TRANSMISSION 
数据记录与传输编码

## 第 19 页

![第 19 页](img/19.jpg)

▪ Non-Return-to-Zero Code
3-bit Code Words: Shows eight different binary patterns and their corresponding code words
CODES FOR DATA RECORDING AND TRANSMISSION 数据
记录与传输编码

## 第 20 页

![第 20 页](img/20.jpg)

CODES FOR DATA RECORDING AND TRANSMISSION 数据
记录与传输编码
▪ Non-Return-to-Zero-Invert Encoding
NRZ Encoding: Explains how binary data is represented by high and low signal levels.
NRZI Encoding: Explains how changes in signal level represent binary data.

## 第 21 页

![第 21 页](img/21.jpg)

▪ Frequency Modulation
Manchester Coding: Shows how a transition within each bit represents data, including the magnetic flux 
pattern.
CODES FOR DATA RECORDING AND TRANSMISSION 数据
记录与传输编码

## 第 22 页

![第 22 页](img/22.jpg)

▪ Frequency Modulation
Frequency Modulation Coding: Explains how changes in frequency represent binary data.
CODES FOR DATA RECORDING AND TRANSMISSION 数据
记录与传输编码

## 第 23 页

![第 23 页](img/23.jpg)

▪ Run-Length-Limited Code
Run-length-limited (RLL) is a coding method in which block character code words such as ASCII or EBCDIC are 
translated into code words specially designed to limit the number of consecutive zeros appearing in the code. 
An RLL(d, k) code allows a minimum of d and a maximum of k consecutive zeros to appear between any pair of 
consecutive ones.
CODES FOR DATA RECORDING AND TRANSMISSION 数据
记录与传输编码

## 第 24 页

![第 24 页](img/24.jpg)

RLL (2,7) Probability Tree: Shows the possible encoding paths and their probabilities
RLL (2,7) Coding: Shows how binary patterns are converted into RLL code words.
▪ Run-Length-Limited Code
CODES FOR DATA RECORDING AND TRANSMISSION 数据
记录与传输编码

## 第 25 页

![第 25 页](img/25.jpg)

MFM vs. RLL (2,7): Compares the two encoding methods using the word OK and the number of signal transitions.
Magnetic Behaviors as Bit Density Increases: Shows how magnetic flux changes become closer together as bit 
density increases.
▪ Run-Length-Limited Code
CODES FOR DATA RECORDING AND TRANSMISSION 数据
记录与传输编码

## 第 26 页

![第 26 页](img/26.jpg)

Class is over 
Thanks
