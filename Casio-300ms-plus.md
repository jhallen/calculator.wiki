
[Casio's sales page for fx-300MS PLUS](https://www.casio.com/products/calculators/fraction-and-scientific/fx-300msplus)

## Setup and first execution

~~~~
3 . 1 2 Shift STO A  Enter first row of numbers
2 . 5 6 Shift STO B

Alpha A              Enter first equation
X^2
+
Alpha A
-
ln
Alpha B
=

Alpha B               Enter second equation
X^2
ln
=
~~~~

29 keystrokes

## Execution

~~~~
1 . 2 8 Shift STO B Uparw Uparw =  Modify B, replay first equation
Uparw Uparw =                      Replay second equation

. 6 4 Shift STO B Uparw Uparw =    Modify B, replay equation
Uparw Uparw =                      Replay second

etc.

~~~~

It's 9 keystrokes every time a single number changes, or 13 keystrokes if both have to change.

152 keystrokes for remaining.

181 total keystrokes.

## Comments

This calculator is like an fx-4000p but with all programming features removed.  However it makes up for it by having the replay buffer, so in the benchmark we repeatedly modify the variables and then replay the equations from history.   It would seem that it would be faster to enter two equations in the edit buffer since this calculator does have the equation separator.  But for some reason, it breaks the single line with two equations into two separate lines of history with one equation each, so it doesn't help.

The STO and RCL keys kind of don't fit in with the line editor paradigm.  The strictly line editor fx-4000p had "Alpha A (EXE)" for recall (which this calculator also has), and "ANS -> Alpha A EXE" for store.  But this benchmark shows why the calculator benefits from having STO in particular, unfortunately it should be the un-shifted one, not RCL.  STO does not require = to complete, so it saves keystrokes when you are are using it to feed variables for replay.
