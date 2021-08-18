[TI's sales page for Nspire CX](https://education.ti.com/en/products/calculators/graphing-calculators/ti-nspire-cx)

# Spreadsheet solution

## Setup

~~~~
1 (New Document)
4 (Add Spreadsheet)

3 . 1 2 Enter                         First A
2 . 5 6 Enter                         First B
= A 1 X^2 + A 1 - Ctrl Ln A 2 Enter   X equation
= Ctrl Ln A 2 X^2 Enter               Y equation
Up Up Up                              Leave on A2
~~~~

35 keystrokes for setup.

## Execution

~~~~
1 . 2 8 Enter Up
. 6 4 Up
6 . 2 4 Enter Up
1 2 . 4 8 Enter Up
2 4 . 9 6 Enter
. 3 2 Enter Up
. 1 6 Enter Up
1 . 3 2 Up
1 8 . 5 9 Enter Up
1 7 . 6 3 Enter
2 . 6 4 Enter Up
5 . 2 8 Enter
~~~~

69 keystrokes for execution

104 keystrokes total.

Nspire benefits from having a full keyboard.  But HP Prime is slightly better because its touchscreen allows you to enter cell coordinates by touching the cells (Entering "A1" requires a single touch).

The Nspire allows you to recall the current cell for editing (press center button of diamond keys), but this ends up not helping: the cursor is inconveniently positioned at the beginning of the number.  If you then type a digit, the existing number is replaced- you have to hit an arrow key to preserve the existing number.  If you do manage to enter something like '.5 * 2.56' or '2.56/2', the number is entered un-simplified ('.5*2.56' ends up in the cell).  On the HP Prime, you can enter 'A2/2' and the value 1.28 is entered into the cell.

# Programmed prompting solution

## Setup

Before setup, you must be in a calculator document, not the scratchpad.  The reason is that you can not write programs from within the scratchpad.  Follow these steps:
1. Type 'on', turn on calculator
2. Type '1', "New Document"
3. Type '1', Add Calculator

~~~~
Menu 1 1                                                     Define
f () -> = Menu 9 3                                             f() = Prgm
Menu 9 5 7                                                         Loop
Menu 9 7 2 Ctrl "" a -> , a Return                                   Request "a",a
Menu 9 7 2 Ctrl "" b -> , b Return                                   Request "b",b
Menu 9 7 1 a x^2 + a - Ctrl ln b -> , Ctrl ln b x^2 Return           Disp a^2+a-ln(b), ln(b^2)
                                                                   EndLoop
                                                                EndPrgm
Enter

f () Enter
~~~~

Key:
* **->** mean right arrow
* **Return** means the key in the lower right corner.  It used to break lines within a single unit.
* **Enter** is the larger enter key, it competes the unit.
* **()** is the left parenthesis key- it inserts opening and closing and leaves cursor in the middle

Setup requires 61 keystrokes (including the document setup).

## Execute

~~~~
3 . 1 2 Enter
2 . 5 6 Enter
  Shows two results
~~~~

The Request command shows a pop-up window asking for the variable.  The field in this window remembers the previous entered value and offers it as the default.  Therefore only the numbers that change on each row have to be entered.

Note that to abort the infinite loop, one must hold the on key down for a few seconds and then press enter.

81 keystrokes are required for execution.

142 total keystrokes.

## Comments

It's nice that you can define a program right in the middle of the calculator (vs. having to open an editor window as on the HP Prime).

This calculator has a spreadsheet application.  It works fairly well for this benchmark (though with more keystrokes because all numbers have to be typed in).  Once you have your data loaded into the spreadsheet you can enter an equation into a column which is applied to each cell within the column.  The equation should use "a" to refer to a number from the first column, "b" for a number from the second column- just "a", not "a1".
