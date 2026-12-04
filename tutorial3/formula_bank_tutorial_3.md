# Formula bank — Tutorial 3

Open-book DSP exam reference. Living notes, organized by tutorial task.

**Coverage so far:** Task 1(a–e) and Task 2(a–d). Task 1 Python implementation and Task 3 remain pending.

[Task 2 revision guide, including signal flow graphs](task2.md)

Source: DSP Tutorial 3, Winter Term 2026/27, Tasks 1–2 (specifications). The design and delay formulas below are supporting DSP formulas from our study session, not a transcription of the tutorial.

## Task 1 — DTMF system

### Frequency normalization

$$
\omega=\frac{2\pi f}{f_s},\qquad \Delta\omega=\frac{2\pi\Delta f}{f_s}
$$

Here $f_s$ is sampling frequency in Hz, and $\omega$ is in rad/sample.

For a bandpass centered at $\omega_m$ with full passband width $B_p$ and transition width $\Delta\omega$ per side (all in rad/sample):

$$
\omega_{p1}=\omega_m-\frac{B_p}{2},\qquad
\omega_{p2}=\omega_m+\frac{B_p}{2}
$$

$$
\omega_{s1}=\omega_{p1}-\Delta\omega,\qquad
\omega_{s2}=\omega_{p2}+\Delta\omega
$$

Ideal window-design cutoffs are at the transition midpoints:

$$
\omega_{c1}=\frac{\omega_{s1}+\omega_{p1}}{2},\qquad
\omega_{c2}=\frac{\omega_{p2}+\omega_{s2}}{2}
$$

$$
|H_d(e^{j\omega})|=
\begin{cases}
1,&\omega_{c1}\leq|\omega|\leq\omega_{c2}\\
0,&\text{otherwise}
\end{cases}
$$

The ideal response is symmetric about zero frequency on $[-\pi,\pi]$ for a real filter.

### Decibel conversion and tolerances

$$
G_{\mathrm{dB}}=20\log_{10}|H|,\qquad |H|=10^{G_{\mathrm{dB}}/20}
$$

For positive stopband attenuation $A_s$ and maximum passband deviation $R_p$ in dB:

$$
\delta_s=10^{-A_s/20}
$$

For unity nominal gain, if both positive and negative dB limits must be satisfied by symmetric linear ripple:

$$
\delta_p=\min(10^{R_p/20}-1,\;1-10^{-R_p/20})
$$

Some course exam solutions use the upper-side convention $\delta_p=10^{R_p/20}-1$. Follow the convention stated in the question. If ripple is specified peak-to-peak instead, the conversion differs.

### Kaiser window

Required attenuation:

$$
A=-20\log_{10}\min(\delta_p,\delta_s)
$$

Estimated minimum filter length:

$$
N=\left\lceil\frac{A-8}{2.285\Delta\omega}+1\right\rceil
$$

Shape parameter:

$$
\beta=
\begin{cases}
0.1102(A-8.7),& A>50\\
0.5842(A-21)^{0.4}+0.07886(A-21),&21\leq A\leq50\\
0,&A<21
\end{cases}
$$

Use the narrowest transition if the attenuation requirements are identical. The length formula is an empirical estimate; verify the designed response.

### FIR convolution, length and group delay

For a causal FIR of length $N$:

$$
y[n]=\sum_{k=0}^{N-1}h[k]x[n-k]
$$

$$
\text{filter order}=N-1
$$

For a causal linear-phase FIR:

$$
\alpha=\frac{N-1}{2}\quad\text{samples},\qquad
\tau_g=\frac{N-1}{2f_s}\quad\text{seconds}
$$

Even lengths give half-integer group delay. No future measurements are required. Group delay is distinct from computation time.

Number of samples in a tone of duration $T$:

$$
L\approx f_sT
$$

If a maximum group delay $T_{\max}$ is imposed:

$$
N_{\max}=\left\lfloor2f_sT_{\max}\right\rfloor+1
$$

This is a group-delay bound, not a sufficient guarantee of tone detection within the signal duration. Long filters also incur transient effects and computational cost; a narrow transition generally increases length and delay.

## Task 1(e–h) — Goertzel algorithm

Efficiently evaluates a selected frequency rather than computing the entire DFT. Useful for DTMF detection.

For a block of $N$ input samples and target frequency $f_m$:

$$
k=\frac{f_m}{f_s}N,\qquad
\omega_m=\frac{2\pi k}{N},\qquad
a=2\cos\omega_m,\qquad b=-e^{-j\omega_m}
$$

