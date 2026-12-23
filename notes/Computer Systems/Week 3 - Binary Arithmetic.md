## Unsigned arithmetic

### Addition

Unsigned binary addition can be simplified to bit additions. There are four rules:
- 0 + 0 = 0
- 0 + 1 = 1
- 1 + 0 = 1
- 1 + 1 = **1**0
An example:

![[Drawing 2026-10-14 12.18.24.excalidraw]]

If a 1 overflows, it's either processes as a leading bit to the result or discarded, resulting in an incorrect result - this is known as an **overflow**. E.g.:

![[Drawing 2026-10-14 12.22.26.excalidraw]]

### Subtraction

There are four rules:
- 0 - 0 = 0
- 0 - 1 = **borrow**
- 1 - 0 = 1
- 1 - 1 = 0
An example:

![[Drawing 2026-10-14 12.15.12.excalidraw]]
### Multiplication

To multiply two binary numbers (e.g. $01111 \times 10010$):
1. Select the number with the smaller number of 1s. In this case, 10010
2. Split the number into its "parts". $10010 \to 10000 \text{ and } 00010$
3. Multiply each part to the other number (a left bit shift by the number of trailing zeros) and sum the products.

![[Drawing 2026-10-14 12.31.21.excalidraw]]

### Division

This is done similar to how decimal long division is done.

![[Drawing 2026-10-14 12.39.30.excalidraw]]

## Signed magnitude

Note that we can convert from a negative one's complement value to two's complement by incrementing by 1.

### Addition

If the signs are different:
1. Strip the signs.
2. Subtract the number with a smaller magnitude from the larger one.
3. Apply the sign of the larger number.
If the signs are the same, you must add the numbers in step 2 instead of subtracting.

## Subtraction

1. Rearrange to an addition (e.g. $a-b = a+(-b)$).
2. Change the signs as necessary.
3. Follow addition steps.

### Multiplication and division.

Follow the steps for unsigned multiplication and division.
- If the signs are the same, the output is positive.
- If the signs are different, the output is negative.

## One's complement

### Addition

The addition process can be simplified by performing **end carry-around**, whereby an overflow can be carried around and added to the sum. E.g.:

![[Drawing 2026-10-14 13.35.59.excalidraw]]

### Multiplication and division

1. Strip the MSBs and perform unsigned multiplication/division.
2. If the MSBs were equal, prefix a 0. If they were different, prefix a 1.

## Two's complement

### Addition and subtraction

Any carry-out bits can be discarded. E.g. 25-13:

![[Drawing 2026-10-14 13.10.10.excalidraw]]

You can detect overflows in two's complement by comparing the carry-into the MSB and the carry-out of the MSB. If they're the same, no overflow has occurred. If they're different, overflow has occurred.

### Multiplication and division

1. Check signs.
2. If a operand is negative, take its **two's complement** (invert bits and add 1) to find its positive magnitude.
3. Perform standard unsigned multiplication/division on the magnitudes.
4. If the signs differed, negate the final result by taking its **two's complement**.

Two's complement multiplication can also be done with Booth's algorithm (will talk about in a future lecture).