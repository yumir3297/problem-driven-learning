# Lec10 CPU Organization

来源：`COAS_10.pdf`（17 页）

> 图片按 110 dpi 渲染；文字为自动提取，顺序可能与版面不同，以图为准。

## 第 1 页

![第 1 页](img/01.jpg)

Lec. 10: CPU Organization || CPU 组织

## 第 2 页

![第 2 页](img/02.jpg)

Goals of chapter:
1. Describe the top–level organization of a modern stored–program computer;
specifically name and describe the four main components.
2. Describe some of the lower–level components, such as registers,
that are common to three of the four main components of the computer.
3. Define an assembly language for this simple computer and use that assembly
language to investigate the functioning of a stored program computer.
Goals

## 第 3 页

![第 3 页](img/03.jpg)

Marie: An Introduction to a Simple Computer
Why a Binary Computer? 为什么是二进制计算机？
The MARIE is typical of all modern computers in that it is a binary device. MARIE 与所有现代计算机
一样，是一个二进制设备
1.   All data are stored in binary format, and 所有数据都以二进制格式存储，并且
2.   All arithmetic is performed using two’s–complement binary conventions 所有算术运算都使用
二进制补码约定执行
Why not have decimal format?  Just create memory elements that store one of 10 values.
The answer has two parts.  Each is valid.
1.   It is easy to make binary storage devices and binary arithmetic devices.
2.   There are a number of significant design challenges in creating ten–state devices.  Mostly 
these have to do with electronic reliability.

## 第 4 页

![第 4 页](img/04.jpg)

Computer Basics and Organization 计算机基础与组成
The computer has four top–level components 计算机有四个顶层组件:
1.中央处理器（CPU）
2.主存储器
3.输入/输出设备，包括硬盘
4.用于促进其他组件之间通信的总线结构

## 第 5 页

![第 5 页](img/05.jpg)

Major Components Defined主要组件定义
1) The system memory (of which this computer has 512 MB) is used for transient storage of programs 
and data. This is accessed much like an array, with the memory address serving the function of an 
array index.系统内存（本计算机有 512 MB）用于临时存储程序和数据。访问方式很像数组，内
存地址起到数组索引的作用。
2) The Input / Output system (I/O System) is used for the computer to save data and programs 
and for it to accept input data and communicate output data.输入/输出系统（I/O 系统）用于计算机
保存数据和程序，以及接收输入数据和传输输出数据。
Technically,the hard drive is an I/O device.从技术上讲，硬盘是一种 I/O 设备。

## 第 6 页

![第 6 页](img/06.jpg)

1. Registers寄存器 → Hold data (store data) that be readily accessed by the CPU
2. ALU (算术逻辑单元) → Carries out logical and arithmetic operations as directed 
by control unit
3. Control Unit 控制单元 → Determine which actions to carry out according to the 
values in a pc register ( program counter).
Computer Basics and Organization 计算机基础与组成
The CPU has three top–level components.
CPU 有三个顶层组件。

## 第 7 页

![第 7 页](img/07.jpg)

Computer Basics and Organization 计算机基础与组成
Introduction to MARIE Computer Architecture / MARIE 计算机体系结构简介

## 第 8 页

![第 8 页](img/08.jpg)

The System Clock 系统时钟
Here are two depictions of the system clock that will be used in this course. 以下是本课程中将使用的系
统时钟的两种图示
3. The system clock regulates the execution of instructions in the CPU and
4. synchronizes all of the CPU components to prevent errors due to bad timing.
system bus and the I/O bus

## 第 9 页

![第 9 页](img/09.jpg)

The System Bus 系统总线
The system bus comprises a set of digital lines, each carrying a signal, power, or ground. 
系统总线由一组数字线路组成；每条线路承载信号、电源或地。
If the line carries a signal, that line is set either to logic 1 (often +5 volts) or logic 0 (often 0 volts). Think
of it as transmitting a Boolean variable, since a control unit can change the value on that line as a 
program executes. 如果线路承载信号，则该线路被置为逻辑 1（通常为 +5 伏）或逻辑 0（通常为 0 伏）。
可以把它看作传输一个布尔变量，因为该线路上的值可以在程序执行过程中被某个控制单元改变。

