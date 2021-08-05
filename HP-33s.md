[HP-33s Wikipedia Entry](https://en.wikipedia.org/wiki/HP_33s)

## Setup (algebraic mode)

~~~~
Lshift GTO . .    To program top

Lshift PRGM       Enter programming mode

Lshift LBL A      Enter label for program

Lshift INPUT A    Prompt for first number

Lshift INPUT B    Prompt for second number

RCL A             First formula
X^2
+
RCL A
-
RCL B
LN
ENTER
R/S

RCL B             Second formula
^2
LN
R/S

Lshift GTO A      Loop

Lshift PRGM       Exit programming mode

XEQ A             Run program
~~~~

Algebraic mode setup requires 39 keystrokes.

## Setup (RPN mode)

~~~~
Lshift GTO . .    To program top

Lshift PRGM       Enter programming mode

Lshift LBL A      Enter label for program


Lshift INPUT A    Prompt for first number

Lshift INPUT B    Prompt for second number

RCL A             First formula
X^2
RCL A
+
RCL B
-
LN
R/S

RCL B             Second formula
^2
LN
R/S

Lshift GTO A      Loop

Lshift PRGM       Exit programming mode

XEQ A             Run program
~~~~

Setup requires 38 keystrokes.

## Execution

~~~~
3 . 1 2
R/S
2 . 5 6
R/S
  -> Shows first answer
R/S
  -> Shows second answer
R/S
~~~~

Execution requires 4 keystrokes per row, plus the keystrokes for the numbers. Only numbers which have changes have to be entered.

Execution requires 105 keystrokes.

Total of 144 keystrokes for algebraic mode.
Total of 143 keystrokes for RPN mode.

## Comments

This calculator has multi-personality disorder: it has algebraic, RPN and FORTRAN modes.
