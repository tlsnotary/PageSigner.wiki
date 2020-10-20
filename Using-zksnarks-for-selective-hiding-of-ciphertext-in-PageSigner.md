UPDATE: There is a better technique for achieving the same thing as desribed below. It doesn't involve zk proofs . I'm gonna leave this write-up here for future references.

### ---What we are trying to achieve:


Given that the prover has the encrypted ciphetext string and the verifier knows the AES-GCM encryption key as well as AES-GCM IV, we are trying to find a way for the prover to redact out some pieces of the encrypted string, while still allowing the verifier to authenticate the ciphertext. 


###  ---Explanation of GHASH:



In AES GCM the authentication function is called GHASH and is described in detail here:
https://en.wikipedia.org/wiki/Galois/Counter_Mode

For each block of ciphertext X (16 bytes) the computation is performed:

(X xor S) * H (mod Field) = S_new, where

S - the GHASH state from the previous round. (16 bytes)

H is the result of encrypting a string of 128 zero bits with the same AES encryption key with which the ciphertext that we are authenticating was encrypted. This value is known to the verifier because he knows the AES encryption key. (16 bytes)

Field  is a constant x^128 + x^7 + x^2 + x + 1 (16 bytes)

S_new - new GHASH state used for the next block of ciphertext (16 bytes) 


The result of the final GHASH round is called the authentication tag and it is appended to the end of the ciphertext (just like MAC in AES-CBC mode)


###  ---What we are trying to achieve in other words.

Let's say that the prover hides the 4th block of the ciphertext (X_4) and sends the ciphertext with AES key and IV to the verifier.
Now the verifier is able to compute GHASH's state (S_3) only up to the third ciphertext block (X_3). He cannot continue computing GHASH because the 4th ciphertext block is missing. 
The prover supplies the verifier with the GHASH's state S_4 and only then the verifier can continue to compute GHASH.

But the prover must prove that S_4 which he supplied was the result of computing (X_4 xor S_3) * H (mod Field).
At the same time the prover must not reveal what X_4 is. X_4 is the ciphertext block he hid.


###  ---Using zksnarks

zksnarks are used to prove that you know "something" without revealing that "something"

In our case we need to prove that we know such X_4 that after computing

(X_4 xor S_3) * H (mod Field) we will get S_4 (without revealing X_4)

As discussed earlier S_3, S_4, H are all publicly known variables.

Thus the pseudocode for a zksnark circuit will look like:

    private input X_4
    public input S_3
    public input S_4
    public input H
    const Field

    var xored = X_4 xor S_3
    var remainder = (xored * H) % Field // % - modulo operator 
    assert(S_4 == remainder)

If the last assertion (or "constraint" in zksnark terms) holds then the circuit is verified correctly.







