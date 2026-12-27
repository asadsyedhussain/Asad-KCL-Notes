## Computer components

- Central processing unit
- Memory
- Input/Output (I/O)
- Buses (datapaths)
- Clock
- Interrupts

### Central processing unit (CPU)

The computer's **CPU** is the "driving force" of the fetch-decode-execute cycle. It has two principal parts:
- The **datapath**.
- The **control unit**.

The **datapath** consists of an **arithmetic-logic unit** (ALU) and **data storage units** (registers) that are connected to each other and memory by a **data bus**.
- Registers hold data that can be readily (quickly) accessed by the CPU.
- The ALU carries out logical and arithmetic operations as directed by the control unit.

The **control unit** sends signals to activate the various components within the CPU to perform sequences operations. It determines which action(s) should be carried out according to the values in the **program counter** register and a **status** register.
- The **program counter** register holds the address that is to have data fetched from in memory.
- The **status** register stores individual binary bits (flags) indicating the state of the processor and results of recent operations.
### Memory

The storage cells of memory are of a regular and fixed size known as a **word**. Computer **memory** consists of a linear array of storage cells indexed with **addresses**. Memory can be addressed differently in different architecture.
- In **byte-addressable memory**, each unique address points to exactly one byte of data. The issue is you need more address bits.
- In **word-addressable memory**, each unique address points to an entire word of data (a larger chunk, often 16, 32 or 64 bit depending on hardware). The issue is that if you only want the second byte from an address in an architecture where words are 4 bytes, the whole word has to be read to obtain the second byte.

**Random access memory** (RAM) chips are often referred to in terms of length and width. So if the word size is 16 bits, then a 4M x 16 RAM chip gives $4 \times 2^{20}$ 16-bit memory locations. Modern PCs may contain multiple RAM chips.
### The I/O subsystem

A computer interacts with the outside world through its **input/output (I/O) subsystem**. I/O devices can be connected to the CPU through various interfaces, e.g.:
- **Memory mapped**, where the device behaves like main memory from the POV of the CPU.
- **Instruction mapped**, where the CPU has specific instructions for controlling the device.
### Buses

A **bus** is an array of wires that **simultaneously** convey a single bit along each line. There are two types of bus commonly found in computer systems:
- Point-to-point.
- Multi-point

Buses consist of data lines, control lines, and address lines.
- **Data lines** convey bits from one device to another.
- **Control lines** determine the direction of data flow and when each device can access the bus.
- **Address lines** determine the data source of destination location.

The CPU shares data with other system components through the **data bus**. 
### Clocks

Every computer contains at least one **clock** that synchronises activities of its components. 
- A fixed number of **clock cycles** are required to carry each data movement or computational operation.
- The **clock frequency**, measured in hertz, determines the speed with which all operations are carried out.
- Clock cycle time is the reciprocal $\frac{1}{f}$ of clock frequency $f$.

Note that clock speed $\neq$ CPU performance.

The CPU time required to run a program is given by the general performance equation:
$$
\begin{align}

T &= \frac{\text{seconds}}{\text{program}} \\
  &= \frac{\text{instructions}}{\text{program}} \times \frac{\text{average cycles}}{\text{instruction}} \times \frac{\text{seconds}}{\text{cycles}}

\end{align}
$$
... so CPU throughput (amount of computational work per unit time) can be increased by reducing:
- The number of instructions per program.
- The number of cycles per instruction.
- The number of seconds per clock cycle.

## Interrupts

Interrupts allow the normal flow of the execution of a program to be altered when an event of higher priority occurs. They alter the CPU to such events. They can be triggered by:
- I/O requests
- Arithmetic errors (e.g. $\frac{x}{0}$)
- Encountering invalid instructions
- etc
Each interrupt is associated with a procedure that directs the actions of the CPU to handle the event.

## MARIE architecture

MARIE stands for **Machine Architecture that is Really Intuitive and Easy**.

