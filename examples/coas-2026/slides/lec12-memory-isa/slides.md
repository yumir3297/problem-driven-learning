# Lec12 Memory Organization and Addressing

来源：`COAS_12.pdf`（23 页）

> 图片按 110 dpi 渲染；文字为自动提取，顺序可能与版面不同，以图为准。

## 第 1 页

![第 1 页](img/01.jpg)

Lec. 12: Memory Organization and Addressing
存储器组织与寻址

## 第 2 页

![第 2 页](img/02.jpg)

Memory Organization and Addressing 存储器组织与寻址
1. MARIE Architecture & Components: Overview of the simple machine model, including its 4K-word 
memory, 16-bit word size, and the seven core registers (AC, MAR, MBR, PC, IR, InREG, OutREG).
2. Instruction Format & ISA: Analysis of the 16-bit instruction structure (4-bit opcode + 12-bit address) 
and the complete MARIE instruction set (Load, Store, Add, Subt, Input, Output, Halt, Skipcond, Jump). 
3. Data Flow & Bus Operations: Examination of how data moves between memory and registers via the 
system bus during fetch, decode, and execute cycles. 
4. Instruction Execution (RTN): Step-by-step walkthrough of specific operations (LOAD, STORE, ADD, 
SUBT, INPUT, OUTPUT) using Register Transfer Notation with practical examples.
Outlines

## 第 3 页

![第 3 页](img/03.jpg)

Memory Organization and Addressing 存储器组织与寻址
❑ Describing the fundamental components of the MARIE computer architecture, including its memory 
organization and register set. 
❑ Explaining the function of each register (AC, MAR, MBR, PC, IR, InREG, OutREG) within the CPU. 
❑ Analyzing the 16-bit MARIE instruction format, distinguishing between the opcode and the address fields. 
❑ Decoding binary instructions into their corresponding assembly operations (e.g., recognizing 0001 as 
Load). 
❑ Tracing the execution of specific instructions (Load, Store, Add, Subtract, Input, Output) using Register 
Transfer Notation (RTN) and data flow paths.
Class Objectives

## 第 4 页

![第 4 页](img/04.jpg)

Memory Organization and Addressing 存储器组织与寻址
MARIE, a Machine Architecture that is Really Intuitive and Easy, is a simple architecture consisting of memory 
(to store programs and data) and a CPU (consisting of an ALU and several registers). It has all the functional 
components necessary to be a real working computer..
The Architecture
MARIE has the following characteristics:
• Binary, two’s complement
• Stored program, fixed word length
• Word (but not byte) addressable
• 4K words of main memory (this implies 12 bits per address)
• 16-bit data (words have 16 bits)
• 16-bit instructions, 4 for the opcode and 12 for the address
• A 16-bit accumulator (AC)
• A 16-bit instruction register (IR)
• A 16-bit memory buffer register (MBR)
• A 12-bit program counter (PC)
• A 12-bit memory address register (MAR)
• An 8-bit input register
• An 8-bit output register

## 第 5 页

![第 5 页](img/05.jpg)

In MARIE, there are seven registers, as follows:
• AC: The accumulator, which holds data values. This is a general purpose register and holds data that the 
CPU needs to process. Most computers today have multiple general purpose registers.
• MAR: The memory address register, which holds the memory address of the data being referenced.
• MBR: The memory buffer register, which holds either the data just read from memory or the data ready 
to be written to memory.
• PC: The program counter, which holds the address of the next instruction to be executed in the program.
• IR: The instruction register, which holds the next instruction to be executed.
• InREG: The input register, which holds data from the input device.
• OutREG: The output register, which holds data for the output device.
Registers and Buses 寄存器与总线

## 第 6 页

![第 6 页](img/06.jpg)

MARIE Architecture / MARIE 架构存

## 第 7 页

![第 7 页](img/07.jpg)

Registers and Buses 寄存器与总线

## 第 8 页

![第 8 页](img/08.jpg)

Registers and Buses 寄存器与总线

## 第 9 页

![第 9 页](img/09.jpg)

The Instruction Set Architecture 指令集架构
We mentioned previously that each instruction for MARIE consists of 16 bits. The most significant 4 
bits, bits 12–15, make up the opcode that specifies the instruction to be executed (which allows for a total 
of 16 instructions). The least significant 12 bits, bits 0–11, form an address.

## 第 10 页

![第 10 页](img/10.jpg)

The Instruction Set Architecture 指令集架构

## 第 11 页

![第 11 页](img/11.jpg)

