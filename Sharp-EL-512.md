[EL-512 Museum](http://www.arithmomuseum.com/album.php?cat=c&id=154&lang=en)

[EL-512 Manual](https://www.manualslib.com/manual/1177727/Sharp-El-512.html)

## Setup

~~~~
2nd LRN 1:    Enter learn mode, program 1:

[x] 3 . 1 2   First number
2nd STO 1

[x] 2 . 5 6   Second number
2nd STO 2

1             First equation
Kn 1
X^2
+
Kn 1
-
Kn 2
ln
=
2nd Look

1             Second equation
Kn 2
X^2
ln

2nd LRN       Exit learn
1:            Start program
~~~~

Setup requires 41 keystrokes and completes the first row.

## Execution

~~~~
3 . 1 2 
COMP
2 . 5 6
COMP
  Shows irst answer
COMP
  Shows second answer
COMP  (Loops)
~~~~

Each row requires four keystrokes plus the keystrokes for the numbers.  All numbers must be entered.

Execution of the remaining 11 rows requires 135 keystrokes.

Total is 176 keystrokes.

## Comments

This is a formula programmable version of the EL-506.  This calculator has no program editing or feedback, instead it records your keystrokes while you perform an example calculation.  So for the benchmark we calculate the first row.  Hit [x] before each number which is to be replaced by user input during execution.

The memory functions are also strange- they are intended to be used as auto-multiplying constants.  This is why there are stray 1s before the memory recall (Kn).
