---
tags:
- cs/digital-logic
- cs/architecture
- sequential-circuits
- memory
aliases:
- Register
- RAM
- Main Memory
- Clock
- Memory Bank
status: ai-draft
source: Sedgewick & Wayne §7.4 (starts p. 1047)
course: CS301
module: 10
---

# Registers, Memory, and the Clock

Part of [[00 - Building a Computer MOC]] | Builds on: [[Flip-Flops and Feedback]], [[Decoders, Demultiplexers, and Multiplexers]] | Next: [[Building the CPU - Datapath and Control]].

## 1. Register
A **register** stores one word:
- $n$ clocked flip-flops side by side, one per bit, so 16 for a TOY word.
- All $n$ share one **write-enable** line. When it's on, the whole word loads from the input bus at once.
- The outputs are always readable.

TOY's registers: `R[0]`–`R[F]` (16 × 16 bits), plus the **PC** (8 bits) and **IR** (16 bits). `R[0]` is hardwired to `0000`. See [[Computer Architecture & Encoding]].

## 2. Main Memory (RAM)
Memory is an array of registers plus addressing logic:

| Operation | Circuit |
| :--- | :--- |
| **Pick a word** | A [[Decoders, Demultiplexers, and Multiplexers|decoder]] turns the 8-bit address into 256 one-hot select lines |
| **Write** | The selected line ANDs with *write-enable*, so only that word loads the input bus |
| **Read** | A 256-way **multiplexer** (or select lines feeding OR gates) puts the selected word on the output bus |

TOY: 256 words × 16 bits. Addresses `00`–`FF`, with `FF` used for memory-mapped I/O ([[TOY Functions and Standard I-O]]).

> [!info] Industry knowledge
> - **SRAM** (caches, register files) stores bits in flip-flop-like cells: fast, large, and expensive.
> - **DRAM** (main memory) stores each bit as charge on a tiny capacitor: dense and cheap, but it must be **refreshed** constantly.
> - This speed/size trade-off is why computers have a **memory hierarchy**: registers → cache → RAM → disk.

## 3. The Clock
- A **clock** is an oscillator, like the [[Flip-Flops and Feedback|buzzer]], that alternates on/off at a steady rate.
- Each tick is a moment when registers may load new values. Between ticks, the combinational logic has time to settle.
- **Clock speed** (e.g., 3 GHz = 3 billion ticks/sec) is limited by the slowest path of gates between registers (the *critical path*). *(Industry knowledge.)*

---

## In My Words
<!-- TJ: Explain how a decoder + registers + a mux together make memory. -->

## Test Yourself
- How many flip-flops are in TOY's main memory? ::
- What does the write-enable line do in a register? ::
- Why can't the clock tick faster than the slowest gate path? ::
- Why is `R[0]` cheaper to build than the other registers? ::

## Where This Shows Up Later (guess)
Computer organization (memory hierarchy, caches), operating systems (virtual memory), performance engineering.
