# CNIT 17600 · Unit 15 — Number Systems and Conversion

Extend the base-conversion rules from Binary 101 to octal, fractions, and fixed-width signed arithmetic. Name the unit, radix, and representation before interpreting a result.

## Key Concepts

### 1. Address units and storage scale

- A byte-addressed machine gives each byte an address. In the lecture model, a 32-bit word spans four consecutive byte addresses. A word-addressed system assigns an address per word. State the architecture's address unit, the word size, and the transfer width separately.
- Use decimal prefixes in base `1,000` and binary prefixes in base `1,024`. Convert through bytes before changing units. For example, a `1 TB` label gives `10^12 bytes = 1,000 GB ≈ 931.323 GiB ≈ 0.909495 TiB`. Formatting and reserved space can affect the usable amount separately.
- For a scale estimate, divide total capacity by capacity per drive and round up when whole drives are required. Account for bays per rack if asked. In a cost model, multiply by the stated price per unit. Compare the lecture's historical estimates using their years and assumptions. Annual GDP and a one-time drive purchase describe different quantities.
- Storage size depends on the representation. Ask whether the count is for encoded text, image pixels, or audio samples, and apply the parameters of that format.

### 2. Octal and fractional conversion

- For base `r`, sum each digit times its power of `r`. Repeated division gives integer remainders from least to most significant. Weighted subtraction starts with the largest position. Apply the integer division method with `8` for octal or `16` for hexadecimal. The allowed digits range from zero through `r − 1`.
- Group bits outward from the radix point, in threes for octal or fours for hexadecimal. Add zero padding at the outer ends when a group is incomplete. Fraction positions carry weights `r^-1`, `r^-2`, and so on. For example, the first three binary fractional weights are `1/2`, `1/4`, and `1/8`.
- To convert a decimal fraction, repeatedly multiply the remaining fraction by the target base. Keep the integer digit at each step, then continue with the new fractional remainder. Read the digits in the order produced. Stop at zero or use the stated precision and rounding rule for a recurring expansion.

### 3. Sign-and-magnitude and one's complement

- `Sign-and-magnitude` uses a sign bit and an `n − 1` bit magnitude. Its range is `−(2^(n−1) − 1)` through `+(2^(n−1) − 1)`. In eight bits, the positive and negative zero patterns are `00000000` and `10000000`. To add with matching signs, add magnitudes and keep the sign. With different signs, subtract the smaller magnitude and keep the sign of the larger magnitude. Equal magnitudes with opposite signs sum to zero. Check that the result fits.
- A diminished radix complement in base `r` with `d` digits is `(r^d − 1) − N`. For three decimal digits, the 9's complement of `123` is `876`. In binary, `one's complement` flips every bit to encode a negative magnitude. It has the same signed range as sign-and-magnitude. Its eight-bit negative zero is `11111111`.
- In one's complement addition, add the operands and bring a carry out of the high position back into the lowest bit as an `end-around carry`. Decode the result using the same width and representation.

### 4. Two's complement and overflow

- In `two's complement`, the negative code of magnitude `N` is `(2^n − N)` reduced to width `n`. Equivalently, invert the positive code and add one within that width. The high bit has weight `−2^(n−1)`. For a code beginning with `1`, its signed value is also its unsigned value minus `2^n`.
- The `n`-bit range is `−2^(n−1)` through `2^(n−1) − 1`, and zero has one code. Eight bits give `−128` through `127`. Unsigned eight-bit codes give `0` through `255`. `11111111` represents `255` unsigned, `−127` in sign-and-magnitude, negative zero in one's complement, and `−1` in two's complement.
- Add modulo `2^n` and keep the low `n` bits. Subtract by adding the fixed-width opposite and check the signed range. Addition overflows in signed arithmetic when equal-sign inputs give the opposite stored sign. Equivalently, `V = carry into sign bit XOR carry out`. The unsigned carry flag `C` records the extra carry beyond the width. Check each flag separately.
- To `sign-extend`, copy the original sign bit into every new high position. Modular negation of zero gives zero. Negating the most negative two's complement code returns the same bit pattern and signals signed overflow, since its positive counterpart exceeds the range.

## Class Example

### Convert scale and radix

- A decimal `1 PB` has `1,000 TB`, so it needs `1,000` one-TB drives or `500` two-TB drives before overhead. A `1 YB` target has `10^12 TB`. At the illustrative `$100/TB`, the purchase estimate is `$100 trillion`. At a hypothetical four percent monthly reduction, `0.96^12 ≈ 0.6127` of the initial price remains after a year.
- `97₁₀ = 01100001₂ = 61₁₆ = 141₈`. For octal, group as `001 100 001` or divide by eight and reverse the remainders `1, 4, 1`. For `0.625`, ×2 gives `1.25`, `0.50`, and `1.00` after carrying forward the fractional part each time. The binary fractional digits are `101`, so `5.625₁₀ = 101.101₂`.

### Add using the representation's rule

- In eight-bit sign-and-magnitude, `+23 + (−9)` subtracts magnitudes and gives `+14`. For `+79 + +99`, the exact `178` exceeds the seven-bit magnitude limit of `127`.
- In eight-bit one's complement, `−9` is `11110110`. Adding `00010111` gives `1 00001101`. Put the carry back at the low end to obtain `00001110 = 14`. In two's complement, `−9` is `11110111`. Adding the same positive operand gives `1 00001110`, and the low byte already represents `14`. Two's complement `10 − 13` gives `11111101 = −3`.

### Check overflow and extension

- In eight bits, `126 + 8` stores `10000110`, which decodes as `−122`. The exact sum is `134`. Carry into the sign bit is `1`, carry out is `0`, so `C = 0` and `V = 1`.
- In four-bit two's complement, `−4 + (−2)` gives `C = 1, V = 0`. `+4 + +6` gives `C = 0, V = 1`. `−8 + (−1)` gives `C = 1, V = 1`. Extending eight-bit `11110111` to 16 bits gives `11111111 11110111`, still `−9`.

## Common Mistakes

### Choose units and conversion directions

- State capacity prefixes and bit or byte units before calculating. Label the radix and read division remainders in reverse. Read fractional multiplication digits in the order generated. Use the required fixed width before applying any complement.

### Check the exact result against the signed range

- Identify the sign representation before decoding the high bit or processing a carry. Check signed overflow even when the stored bit pattern looks like a valid number. Copy the sign bit when widening a two's complement code, and check negation of the minimum value as its own boundary case.
