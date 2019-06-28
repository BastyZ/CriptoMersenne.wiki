Welcome to the CriptoMersenne wiki! Here you can find data about this project, the algorithms as written in the paper and the details in our implementation.

On your right you can find wiki pages about the things we implemented in the project, and specific cases for both bit-to-bit encryption and block encryption.

## Important considerations over λ

Currently the maximum security parameter is λ = 100. But 256 is the one of the most acceptable choices in the cryptographic community given the current computational powers, sadly java and kotlin's BigInteger and BigDecimal throw StackOverflow error due to inefficient stack management on division.

 we set h to be the security parameter λ. Thus, λ = h. Also, in order to prevent against unforeseen attacks that exploit the factorization of p, we choose p = 2^n − 1 to be a Mersenne prime. Moreover, we want an error corrector code
allowing us to encode k bits, with k close to 256 ideally.
