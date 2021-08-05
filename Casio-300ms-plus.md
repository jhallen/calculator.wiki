
[Casio's sales page for fx-300MS PLUS](https://www.casio.com/products/calculators/fraction-and-scientific/fx-300msplus)

## Execution, first equation

~~~~
3 . 1 2 Shift STO A  Enter numbers
2 . 5 6 Shift STO B

Alpha A              Enter first equation
X^2
+
Alpha A
-
ln
Alpha B
=

1 . 2 8 Shift STO B Uparw =  Modify B, replay equation

. 6 4 Shift STO B Uparw =    Modify B, replay equation

etc.

~~~~

132 total keystrokes.

## Execution, 2nd equation

~~~~
ln Alpha B X^2 =          Enter 2nd equation (with last B value)

2 . 6 4 Shift STO Uparw = Enter 2nd to last B value and replay
1 . 3 2 Shift STO Uparw = Enter 3rd to last B value and replay
etc.
~~~~

52 keystrokes for second equation.

184 keystrokes total.

## Comments

This calculator is like an fx-4000p but with all programming features removed.  However it makes up for it by having the history buffer, so in the benchmark we repeatedly modify the variable and then replay the equation.  The shifted keys do make it tedious.  It would seem that it would be faster to enter two equations in the edit buffer since this calculator does have the equation separator.  But for some reason, it breaks the single line with two equations into two separate lines of history with one equation each, so it doesn't work.
