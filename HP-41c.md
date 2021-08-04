## Setup

~~~~
PRGM

Shift LBL Alpha T Alpha

RCL 0 1
R/S
STO 0 1

RCL 0 2
R/S
STO 0 2

RCL 0 1
Shift X^2
RCL 0 1
+
RCL 0 2
LN
-
R/S

RCL 0 2
Shift X^2
LN
R/S

GTO
Alpha T Alpha

PRGM

XEQ Alpha T Alpha
~~~~

Setup requires 51 keystrokes.

## Execution

~~~~
3.12
R/S
2.56
R/S
11.91
R/S
1.88
R/S
~~~~

Execution requires 4 keystrokes per row, plus the keystrokes for the numbers.  Only numbers which have changes have to be entered.

Execution requires 105 keystrokes.

Total is 156 keystrokes.
