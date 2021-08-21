[HP-33s Wikipedia Entry](https://en.wikipedia.org/wiki/HP_33s)

## Setup (algebraic mode)

~~~~
Lshift GTO . .    To program top

Lshift PRGM       Enter programming mode

Lshift LBL A      Enter label for program

Lshift INPUT A    Prompt for first number

Lshift INPUT B    Prompt for second number

RCL A             First formula
+
X^2
-
RCL B
LN
ENTER
Rshift PSE

RCL B             Second formula
^2
LN
Rshift PSE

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
Enter
X^2
+
RCL B
LN
-
Rshift PSE

LASTx             Second formula
ENTER
+
Rshift PSE

Lshift GTO A      Loop

Lshift PRGM       Exit programming mode

XEQ A             Run program
~~~~

RPN setup requires 38 keystrokes.

## Execution

~~~~
3 . 1 2 R/S
2 . 5 6 R/S  -> Shows first row answers
~~~~

Execution requires 2 keystrokes per row, plus the keystrokes for the numbers. Only numbers which have changes have to be entered.

You can enter RCL A * 2 in place of 12.48 and 24.96 to save two keystrokes.

Execution requires 79 keystrokes.

Total of 119 keystrokes for algebraic mode.
Total of 118 keystrokes for RPN mode.

## Comments

This calculator has multiple-personality disorder: it has Algebraic, RPN and FORTRAN modes.  You select between Algebraic and RPN mode as a main setup option.  But the calculator has also has user defined equation memory.  You can scroll through your equations, one per line and hit ENTER to evaluate one of them (this assigns the left-side variable to the right-side expression, which can be useful for chaining equations).  You can also Solve equations (numerically for a specified unknown), or integrate them.  This is all very nice, but the equations are entered in FORTRAN format: it's very jarring since this is different from the main algebraic or RPN mode.  This equation list feature really belongs on a Casio calculator...

With the equation list feature, you can not evaluate several equations in one step, so for the benchmark I used a traditional program.  Programming works as it traditionally does on HP calculators: the program is displayed as a vertical listing with one instruction per line.  The calculator has a dedicated INPUT key which prompts with the variable name and current variable value on the two-line display.

Unfortunately, the calculator has no external ports.  Although it has a lot of memory, programs are likely to be small: there are only 26 letter variables, and 26 program labels.

I like that few things are in menus: everything is on keys (though this means there are two shift keys).  There are no built-in constants and only a handful of built-in unit conversions.

Complex number support on this calculator is interesting.  First, it only works in RPN mode.  Second, there is no complex mode.  Instead it has complex operators.  You prefix '+' with 'cplx' to get the complex version of '+'.  On the other hand, it does support e^(1+i).

Like all good HP calculators, it has the %change operator.
