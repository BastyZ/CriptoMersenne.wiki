# Running examples
In this repository are three files with examples for the cryptosystem:
- `Scheme.kt` is where both schemes are called (single and multi-bit), logging only results
- `TestBit.kt` log all steps of the algorithm for the single bit scheme
- `TestBlock.kt` log all steps of the algorithm for multi bit scheme
- `TestString.kt` yo can encrypt any text messages using this schema, yet to give the characters from the binary

# Structure for the schemas
Here we'll show how to run a string encryption and decryption for both methods

## Bit-to-bit
```kotlin
    val lambda = 100 //security param (<100)

    var (n, h) = mersennePrimeBit(lambda) // choose n and h for a given lambda

    val bit = true // bit to encrypt

    val (bitPK,bitSK) = keyGenBit(n, h)  // get a public and secret key pair 

    val bitEncrypt = encBit(bitPK, bit, n, h) // encrypt our bit

    val bitDecrypt = decBit(bitEncypt, bitSK, n, h) // decrypt

```
## Block

```kotlin
    val lambda = 100

    val message: String = stringGen(lambda, lambda / 2)!! // create the message randomly

    val n = mersennePrimeBlock(lambda) // choose n

    val h = lambda

    val (pk,sk) = keyGenBlock(n, lambda) // get public and secret keys

    val encyptBlock = encBlock(pk, message, n, lambda) // encrypt the message

    val decyptBlock = decBlock(encyptBlock, sk, n, lambda) // get the original message
```