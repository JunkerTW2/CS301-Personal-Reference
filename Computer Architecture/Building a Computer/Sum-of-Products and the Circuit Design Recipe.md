---
tags:
- cs/digital-logic
- circuit-design
aliases:
- Sum of Products
- SOP
- Disjunctive Normal Form
- DNF
status: ai-draft
source: Sedgewick & Wayne §7.1 (p. 985) and §7.3 (p. 1011)
course: CS301
module: 10
---

# Sum-of-Products and the Circuit Design Recipe

Part of [[00 - Building a Computer MOC]] | Builds on: [[Boolean Logic and Truth Tables]].

## 1. The Idea
Any truth table can be written as a formula using only AND, OR, and NOT:
- Each row with output **1** becomes one **AND term** (a "product"). Write a variable plain if it's 1 in that row, and primed (NOT) if it's 0.
- **OR** all those terms together (the "sum").

This is the **sum-of-products** form (**SOP**, also called *disjunctive normal form*). It proves that {AND, OR, NOT} can express *any* Boolean function.

## 2. Worked Example: Majority
| x | y | z | MAJ | term |
|:-:|:-:|:-:|:-:|:--|
| 0 | 1 | 1 | 1 | `x'yz` |
| 1 | 0 | 1 | 1 | `xy'z` |
| 1 | 1 | 0 | 1 | `xyz'` |
| 1 | 1 | 1 | 1 | `xyz` |

*(Rows with output 0 add no term.)*

$$MAJ = x'yz + xy'z + xyz' + xyz$$

Simplified with [[Boolean Logic and Truth Tables|Boolean algebra]]: `MAJ = xy + yz + xz`, which uses fewer gates.

## 3. The Recipe (Combinational Circuit Design)
1. **Specify** the behavior as a truth table.
2. **Write** the sum-of-products expression.
3. *(Optional)* **Simplify** with Boolean algebra.
4. **Build** it: NOT gates where needed, one AND gate per term, and one multiway OR gate that combines them.

```text
inputs ──► [NOTs] ──► [one AND per 1-row] ──► [one big OR] ──► output
```

> [!warning] Cost
> SOP always works but can blow up: a function with many 1-rows needs many AND gates. Real designers minimize first, with Karnaugh maps or software tools. *(Industry practice, not necessarily in this chapter.)*

---

## In My Words
<!-- TJ: Explain the recipe as if teaching a classmate. -->

## Test Yourself
- Write the SOP for XOR from its truth table. ::
- Why does SOP prove that AND, OR, NOT can build every Boolean function? ::
- How many AND terms does the unsimplified SOP for 3-input odd parity have? ::

## Where This Shows Up Later (guess)
Logic minimization in digital design, normal forms in discrete math and SAT solving.
