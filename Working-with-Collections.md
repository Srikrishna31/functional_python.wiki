# An overview of function varieties
* Scalar functions: They apply to individual values and compute an individual result. Eg. `abs()`, `pow()` etc.
* Collection functions: The work with iterable collections, and can be subdivided as follows:
     * Reduction: This uses a function to fold values in the collection together, resulting in a single final value.
     * Mapping: This applies a scalar function to each individual item of a collection, the result is the collection of the 
       same size.
     * Filter: This applies a scalar function (predicate) to all items of a collection to reject some items and pass others. 
       The result is a subset of the input.