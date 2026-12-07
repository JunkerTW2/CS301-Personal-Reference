---
tags:
- cs/architecture
- cs/toy-machine
- cpu
aliases:
- CPU
- Datapath
- Control Circuit
- Program Counter
- Counter
- TOY-8
- TinyTOY
status: ai-draft
source: Sedgewick & Wayne §7.5 (starts p. 1068)
course: CS301
module: 10
---

# Building the CPU: Datapath and Control

Part of [[00 - Building a Computer MOC]] | Builds on: every other Mod 10 note | Software view: [[00 - TOY Machine MOC]], [[Implementing TOY in Java]].

> [!abstract] Big Picture
> A CPU = **datapath** (the parts that hold and transform data) + **control** (the circuit that tells those parts what to do at each clock tick). Princeton's slides build a small TOY variant ("TinyTOY"/TOY-8, see [[TOY Virtual Machine Concepts]]) entirely from the circuits in this chapter. *(Confirm which machine §7.5 builds.)*

## 1. Components
| Part | Built from | Role |
| :--- | :--- | :--- |
| **Memory** | [[Registers, Memory, and the Clock|registers + decoder + mux]] | Holds program and data |
| **Registers** | clocked flip-flops | Fast operands |
| **PC** | register + incrementer + mux | Address of the next instruction |
| **IR** | register | The instruction being executed |
| **ALU** | [[Adders and the ALU|adder, AND, XOR, shifter + mux]] | Does the computation |
| **Muxes** | [[Decoders, Demultiplexers, and Multiplexers]] | Choose which value flows where |
| **Control** | combinational logic | Turns opcode + clock phase into control signals |
| **Clock** | oscillator | Sets the pace |

## 2. Program Counter = Counter + Mux
- **Counter:** a register whose input is its own output + 1 (an adder with one input fixed at 1). Each enabled tick adds one.
- **PC:** a counter plus a 2-way [[Decoders, Demultiplexers, and Multiplexers|mux]] in front, choosing `PC + 1` (normal) or a **jump address** (branch, jump). This is how `C`/`D`/`E`/`F` opcodes change control flow in hardware.

## 3. Fetch–Increment–Execute in Hardware
Each step is a clock phase, and the control circuit sets the control lines for it:
1. **Fetch:** memory address ← `PC`, then `IR` ← memory output.
2. **Increment:** `PC` ← `PC + 1`.
3. **Execute:** decode the opcode in `IR` and set the mux selects and write-enables. For `ADD` (`1dst`): registers `s` and `t` go to the ALU, the ALU is set to *add*, and `R[d]` loads the result.

```text
         ┌──────── control (opcode + clock phase) ────────┐
         ▼                ▼                ▼               ▼
 PC ──► Memory ──► IR ──► Registers ──► ALU ──► (mux) ──► Registers / Memory
  ▲                                                         │
  └───────────── mux: PC+1 or jump address ◄────────────────┘
```

## 4. Data Lines vs. Control Lines
- **Data lines (buses)** carry the values: words, addresses.
- **Control lines** are single bits that say *what to do now*: mux selects, write-enables, ALU op.
- The control circuit is just combinational logic: input = opcode bits + current phase, output = control lines. It can be designed with the [[Sum-of-Products and the Circuit Design Recipe|SOP recipe]].

> [!info] Industry knowledge
> Real CPUs keep this structure but **pipeline** it: fetch the next instruction while executing the current one. They add caches, many more registers, and branch prediction. Same core cycle, much faster.

---

## In My Words
<!-- TJ: Walk through what happens on each clock phase for one ADD instruction. -->

## Test Yourself
- What two inputs does the PC's mux choose between, and which instructions use the second? ::
- What's the difference between a data line and a control line? ::
- What does the control circuit take as input, and what does it output? ::
- Trace `1234` (R[2] ← R[3] + R[4]) through fetch, increment, execute. ::

## Where This Shows Up Later (guess)
Computer organization/architecture (pipelining, hazards), compilers (instruction selection), emulators and virtual machines.
