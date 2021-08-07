
[FX-603p on Wikipedia](https://en.wikipedia.org/wiki/Casio_FX-603P)

[fx-603p Manual](https://www.manualslib.com/manual/776976/Casio-Fx-603p.html)

## Setup

~~~~
Mode Wrt    Write mode

P0          Write to program P0

LBL 1       Label for loop

MR 0 1      Enter first number
HLT
Min 0 1

MR 0 2      Enter second number
HLT
Min 0 2

MR 0 1      First equation
Shift X^2
+
MR 0 1
-
MR 0 2
ln
=
HLT

MR 0 2      Second equation
Shift X^2
ln
HLT

GOTO 1      Loop

Mode Run    Exit program mode

P0          Execute P0
~~~~

Setup requires 47 keystrokes.

## Execution

~~~~
3 . 1 2 EXE
2 . 5 6 EXE
 Shows 11.91 (first answer)
EXE
 Shows 1.88 (second answer)
EXE (loops)
~~~~

Execution requires 4 keystrokes, plus the keystrokes for the numbers.  Only changed numbers have to be entered.

Executions requires 105 keystokes.

Total keystrokes is 152

## Comments

Fx-601p, Fx-602p and Fx-603p where popular programmable calculators in Japan.  They hold similar status as the HP-41c in the US, and are equally as expensive on the used market.  Like the HP-41c, these calculators support alphanumeric characters and have a port for expansion.

These calculators are like the TI-59, in that they were algebraic not RPN.  They are different from the fx-4000p and onward, in that there is no input buffer (they use algebraic, not FORTRAN entry).

Program editing is interesting on these calculators: there are no line numbers.  Instead, keystrokes generate mnemonic labels that show up on the display, which scrolls horizontally as the program is entered.  In this way, they are similar to the fx-4000p.  Also similar to the fx-4000p, programs each exist in their own memories, labeled P0 - P9.
