[TI-84 Plus Wikipedia Entry](https://en.wikipedia.org/wiki/TI-84_Plus_series)

## Setup

~~~~
Prgm -> -> 1             Create new program
A Enter                  Named A (so it shows up first in the list)

Prgm -> 2 Alpha A ,
Alpha B Enter            PROMPT A, B

Prgm -> 3 Alpha A x^2 +
Alpha A - ln( Alpha B )
, ln( Alpha B x^2
Enter                    DISP a^2+a-ln(b), ln(b^2

Prgm -> -> 1 Enter       PRGM A  (loop)

2nd Quit                 Exit editor

Prgm 1 Enter             Run first program in the list, hopefully A
~~~~

Setup requires 44 keystrokes.

## Execute

~~~~
3 . 1 2 Enter
2 . 5 6 Enter
  Shows both result and loops
~~~~

Execution requires two keystrokes plus the numbers for each row.  All numbers have to be entered.

123 keystrokes are required for execution.

Total of 167 keystrokes.

## Comments

A simple program is used for the benchmark.  TI-84 gets a good score because you can display two results without any keystrokes (unlike the Casio graphing calculators).  Unfortunately its PROMPT command does not offer to reuse old variable values, otherwise it would be even better.

The benchmark assumes the program source file does not already exist and has to be created from scratch.  The programming menu does not provide a way to delete existing programs (there is a separate sequence for that).  Perhaps more likely is that you have a simple program like this that you edit new equations into.

It's annoying that the programming commands are all in menus, but at least you can enter them with a deterministic set of keystrokes (like Prgm -> 2 for PROMPT).

TI-84 has good complex number support, it can calculate e^(1+i).
