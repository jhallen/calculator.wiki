[Sharp's sales page for EL-W516T](https://www.sharpcalculators.com/products/EL-W516TBSL-Advanced-Scientific-Calculator-with-WriteView%E2%84%A2-4-Line-Display-&-Solar-Power-p79922506)

## Setup and execute first row

~~~~
3 . 1 2 STO A    First number
2 . 5 6 STO B    Second number

Alpha A          First equation
X^2
+
Alpha A
-
ln
B
=

ln               Second equation
Alpha B
X^2
=
~~~~

27 keystrokes for setup and first row's answers.

## Execution

~~~~
1 . 2 8 STO B    Change number
Up Up =          Replay first equation
Up Up =          Replay second equation

.64 STO B        Change number
Up Up =          Replay first equation
Up Up =          Replay second equation

6.24 STO A
Up Up =

RCL A * 2 STO A   12.48
Up Up =

RCL A * 2 STO A   24.96
.32 STO B
Up Up Up =
ln Alpha B x^2 =

.16 STO B
Up Up =
Up Up =

1.32 STO B
Up Up =
Up Up =

18.59 STO A
Up Up =

17.63 STO A
Up =

2.64 STO B
Up =
ln Alpha B x^2 =

5.28 STO B
Up Up =
Up Up =
~~~~
8 keystrokes required when one number changes.  12 keystrokes required when both numbers change (in this case you have to hit 3 Ups instead of 2 before the =).

128 keystrokes for execution of remaining 11 rows.

Total of 155 keystrokes.

## Comments

This calculator is similar to the Casio fx-115ES (it has natural textbook entry and display), except that its automatic equation evaluation feature ("ALGB" key) does not support multiple equations at once, and so it ends up being faster to use the "replay" buffer (replaying both equations after adjusting the input variables) than to use it.

Constants are labeled with their symbols and units! (text would be nice)

Conversions are labeled with their units, but there are a limited number of them (42).

It has prime factorization, GCD, LCM and repeating decimal display, but no repeating decimal entry.

The black background design is not great, the text is hard to read (but not as bad as fx-991ex)

It has a table generator feature, but like the fx-115ES PLUS2 you can not edit table cells.

History is retained when you turn the calculator off, but is not retained when you change modes.

The keyboard is a mixed bag:
* ANS key is shifted
* Backspace key is too small
* STO key is not shifted, making the benchmark faster (it beats the Casio fx-300MS because of this)

The craziest feature of this calculator is that is supports base 5!  (it's the key labeled PEN).  I'm not sure why it has this..

This calculator has some complex number support, but can not calculate e^(i+1).  When in complex number mode, you can not use variables.

