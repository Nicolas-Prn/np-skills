---
name: python-speedup
description: "Make slow Python run faster without changing what it computes: notebooks, simulations, Monte Carlo, numerical loops, data processing. Use when Nicolas says code or a notebook is slow, asks to speed it up, optimise it, parallelise it or use the GPU, or when a run he waits on takes minutes."
---

# Python speedup

Nicolas wants shorter runs, not new code to learn. You rewrite only the slow part, keep the rest of his code as he wrote it, and prove the results did not change. Every speedup you report is **measured**, never estimated.

If `/etc/devbox/README.md` exists, read its "Making Python faster" section first: it holds the machine's measured numbers (CPU threads, GPU through PyTorch) and what is installed.

## Steps

1. **Baseline.** Run the slow part as it is, with a fixed seed where randomness is involved. Record its wall time and its outputs (values, arrays, plotted series). If the full run takes many minutes, shrink the problem size proportionally for the experiments and say so. Done when you hold a time and a reference output.
2. **Locate the hot spot.** Profile (`cProfile`, `%prun`, or timing blocks) until you can name the few lines that take most of the time. Optimising elsewhere is wasted work. Done when one region accounts for most of the runtime.
3. **Choose the technique** from the table below, starting from the top. Prefer the smallest change that removes the bottleneck.
4. **Rewrite that region only.** Keep the original next to it (renamed, or behind a flag) until step 5 passes.
5. **Verify equivalence.** Deterministic code: `numpy.allclose` against the reference. Random code: the numbers differ by construction (different generators), so compare the statistics that matter (means, variances, quantiles, plotted curves) within their Monte Carlo error. Done when every output Nicolas uses agrees.
6. **Measure and report**: a short table with the old time, the new time and the factor, on the real problem size, plus one line on what changed. Then remove the kept original.

## Choosing the technique

| Shape of the slow part | Technique |
|---|---|
| Python loops over numbers (time steps, simulations, Monte Carlo, ODE/SDE) | Numba: `@numba.njit(parallel=True, fastmath=True)`, `numba.prange` over independent runs, inner sequential loop untouched. Usually 50 to 200 times faster. |
| The same operation over whole arrays, written element by element | NumPy vectorisation across the independent dimension. |
| Very many independent runs (tens of thousands or more), large matrices, neural networks | PyTorch on the GPU, vectorised across runs: create tensors with `device="cuda"`, keep them there for the whole loop, transfer once at the end. Use `float32` unless the problem needs double precision: consumer GPUs are much slower in `float64`. |
| Independent calls of a function Numba cannot compile (pandas, external libraries) | `joblib.Parallel(n_jobs=-1)` over the calls. |
| pandas row loops (`iterrows`, `apply` with Python functions) | Vectorised pandas/NumPy operations. |

## Numba pitfalls

- Inside `njit`, use NumPy arrays, scalars and `math`/`np` functions only. Lists of objects, pandas and dicts of mixed types push it to fail or fall back.
- The first call compiles (about a second): time the second call.
- `prange` only over truly independent iterations; accumulate into per-iteration array slots, never into one shared variable.
- Random numbers: call `np.random` inside the jitted function. Each thread has its own stream, so results are reproducible in distribution, not bit for bit.

## When not to bother

If the run already takes seconds, or the slow part is waiting on files, network or plotting, say so and leave the code alone.
