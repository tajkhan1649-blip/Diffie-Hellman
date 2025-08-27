1)Diffie–Hellman Key Exchange: 

•	Public Parameters
•	Both parties agree on a prime number P and a primitive root G.
•	Private Key Selection
•	Alice chooses a private key a.
•	Bob chooses a private key b.
•	Public Key Generation
•	Alice computes x = G^a mod P.
•	Bob computes y = G^b mod P.
•	Shared Secret Computation
•	Alice computes ka = y^a mod P.
•	Bob computes kb = x^b mod P.
•	Result
•	Both ka and kb are equal, producing a shared secret key known only to Alice and Bob.

