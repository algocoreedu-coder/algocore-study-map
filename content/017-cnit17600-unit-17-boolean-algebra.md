# CNIT 17600 · Unit 17 — Boolean Algebra

Translate between an equation, a truth table, and a gate circuit. For a sequential circuit, record the present state and the timing rule before calculating the next state.

## Key Concepts

### 1. Gate expressions and truth tables

- Boole developed algebra for logical statements, Shannon applied it to switching circuits, and Atanasoff and Berry designed an early electronic binary computer. The gate model interprets voltage ranges as logical `0` and `1`.
- In Boolean equations, adjacency or `·` means `AND`, `+` means inclusive `OR`, and a prime or overbar means `NOT`. Evaluate complements first, then AND, then OR, subject to parentheses. AND gives one when both inputs are one. OR gives one when any input is one. Two-input XOR (`⊕`) gives one when the inputs differ and can be written as `x′y + xy′`.
- A bubble denotes inversion. In the lecture's gate symbols, AND has a flat input side and OR has a curved input side. XOR adds an extra input-side curve to the OR outline. `NAND` is `(xy)′` and is zero on `11`. `NOR` is `(x+y)′` and is one on `00`. Gates such as AND or OR can combine more than two inputs.
- An `n`-input truth table has `2^n` rows. List combinations in binary order and use intermediate columns to trace the gate outputs. Equivalent circuits produce identical outputs on every row. A single row with unequal results refutes equivalence.

![Gate symbols, Boolean expressions, and truth tables show the same logic relationships.](../media/unit-17/gate-symbols-and-truth-tables.png "Use the row with both inputs high to distinguish OR from XOR.")

### 2. Identities and universal gates

- The identity laws are `x·1 = x` and `x+0 = x`. Dominance gives `x·0 = 0` and `x+1 = 1`. Repeated inputs simplify by `xx = x` and `x+x = x`. Complement laws give `xx′ = 0`, `x+x′ = 1`, and `(x′)′ = x`.
- AND and OR are commutative and associative. Both distributive forms apply, `x(y+z) = xy+xz` and `x+yz = (x+y)(x+z)`. Absorption gives `x+xy = x` and `x(x+y) = x`. De Morgan's laws give `(xy)′ = x′+y′` and `(x+y)′ = x′y′`. Move a complement inward by changing the operator and complementing each term.
- Simplifying `x + xy` to `x` removes redundant gate operations while preserving the truth table. The physical area, delay, and power still depend on the implementation technology, fan-in, and load.
- `NAND` and `NOR` are each functionally complete. Tie both inputs together to invert a signal. For NAND-only AND, invert the first NAND output. For NAND-only OR, invert both inputs and NAND them. For NOR-only OR, invert the first NOR output. For NOR-only AND, invert both inputs and NOR them.

