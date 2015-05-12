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

**T.searchIndexOf(array, key, value)**<br>
Searches *array* for key with value of *value*.<br>
Returns first index or -1.<br>

**T.arrayRemoveValue(array, [value0],[value1],[...])**<br>
First arg is array to be searched, all following args are values to be searched for.<br>
Removes indexes from array that contain any of the listed values.<br>
Modifies the source array, and returns the modified array.<br>

**T.appendArray(a,b)**<br>
Appends array *b* to array *a*.<br>
Returns new length of *a* (int).<br>

**T.stringReplaceAll(source,str1, str2)**<br>
Replaces all instances of str1 with str2 in source string (returns new string).<br>

**T.safeDQuoteString(str)**<br>
Escapes double quotes from string.  Returns modified string.<br>

**T.sort(array,key)**<br>
Sorts *array* of objects by the value of each object's *key* property.<br>
Returns sorted array in ascending order. (low to high)<br>

**T.reverseKeyValue(o)**<br>
Returns object with the keys/indexes reversed o[x]=y->o[y]=x.<br>
*o* can be an object or an array.<br>
Does not modify original object/array.<br>

**T.zeroArray(n)**<br>
Returns an array of zeroes with length *n*.<br>

**T.emptyStringArray(n)**<br>
Returns an *n* length array of empty strings.<br>

(page in progress, more methods will be documented below...)