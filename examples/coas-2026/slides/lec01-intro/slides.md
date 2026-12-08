# Lec1 Introduction to Computer Architecture

来源：`COAS1.pdf`（31 页）

> 图片按 110 dpi 渲染；文字为自动提取，顺序可能与版面不同，以图为准。

## 第 1 页

![第 1 页](img/01.jpg)

Lec1: Introduction to computer architecture

## 第 2 页

![第 2 页](img/02.jpg)

✓ Distinction between computer organization and architecture
✓ Trace the historical evolution of computing technology
✓ Identify the three basic components of computer systems
✓ Explain the computer level hierarchy
✓ Define and measure computer system performance
✓ Apply practical knowledge to real computer systems
✓ Conduct hardware familiarization experiments
Class Objectives

## 第 3 页

![第 3 页](img/03.jpg)

Scoring System 评分体系 Assessment Requirements 考核要求 分值
Assessment 
grades
平时成绩
（50%）
Attendance课堂出勤(10%) 按时出勤，能积极参与课堂并回答问题。 10
Assignments or post-class quizzes 
平时作业或课后小测（30%）
课后完成作业或小测，主要考核学生对每节课知识点的
理解与掌握；课后查阅资料，自主预习、了解本课程相
关技术发展。
30
Midterm Exam/期中考试（10%） 考核学生半个学期所学知识的掌握度。 10
Final grades
期末成绩
（50%）
Final exams/期末考试（50%）
试卷题型包括选择题、填空题、判断题、简答题、计算
与分析题，重点考核学生对基础知识的掌握、以及能用
所学基础直接解决问题的能力。
50
Grading breakdown

## 第 4 页

![第 4 页](img/04.jpg)

What is a computer?
Vacuum tubes → Transistors → Integrated Circuits → Microprocessors → Modern CPUs
The Evolution of the Computer

## 第 5 页

![第 5 页](img/05.jpg)

Computer technology has improved very rapidly over last several decades.
Computers have become:
• Smaller — from large machines that filled rooms to devices that fit in our pockets. 
• Faster — they can perform billions or even trillions of operations very quickly. 
• Cheaper — powerful computing is now affordable for ordinary people. 
• More energy-efficient — modern devices can do more work while using less power.
The Evolution of the Computer

## 第 6 页

![第 6 页](img/06.jpg)

Recently became possible to produce more complicated Integration circuit: 
Counters - Registers - Adders - Multiplexers 
The Evolution of the Computer

## 第 7 页

![第 7 页](img/07.jpg)

The Evolution of the Computer

## 第 8 页

![第 8 页](img/08.jpg)

Computer organization is the way the different parts of a computer are arranged and work together to execute 
instructions.

## 第 9 页

![第 9 页](img/09.jpg)

Computer organization is the way the different parts of a computer are arranged and work together to execute 
instructions.
👆 Press A
↓
⌨️ Keyboard — detects the key press
↓
🧠 CPU + Operating System — interprets and processes it
↓
💾 RAM — temporarily holds the relevant data
↓
🎮 Graphics system — prepares what should appear on screen
↓
🖥️ Monitor — displays A

## 第 10 页

![第 10 页](img/10.jpg)

Makes Novel Applications Feasible
As computers become more powerful and less expensive, things that were previously too 
expensive, too slow, or simply impossible become practical.
❑Video streaming
❑GPS navigation
❑Artificial intelligence
❑Online shopping
❑Video calls
❑Digital photography
❑Smartphone applications

## 第 11 页

![第 11 页](img/11.jpg)

Computers in Automobiles
Computers control or assist with many functions, such as:
❑ Engine operation 
❑ Automatic transmission 
❑ Anti-lock braking (ABS) 
❑ Airbags 
❑ Parking assistance 
❑ Navigation 
❑ Climate control 
❑ Driver-assistance systems

## 第 12 页

![第 12 页](img/12.jpg)

Cell Phones
A cell phone was originally mainly used for making calls.
Today!, a smartphone is a small, powerful computer that also happens to make phone calls.
A smartphone can:
❑ Take high-quality photographs 
❑ Browse the Internet 
❑ Play games 
❑ Navigate using GPS 
❑ Stream videos 
❑ Send messages 
❑ Run applications 
❑ Use AI 
❑ Make video calls

