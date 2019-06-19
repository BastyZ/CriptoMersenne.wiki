n-bit string are easy to manage when we are working on theory, but in practice such thing must be represented correctly in order to be operates, here we'll show how we manage to use this strings everywhere, changing it's type then needed.

! remember that on this paper for a n-bit string `y · y0 = seq(int(y)·int(y0))` and `y+y0 = seq(int(y)+int(y0))`

# Classes
We _are planning_ to use BigInteger and BitSet as valid representations of our strings, we note that this classes *do not save information from the string size on bits*, so we must remember that in another way.

## BigInteger
This will be the _de facto_ official way to represent and string in order to use it you can create it on the following way:

```kotlin
import java.math.BigInteger

val a = BigInteger("11") // create a Big integer with the value 11
```

aditional ways to use it can be found on [the Java Documentation](https://docs.oracle.com/javase/7/docs/api/java/math/BigInteger.html), and Kotlin has added [useful functions](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/java.math.-big-integer/index.html) as well. Most common ones uses will be added here.

## BitSet
This class will help us to create random n-bit strings, but it's not very usable to math operations on strings, official documentation can be found [here](https://docs.oracle.com/javase/7/docs/api/java/util/BitSet.html) and Kotlin [added things that can be found here](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.native/-bit-set/index.html) as well.

Good uses known are flip a certain bit, and compute it's Hamming weight using `.cardinality()`, notice that BigInteger uses 8bit numbers _as string_, so it will put a flag on where BigInteger should cut where creating a representation of this number, for decimal "11" we should write:

```kotlin
var b = BitSet(8) // BitSet of 8 bits
b.set(0)
b.set(1)
b.set(3)
b.set(8)
```
luckily we don't want to represent numbers and the expected use of BitSet it's only to create random n-bit string with Hamming weight h.
