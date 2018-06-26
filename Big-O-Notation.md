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

## Logarithmic