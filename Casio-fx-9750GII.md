[Casio's sales page for fx-9750GII](https://www.casio.com/products/calculators/graphing/fx-9750gii)

[Casio's sales page for fx-9750GIII](https://www.casio.com/products/calculators/graphing/fx-9750giiiwe)

[Casio's sales page for fx-CG50 "PRIZM"](https://www.casio.com/products/calculators/graphing/fx-cg50prizm)

# Spreadsheet method

Not available on fx-9750GII.

## Setup

The idea is to use the spreadsheet application to calculate the numbers in place.  This is somewhat unsatisfying since you do not end up with all of the numbers entered into spreadsheet cells.

~~~~
Menu Right Right Right EXE          Enter spreadsheet app

3.12 EXE                            First A number into A1
2.56 EXE                            First B number into A2
Shift = Alpha A 1 x^2 + Alpha A 1 - ln Alpha A 2 EXE
                                    First equation
Shift = ln Alpha A 2 x^2 EXE        Second equation
Up Up Up                            Leave on A2
F2                                  Leave on edit (so we can press Cell)
~~~~

43 keystrokes for setup.

## Execution

~~~~
1 . 2 8 EXE Up
. 6 4 EXE Up Up
6 . 2 4 EXE Up
Cell 2 * EXE Up    -> 1 2 . 4 8
Cell 2 * EXE Up    -> 2 4 . 9 6 
. 3 2 EXE Up
. 1 6 EXE Up
1 . 3 2 EXE Up Up
1 8 . 5 9 EXE Up
1 7 . 6 3 EXE
2 . 6 4 EXE Up
Cell 2 * EXE        -> 5 . 2 8
~~~~

68 keystrokes for execution.

111 keystrokes total.

# Prompting method

## Setup

~~~~
Shift Setup F2 Exit             Put calculator in line I/O mode (fx-CG50 and fx-9750 GIII)

Shift Prgm F4 -> Alpha A F6 F5  Enter: ?->A:  (input A)
Shift Prgm F4 -> Alpha B F6 F5  Enter: ?->B:  (input B)

Alpha A x^2 + Alpha A -
ln Alpha B Shift Prgm F5        Enter: A^2+A-ln(B) Triangle   (display first answer)

ln Alpha B x^2                  Enter: ln(B^2   (display second answer)
~~~~

Setup for fx-9750GII requires 33 keystrokes.

fx-9750GIII and fx-CG50 have to be in "line input" mode (instead of textbook mode), so require four more keystrokes for a total of 37.

## Execution

~~~~
3 . 1 2 EXE
2 . 5 6 EXE  Shows first X
EXE          Shows first Y
EXE          Repeat

Alpha A EXE
1 . 2 8 EXE  Shows second X
EXE          Shows second Y
EXE          Repeat

Alpha A EXE
. 6 4 EXE
EXE
EXE

6 . 2 4 EXE
Alpha B EXE
EXE
EXE

Alpha A * 2 EXE   12.48
Alpha B EXE
EXE
EXE

Alpha A * 2 EXE   24.96
. 3 2 EXE
EXE
EXE

Alpha A EXE
. 1 6 EXE
EXE
EXE

Alpha A EXE
1 . 3 2 EXE
EXE
EXE

1 8 . 5 9 EXE
Alpha B EXE
EXE
EXE

1 7 . 6 3 EXE
Alpha B EXE
EXE
EXE

Alpha A EXE
2 . 6 4 ExE
EXE
EXE

Alpha A EXE
5 . 2 8 EXE
EXE
EXE
~~~~
The prompts do not offer to retain the current variable value, but you can enter expressions into them.

Execution requires 123 keystrokes.

Total of 156 keystrokes for fx-9750GII and 160 keystrokes for fx-9750GIII and fx-CG50

## Comments

Casio's graphical calculators have fx-4000p style programming: they do not have the improved input prompting of the fx-4500p or fx-5800p (or even the quick formula evaluation "CALC" button of the recent non-programmables).  So this means that the input command does not offer the user the old value of the variable to possibly keep during input.  The triangle symbol (as on the fx-4000p) displays the latest result and waits for the user to hit a key.  But on calculators with multiple lines, there should be a way to print multiple results without pausing.  These calculators provide no easy way to do it (unlike TI-84).

The replay feature of these calculators is a little strange: you must hit AC (clear screen) before you can scroll through the previous lines.

The newer calculators have the textbook entry and display methods.  This is nice, but when in this mode, you lose access to the programming features.

The newer calculators have a spreadsheet application:

* You can't enter a number and hit an arrow key, you must hit EXE after entering the cell contents, then the cursor moves to the next cell below.
* To enter a formula into a cell, prefix it with =
* It supports cell references just like on a PC spreadsheet: "=A1+B1" enters a formula that adds cells A1 and B1.
* There is a Fill feature, where first you select a range of cells (use Shift-Clip to select the cells).  You then enter contents which are inserted into the range.  I don't like it because the fill pop-up covers the spreadsheet, you should be able to look at it while entering the formula.

The spreadsheet application of TI-Nspire CX is a lot nicer... you can enter a formula into a column (not a cell)- it is automatically applied to each cell of the column.

These calculators have good complex number support, they can calculate e^(1+i).
