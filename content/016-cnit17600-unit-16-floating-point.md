# CNIT 17600 · Unit 16 — Floating Point

Read the format before decoding a word. Separate the value sign, exponent scale, and significand precision, then classify the exponent before selecting the value formula.

## Key Concepts

### 1. Notation, bias, and decimal normalization

- A floating-point value uses a sign, a `significand` (called mantissa in the handout), a base, and an exponent. Moving the radix point and adjusting the exponent in the opposite sense preserves the value. The value sign sets positive or negative, and the exponent sets scale. Precision describes distinguishable detail at that scale. Range describes the available magnitudes.
- In the lecture's fixed-width decimal integer model `SMMMMMMM`, one sign slot and seven magnitude digits give whole values from `−9,999,999` to `+9,999,999` in steps of `1`. Reallocating two slots to an exponent in `SEEMMMMM` gives five significant digits and a wider choice of scales.
- In the classroom `SEEMMMMM` decimal format, `S` holds the sign, `EE` holds a biased exponent, and `MMMMM` holds five significand digits with an implicit point at the start. Normalize positive magnitude to `0.1 ≤ m < 1`. Store `E = e + bias` and recover `e = E − bias`. With codes `00–99`, excess-50 gives actual exponents `−50` to `+49`. The same rule gives `−47` to `+52` at bias `47`, `−25` to `+74` at bias `25`, and `−32` to `+67` at bias `32`.
- Keep five digits by the stated rule, such as truncation toward zero or rounding to nearest. Pad trailing zeros when needed to fill the field. If rounding brings the significand to `1.0000`, normalize again and recheck the exponent. Excess-50 normal magnitudes run from `0.10000 × 10^-50 = 10^-51` to `0.99999 × 10^49 = 9.9999 × 10^48`. Code `00` is usable for scaled values in this decimal model. Zero is handled separately, and values below the normal minimum need the policy specified in the question.

![Decimal floating-point sign, exponent, significand, and bias are labeled in a classroom model.](../media/unit-16/decimal-floating-fields-and-bias.png "Separate the scale set by the exponent from the precision set by the significand.")

### 2. Binary fields and normal values

- A normal binary significand starts with `1` before the point. Store the fraction bits after that implied leading bit. The lecture's classroom `1/8/7` model uses bias `127`. IEEE `binary16` uses `1/5/10` and bias `15`, `binary32` uses `1/8/23` and bias `127`, and `binary64` uses `1/11/52` and bias `1023`. Their normal precisions, including the implied bit, are `8`, `11`, `24`, and `53` bits, respectively.
- In binary32, let `s` be the sign bit, `E` the unsigned exponent field, and `F` the unsigned integer in the 23-bit fraction field. For `1 ≤ E ≤ 254`, the value is `(-1)^s × (1 + F/2^23) × 2^(E−127)`. Read the exponent bits as an unsigned code before subtracting the bias. For example, `01111110₂ = 126` gives `e = −1`, while `01101110₂ = 110` gives `e = −17`.

![The sign, exponent, and fraction layouts for binary16, binary32, and binary64 are compared.](../media/unit-16/binary-floating-point-fields.png "Apply the field width and exponent bias for the specific format being decoded.")

### 3. Special values and gradual underflow

- Binary32 uses `E = 0, F = 0` for signed zero. For `E = 0, F > 0`, a `subnormal` uses `(-1)^s × F × 2^-149`, with an implied leading `0`. At `E = 255`, fraction zero gives signed infinity and a nonzero fraction gives `NaN`. For example, `0x7F800000` is positive infinity and `0x7FC00000` is one NaN encoding.
- The smallest positive subnormal is `0x00000001 = 2^-149`. The largest subnormal is `0x007FFFFF = 2^-126 − 2^-149`. The smallest positive normal is `0x00800000 = 2^-126`. The largest positive finite value is `0x7F7FFFFF = (2 − 2^-23) × 2^127`. Subnormal spacing gives a gradual transition to zero. Underflow signaling depends on tininess and inexactness under the arithmetic rules.
- In default non-trapping IEEE arithmetic, `1 / +0` gives `+∞` and `0 / 0` gives a NaN. NaN is unordered, including in ordinary numeric equality with itself.

![Exponent and fraction patterns identify zero, subnormal and normal values, infinity, and NaN.](../media/unit-16/binary32-value-classes.png "Classify the field pattern before applying a decoding formula.")

![The number line shows adjacent floating-point values and subnormal spacing toward zero.](../media/unit-16/spacing-and-gradual-underflow.png "Use adjacent representable values to explain gradual underflow in the illustrated model.")

### 4. Spacing, rounding, and arithmetic

