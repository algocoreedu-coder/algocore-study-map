# CNIT 17600 · Unit 15 — Number Systems and Conversion

Extend the base-conversion rules from Binary 101 to octal, fractions, and fixed-width signed arithmetic. Name the unit, radix, and representation before interpreting a result.

## Key Concepts

### 1. Address units and storage scale

- Apply Binary 101's word-size and address-count rules. A byte-addressed design gives an address to each byte, and a word-addressed design gives an address to each word. State the addressable unit, word size, and transfer width separately when counting locations or transfers.
- Extend the `1 TB` example from Binary 101 to terabyte-scale calculations. The same `10^12` bytes are approximately `0.909495 TiB` after division by `2^40` bytes per TiB.
- For a scale estimate, divide total capacity by capacity per drive and round up when whole drives are required. Account for bays per rack if asked. In a cost model, multiply by the stated price per unit. Compare the lecture's historical estimates using their years and assumptions. Annual GDP and a one-time drive purchase describe different quantities.
- Storage size depends on the representation. Ask whether the count is for encoded text, image pixels, or audio samples, and apply the parameters of that format.

![Addressable unit, machine word, and transfer width are shown as different quantities.](../media/unit-15/address-units-and-storage-size.png "Count locations using the address width and bytes using the addressable unit.")

![Decimal and binary storage units are used to compare capacities and round up a drive count.](../media/unit-15/tb-tib-and-drive-counts.png "Convert to consistent units before dividing by the capacity of one drive.")

### 2. Octal and fractional conversion

- Extend Binary 101's weighted-sum and repeated-division methods to base `8` and other integer bases. For octal, divide by `8` to find the digits from least to most significant. Each octal digit must be in `0–7`.
- Group bits outward from the radix point, in threes for octal or fours for hexadecimal. Add zero padding at the outer ends when a group is incomplete. Fraction positions carry weights `r^-1`, `r^-2`, and so on. For example, the first three binary fractional weights are `1/2`, `1/4`, and `1/8`.
- To convert a decimal fraction, repeatedly multiply the remaining fraction by the target base. Keep the integer digit at each step, then continue with the new fractional remainder. Read the digits in the order produced. Stop at zero or use the stated precision and rounding rule for a recurring expansion.

### 3. Sign-and-magnitude and one's complement

- `Sign-and-magnitude` uses a sign bit and an `n − 1` bit magnitude. Its range is `−(2^(n−1) − 1)` through `+(2^(n−1) − 1)`. In eight bits, the positive and negative zero patterns are `00000000` and `10000000`. To add with matching signs, add magnitudes and keep the sign. With different signs, subtract the smaller magnitude and keep the sign of the larger magnitude. Equal magnitudes with opposite signs sum to zero. Check that the result fits.
- A diminished radix complement in base `r` with `d` digits is `(r^d − 1) − N`. For three decimal digits, the 9's complement of `123` is `876`. In binary, `one's complement` flips every bit to encode a negative magnitude. It has the same signed range as sign-and-magnitude. Its eight-bit negative zero is `11111111`.
- In one's complement addition, add the operands and bring a carry out of the high position back into the lowest bit as an `end-around carry`. Decode the result using the same width and representation.

![Sign-and-magnitude separates the sign and magnitude fields, including two encodings for zero.](../media/unit-15/sign-and-magnitude.png "Select addition or subtraction of magnitudes using the operand signs.")

![Sign-and-magnitude, one's complement, and two's complement interpret the high bit differently.](../media/unit-15/signed-representations-compared.png "Choose the representation before assigning a signed value to the pattern.")

### 4. Two's complement and overflow

- In `two's complement`, the negative code of magnitude `N` is `(2^n − N)` reduced to width `n`. Equivalently, invert the positive code and add one within that width. The high bit has weight `−2^(n−1)`. For a code beginning with `1`, its signed value is also its unsigned value minus `2^n`.
- The `n`-bit range is `−2^(n−1)` through `2^(n−1) − 1`, and zero has one code. Eight bits give `−128` through `127`. Unsigned eight-bit codes give `0` through `255`. `11111111` represents `255` unsigned, `−127` in sign-and-magnitude, negative zero in one's complement, and `−1` in two's complement.
- Add modulo `2^n` and keep the low `n` bits. Subtract by adding the fixed-width opposite and check the signed range. Addition overflows in signed arithmetic when equal-sign inputs give the opposite stored sign. Equivalently, `V = carry into sign bit XOR carry out`. The unsigned carry flag `C` records the extra carry beyond the width. Check each flag separately.
- To `sign-extend`, copy the original sign bit into every new high position. Modular negation of zero gives zero. Negating the most negative two's complement code returns the same bit pattern and signals signed overflow, since its positive counterpart exceeds the range.