From the signal flow graph in Tutorial 3, Task 1(e), with internal state $v[n]$ (called $z(n)$ in the tutorial):

$$
v[n]=x[n]+av[n-1]-v[n-2]
$$

$$
y[n]=v[n]+bv[n-1]
$$

Taking the Z-transform with zero initial conditions:

$$
H(z)=\frac{Y(z)}{X(z)}
=\frac{1+bz^{-1}}{1-az^{-1}+z^{-2}}
$$

General exam skill: write an equation for each internal node, apply $z^{-1}$ for every unit delay, then eliminate internal variables.

Python implementation (f–h) not covered yet.

## Task 2 — IIR filter design: Bilinear transform

### Step 1 — Frequency prewarping

$$
\Omega=\frac{2}{T_d}\tan\left(\frac{\omega}{2}\right)
$$

- $\omega$: digital angular frequency in rad/sample.
- $\Omega$: analog angular frequency in rad/s.
- $T_d$: sampling period in seconds.

Prewarp both passband and stopband edges before designing the analog prototype. This compensates for the nonlinear frequency mapping of the bilinear transform.

For Tutorial 3, Task 2, $T_d=2$, $\omega_p=0.24\pi$, and $\omega_s=0.5\pi$:

$$
\Omega_p=\tan(0.12\pi)\approx0.3959,\qquad
\Omega_s=\tan(0.25\pi)=1
$$

### Step 2 — Butterworth lowpass filter order

For a unity-DC-gain analog Butterworth lowpass:

$$
|H_c(j\Omega)|^2=\frac{1}{1+(\Omega/\Omega_c)^{2N}}
$$

Here $N$ is the filter order and $\Omega_c$ is the half-power (approximately -3 dB) cutoff.

For positive passband and stopband attenuation specifications $A_p,A_s$ in dB, with $\Omega_s>\Omega_p>0$:

$$
N=\left\lceil\frac{\log\left(\frac{10^{A_s/10}-1}{10^{A_p/10}-1}\right)}{2\log(\Omega_s/\Omega_p)}\right\rceil
$$

Use the same logarithm base in numerator and denominator. The exponent uses 10 rather than 20 because the response is magnitude squared. Round up to meet both specifications.

For Task 2, the prewarped edges and $A_p=1$ dB, $A_s=4$ dB give $N=1$.

### Step 3 — Deriving order and cutoff from attenuation specifications

Attenuation in positive dB for the Butterworth lowpass:

$$
A(\Omega)=-10\log_{10}|H_c(j\Omega)|^2
=10\log_{10}\left[1+(\Omega/\Omega_c)^{2N}\right]
$$

At the half-power cutoff, $\Omega=\Omega_c$, the squared magnitude is $1/2$ and the gain is approximately -3.0103 dB.

Meet the passband specification exactly and require at least the specified stopband attenuation:

$$
(\Omega_p/\Omega_c)^{2N}=10^{A_p/10}-1
$$

$$
(\Omega_s/\Omega_c)^{2N}\geq10^{A_s/10}-1
$$

Dividing eliminates the unknown cutoff and yields

$$
(\Omega_s/\Omega_p)^{2N}\geq
\frac{10^{A_s/10}-1}{10^{A_p/10}-1}
$$

Taking logarithms and rounding the lower bound up gives the order formula in Step 2. Once the integer order is fixed, solve the passband equality for the cutoff:

$$
\Omega_c=\frac{\Omega_p}{(10^{A_p/10}-1)^{1/(2N)}}
$$

For Task 2, $N=1$ gives $\Omega_c\approx0.7781$ rad/s.

### Step 4 — From squared magnitude to the analog transfer function

For a real-coefficient analog filter:

$$
|H_c(j\Omega)|^2=H_c(j\Omega)H_c(-j\Omega)
$$

With $s=j\Omega$, substitute $\Omega^2=-s^2$ into the squared Butterworth magnitude:

$$
H_c(s)H_c(-s)=\frac{1}{1+(-1)^N(s/\Omega_c)^{2N}}
$$

Do not take the square root of the squared magnitude to construct a causal filter. Find the poles of this rational product and select the left-half-plane poles for the causal, stable analog prototype.

### Stability — analog s-plane versus digital z-plane

For causal rational LTI filters (after pole-zero cancellation):

- Analog: every pole must lie in the open left half-plane, $\operatorname{Re}(s_i)<0$.
- Digital: every pole must lie strictly inside the unit circle, $|z_i|<1$.

