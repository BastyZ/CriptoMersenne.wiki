# Key Encapsulation and decapsulation
Let Enc, Dec be the encryption and decryption algorithms as defined in [Encryption section](https://github.com/BastyZ/CriptoMersenne/wiki/Encryption) and [Decryption section](https://github.com/BastyZ/CriptoMersenne/wiki/Decryption). In addition to this, our transformation uses three random oracles H₁, H₂ and H₃ that all take as input a λ-bit string and output a uniformly random string of Hamming weight _h_ on _n_ bits. It is quite easy to construct instantiation for H₁, H₂ and H₃ using an expandable hash function.

# Encapsulation
Given the public key _pk_=(_R,T_), the algorithm *Encaps* proceeds as follows:
1. Pick a uniformly random λ-bit string _K_.
2. Let _A=H₁(K),_ _B=H₂(K)_ and _B₂=H₃(K)._
3. Let _C=(C₁,C₂)_, where _C₁=A∙R+B₁_, and _C₂=E(K)_ ⊕ (_A∙T+B₂_)
4. Output _C,K_.

# Decapsulation
Given a ciphertext _C=(C₁,C₂)_, and _sk=F_, the decapsulation algorithm *Decaps* proceeds as follows:
1. Compute _K'=D( (F∙C₁)_ ⊕ _C₂)_.
2. Let _A'=H₁(K')_, _B'₁=H₂(K'),_ and _B₂=H₃(K')_
3. Let _C'=(C'₁,C'₂),_ where _C'₁=A'∙R+B'₁,_ and _C'₂=E(K')_ ⊕ (_A'∙T+B'₂_)
4. If _C=C',_ output _K'_, else output ⟂.