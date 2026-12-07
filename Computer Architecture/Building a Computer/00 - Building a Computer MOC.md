---
tags:
- cs/architecture
- cs/digital-logic
- moc
aliases:
- Building a Computer Index
- Digital Logic MOC
- Chapter 7
source: 'Sedgewick & Wayne, Computer Science: An Interdisciplinary Approach, Ch. 7, p. 984'
course: CS301
module: 10
---

# Building a Computing Device (Ch. 7)

Part of [[00 - Computer Architecture MOC]].

> [!abstract] Big Picture
> Chapter 7 goes from bits to a working CPU. **Boolean logic** describes functions on 0s and 1s. **Gates** compute those functions with switches. **Combinational circuits** (adders, multiplexers, the ALU) compute outputs from their current inputs alone. **Sequential circuits** (flip-flops, registers, memory) use feedback to *remember*. A **clock** and a **control circuit** run the fetch–increment–execute cycle from [[Computer Architecture & Encoding|Mod 8]] and [[00 - TOY Machine MOC|Mod 9]] in hardware.

> [!ai] About these notes
> AI drafted these notes from standard digital-logic knowledge and Princeton's COS 126 lecture slides for this book. They were **not** checked against the book's text, because Bookshelf pages wouldn't load. The section start pages come from the book's table of contents. Each note has **In My Words** and **Test Yourself** for you to fill in. Change `status: ai-draft` to `status: mine` once you've rewritten a note.

## Concept Map

### 7.1 Boolean Logic (p. 985)
- [[Boolean Logic and Truth Tables|Boolean functions, truth tables & Boolean algebra]]
- [[Sum-of-Products and the Circuit Design Recipe|Sum-of-products: turning any truth table into a circuit]]

### 7.2 Basic Circuit Model (p. 1001)
- [[Circuit Model - Wires, Switches, and Gates|Wires, switches, and building gates from switches]]

### 7.3 Combinational Circuits (p. 1011)
- [[Decoders, Demultiplexers, and Multiplexers|Decoders, demuxes & muxes: selecting and routing bits]]
- [[Adders and the ALU|Half/full adders, ripple-carry adders, buses & the ALU]]

### 7.4 Sequential Circuits (p. 1047)
- [[Flip-Flops and Feedback|Feedback, the SR flip-flop & clocked flip-flops]]
- [[Registers, Memory, and the Clock|Registers, memory (RAM) & the clock]]

### 7.5 Digital Devices (p. 1068)
- [[Building the CPU - Datapath and Control|Program counter, datapath, control & fetch–increment–execute]]

## Layers of Abstraction (bottom → top)
```text
switch → gate → combinational circuit → sequential circuit → CPU → machine language (Mod 9) → Java
```

## Core Principles
1. **AND, OR, and NOT can build any Boolean function.** [[Sum-of-Products and the Circuit Design Recipe|Sum-of-products]] proves it.
2. **Combinational = no memory.** Outputs depend only on the current inputs.
3. **Sequential = feedback = memory.** Wiring an output back into an input lets a circuit hold a bit.
4. **The clock sets the pace.** Each tick moves the CPU one step through fetch → increment → execute.

## Builds On / Leads To
- Builds on: [[Computer Architecture & Encoding]] (bits, hex, TOY parts), [[00 - TOY Machine MOC]] (what the CPU must do), [[DFA, NFA, and Turing Machines]] (a sequential circuit is a finite-state machine).
- Leads to (guess, update when confirmed): computer organization/architecture courses, hardware description languages (Verilog/VHDL).
