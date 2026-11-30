# Notes on the PRNG project

I wrote this after the report, in a shorter form.

## LCG

The next value is a times the current value, plus c, modulo n. If n is known and I see x1, x2 and x3, I can cancel c by subtracting the two transition equations, then recover a with a modular inverse, then recover c. After that I can predict the following outputs.

## MT19937

The state is 624 values of 32 bits. Before each output, the generator applies a tempering made of shifts and XOR. Those operations are bijections, so they can be inverted. With one full window of outputs I can rebuild the state at that time and keep generating the same stream.

## Why CSPRNG are different

Hash DRBG starts from a seed that mixes entropy and then keeps a hash-based state. Blum Blum Shub uses a modulus built from two primes and is slow, but it is designed so that you cannot walk the state backwards easily. Statistical tests passed by MT19937 did not stop the cloning attack, which is exactly the lesson I want to remember.
