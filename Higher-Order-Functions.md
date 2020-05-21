# Map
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