[HP's sales page for HP Prime](https://www.hp.com/us-en/campaigns/prime-graphing-calculator/overview.html)

[User's Manual](https://www.hp.com/us-en/images/HP_Prime_user_guide_EN_2015_07_tcm245-2310851.pdf)

# Spreadsheet solution

This solution is by Museum of HP Calculators Forums user C.Ret.

The idea is to use the spreadsheet application to calculate the numbers in place. I think this is a somewhat unsatisfying since you do not end up with all of the numbers entered into spreadsheet cells for later reuse.  But other calculators do not save anything.

The HP Prime's touchscreen helps with this benchmark: you can tap cells instead of having to enter "Alpha A 1".

## Setup

[] and ( ) stand respectively for keystrokes and screen touches.

~~~~
[Apps](Spreadsheet)                                        2      Start a new Spreadsheet application
3.12 [ENTER]                                               5      ENTER table first value A in first cell (A1)
2.56 [ENTER]                                               5      ENTER table first value B in next cell (A2)
[Shift][ = ] (A1) [x²] [ + ] (A1) [ - ] [LN] (A2) [ENTER] 10      ENTER X=A²+A-LN B expression in next cell (A3)
[Shift][ = ] [LN] (A2) [x²] [ENTER]                        6      ENTER Y=LN B² in last call (A4)
~~~~

Total 28 keystrokes and screen touches for setup. 


## Execution

~~~~
" 3.12  2.56"   Already displayed                                        0
" 3.12  1.28"   (A2)[EDIT][ / ][ 2 ][ENTER]                              5
" 3.12   .64"   (A2)[EDIT][ / ][ 2 ][ENTER]                              5
" 6.24   .64"   (A1)[EDIT][ * ][ 2 ][ENTER]                              5
"12.48   .64"   (A1)[EDIT][ * ][ 2 ][ENTER]                              5
"24.96   .32"   (A1)[EDIT][ * ][ 2 ][ENTER](A2)[EDIT][ / ][ 2 ][ENTER]  10
"24.96   .16"   (A2)[EDIT][ / ][ 2 ][ENTER]                              5
"24.96  1.32"   (A2)  1.32 [ENTER]                                       6
"18.59  1.32"   (A1) 18.59 [ENTER]                                       7
"17.63  1.32"   (A1) 17.63 [ENTER]                                       7
"17.63  2.64"   (A2)[EDIT][ * ][ 2 ][ENTER]                              5
"17.63  5.28"   (A2)[EDIT][ * ][ 2 ][ENTER]                              5
~~~~

65 keystrokes and screen touches for data entry and results display.

93 keystrokes total.

# Prompting solution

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

The program is named "A1" because all single letter names are reserved as calculator global variables.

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

The Prime is HP's competitor to TI's Nspire CX.  The programmed prompting solution on the Nspire gets a better score on the benchmark for a number of reasons:
* Commands on the Nspire do not require terminating semicolons
* Disp (the Nspire's PRINT command) can take a comma separated list of expressions to print
* Request (the Nspire's INPUT command) pops up a window which leaves enough of the background screen visible for the user to see the previous results.  Since the Prime's INPUT command does block the entire window, we have to add a loop checking for keyboard input to allow the user to see the result.  This means that three keystrokes are needed per row instead of two.

Aside from this, it's nice that on the Nspire you can define the program right in the calculator window instead of having to open a separate text editor.

Like the Nspire, the Prime has a spreadsheet application.  Like the Nspire, you can position the cursor on the cell header and enter an equation for the entire column.  You must prefix the equation with = for it to put the formula in each cell of the column instead of the value.  When you do this on the Nspire, you use the column names A and B in your equation.  On the Prime, A and B are reserved as global calculator variables (which can certainly be an advantage).  So it means you must rename the column headers on the Prime (with Format 1 (NAME) once you have placed the cursor on the header).  Once you have renamed them, you can use them in the column formula.

Copy and pasting cells on the Prime is little more tedious- you must indicate whether you want to copy the formula or the value during each paste.

The industrial design of the Prime is very nice, but I have trouble reading the dark blue text on the black background of some of the keys.  
The Prime has a touch screen, which is very nice for graphs because it supports pinch-zoom.