![A four-bit code wheel and positional weights show the asymmetric two's-complement range.](../media/unit-15/twos-complement-weights-and-range.png "Use the negative high-bit weight to decode values and locate the two range boundaries.")

![Four-bit addition examples show carry out and signed overflow as distinct flags.](../media/unit-15/carry-versus-overflow.png "Check unsigned carry and signed overflow against their own rules.")

## Class Example

### Convert scale and radix

- A decimal `1 PB` has `1,000 TB`, so it needs `1,000` one-TB drives or `500` two-TB drives before overhead. A `1 ZB` target needs `10^9` one-TB drives and a `1 YB` target needs `10^12`. At the illustrative `$100/TB`, the one-yottabyte purchase estimate is `$100 trillion`. At a hypothetical four percent monthly reduction, `0.96^12 ≈ 0.6127` of the initial price remains after a year.
- `97₁₀ = 01100001₂ = 61₁₆ = 141₈`. For octal, group as `001 100 001` or divide by eight and reverse the remainders `1, 4, 1`. For `0.625`, ×2 gives `1.25`, `0.50`, and `1.00` after carrying forward the fractional part each time. The binary fractional digits are `101`, so `5.625₁₀ = 101.101₂`.

![Decimal 97 is converted to octal with binary groups of three and repeated division by eight.](../media/unit-15/decimal-97-to-octal.gif "Read the digits in the correct order for each method and compare the results.")

![Repeated multiplication by two converts the decimal fraction in 5.625 to binary digits.](../media/unit-15/decimal-fraction-to-binary.gif "Record each whole bit as it is generated and keep the remaining fraction for the next step.")

### Add using the representation's rule

- In eight-bit sign-and-magnitude, `+23 + (−9)` subtracts magnitudes and gives `+14`. For `+79 + +99`, the exact `178` exceeds the seven-bit magnitude limit of `127`.
- In eight-bit one's complement, `−9` is `11110110`. Adding `00010111` gives `1 00001101`. Put the carry back at the low end to obtain `00001110 = 14`. In two's complement, `−9` is `11110111`. Adding the same positive operand gives `1 00001110`, and the low byte already represents `14`. Two's complement `10 − 13` gives `11111101 = −3`.

![A one's-complement addition feeds the carry out of the high bit back into the low bit.](../media/unit-15/ones-complement-end-around-carry.gif "Perform the end-around carry before interpreting the resulting pattern.")

![Inversion and addition of one form a negative two's-complement operand before fixed-width addition.](../media/unit-15/twos-complement-negate-and-add.gif "Maintain the stated bit width throughout the negation and addition.")

### Check overflow and extension

- In eight bits, `126 + 8` stores `10000110`, which decodes as `−122`. The exact sum is `134`. Carry into the sign bit is `1`, carry out is `0`, so `C = 0` and `V = 1`.
- In four-bit two's complement, `(C, V)` is `(0, 0)` for `+4 + +2`, `(1, 0)` for `−4 + (−2)`, `(0, 1)` for `+4 + +6`, and `(1, 1)` for `−8 + (−1)`. Extending eight-bit `11110111` to 16 bits gives `11111111 11110111`, still `−9`.

![Eight-bit addition of 126 and 8 shows a stored pattern with signed overflow and a separate carry flag.](../media/unit-15/signed-overflow-126-plus-8.gif "Check the exact signed sum against the eight-bit range and interpret C and V separately.")

![Sign extension copies the sign bit. Negating the minimum signed value illustrates the asymmetric range.](../media/unit-15/sign-extension-and-negative-minimum.gif "Interpret values before and after widening, then inspect the minimum-value boundary.")

## Common Mistakes

### Choose units and conversion directions

- State capacity prefixes and bit or byte units before calculating. Label the radix and read division remainders in reverse. Read fractional multiplication digits in the order generated. Use the required fixed width before applying any complement.

![A checklist links unit selection, conversion direction, and signed-range checks.](../media/unit-15/conversion-and-signed-arithmetic-checklist.png "Record the representation and fixed width before calculating or interpreting the result.")

### Check the exact result against the signed range

- Identify the sign representation before decoding the high bit or processing a carry. Check signed overflow even when the stored bit pattern looks like a valid number. Copy the sign bit when widening a two's complement code, and check negation of the minimum value as its own boundary case.
