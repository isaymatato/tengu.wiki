#Random Module<br>
Random functions with seed

(this page is a work in progress, needs to be cleaned up)

##Methods:

**T.tempfunc()**<br>

/**
     * 'Cast' number as an unsigned 32bit integer
     * @param  {Number} x     Number to be 'cast'
     * @return {Number}       Unsigned 32bit int
     */
    T.uInt32 = function(x)

    /**
     * Returns a random seed number based on JS Math.random()
     * @return {Number}       Random unsigned 32bit int
     */
    T.randomSeed = function()

    /**
     * Turns unsigned 32bit number into hash for use as seed value
     * @param  {Number} key   Unsigned 32bit int - starting value
     * @return {Number}       Unsigned 32bit int - hash value
     */
    T.hash = function(key) {
        //Thomas Wang’ s 32 bit Mix Function [Wang 2000]

    /**
     * Make a seed from uInt32 arguments (can be just one value)
     * Use as many arguments as you like
     * @param  {Number} x     Unsigned 32bit int (multiple, or one)
     * @return {Number}       Unsigned 32bit int - seed value
     */
    T.makeSeed = function() {

    /**
     * Lehmer PRNG
     * Makes a pseudo random # from seed
     * @param  {Number} x     Unsigned 32bit int
     * @return {Number}       Random unsigned 32bit int
     */
    T.lehmer = function(x) 

    /**
     * Set the seed # of the prng
     * Note:  This clears the gaussStack (array of gaussian values)
     * @param  {Number} x     Seed # - Unsigned 32bit int
     * @return {Number}       Returns the seed you just put in
     */
    T.seed = function(x)
    /**
     * Spool a number from the PRNG
     * @return {Number}       Random u32int
     */
    T.prng = function() 

    /**
     * Spool out 1>x>=0 float
     * @return {Number}       Float
     */
    T.prFloat = function() 
    /**
     * Spool out a bool
     * @return {Boolean}       Random  Bool
     */
    T.prBool = function()

    /**
     * Spool out a int max>x>=min
     * @param {Number} max     Max integer value
     * @param {Number} min     (Optional) Min integer value
     * @return {Number}        Int (can be signed)
     */
    T.prInt = function(max, min) 
    /**
     * Spool out a gaussian 1>x>=0 float
     * Note:  This calls prng() twice every other time it's used
     * 	      and stores the 2 values in gaussStack
     * @return {Number}       Float
     */
    T.prGauss = function() 