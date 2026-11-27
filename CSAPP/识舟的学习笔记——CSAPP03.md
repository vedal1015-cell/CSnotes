# 识舟的学习笔记——2015 CMU 15-213 CSAPP 深入理解计算机系统03——Machine-Level Programming

## 目录/框架

* Basics：C、汇编与机器码
* 寄存器与操作数宽度
* 数据传送与内存寻址
* 地址计算与算术运算
* 自测与后续学习

## 课程内容

### Basics

#### History of Intel processors and architectures

目前常见指令集架构（ISA）有 x86、ARM、RISC-V 等，我们先说x86。

对于英特尔而言，x86一开始是一个口头上的称呼，原因是x86第一个芯片是8086，后来跳过80186，出现了80286，80386等，这些都有86，所以人们把这称作x86。

x86早期也被叫做CISC，主要是受到80年代早期，CISC和RISC大战的影响。当时风靡一时的是RISC（Reduced Instruction Set Computer），也就是精简指令集计算机。其实之前没有人给x86取名为CISC，但是许多用RISC的人把x86的处理器叫做CISC（Complex Instruction Set Computer），也就是复杂指令集计算机，这种说法其实是带有贬义的。

PS：目前处理器常用的另一大类是ARM（Acorn RISC Machine），其中Acorn是一家英国公司（衰落后品牌最后消失）。他们提出了一种高效且简单的指令集，可以放在芯片上，最重要的是可以定制。这家公司实质上并没有直接销售处理器，只是向公司出售他们的设计的使用权（也就是知识产权）。

#### C, assembly, machine code

关于指令集：编译器的目标是通过提供的指令，告诉机器要干什么，人们针对设计的大量指令设计了“指令集”架构的抽象。

对于程序员而言，编写汇编代码和写C代码有所不同。C有类型检查、可移植、抽象层次高；汇编直接操作寄存器和内存、机器相关；内存是虚拟化出来的字节数组。

##### Turning C into Object Code

在运行C代码时，首先会把\*.c文件通过编译器（Compiler）生成汇编代码（\*.s文件），通过汇编器（Assembler）生成二进制机器码（\*.o文件），最后通过链接器（Linker）生成可执行文件。

##### Compiling Into Assembly

以下这张图简单展示了编译的过程：

