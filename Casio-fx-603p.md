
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
