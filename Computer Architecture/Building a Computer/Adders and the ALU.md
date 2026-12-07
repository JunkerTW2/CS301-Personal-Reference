---
tags:
- cs/digital-logic
- cs/architecture
- combinational-circuits
aliases:
- Adder
- Half Adder
- Full Adder
- Ripple-Carry Adder
- ALU
- Arithmetic Logic Unit
- Bus
status: ai-draft
source: Sedgewick & Wayne §7.3 (starts p. 1011)
course: CS301
module: 10
---

# Adders and the ALU

Part of [[00 - Building a Computer MOC]] | Builds on: [[Boolean Logic and Truth Tables]], [[Decoders, Demultiplexers, and Multiplexers]] | Used by: [[Building the CPU - Datapath and Control]].

## 1. Adding One Column
Adding binary numbers by hand works like decimal: add the column, write the sum bit, carry to the next column.

**Half adder** (2 inputs, no carry-in):
- `sum = x ⊕ y`
- `carry = xy`

**Full adder** (2 inputs + carry-in `c`):
- `sum = x ⊕ y ⊕ c`, which is [[Boolean Logic and Truth Tables|odd parity]]
- `carryOut = MAJ(x, y, c) = xy + yc + xc`, which is **majority**

| x | y | c | carryOut | sum |
|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 |
*(4 of 8 rows shown. Fill in the rest yourself as practice.)*

## 2. Ripple-Carry Adder (n bits)
Chain $n$ full adders. Each one's carry-out feeds the next one's carry-in, starting from the least-significant bit with carry-in 0.

```text
 x3 y3      x2 y2      x1 y1      x0 y0
  │  │       │  │       │  │       │  │
 [FA]◄─c3──[FA]◄─c2──[FA]◄─c1──[FA]◄─ 0
  │          │          │          │
  s3         s2         s1         s0
```

- **Simple and small**, but **slow**: the top bit can't finish until the carry ripples through every stage, so the delay grows with $n$.
- *(Industry knowledge)* Real CPUs use **carry-lookahead** or similar adders that compute carries in parallel. That costs more gates but takes about $\log n$ time.
- **Subtraction** is free with two's complement: `x − y = x + y' + 1`. Invert `y` and set the first carry-in to 1. See [[Computer Architecture & Encoding]].

## 3. Bus
A **bus** is a group of wires carrying a multi-bit value together, such as 16 wires for one TOY word. Circuits are drawn as boxes connected by buses so that 16-bit diagrams stay readable.

## 4. ALU (Arithmetic Logic Unit)
The ALU computes the CPU's arithmetic and logic operations:
1. Feed the two operands (16-bit buses) into **every** operation circuit at once: adder/subtractor, bitwise AND, bitwise XOR, shifter.
2. All of them compute in parallel.
3. A [[Decoders, Demultiplexers, and Multiplexers|multiplexer]] driven by **opcode bits** picks which result leaves the ALU.

> [!info] Connection to TOY
> TOY opcodes `1`–`6` (add, subtract, AND, XOR, shift left, shift right) are exactly the ALU's menu. See [[TOY Instruction Set Reference]].

---

## In My Words
<!-- TJ: Explain why the carry of a full adder is the majority function. -->

## Test Yourself
- Finish the full-adder truth table (the 4 missing rows). ::
- Why is a ripple-carry adder slow for 64-bit numbers? ::
- How does the ALU decide which operation's result to output? ::
- How do you subtract using only an adder? ::

## Where This Shows Up Later (guess)
CPU design (critical paths, carry-lookahead), integer overflow bugs, hardware design courses.
