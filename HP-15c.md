
[HP-15C Wikipedia page](https://en.wikipedia.org/wiki/HP-15C)

[HP-15C Manual](http://pocketcomputerworld.free.fr/Manuals/HP-15C.pdf)

## Setup

~~~~
g P/R     Enter programming mode

f PRGM    Clear program area

f LBL A   Label for program

RCL 1     Input first number
R/S
STO 1

RCL 2     Input second number
R/S
STO 2

RCL 1     First formula
g x^2
RCL 1
+
RCL 2
g LN
-
R/S

RCL 2     Second formula
g x^2
g LN
R/S

GTO 1     Loop

g P/R     Exit programming mode

f A       Run program
~~~~

Setup required 43 steps.

## Execution

~~~~
3 . 1 2 R/S
2 . 5 6 R/S
  Shows first answer
R/S
  Shows second answer
R/S
  Loops
~~~~

Execution requires 4 keystrokes per row, plus the keystrokes for the numbers.  Only numbers which have changes have to be entered.

Execution requires 105 keystrokes.

Total is 148 keystrokes.

## Comments

This is the first calculator I ever saw that had good built-in complex number support.  It can calculate e^(1+i) and has complex factorial via the gamma function.

Like all good HP calculators, it has the %change operator.
