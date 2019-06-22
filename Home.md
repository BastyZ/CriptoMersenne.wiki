Welcome to the CriptoMersenne wiki!

# Important

We set the security parameter to λ = 256. This is the one of the most acceptable choices in the cryptographic community given the current computational powers.

 we set h to be the security parameter λ. Thus, λ = h = 256. Also, in order to prevent against unforeseen attacks that exploit the factorization of p, we choose p = 2^n − 1 to be a Mersenne prime. Moreover, we want an error corrector code
allowing us to encode k bits, with k close to 256.

We will (for an string m of large λ) encode it as follows:
- for each bit b in m:
  - repeat bit int(n/λ) times
- finally, add padding until the new string is of size n

for decoding:
- for each block of int(n/λ) bits
  - choose the more frequent bit on the block, and add that bit to the final string
- delete padding

for this encoding and decoding algorithms λ must be odd

