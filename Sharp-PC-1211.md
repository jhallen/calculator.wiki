[Sharp PC-1211 Wikipedia Page](https://en.wikipedia.org/wiki/Sharp_PC-1211)

By user C.Ret on the Museum of HP Calculators forums.

## Setup

~~~~
[MODE][MODE]                             2  Enter program mode
1 "A"AREAD A [ENTER]                    10 ["] are [shift][W], no need to type any space
2 "B"AREAD B [ENTER]                    10 AREAD is abbreviated as [A][.] 
3 PRINT AA+A-LN B,LN BB [ENTER]         18  PRINT is abbreviated as [P][.], the comma is [shift][O], no need to type any space 
[MODE][MODE]                             2  return to DEF mode (for easiest code launch)
~~~~

Total 42 keystrokes to enter program and setup mode. Plese note the heavy use of implicit multiplication.

## Execution

~~~~
3.12  def-A  [CL]                           def-A is [shift][A] in def mode, [CL] is need when B is set to zero (clear error state)
             2.56  def-B                12  display X and Y on some screen
              .5B   def-B                5      "
              .5B   def-B                5      "      
2A    def-A                              4      "
2A    def-A                              4      "
2A    def-A                              4      "
              .32   def-B                5      "
              .16   def-B                5      "
             1.32   def-B                6      "
18.59 def-A                              7      "
17.63 def-A                              7      "
               2B  def-B                 4      "
               2B  def-B                 4      "
~~~~

72 keystrokes to input table values and systematically show X and Y on one display (or print the two values on printer is connected).

Total of 114 keystrokes.