## 第 13 页

![第 13 页](img/13.jpg)

World Wide Web
The World Wide Web made it possible for people to easily access and connect information 
through the Internet using webpages and hyperlinks.
▪ It was invented by Tim Berners-Lee at CERN around 1989.
The Web allows us to:
❑ Read information 
❑ Watch videos 
❑ Shop online 
❑ Study 
❑ Communicate 
❑ Share information globally

## 第 14 页

![第 14 页](img/14.jpg)

Search Engines
As the Web grew, there were suddenly millions and then billions of webpages.
▪ People needed a way to find the information they wanted.
▪ Search engines solve this problem.
They use computers to:
❑ Discover webpages. 
❑ Store/index information about those pages. 
❑ Process a user's search query. 
❑ Rank possible answers. 
❑ Display the most relevant results.

## 第 15 页

![第 15 页](img/15.jpg)

Computer Architecture Computer Organization
Concerned with the way hardware components are 
connected together to form a computer system.
Concerned with the structure and behaviour of a computer 
system as seen by the user.
Acts as the interface between hardware and software. Deals with the components and their connections in a system.
Helps us understand the functionalities of a system.
Tells us how exactly all the units in the system are arranged and 
interconnected.
Deals with high-level design issues. Deals with low-level design issues.
Computer Architecture and Organization

## 第 16 页

![第 16 页](img/16.jpg)

Architecture = WHAT Organization = HOW
What the computer system does How the computer system is built to do it
Functional behavior Physical/structural implementation
Programmer-visible aspects Hardware implementation details
High-level design Low-level design
Computer Architecture and Organization

## 第 17 页

![第 17 页](img/17.jpg)

The computer architecture describes the programmer-visible functions and behavior of a computer system—what the 
computer does, such as the instructions it supports, data types, and overall functionality;

## 第 18 页

![第 18 页](img/18.jpg)

The computer organization describes how the computer is implemented to perform those functions, including how the 
CPU, control unit, ALU, registers, memory, input devices, and output devices are connected and arranged. In simple 
terms, architecture is WHAT the computer does, while organization is HOW the hardware is arranged to do it.

## 第 19 页

![第 19 页](img/19.jpg)

The Principle of Equivalence of Hardware and Software
In principle, A task implemented in software can, be implemented directly in hardware.
A hardware operation can also be reproduced through software.
The important difference is usually the trade-off: speed, cost, flexibility, power, and development effort.
Example: a dedicated hardware accelerator can execute a task very quickly; software is easier to change.
Task Hardwareimplementation Choose bytrade-offsSoftwareimplementation

## 第 20 页

![第 20 页](img/20.jpg)

The Principle of Equivalence of Hardware and Software
The three essential components
Interprets and executes 
instructions.
Processor
Stores programs 
and data.
Memory
Moves information 
to and from the 
outside world.
I/O mechanism

## 第 21 页

![第 21 页](img/21.jpg)

Historical development: the big picture
Generation 0
Mechanical
Generation 1
Vacuum tubes
Generation 2
Transistors
Generation 3
ICs
Generation 4
VLSI
❑ The boundaries and dates are approximate; the generations are defined mainly by the technology 
used to build the machines.
❑ The recurring trend is smaller switching elements → more integration → greater capability → new 
applications.

## 第 22 页

![第 22 页](img/22.jpg)

The connection is that bits, bytes, and prefixes describe how information is represented and stored, and this helps us 
understand the difference between computer architecture and computer organization.
Architecture Organization
Defines how data is 
represented and processed
Implements the representation 
using hardware
Specifies data sizes and word 
length
Determines how registers and 
memory handle those sizes
Defines instructions that 
operate on bits/bytes
Uses ALU, registers, buses, and 
memory to execute them
Example: 32-bit or 64-bit 
architecture
Example: 64-bit registers and 
data paths
Unit Sym. Meaning Approximate Size
Bit Bit 0 or 1 Smallest unit
Byte B 8 bits 8 bits
Kilobyte KB 1,024 bytes ≈ 1 thousand bytes
Megabyte MB 1,024 KB ≈ 1 million bytes
Gigabyte GB 1,024 MB ≈ 1 billion bytes
Terabyte TB 1,024 GB ≈ 1 trillion bytes
Petabyte PB 1,024 TB ≈ 1 quadrillion bytes
Bits, bytes, and prefixes

