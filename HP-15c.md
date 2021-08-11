
[HP-15C Wikipedia page](https://en.wikipedia.org/wiki/HP-15C)

[HP-15C Manual](http://pocketcomputerworld.free.fr/Manuals/HP-15C.pdf)

# User pushes method (fastest)

This was suggested by user C.Ret on the Museum of HP Calculators forums.  The idea is to have two entry points attached to 

## Setup

~~~~
g P/R  f CLEAR PRGM                               Enter new program                      4                                      
f LBL A  STO 0  GTO 1                               Code to input A and goto display     7 
f LBL B  STO 1                                      Code to input B                      5
f LBL 1  RCL 0 g x² RCL + 0 RCL 1  LN  -  f PSE     Display X=A²+A- LN B                16
g LSTx  ENTER +                                     Display Y= LN B² = 2.LN B            4     
g P/R  f PRGM                                     Halt, stop recording program           4
~~~~

40 keystrokes are required for setup.

## Execution

~~~~
2.56 B                              B first to avoid ln 0 error                          5
3.12 A                                  first set of answers shown                       5
              1.28  B                                                                    5
               .64  B                                                                    4
6.24  A                                                                                  5
2  RCL*0  A                             (12.48=2* 6.24)                                  5
2  RCL*0  A    .32  B                   (24.96=2*12.48)                                  8
               .16  B                                                                    4
              1.32  B                                                                    5
18.59  A                                                                                 6
17.63  A                                                                                 6
              2.64  B                                                                    5
              5.28  B                                                                    5
~~~~

68 keystrokes are required for execution.

108 total keystrokes are required.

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

Like all good HP calculators, it has the %change operator.
