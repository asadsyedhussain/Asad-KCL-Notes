
**Computer organisation** encompasses all physical aspects of computer systems, like circuit design and control systems.

**Computer architecture** describes the logical aspects of system implementation as seen by the programmer, such as instruction formats and data types.

## Computer components

At the most basic level, a computer is a device consisting of three components:
- A **processor** to interpret and execute programs.
- A **memory** to store data and/or programs.
- A mechanism for transferring data to and from the outside world.

You can "measure" a computer by checking its specifications. Some measures of a computer's performance include:
- **Clock speed** (measured in hertz (Hz))
- **Memory** (measured in bytes (B))
The measures of these specs can have SI prefixes to scale them up, as modern computers have numbers in these specs in the thousands/millions/billions:

| Prefix | Name | nth power of 10 |
| ------ | ---- | --------------- |
| K      | kilo | 3               |
| M      | mega | 6               |
| G      | giga | 9               |
| T      | tera | 12              |
Typically, memory is given in powers of 2 rather than 10 due to binary being expressed in base 2 rather than base 10 - however, we'll stick to base 10 for the CS course:

| Prefix | Name | nth power of 2 |
| ------ | ---- | -------------- |
| Ki     | kebi | 3              |
| Mi     | mibi | 6              |
| Gi     | gibi | 9              |
| Ti     | tebi | 12             |

## The computer level hierarchy

### Level 6 - User level

The applications level where users interact with a computer, running programs like browsers and games.

### Level 5 - High-level language level

The level with which we interact with **high-level languages** like Python and Java, which must be compiled/interpreted and assembled before execution.

### Level 4 - Assembly language level

High-level programs are translated into **assembly language** instructions, which are further translated one-to-one into instructions at the machine level.

### Level 3 - System software level

This level controls multiple executing processes on a system and protects system resources from buggy/malicious programs. On modern hardware, these are typically complex systems called **operating systems**.

### Level 2 - Machine level

AKA the **instruction set architecture**, this level consists of **instructions** particular to the architecture of the machine a program is run on. Programs written in machine language need no translation.

### Level 1 - Control level

At this level, a **control unit** decodes and executes instructions. The control unit can either be **microprogrammed** or **hardwired**. **Hardwired** control units consist of hardware that directly executes machine code instructions.

A **microprogram** is a program written in a low-level language that is implemented by the hardware.

### Level 0 - Digital logic level

This is the level in which we find the digital circuits and microchips. **Digital circuits** consist of gates and wires. Physical components like transistors and resistors implement the mathematical logic of all the other levels.

## The von-Neumann model

Modern computers use this model. Instead of programs being written by changing the layout of hardware, they were stored as series of instructions in computer memory. This model of computer contains:
- CPU, memory, I/O (input/output)
- The capacity to carry out sequential instruction processing
- A single data path between the CPU and main memory
- Execution of a fetch-decode-execute cycle

***(Insert diagram of vN model here)***

The von-Neumann bottleneck describes the performance reduction caused by instructions and data competing for the same path between RAM and the CPU.

### Fetch-decode-execute cycle

1. **Fetch:** The control unit fetches the next instruction from memory, incrementing the program counter for the next cycle.
2. **Decode:** The control unit translates the instruction to a form that the arithmetic logic unit can understand.
3. **Execute:** Fetches required data from RAM as defined in the instruction and loads it into CPU registers before executing the instruction.