# Lec9 Sequential Circuits

来源：`COAS_9.pdf`（23 页）

> 图片按 110 dpi 渲染；文字为自动提取，顺序可能与版面不同，以图为准。

## 第 1 页

![第 1 页](img/01.jpg)

Lec. 9: SEQUENTIAL CIRCUITS 时序电路

## 第 2 页

![第 2 页](img/02.jpg)

BOOLEAN ALGEBRA 布尔代数
OUTLINES
❑ Introduction to Sequential Logic Circuits / 时序逻辑电路简介
❑ Basic Concepts of Flip-Flops and Data Storage / 触发器与数据存储的基本概念
❑ SR Flip-Flop: Inputs, Operations, and Truth Table / SR触发器：输入、工作原理与真值表
❑ D Flip-Flop: Data Input, Clock Signal, and Output / D触发器：数据输入、时钟信号与输出
❑ JK Flip-Flop: Inputs, Operations, and Truth Table / JK触发器 ：输入、工作原理与真值表
❑ Clock Edges: Rising Edge and Falling Edge / 时钟边沿：上升沿与下降沿

## 第 3 页

![第 3 页](img/03.jpg)

Learning objectives / 学习目标
1) Understand the basic concepts and functions of Flip-Flops / 理解触发器的基本概念与功能。
2) Explain the operation of SR, D, and JK Flip-Flops / 解释SR、D和JK触发器的工作原理。
3) Analyze and interpret Flip-Flop truth tables / 分析和理解触发器的真值表。
4) Understand clock signals, rising edges, and falling edges / 理解时钟信号、上升沿和下降沿。
5) Interpret timing diagrams and determine output states / 识读时序图并判断输出状态。
6) Identify the applications of Flip-Flops in registers and digital systems / 了解触发器在寄存器和
数字系统中的应用。

## 第 4 页

![第 4 页](img/04.jpg)

In the previous section we studied combinational logic. We have approached our study of Boolean 
functions by examining the variables, the values for those variables, and the function outputs that 
depend solely on the values of the inputs to the functions. If we change an input value, this has a 
direct and immediate impact on the value of the output. 
The major weakness of combinational circuits is that there is no concept of storage—they are 
memoryless. This presents us with a bit of a dilemma. We know that computers must have a way to 
remember values. Consider a much simpler digital circuit needed for a soda machine. 组合电路的主
要弱点是没有存储的概念—它们是无记忆的这给我们带来了一点困境我们知道计算机必须有一种记住值
的方式, 考虑一个用于自动售货机的更简单的数字电路。
SEQUENTIAL CIRCUITS 时序电路

## 第 5 页

![第 5 页](img/05.jpg)

A sequential circuit defines its output as a function of both its current inputs and its previous inputs. 时序
电路的输出是其当前输入和先前输入的函数。
Therefore, the output depends on past inputs. 因此，输出取决于过去的输入。
To remember previous inputs, sequential circuits must have some sort of storage element. 为了记住先前的
输入，时序电路必须具有某种存储元件。
We typically refer to this storage element as a flip-flop. 我们通常将这个存储元件称为触发器。
The state of this flip-flop is a function of the previous inputs to the circuit. 该触发器的状态是电路先前输入的
函数。
Therefore, pending output depends on both the current inputs and the current state of the circuit. 因此，待
定输出取决于当前输入和电路的当前状态
Basic Concepts 
SEQUENTIAL CIRCUITS 时序电路

## 第 6 页

![第 6 页](img/06.jpg)

A level-triggered circuit is allowed to change state whenever the clock signal is either high or low. 
Many people use the terms latch and flip-flop interchangeably.平触发电路允许在时钟信号为高电平或
低电平时改变状态, 许多人将锁存器和触发器这两个术语互换使用, 
Technically, a latch is level triggered, whereas a flip-flop is edge triggered.
In order to “remember” a past state, sequential circuits rely on a concept called feedback. This 
simply means the output of a circuit is fed back as an input to the same circuit. Avery simple feedback 
circuit uses two NOT gates. 从技术上讲，锁存器是电平触发的，而触发器是边沿触发的, 为了"记住"过
去的状态，时序电路依赖于一种称为反馈的概念。这简单来说意味着电路的输出被反馈作为同一电路
的输入。一个非常简单的反馈电路使用两个非门。
Flip-Flops 触发器
Storage element

## 第 7 页

![第 7 页](img/07.jpg)

In this figure, if Q is 0, it will always be 0. 在图中，如果 Q 为 0，它将始终为 0。If Q is 1, it will always be 1. 
如果 Q 为 1，它将始终为 1。
This is not a very interesting or useful circuit, but it allows you to see how feedback works. 这不是一个非常有
趣或有用的电路，但它可以让你看到反馈是如何工作的。
Flip-Flops 触发器
Storage element

## 第 8 页

![第 8 页](img/08.jpg)

