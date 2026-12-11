# CNIT 17600 · Unit 2 — Binary 101

Review the four parts of Lecture 02_99, from unsigned whole-number conversions to memory addressing, storage capacity, and transfer rates.

## Key Concepts

### 1. Positional notation and binary

- `Value` is the quantity. A `numeral` is how that value is written in a given base. Decimal `77`, binary `01001101`, and hexadecimal `4D` represent the same unsigned value.
- `Base` or `radix` determines the allowed digit values, from `0` through `B − 1` for base `B`. Decimal allows `0–9`. Binary allows `0` and `1`.

![Decimal 77, binary 01001101, and hexadecimal 4D each represent a group of seventy-seven dots.](../media/unit-02/one-value-three-numerals.png "Check the base label first. The numeral 10 stands for two in base 2 and ten in base 10.")

- `Positional weight` is `B^k`, where `k = 0` at the rightmost whole-number digit. Multiply each digit by its weight and add the results. Moving one position left multiplies the weight by the base.
- `Binary to decimal` uses a weighted sum. In an eight-bit field the weights are `128, 64, 32, 16, 8, 4, 2, 1` from left to right. Each `1` selects a weight. Each `0` contributes zero at its position.

![Positional weights for base 10, base 2, and base 16 share the rightmost weight of 1. The binary example selects weights 64, 8, 4, and 1.](../media/unit-02/positional-weights.png "Start at weight 1 on the right. Moving one position left multiplies the weight by the base.")

- `Decimal to binary` can use weighted subtraction or repeated division. With subtraction, test the weights from largest to smallest. Write `1` and subtract when a weight fits the remaining value. Write `0` otherwise. With division, divide by two until the quotient is zero and read the remainders in reverse order.
- `Fixed width` sets the required number of bits. Check that the value fits, pad on the left with zeros as needed, and convert back to check the result.

### 2. Hexadecimal and four-bit groups

- `Hexadecimal` is base 16. It uses `0–9` and `A–F`, where `A, B, C, D, E, F` represent `10, 11, 12, 13, 14, 15`. Lowercase letters work too. Write the same numeral as `4D₁₆` or `0x4D`.
- A hexadecimal numeral uses powers of 16. The rightmost positions have weights `1, 16, 256, 4,096` as you move left. For example, `4D₁₆ = 4 × 16 + 13 × 1 = 77₁₀`.
- One hexadecimal digit corresponds to exactly four bits because `2^4 = 16`. Use the weights `8, 4, 2, 1` to evaluate each group.

![A lookup table lists decimal values 0 through 15 alongside their four-bit binary and single-digit hexadecimal equivalents.](../media/unit-02/hexadecimal-lookup-table.png "Read across a row to convert one four-bit group. For example, 1101 maps to hexadecimal D.")

- For `binary to hex`, group whole-number digits in fours from the right. Pad the incomplete left group with zeros and map each group in place. For `hex to binary`, replace every digit with exactly four bits in the original order.

### 3. Bits, bytes, words, and addresses

- A `bit` is one binary digit. The lesson's Boolean convention uses `0` for false and `1` for true. A circuit can encode the two values with distinguishable voltage ranges that depend on its design.
- A `byte` contains eight bits and a `nibble` contains four. In a written unsigned byte, the leftmost bit is the most significant bit (`MSB`) and the rightmost is the least significant bit (`LSB`). The high and low nibbles each map to one hexadecimal digit.
- A `word` is a data unit defined by the architecture or the problem. A stated 32-bit word is four bytes. A 64-bit data group is eight bytes. Some 64-bit instruction sets still use `word` for a 32-bit unit.

![The byte 01001101 contains high nibble 0100 and low nibble 1101, with bit 7 as the MSB and bit 0 as the LSB. A 32-bit word contains four bytes.](../media/unit-02/anatomy-of-a-byte.png "Read the high and low nibbles in order to get 4D. Use the stated word size to count bytes.")

- `n` independent bits provide `2^n` bit patterns. If the patterns represent consecutive unsigned integers, the range is `0` through `2^n − 1`. Eight bits provide 256 patterns and a maximum of 255. The next value, `256₁₀ = 100000000₂`, needs nine bits.

![An eight-bit counter shows 256 unsigned patterns from 0 through 255, followed by the first value that needs nine bits.](../media/unit-02/bit-counter.gif "Watch the count pass the all-ones pattern. The value 256 needs a ninth bit.")

- In `byte-addressable memory`, each address identifies one byte. A stated four-byte word occupies four consecutive byte addresses. In a fully populated model, `a` address bits give `2^a` addresses. Multiply the address count by the number of bytes per addressable location to get capacity.

![Four address bits give 16 addresses. A 32-bit word occupies addresses 0x08 through 0x0B when each address identifies one byte.](../media/unit-02/byte-addressable-memory.png "Compare 16 one-byte locations with 16 four-byte locations. The address count stays the same in both models.")

- `Endianness` is the order of the bytes of a multi-byte value in memory. Big-endian places the most significant byte at the lowest address. Little-endian places the least significant byte there. A reader using the same convention reconstructs the original value.
- For a label such as `64-bit`, use the architecture specification to interpret the width. Check CPU, operating system, and software support before assuming it can run a 32-bit program. Performance also depends on the workload and implementation.

### 4. SI and IEC units

