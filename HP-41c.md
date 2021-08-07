
[Wikipedia page for HP-41c](https://en.wikipedia.org/wiki/HP-41C)

[HP-41c Manual](http://www.decadecounter.com/vta/pdf/HP%2041C%20Operating%20Manual.pdf)

## Setup

~~~~
Shift GTO . .   Find blank memory to use

PRGM            Start recording

Shift LBL 1 1   Enter numeric label

RCL 0 1         Input first number
R/S
STO 0 1

RCL 0 2         Input second number
R/S
STO 0 2

RCL 0 1         First equation
Shift X^2
RCL 0 1
+
RCL 0 2
LN
-
R/S

RCL 0 2          Second equation
Shift X^2
LN
R/S

Shift GTO 1 1    Loop

PRGM             Stop recording

XEQ 1 1          Execute program
~~~~

Setup requires 53 keystrokes.

## Execution

~~~~
3 . 1 2 R/S
2 . 5 6 R/S
  Shows 11.91 (first answer)
R/S
  Shows 1.88 (second answer)
R/S
~~~~

Execution requires 4 keystrokes per row, plus the keystrokes for the numbers.  Only numbers which have changes have to be entered.

Execution requires 105 keystrokes.

Total is 158 keystrokes.

## Comments

HP-41c is the first with alphanumeric capability, but I'm not using any of it for the benchmark.
