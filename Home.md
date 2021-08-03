# Joe's Calculator Benchmark

My calculator benchmark measures how fast you are using it, not the calculator's internal speed.  If the calculator has a fast to use user interface, then the calculator gets a higher score.

So here is the benchmark problem: you have a table of pairs of numbers, A and B.  You must put these through formulas to produce two output numbers, X and Y.  I think this is a pretty representative problem- perhaps you have collected some data from an experiment, and need to transform this data before presenting it.

The formulas are:

X=A^2+A-ln(B)

Y=ln(B^2)

The numbers are:

<table>
<tr><th>A</th><th>B</th></tr>
<tr><td>3.12</td><td>2.56</td><tr>
<tr><td>3.12</td><td>1.28</td><tr>
<tr><td>3.12</td><td>.64</td><tr>
<tr><td>6.24</td><td>.64</td><tr>
<tr><td>12.48</td><td>.64</td><tr>
<tr><td>24.96</td><td>.32</td><tr>
<tr><td>24.96</td><td>.16</td><tr>
<tr><td>24.96</td><td>1.32</td><tr>
<tr><td>18.59</td><td>1.32</td><tr>
<tr><td>17.63</td><td>1.32</td><tr>
<tr><td>17.63</td><td>2.64</td><tr>
<tr><td>17.63</td><td>5.28</td><tr>
</table>

The raw score is number of keystrokes needed compute the transformed numbers including all setup and editing keys.  For example, each arrow key press counts.

<table>
<tr><th>Calculator</th><th>Raw Score</th><th>Good</th><th>Bad</th>
<tr><td>Casio fx-115ES Plus 2nd</d><td>124</td><td></td><td>No way to edit formula after you hit CALC</td>
</table>