Flip-Flops 触发器
2. Why do we need flip-flops? 为什么我们需要触发器？
Because a computer does not just need to process data; it also needs to store it. 因为计算机不仅需要处
理数据，还需要存储数据。
For example:
a. - Storing a temporary value 存储临时值.
b. - Building registers 构建寄存器.
c. - Building counters 构建计数器.
d. - Contributing to the construction of memory 有助于存储器的构建.
e. - Storing the states of a processor during the execution of instructions 在指令执行过程中存储处理器
的状态.
Thus, a flip-flop is one of the fundamental components for building digital storage units. 因此，触发器是构
建数字存储单元的基本组件之一

## 第 9 页

![第 9 页](img/09.jpg)

Before we discuss sequential logic, we must first introduce a way to order events. (The fact that a sequential circuit uses p ast
inputs to determine present outputs indicates we must have event ordering.) 
• Clock时钟: Generates regular pulses at precise time intervals to synchronize circuit operations. 以精确的时间间隔生成规则
脉冲，以同步电路操作。
• Clock Cycle Time时钟周期时间: The time interval between two consecutive clock pulses.两个连续时钟脉冲之间的时间间隔。
• Clock Speed时钟速度: Measured in MHz (millions of pulses per second). 以 MHz（每秒数百万个脉冲）为单位测量。
• Synchronous Circuits 同步电路: Use clocks to determine when the circuit updates its stored state. 使用时钟来确定电路何
时更新其存储状态。
• Edge-Triggered Circuits边沿触发电路: Change their state only at the rising or falling edge of the clock signal. 仅在时钟信
号的上升沿或下降沿改变其状态。.
SEQUENTIAL CIRCUITS 时序电路
Clocks 时钟

## 第 10 页

![第 10 页](img/10.jpg)

A Clock Signal Indicating Discrete Instances of Time
Clocks in Sequential Circuits
▪ Clock: Generates regular pulses at precise time intervals to synchronize circuit operations.
▪ Clock Cycle Time: The time interval between two consecutive clock pulses.
▪ Clock Speed: Measured in MHz (millions of pulses per second).
▪ Synchronous Circuits: Use clocks to determine when the circuit updates its stored state.
▪ Edge-Triggered Circuits: Change their state only at the rising or falling edge of the clock signal.
Key Concept: Clocks control when a sequential circuit updates its state, ensuring that operations 
occur in an organized and synchronized manner.
Clocks 时钟

## 第 11 页

![第 11 页](img/11.jpg)

Clocks 时钟

## 第 12 页

![第 12 页](img/12.jpg)

A more useful feedback circuit is composed of two NOR gates resulting in the most basic memory unit called an 
SR flip-flop. 一个更有用的反馈电路由两个或非门组成，构成最基本的存储单元，称为 SR 触发器。
SR stands for "set/reset." SR 代表"置位/复位"。
The logic diagram for the SR flip-flop is given in Figure 3.19. SR 触发器的逻辑图见图 3.19。
Flip-Flops 触发器

## 第 13 页

![第 13 页](img/13.jpg)

We can describe any flip-flop by using a characteristic table, which indicates what the next state should be 
based on the inputs and the current state, Q. The notation Q(t) represents the current state, and Q(t + 1) 
indicates the next state, or the state the flip-flop should enter after the clock has been pulsed. Figure 3.20 
shows the actual implementation of the SR sequential circuit and its characteristic table. 
我们可以通过特性表来描述任何触发器，该表根据输入和当前状态 Q 指明下一个状态应该是什么。符号 Q(t) 
表示当前状态，Q(t + 1) 表示下一个状态，即时钟脉冲之后触发器应进入的状态。图 3.20 展示了 SR 时序电
路的实际实现及其特性表。
Flip-Flops 触发器
SR Flip-Flop SR 触发器
(a) (b)
a) The Actual SR Flip-Flop
b) The Characteristic Table for the SR Flip-Flop

## 第 14 页

![第 14 页](img/14.jpg)

Flip-Flops 触发器
SR Flip-Flop SR 触发器
a) The Actual SR Flip-Flop
b) The Characteristic Table for the SR Flip-Flop
Example: Draw the output shape 
flip-flops (SR) in case the edge is 
down (falling) 画出边沿为下降沿
（下降）情况下 SR 触发器的输
出波形
1
0
0
1
1
0
0
0
0 0
1
1
0 0
𝐐

## 第 15 页

![第 15 页](img/15.jpg)

