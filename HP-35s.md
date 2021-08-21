[HP-35s Wikipedia Entry](https://en.wikipedia.org/wiki/HP_35s)

## Setup (algebraic mode)

~~~~
GTO . .           To program top

Rshift PRGM       Enter programming mode

Rshift LBL A      Enter label for program

Lshift INPUT A    Prompt for first number

Lshift INPUT B    Prompt for second number

Rshift X^2        First formula
RCL A
Right
+
RCL A
-
Rshift LN
RCL B
ENTER

Rshift PSE

Rshift LN        Second formula
Rshift X^2
RCL B
ENTER

Rshift PSE

GTO A ENTER       Loop

Rshift PRGM       Exit programming mode

XEQ A ENTER       Run program
~~~~

Algebraic mode setup requires 47 keystrokes.

## Setup (RPN mode)

~~~~
GTO . .           To program top

Rshift PRGM       Enter programming mode

Rshift LBL A ENTER     Enter label for program

Lshift INPUT A    Prompt for first number

Lshift INPUT B    Prompt for second number

RCL A             First formula
Enter
Rshift X^2
+
RCL B
Rshift LN
-

Rshift PSE

Rshift LASTx      Second formula
Enter
+

Rshift PSE

GTO A ENTER       Loop

Rshift PRGM       Exit programming mode

XEQ A ENTER       Run program
~~~~

RPN setup requires 42 keystrokes.

## Execution

~~~~
3 . 1 2 R/S
2 . 5 6 R/S Shows first row answers
~~~~

Execution requires 2 keystrokes per row, plus the keystrokes for the numbers. Only numbers which have changes have to be entered.

You can type RCL A * 2 instead of 12.48 and 24.96 to save two keystrokes.

Execution requires 79 keystrokes.

Total of 126 keystrokes for algebraic mode.
Total of 121 keystrokes for RPN mode.

## Comments

HP-35s is an upgrade to the HP-33s- certainly it looks more like a traditional HP calculator.

But like the HP-33s, this calculator has multiple-personality disorder: it has Algebraic, RPN and FORTRAN modes.  You select between Algebraic and RPN mode as a main setup option.  But the calculator has also has user defined equation memory.  You can scroll through your equations, one per line and hit ENTER to evaluate one of them (this assigns the left-side variable to the right-side expression, which can be useful for chaining equations).  You can also Solve equations (numerically for a specified unknown), or integrate them.  This is all very nice, but the equations are entered in FORTRAN format: it's very jarring since this is different from the main algebraic or RPN mode.  This equation list feature really belongs on a Casio calculator...

With the equation list feature, you can not evaluate several equations in one step, so for the benchmark I used a traditional program.  Programming works as it traditionally does on HP calculators: the program is displayed as a vertical listing with one instruction per line.  The calculator has a dedicated INPUT command which prompts with the variable name and current variable value on the two-line display.

When HP-33s was in algebraic mode, it saves keystrokes in the program similar to other algebraic programmables, such as the TI-59.  But on the HP-35s, you enter formula parts of your program in FORTRAN mode.  It's very odd- each FORTRAN expression is entered as a single line (the display scrolls to the right), but these are interspersed with keystroke lines.

Unfortunately, the calculator has no external ports.  Although it has a lot of memory, programs are likely to be small: there are only 26 letter variables, and 26 program labels.

I like that few things are in menus: everything is on keys (though this means there are two shift keys).  There are no built-in constants and only a handful of built-in unit conversions.

HP-35s has improved complex number support vs. the HP-33s: there is now an i key that actually works in algebraic mode and no need to prefix each complex operation with cplx.

