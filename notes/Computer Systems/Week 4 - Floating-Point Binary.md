
We know how to represent **fractional components** in unsigned binary, where we assume we have a **fixed-point** at a set position. This fixed-point is an inherent part of the format, and cannot change between numbers.

**Floating-point binary** lets us represent large numbers and smaller fractional components.

## Range, accuracy, and precision

**Range** is the difference between the maximum and minimum values that can be represented in a given format.

**Accuracy** refers to how close a representation of a value is to the true value. **Relative error** is a measure of the accuracy of a representation. Where $T$ is the true value and $R$ is the represented value, the percentage relative error is calculated with:
$$\frac{|T-R|}{T} \times 100$$
**Precision** refers to how much information a representation gives us of a value. E.g.:
- 3.14 has two digits of precision right of the decimal point.
- 3.141 has three digits of precision right of the decimal point.
- 3.149 has three digits of precision right of the decimal point.
More precision doesn't necessarily mean more accurate. E.g. 3.14 is a more accurate representation of $\pi$ than 3.149.

## Scientific notation

**Scientific notation** is a common way to represent large or small decimal numbers in a concise format. They have two parts:
- The **significand** (aka the **mantissa**).
- The **exponent**.

Some examples:
- $1.45 \times 10^{5} = 145,000$
- $4.2159 \times 10^{-7} = 0.00000042159$
- $3.28 \times 10^{80} = 3280000...$

Binary numbers can be expressed in this format as well. E.g.:
- $1.0101 \times 2^5 = 101010_2 = 42_{10}$

## IEEE-754 format

The **IEEE (Institute of Electrical and Electronics Engineers)** specified a standard for representing floating-point binary numbers. The two most common versions of the format are:
- Single precision (32 bits)
- Double precision (64 bits)
The formats specify:
- A number of bits for the significand and exponent.
- A **bias** for the exponent.
- A **normalised** format (a hidden leading bit in the significand).

Some examples:

| Format | Sign | Exponent | Significand | Total |
| ------ | ---- | -------- | ----------- | ----- |
| Single | 1    | 8        | 23          | 32    |
| Double | 1    | 11       | 52          | 64    |
- Single: $$1\ 01011001\ 00101101100011010101101$$
- Double: $$1\ 01011010101\ 0010110110001101010110100101101100011010101101011110$$
The sign bit works the same way as in signed magnitude. The exponent and significand, however, are not just unsigned binary.

### Negative values in exponent

The IEEE-754 format specifies a **bias** for the exponent. This bias is:
- 127 for single precision ($2^7-1$).
- 1023 for double precision ($2^{10}-1$).

This bias is subtracted from whatever value is stored in the exponent. E.g.:
- $01111010_2 = 122_{10}$
- $122_{10} - 127_{10} = -5_{10}$

A bias is used instead of two's complement because a bias allows the numeric ordering to be the same as the **lexicographic** ordering - which simply means it makes it easier for the CPU to compare the sizes of two numbers.

### Significand

The significand is **normalised** - i.e. there's an implied leading 1 before the stored significand. When we talk about the significand, we're talking about the full 24/53 bit value which includes the leading 1. It enforces the layout: 
$$1. \text{ [some binary]} \text{[exponent]}$$
- This is to ensure that each number only has a single representation in floating-point binary.
- This also gives a free extra bit of precision. Since hardware designers know the leading bit is guaranteed to be a 1, there's no reason to waste memory storing it.

To normalise a significand:
1. Move the binary point to just after the first 1 in the significand.
2. The exponent is the number of places the binary point moved. If left, it's positive. If right, it's negative. Add the bias and convert this decimal value to binary.

### Converting between IEEE-754 and decimal

There are six steps to convert **to decimal**:
1. Split into parts: sign bit, (8 bit) exponent, (23 bit) significand.
2. Calculate the decimal value of the exponent by converting it to denary and subtracting the bias.
3. Add a leading ```1.``` to the significand and remove trailing 0s.
4. Move the floating point from just after the leading 1 $n$ spaces to the right if positive or left if negative, where $n$ is the decimal value of the exponent.
5. Take the output of the last two steps and convert it to decimal.
6. Add the sign.

There are five steps to convert **to IEEE-754**:
1. Convert the magnitude of the number, both whole and fractional parts, into standard binary notation with the binary point. 
2. Normalise - i.e. remove the leading 1.
3. Compute the decimal value of the exponent by seeing how far the binary point is from just right of the leading 1.
4. Add the bias (127) and convert to 8 bit binary
5. Prefix the exponent to the significand and set the leading sign bit.

### Special values

Using just normalised form, it wouldn't be possible to represent zero. As such, the IEEE-754 format specifies a special value for zero, alongside positive and negative infinities and NaN values, among others:

| Decimal      | IEEE-754 single precision                        |
| ------------ | ------------------------------------------------ |
| $\pm 0$      | $0/1\ 00000000\ 00000000000000000000000$         |
| $\pm \infty$ | $0/1\ 11111111\ 00000000000000000000000$         |
| $\text{NaN}$ | $0/1\ 11111111\ \text{any non-zero significand}$ |
## Floating point arithmetic
### Addition

1. Take the significand of the number with the smaller exponent and adjust the position of the binary point so that the two significands have the same exponent.
2. If they have the same sign, add the significands.
3. If they have different signs, subtract the smaller significant from the larger significand.
4. If needed, renormalise the significand and adjust the exponent.
5. Set the correct sign.

### Subtraction

Similar to addition, but $a-b = a + (-b)$.

### Multiplication

1. Add the exponents and subtract the bias **once**.
2. Multiply the significands.
3. If needed, renormalise and set the exponent.
4. Select the correct sign.

### Division

Similar to multiplication, but the exponents are subtracted and the significands are divided.

### Common errors

- Overflow
- Underflow (see below)
- Significance via absorption (aka swamping) (see below)
- Catastrophic cancellation (see below)
- No exact representations for common base-10 numbers, e.g. $0.2+0.1 = 0.30000000000000004$.

Underflow does **not** mean overflow in the negative direction. That would be rounding to negative infinity. Underflow just means the format runs out of exponent bits to represent the number, so it just rounds to 0.

Significance via absorption is when two numbers being added are so different in magnitude that the smaller effectively rounds to zero. E.g. $10,000,000 + 0.0004$:
- Before a CPU can add two floating point numbers, it must align their binary points.
- To shift 0.0004 so it lines up with 10,000,000, its significant bits get shifted so far to the right that they fall completely off the end of the 24 bit significand register.
- The bits that fell off get discarded/rounded to 0. Thus the operation resolves as follows:
  $$10,000,000 + 0.0004 = 10,000,000$$

Catastrophic cancellation occurs when you subtract two nearly equal floating-point numbers. E.g. $\sqrt{10} - 10 = 10.0498756... - 10 \approx 10.05-10$
- Because the most significant digits of both numbers are identical, they cancel each other out, leaving only the least significant digits.
- When the result is normalised, previously negligible rounding errors get magnified into the primary significant figures of the final value, causing a massive loss of precision.
- In this example, $\sqrt{10} - 10 \approx 0.0498756$. However, when computing, this value is rounded to a much lower degree of precision - e.g. $10.05-10=0.05$
- Originally, the percentage relative error was $\frac{|10.0498756-10.05|}{10.0498756} \times 100 \approx 0.0012\%$.
- The new percentage relative error is $\frac{|0.05-0.0498756|}{0.0498756} \times 100 \approx 0.25\%$. An over 200x increase in error.