An SR flip-flop exhibits interesting behavior. There are three inputs: S, R, and the 
current output Q(t). We create the truth table shown in Table 3.13 to illustrate how 
this circuit works. When (S,R) = (1,0), the circuit output is set to 1.
SR 触发器表现出有趣的行为。它有三个输入：S、R 和当前输出 Q(t)。我们创建表 3.13 
所示的真值表来说明这个电路的工作原理
For example, If S is 0 and R is 0, and the current state, Q(t), is 0, then the next 
state, Q(t + 1), is also 0. If S is 0 and R is 0, and Q(t) is 1, then Q(t+1) is 1. Actual 
inputs of (0,0) for (S,R) result in no change when the clock is pulsed. Following a 
similar argument, we can see that inputs (S,R) = (0,1) force the next state, Q(t + 1), 
to 0 regardless of the current state (thus forcing a reset on the circuit output).
When (S,R) = (1,0), the circuit output is set to 1. 
Flip-Flops 触发器
SR Flip-Flop / SR 触发器
Truth Table for SR Flip-Flop
例如，如果 S 为 0、R 为 0，且当前状态 Q(t) 为 0，则下一个状态 Q(t + 1) 也为 0。如果 S 为 0、R 为 0，且 Q(t) 为
1，则 Q(t+1) 为 1。当 (S,R) 的实际输入为 (0,0) 时，时钟脉冲到来时不会发生任何变化。按照类似的推理，我们
可以看到输入 (S,R) = (0,1) 会强制下一个状态 Q(t + 1) 为 0，无论当前状态如何（从而强制电路输出复位）。
当 (S,R) = (1,0) 时，电路输出被置位为 1。

## 第 16 页

![第 16 页](img/16.jpg)

FIGURE 3.21 a) A JK Flip-Flop                          b) The JK Characteristic Table                  c) A JK Flip-Flop as a Modified SR Flip-Flop
We can add some conditioning logic to our SR flip-flop to ensure that the illegal state never arises—we simply 
modify the SR flip-flop as shown in Figure 3.21. This results in a JK flip-flop. JK flip-flops were named after the 
Texas Instruments engineer, Jack Kilby, who invented the integrated circuit in 1958. 
我们可以给 SR 触发器添加一些条件逻辑，以确保非法状态永远不会出现—我们只需按图 3.21 所示修改 SR 触发器。
这样就得到了 JK 触发器。JK 触发器以德州仪器工程师杰克·基尔比（Jack Kilby）命名，他于 1958 年发明了集成电路
JK flip-flop / JK 触发器
Flip-Flops 触发器

## 第 17 页

![第 17 页](img/17.jpg)

JK flip-flop / JK 触发器
Flip-Flops 触发器

## 第 18 页

![第 18 页](img/18.jpg)

JK flip-flop / JK 触发器
Flip-Flops 触发器
Example: Draw the output shape flip flops (JK) in case the edge is 
high.

## 第 19 页

![第 19 页](img/19.jpg)

FIGURE 3.22 a) A D Flip-Flop             b) The D Characteristic Table            c) A D Flip-Flop as a Modified SR Flip-Flop
Another variant of the SR flip-flop is the D (data) flip-flop. A D flip-flop is a true representation of physical 
computer memory. This sequential circuit stores one bit of information. If a 1 is asserted on the input line D, 
and the clock is pulsed, the output line Q becomes a 1. If a 0 is asserted on the input line and the clock is 
pulsed, the output becomes 0. Remember that output Q represents the current state of the circuit. 
SR 触发器的另一种变体是 D（数据）触发器。D 触发器是物理计算机内存的真实表示。这个时序电路存
储一位信息。如果在输入线 D 上置位 1，并且时钟脉冲到来，则输出线 Q 变为 1。如果在输入线上置位
0，并且时钟脉冲到来，则输出变为 0。请记住，输出 Q 表示电路的当前状态。
因此，输出值为 1 意味着电路当前正在"存储"值 1。图 3.22 表明，D 触发器实际上是经过修改的 SR 触发
器。
D flip-flop / D 触发器
Flip-Flops 触发器

## 第 20 页

![第 20 页](img/20.jpg)

D flip-flop / D 触发器
Flip-Flops 触发器
Clock D Q (Next State)
↑ 0 0
↑ 1 1
No active edge X Previous Q
Main idea主要思想：
D Flip-Flop stores the value of D at the active clock edge and holds that value until the next active edge.
D 触发器在有效时钟边沿存储 D 的值，并保持该值直到下一个有效时钟边沿。

## 第 21 页

![第 21 页](img/21.jpg)

D flip-flop / D 触发器
Flip-Flops 触发器
Clock D Q (Next State)
↑ 0 0
↑ 1 1
No active edge X Previous Q
Event CLK D Q
Initial state – 0 0
Rising Edge 1 ↑ 0 0
Rising Edge 2 ↑ 1 1
Rising Edge 3 ↑ 0 0
Rising Edge 4 ↑ 0 0
Rising Edge 5 ↑ 1 1

## 第 22 页

![第 22 页](img/22.jpg)

D flip-flop / D 触发器
Flip-Flops 触发器
Main idea主要思想：
D Flip-Flop stores the value of D at the active 
clock edge and holds that value until the next 
active edge. 
D 触发器在有效时钟边沿存储 D 的值，并保
持该值直到下一个有效时钟边沿。
Flip-Flop Stored Bit
FF1 1
FF2 0
FF3 1
FF4 1
So, we stored: 1011 One register

## 第 23 页

![第 23 页](img/23.jpg)

Class is over 
Thanks!
