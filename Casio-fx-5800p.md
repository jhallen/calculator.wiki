
[Casio's sales page for fx-5800p](https://www.casio.com/sg/scientific-calculators/product.FX-5800P/)

## Setup
~~~~
Alpha A          First equation
X^2
+
Alpha A
-
ln
Alpha B

Shift Triangle   Separator

ln               Second equation
Alpha B
X^2

CALC             Execute
~~~~

17 keystrokes for setup

## Execute

~~~~
3 . 1 2 EXE
2 . 5 6 EXE
EXE
  Shows 11.914 (first answer)
EXE
  Shows 1.88 (second answer)
EXE (loops)
~~~~

Execution requires four keystrokes if only the first number has to be entered, or five keystrokes if both have to change or only the second has to change, plus the keystrokes needed to enter the numbers.  It is complicated like this because you use arrow keys to select which variable to modify, plus you must hit = after changing the number, and then a final = when you are done and want to evaluate the formulae.

You can enter 'Alpha A * 2' instead of 12.48 and 24.96 to save two keystrokes.

Execution requires 111 keystrokes.

Total is 124 keystrokes.

## Comments

fx-5800p is currently Casio's most powerful non-graphing programmable calculator.  Annoyingly, they don't sell it in the USA- I had to import mine from South Korea.

It is getting a good benchmark score because, like the fx-115ES PLUS2 and fx-991EX it has the formula evaluating CALC button.

It has 28K of memory, a 4x16 LCD display and a port for transferring data to/from other calculators or a PC.

The programming syntax on this calculator is more like the fx-4000p and unlike the fx-4500p: it has the -> assignment operator and dispenses with the automatic prompting.  However the input operator '?' has been enhanced.  Now you can optionally have it offer the user to retain the old value of a variable, and the : separator is no longer needed between the prompt and the '?':

    "Prompt"?->A       Prompt for input, do not offer old value of A

    "Prompt"?A         Prompt for input, offer to retain old value of A

## Things I don't like

The programming statements are buried in a menu.  For example, to insert "While" you hit Function, 3, Down, Down, Down, 5.
The same is true for many math functions, including numeric integration and differentiation and many others.

Repeatedly hitting Exit should bring you back to "Comp" mode, but it brings you only back to the top level screen of the current application.  You have to hit Mode 1 (Comp) to get back to the normal screen.

fx-5800p has a table generator like the fx-115ES PLUS2: you can not edit cells of the independent variable column.

Few programming keys are available in the normal "Comp" mode.  Only -> (save to variable) is available in the programming menu from Comp mode.  It's annoying that this fundamental operation is buried in a menu.  The calculator does provides interactive STO and RCL keys for setting and getting variables, but this doesn't fit well with Casio's line editor paradigm (although they do save keystrokes when you replay operations from the history buffer- see the fx-300MS page).  The prompt command '?' is not available in Comp mode.

The case is cheap plastic and has a flimsy hinged door.  It's difficult to see the dark red labels on the black plastic background.

The ANS key is shifted.

There are many built-in formula, and you discover they use an extended character set for their variables (for example, you can have Greek letters).  What's annoying about this is that you are not allowed to use these letters as variables in your own programs.  This is true even though you can load formula into the edit buffer.

Actually you are allowed to use extended characters for variables in user defined formulas.  It's odd that formulas and programs are different.  You have to choose the program type when you create a new program.  In formula mode, there are few programmable features available.

There are many built-in constants, but they are labeled with a symbol.  There are no descriptions or units shown along with them.

This calculator is missing some features available on other recent Casio calculators:
* No GCM, LCM, FACTOR
* No repeating decimal
* No unit conversions

For a calculator with 28K of memory, it's annoying that there are still only 26 variables.  The variable Z can be used as an array (as in Z[34]), and you can dimension this one variable to a large size.  There are no string variables.

It has some complex number support, but can not calculate e^(1+i).  Also you can not do complex calculations in the formula evaluating CALC feature.
