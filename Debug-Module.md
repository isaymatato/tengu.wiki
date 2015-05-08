#Debug Module<br>
Tools for debugging

##Methods:

**T.stackTrace()**<br>
Returns the stack trace as an object.<br>

**T.lineNumber()**<br>
Returns the current line number in code.<br>

**T.log(msg,[msgs])**<br>
For now this just wraps console.log.  May add other features later.<br>

**T.logMultiple(nTimesToLog, msg)**<br>
Log message a fixed number of times (use in continuous loops to avoid msg spam)<br>

Example:
```javascript
for (i = 0; i < 100000000000000000000000000000000; i++) { 
    T.logMultiple(5,i);
}
```
Output will be:<br>
0<br>
1<br>
2<br>
3<br>
4<br>
(then stops, instead of logging a bazillion times)<br>
<br>

**T.logOnce(msg,[msgs])**<br>
Wraps console.log.  Works similar to 'logMultiple', but only logs once.<br>

**T.safeWrap(func, [onError], [onNotAFunc], [onFinally])**<br>
Safely wrap a function with error callbacks<br>
Set onNotAFunc to null to ignore<br>


Basically this is a generalized error handler.<br>
*func* is the function you want to wrap (required)<br>
*onError* is the error handler callback (optional)<br>
*onNotAFunc* is an error handler that is called if *func* is not a function.  (optional - set to null to ignore)<br>
*onFinally* is always called after everything (optional)<br>

Example:
```javascript
var f_error = function(){
	consol.elog('Hi!');
	//    ^ Whoopsie
}

var f_notAFunc = "I'm a string, not a function!";

var wrap_f_error = T.safeWrap( f_error, 
				function(e){
					console.log('We had an error!');
				}
			);
wrap_f_error();
//Output: 'We had an error!'

var wrap_f_notAFunc = T.safeWrap( f_notAFunc, 
				function(e){
					console.log('We had an error!');
				}
			);
wrap_f_notAFunc();
//Output: 'T.safeWrap: func is not a function, func: I'm a string, not a function!'

wrap_f_notAFunc = T.safeWrap( f_notAFunc, 
				function(e){
					console.log('We had an error!');
				},
				function(){
					console.log('Custom handler for not a function')
				}
			);
wrap_f_notAFunc();
//Output: 'Custom handler for not a function'

wrap_f_notAFunc = T.safeWrap( f_notAFunc, 
				function(e){
					console.log('We had an error!');
				},
				null
			);
wrap_f_notAFunc();
//No output, does nothing
```
