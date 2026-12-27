## Instruction processing

The CPU makes use of the **fetch-decode-execute** (FDE) cycle to run programs.
1. An instruction is **fetched** from RAM.
2. The instruction is **decoded**.
3. The instruction is **executed**.

With more detail:
1. The value of the **program counter** (PC) is copied to the **memory address register** (MAR).
2. The value in the MAR is the address in RAM of the next instruction. This is fetched by passing the address down the **address bus** and a **read signal** down the **control bus**.
3. The fetched instruction is stored in the MBR, then copied to the **instruction register** (IR). Then the PC is incremented for the next instruction for the next FDE cycle.
4. The **control unit** (CU) **decodes** the instruction in the IR. It splits it into the **opcode** (what to do) and **operand** (usually a memory address or data). If it's the operand is an address, it's stored in the MAR.
5. The CU then sends out relevant control signals to parts of the CPU needed to execute the instruction.
6. Then the instruction is executed.
7. Then the CPU checks for interrupts (see below).
### Interrupts

Computers provide a way for important events to interrupt the FDE cycle. Such important events include:
- Keyboard presses.
- Clicking with a mouse.
- I/O request.
- Critical errors.

There is a step to the FDE cycle list above after execution of an instruction, whereby the CPU checks if there is an interrupt. If there's an interrupt, it executes the relevant **interrupt service routine** (ISR).

Processing an interrupt works as follows:
1. The current values of CPU registers are stored memory.
2. The ISR address is looked up in an interrupt table and placed in the PC.
3. The FDE cycle starts from this address again.
4. Once the ISR is done, the CPU register values are restored from memory and the FDE cycle continues as it was before the interrupt.

For general purpose systems, it is common to disallow other interrupts from interrupting an ISR that is already executing. This is typically achieved by setting a bit in the **flags register**. Interrupts that can be ignored are called **maskable**. Those that can't be ignored are called **nonmaskable**, usually due to the fact that their execution is mandatory to keep the system in a stable condition.
## I/O in MARIE

MARIE uses a modified form of programmed I/O:
- All output is placed in the output register OUT.
- The CPU polls the input register IN until an input is sensed. When it does, it copies the value in IN to the accumulator - i.e., $\text{AC} \leftarrow \text{IN}$.
## Assemblers

Low-level languages make use of **mnemonics** which have a one-to-one relationship with (the majority of) machine code instructions. This makes it easy to understand code when reading through it without compromising on the efficiency benefit that comes with low-level programming.

**Assemblers** are used to translate instructions written in assembly into the machine language that can be understood by the CPU. They do this in two passes:
1. Assembles as much of the program as possible while creating a **symbol table** that contains memory references for all the symbols in the program.
2. The instructions are completed using values from that symbol table.

Take this MARIE code snippet as an example:

```Assembly
100 Load X
101 Add Y
102 Store Z
103 X, DEC 35
104 Y, DEC -23
105 Z, HEX 0000
```

1. X, Y and Z would be added to the symbol table when the assembler passes the first 3 lines in the first pass. Then the symbol table would have 103, 104 and 105 added to X, Y and Z.
2. Whatever has been assembled in the program will have references to X, Y and Z replaced with 103, 104 and 105 respectively in the second pass.

## Indirect addressing

All of the MARIE instructions in week 5 use **direct addressing**, meaning the operand contains the address of data.

**Indirect addressing** means the operand contains an address which contains another address to use. MARIE's extended instruction set has some instructions with indirect addressing:
- `AddI` adds with this second address.
- `JnS` "calls a subroutine" located at this second address (in quotation marks because it's a hacky way to use subroutines in MARIE).
- `JumpI` jumps to this second address.

(Another useful instruction is `Clear`, which sets the accumulator to 0 ($\text{AC} \leftarrow 0$).)

E.g. `AddI` works like this:
$$
\begin{align}

\text{MAR} \quad&\leftarrow\quad \text{X} \\
\text{MBR} \quad&\leftarrow\quad \text{M[MAR]} \\\\
\text{MAR} \quad&\leftarrow\quad \text{MBR} \\
\text{MBR} \quad&\leftarrow\quad \text{M[MAR]} \quad \text{(again)} \\\\
\text{AC} \quad&\leftarrow\quad \text{AC + MBR} \\

\end{align}
$$
## Subroutines

**Subroutines** allow us to execute code multiple times without having to rewrite it. The `JnS` instruction gives us limited functionality for this as follows:
$$
\begin{align}

\text{MBR} \quad&\leftarrow\quad \text{PC} \\
\text{MAR} \quad&\leftarrow\quad \text{X} \\
\text{M[MAR]} \quad&\leftarrow\quad \text{MBR} \\\\
\text{MBR} \quad&\leftarrow\quad \text{X} \\
\text{AC} \quad&\leftarrow\quad \text{1} \\
\text{AC} \quad&\leftarrow\quad \text{AC + MBR} \\
\text{PC} \quad&\leftarrow\quad \text{AC} \\

\end{align}
$$
1. Copies the value of the PC to the address specified in the operand.
2. Jumps to the address right after the one specified by the operand ($X+1$).

Returning to the original code is done by running `JumpI X`, where "X" is the address you jumped to with `JnS`. This is done because `JnS` copied the value of the PC to "X" before jumping to the address right after "X", so jumping to the address stored in "X" returns to the original point of the program.

As such, the first line of a subroutine should be an empty data instruction, like `DEC 0`, and not the starting instruction of the subroutine.

We say that `JnS` has limited functionality for calling subroutines as the first line is reserved for the return address, so it can't be used to safely implement recursion.
## Conditional statements

With [[Week 5 - Assembly 1#Instruction set architecture|the ISA of MARIE]], you can implement conditional statements and loops by using `Skipcond` to skip a `Jump` statement that would otherwise jump to an alternative block of code or back to the top of a loop until the condition is met. E.g.:

```MARIE
If,     Load X
        Subt Y
        Skipcond 400
        Jump Else
        
Then,   Load X
        Add Y
        Jump EndIf

Else,   Load X
        Add X
        
EndIf,  Halt

X,      DEC 4
Y,      DEC 5
```