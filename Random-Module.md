#Random Module<br>
Random functions with seed

(this page is a work in progress, needs to be cleaned up)

##Methods:

**T.uInt32(x)**<br>
'Cast' *x* as an unsigned 32bit integer.<br>
If x is negative it uses the absolute value of x.<br>
Returns unsigned 32bit int.<br>

**T.randomSeed(x)**<br>
Returns a random seed number based on JS Math.random().<br>

**T.hash(key)**<br>
Turns unsigned 32bit number into hash for use as seed value.<br>
*key* is an unsigned 32 bit int. (will cast automatically)<br>
Returns *hash*, also an unsigned 32 bit int.<br>
Uses Thomas Wang’ s 32 bit Mix Function [Wang 2000]<br>
<br>

**T.makeSeed(x1,[x2],[x3]...)**<br>
Make a seed from uInt32 arguments (can be just one value).<br>
Returns a uInt32 seed.<br>

**T.lehmer(seed)**<br>
Makes a pseudo random # from seed.<br>

**T.seed(x)**<br>
Set the seed # of the prng.<br>

**T.prng()**<br>
Spool a uInt32 from the PRNG.<br>

**T.prFloat()**<br>
Spool out 1>x>=0 float from the PRNG.<br>

**T.prBool()**<br>
Spool out a bool from the PRNG.<br>

**T.prInt(max,min)**<br>
Spool out a int max>x>=min from the PRNG.<br>

**T.prGauss()**<br>
Spool out a gaussian 1>x>=0 float from the PRNG.<br>
Note:  This calls prng() twice every other time it's used<br>