![一个高级语言转化为汇编语言的实例](https://cdn.jsdelivr.net/gh/vedal1015-cell/blog_resourses_pub@main/note_for_study/CSAPP/Machine_Level_Programing/CSAPP_Class3_Picture1.png)

左边是C代码，右边则是汇编代码。我们可以看到右边有很多%，这些%后面跟的是寄存器名，而前面的内容则说明了要对寄存器执行的操作，比如pushq是把他推到栈上，movq是把他从一个地方复制到另外一个地方，call是调用一些方法（函数），popq是出栈，ret是从函数返回。

我们可以输入一行代码来实现这种转换：

```
gcc -Og -S sum.c
```

这行命令行代码告诉编译器将C代码转换为汇编代码。gcc会调用一个程序序列来完成编译的不同阶段。后面的-S是生成到\*.s文件之后停止的意思，说明只完成gcc的第一阶段，即把C转化为汇编代码。-Og的作用是一种规范，告诉编译器优化级别，这里表示按照原C代码生成贴近源码结构的代码。

#### Assembly Characteristics

汇编代码有以下几个方面的特点：

##### Data Types

汇编代码有多种整数数据类型，大小为1字节，2字节，4字节和8字节，其不区分符号与无符号的存储方式，指针和地址也以数字形式存储。

浮点数以不同的方式存储，有特定的寄存器组。

数组和其他一些数据结构在机器码级别不存在，一般由编译器翻译。

##### Operations

汇编级程序每条指令能做到的事情其实相当有限，包括但不限于将数据在内存和寄存器之间运输，进行加法，乘法和位运算等等，每次只能进行一些很简单的操作。

##### x86-64 Integer Registers

x86-64用下面这一套寄存器：

| 64-bit Register | 32-bit Register | 64-bit Register | 32-bit Register |
| :-------------- | :-------------- | :-------------- | :-------------- |
| `%rax`          | `%eax`          | `%r8`           | `%r8d`          |
| `%rbx`          | `%ebx`          | `%r9`           | `%r9d`          |
| `%rcx`          | `%ecx`          | `%r10`          | `%r10d`         |
| `%rdx`          | `%edx`          | `%r11`          | `%r11d`         |
| `%rsi`          | `%esi`          | `%r12`          | `%r12d`         |
| `%rdi`          | `%edi`          | `%r13`          | `%r13d`         |
| **`%rsp`**      | **`%esp`**      | `%r14`          | `%r14d`         |
| `%rbp`          | `%ebp`          | `%r15`          | `%r15d`         |

这里列出16个通用寄存器及其低32位名称。比如 `%eax` 是 `%rax` 的低32位，`%r8d` 是 `%r8` 的低32位；它们不是彼此独立的寄存器。

特别注意：在 x86-64 中，写入32位通用寄存器会把对应64位寄存器的高32位清零。例如执行 `movl $-1, %eax` 后，`%rax` 为 `0x00000000ffffffff`。写入低8位或低16位通常不会清除其余位。

PS：前8个寄存器有特定的名字，而后8个寄存器由数字表示，这是历史传统原因。

#### Arithmetic

##### Moving Data

关于最常见的movq指令：

mov指令有三种操作数类型，都是把源的数据复制到目标。三种操作数分别是被编入程序的立即数（immediate），寄存器（register）和内存。

这里的寄存器其实是一个特别命名的储存位置，而内存通常是一个字节数组，程序中给出的是地址。

一般而言movq指令是如下格式：

| 源            | 目标                      |
| ------------- | ------------------------- |
| 立即数（Imm） | 寄存器（Reg）/内存（Mem） |
| 寄存器（Reg） | 寄存器（Reg）/内存（Mem） |
| 内存（Mem）   | 寄存器（Reg）             |

指令的格式：`movq Src,Dest`

`movq $0x4,%rax` ⇒ `temp = 0x4;`
`movq $-147,(%rax)` ⇒ `*p = -147;`
`movq %rax,%rdx` ⇒ `temp2 = temp1;`
`movq %rax,(%rdx)` ⇒ `*p = temp;`
`movq (%rax),%rdx` ⇒ `temp = *p;`

当寄存器外加了括号时，寄存器的值其实表示的是地址，计算时使用的是内存中地址对应的位置所存储的值。例：

(%rcx)⇒ (R) ⇒ Mem[Reg[R]]

寄存器的括号之前还可以加数字，这表示将地址偏移。例：

8(%rbp) ⇒ D(R) ⇒ Mem[D + Reg[R]]

最常用的格式其实有四个参数，因为可以再加一个偏移的索引参数和比例。例：

D(Rb,Ri,S) ⇒ Mem[Reg[Rb] + Reg[Ri] * S + D]

PS：这个表示方法在数组中很常用。

以下是一些实际的例子：

**寄存器初始值：**

| Register | Value    |
| :------- | :------- |
| `%rdx`   | `0xf000` |
| `%rcx`   | `0x0100` |

**地址计算表：**

| Expression      | Address Computation | Address   |
| :-------------- | :------------------ | :-------- |
| `0x8(%rdx)`     | `0xf000 + 0x8`      | `0xf008`  |
| `(%rdx,%rcx)`   | `0xf000 + 0x100`    | `0xf100`  |
| `(%rdx,%rcx,4)` | `0xf000 + 4*0x100`  | `0xf400`  |
| `0x80(,%rdx,2)` | `2*0xf000 + 0x80`   | `0x1e080` |

##### Address computation Instruction

关于lea指令（load effective address）：

`lea` 使用内存寻址的形式计算一个数值，并把结果写入寄存器，**不会读取该地址处的内存**。它既能实现类似 C 中取地址的计算，也能进行普通整数运算；算出的值不一定真的用作地址。

举个例子：`leaq (%rdi,%rdi,2), %rax`，计算 `%rax = 3 * %rdi`，结果保留低64位。

对比：假设 `%rdi = 0x100`，从地址 `0x108` 开始的8字节存着数值42。

```asm
leaq 8(%rdi), %rax    # %rax = 0x108，计算地址
movq 8(%rdi), %rdx    # %rdx = 42，读取8字节
```

寻址形式 `D(Rb,Ri,S)` 中，`S` 只能取1、2、4、8，偏移量 `D` 以字节为单位。`movq` 的 `q` 表示传送8字节，`movl` 的 `l` 表示传送4字节。这里使用 AT&T 语法：源在前，目标在后；其他资料中的 Intel 语法通常顺序相反。

##### Some Arithmetic Operations

其他运算方面的指令看起来会相对简单一些，都是一两个参数。

两个参数的指令格式是源（Src）放在目标（Dest）之前。各种指令见下表：

| Format  | Computation                        |
| :------ | :--------------------------------- |
| `addq`  | `Src,Dest`    `Dest = Dest + Src`  |
| `subq`  | `Src,Dest`    `Dest = Dest - Src`  |
| `imulq` | `Src,Dest`    `Dest = Dest * Src`  |
| `salq`  | `Src,Dest`    `Dest = Dest << Src` |
| `sarq`  | `Src,Dest`    `Dest = Dest >> Src` |
| `shrq`  | `Src,Dest`    `Dest = Dest >> Src` |
| `xorq`  | `Src,Dest`    `Dest = Dest ^ Src`  |
| `andq`  | `Src,Dest`    `Dest = Dest & Src`  |
| `orq`   | `Src,Dest`    `Dest = Dest | Src`  |

PS：其中sarq是算术右移（填符号位）、shrq是逻辑右移（补0），而salq也叫shlq。

一个参数的指令就像C中的一样，用来执行一些简单的操作。指令见下表：

| Instruction | Operand | Computation       |
| :---------- | :------ | :---------------- |
| `incq`      | `Dest`  | `Dest = Dest + 1` |
| `decq`      | `Dest`  | `Dest = Dest - 1` |
| `negq`      | `Dest`  | `Dest = - Dest`   |
| `notq`      | `Dest`  | `Dest = ~Dest`    |

PS：注意notq是C中的**~**这个是位运算，不是**！**运算。

### Control

#### Condition Codes

x64-64有以下16个寄存器，我们现在先了解`%rsp`、`%rip`。

| 0 ~ 7 Register | 8 ~ 15 Register |
| --- | --- |
| `%rax` | `%r8` |
| `%rbx` | `%r9` |
| `%rcx` | `%r10` |
| `%rdx` | `%r11` |
| `%rsi` | `%r12` |
| `%rdi` | `%r13` |
| `%rsp` | `%r14` |
| `%rbp` | `%r15` |

%rsp：%rsp中存的是栈指针，用来指示程序执行到的位置。

%rip：包含当前执行指令的地址，正常方法一般没法访问。

##### Implicit Setting

条件代码，也叫PC指针，根据其他指令执行的结果来设置。条件操作标志是决定条件操作的基础。在学习条件代码之前我们先来看以下四个条件操作标志：

CF：进位标志（carry flag），当我们把两个很大的无符号数相加时，可能会超出数据结构的范围，导致产生额外的位数，这就是进位。

ZF：零位标志（zero flag），当计算的结果为零时，零标志位就会被置位。

SF：符号标志（sign flag），如果计算结果最高位为1，那么说明结果为负值，此时符号标志就会被置1。

OF：溢出标志（overflow flag），如果计算有符号数的运算结果溢出，溢出标志就会置1。

我们因此会发现，CF和OF都用来表示计算结果是否溢出，只不过一个是无符号数一个是有符号数。

许多指令都会设置这4个标志，除了lea指令。一般而言，我们进行条件操作时就要用到这四个标志，因此，也有一些用来是设置条件码的特殊指令，比如cmp。cmp和减法指令很像，但是他不会对得到的结果进行赋值之类的操作，他只会在进行减法之后设置标志位

PS：q结尾的指令表示对64为数进行操作，q就是quadword（四字）的缩写。
PS：x86有两种汇编代码语言，一种主要被微软和因特尔使用，另一种主要被linux使用，这门课程主要使用第二种。两种语言主要的差异在风格和参数方面。

现在我们简单了解一些有关代码

* test

  格式：testq Src2, Src1

  test指令用来设置条件标志，testq b, a会计算a&b的值，然后设置ZF和SF。比较常见的用法是把两个参数设置为同一个参数（testq a, a的形式），这样可以判断a是零，正数，还是负数。其中ZF可以判断是不是零，SF可以判断正负。
  
* setX

  格式：setX Src

  setX类型的指令用来读取和使用条件码，应当注意的是一般没法直接读取条件寄存器中的状态码，但可以通过其他方法检查条件码，比如这里的setX类型指令。此处set类型指令作用是根据条件码的取值将单个寄存器的单个字节设置为0或1，由于setX指令根据条件码来设置取值，因此常常被利用来判断条件码的值。setX指令有很多，详情见下表：

  | SetX  | Condition      | Description               |
  | :---- | :------------- | :------------------------ |
  | sete  | ZF             | Equal / Zero              |
  | setne | ~ZF            | Not Equal / Not Zero      |
  | sets  | SF             | Negative                  |
  | setns | ~SF            | Nonnegative               |
  | setg  | ~ (SF^OF) &~ZF | Greater (Signed)          |
  | setge | ~ (SF^OF)      | Greater or Equal (Signed) |
  | setl  | (SF^OF)        | Less (Signed)             |
  | setle | (SF^OF) \| ZF  | Less or Equal (Signed)    |
  | seta  | ~CF&~ZF        | Above (unsigned)          |
  | setb  | CF             | Below (unsigned)          |

  现在我们来看一个例子：

  C代码中我们要实现这样一个程序

  ```c
  int gt (long x, long y) {
  	return x > y;
  }
  ```

  其中x对应%rdi，y对应%rsi，返回值存在%rax

  ```
  cmpq %rsi, %rdi       # 比较x：y，注意y在x前面
  	 setg	%al
  	 movzbl	%al, %eax # mov指令可以实现单字节扩展的功能，在这里用来把%eax剩下的位数补0，你可能记得%eax是%rax的低32位，而x86-64在低32位被设置时会自发把高32位置0
  	 ret
  ```

#### Condition Branches

条件语句实际上有两种实现方式，我们先来看通用的那种传统方式。

##### jump指令

jump类指令在条件码满足条件时就会跳转。格式是jX Src1, Src2这样。

| jX   | Condition      | Description               |
| :--- | :------------- | :------------------------ |
| jmp  | 1              | Unconditional             |
| je   | ZF             | Equal / Zero              |
| jne  | ~ZF            | Not Equal / Not Zero      |
| js   | SF             | Negative                  |
| jns  | ~SF            | Nonnegative               |
| jg   | ~ (SF^OF) &~ZF | Greater (Signed)          |
| jge  | ~ (SF^OF)      | Greater or Equal (Signed) |
| jl   | (SF^OF)        | Less (Signed)             |
| jle  | (SF^OF) \| ZF  | Less or Equal (Signed)    |
| ja   | ~CF&~ZF        | Above (unsigned)          |
| jb   | CF             | Below (unsigned)          |

##### Conditional Moves

条件移动优化则是另一种常见的实现方式，如果说jump是先判断条件然后跳转，那么Conditional Moves则是先把两种分支的结构计算出来，然后再根据判断结果选择使用需要的结果。反直觉的是，这种看似浪费时间的做法反而更有效率，这与性能优化有关。因此，如果分支的计算都比较简单安全，GCC就会使用Conditional Moves。

#### Loops

C语言主要使用3种不同的循环，while循环和for循环以及用的比较少的do-while循环。

##### Do-While和While

do-while循环关键词是do，其会先执行程序，然后判断是否重复循环，而while是先判断，再循环。总体而言，do-while循环相比之下和底层汇编代码的逻辑更相似，因此while也可以用do-while来实现。

##### for

之前我们已经知道，各种循环都可以使用while来表示，for也不例外。

for的版本：

```
for(Init; Test; Update) {
	Body
}
```

while的版本：

```
Init;
while(Test) {
	Body
	Update;
}
```

#### Switch Statements

C语言中我们能做的最底层的控制也只是跳转和测试，因此有C代码中的操作没有对应的语句。我们以switch为例来看看再怎么用汇编实现这些操作。

switch的形式：

```
switch(x) {
	case val_0:
		Block 0
	case val_1:
		Block 1
		···
	case val_n-1:
		Block n-1
}
```

实际在汇编语言中先会有一句`goto *JTab[x]`

然后会跳转到一个JTab表，里面从上往下存放着目标地址Targ0，Targ1，...，Targn-1。每个目标地址对应一个代码块Block 0，Block 1，...，Block n-1。

通过将每一个代码块的地址组织成类似数组的结构，从而加快判断和访问速度。

PS：对于case的条件范围比较大或者条件比较稀疏时，JTab其实会对数据进行归一化处理，同时使用if-else树来实现log(n)级别的查找优化。
