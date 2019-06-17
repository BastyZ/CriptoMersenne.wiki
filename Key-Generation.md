# Bit-by-bit (Page 7)

Given a bit _b e {0,1}_ and the security parameter _lambda (l)_
- Choose a prime _p = 2^n - 1_ and an integer _h_ such than _(n h) >= 2^l_ and _4 h^2 < n <= 16 h^2_
- Choose F,G independent n-bit strings chosen uniformly random from n-bit strings of Hamming weight _h_
- Set _pk:= H = seq( int(F) / int(G) )_ and _sk:= G_

# 