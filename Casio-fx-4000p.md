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
2 . 5 6 EXE  Shows first X
EXE          Shows first Y
EXE          Repeat

Alpha A EXE
1 . 2 8 EXE  Shows second X
EXE          Shows second Y
EXE          Repeat

Alpha A EXE
. 6 4 EXE
EXE
EXE

6 . 2 4 EXE
Alpha B EXE
EXE
EXE

Alpha A * 2 EXE   12.48
Alpha B EXE
EXE
EXE

Alpha A * 2 EXE   24.96
. 3 2 EXE
EXE
EXE

Alpha A EXE
. 1 6 EXE
EXE
EXE

Alpha A EXE
1 . 3 2 EXE
EXE
EXE

1 8 . 5 9 EXE
Alpha B EXE
EXE
EXE

1 7 . 6 3 EXE
Alpha B EXE
EXE
EXE

Alpha A EXE
2 . 6 4 ExE
EXE
EXE

Alpha A EXE
5 . 2 8 EXE
EXE
EXE

~~~~

Execution requires 123 keystrokes.

It does not offer to keep the previous value, but you can enter an expression.

Total is 152 keystrokes.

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

it has no complex number support.

Sexagesimal degree symbol is required at the end of numbers, not just between them.  Why?

Lack of any external ports prevented fx-4000p from becoming one of the great calculators, like fx-602p or HP-41c.
