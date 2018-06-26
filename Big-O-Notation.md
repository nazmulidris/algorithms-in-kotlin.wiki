## O(1)
An algorithm that will always execute in the same time (or space) regardless of the size of the input data set.

```kolin
fun isFirstElementNull(list: List<String?>) = list[0]==null
```

## O(n)
An algorithm whose performance will grow linearly and in direct proportion to the size of the input data set. Big O favors the worst-case performance scenario.
```kotlin
bool ContainsValue(IList<string> elements, string value)
{
    foreach (var element in elements)
    {
        if (element == value) return true;
    }

    return false;
}
```

; a matching string could be found during any iteration of the for loop and the function would return early, but Big O notation will always assume the upper limit where the algorithm will perform the maximum number of iterations.

## O(n^2)

## O(2^n)

## Logarithmic