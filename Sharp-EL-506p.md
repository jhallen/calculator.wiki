
[EL-506p Museum](http://www.arithmomuseum.com/szamologep.php?id=26&lang=en)

## Setup

There is no setup.

## Execution

~~~~
If B changes or both B and A change:

3 . 1 2   A
+
x^2
-
2 . 5 6   B
X-M       Save it in memory
ln
=         Shows X
RM        Recall second number
X^2
ln        Shows Y

If only A changes (no need to recalculate Y):

3 . 1 2
+
x^2
-
RM
=
~~~~

Execution requires 9 keystrokes plus the numbers if B changes.  Execution requires 5 keystrokes if only A changes.

177 total keystrokes.

## Comments

This is the perfected form of the low cost algebraic 7-segment display scientific calculator, the final form of the TI-30 if you will.  This was the most popular type of scientific calculator in the mid 1980s.  The 'P' in the product name means it is for programmers- it has number base conversions.

It has one non-obvious feature: when you perform a calculation, it remembers the last operation and one of its arguments.  This allows you to repeat the operation with a different second argument.  For example:

~~~~
8 0
-
2 0
=      Shows answer of 60
120
=      Shows answer of 100
1000
=      Shows answer of 980
~~~~

Compared with the TI-30, the EL-506 does have better editing: the right arrow is a backspace key that works for editing the number currently being entered.

EL-506 has basic complex number support (add, subtract, multiply and divide), but even simple functions like inverse are not supported.
