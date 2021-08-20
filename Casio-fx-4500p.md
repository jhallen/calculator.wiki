# Casio fx-4500p

[fx-4500p (Calculator Museum)](http://www.casio-calculator.com/Museum/Pages/FFF/FX-4500P/Casio%20FX-4500P.html)

## Setup

~~~~
Alpha A        First equation
Shift X^2
+
Alpha A
-
ln
Alpha B

2ndF Triangle  Separator

ln             Second equation
Alpha B
Shift X^2

Shift IN       Save input buffer in formula memory
CALC           Evaluate formula
~~~~

Setup is 21 keystrokes.

## Execute

~~~~
3 . 1 2 EXE
2 . 5 6 EXE
  Shows 11.914 (first answer)
EXE
  Shows 1.88 (second answer)
EXE (loops)
~~~~

Execution requires four keystrokes per number pair, plus the keystrokes needed to enter the numbers.  Only numbers that have changed between rows have to be entered.  You can enter 'Alpha A * 2' instead of 12.48 and 24.96 to save two keystrokes.

Execution requires 103 keystrokes.

Total is 124 keystrokes.

## Comments

This programmable calculator has a "1.5 line" display, meaning that is has one dot-matrix alphanumeric line (for the line input edit buffer and alphanumeric prompts) and one seven segment line (for the numeric result).  It is a big enhancement over the fx-4000p.

It has nice automatic input with prompting for variables.  By default all variables which are read before written to are so prompted with their name and old value for the user to possibly change.  But if you include the "Fixm" command then you can select specific variables for input by surrounding them with brackets, like {A}.  This is a little weird compared with explicit input, but it sure makes the benchmark program short.

Automatic input only works for code executed out of program or formula memory.  Code executed directly out of the edit buffer works the old way: with no automatic input prompting (and the user input operator '?' is missing, so there is no way to request user input directly from the edit buffer).  

There is a single line quick formula memory.  You press IN to transfer the edit buffer to the formula memory.  You press OUT to transfer it back to the edit buffer for modification.  Hit CALC to execute the formula memory.

The fx-4500p has named files for longer programs.  You repeatedly hit the FILE button to step through the existing programs.  Once you see the program you want, hit EXE to run it.

Programs can now span multiple lines, and the calculator includes up and down arrow keys to scroll through them.  Editing is little weird though- after changing any line, you must hit EXE to save that line to the file.  If you forget to hit EXE (for example by hitting up arrow), that line's edits are lost.

If..Else..Endif construct has been added (the syntax is test-expression => if-statements ~=> else-statements End-Triangle).  But there are quirks: ~=> (Else) must be preceded by :, separator-triangle or beginning of line.

Pause command has been added, for intentional delays.

Labels (for Goto) are now alphanumeric (instead of single digit as on fx-4000p).  Likewise, the Prog command, which is used for calling programs as subroutines, now requires the full alphanumeric filename.

This calculator supports fractions and has built-in numeric integration.

The DEL key now works as a backspace key when the cursor is at the end of a line (Yay!).

## Things I don't like

Even though this calculator has up and down arrow keys, it does not have a multi-line "replay" buffer.

The metal is now painted black.  This is less elegant, but also makes it difficult to read the dark key labels.  Also the metal is coated with some kind of plastic-film which does not age well.

Some common things have been moved to shifted keys, including : and X^2.

ISZ and DSZ commands for looping have been removed.

The syntax for assigning variables has changed.  The old way was "expr -> variable".  The new way is "variable = expr".  Future Casio calculators go back to the old way.

There are too many keys as it is on this calculator, but Casio felt the need to include redundant STO (store), RCL (recall) and M+ keys as a second way to access variables.

It has no complex number support.

The calculator stores 1103 program steps, but there are still no ports.