![Boolean identities and De Morgan's laws are verified by comparing truth-table rows.](../media/unit-17/identities-and-de-morgan.png "Apply the complement to both the operands and the operator as the law requires.")

![NAND-only and NOR-only constructions implement NOT, AND, and OR.](../media/unit-17/nand-nor-universal-gates.png "Check the output expressions and verify them across all input combinations.")

### 3. Adders and gate-level selection

- A `combinational` output follows the current inputs after propagation delay. A half adder produces `S = A ⊕ B` and `C = AB`. A full adder adds `Cin`. Two half adders produce `P = A ⊕ B`, `C1 = AB`, `S = P ⊕ Cin`, and `C2 = P·Cin`, then OR gives `Cout = C1 + C2`. Check any row using integer arithmetic `A + B + Cin = 2·Cout + S`.
- A `ripple-carry adder` links each carry-out to the next more significant carry-in. Start at the least significant position. Keep the final carry as the extra high bit when the question asks for the full result. The longest carry path contributes to settling time.
- An enabled active-high `decoder` selects one of `2^n` output lines from an `n`-bit code. In the 2-to-4 circuit, `Y0 = x′y′`, `Y1 = x′y`, `Y2 = xy′`, and `Y3 = xy`. These terms can serve as enables, such as memory row selects.
- A `multiplexer` uses select bits to route one data input to its output. For the 4-to-1 circuit, use `Y = S1′S0′I0 + S1′S0I1 + S1S0′I2 + S1S0I3`. Select code `01` is written in `S1S0` order and opens the path for `I1`.
- Apply the zero-fill shifter from Advanced CPU & Memory at gate level. With `S = 0` for left and `S = 1` for right, derive `O3 = S′I2`, `O2 = S′I1 + SI3`, `O1 = S′I0 + SI2`, and `O0 = SI1`. The end positions each have one active product term because their other branch is zero.

![Half and full adders compare input count, carry input, sum, and carry output.](../media/unit-17/half-adder-versus-full-adder.png "For a full-adder row, check that the three inputs add to twice the carry plus the sum.")

![Multiplexer inputs show the bit sources and zero-fill wiring of a gate-level shifter.](../media/unit-17/zero-fill-shifter-at-gate-level.png "Use the selected input and fill rule to find each output bit.")

### 4. State, feedback, and clocked storage

- A `sequential` circuit can depend on both its current inputs and its present state `Q(t)`. Feedback can maintain either of two stable complementary states. A clock's rising edge goes from `0` to `1`, and its falling edge goes from `1` to `0`. A period separates successive edges of the same kind.
- An active-high D latch can follow its input while `CLK = 1` and hold it while `CLK = 0`. A rising-edge `D flip-flop` updates from the value sampled at the rising edge and holds between active edges. The worked traces assume the input is stable around the sampling edge.
- In the active-high NOR `SR latch`, the cross-coupled equations are `Q′ = (S + Q)′` and `Q = (R + Q′)′`. Read pairs in `SR` order. `00` holds, `01` resets, `10` sets, and `11` forces both outputs low while asserted. The last case is invalid, and simultaneous release can leave the final state dependent on relative delays.
- A clocked `JK flip-flop` uses present-state feedback. In the lecture's conceptual SR implementation, `S = JQ′` and `R = KQ`. At its active edge, `JK = 00` holds, `01` resets, `10` sets, and `11` toggles. A clocked `D flip-flop` can use `S = D` and `R = D′` to implement `Q(t+1) = D` at the active edge. Multiple D stages with a shared clock capture the bits of a word in parallel.

![Feedback, latch behavior, and clock-edge storage illustrate how a circuit keeps state.](../media/unit-17/state-feedback-and-clocked-storage.png "Ask whether the output depends on current inputs, previous state, or the clock rule.")

## Class Example

### Verify an expression and a NAND-only circuit

- For `F = xz′ + y` and input `100`, `z′ = 1`, `xz′ = 1`, and `F = 1`. Reading rows `000` through `111` gives `00111011`. Check the role of `z` by comparing rows `100` and `101`.
- To implement `x′y` with only NAND, use `t = NAND(x,x)`, `u = NAND(t,y)`, and `F = NAND(u,u)`. At `xy = 01`, these wires give `t = 1`, `u = 0`, and `F = 1`. The other three rows give zero. For a nested simplification, `(x+yz)′ = x′(y′+z′)`. The row `xy = 01` refutes the claim that `(x+y)′` equals `x′+y′`.

![Repeated substitution evaluates F = xz′ + y on every row of a truth table.](../media/unit-17/expression-to-truth-table.gif "Evaluate complement and AND before combining with OR on each row.")

![An inverter and two NAND operations implement the expression x′y.](../media/unit-17/nand-only-x-not-y.gif "Read each intermediate signal and verify the final output against all four input rows.")

### Trace carries and selection outputs

- For `1011 + 0110`, bit 0 gives sum `1` and carry `0`. Bits 1–3 each give sum `0` and carry `1`. Include the final carry to obtain `10001₂`. For decoder input `xy = 01`, `x′y = 1` and the enabled line is `Y1`. A MUX with select `01` instead forwards the data value at `I1`.

![Four full adders trace the carry from the least significant bit while adding 1011 and 0110.](../media/unit-17/ripple-carry-1011-plus-0110.gif "Record carry in and carry out at each bit and include the final carry.")

![The code 01 activates a decoder output and separately selects one multiplexer input.](../media/unit-17/decoder-versus-multiplexer.gif "Follow the direction of selection in each circuit and use the labeled pin order.")

### Follow a clocked state change

- With `J = K = 1` and initial `Q = 0`, two active edges give `Q = 1` and then `Q = 0`. At three rising edges with D samples `1, 1, 0`, the stored outputs just after the edges are `1, 1, 0`. A D pulse wholly between the edges leaves Q at the previous sample. Four D stages can capture `1010` in parallel when the input is stable around their shared active edge.

![A JK flip-flop with J and K high toggles at the illustrated active clock edges.](../media/unit-17/jk-flip-flop-toggle.gif "Record the prior state and update Q only when the specified clock edge occurs.")

![A D latch and a D flip-flop respond differently to the same D and clock signals.](../media/unit-17/d-flip-flop-versus-latch.gif "Track the transparent interval of the latch and the sampling edges of the flip-flop.")

## Common Mistakes

### Read the operator and the pin order

- Check row `11` to distinguish inclusive OR from XOR. Apply an output bubble to the whole gate expression. When distributing a complement across a group, switch the operator along with the individual complements.
- Distinguish a decoder enable from a MUX data value. State the select bit order and the shifter's fill rule. Trace addition from the least significant bit and read the carry before the sum in a full-width result.

![A logic checklist focuses on operators, pin order, and timing rules.](../media/unit-17/boolean-logic-checklist.png "Write the operator or timing rule beside each step of the trace.")

### Read state using the correct timing rule

- Use the present `Q(t)` for hold and toggle rows. Distinguish the active-high NOR SR pair `11` from the JK toggle rule. For a latch, mark the active level. For an edge-triggered register, record each sample at the specified edge.
