n-bit strings are easy to manage when we are working on theory (like the paper), but in practice such thing must be represented correctly in order to be operated, here we'll show how we manage to use this strings everywhere in our code, specifying type changes when needed.

! remember that on this paper for a n-bit string `y · y0 = seq(int(y)·int(y0))` and `y+y0 = seq(int(y)+int(y0))`

# Classes
We use BigInteger as representation of our strings, we note that this class *do not save information from the string size on bits*, so we must remember that in another way (that's easy because it's always the same value n for a given λ).

## BigInteger
This will be the _de facto_ official way to represent and string in order to use it you can create it on the following way:

```kotlin
import java.math.BigInteger

val a = BigInteger("11") // create a Big integer with the value 11
```

aditional ways to use it can be found on [the Java Documentation](https://docs.oracle.com/javase/7/docs/api/java/math/BigInteger.html), and Kotlin has added [useful functions](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/java.math.-big-integer/index.html) as well. Most common ones uses will be added here.

## BitSet
This class will help us to create random n-bit strings, but we will not use it for any other thing but to create the BitString, official documentation for this class can be found [here](https://docs.oracle.com/javase/7/docs/api/java/util/BitSet.html) and Kotlin [added functions can be found here](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.native/-bit-set/index.html) as well.

Good uses known are flip a certain bit, and compute it's Hamming weight using `.cardinality()`.