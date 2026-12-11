# CNIT 17600 · Unit 13 — Text Representation

Identify the stored representation before interpreting bytes. Trace a text value through encoding, reading, sorting, and displaying, then verify UTF-8 byte counts from the actual code points.

## Key Concepts

### 1. Represent and parse text

- An encoding assigns meaning to a pattern. The byte `01000001` can represent unsigned `65`, ASCII `A`, or grayscale level `65`. File metadata or a protocol can tell the receiver which representation to use. A keyboard produces discrete events, and its layout and input method determine the resulting text. Use Unit 10 for the device paths that capture and digitize other inputs.
- `Encode` maps data to a representation. `Decode` interprets it according to the agreed mapping. The operation depends on the format. Text codes identify characters, TrueType outlines describe glyph geometry, and XML describes structured data. Audio, video, and page formats organize their own types of data.
- A digit character has a code. ASCII `7` is `0x37`, while the unsigned integer value `7` fits in a byte as `0x07`. Text `007` stores `30 30 37` in hex, preserving the shelf code's leading zeros. To parse a decimal quantity from ASCII, compute each digit as `byte − 0x30` and update `accumulator = accumulator × 10 + digit`. Check accepted characters and the destination type's range. Formatting converts a numeric value back into characters for display.

![A stored bit pattern has different meanings under text and numeric interpretations.](../media/unit-13/one-pattern-multiple-interpretations.png "Name the type or character mapping before reading a value from bytes.")

### 2. ASCII and legacy code pages

- Some early IBM character BCD codes used six bits. EBCDIC is IBM's eight-bit family introduced with System/360, and the code page defines the exact mapping. `US-ASCII` assigns `128` seven-bit positions, from `0x00` to `0x7F`. It covers Latin letters, digits, punctuation, space, and control codes. In byte storage, the leading bit is zero.
- In the lecture's ASCII table, the column gives the high hex digit and the row gives the low one. Column `7`, row `4` gives `0x74 = t`. `K` is `0x4B`, and space is `0x20`. In the historical equipment examples, `BEL (0x07)` signals an alert, `LF (0x0A)` advances a line, `VT (0x0B)` tabulates vertically, `CR (0x0D)` returns to line start, `ESC (0x1B)` introduces a sequence, and `DEL (0x7F)` is a rubout code.
- In `IBM-037`, `A`, `b`, space, and `1` use bytes `C1`, `82`, `40`, and `F1`. In ASCII they use `41`, `62`, `20`, and `31`. To transcode, decode with the source mapping and encode with the target. Apply the declared error or replacement policy if the target repertoire cannot represent a character.

![An IBM-037 byte sequence is decoded to characters and encoded again as ASCII bytes.](../media/unit-13/ibm-037-to-ascii.gif "Apply the source mapping first, then use the target mapping for the same characters.")

![The ASCII lookup grid labels the high and low hex digits and includes control codes.](../media/unit-13/ascii-table-layout.png "Use the labeled axes to locate a character and distinguish printable and control codes.")

![The same text is represented by different bytes under ASCII and legacy code pages.](../media/unit-13/ascii-and-legacy-code-pages.png "Identify the encoding before translating the bytes to characters.")

### 3. Collating sequences

- A `collating sequence` defines the order used by a comparator. In the lecture's raw byte comparison, compare unsigned bytes from left to right. The first unequal byte decides the order. If one string ends after a shared prefix, the shorter sorts first. Identical bytes and lengths tie.
- Raw byte order can change with the encoding. For the characters `1`, `A`, `b`, ascending ASCII gives `1, A, b`, while ascending IBM-037 gives `b, A, 1`. For quantities, parse before sorting. For multilingual titles, decode the text and use locale rules for case, accents, and letter combinations.

![Different comparison rules and encodings change the ordering of text fields.](../media/unit-13/collating-sequences.png "State the comparison rule before deciding which field sorts first.")

### 4. Unicode and UTF encodings