Why: analog natural modes $e^{st}=e^{\sigma t}e^{j\Omega t}$ decay when $\sigma<0$. Digital natural modes $z^n=r^ne^{j\omega n}$ decay when $r<1$. A pole on the boundary does not meet the BIBO stability condition.

For the first-order Butterworth example:

$$
1-(s/\Omega_c)^2=0
\quad\Rightarrow\quad s_{1,2}=\pm\Omega_c
$$

Retain the negative pole for the causal stable analog filter. Its denominator is $s-s_1=s+\Omega_c$.

### Step 5 — Normalize the analog lowpass gain

For stable Butterworth poles $s_i$, construct the denominator from the factors $(s-s_i)$ and choose the numerator $K$ so that $H_c(0)=1$:

$$
H_c(s)=\frac{K}{\prod_{i=1}^{N}(s-s_i)},\qquad K=\prod_{i=1}^{N}(-s_i)
$$

For the first-order example, $s_1=-\Omega_c$:

$$
H_c(s)=\frac{\Omega_c}{s+\Omega_c}\approx\frac{0.7781}{s+0.7781}
$$

### Step 6 — Bilinear transform: analog to digital transfer function

$$
s=\frac{2}{T_d}\frac{1-z^{-1}}{1+z^{-1}}
$$

$$
H(z)=H_c\left(\frac{2}{T_d}\frac{1-z^{-1}}{1+z^{-1}}\right)
$$

For frequency responses, evaluate the analog transfer function at $s=j\Omega$ and the digital transfer function at $z=e^{j\omega}$. These evaluations are distinct from the bilinear substitution used to obtain the digital transfer function.

For Tutorial 3, $T_d=2$, so the substitution simplifies to

$$
s=\frac{1-z^{-1}}{1+z^{-1}}
$$

Substituting into the first-order analog prototype and multiplying through by $1+z^{-1}$ gives

$$
H(z)=\frac{\Omega_c(1+z^{-1})}{(2/T_d+\Omega_c)+(\Omega_c-2/T_d)z^{-1}}
$$

Normalize by dividing numerator and denominator by the constant denominator coefficient. For Task 2(b):

$$
H(z)\approx\frac{0.7781+0.7781z^{-1}}{1.7781-0.2219z^{-1}}
\approx\frac{0.4376+0.4376z^{-1}}{1-0.1248z^{-1}}
$$

### Step 7 — IIR implementation and Direct Form II (Task 2c)

For a normalized rational digital transfer function,

$$
H(z)=\frac{\sum_{k=0}^{M}b_k z^{-k}}{1+\sum_{k=1}^{N}a_k z^{-k}},
$$

the corresponding difference equation is

$$
y[n]=\sum_{k=0}^{M}b_k x[n-k]-\sum_{k=1}^{N}a_k y[n-k].
$$

An uncancelled nonzero pole in a causal rational transfer function gives an infinite impulse response. Exact direct convolution would require infinitely many terms; recursive implementation avoids this.

Direct Form II introduces an internal signal $v[n]$ and shares a delay line:

$$
v[n]=x[n]-\sum_{k=1}^{N}a_k v[n-k]
$$

$$
y[n]=\sum_{k=0}^{M}b_k v[n-k].
$$

This requires $\max(M,N)$ delay elements, rather than separate input and output delay lines.

For Task 2(c):

$$
v[n]=x[n]+0.1248v[n-1]
$$

$$
y[n]=0.4376v[n]+0.4376v[n-1]
$$

Signal flow: add the input and the delayed internal signal multiplied by $0.1248$ to produce $v[n]$. Pass $v[n]$ through one unit delay to obtain $v[n-1]$. Multiply the current and delayed internal signals by $0.4376$ each and sum them to obtain the output.

### Step 8 — Effect of design specifications (Task 2d)

- Wider transition band: the minimum required order decreases or stays the same.
- Narrower transition band: the minimum required order increases or stays the same.
- Allowing more passband attenuation (larger $A_p$) or less stopband attenuation (smaller $A_s$) relaxes the requirements and reduces or preserves the minimum order.
- Stricter requirements have the reverse effect.

These trends assume the other relevant specifications are fixed and a valid lowpass design. Since the filter order is an integer, a small change may leave it unchanged.

For the full derivation and Direct Form II signal flow graph, see [task2.md](task2.md).

## Task 3 — IIR filter design: Impulse invariance method

Pending study.
