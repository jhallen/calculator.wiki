
[Wikipedia page for HP-41c](https://en.wikipedia.org/wiki/HP-41C)

[HP-41c Manual](http://www.decadecounter.com/vta/pdf/HP%2041C%20Operating%20Manual.pdf)

This is from Museum of HP Calculators forum user C.Ret:

## Setup

~~~~
PACK                        4        [shift][GTO][ . ][ . ]
PRGM                        1        [prgm]

001  RCL 01                 2        [RCL][∑+ ]                Calculate X
002  ENTER^                 1        [enter]
003  X^2                    2        [shift][√x ]
004  +                      1        [ + ]
005  RCL 02                 2        [RCL]][1/x]
006  LN                     1        [LN]
007  -                      1        [ - ]

008  LASTX                  2        [shift][ . ]              Calculate Y
009  2                      1        [ 2 ]
010  *                      1        [ x ]

011  CLA                    3        [alpha][shift][ ← ]       Alpha mode, Clear alpha register
012  ARCL Y                 4        [shift][RCL][ . ][ * ]    Add Y to alpha register
013  "~,                    3        [shift][XEQ][ . ]         Add ,
014  ARCL X                 4        [shift][RCL][ . ][ 6 ]    Add X to alpha register
015  AVIEW                  2        [shift][R/S]              View alpha register
016  2                      2        [alpha][ 2 ]              Exit alpha mode, preload display with 2

PRGM                        1        [prgm]
~~~~

38 keystrokes for setup.

Notes / tricks: Usually RCL takes a two digit argument, but A - J (top two rows) can be used in place of 01 - 10.

HP-41c has an alphanumeric register for string manipulation.  So once the two equations have been evaluated (with results on stack, in X and Y registers), they are appended to the alphanumeric register (with intervening comma) so that they can both be viewed at once.

## Execution

~~~~
3,12  STO 01                6        [ 3 ][ . ][ 1 ][ 2 ][STO][∑+ ]
2,56  STO 02  R/S           7        [ 2 ][ . ][ 5 ][ 6 ][STO][1/x][R/S]

ST/ 02  R/S                 4        [STO][ / ][1/x][R/S]
ST/ 02  R/S                 4        [STO][ / ][1/x][R/S]
ST* 01  R/S                 4        [STO][ * ][∑+ ][R/S]
ST* 01  R/S                 4        [STO][ * ][∑+ ][R/S]
ST* 01  ST/ 02  R/S         7        [STO][ * ][∑+ ][STO][ / ][1/x][R/S]
ST/ 02  R/S                 4        [STO][ / ][1/x][R/S]
ST/ 02  R/S                 4        [STO][ / ][1/x][R/S]
1,32  STO 02  R/S           7        [ 1 ][ . ][ 3 ][ 2 ][STO][1/x][R/S]
18,59  STO 01  R/S          8        [ 1 ][ 8 ][ . ][ 5 ][ 9 ][STO][∑+ ][R/S]
17,63  STO 01  R/S          8        [ 1 ][ 7 ][ . ][ 6 ][ 3 ][STO][∑+ ][R/S]
ST* 02  R/S                 4        [STO][ * ][1/x][R/S]
ST* 02  R/S                 4        [STO][ * ][1/x][R/S]
~~~~

75 keystrokes for execution.

This is using a feature of STO: If you supply an operator between store and the register, the value is operated into the register instead of simply stored there.  The program cleverly leaves 2 on the display so that it does not have to be entered.

113 total keystrokes.