- Typical binary32 normal precision is about seven decimal significant digits. Spacing is `2^-23` from `1` to just below `2`, and `2^-22` from `2` to just below `4`. The next value above `2^24` is `2^24 + 2`, so `2^24 + 1` lies between representable values.
- With `round to nearest, ties to even`, select the nearer value. At the midpoint, choose the one whose retained significand has a least significant bit of zero. `0.25 = 0.01₂` terminates exactly. `0.1` repeats in binary because the reduced denominator contains `5`. A finite store uses rounding and later operations can round again.
- For addition or subtraction, align the exponents, operate on the significands, normalize, round, and check the range. Keep sufficient working digits until the final precision step.

![A midpoint example in binary32 chooses the neighbor with an even retained least significant bit.](../media/unit-16/round-to-nearest-ties-to-even.gif "Identify the two representable neighbors before applying the tie rule.")

![Exact fractions and their finite stored values are compared with a rounding example.](../media/unit-16/exact-versus-stored-float.png "Identify the exact value, representable alternatives, and chosen rounding rule.")

## Class Example

### Pack a decimal classroom value

- `246.8035 = 0.2468035 × 10^3`. Truncating to five digits gives `0.24680 × 10^3`. With `S = 0` and `E = 53`, pack `05324680`. It decodes to `246.80`, a stored-minus-original error of `−0.0035`.
- `−0.00000075 = −0.75000 × 10^-6` packs as `14475000`. The value sign is `1`, and the negative exponent is stored as `44`. The boundary value `−423.87 × 10^-53 = −0.42387 × 10^-50` packs as `10042387`. For `17.2 × 10^48`, the normalized `0.17200 × 10^50` needs `E = 100`, which overflows the two-digit exponent field.

![The classroom format packs 246.8035 after normalization, excess-50 exponent encoding, and truncation.](../media/unit-16/pack-decimal-246-8035.gif "Trace the sign, exponent, and significand fields using the classroom format rules.")

![Three decimal-format examples compare a negative value, a boundary code, and exponent overflow.](../media/unit-16/decimal-sign-boundary-overflow.gif "Check the actual exponent range after normalization and before writing the fields.")

### Pack and read binary words

- `13.25 = 1101.01₂ = 1.10101₂ × 2^3`. Binary32 uses `s = 0`, `E = 130 = 10000010₂`, and `F` beginning `10101` with zero padding. The bit-pattern word is `0x41540000`. Changing the sign bit gives `0xC1540000` for `−13.25`.
- In the `1/8/7` model, normalize `1010.011₂ × 2^98` to `1.010011₂ × 2^101`. Store `0 | 11100100 | 0100110`. In the lecture's field-reading examples, binary32 exponent codes `01011010`, `11011010`, `00000111`, and `10000111` decode to actual exponents `−37`, `+91`, `−120`, and `+8`. The sign bit is a separate field in each word.

![A binary32 example normalizes 13.25, biases the exponent, and stores its bits as 0x41540000.](../media/unit-16/pack-13-25-binary32.gif "Reconstruct the value from the sign, biased exponent, and stored fraction.")

![A classroom one/eight/seven-bit word is packed and read back.](../media/unit-16/pack-and-read-one-eight-seven.gif "Use the chosen format's bit widths and implicit digits when decoding.")

### Align and round at the final precision

- To add `0.12500 × 10^3` and `0.37500 × 10^2`, rewrite the second as `0.03750 × 10^3`. Add to get `0.16250 × 10^3 = 162.5` exactly. Rounding `0.999996 × 10^2` to five significant digits gives `1.0000 × 10^2`. Normalize again as `0.10000 × 10^3`, so the excess-50 code becomes `53`.
- In binary32, the midpoint `1 + 2^-24` rounds to `1` under ties to even because its retained low significand bit is zero.

![Floating-point addition aligns exponents, adds significands, rounds, and rechecks normalization.](../media/unit-16/align-add-round-recheck.gif "Keep working bits during alignment and apply the final precision rule once.")

## Common Mistakes

### Apply the format's own field rules

- Write the base, widths, bias, and point convention before calculating. Classify `E` and `F` before restoring the significand. Use the implicit `1` for a binary32 normal and `0` for a subnormal. Label a hexadecimal word as a bit pattern when byte order is unspecified.

![A checklist traces format selection, field interpretation, arithmetic, and rounding validation.](../media/unit-16/floating-point-checklist.png "Name the format and check the fields again after rounding.")

### Recheck after rounding

- Keep the sign of the value separate from the sign of the exponent. Recheck the exponent if rounding causes a carry into a new leading digit. Track exact working and the stored approximation separately, and state the rounding rule before comparing results.
