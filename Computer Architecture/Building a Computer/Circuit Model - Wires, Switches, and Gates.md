---
tags:
- cs/digital-logic
- cs/architecture
- hardware
aliases:
- Circuit Model
- Controlled Switch
- Transistor
- Building Gates
status: ai-draft
source: Sedgewick & Wayne §7.2 (starts p. 1001)
course: CS301
module: 10
---

# Circuit Model: Wires, Switches, and Gates

Part of [[00 - Building a Computer MOC]] | Builds on: [[Boolean Logic and Truth Tables]] | Next: [[Decoders, Demultiplexers, and Multiplexers]].

## 1. The Abstract Model
The book's model abstracts away the physics, so circuits can be reasoned about like code:
- **Wire:** carries one bit, *on* (1) or *off* (0).
- **Power source:** a wire that is always on.
- **Controlled switch:** has an input, an output, and a **control** wire. The control decides whether the input's value passes through to the output.

> [!warning] Check the book's convention
> Whether a switch *conducts* or *breaks* when its control is on is a convention, and §7.2 picks one. As I recall from Princeton's slides, the control being **on** turns the output **off**. That makes a single switch act as a NOT gate. Confirm on p. 1001+.

## 2. From Switches to Gates
With the "control on → output off" convention:

| Gate | Built from | Why it works |
| :--- | :--- | :--- |
| **NOT** | 1 switch, input = power | Control `x` on → output off, so output = `x'` |
| **NOR** | 2 switches in **series** | Power reaches the output only if *both* controls are off → `(x+y)'` |
| **NAND** | 2 switches in **parallel** | Output is off only if *both* paths are cut → `(xy)'` |
| **OR** | NOR + NOT | `((x+y)')' = x+y` |
| **AND** | NOTs into NOR | De Morgan: `(x'+y')' = xy` |

**Multiway gates:** an AND or OR with many inputs works the same way, with more switches in series or parallel.

## 3. Real-World Mapping (industry knowledge)
- Early switches were **relays** and **vacuum tubes**. Modern ones are **transistors**, billions per chip.
- Modern chips use **CMOS**: each gate pairs transistors that pull the output up to 1 with ones that pull it down to 0. NAND and NOR are the natural CMOS gates, so they're cheaper than AND and OR.
- Gates aren't instant. **Propagation delay** is why long chains of gates (like a [[Adders and the ALU|ripple-carry adder]]) are slow.

---

## In My Words
<!-- TJ: Describe how one switch becomes a NOT gate, then how two become NOR. -->

## Test Yourself
- Draw (in text) how two switches in series make NOR. ::
- Why does the switch convention make NOR/NAND easier to build than OR/AND? ::
- What is propagation delay, and why does it matter for big circuits? ::

## Where This Shows Up Later (guess)
VLSI/CMOS design, computer organization (critical-path timing), hardware security (power/timing side channels).
