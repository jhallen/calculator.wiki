# Calculator User Interface Benchmark

Check out the discussion about this on the [Museum of HP Calculators forum](https://www.hpmuseum.org/forum/thread-17338.html).

This calculator benchmark measures how fast it makes you, not how fast the calculator works internally.  If the calculator's user interface makes you fast, then it gets a better score.  How the benchmark is implemented on each calculator will give you a good idea of how refined its user interface is.

I've included a mix of currently for sale advanced scientific and graphing calculators as well as some classics.

So here is the benchmark problem: you have a table of pairs of numbers, A and B.  You must put these through two formulas to produce two output numbers, X and Y.  I think this is a fairly representative calculator problem- perhaps you have collected some data from an experiment, and need to transform this data before presenting it.

The formulas are:

<a href="https://www.codecogs.com/eqnedit.php?latex=Y=X^2&plus;X-ln(X)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?X=A^2&plus;A-ln(B)" title="X=A^2+A-ln(B)" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=Y=ln(B^2)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Y=ln(B^2)" title="Y=ln(B^2)" /></a>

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

Notice that there are duplicate numbers in the table.  If the calculator can reuse already entered numbers, then it gets a better score.

The score is the number of keystrokes needed to compute the transformed numbers including all keystrokes used for setup and editing.  For example, each arrow key-press counts as a keystroke.  Each time you hit a modifier key (such as Shift, 2nd, or Alpha) also counts as a keystroke.

## Results

(lower is better)

<table>
<tr><th>Calculator</th><th>Score</th>
<tr><td><a href="HP-15c">HP-15c</a></ts><td>90</td>
<tr><td><a href="TI-59">TI-59</a></ts><td>92</td>
<tr><td><a href="HP-Prime">HP Prime</a></ts><td>93</td>
<tr><td><a href="TI-Nspire-CX">TI-Nspire CX</a></ts><td>104</td>
<tr><td><a href="Casio-fx-603p">Casio fx-603p</a></ts><td>105</td>
<tr><td><a href="Sharp-PC-E500">Sharp PC-E500</a></ts><td>106</td>
<tr><td><a href="HP-48">HP-48G</a></ts><td>107</td>
<tr><td><a href="HP-48">HP-48S</a></ts><td>109</td>
<tr><td><a href="HP-28">HP-28</a></ts><td>110</td>
<tr><td><a href="Casio-fx-115ES-PLUS2">Casio fx-115ES PLUS2</a></d><td>111</td>
<tr><td><a href="Casio-fx-9750GII">Casio fx-9750GIII, fx-CG50</a></ts><td>111</td>
<tr><td><a href="HP-41c">HP-41c</a></ts><td>113</td>
<tr><td><a href="Sharp-PC-1211">Sharp PC-1211</a></ts><td>114</td>
<tr><td><a href="HP-33s">HP-33s (RPN mode)</a></ts><td>117</td>
<tr><td><a href="HP-33s">HP-33s (Algebraic mode)</a></ts><td>118</td>
<tr><td><a href="TI-89">TI Voyage 200</a></ts><td>121</td>
<tr><td><a href="HP-35s">HP-35s (RPN mode)</a></ts><td>121</td>
<tr><td><a href="TI-89">TI-89</a></ts><td>124</td>
<tr><td><a href="Casio-fx-991EX">Casio fx-991EX "Classwiz"</a></ts><td>124</td>
<tr><td><a href="Casio-fx-4500P">Casio fx-4500p</a></ts><td>124</td>
<tr><td><a href="Casio-fx-5800P">Casio fx-5800p</a></ts><td>124</td>
<tr><td><a href="Sharp-EL-512">Sharp EL-512</a></ts><td>126</td>
<tr><td><a href="HP-35s">HP-35s (Algebraic mode)</a></ts><td>126</td>
<tr><td><a href="Casio-fx-9750GII">Casio fx-9750GII</a></ts><td>133</td>
<tr><td><a href="HP-71b">HP-71b</a></ts><td>135</td>
<tr><td><a href="TI-30x-Pro">TI-30X Pro, TI-36X Pro</a></ts><td>140</td>
<tr><td><a href="TI-84-Plus">TI-84 Plus</a></ts><td>143</td>
<tr><td><a href="Casio-fx-4000p">Casio fx-4000p / Radio Shack EC-4020</a></ts><td>152</td>
<tr><td><a href="Sharp-EL-W516T">Sharp EL-W516T</a></ts><td>155</td>
<tr><td><a href="Casio-fx-300MS-PLUS">Casio fx-300MS PLUS</a></ts><td>167</td>
<tr><td><a href="Sharp-EL-506p">Sharp EL-506p, EL-501 and clones</a></ts><td>177</td>
<tr><td><a href="NUMWORKS">NUMWORKS</a></ts><td>197</td>
</table>
