---
tags:
- cs/digital-logic
- cs/architecture
- sequential-circuits
aliases:
- Flip-Flop
- SR Flip-Flop
- SR Latch
- Clocked Flip-Flop
- Sequential Circuit
status: ai-draft
source: Sedgewick & Wayne §7.4 (starts p. 1047)
course: CS301
module: 10
---

# Flip-Flops and Feedback

Part of [[00 - Building a Computer MOC]] | Builds on: [[Circuit Model - Wires, Switches, and Gates]] | Next: [[Registers, Memory, and the Clock]].

## 1. Combinational vs. Sequential
| | Combinational | Sequential |
| :--- | :--- | :--- |
| Output depends on | current inputs only | current inputs **and stored state** |
| Wiring | no loops | **feedback loops** (an output wired back into an input) |
| Examples | [[Adders and the ALU|adder, ALU]], [[Decoders, Demultiplexers, and Multiplexers|mux]] | flip-flop, register, memory, counter |
| Theory match | a Boolean function | a **finite-state machine** ([[DFA, NFA, and Turing Machines]]) |

## 2. Feedback Can Oscillate or Remember
- **Buzzer (oscillator):** a NOT gate whose output feeds its own input. It can never settle, so it flips forever. This is the seed of a **clock**.
- **Memory:** two gates feeding each other *can* settle into either of two stable states. That is one stored bit.

## 3. SR Flip-Flop (Set–Reset)
Two **cross-coupled NOR gates**: each gate's output feeds one input of the other.

```text
R ──►[NOR]──┬──► Q
      ▲     │
      └──┐ ┌┘
         ╳          (cross-coupled)
      ┌──┘ └┐
      ▼     │
S ──►[NOR]──┴──► Q'
```

| S | R | Q (next) | Meaning |
|:-:|:-:|:-:|:--|
| 0 | 0 | Q | **Hold**: remember the current bit |
| 1 | 0 | 1 | **Set** |
| 0 | 1 | 0 | **Reset** |
| 1 | 1 | — | ⚠️ Not allowed (both outputs 0. Result unpredictable on release.) |

## 4. Clocked (Gated) Flip-Flop
Problem: an SR flip-flop changes the moment S or R changes. CPUs need every bit to update **at the same moment**.

Fix: AND the inputs with a **clock / write-enable** signal:
- `S = data · enable`, `R = data' · enable`
- When enable = 0, the flip-flop holds. When enable = 1, it copies `data`.
- This "store `data` when told to" device is commonly called a **D flip-flop** or **D latch**. *(Industry name. The book may label it differently.)*

---

## In My Words
<!-- TJ: Why does feedback create memory? Use the SR flip-flop as your example. -->

## Test Yourself
- What happens to Q if S = 1, R = 0, then S returns to 0? ::
- Why is S = R = 1 forbidden? ::
- What does adding a clock/enable input fix? ::
- How is a sequential circuit like a DFA? ::

## Where This Shows Up Later (guess)
Registers and caches in CPUs, SRAM cells (cross-coupled inverters), timing and race conditions in hardware design.