## 第 23 页

![第 23 页](img/23.jpg)

▪ Manufacturers may quote disk capacity in decimal gigabytes: 1 GB = 1,000,000,000 bytes.
▪ Operating systems may display capacities using binary-based quantities.
▪ Formatting and file-system overhead also reduce usable capacity.
▪ When comparing products, check whether the advertised number is decimal/binary and 
formatted/unformatted.
Bits, bytes, and prefixes
Why 'GB' can be confusing?
Advertised
capacity Units? UsablecapacityFormatting?

## 第 24 页

![第 24 页](img/24.jpg)

Cache memory: small but fast
• Cache is a small, fast memory placed close to the processor.
• It keeps frequently or recently used information near the CPU.
• L1 cache is typically smaller and faster than L2; modern CPUs may have 
additional levels.
• A larger cache is not automatically better: latency, organization, 
workload, and hit rate also matter.

## 第 25 页

![第 25 页](img/25.jpg)

Historical development: the big picture
Generation 0
Mechanical
Generation 1
Vacuum tubes
Generation 2
Transistors
Generation 3
ICs
Generation 4
VLSI
The boundaries and dates are approximate; the generations are defined mainly by 
the technology used to build the machines.
The recurring trend is: smaller switching elements → more integration → greater 
capability → new applications.

## 第 26 页

![第 26 页](img/26.jpg)

Generation 0 (1642–1945) represents the era of mechanical calculating machines, a critical period in computer 
history before the advent of digital electronics. During this timeframe, engineers, mathematicians, and inventors relied 
entirely on gears, levers, cams, and wheels to automate mathematical calculations. 
Charles Babbage designed the Difference Engine to 
mechanize polynomial calculations.
Babbage and the idea of a general-purpose machine
Historical development: the big picture

## 第 27 页

![第 27 页](img/27.jpg)

Generation 1(1945-1955): Vacuum-Tube Computers
❑ Used vacuum tubes for electronic switching and amplification. 
❑ Much faster than mechanical computers. 
❑ Required thousands of vacuum tubes. 
❑ Very large and expensive. 
❑ Produced a lot of heat and consumed much electric power. 
❑ Vacuum tubes failed frequently, making maintenance difficult. 
Key idea: Electronic switching made computers much faster, but vacuum 
tubes made them large, hot, expensive, and unreliable.
Historical development: the big picture
ENIAC: scale and motivation

## 第 28 页

![第 28 页](img/28.jpg)

Generation 2 (1955-1956): transistorized computers
▪ The transistor replaced many vacuum-tube functions.
▪ Transistors are smaller, consume less power, generate less heat, and are more reliable.
▪ Computers became smaller and more dependable, although still expensive and bulky.
▪ The transistor opened the path toward solid-state electronics.

## 第 29 页

![第 29 页](img/29.jpg)

Generation 3 (1965-1975): integrated circuits (ICs)
vacuum tube → transistor → integrated circuit.
▪ An integrated circuit places multiple electronic components on 
a single semiconductor chip.
▪ Jack Kilby and Robert Noyce are central figures in the 
development of practical IC technology.
▪ ICs made computers faster, smaller, cheaper, and more reliable.
▪ System/360 and minicomputers illustrate how ICs broadened 
computing.

## 第 30 页

![第 30 页](img/30.jpg)

Generation 4 (1975–present): VLSI and the microprocessor
❑ VLSI allowed very large numbers of transistors to be placed on one chip.
❑ Intel's 4004 is described in the chapter as the first commercial microprocessor.
❑ Microprocessors made microcomputers practical and affordable.
❑ Examples in the chapter include the Altair 8800 and the IBM PC.

## 第 31 页

![第 31 页](img/31.jpg)

Class is over 
Thanks
