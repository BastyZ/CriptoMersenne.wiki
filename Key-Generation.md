# Bit-by-bit (Page 7)

Given a bit _b e {0,1}_ and the security parameter _λ_
- Choose a prime _p = 2ⁿ - 1_ and an integer _h_ such than _(n over h) >= 2^λ_ and _4h² < n <= 16h²_
- Choose F,G independent n-bit strings chosen uniformly random from n-bit strings of Hamming weight _h_
- Set _pk:= H = seq( int(F) / int(G) )_ and _sk:= G_

# Message block (Page 8)
Given a message block _m e {0,1}^λ_ and the security parameter _λ_
- Choose a Mersenne prime _p = 2ⁿ - 1_ such that _h=λ_ and _16h² >= n > 10h²
- Let F,G independent n-bit strings chosen uniformly at random from all n-bit string of Hamming weigth _h_ . And let R be a uniformly random n-bit string
- Set _pk := (R,F ∙ R + G) := (R,T)_ and _sk := F_

*seq(x) is the binary representation of x as a n-bit long binary number*, formally 
```
Let seq : Zp →{0,1}^n be the map which to x ∈ Zp 
associates the binary string seq(x) representing 
the representative of x in the interval [0,p−1].

Zp is the set of integers modulo p
```