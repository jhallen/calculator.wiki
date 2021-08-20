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
2 . 5 6 Enter  Shows first results

Alpha A Enter
1 . 2 8 Enter  Shows second results

Alpha A Enter
. 6 4 Enter

6 . 2 4 Enter
Alpha B Enter

Alpha A * 2 Enter   12.48
Alpha B Enter

Alpha A * 2 Enter   24.96
. 3 2 Enter

Alpha A Enter
. 1 6 Enter

Alpha A Enter
1 . 3 2 Enter

1 8 . 5 9 Enter
Alpha B Enter

1 7 . 6 3 Enter
Alpha B Enter

Alpha A Enter
2 . 6 4 Enter

Alpha A Enter
5 . 2 8 Enter
~~~~

99 keystrokes are required for execution.

You can enter expressions line Alpha A * 2 Enter, but it would be more efficient if A and B didn't need the prefix key.

Total of 143 keystrokes.

## Comments

A simple program is used for the benchmark.  TI-84 gets a good score because you can display two results without any keystrokes (unlike the Casio graphing calculators).  Unfortunately its PROMPT command does not offer to reuse old variable values, otherwise it would be even better.

The benchmark assumes the program source file does not already exist and has to be created from scratch.  The programming menu does not provide a way to delete existing programs (there is a separate sequence for that).  Perhaps more likely is that you have a simple program like this that you edit new equations into.

It's annoying that the programming commands are all in menus, but at least you can enter them with a deterministic set of keystrokes (like Prgm -> 2 for PROMPT).

TI-84 has good complex number support, it can calculate e^(1+i).
