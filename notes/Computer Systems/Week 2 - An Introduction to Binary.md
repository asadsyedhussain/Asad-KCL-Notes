
The **decimal system** is in **base-10**, and is the numbering system we use in our day-to-day lives. This uses numbers 0 through to 9 inclusive. These digits represent different numbers based on their position. E.g. positions in the number **xyza** describe the following setup:
$$x \times 10^{3} + y \times 10^{2} + z \times 10^{1} + a \times 10^{0}$$
This is where the name **base-10** comes from, since the number being raised to the power $n$ is 10.

Computers use **binary**, which is in **base-2**. Binary uses the digits 1 and 0. Binary is used in computers due to transistors having two states: on (1) and off (0). Binary also lends itself very well towards Boolean logic, which uses True and False.

To distinguish between different numbering systems, we can use **radix notation**:
- $110_{10}$ is a decimal number.
- $110_{2}$ is a binary number.
We can also use prefix notation. E.g. the prefix ```0b``` represents binary, so ```0b110``` is a binary number.

Decimal numbers are typically grouped into series of 3. Binary numbers are grouped into series of 8, called **bytes**, or series of 4, called **nybbles**.

Each bit on either side of a decimal point in binary represents a fractional power of 2.
- On the left, it goes from 1 upwards - i.e. $2^1, 2^2, \ldots$
- On the right, it goes from -1 downwards - i.e. $2^{-1}, 2^{-2}, \ldots$
With numbers like 0.3, there isn't an exact representation in binary, so you have to use digits of accuracy. E.g. $0.3_{10} = 0.01001_2$ to 5 bits of accuracy to the right of the binary point. This is known as **unsigned binary**, which cannot represent negative numbers.
## Conversion from decimal to binary

### Subtraction method

1. Figure out how many bits you need. This can be found with $2^{n} - 1$ to find out the maximum value $n$ bits can represent.
2. Do repeated subtractions from successive powers of 2 that are smaller than the decimal number. Where you subtract, place a 1. Where you don't, place a 0.

E.g. to convert 114 to binary, $2^{7} = 128$ so 114 will fit in 7 bits since 114 < 128.
$$
\begin{align}

64 < 114 &\qquad 114 - 64 = 50 &\qquad \mathbf{1} \\
32 < 50 &\qquad 50 - 32 = 18 &\qquad \mathbf{1} \\
16 < 18 &\qquad 18 - 16 = 2 &\qquad \mathbf{1} \\
8 > 2 &\qquad &\qquad \mathbf{0} \\
4 > 2 &\qquad &\qquad \mathbf{0} \\
2 = 2 &\qquad 2 - 2 = 0 &\qquad \mathbf{1} \\
1 > 0 &\qquad &\qquad \mathbf{0}

\end{align}
$$
So $114_{10} = \mathbf{\underline{1110010_{2}}}$ .

### Division-remainder method

1. Divide by 2. If there's a remainder 1, note that as part of the sequence. If there's no remainder, note 0 as part of the sequence.
2. Continue dividing by 2 until you're left with 1.
3. Read the remainder sequence in reverse to get the binary.

E.g. to convert 114 to binary:

$$
\begin{align}

114 \div 2 = 57 &\qquad \mathbf{0} \\
57 \div 2 = 28 \text { r 1} &\qquad \mathbf{1} \\
28 \div 2 = 14 &\qquad \mathbf{0} \\
14 \div 2 = 7 &\qquad \mathbf{0} \\
7 \div 2 = 3 \text{ r 1} &\qquad \mathbf{1} \\
3 \div 2 = 1 \text{ r 1} &\qquad \mathbf{1} \\
1 \div 2 = 1 \text{ r 1} &\qquad \mathbf{1} \\\\

\end{align}
$$
In reverse, this gives the number $1110010_{2}$.

## Negative numbers in binary

There are three ways to represent negative numbers in binary.

### Signed magnitude

In this form, the most significant bit (leftmost) doesn't represent a number - instead, it represents the presence of a negative symbol. If 1, the number is negative. If 0, it's positive.

| Advantages                                         | Disadvantages                                                                                                           |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Simple and intuitive.                              | The signed bit makes arithmetic difficult.                                                                              |
| Easy to convert unsigned binary numbers to signed. | There are two representations of 0: positive and negative (10 and 01 for example), which makes no sense mathematically. |
### One's complement

In this form, the most significant bit is still representative of the sign of the number. However, the negative binary number is the result of flipping all the bits of the positive. Here are the steps:
1. Add a trailing 0 to the left of the binary number.
2. Flip all bits, including the 0, to the opposite. E.g. 0010110 becomes 1101001.

| Advantages                             | Disadvantages                                                  |
| -------------------------------------- | -------------------------------------------------------------- |
| Addition is easy, so simpler circuits. | There are still two representations of 0 (e.g. 1111 and 0000). |

### Two's complement

In this form, the most significant bit is not a negative sign, but the number it represents *is* negative. E.g. the trailing 1 in 1001 is -8, not 8. Converting a number to two's complement involves:
1. Conversion to unsigned binary.
2. Conversion to one's complement.
3. Adding a trailing 1 or 0 on the left depending on whether the number is negative or positive.

| Advantages                                                                                                                                                    | Disadvantages |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| No bits with special meanings (like sign and magnitude and one's complement have None. Thus it's the most widely used format in modern computer systems. n  d | None.         |
| There is only one representation of zero, where all bits are 0 (e.g. 0000)                                                                                    |               |

## Hexadecimal

Hexadecimal is a numbering system in **base-16** with digits 0-9 and A-F (which represent 10-16) inclusive. Binary can be represented in hexadecimal, which is much more readable by humans. 

### Conversion from binary to hexadecimal

A byte is to be split into nybbles. The nybbles are to be converted to decimal. The decimal values are to be converted into the hexadecimal equivalents.

E.g. 11010010:

1. 11010010 -> 1101 0010
2. 1101 = 8+4+1 = 13; 0010 = 2
3. 13 -> D; 2 -> 2
Therefore $11010010_2 = \text{D2}_{16}$
A hexadecimal number can also be represented by prefixing the number with ```0x```. With the above example, ```0b11010010 = 0xD2```.
