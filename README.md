# PRNG cryptanalysis lab

Write-up of a school project at ENSIBS on pseudo-random generators. I implemented several generators in Python, I tested them with basic statistical checks, and I broke two of the non-cryptographic ones on data I generated myself.

The original Python sources were not in the Moodle deposit I still have, so this repository is the lab report rewritten in my own words, not a drop-in copy of the code. If I find the sources again I will add them here.

The attacks stay in a lab setting. I only ran them on streams I produced locally. Do not use this against a live system.

## Generators I studied

- LCG, a linear congruential generator
- MT19937, the Mersenne Twister
- Box-Muller, to get a Gaussian distribution from a uniform one
- Hash DRBG, following the idea of NIST SP 800-90A
- Blum Blum Shub
- the system generator through `os.urandom`
- a small hybrid XOR construction

## Tests

I looked at Shannon entropy per byte, a chi-square test on byte uniformity, autocorrelation, and a Kolmogorov-Smirnov test. Those tests are useful to spot obvious bias. They are not enough to call a generator safe.

## Attacks

On the LCG, three consecutive outputs were enough to recover the multiplier and the increment, once the modulus is known. After that, the rest of the stream is predictable.

On MT19937 I collected 624 consecutive outputs, which is the size of the internal state. The tempering steps are reversible, so I could untemper each value, rebuild the state, and run a clone that follows the same sequence.

The project was graded 17 out of 20.

## What I take from it

A generator can look fine on statistical tests and still be useless for cryptography. LCG and MT19937 are fine for simulations. For keys and tokens I would use a CSPRNG, even if it is slower.
