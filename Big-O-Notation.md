<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [O(1)](#o1)
- [O(n)](#on)
- [O(n^2)](#on%5E2)
- [O(2^n)](#o2%5En)
- [O(log n)](#olog-n)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## O(1)
An algorithm that will always execute in the same time (or space) regardless of the size of the input data set.

```kotlin
fun isFirstElementNull(list: List<String?>) = list[0]==null
```

## O(n)
An algorithm whose performance will grow linearly and in direct proportion to the size of the input data set. Big O favors the worst-case performance scenario. 
```kotlin
fun containsValue(list: List<String>, value: String): Boolean {
    list.forEach { it ->
        if (it == value) return true
    }
    return false
} 
```
The example above demonstrates how Big O favours the worst-case performance scenario; a matching string could be found during any iteration of the for loop and the function would return early, but Big O notation will always assume the upper limit where the algorithm will perform the maximum number of iterations.

## O(n^2)
O(n^2) represents an algorithm whose performance is directly proportional to the square of the size of the input data set. This is common with algorithms that involve nested iterations over the data set such as the example below.
```kotlin
fun containsDuplicates(list: List<String>) : Boolean {
    with(list) {
        for (cursor1 in 0 until size) {
            for (cursor2 in 0 until size) {
                if (cursor1 != cursor2) {
                    if (get(cursor1) == get(cursor2)) return true
                }
            }
        }
    }    
    return false
}
```
Deeper nested iterations will result in O(n^3), O(n^4) etc.

## O(2^n)
O(2^n) denotes an algorithm whose growth doubles with each addition to the input data set. The growth curve of an O(2^n) function is exponential - starting off very shallow, then rising meteorically. Here's an example of an O(2^n) function is the recursive calculation of Fibonacci numbers.
```kotlin
fun fib(number: Int): Int =
        if (number <= 1) number
        else fib(number - 1) + fib(number - 2)
```

## O(log n)
[Binary search](https://en.wikipedia.org/wiki/Binary_search_algorithm) is a technique used to search sorted data sets. It works by selecting the middle element of the data set, essentially the median, and compares it against a target value. 
- If the values match it will return success. 
- If the target value is higher than the value of the probe element it will take the upper half of the data set and perform the same operation against it. 
- Likewise, if the target value is lower than the value of the probe element it will perform the operation against the lower half. 

It will continue to halve the data set with each iteration until the value has been found or until it can no longer split the data set.

This type of algorithm is described as O(log n). 
- The iterative halving of data sets described in the binary search example produces a growth curve that peaks at the beginning and slowly flattens out as the size of the data sets increase. 
- Using a binary search, i.e. splitting the remaining part of an array into equal parts iteratively, will allow us to zero in on the element. 
- At most, it will take [log-base-2(n) splits](https://www.rapidtables.com/calc/math/Log_Calculator.html) to find the element, so this algorithm is in O(log n) time.

For example if an input data set containing 10 items takes one second to complete, then
- a data set containing 100 items takes two seconds, 
- and a data set containing 1000 items will take three seconds. 

Doubling the size of the input data set has little effect on its growth as after a single iteration of the algorithm the data set will be halved and therefore on a par with an input data set half the size. This makes algorithms like binary search extremely efficient when dealing with large data sets.

For a more in-depth explanation take a look at their respective Wikipedia entries: [Big O Notation](https://en.wikipedia.org/wiki/Big_O_notation), [Logarithms](https://en.wikipedia.org/wiki/Logarithm).

## O(n * log n)
[Binary search](https://en.wikipedia.org/wiki/Binary_search_algorithm) is a technique used to search sorted data sets. It works by selecting the middle element of the data set, essentially the median, and compares it 