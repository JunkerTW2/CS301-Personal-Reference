---
tags:
- cs/digital-logic
- cs/architecture
- combinational-circuits
aliases:
- Decoder
- Demultiplexer
- Demux
- Multiplexer
- MUX
status: ai-draft
source: Sedgewick & Wayne §7.3 (starts p. 1011)
course: CS301
module: 10
---

# Decoders, Demultiplexers, and Multiplexers

Part of [[00 - Building a Computer MOC]] | Builds on: [[Sum-of-Products and the Circuit Design Recipe]] | Used by: [[Registers, Memory, and the Clock]], [[Building the CPU - Datapath and Control]].

> [!abstract] One-line summary
> **Decoder:** turn an address into "which one?" · **Demux:** send one signal to the chosen place · **Mux:** pick the chosen signal from many places.

## 1. Decoder (n → 2ⁿ, "one-hot")
- **Inputs:** an $n$-bit number (address). **Outputs:** $2^n$ wires.
- Exactly **one** output is on: the one whose index equals the input. This is called **one-hot** output.
- **Built from:** one AND gate per output, each matching one input pattern. For example, output 2 of a 2-bit decoder is `x₁ x₀'`.

| x₁ | x₀ | out₀ | out₁ | out₂ | out₃ |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

**Use:** selecting which memory word or register to read or write. In TOY, the 8-bit address picks one of 256 words.

## 2. Demultiplexer (1 → 2ⁿ)
- A decoder whose AND gates also take a **data input**. The data bit appears on the selected output, and all the others stay 0.
- **Use:** routing a write signal to exactly one register or memory word.

## 3. Multiplexer (2ⁿ → 1)
- **Inputs:** $2^n$ data wires + $n$ **select** wires. **Output:** the selected data wire's value.
- **Built from:** a decoder on the select bits, AND each decoder output with its data input, then OR everything together.
- A 2-way MUX: `out = s'·a + s·b`. When `s = 0` it outputs `a`, and when `s = 1` it outputs `b`.
- **Bus version:** to choose between two 16-bit values, use 16 copies of a 2-way MUX sharing one select line.

> [!tip] Software analogy
> A MUX is hardware's `switch`/array index: `out = inputs[select]`. A decoder is like turning an index into a boolean array with a single `true`.

## 4. Where Muxes Live in the CPU
- Choosing the **next PC**: `PC + 1` or a jump address.
- Choosing which result the [[Adders and the ALU|ALU]] outputs (add vs. AND vs. XOR...).
- Choosing what gets written into a register (ALU result, memory value, or constant).

---

## In My Words
<!-- TJ: Explain the difference between a decoder and a multiplexer in your own words. -->

## Test Yourself
- How many outputs does a 4-bit decoder have, and how many are on at once? ::
- Write the Boolean expression for a 2-way MUX. ::
- How would you build a 4-way MUX from 2-way MUXes? ::
- Why does reading from TOY memory need a decoder *and* a mux? ::

## Where This Shows Up Later (guess)
Memory address decoding, CPU datapaths, FPGA lookup tables (which are essentially muxes).
