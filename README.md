# Erdős Problems #385 and #430 — F(n) − n ≥ 0.8·√n for every n from 7,937,424,360 to 10^17

Let p(m) be the least prime factor of m and F(n) = max{ m + p(m) : m < n, m composite }.

* **#385** asks (i) whether F(n) > n for all large n, and (ii) whether F(n) − n → ∞.
* **#430** (the greedy decreasing sequence from n − 1 of integers all of whose prime factors exceed n − a_i) contains a
  composite term iff F(n) > n, so it is equivalent to #385(i) (see the erdosproblemaday reports
  [#385](https://erdosproblemaday.com/report/385) and [#430](https://erdosproblemaday.com/report/430)).

Trivially F(n) − n < √n.

**This repository does not solve either problem.** It is a finite computational result (PARTIAL). Previously published
ranges: F(n) > n verified to 10^10 (erdosproblemaday #430, semiprime interval cover); F computed exactly for n < 5·10^11
(A. K. Malek, hexagon:2612.00213); exceptions to F(n) > n below 10^11 (github.com/leandrejack-afk/erdos-computations, github.com/josecox13/erdos-430-partial);
F(n) > n for 10^4 < n ≤ 1.0011·10^12 apart from the two known values (github.com/Sanexxxx777/erdos-computational-bounds).

## Result

**Theorem (computer-assisted).**

1. F(n) − n ≥ 0.8·√n for every integer n with 7,937,424,360 ≤ n ≤ 10^17. The threshold is sharp:
   F(7,937,424,359) − 7,937,424,359 < 0.8·√7,937,424,359.
2. F(n) − n ≥ 0.7·√n for every integer n with 790,192,478 ≤ n ≤ 10^17 (sharp at 790,192,477).
3. Consequently F(n) > n for every 267,680 < n ≤ 10^17: there are exactly 100 integers 5 ≤ n ≤ 10^17 with F(n) ≤ n
   (all with F(n) = n, the last being 267,672 and 267,680). Equivalently, for #430, the sequence consists only of
   primes for exactly those 100 values of n in [5, 10^17] (previously: up to 10^10).

Part 1 is a pointwise version, on a long finite range, of Malek's almost-all theorem F(n) = n + (1 − o(1))√n.

## How it is proved

* **Exact part, n ≤ 2·10^10** (`src/exact.c`): segmented least-prime-factor sieve and running maximum of m + p(m).
  Reproduces every published figure: the 100 exceptions, last 267,680; minima per decade (e.g. 255 at 1,064,423;
  6,041 at 109,505,933); Malek's per-dyadic-block minima of (F(n) − n)/√n (0.501 on [2^24, 2^25), …).
  Outputs: `results/exact_1e10.txt`, `results/exact_1e10_2e10.txt`.
* **Certificate part, 10^10 ≤ n ≤ 10^17** (`src/cover.c`): a chain of semiprime certificates. Primes r ≤ s with
  m = r·s < n give p(m) = r and F(n) ≥ m + r, so every n with m < n and m + r − n ≥ c√n has F(n) − n ≥ c√n.
  Margin checked at the right end of each block with exact integers (16·y ≤ 25·T²). With c = 4/5 every integer
  of [10^10, 10^17] is covered, with no failure (`results/cover_F.txt`: 3,855,386,657 certificates). The run was made with `src/cover_v1_used_for_run.c`, which differs from `src/cover.c` only in thread scheduling and logging.
* **Independent re-verification** (`checks/check.c`): separately written, own sieve, a different choice rule
  (first admissible prime scanning down from √n), binary-searched block ends, and deterministic Miller–Rabin on
  every 4096th certificate. Output `results/check_F.txt`.
  A second Claude session reran this checker on another machine over the whole range [10^10, 10^17] (256 chunks, 231 min): uncovered = 0, VERIFIED (`results/check_F_second_session.txt`; its block counter overflowed when printing, which does not affect the uncovered count).
* **Python checks** (`checks/brute_check.py`): F from the definition for small n, the 100 exceptions up to 3·10^5,
  random spot checks in [10^11, 10^17] with Miller–Rabin.

## Reproduce

```
gcc -O2 -march=native -o exact src/exact.c -lpthread -lm
./exact 1 10000000001 4 64 ; ./exact 10000000000 20000000001 4 32
gcc -O2 -march=native -o cover src/cover.c -lpthread -lm
./cover F 4 5 10000000000 100000000000000000 4 256        # about 95 min on 4 cores
gcc -O2 -march=native -o check checks/check.c -lpthread
./check F 4 5 10000000000 100000000000000000 4 256        # about 2 h on 4 cores (3,855,455,281 blocks, 941,146 Miller-Rabin spot checks)
python3 checks/brute_check.py
```

## Honest limits

* Finite range only; it proves neither F(n) > n for all large n nor F(n) − n → ∞ (parity barrier; see Tao's post
  "Erdős problem #385, the parity problem, and Siegel zeroes", 2024).
* Primality in the cover rests on a sieve checked against a second, independent sieve plus sampled Miller–Rabin;
  no human has checked the run. Done with Claude (Anthropic); a separate
  Claude instance reviewed the code blind and found no error in the certificate logic.
