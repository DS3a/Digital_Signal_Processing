# Tutorial 3 — Task 2: IIR Filter Design (Bilinear Transform)

**Revision priority: converting a transfer function into a signal flow graph (part c).**

Source: DSP Tutorial 3, Winter Term 2026/27, page 3, Task 2. This guide contains our worked solution and supporting explanations, not an official solution sheet.

[Back to the formula bank](formula_bank_tutorial_3.md)

## Given specifications

| Specification | Value |
|---|---:|
| Digital passband edge | $0.24\pi$ rad/sample |
| Digital stopband edge | $0.5\pi$ rad/sample |
| Maximum passband attenuation | $A_p=1$ dB |
| Minimum stopband attenuation | $A_s=4$ dB |
| Sampling period | $T_d=2$ |
| Analog prototype | Butterworth lowpass |

Design sequence: digital specifications → prewarp → analog Butterworth design → bilinear transform → digital transfer function → implementation.

## 2a(i) — Minimum order and 3 dB cutoff

### Step 1: Prewarp the digital frequencies

The bilinear transform maps frequencies nonlinearly. Work backward to find the required analog edges before designing the analog prototype.

$$
\Omega=\frac{2}{T_d}\tan\left(\frac{\omega}{2}\right)
$$

$$
\Omega_p=\tan(0.12\pi)\approx0.3959,\qquad
\Omega_s=\tan(0.25\pi)=1
$$

### Step 2: Understand the Butterworth response

$$
|H_c(j\Omega)|^2=\frac{1}{1+(\Omega/\Omega_c)^{2N}}
$$

- $N$: analog filter order.
- $\Omega_c$: analog half-power cutoff. At this frequency the squared magnitude is $1/2$, equivalent to about -3 dB.
- $|H_c(j\Omega)|$: amplitude gain. Its square is power gain.
- $\Omega_p$ is the passband edge, not necessarily the cutoff.

Attenuation is expressed as a positive number:

$$
A=-20\log_{10}|H_c(j\Omega)|
=-10\log_{10}|H_c(j\Omega)|^2
$$

$$
|H_c(j\Omega)|=10^{-A/20},\qquad
|H_c(j\Omega)|^2=10^{-A/10}
$$

### Step 3: Eliminate the unknown cutoff to find the order

Meet the passband specification exactly and meet or exceed the stopband attenuation.

$$
10^{-A_p/10}=\frac{1}{1+(\Omega_p/\Omega_c)^{2N}}
$$

Take the reciprocal and subtract 1:

$$
(\Omega_p/\Omega_c)^{2N}=10^{A_p/10}-1
$$

Likewise, for the stopband:

$$
(\Omega_s/\Omega_c)^{2N}\geq10^{A_s/10}-1
$$

Divide the stopband expression by the passband expression to eliminate $\Omega_c$:

$$
(\Omega_s/\Omega_p)^{2N}\geq
\frac{10^{A_s/10}-1}{10^{A_p/10}-1}
$$

Take logarithms and round the required order up:

$$
N=\left\lceil
\frac{\log\left(\frac{10^{A_s/10}-1}{10^{A_p/10}-1}\right)}
{2\log(\Omega_s/\Omega_p)}
\right\rceil
=\lceil0.9523\rceil=1
$$

### Step 4: Find the cutoff

Now that $N$ is known, rearrange the passband equality:

$$
\Omega_c=\frac{\Omega_p}{(10^{A_p/10}-1)^{1/(2N)}}
\approx0.7781
$$

The 1 dB requirement at the passband edge determines where the 3 dB cutoff must lie.

## 2a(ii) — Analog poles and transfer function

Do not simply take the square root of the squared magnitude. For real filter coefficients:

$$
|H_c(j\Omega)|^2=H_c(j\Omega)H_c(-j\Omega)
$$

Use $s=j\Omega$, so $\Omega^2=-s^2$. With $N=1$:

$$
H_c(s)H_c(-s)=\frac{1}{1-(s/\Omega_c)^2}
$$

Set the denominator to zero:

$$
s=\pm\Omega_c\approx\pm0.7781
$$

For a causal analog filter, keep only the left-half-plane pole $s_1=-0.7781$. Its denominator is $s-s_1=s+0.7781$.

Normalize the DC gain to 1:

$$
H_c(0)=\frac{K}{0.7781}=1
\quad\Rightarrow\quad K=0.7781
$$

$$
\boxed{H_c(s)=\frac{\Omega_c}{s+\Omega_c}
\approx\frac{0.7781}{s+0.7781}}
$$

### Stability reminder

| Domain | Stable causal pole condition | Why |
|---|---|---|
| Analog (s-plane) | $\operatorname{Re}(s_i)<0$ | Exponential mode decays in time |
| Digital (z-plane) | $|z_i|<1$ | Discrete exponential mode decays with sample index |

## 2b — Obtain the digital transfer function

The bilinear substitution is

$$
s=\frac{2}{T_d}\frac{1-z^{-1}}{1+z^{-1}}.
$$

With $T_d=2$, substitute into the analog transfer function:

$$
H(z)=\frac{\Omega_c}{\frac{1-z^{-1}}{1+z^{-1}}+\Omega_c}
$$

Multiply numerator and denominator by $1+z^{-1}$:

$$
H(z)=\frac{\Omega_c(1+z^{-1})}
{(1+\Omega_c)+(\Omega_c-1)z^{-1}}
$$

$$
H(z)\approx\frac{0.7781+0.7781z^{-1}}{1.7781-0.2219z^{-1}}
$$

