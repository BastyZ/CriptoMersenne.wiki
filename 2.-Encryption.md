# 3 Basic bit-by-bit encryption

The encryption algorithm chooses two independent strings _A_, _B_ uniformly at random from all strings with Hamming weight _h_. A bit _b_ is encrypted as

C = Enc(_pk_,_b_) = (-1)^_b (A·H+B)_

# 4 Message block encryption

The encryption algorithm chooses three strings _A_, _B1_, _B2_ independently and uniformly at random from all strings with Hamming weight _h_. Let _(E, D)_ be the encoding and decoding algorithms of an error correcting code that we choose later. The message _m_ ∈ _{0, 1}^λ_ is encrypted as

Enc(_pk,m_) = (_C1,C2_) = ( _A·R+B1_, (_A·T+B2_) ⊕ _E(m)_ )

Here _E_:{0,1}^λ -> {0,1}^n is a suitably chosen error correcting code and ⊕ denotes the bitwise XOR operation