Welcome to the CriptoMersenne wiki! Here you can find data about this project, the algorithms as written in the paper and the details in our implementation.

On your right you can find wiki pages about the things we implemented in the project, and specific cases for both bit-to-bit encryption and block encryption.

# Important considerations over λ

Currently the maximum security parameter is λ = 100. But 256 is the one of the most acceptable choices in the cryptographic community given the current computational powers, sadly java and kotlin's BigInteger and BigDecimal throw StackOverflow error due to inefficient stack management on division.

 we set h to be the security parameter λ. Thus, λ = h. Also, in order to prevent against unforeseen attacks that exploit the factorization of p, we choose p = 2^n − 1 to be a Mersenne prime. Moreover, we want an error corrector code
allowing us to encode k bits, with k close to 256 ideally.

We will (for an string m of large λ) encode it as follows:
- for each bit b in m:
  - repeat bit int(n/λ) times
- finally, add padding until the new string is of size n

for decoding:
- for each block of int(n/λ) bits
  - choose the more frequent bit on the block, and add that bit to the final string
- delete padding

for this encoding and decoding algorithms int(n/λ) is odd, if it's not use int(n/λ) - 1 instead

