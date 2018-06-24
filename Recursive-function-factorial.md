```kotlin
fun main(args: Array<String>) {
    println("calculate factorial w/ recursion")
    println("fact(5)=${fact(5)}")
}

fun fact(n: Int): Int = if (n == 0) 1 else n * fact(n-1)
```