
[FX-603p on Wikipedia](https://en.wikipedia.org/wiki/Casio_FX-603P)

## Setup

~~~~
Mode Wrt

P0

LBL 1

MR 0 1
HLT
Min 0 1

MR 0 2
HLT
Min 0 2

MR 0 1
Shift X^2
+
MR 0 1
-
MR 0 2
ln
=
HLT

MR 0 2
Shift X^2
ln
HLT

GOTO 1

Mode Run

P0
~~~~

Setup requires 47 keystrokes.

## Execution

~~~~
3.12
EXE
2.56
EXE
 Shows 11.91
EXE
 Shows 1.88
EXE
~~~~

Execution requires 4 keystrokes, plus the keystrokes for the numbers.  Only changed numbers have to be entered.

Executions requires 105 keystokes.

Total keystrokes is 152

## Comments

Fx-601p, Fx-602p and Fx-603p where popular programmable calculators in Japan.  They hold similar status as the HP-41c in the US, and are equally as expensive on the used market.  Like the HP-41c, these calculators support alphanumeric characters and have a port for expansion.

These calculators are like the TI-59, in that they were algebraic not RPN.  They are different from the fx-4000p and on-wards, in that there is no input buffer (they use algebraic, not FORTRAN entry).

Program editing is interesting on these calculators: there are no line numbers.  Instead, keys have mnemonic labels that show up on the display, which scrolls horizontally as the program is entered.  In this way, they are similar to the fx-4000p.  Also similar to the fx-4000p, programs each exist in their own memories, labeled P0 - P9.
