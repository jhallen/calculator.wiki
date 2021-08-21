
[HP-15C Wikipedia page](https://en.wikipedia.org/wiki/HP-15C)

[HP-15C Manual](http://pocketcomputerworld.free.fr/Manuals/HP-15C.pdf)

# Faster yet again

by Werner

## Setup

A in register 1

B in register 2

This program has three entry points:

A  Calculate and display X and Y

B  Divide B by 2 and display X and Y

R/S Multiply A by 2 and display X and Y

~~~~
 (2)  g P/R
 (2)  f Clear PGM
 (4)    2 STO x 1
 (2)    GTO A
 (3)  f LBL B
 (4)    2 STO / 2
 (3)  f LBL A
 (2)    RCL 1
 (1)    ENTER
 (2)  g X^2
 (1)    +
 (2)    RCL 2
 (2)  g LN
 (1)    -
 (2)  f PSE
 (2)  g LSTX
 (1)    ENTER
 (1)    +
 (2) g P/R
 (2) f USER
~~~~

41 keystrokes for setup.

## Execution

~~~~
(13)  3.12 STO 1 2.56 STO 2 A    3.12 2.56
( 1)  B                          3.12 1.28
( 1)  B                          3.12  .64
( 1)  R/S                        6.24  .64
( 1)  R/S                       12.48  .64
( 2)  R/S B                     24.96  .32
( 1)  B                         24.96  .16
( 7)  1.32 STO 2 A              24.96 1.32
( 8)  18.59 STO 1 A             18.59 1.32
( 8)  17.63 STO 1 A             17.64 1.32
( 5)  2 STO x 2 A               17.64 2.64
( 1)  B                         17.64 5.28
~~~~
49 keystrokes for execution

Total of 90 keystrokes.

# Even faster method

by C.Ret.

## Setup

~~~~
g P/R  f Clear PRGM                             4        [ g ][P/R][ f ][Clear PRGM]                                           Start new program
RCL 1  ENTER  g x²  +  RCL 2  g LN  -  f PSE   13        [RCL][ 1 ][ENTER][ g ][x² ][ + ][RCL][ 2 ][ g ][LN ][ - ][ f ][PSE]   Display X = A+A²-LN(B)
g LSTx  ENTER  +  f PSE                         6        [ g ][LSTx][ENTER][ + ][ f ][PSE]                                     Display Y = LN(B²)
2  g P/R                                        3        [ 2 ][ g ][P/R]                                                        Put 2 in stack and switch back to run mode
~~~~

26 keystrokes for setup

## Execution

~~~~
3,12  STO 1                                          6        [ 3 ][ . ][ 1 ][ 2 ][STO][ 1 ]        
2,56  STO 2  R/S                                     7        [ 2 ][ . ][ 5 ][ 6 ][STO][ 2 ][R/S]                                                        
STO/2  R/S                                           4        [STO][ / ][ 2 ][R/S]                                                                                
STO/2  R/S                                           4        [STO][ / ][ 2 ][R/S]                                                                                
STO*1  R/S                                           4        [STO][ * ][ 1 ][R/S]                                                                                
STO*1  R/S                                           4        [STO][ * ][ 1 ][R/S]                                                                                
STO*1  STO/2  R/S                                    7        [STO][ * ][ 1 ][STO][ / ][ 2 ][R/S]        
STO/2  R/S                                           4        [STO][ / ][ 2 ][R/S]                                                                                 
STO/2  R/S                                           4        [STO][ / ][ 2 ][R/S]                                                                                 
1,32  STO 2  R/S                                     7        [ 1 ][ . ][ 3 ][ 2 ][STO][ 1 ][R/S]                                                        
18,59  STO 1  R/S                                    8        [ 1 ][ 8 ][ . ][ 5 ][ 9 ][STO][ 1 ][R/S]                                                
17,63  STO 1  R/S                                    8        [ 1 ][ 7 ][ . ][ 6 ][ 3 ][STO][ 1 ][R/S]                                                
STO*2  R/S                                           4        [STO][ * ][ 2 ][R/S]                                                                                 
STO*2  R/S                                           4        [STO][ * ][ 2 ][R/S]
~~~~

75 keystrokes

Total of 101 keystrokes

# User pushes method

This was suggested by user C.Ret on the Museum of HP Calculators forums.  The idea is to have two entry points assigned to keys.  The user picks which number he wants to enter then hits the key to indicate which number it is, A or B (which triggers the program).

## Setup

~~~~
g P/R                                             Start recording                        2
f (Clear)PRGM                                     New program (clear any existing)       2
f LBL A  STO 0  GTO 1                               Code to input A and goto display     7 
f LBL B  STO 1                                      Code to input B                      5
f LBL 1  RCL 0 ENTER g x² + RCL 1 g LN  -  f PSE    Display X=A²+A-LN(B)                16
g LSTx  ENTER +                                     Display Y= LN(B²) = 2*LN(B)          4     
g P/R                                             Stop recording program                 2
f USER                                            User mode                              2
~~~~

40 keystrokes are required for setup.

Some tricks here:

Was originally using "RCL + 0" to add register 0 to X (the display), which is shorter than "ENTER RCL 0 +".  But MoHP user Werner points out that "RCL 0 ENTER g x² +" is even shorter.

"f USER" puts the HP-15C into user mode, so that you can just hit A and B instead of g A or g B to start the program.

## Execution

~~~~
2.56 B                              B first to avoid ln(0) error                         5
3.12 A                                  first set of answers shown                       5
              1.28  B                   second set of answers shown                      5
               .64  B                                                                    4
6.24  A                                                                                  5
2  RCL*0  A                             (12.48=2* 6.24)                                  5
2  RCL*0  A    .32  B                   (24.96=2*12.48)                                  9
               .16  B                                                                    4
              1.32  B                                                                    5
18.59  A                                                                                 6
17.63  A                                                                                 6
              2.64  B                                                                    5
              5.28  B                                                                    5
~~~~

69 keystrokes are required for execution.

Some tricks here: "2 RCL * 0" to enter the previous A, doubled.

109 total keystrokes are required.

# Calculator prompts method

## Setup

~~~~
g P/R     Enter programming mode

f PRGM    Clear program area

f LBL A   Label for program

RCL 1     Input first number
R/S
STO 1

RCL 2     Input second number
R/S
STO 2

RCL 1     First formula
g x^2
RCL 1
+
RCL 2
g LN
-
R/S

RCL 2     Second formula
g x^2
g LN
R/S

GTO 1     Loop

g P/R     Exit programming mode

f A       Run program
~~~~

Setup required 43 steps.

## Execution

~~~~
3 . 1 2 R/S
2 . 5 6 R/S
  Shows first answer
R/S
  Shows second answer
R/S
  Loops
~~~~

Execution requires 4 keystrokes per row, plus the keystrokes for the numbers.  Only numbers which have changes have to be entered.

Execution requires 105 keystrokes.

Total is 148 keystrokes.

## Comments

This is the first calculator I ever saw that had good built-in complex number support.  It can calculate e^(1+i) and has complex factorial via the gamma function.

Like all good HP calculators, it has the delta% operator to compute 100*(A-B)/B.