The Instruction Set Architecture 指令集架构

## 第 12 页

![第 12 页](img/12.jpg)

The Instruction Set Architecture 指令集架构

## 第 13 页

![第 13 页](img/13.jpg)

The Instruction Set Architecture 指令集架构
The leftmost 4 bits indicate the opcode, or the instruction to be executed. 0001 is binary for 1, which represents 
the Load instruction. The remaining 12 bits indicate the address of the value we are loading, which is address 3 
in main memory. This instruction causes the data value found in main memory, address 3, to be copied into the 
AC. Consider another instruction:

## 第 14 页

![第 14 页](img/14.jpg)

The Instruction Set Architecture 指令集架构
The leftmost four bits, 0011, are equal to 3, which is the Add instruction. The address bits indicate address 
00D in hex (or 13 decimal). We go to main memory, get the data value at address 00D, and add this value to 
the AC. The value in the AC would then change to reflect this sum.
One more example follows:

## 第 15 页

![第 15 页](img/15.jpg)

1. LOAD X – Load data from memory into AC
Opcode: 0010
Purpose: Load the contents of memory location X into the Accumulator.
RTN:
Ex. Assume:
•Memory location 100 contains 25.
•AC initially contains 0.
Execution:
1.MAR receives address 100.
2.MBR receives the data stored at memory location 100.
3.AC receives the contents of MBR.
Memory[100]                                                  25
AC                                                                      25
Register Transfer Notation 寄存器传输表示法

## 第 16 页

![第 16 页](img/16.jpg)

2. STORE X – Store AC into memory
Opcode: 0010
Purpose: Store the contents of AC into memory location X.
RTN:
Ex. Assume:
•AC = 50.
•Memory location 200 is empty or contains an old value.
Execution:
1.MAR receives address 200.
2.MBR receives the contents of AC (50).
3.Memory location 200 receives the contents of MBR.
Result:
AC                                               50
Memory[200]                           50
Register Transfer Notation 寄存器传输表示法

## 第 17 页

![第 17 页](img/17.jpg)

3. ADD X – Add data from memory to AC
Opcode: 0011
Purpose: Add the contents of memory location X to the value in AC..
RTN:
Ex. Assume:
•AC = 10.
•Memory[300] = 5.
Execution:
1.MAR receives address 300.
2.MBR receives 5 from memory.
3.ALU adds AC and MBR.
4.The result is stored in AC.
Register Transfer Notation 寄存器传输表示法

## 第 18 页

![第 18 页](img/18.jpg)

4. SUBT X – Subtract data from A
Opcode: 0100
Purpose: Subtract the contents of memory location X from AC.
RTN:
Ex. Assume:
•AC = 20.
•Memory[400] = 8.
Register Transfer Notation 寄存器传输表示法

## 第 19 页

![第 19 页](img/19.jpg)

5. INPUT – Receive data from the keyboard
Opcode: 0101
Purpose: Receive an input value and place it into AC.
RTN:
𝐴𝐶 ← 𝐼𝑛𝑅𝐸𝐺
Ex:
The user enters the number 35.
Execution:
1. The input value is placed into InREG.
2. AC receives the value from InREG.
𝐴𝐶 ← 35
Register Transfer Notation 寄存器传输表示法

## 第 20 页

![第 20 页](img/20.jpg)

6. OUTPUT – Display the contents of AC
Opcode: 0110
Purpose: Send the value in AC to the output device.
RTN:
𝑂𝑢𝑡𝑅𝐸𝐺 ← 𝐴𝐶
Ex:
Assume AC = 75.
Register Transfer Notation 寄存器传输表示法

## 第 21 页

![第 21 页](img/21.jpg)

7. HALT – Stop program execution
Opcode: 0111
Purpose: Terminate program execution.
Ex.
Register Transfer Notation 寄存器传输表示法

## 第 22 页

![第 22 页](img/22.jpg)

Register Transfer Notation 寄存器传输表示法
IR[11–10] Condition Action
00 AC less than 0 Skip next instruction.
01 AC equal to 0 Skip next instruction.
10 AC greater than 0 Skip next instruction.
11 Undefined / error condition No defined operation.
8. SKIPCOND – Skip the next instruction if a condition is true
Opcode: 1000
Purpose: Check the value in AC and skip the next instruction if the specified condition is satisfied.
The condition is determined by bits 11 and 10 of the IR.

## 第 23 页

![第 23 页](img/23.jpg)

Class is over 
Thanks!
