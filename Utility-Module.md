#Utility Module<br>
General utility functions

##Methods:

**T.encodeURI(data)**<br>
Converts object or string to uri encoding, returns string<br>

**T.argArray([arg0],[arg1],[arg2],[...])**<br>
Returns the function's arguments as an array.<br>

**T.getWorkingDir()**<br>
Return's the application's working directory as a string.<br>

**T.isUpperCase(char)**<br>
Returns true if string *char* is uppercase.<br>
Returns true if *char* is not a letter.<br>

**T.isLowerCase(char)**<br>
Returns true if string *char* is lowercase.<br>
Returns true if *char* is not a letter.<br>

**T.isString(x)**<br>
Returns true if x is a string.<br>

**T.isNumOrString(x)**<br>
Returns true if x is a number or string.<br>

**T.isArray(x)**<br>
Returns true if x is an array.<br>

**T.isFunction(x)**<br>
Returns true if x is a function.<br>

**T.isObject(x)**<br>
Returns true if x is an object.<br>

**T.isNumber(x)**<br>
Returns true if x is a number.<br>
Returns false if x is NaN or null.<br>

**T.isInt(x)**<br>
Returns true if x is a number and has not decimal (fractional value).<br>

**T.shuffle(array)**<br>
Shuffles an array and returns shuffled array.<br>
Modifies the source array.<br>

**T.randArrayValue(array, [randomFunction])**<br>
Returns a random item from an array.<br>
*randomFunction* is an optional random function that should return a 0\<x\<1 float.<br>

**T.indexObjArray(array)**<br>
Sets array[i].index to i, and returns the array.<br>
Modifies the source array.<br>

**T.search(array, key, value)**<br>
Searches *array* for keys with value of *value*.<br>
Returns results as new array of index values.<br>


(page in progress, more methods will be documented below...)