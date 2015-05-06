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

**T.boundlessLineIntersect2D(m1,b1,m2,b2)**<br>

**T.rectIntersect2D(r1,r2)**<br>

**T.bitArrayToByte(bitarray, bool_littleEndian)**<br>

**T.rollmean(value,mean,influence)**<br>

**T.statistics(a)**<br>