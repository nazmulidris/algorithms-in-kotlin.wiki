For a list size of 4, this creates 6 comparisons and up to 6 swaps (which is `(4-1)!`). More 
info on [factorial functions](https://www.khanacademy.org/computing/computer-science/algorithms/recursive-algorithms/a/the-factorial-function). 

In the first pass of the `x` loop, this simplistic algorithm bubbles the highest / lowest item
to the top of the list. Then it does `x+1 .. size-1` loops (for each subsequent pass of the `x` 
loop) to bubble the highest / lowest remaining item to the rest of the array indices.

```kotlin
fun main(args: Array<String>) {
    val unsortedList = mutableListOf("a", "b", "d", "c")
    var switchCount = 0
    var comparisonCount = 0
    val size = unsortedList.size

    for (x in 0 .. size - 1) {
        for (y in x+1 .. size - 1) {
            println("x=$x, y=$y")
            with(unsortedList){
                comparisonCount++
                if (get(y) < get(x)) {
                    switchCount++
                    val larger = get(y) // save larger value
                    val smaller = get(x) // save smaller value
                    set(x, larger)
                    set(y, smaller)
                }
            }
        }
    }

    println("switchCount=$switchCount")
    println("comparisonCount=$comparisonCount")
    println(unsortedList)
}
```
