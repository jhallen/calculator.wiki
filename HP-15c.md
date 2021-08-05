
[HP-15C Wikipedia page](https://en.wikipedia.org/wiki/HP-15C)

## Setup

~~~~
g p/r     Enter programming mode

f prgm    Clear program area

f lbl a   Label for loop

rcl 1     Input first number
r/s
sto 1

rcl 2     Input second number
r/s
sto 2

rcl 1     First formula
g x^2
rcl 1
+
rcl 2
g ln
-
r/s

rcl 2     Second formula
g x^2
g ln
r/s

gto 2     Loop

g p/r     Exit programming mode

f a       Run program
~~~~

Setup required 43 steps.

## Execution

~~~~
3 . 1 2
r/s
2 . 5 6
r/s
  -> first answer
r/s
  -> second answer
r/s
  loop
~~~~

Execution requires 4 keystrokes per row, plus the keystrokes for the numbers.  Only numbers which have changes have to be entered.

Execution requires 105 keystrokes.

Total is 148 keystrokes.