It has some specifications:
- Binary has two's complement data representation.
- Stored programs have fixed word length data and instructions.
- 4K words of word-addressable main memory.
- 16-bit word size.
- 16-bit instructions - 4 for the opcode, 12 for the address.
- 16-bit ALU.
- Seven registers for control and data movement.

It has some registers:
- **Accumulator (AC)**: A 16-bit multi-purpose register that holds data that the CPU will process.
- **Memory address register (MAR)**: A 12-bit register that holds the memory address of data being referenced by the instruction.
- **Memory buffer register (MBR)**: A 16-bit register that holds data that has just been read from or needs to be written to memory.
- **Program counter (PC)**: A 12-bit register that holds the address of the next instruction to be executed. Incremented every FDE cycle.
- **Instruction register (IR)**: A 16-bit register which holds an instruction immediately preceding its execution.
- **Input register (IN)**: An 8-bit register that holds data read from an input device.
- **Output register (OUT)**: An 8-bit register that holds data to be written to an output device.

![[Drawing 2026-12-23 16.45.20.excalidraw]]

All of MARIE's registers are interconnected and with main memory through a common data bus. Each device on the bus is identified by a unique number. This number is set on the control lines whenever the corresponding device is required to carry out an operation. Separate connections are also provided between the following registers:
- AC, MBR
- ALU, AC, MBR

![[Drawing 2026-12-23 17.22.56.excalidraw]]
### Instruction set architecture

A computer **instruction set architecture** (ISA) specifies the format of its instructions and the primitive operations that the machine can perform.
- The ISA is an interface between a computer's hardware and its software.
- Some ISAs include hundreds of different instructions for processing data and controlling program execution.
- MARIE's ISA consists of 13 instructions.

The fundamental operations of MARIE are given below:

| Hex | Binary | Instruction | Meaning                                      |
| --- | ------ | ----------- | -------------------------------------------- |
| 1   | 0001   | Load X      | Load contents from address X into AC.        |
| 2   | 0010   | Store X     | Store the contents of the AC in address X.   |
| 3   | 0011   | Add X       | Add contents of address X to AC.             |
| 4   | 0100   | Sub X       | Subtract contents of address X from AC.      |
| 5   | 0101   | Input X     | Input a value from the input device into AC. |
| 6   | 0110   | Output X    | Output the value in AC to the output device. |
| 7   | 0111   | Halt        | Terminate the program.                       |
| 8   | 1000   | Skipcond    | Skip to the next instruction on condition.   |
| 9   | 1001   | Jump X      | Load the value of X into the PC.             |
An instruction in MARIE is 16 bits. The first 4 bits are for the opcode. The remaining 12 bits are for the address. E.g.:
$$0001\ 000000000011$$
... is split into the opcode for `Load` and the address 000000000011 (3). Similarly for this:
$$1000\ 100000000000$$
... is split into the opcode for `Skipcond` and address 100000000000. For the "skipcond" instruction, the condition to skip on is defined by the first two bits of the address:
- 00 skips if AC<0. `Skipcond 000`
- 01 skips if AC=0. `Skipcond 400`
- 10 skips if AC>0. `Skipcond 800`
### Register transfer language

Each of MARIE's instructions consist of a sequence of **micro-operations**: data movements between registers and arithmetic and logical operations. The exact sequence of micro-operations that are carried out by an instruction can be specified using **register transfer language** (RTL).

We use the notation $M[X]$ to indicate the actual data value stored in memory location $X$, and $\leftarrow$ to indicate the transfer of bytes to a register or memory location. E.g. the RTL for the "LOAD" instruction is:
$$
\begin{align}
\text{MAR} &\leftarrow \text{X} \\
\text{MBR} &\leftarrow \text{M[MAR]} \\
\text{AC} &\leftarrow \text{MBR}
\end{align}
$$
... and for the "ADD" instruction is:
$$
\begin{align}
\text{MAR} &\leftarrow \text{X} \\
\text{MBR} &\leftarrow \text{M[MAR]} \\
\text{AC} &\leftarrow \text{AC + MBR}
\end{align}
$$
