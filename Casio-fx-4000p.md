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

I think this is the first calculator that includes an input buffer.  You enter a mathematical expression into the buffer, edit it, then hit EXE- "execute" to evaluate it.  Formula were entered in FORTRAN notation instead of RPN or Algebraic, just like a real computer.  In fact, the input buffer holds a one-line program which can be composed of multiple statements and expressions- it's a pocket sized REPL.

This was my go-to calculator in college and was widely available since Radio Shack sold it as the EC-4020.

## Things I like

Elegant design IMHO, very clean keyboard, metal plate and back.  Has real power switch and knob for contrast.

Has simple set of programming keys, suitable for one-line programs:

* -> Store
* ? Input
* : Statement separator
* &#9698; Statement separator, to display previous value
* ISZ increment, skip zero
* DSC decement, skip zero
* => If
* Has Int, Frac and Abs functions
* Variables can be accessed as an array

### Things I don't like

Line buffer can hold a running program, but if you hit AC to break from it, it's lost.  There is no "replay" or line buffer history.

There is no insert mode, INS inserts a space.  There is no backspace, DEL only deletes.

There are only 10 labels per program, 0 - 9.  Variables are single letters only.

Base-n is a mode, so hexadecimal is not first class (so for example, there is no hexadecimal floating point).

Sexagesimal degree symbol is required at the end of numbers, not just between them.  Why?
