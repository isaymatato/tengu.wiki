#Math Module<br>
Various math functions

##Methods:

**T.sign(x)**<br>
Returns 1, -1, or 0 if x is positive, negative, or zero, respectively.<br>

**T.isEven(x)**<br>
Returns true if x is divisible by two without a remainder.<br>

**T.isOdd(x)**<br>
Returns true if x is *not* divisible by two without a remainder.<br>

**T.setNumberResolution(x,base)**<br>
Returns floor of (x/base) multiplied by the base.<br>

Example:<br>
T.setNumberResolution(1003,10) -> 1000<br>
T.setNumberResolution(1016,10) -> 1010<br>
T.setNumberResolution(1016,100) -> 1000<br>
T.setNumberResolution(1116,100) -> 1100<br>

May also be called using **T.rez(x,base)**<br>
<br>


**T.nInRange(x,min,max)**<br>
Returns true if min < x < max.<br>

**T.capNumber(x,[min],[max])**<br>
Caps x at a minimum value of *min*, and a maximum value of *max* (both optional).<br>

Example:<br>
T.capNumber(3,1,5) -> 3<br>
T.capNumber(100,1,5) -> 5<br>
T.capNumber(-100,1,5) -> 1<br>
T.capNumber(100,1,undefined) -> 100<br>
T.capNumber(-100,undefined,5) -> -100<br>
<br>

**T.logarithm(x,[base])**<br>
Returns the logarithm of x with the base of *base*.<br>
If *base* is not defined, returns the natural logarithm of x.<br>
Note:  Don't confuse with [[T.log|Debug Module]]<br>
<br>

**T.pointRect(x,y,rect)**<br>
Returns true if point (x,y) intersects *rect*.<br>
*rect* is an object with properties x,y,w,h.<br>

Example:<br>
T.pointRect(5,5,{x:0,y:0,w:10,h:10}) -> true<br>
T.pointRect(-5,5,{x:0,y:0,w:10,h:10}) -> false<br>
<br>

**T.pointDir(x1, y1, x2, y2)**<br>
Returns angle between 2 points in radians.<br>

**T.pointDisSq(x1, y1, x2, y2)**<br>
Returns the square distance between 2 points.<br>

**T.pointDis(x1, y1, x2, y2)**<br>
Returns the distance between 2 points.<br>

**T.lineIntersect1D(x1, m1, x2, m2)**<br>
Returns true if 2 1D line segments (point,mag) intersect.<br>

Example:<br>
T.lineIntersect1D(0,10,5,20) -> true<br>
T.lineIntersect1D(0,10,11,20) -> false<br>
<br>

**T.boundlessLineIntersect2D(m1,b1,m2,b2)**<br>
Checks the intersection between 2 2D lines with slope *m* and y-intercept of *b*.<br>
Returns intersection point {x:float,y:float} or null if parallel.<br>
<br>

**T.rollmean(value,mean,influence)**<br>
Returns a rolling mean.<br>
*value* is the new value you want to fold into the mean.<br>
*mean* is the last mean value.<br>
*influence* is an 0\<x\<1 floating point used as the percentage of influence of the value to the mean.<br>

Example:<br>
T.rollmean(2,1,0.5) -> 1.5<br>
T.rollmean(1,2,0.25) -> 1.75<br>
<br>

**T.bitArrayToByte(bitarray, [bool_littleEndian])**<br>
Converts an array of 8 bools to a single integer.<br>
*bitarray* is an array of 8 bools.  Accepts 0/1 or true/false.  Indexes over 8 are ignored.<br>
Set *bool_littleEndian* to true to use little endian bit order.  Big endian is default.<br>
<br>

**T.byteToBitArray(byte, [bool_littleEndian])**<br>
Converts an integer to an array of 0s and 1s.<br>
*byte* is an integer with value 0\<x\<256.<br>
Set *bool_littleEndian* to true to use little endian bit order.  Big endian is default.<br>
<br>

**T.statistics(number_array)**<br>
Provides statistics on a number array<br>
*number_array* is an array of numbers (integers or floats).<br>
Returns object: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mean: float, //mean of the values in *number_array*<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sd: float, //standard deviation<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;v: float, //variance<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ss: int, //sample size (length of *number_array*)<br>
}<br>