- `B` means byte. `bit` identifies a bit, and `b` is also commonly used. Use `1 B = 8 bits`. In this lesson, `MB` means megabytes and `Mbit` means megabits.
- `SI prefixes` use powers of 1,000. The lecture covers kilo through yotta (`k, M, G, T, P, E, Z, Y`), with factors from `10^3` to `10^24`. Thus `1 kB = 1,000 B`, `1 MB = 1,000,000 B`, and `1 GB = 1,000,000,000 B`.
- `IEC binary prefixes` use powers of 1,024. The lecture covers kibi through yobi (`Ki, Mi, Gi, Ti, Pi, Ei, Zi, Yi`), with factors from `2^10` to `2^80`. Thus `1 KiB = 1,024 B`, `1 MiB = 1,048,576 B`, and `1 GiB = 1,073,741,824 B`.

![A side-by-side table compares SI and IEC prefixes. The percentage difference grows from about 2.4 percent at kilo and kibi to 20.9 percent at yotta and yobi.](../media/unit-02/si-and-iec-prefixes.png "Compare the prefix factors at each step. The same byte count gives different numerical values in TB and GiB.")

- To convert, expand the starting prefix to bytes or bits. Multiply by eight from bytes to bits or divide by eight in the other direction. Divide by the target prefix factor and round at the end if needed.

## Class Example

### Trace 77 across three bases

- Start with `77₁₀ = 7 × 10 + 7 × 1`. In eight binary positions, test the weights from 128 down to 1. Subtract `64`, `8`, `4`, and `1` in that order, leaving remainders `13`, `5`, `1`, and `0`. The selected weights produce `01001101₂`.

![Weighted subtraction tests the binary weights from 128 down to 1. The fit at weights 64, 8, 4, and 1 gives 01001101.](../media/unit-02/weighted-subtraction.gif "Test 128 first, then follow the remainder as 64, 8, 4, and 1 are subtracted.")

- Repeated division of 77 by two gives quotients `38, 19, 9, 4, 2, 1, 0` and remainders `1, 0, 1, 1, 0, 0, 1` in generation order. Read the remainders backward to get `1001101₂` and add the leading zero for the eight-bit field.

![Repeated division of 77 by two generates the remainders for binary 1001101, which becomes 01001101 in an eight-bit field.](../media/unit-02/repeated-division.gif "Read the remainders from the bottom up, then pad on the left to fill the eight-bit field.")

- Split the byte into `0100 1101₂`. The high nibble maps to `4` and the low nibble maps to `D`. Check that `01001101₂ = 4D₁₆ = 77₁₀` by adding the binary weights or calculating `4 × 16 + 13`.

### Group and pad binary digits

- For `101101₂`, take the rightmost group `1101` and pad the leftover `10` to `0010`. The result `0010 1101₂` maps to `2D₁₆`. Both forms represent 45.

![Binary 101101 is padded and grouped as 0010 1101 to give hexadecimal 2D. A second example maps 0100 1101 to 4D.](../media/unit-02/binary-to-hexadecimal.gif "Watch the first example pad the incomplete left group. In the second example, both groups already have four bits.")

- For `3A₁₆`, write `0011 1010₂` and verify `3 × 16 + 10 = 58`. If `3C₁₆` must occupy 12 bits, write `0000 0011 1100₂` and check that its unsigned value is 60.

### Trace addresses and byte order

- Four address bits give `2^4 = 16` possible addresses. At one byte per location, they can identify `16 B`. With a hypothetical four-byte addressable unit, the same 16 addresses can identify `64 B`.
- A stated 32-bit word starting at address `0x08` occupies four byte addresses in sequence, `0x08`, `0x09`, `0x0A`, and `0x0B`.
- To store the 16-bit value `0x1234` at `0x1000`, split it into high byte `0x12` and low byte `0x34`. In big-endian order, the bytes at `0x1000` and `0x1001` are `0x12`, `0x34`. In little-endian order, they are `0x34`, `0x12`.

![The value 0x1234 is stored as 0x12 then 0x34 in big-endian order, and as 0x34 then 0x12 in little-endian order, starting at 0x1000.](../media/unit-02/endianness.gif "Follow the high and low bytes to addresses 0x1000 and 0x1001. The bytes keep the same values in both layouts.")

### Convert capacity and transfer rate

- `2 MiB = 2 × 2^20 B = 2,097,152 B`. That is `16,777,216 bits` after multiplying by eight, or `2.097152 MB` after dividing the byte count by `10^6`.
- `1 TB = 10^12 B` using SI. Divide by `2^30 B/GiB` to obtain approximately `931.32 GiB`. Both figures describe the same byte count.
- Using decimal prefixes, `80 Mbit/s = 80,000,000 bits/s`. Divide by eight to get `10,000,000 B/s = 10 MB/s`. This is the ideal equivalent rate with overhead ignored.

## Common Mistakes

### Base, order, and padding

- Identify the base before assigning values. `10₂` represents two and `10₁₀` represents ten. Keep zeros within a numeral in their original positions.
- Read division remainders from the last one back to the first. For 77, reading them in generation order gives `1011001₂ = 89₁₀`. A weighted sum catches the error.
- Group binary digits from the right, keep each four-bit group in order, and pad only on the left. Appending a zero on the right doubles an unsigned binary integer. Keep the full width if it is specified.

### Patterns, words, and byte order

- Count the all-zero pattern. An eight-bit field has 256 unsigned patterns, numbered from 0 through 255. Use the stated word size to count bytes in a word. Use the addressable unit to calculate memory capacity.
- Keep significance and address order separate. Use the endianness rule for the order of whole bytes at consecutive addresses. The bits within each byte retain their usual meaning.

### Unit symbols and assumptions

- Read the full symbol, including its case. `kB` uses `1,000 B` and `KiB` uses `1,024 B`. If a label such as `KB` is ambiguous, use the convention stated in the question or specification.
- Carry the units through each step. Divide a rate in bits/s by eight to express it in B/s. A TB-to-GiB conversion preserves the byte count. Treat transfer overhead, formatting, and reserved storage as separate effects.
