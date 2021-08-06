# Casio fx-4000p

[fx-4000p page in MoHPC](https://www.hpmuseum.org/forum/thread-5278.html)

[fx-4000p Manual](http://www.usersmanualguide.com/manuals/casio/FX-4000P.pdf)

## Setup

~~~~
Shift ? -> Alpha A :    Input first  number
Shift ? -> Alpha B :    Input second number

Alpha A         First equation
X^2
+
Alpha A
-
ln
Alpha B

Shift Triangle  Separator

ln              Second equation
Alpha B
X^2

EXE             Execute
~~~~

Setup is 29 keystrokes.

## Execute

~~~~
3 . 1 2 EXE
2 . 5 6 EXE
  Show first answer
EXE
  Show second answer
EXE (loop)
~~~~

Execution requires four keystrokes per number pair, plus the keystrokes needed to enter the numbers.  Unfortunately, the previous variable values are not shown and can not be retained: you must enter all of the numbers.

Execution requires 147 keystrokes.

Total is 176 keystrokes.

## Comments

I think this is the first calculator that includes an input line buffer, no doubt inspired by Casio's (and Sharp's) previous BASIC pocket computers.  You enter a mathematical expression into the buffer, edit it, then hit EXE- "execute" to evaluate it.  Formula were entered in FORTRAN notation instead of RPN or Algebraic, just like a real computer.  In fact, the input buffer holds a one-line program which can be composed of multiple statements and expressions- it's a pocket sized REPL.

This was my go-to calculator in college and was widely available since Radio Shack sold it as the EC-4020.

## Things I like

Elegant design IMHO (as are most calculators from the mid 80s), very clean keyboard, metal plate and back.  Has real power switch and knob for contrast.

Program is a line instead of vertical listing (as in the HP and TI classics).  This is more natural for a one line horizontal alphanumeric display.

The (un-shifted) ANS key is an effective way to insert the previous result into the next expression.  This became the standard for future Casio calculators.

The 10 separate program memories were simple and effective, especially vs. previous HP and TI calculators where all programs shared the same memory.

Can display alphanumeric prompts, like HP-41C:
* "Enter value":?->A

## Things I don't like

There is no easy way to allow the user to keep current variable's value when requesting input.  The HP and TI classics could do this with their R/S key.  This was fixed in various ways in future Casios.  The fx-4500p switched to automatic prompting.  The fx-5800p allowed you to offer to keep the current value with this syntax:

* "Change value"?A

Line buffer can hold a running program, and you can hit left arrow to "replay" it (re-edit it) after the program completes.  But if you must hit AC to break an infinite loop, the line is lost.  (Remember that this calculator does not have multi-line "replay" buffer).  

There is no way to transfer a short program from the line buffer into program memory.

There is no insert mode, INS inserts a space.  There is no backspace, DEL only deletes.  Later models fix this.

There are only 10 labels per program, 0 - 9.  Variables are single letters only.

It supports subroutines (call separate programs with Prog statement), but there is no Return statement.  Return occurs only when you hit the end of a program.

Base-n is a mode, so hexadecimal is not first class (so for example, there is no hexadecimal floating point).

Sexagesimal degree symbol is required at the end of numbers, not just between them.  Why?

Lack of any external ports prevented fx-4000p from becoming one of the great calculators, like fx-602p or HP-41c.
