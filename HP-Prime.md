[HP's sales page for HP Prime](https://www.hp.com/us-en/campaigns/prime-graphing-calculator/overview.html)

[User's Manual](https://www.hp.com/us-en/images/HP_Prime_user_guide_EN_2015_07_tcm245-2310851.pdf)

## Setup

~~~~
Shift Program
New
Alpha A 1 Enter                                                         EXPORT A1()
Down Down                                                               BEGIN
Tmplt 3 5 1 Down                                                          WHILE 1 DO
Cmds 6 B Alpha A Right Alpha ; Enter                                         INPUT(A);
Cmds 6 B Alpha B Right Alpha ; Enter                                         INPUT(B);
Cmds 6 7 Alpha A X^2 + Alpha A - Ln() Alpha B Right Right Alpha ; Enter      PRINT(A^2+A-LN(B));
Cmds 6 7 Ln() Alpha B X^2 Right Right Alpha ; Enter                          PRINT(LN(B^2));
Tmplt 3 5 Cmds 6 5 Shift = -1                                                WHILE GETKEY=-1 DO
                                                                             END;
                                                                          END;
                                                                        END;
Esc      Exit editor
Run      Run program (A1 is still selected)
~~~~

73 keystrokes are needed for setup.

## Execute

~~~~
3 . 1 2 Enter
2 . 5 6 Enter
  Results shown
Enter
~~~~

The keystrokes are needed per row in addition to the numbers.  Only the numbers which change have to be entered.

93 keystrokes are needed for execution.

Note that you have to press the On key to abort the loop.

166 keystrokes are needed total for the benchmark.

## Comments

The Prime is HP's competitor to TI's Nspire CX.  The Nspire gets a better score for a number of reasons:
* Commands on the Nspire do not require terminating semicolons
* Disp (the Nspire's PRINT command) can take a comma separated list of expressions to print
* Request (the Nspire's INPUT command) pops up a window which leaves enough of the background screen visible for the user to see the previous results.  Since the Prime's INPUT command does block the entire window, we have to add a loop checking for keyboard input to allow the user to see the result.  This means that three keystrokes are needed per row instead of two.

Aside from this, it's nice that on the Nspire you can define the program right in the calculator window instead of having to open a separate text editor.

