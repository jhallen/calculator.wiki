
[FX-603p on Wikipedia](https://en.wikipedia.org/wiki/Casio_FX-603P)

[fx-603p Manual](https://www.manualslib.com/manual/776976/Casio-Fx-603p.html)

# User push solution

User enters A and hits P0 or enters B and hits P1.  Each time the calculator shows the X and Y results on the display, then returns with A*2 on the display.  You also ca hit P4 to halve B.

## Setup

~~~~
Mode PCL 2ndF MAC   Erase memories

Mode Wrt P0    Enter A
Min EXP          Save A (in F)
GSB P2           Call P2

Mode Wrt P1    Enter B
Min 0 2          Save B
GSB P2           Call P2

Mode Wrt P4    Halve B
MR 0 2
/
2
=
GSB P1

Mode Wrt P2    Equations
MR EXP         Calculate X
+
Shift X^2
-
MR 0 2
LN
=
Shift Pause    Show X result
MR 0 2         Calculate Y
Shift X^2
LN
Shift Pause    Show Y result
MR EXP         Leave A * 2
*
2
=

Mode RUN
~~~~
61 keystrokes for setup.

Tricks / Notes: normally you have to supply two digits for memories (after MR and MIN), but you can hit EXP key for quick access to register "F".

## Execution

~~~~
2 . 5 6 P1 3 . 1 2 P0     3.12 2.56
P4                        3.12 1.28
P4                        3.12  .64
P0                        6.24  .64
P0                       12.48  .64
P4 P0                    24.96  .32
P4                       24.96  .16
1 . 3 2 P1               24.96 1.32
1 8 . 5 9 P0             18.59 1.32
1 7 . 6 3 P0             17.63 1.32
2 . 6 4 P1               17.63 2.64
5 . 2 8 P1               17.63 5.28
~~~~
44 keystrokes for execution

105 total keystrokes.

# Prompting solution

Calculator prompts for A and B (showing previous values).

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