Divide by the constant denominator coefficient:

$$
\boxed{H(z)\approx\frac{0.4376+0.4376z^{-1}}{1-0.1248z^{-1}}}
$$

Checks: the pole is $z\approx0.1248$ (stable), DC gain is 1, and stopband attenuation at the specified edge is approximately 4.235 dB, exceeding the required 4 dB.

## 2c — Signal flow graph and implementation (revisit this)

### Why is this an IIR filter?

Start with $H(z)=Y(z)/X(z)$. Cross multiply:

$$
(1-0.1248z^{-1})Y(z)=
(0.4376+0.4376z^{-1})X(z)
$$

Take the inverse Z-transform (zero initial conditions), using $z^{-1}$ as a one-sample delay:

$$
y[n]=0.4376x[n]+0.4376x[n-1]+0.1248y[n-1]
$$

The last term feeds back the previous output. After an impulse has passed, this contribution keeps decaying but does not become exactly zero in exact arithmetic. The impulse response is infinite. An uncancelled nonzero pole in a causal rational transfer function implies IIR behavior. Exact direct convolution would require infinitely many terms; recursive implementation uses finitely many operations and memory per sample.

### The general recipe: from H(z) to a graph

1. Normalize the constant denominator coefficient to 1.
2. Identify the numerator coefficients and denominator coefficients.
3. Choose the implementation. For a graph using the minimum number of unit delays, use Direct Form II.
4. Introduce the internal signal $v[n]$. Build the denominator recursion first, reversing the signs of the nonconstant denominator coefficients.
5. Connect numerator multipliers to the current and delayed internal signals, without changing their signs.
6. Sum the numerator branches to obtain the output.

For a normalized transfer function,

$$
H(z)=\frac{b_0+b_1z^{-1}+\cdots+b_Mz^{-M}}
{1+a_1z^{-1}+\cdots+a_Nz^{-N}}
$$

split it as $H(z)=V(z)/X(z)\cdot Y(z)/V(z)$, where

$$
\frac{V(z)}{X(z)}=\frac{1}{1+\sum_{k=1}^{N}a_kz^{-k}},\qquad
\frac{Y(z)}{V(z)}=\sum_{k=0}^{M}b_kz^{-k}
$$

Then the Direct Form II equations are

$$
v[n]=x[n]-\sum_{k=1}^{N}a_kv[n-k]
$$

$$
y[n]=\sum_{k=0}^{M}b_kv[n-k]
$$

Use a shared delay line of length $\max(M,N)$. A multiplier scales a branch; a summation node adds incoming branches; a unit delay stores the previous sample.

### Apply the recipe to this task

| Coefficient | Value | Graph multiplier |
|---|---:|---:|
| $b_0$ | 0.4376 | +0.4376 |
| $b_1$ | 0.4376 | +0.4376 |
| $a_1$ | -0.1248 | +0.1248 (feedback) |

$$
v[n]=x[n]+0.1248v[n-1]
$$

$$
y[n]=0.4376v[n]+0.4376v[n-1]
$$

**Draw this graph:** one unit delay shared between the feedforward and feedback paths.

```mermaid
flowchart LR
    X["x[n]"] --> S((+))
    S --> V["v[n]"]
    V --> B0["× 0.4376"]
    B0 --> O((+))
    O --> Y["y[n]"]
    V --> D["z⁻¹ (unit delay)"]
    D --> V1["v[n−1]"]
    V1 --> A1["× 0.1248"]
    A1 --> S
    V1 --> B1["× 0.4376"]
    B1 --> O
```

Read the graph from its two summation nodes: the left sum produces the current internal state; the right sum produces the output. Only the internal state is delayed.

### How to check your graph

Read the graph back into equations and take the Z-transform.

$$
V(z)=X(z)+0.1248z^{-1}V(z)
$$

$$
Y(z)=(0.4376+0.4376z^{-1})V(z)
$$

Eliminate $V(z)$ to recover the original $H(z)$. If the signs and delay powers match, the graph implements the correct transfer function.

### Practice for later — second-order example

Try drawing a Direct Form II graph with just two delays for this supplementary example (not a tutorial question):

$$
H(z)=\frac{0.2+0.1z^{-1}+0.05z^{-2}}
{1-0.6z^{-1}+0.2z^{-2}}
$$

Check after attempting: the feedback multipliers are +0.6 and -0.2; the feedforward multipliers are +0.2, +0.1 and +0.05. Use one delay from $v[n]$ to $v[n-1]$ and a second from $v[n-1]$ to $v[n-2]$. Both delayed states feed the input summation and the output branches.

## 2d — Effect of changing the specifications

| Change | Effect on minimum order |
|---|---|
| Wider transition band (other relevant specs fixed) | Decreases or stays the same |
| Narrower transition band | Increases or stays the same |
| Larger allowed passband attenuation | Decreases or stays the same |
| Smaller required stopband attenuation | Decreases or stays the same |
| Stricter passband or stopband requirements | Increases or stays the same |

A narrower transition and tighter tolerances require a steeper response. Since the order is an integer, small changes may not change the required order.

## Before the exam

- [ ] Explain why prewarping is needed.
- [ ] Derive order and cutoff from passband/stopband equations.
- [ ] Select stable analog poles and normalize DC gain.
- [ ] Apply the bilinear substitution and normalize the digital denominator.
- [ ] Draw Direct Form II from a first- and second-order transfer function without looking.
- [ ] Recover the transfer function from a signal flow graph.
