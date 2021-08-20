## Setup

~~~~
EDIT                                     2      Activate new 'workfile'
1 DISP A*A+A-LOG(B);LOG(B*B) [EndLine]  20      Don't have to type the DISP implicit display instruction,LOG( is [f][-].
KEY "(",'A=VAL(DISP$)@RUN':  [EndLine]  31      KEY is [f][I]and DISP$ is [f][J][←][g][4]
KEY ")",'B=VAL(DISP$)@RUN':             14      [g][CMDS] [→][→][→][→][→] [ ) ] [→][→][→][→] B [EndLine]
~~~~

69 keystrokes

## Execution

~~~~
f USER               2      Activate USER mode 
2.56 )  3.12 (       9      display first X and Y results for (3.12,2.56) on the same display. Note that starting with B entry avoïd any LN(0) error 
B/2 )                4      set B to 1.28 and display the two corresponding in one display. 
B/2 )                4      set B to .64 and display X & Y
2*A (                4      set A to 6.24 and display X & Y
2*A (                4      set A to 12.48 and display results
2*A (  B/2 )         8      set A to 24.96 and B to .32 and display result 
B/2 )                4      set B to .16 and display results
1.32 )               5      set B to 1.32 and display results
18.59 (              6      set A and display results
17.63 (              6      set A and display results
2.64 )               5      set B and display results
5.28 )               5      set B and display results
~~~~

66 keystrokes

135 total keystrokes
