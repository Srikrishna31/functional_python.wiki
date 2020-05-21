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
  mymap(f, C)`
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

## Additional learning: Python Gotchas
1. Default Parameters: Python's default arguments are evaluated *once* when the function is defined, not each time the function is called(like in C++). This means that if you use a mutable default argument and mutate it, you will have mutated the object for all the future calls to the function as well.
2. Python's closures are late binding. This means that the values of variables used in closures are looked up at the time the inner function is called.

Source: https://docs.python-guide.org/writing/gotchas/