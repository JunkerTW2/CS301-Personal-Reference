---
tags:
- cs/digital-logic
- math/boolean-algebra
aliases:
- Boolean Algebra
- Truth Table
- De Morgan's Laws
- Logic Gates
status: ai-draft
source: Sedgewick & Wayne §7.1 (starts p. 985)
course: CS301
module: 10
---

# Boolean Logic and Truth Tables

Part of [[00 - Building a Computer MOC]] | Next: [[Sum-of-Products and the Circuit Design Recipe]].

## 1. Boolean Functions
A **Boolean function** takes bits (0 or 1) as input and returns one bit. The inputs have only finitely many combinations, so you can describe the whole function by listing every one of them in a **truth table**.

- $n$ inputs → $2^n$ rows.
- Each row's output is 0 or 1 → $2^{2^n}$ different functions of $n$ inputs. For $n = 2$ that's **16**.

| x | y | AND `xy` | OR `x+y` | XOR `x⊕y` | NAND `(xy)'` | NOR `(x+y)'` |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 |

**Notation:** `x'` = NOT x, `xy` = x AND y, `x + y` = x OR y. Java: `!x`, `x & y`, `x | y`, `x ^ y`. These are the same bitwise operators as TOY opcodes `3` (AND) and `4` (XOR) in [[TOY Instruction Set Reference]].

> [!example] Three-input functions you'll reuse
> - **Majority** `MAJ(x,y,z)`: 1 when at least two inputs are 1. → the **carry** bit of a full adder ([[Adders and the ALU]]).
> - **Odd parity** `ODD(x,y,z) = x⊕y⊕z`: 1 when an odd number of inputs are 1. → the **sum** bit of a full adder.

---

## 2. Boolean Algebra (Laws)
These laws let you simplify expressions, and a simpler expression means fewer gates.

| Law | AND form | OR form |
| :--- | :--- | :--- |
| Identity | `x·1 = x` | `x + 0 = x` |
| Annihilator | `x·0 = 0` | `x + 1 = 1` |
| Idempotent | `x·x = x` | `x + x = x` |
| Complement | `x·x' = 0` | `x + x' = 1` |
| Commutative | `xy = yx` | `x + y = y + x` |
| Associative | `x(yz) = (xy)z` | `x + (y + z) = (x + y) + z` |
| Distributive | `x(y + z) = xy + xz` | `x + yz = (x + y)(x + z)` ⚠️ fails for ordinary numbers |
| **De Morgan** | `(xy)' = x' + y'` | `(x + y)' = x'y'` |

> [!tip] Proving an identity
> Compare truth tables. If both sides match on every row, the identity holds. That's a **proof by exhaustion**, and it works because the input space is finite.

> [!info] Universal gates
> NAND alone can build NOT (`(xx)' = x'`), AND, and OR, so it can build *every* Boolean function. The same is true of NOR. *(Standard result. Check whether the book states it.)*

---

## In My Words
<!-- TJ: 2–4 sentences. What is a truth table, and why does a finite input space make it enough to define a function? -->

## Test Yourself
<!-- Try first, then check against §7.1. Write your answer after the `::`. -->
- How many different Boolean functions of 3 inputs exist? ::
- Use a truth table to show `(x + y)' = x'y'`. ::
- In which row does XOR differ from OR? ::
- Build OR using only NAND gates. ::

## Where This Shows Up Later (guess)
`if` conditions and bit masks in everyday code, SAT solvers, discrete math, digital design courses.
