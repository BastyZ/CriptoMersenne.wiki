When encrypting blocks we use encoding and decoding to fix errors due to string operations, and with this we expand the strings for λ bits to n bits.

For an string m of large λ, we encode it as follows:
- for each bit b in m:
  - repeat bit int(n/λ) times
- finally, add padding until the new string is of size n

for decoding:
- for each block of int(n/λ) bits
  - choose the more frequent bit on the block, and add that bit to the final string
- delete padding

for this encoding and decoding algorithms int(n/λ) is odd, if it's not use int(n/λ) - 1 instead

