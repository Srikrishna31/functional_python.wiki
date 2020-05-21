# Map
The formal definition for the map() function states that it will process arguments with indefinite number of iterables. It will take items from each iterable to create a tuple of argument values for the given function.

We have three, largely equivalent ways to express a mapping. Assume that we have some function, f(x), and some collection of objects, C. We can express mapping in the following ways:
* The `map()` function: 
```python
map(f, C)
```
* A generator expression: 
```python 
(f(x) for x in C)
```
* A generator function with a `yield` statement:
```python
 def mymap(f, C):
      for x in C:
          yield f (x)
  mymap(f, C)
```


# Filter
Similarly, we have three ways to apply a filter function to a collection, all of which are equivalent:
* The `filter()` function:
```python
filter(f, C)
```
* A generator expression:
```python
(x for x in C if f(x))
```
* A generator expression with a `yield` statement:
```python
def myfilter(f, C):
    for x in C:
        if f(x):
            yield x
myfilter(f, C)
```


# `iter()` function with a sentinel value
The built-in `iter()` function creates an iterator over an object of one of the collection classes. The list, dict and set classes all work with the `iter()` function to provide an iterator object for the items in the underlying collection.
Normally, the for expression automatically creates iterator objects, but we need to explicitly create an iter object when we want to separate head from the tail of a collection. Another use is to consume values returned by a Callable object, until a sentinel value is found.
This must be used carefully: if the sentinel value is not found, it can continue reading values forever.

# Unwrapping data while mapping
When we use a construct such as 
```python 
(f(x) for x,y in C)
```
we use multiple assignments in the `for` statement to unwrap a multi-valued tuple and then apply a function. The whole expression is a mapping. This is a common Python optimization to change the structure and apply a function.

# Wrapping data while mapping
When we use a construct such as 
```python 
((f(x), x) for x, y in C)
``` 
we have used wrapping to create a multi-valued tuple while also applying a mapping. This is a common technique to save derived results to create constructs that have the benefits of avoiding recalculation without the liability of complex state-changing objects.


# Features not available in generator expressions:
* A `with` context to work with external resources.
* A `while` statement to iterate somewhat more flexibly than a `for` statement.
* A `break` or `return` statement to implement a search that terminates a loop early.
* The `try-except` construct to handle exceptions.
* An internal function definition.
* A really complex `if-elif` sequence
* Statement level features such as `for-else`, `while-else`, `try-else`, and `try-else-finally`.

## Additional learning: Python Gotchas
1. Default Parameters: Python's default arguments are evaluated *once* when the function is defined, not each time the function is called(like in C++). This means that if you use a mutable default argument and mutate it, you will have mutated the object for all the future calls to the function as well.
2. Python's closures are late binding. This means that the values of variables used in closures are looked up at the time the inner function is called.


## __slots__ in python
Source: https://docs.python-guide.org/writing/gotchas/