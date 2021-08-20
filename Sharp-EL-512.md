[EL-512 Museum](http://www.arithmomuseum.com/album.php?cat=c&id=154&lang=en)

[EL-512 Manual](https://www.manualslib.com/manual/1177727/Sharp-El-512.html)

## Setup

~~~~
2nd LRN 1:    Enter learn mode, program 1:

2nd STO 1     Save A

1             Calculate X
Kn 1
X^2
+
Kn 1
-
Kn 2
ln
=
2nd LRN       Done program 1


2nd LRN 2:    Enter learn mode, program 2:

2nd STO 2     Save B

1             Calculate X
Kn 1
X^2
+
Kn 1
-
Kn 2
ln
=
2nd Look
1             Calculate Y
Kn 2
X^2
ln

2nd LRN       Exit learn
~~~~

Setup requires 47 keystrokes.

## Execution

Enter A then hit :1, it shows X.  Enter B then hit :2, it shows X then Y.

~~~~
2 . 5 6 :2    Shows first X, incorrect
 COMP         Shows first Y, correct

3 . 1 2 :1    Shows first X

1 . 2 8 :2    Shows second X
 COMP         Shows second Y

. 6 4 :2      Shows third X
 COMP         Shows third Y

6 . 2 4 :1    Shows fourth X (Y unchanged)

1 2 . 4 8 :1  Shows fifth X (Y unchanged)

2 4 . 9 6 :1  Shows sixth X (incorrect)
. 3 2 :2      Shows sixth X
 COMP         Shows sixth Y

.16 :2
 COMP

1.32 :2
 COMP

18.59 :1

17.63 :1

2.64 :2
 COMP

5.28 :2
 COMP
~~~~
79 keystrokes for execution

126 keystrokes total

## Comments

This is a formula programmable version of the EL-506.  This calculator has no program editing or feedback, instead it records your keystrokes while you perform an example calculation.  So for the benchmark we calculate the first row.  Hit [x] before each number which is to be replaced by user input during execution.

The memory functions are also strange- they are intended to be used as auto-multiplying constants.  This is why there are stray 1s before the memory recall (Kn).
