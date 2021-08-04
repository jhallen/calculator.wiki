# Casio fx-4000p

[fx-4000p page in MoHPC](https://www.hpmuseum.org/forum/thread-5278.html)

[fx-4000p Manual](http://www.usersmanualguide.com/manuals/casio/FX-4000P.pdf)

## Setup

~~~~
Shift ? -> Alpha A :
Shift ? -> Alpha B :

Alpha A
X^2
+
Alpha A
-
ln
Alpha B
Shift &#9698;
ln
Alpha B
X^2
EXE
~~~~

Setup is 29 keystrokes.

## Execute

~~~~
3 . 1 2
EXE
2 . 5 6
EXE
  Show first answer
EXE
  Show second answer
EXE (loop)
~~~~

Execution requires four keystrokes per number pair, plus the keystrokes needed to enter the numbers.  Unfortunately, the previous variable values are not shown and can not be retained: you must enter all of the numbers.

Execution requires 147 keystrokes.

Total is 176 keystrokes.

## Comments

I think this is the first calculator that includes an input line buffer, no doubt inspired by their previous BASIC pocket computers.  You enter a mathematical expression into the buffer, edit it, then hit EXE- "execute" to evaluate it.  Formula were entered in FORTRAN notation instead of RPN or Algebraic, just like a real computer.  In fact, the input buffer holds a one-line program which can be composed of multiple statements and expressions- it's a pocket sized REPL.

This was my go-to calculator in college and was widely available since Radio Shack sold it as the EC-4020.

## Things I like

Elegant design IMHO (as are most calculators from the mid 80s), very clean keyboard, metal plate and back.  Has real power switch and knob for contrast.

Program is a line instead of vertical listing (as in the HP and TI classics).  This is more natural for a one line horizontal alphanumeric display.

The (un-shifted) ANS key is an effective way to insert the previous result into the next expression.  This became the standard for future Casio calculators.

The 10 separate program memories were simple and effective, especially vs. previous HP and TI calculators where all programs shared the same memory.

Has simple set of programming keys, effective for one-line programs:

* -> Store into variable on right
* ? Input
* : Statement separator
* &#9698; Statement separator, pauses to display previous value
* ISZ, DSZ, Goto and Label for loops
* => For conditionals: skip right side if left side is false.
* Has Int, Frac and Abs functions
* Variables can be accessed as an array

Can display alphanumeric prompts, like HP-41C:
* "Enter value":?->A

## Things I don't like

There is no easy way to allow the user to keep current variable's value when requesting input.  The HP and TI classics could do this with their R/S key.  This was fixed in various ways in future Casios.  The fx-4500p switched to automatic prompting.  The fx-5800p allowed you to offer to keep the current value with this syntax:

* "Change value"?A

Line buffer can hold a running program, and you can hit left arrow to "replay" it (re-edit it) after the program completes.  But if you must hit AC to break from within a loop, the line is lost.  There is no way to transfer the line buffer into a program memory.

One line programs can get confusing to edit, multiple lines would be better (and later models have this).

There is no insert mode, INS inserts a space.  There is no backspace, DEL only deletes.  Later models fix this.

There are only 10 labels per program, 0 - 9.  Variables are single letters only.

Base-n is a mode, so hexadecimal is not first class (so for example, there is no hexadecimal floating point).

Sexagesimal degree symbol is required at the end of numbers, not just between them.  Why?

Wish it had complex numbers.