## 第 10 页

![第 10 页](img/10.jpg)

The System Bus 系统总线
➢ 高速总线比低速总线短。高速总线用于：
1.将 CPU 连接到主存储器， 2. 将 CPU 连接到图形系统，以及, 3. 可能将 CPU 连接到其他高速设备。
Note: 低速总线用于将 CPU 连接到 I/O 设备，可能包括主硬盘。

## 第 11 页

![第 11 页](img/11.jpg)

Buses Types
Convey bits from a device 
into another devices.
将位从一个设备传送到
另一个设备
Determine the direction 
of data flow and when 
each device can access 
the bus. 确定数据流的
方向以及每个设备何
时可以访问总线
Determine the location 
of source/destination of 
the data. 确定数据源/
目的地的位置
Data bus
Control bus
Address bus
A Bus is a group of wires that connects the CPU with other computer components. It transfers data between 
devices. 总线（Bus）是一组连接 CPU 和计算机其他部件的电线，用来传输数据。
The System Bus 系统总线

## 第 12 页

![第 12 页](img/12.jpg)

A Bus is a group of wires that connects the CPU with other computer components. It transfers data 
between devices. Only one device can use a shared bus at a time, which may cause a bottleneck and 
slow down communication. 总线（Bus）是一组连接 CPU 和计算机其他部件的电线，用来传输数据。共
享总线同一时间只能由一个设备使用，这可能造成通信瓶颈，降低速度。
The System Bus 系统总线

## 第 13 页

![第 13 页](img/13.jpg)

A bus can be Point-to-Point (two devices) or Multipoint (multiple devices). Devices can be Masters (send 
requests) or Slaves (respond to requests). 总线分为点对点总线（Point-to-Point，连接两个设备）和多点
总线（Multipoint，连接多个设备）。设备分为主设备（Master，发送请求）和从设备（Slave，响应请求）。
A bus
Point-to-
point
Multi-
points
The System Bus 系统总线

## 第 14 页

![第 14 页](img/14.jpg)

Because of this sharing, the bus protocol (set of usage rules) is very important. Often the lines of a bus dedicated to 
moving data are called the data bus. These data lines contain the actual information that must be moved from one 
location to another. Control lines indicate which device has permission to use the bus and for what purpose (reading 
or writing from memory or from an I/O device, for example). Control lines also transfer acknowledgments for bus 
requests, interrupts, and clock synchronization signals. Address lines indicate the location (in memory, for example) 
that the data should be either read from or written to. The power lines provide the electrical power necessary. 
由于总线是由多个设备共享的，因此总线协议（Bus Protocol，即一套使用规则）非常重要。
通常，总线中专门用于传输数据的线路称为数据总线（Data Bus）。这些数据线路承载着需要从一个位置
传输到另一个位置的实际信息。
▪ 控制线（Control Lines）： 用于指示哪个设备有权使用总线，以及使用总线的目的是什么，例如从内存
或 I/O 设备中读取数据，或者向其中写入数据。控制线还负责传输总线请求的确认信号、中断信号以及
时钟同步信号。
▪ 地址线（Address Lines）： 用于指明数据应该从哪个位置读取，或者写入哪个位置，例如内存中的某个
地址。
▪ 电源线（Power Lines）： 提供设备正常工作所需的电能。
The System Bus 系统总线

## 第 15 页

![第 15 页](img/15.jpg)

Typical bus transactions include sending an 
address (for a read or write), transferring 
data from memory to a register (a memory 
read), and transferring data to the memory 
from a register (a memory write). 
In addition, buses are used for I/O reads 
and writes from peripheral devices.
unidirectional
bidirectional
Notations Used for a Bus 总线使用的表示法
The System Bus 系统总线
典型的总线事务包括发送地址（用于读或写）、
将数据从存储器传输到寄存器（存储器读），
以及将数据从寄存器传输到存储器（存储器
写）。
此外，总线还用于从外围设备进行 I/O 读写。

## 第 16 页

![第 16 页](img/16.jpg)

Notations Used for a Bus 总线使用的表示法

## 第 17 页

![第 17 页](img/17.jpg)

Class is over 
Thanks!
