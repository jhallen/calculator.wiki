[NUMWORKS web page](https://www.numworks.com/)

## Setup

This micro Python script prompts the user for each row's numbers.  If user hits EXE without entering a number, the previous value is retained.  User can enter also enter expressions like "x/2".  "x" is used in place of "b", because there is a single key to enter "x" without having to hit alpha.

~~~~
Down Down Right OK                    4  Enter Python
Down Down Down Down OK                5  Add a script
a OK OK                               3  Name script a, start editing

alpha a shift = 3.12 EXE              9  a=3.12      Create variables before they are used
x shift = 2.56 EXE                    8  x=2.56

alpha w OK alpha shift T OK : EXE     9  while True:

alpha c shift = alpha i alpha n       32     c=input(str(a)+">")
alpha p OK alpha s alpha t alpha r OK
alpha a Left Right Right + alpha "
shift > alpha " Right EXE

alpha alpha i f space c : a alpha     20     if c:a=eval(c)
shift = alpha e alpha v OK alpha c
Right EXE

alpha c shift = alpha i alpha n       31     c=input(str(x)+">")
alpha p OK alpha s alpha t alpha r OK
x Left Right Right + alpha "
shift > alpha " Right EXE

alpha alpha i f space c : x alpha     20     if c:x=eval(c)
shift = alpha e alpha v OK alpha c
Right EXE

alpha p alpha r OK alpha a x^2 +      22     print(a**2+a-log(x),log(x**2))
alpha a - ln x Left Right Right ,
ln x x^2

OK                                     1  Exit editor
Right OK OK                            3  Execute script
~~~~

167 keystrokes for setup (including nice prompts)

129 keystrokes for setup, excluding prompts (we use this for the benchmark)

## Execution

~~~~
EXE EXE                            3.12 2.56

EXE x / 2 EXE                      3.12 1.28

EXE . 6 4 EXE                       3.12 .64

6 . 2 4 EXE EXE                     6.24 .64

alpha a * 2 EXE EXE                12.48 .64

alpha a * 2 EXE . 3 2 EXE          24.96 .32

EXE . 1 6 EXE                      24.96 .16

EXE 1 . 3 2 EXE                   24.96 1.32

1 8 . 5 9 EXE EXE                 18.59 1.32

1 7 . 6 3 EXE EXE                 17.63 1.32

EXE x * 2 EXE                     17.63 2.64

EXE x * 2 EXE                     17.63 5.28
~~~~

68 keystrokes for execution

197 total keystrokes

# Comments

As you type in Python keywords, the calculator offers to complete them for you- you hit OK to complete.  If you don't want the completed keyword, you have to hit Left Right to cancel the auto-complete.

The main calculator app is not fast for data entry applications like this benchmark.  For example, to set a variable you have to type "3.12 shift -> alpha a EXE".

It does have fairly complete complex number support.  For example "e^(i+1)" prints e*cos(180/pi)+e*sin(180/pi)*i ~= 1.469 + 2.287i.  You do have to scroll the screen to see the entire answer.