- A `character` is an abstract text element. A `code point` is a number identified by `U+`, and an encoding writes scalar values as code units. A font supplies a `glyph` for display. The same displayed accented letter can be formed from one precomposed code point or a base letter plus a combining mark.
- Unicode has `17` planes, from `U+0000` through `U+10FFFF`. Plane 0 is the BMP. The lowest `128` positions correspond to ASCII and the first `256` match ISO-8859-1 code values. The BMP includes a Private Use Area at `U+E000–U+F8FF`. Scalar values exclude the reserved surrogate range `U+D800–U+DFFF`.
- `UTF-8` uses `1–4` bytes. `UTF-16` uses one 16-bit unit for a BMP scalar value or a pair for a supplementary value. `UTF-32` uses one 32-bit unit for each scalar value. The `U+` number identifies the value in all three forms. The serialized length depends on the form.
- UTF-8 keeps `U+0000–U+007F` as the ASCII-compatible `0xxxxxxx` form, so the common ASCII characters in HTML keep their byte values. `U+0080–U+07FF` starts with `110`, `U+0800–U+FFFF` with `1110` for scalar values, and `U+10000–U+10FFFF` with `11110`. These ranges use two, three, and four bytes respectively, with each continuation byte starting with `10`. Check the required bytes, the scalar range, and the encoding declaration used to read or serve the text.

![The code point for é becomes two UTF-8 bytes. A different decoding shows how mojibake can appear.](../media/unit-13/encode-e-acute-as-utf8.gif "Follow payload bits and byte prefixes, then read those bytes using the declared encoding.")

![Unicode characters, code points, planes, and displayed glyphs occupy different levels of representation.](../media/unit-13/unicode-code-points-and-planes.png "Identify the code point first, then distinguish the encoded bytes and the rendered glyph.")

![Three UTF forms encode the same code points in different numbers of bytes and code units.](../media/unit-13/utf8-utf16-utf32.png "Name the encoding and the unit when comparing lengths.")

## Class Example

### Parse, calculate, and format a kiosk value

- ASCII text `17` is `31 37` in hex. Subtracting `0x30` gives digits `1` and `7`. The accumulator progresses `0 → 1 → 17`. After adding `5`, the integer `22` can be stored as `0x16`, and formatting it as ASCII text gives `32 32`.
- A legacy import reads `C1 82` with IBM-037 to obtain `Ab`. Encoding the same text in ASCII gives `41 62`. The receiving application can search for the same text using its declared mapping.

![A kiosk parses the text 17, adds 5 as a number, and formats the result as the text 22.](../media/unit-13/parse-add-format-kiosk-value.gif "Follow the representation at each step and identify where arithmetic occurs.")

### Sort identical fields with different rules

- Ascending raw ASCII orders `1`, `12`, `2` because `1` is a prefix of `12` and `0x31` precedes `0x32`. Numeric order is `1`, `2`, `12`. For names, raw ASCII puts `Adam` before `Adamian` before `Adams` by the shared prefix and the fifth characters `i` and `s`.

![The same fields sort differently by raw ASCII bytes and by numeric value.](../media/unit-13/ascii-sort-versus-numeric-sort.gif "Compare the first differing byte before repeating the comparison on parsed values.")

### Encode and verify one UTF-8 stream

- For `é (U+00E9)`, pad the payload bits and split them as `00011 101001`. Add the prefixes to obtain `11000011 10101001`, or `C3 A9`. ISO-8859-1 stores the same character as `E9`. Decoding `C3 A9` with the ISO-8859-1 mapping instead produces `Ã©`.
- `A`, `é`, `€`, and `U+1F600` produce `41`, `C3 A9`, `E2 82 AC`, and `F0 9F 98 80`. The sequence uses `10 bytes` before any BOM, terminator, or newline. The shortened stream `E2 82` is incomplete. A strict decoder reports an error.

![A UTF-8 stream contains one-, two-, three-, and four-byte sequences and a truncated-sequence check.](../media/unit-13/encode-and-verify-utf8-stream.gif "Walk the sequence boundaries and verify how many continuation bytes each leading byte requires.")

## Common Mistakes

### Check type and comparison rule first

- Preserve codes with meaningful leading zeros as text. Parse a field when doing arithmetic. Before predicting sort order, state whether the comparator uses raw byte values, numeric values, or locale rules.

### Count the intended text unit

- Label bytes, code points, and displayed characters separately. Precomposed `é` uses two UTF-8 bytes. `e` plus the combining acute uses `65 CC 81`, three bytes for a similar visible result. Check for file extras when reporting a byte count.
- For broken imports, start with the original bytes and identify their encoding. Use that mapping before generating new bytes for the destination format.

![Examples count encoded bytes, code points, and displayed characters separately.](../media/unit-13/count-text-units.png "Count only the kind of unit requested by the question.")
