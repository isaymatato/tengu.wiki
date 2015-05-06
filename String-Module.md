#String Module<br>
Tools for working with strings

##Methods:

**T.numToString(x,[format])**<br>
Returns string of # using optional format<br>
Format can be "000", "0.00", "000.00", ect<br>

Example:
```javascript
console.log( T.numToString(10,'000') );
console.log( T.numToString(10,'0.00') );
console.log( T.numToString(10,'0000.00') );
```
Outputs:<br>
010<br>
10.00<br>
0010.00<br>


**T.numToString_minDigits(x, n)**<br>
Returns string with minimum of n characters<br>

Example:
```javascript
console.log( T.numToString_minDigits(10,3) );
console.log( T.numToString_minDigits(10,5) );
console.log( T.numToString_minDigits(10,6) );
console.log( T.numToString_minDigits(10,1) );
```
Outputs:<br>
010<br>
00010<br>
000010<br>
10<br>


**T.capitalizeFirstLetter(string)**<br>
Converts the string to lower case and capitalizes the first letter.  Returns the string<br>

Example:
```javascript
console.log( T.capitalizeFirstLetter('FOOBAR') );
console.log( T.capitalizeFirstLetter('foobar') );
```
Outputs:<br>
Foobar<br>
Foobar<br>


**T.arrayToFixed(array,[digits])**<br>
Performs javascript's Number.toFixed on *array* of floats<br>
*digits* (optional) are the number of digits to appear after the decimal point<br>
Returns a string array<br>


**T.htmlRenderPercent(value,[digits])**<br>
Renders a floating point as an html percentage string.  
Renders in green if positive, red if negative, black if zero.
*digits* (int) is the optional number of digits to round to (default is 2)

Example:
```javascript
console.log( T.htmlRenderPercent(0.87351) );
console.log( T.htmlRenderPercent(-0.32141) );
console.log( T.htmlRenderPercent(0) );
console.log( T.htmlRenderPercent(0.87351,3) );
```
Outputs:<br>
<span style="color: green">87.35%</span><br>
<span style="color: red">-32.14%</span><br>
<span style="color: black">0.00%</span><br>
<span style="color: green">87.351%</span><br>


**T.htmlColorString(string,[style],[color],[background])**<br>
Returns html string with the above style,color,and background color properties.  (all optional)
