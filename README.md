# UMC · Independent verification of mathematical results

I’m **pinfloyd**, the developer of UMC, a system for checking AI-generated results. UMC tests mathematical claims by recomputing them from published data. AI coding agents write the verification programs inside UMC. I run the final checks myself.

## Erdős minimum overlap problem · Constant 1b

**UMC independently reproduced Kairui Feng’s upper bound of `0.380855629031502489`.** [Terence Tao’s optimization constants registry](https://github.com/teorth/optimizationproblems/blob/6ad9243606893646a61c26d73c9d0f21105a5701/constants/1b.md?plain=1#L42) records the replay by **@pinfloyd** and retains the asterisk on Feng2026b.

On 6 December 2026, I ran two independently written Python verifiers on Feng’s published data. Both checked all **4,816,895 shifts** and returned the same exact fraction and maximizing shift, `k = +780144`.

### Why the last digit matters

The exact maximum overlap for Feng’s construction lies strictly between `0.380855629031502488` and `0.380855629031502489`. The larger number is a valid upper bound. Lowering its last digit by one would make the claim too strong for this construction.

[Reproduce the calculation](https://github.com/pinfloyd/erdos-1b-replay#reproduce-the-calculation) · [See the exact fraction](https://github.com/pinfloyd/erdos-1b-replay#result) · [Read the verification in discussion #565](https://github.com/teorth/optimizationproblems/pull/565#issuecomment-7464415206)

Both verifiers use only the Python standard library. On my machine, they finished in 10.35 and 12.10 seconds.
