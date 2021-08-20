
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
1 . 2 8 Shift STO B Up Up =        Modify B, replay first equation
Up Up =                            Replay second equation

. 6 4 Shift STO B Up Up =          Modify B, replay equation
Up Up =                            Replay second

6 . 2 4 Shift STO A Up Up =

Alpha A * 2 Shift STO A Up =        12.48

Alpha A * 2 Shift STO A             24.96
.32 Shift STO B
Up Up = 
ln Alpha B x^2 =

.16 Shift STO B Up Up =
Up Up =

1.32 Shift STO B Up Up =
Up Up =

18.59 Shift STO A Up Up =

17.63 Shift STO A Up =

2.64 Shift STO B Up =
ln Alpha B x^2 =

5.28 Shift STO B Up Up =
Up Up =
~~~~

138 keystrokes for execution.

Usually we recall the two equations from history, but if only A changes we only recall the equation for X.  The equation for Y ends up far back in the history, so it's shorter to re-enter it.  Instead of entering all numbers, we can double the previous number.

167 total keystrokes.

## Comments

This calculator is like an fx-4000p but with all programming features removed.  However it makes up for it by having the replay buffer, so in the benchmark we repeatedly modify the variables and then replay the equations from history.   It would seem that it would be faster to enter two equations in the edit buffer since this calculator does have the equation separator.  But for some reason, it breaks the single line with two equations into two separate lines of history with one equation each, so it doesn't help.

The STO and RCL keys kind of don't fit in with the line editor paradigm.  The strictly line editor fx-4000p had "Alpha A (EXE)" for recall (which this calculator also has), and "ANS -> Alpha A EXE" for store.  But this benchmark shows why the calculator benefits from having the STO key.  STO does not require = to complete, so it saves keystrokes when you are are using it to feed variables for replay.  Unfortunately, STO is shifted.

