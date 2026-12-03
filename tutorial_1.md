# DSP — Tutorial 1: Reflections & Formula Bank

**Status:** All four tasks discussed. Most answers checked in conversation; some algebra was skipped or done with assistance, so this is not a fully independent exam attempt.

## Task 1 — Signals and systems

**What clicked**
- Cascaded LTI systems: convolution in time becomes multiplication in the z-domain.
- The *impulse response* is the output for input `δ[n]`; its Z-transform is the system function `H(z)`.
- For `h₂[n] = u[n] − u[n−2]`, only samples at `n = 0,1` are nonzero.
- Graphical convolution (flip/slide/multiply/sum) is valid; delayed impulses give a shortcut.

**Formulas**
- `X(z) = Σ_n x[n] z^(−n)`
- `Y(z) = X(z) H(z)`; for a cascade, `H(z) = H₁(z) H₂(z)²`
- `δ[n−k] ↔ z^(−k)`
- `x[n] * δ[n−k] = x[n−k]`

**Sticky point:** Distinguishing input `x[n]`, impulse response `h[n]`, and transfer function `H(z)`; converting a stem plot into Z-transform coefficients; polynomial division.

## Task 2 — System flow graphs

**What clicked**
- Auxiliary signals are names for intermediate nodes; they **do not remove feedback**.
- A gain `−r` multiplies the signal; `z^(−1)` delays it by one sample.
- Form difference equations, Z-transform them, then eliminate auxiliary signals.
- Moving delay blocks requires checking the **whole** input–output relationship.

**Formulas**
- `x[n−1] ↔ z^(−1) X(z)`
- Poles: roots of the denominator **after cancellations**; zeros: roots of numerator.
- For a causal rational LTI system: **BIBO stable iff all uncancelled poles are strictly inside** `|z| < 1`.
- For `z = a + jb`: `|z| = √(a²+b²)`, angle `arg(z)`.
- A two-sample output delay multiplies `H(z)` by `z^(−2)`.

**Sticky point:** Placing delays correctly in feedback paths; understanding poles, zeros, magnitude/angle and stability.

## Task 3 — IIR filter

**What clicked**
- To find `H(z)`, Z-transform the difference equation under zero initial conditions.
- If numerator and denominator have equal degree: **polynomial division first**, then partial fractions.
- An IIR response can decay forever without becoming exactly zero; stability and finite duration are different.
- The frequency response comes from `H(z)` evaluated on the unit circle.

**Formulas**
- `H(z) = Y(z)/X(z)`
- `1/(1−az^(−1)) ↔ a^n u[n]` (causal, ROC `|z|>|a|`)
- `1/(z−a) ↔ a^(n−1) u[n−1]`
- `H(e^(jω)) = H(z)|_(z=e^(jω))` when the unit circle lies in the ROC
- `e^(j0)=1`, `e^(jπ)=−1`

**Sticky point:** Partial fractions and inverse Z-transform pairs; distinguishing `H(e^(jω))` from its magnitude at one frequency. This was the most assisted task.

## Task 4 — Digital filter specifications

**What clicked**
- A low-pass passes lower frequencies, attenuates higher ones.
- The pass-band is constrained near gain 1; the stop-band must lie below a small threshold.
- **Transition-band samples are not subject to either pass- or stop-band limit** unless additional constraints are given.
- A tolerance plot shows *allowed bounds*, not the actual response.

**Formulas**
- `ω = 2π f / f_samp` (rad/sample)
- `Δω = ω_s − ω_p`
- `G_dB = 20 log₁₀(A)`; `A = 10^(G_dB/20)`
- Tutorial convention: `α_p = 10^(R_p/20)−1` for the **positive** ripple limit
- Stop-band magnitude limit: `α_s = 10^(−A_s/20)`
- Pass-band bounds: `1−α_p ≤ |H(e^(jω))| ≤ 1+α_p`; stop-band: `|H(e^(jω))| ≤ α_s`

**Subtlety to revisit:** A symmetric **±1 dB** requirement is *not symmetric in linear amplitude*. The tutorial's symmetric `1±α_p` convention should be interpreted carefully when checking the negative-dB side.

## Quick review priorities

1. Re-derive the inverse Z-transform pair from the geometric series.
2. Independently write auxiliary-signal equations for a feedback graph.
3. Practice poles/zeros and the unit-circle stability test.
4. Redraw a pass/transition/stop tolerance diagram without help.

**Study preference:** One question at a time; hints and conceptual checks first. Skip routine algebra when requested, but **do not reveal upcoming solutions**.
