# DSP — Transforms

A compact reference for understanding which transform to use and why.

## Big picture

| Transform | Input | Output | Typical use |
|---|---|---|---|
| Laplace | Continuous-time signal | Complex variable $s$ | Analog transfer functions, poles and stability |
| Z-transform | Discrete-time sequence | Complex variable $z$ | Digital transfer functions, poles and stability |
| CTFT | Continuous-time signal | Continuous frequency | Analog spectrum and frequency response |
| DTFT | Discrete-time sequence | Continuous, periodic frequency | Digital spectrum and frequency response |
| DFT | Finite block of $N$ samples | $N$ discrete frequency bins | Numerical spectrum calculation |
| FFT | Finite block of samples | DFT values | Fast algorithm for computing the DFT |

## 1. Laplace transform and CTFT

The imaginary unit $j=\sqrt{-1}$ is a constant, not an additional variable.

The Laplace variable has two real coordinates:

$$
s=\sigma+j\Omega
$$

$$
X_c(s)=\int_{-\infty}^{\infty}x_c(t)e^{-st}\,dt
$$

The kernel separates into an exponential weighting and an oscillation:

$$
e^{-st}=e^{-\sigma t}e^{-j\Omega t}
$$

The continuous-time Fourier transform (CTFT) removes the exponential weighting by setting $\sigma=0$:

$$
X_c(j\Omega)=\int_{-\infty}^{\infty}x_c(t)e^{-j\Omega t}\,dt
$$

$$
X_c(j\Omega)=X_c(s)\big|_{s=j\Omega}
$$

This is the imaginary axis of the s-plane, where only $\Omega$ varies. Angular frequency $\Omega$ is in rad/s.

## 2. Z-transform and DTFT

The Z-transform is the discrete-time counterpart of the Laplace transform.

$$
z=re^{j\omega}
$$

$$
X(z)=\sum_{n=-\infty}^{\infty}x[n]z^{-n}
$$

$$
z^{-n}=r^{-n}e^{-j\omega n}
$$

The discrete-time Fourier transform (DTFT) removes the radial exponential weighting by setting $r=1$:

$$
X(e^{j\omega})=\sum_{n=-\infty}^{\infty}x[n]e^{-j\omega n}
$$

$$
X(e^{j\omega})=X(z)\big|_{z=e^{j\omega}}
$$

This is the unit circle of the z-plane, where only $\omega$ varies. Angular frequency $\omega$ is in rad/sample; the DTFT is periodic with period $2\pi$.

The Fourier transform restrictions above hold in the ordinary absolutely convergent sense when the imaginary axis or unit circle is included in the corresponding region of convergence.

## 3. DFT and FFT

For a block of $N$ samples (zero outside the block), the DFT evaluates its DTFT at $N$ evenly spaced frequencies:

$$
X[k]=\sum_{n=0}^{N-1}x[n]e^{-j2\pi kn/N},
\qquad k=0,\ldots,N-1
$$

$$
\omega_k=\frac{2\pi k}{N},\qquad \Delta f_{\mathrm{grid}}=\frac{f_s}{N}
$$

The DTFT has a continuous frequency axis; the DFT returns a finite set of values. FFT computes the same DFT efficiently. Goertzel evaluates selected frequency values rather than computing the whole DFT.


### Understanding discrete time versus discrete frequency

Discrete time means that the input index $n$ takes integer values. It does NOT mean that the transform variable $z$ is discrete.

- Z-transform: evaluate over the complex plane within the region of convergence.
- DTFT: evaluate at every point of the unit circle, $z=e^{j\omega}$, with continuous $\omega$.
- DFT: evaluate the Z-transform of a finite block of $N$ samples at $N$ equally spaced points on that circle.

$
z_k=e^{j2\pi k/N},\qquad X[k]=X(z_k),\qquad k=0,\ldots,N-1
$

For $N=8$, the frequency angles are $0,\pi/4,\pi/2,3\pi/4,\pi,5\pi/4,3\pi/2,7\pi/4$. The point at $2\pi$ repeats the point at zero.

### Worked example

For $x[n]=[1,2,2,1]$ (zero elsewhere),

$
X(e^{j\omega})=1+2e^{-j\omega}+2e^{-j2\omega}+e^{-j3\omega}.
$

The DTFT accepts any frequency. The four-point DFT evaluates this same formula at the following frequencies:

| k | Frequency | DFT value | Magnitude |
|---|---|---|---|
| 0 | $0$ | $6$ | $6$ |
| 1 | $\pi/2$ | $-1-j$ | $\sqrt{2}$ |
| 2 | $\pi$ | $0$ | $0$ |
| 3 | $3\pi/2$ | $-1+j$ | $\sqrt{2}$ |

The inverse DFT reconstructs the original finite block exactly. For a longer signal, these DFT values describe the selected block, not necessarily the whole signal.

## 4. Other Fourier variants

- Fourier series: represents a periodic signal as a sum of harmonics.
- STFT: takes Fourier transforms of successive windowed blocks to reveal how frequency content changes over time. The squared magnitude gives a spectrogram.

## 5. Application to filters

Transform the impulse response to obtain the system transfer function. Restrict it to the frequency axis to obtain its frequency response:

$$
H_c(s)\big|_{s=j\Omega}=H_c(j\Omega)
$$

$$
H(z)\big|_{z=e^{j\omega}}=H(e^{j\omega})
$$

Magnitude gives amplitude gain; angle gives phase shift.

For causal rational LTI systems, stability requires every uncancelled analog pole to have negative real part, or every uncancelled digital pole to have magnitude less than one.

The bilinear transform is a different operation: it maps an analog transfer function to a digital one, rather than evaluating a Fourier spectrum.

Course examples: Tutorial 1 Task 3 (Z-transform and frequency response); Tutorial 2 Tasks 1 and 3 (spectrogram and inverse DTFT); Tutorial 3 Tasks 1e and 2 (Goertzel and analog-to-digital filter design).

## 6. Why the Fourier contours are stability boundaries

For causal rational LTI systems, the locations of uncancelled poles determine BIBO stability.

### Continuous time

A simple pole at $s_p=\sigma+j\Omega_p$ produces a natural mode proportional to

$$
e^{s_p t}=e^{\sigma t}e^{j\Omega_p t}.
$$

- $\sigma<0$: amplitude decays ($e^{-t}$, for example).
- $\sigma=0$: amplitude remains constant ($e^{0t}=1$).
- $\sigma>0$: amplitude grows ($e^t$, for example).

The imaginary component controls the oscillation: $e^{j\Omega_p t}=\cos(\Omega_p t)+j\sin(\Omega_p t)$. The imaginary axis is the boundary between decaying and growing modes.

### Discrete time

A simple pole at $z_p=re^{j\omega_p}$ produces a natural mode proportional to

$$
z_p^n=r^ne^{j\omega_p n}.
$$

- $r<1$: successive amplitudes shrink (e.g. $0.8^n$).
- $r=1$: amplitude remains constant.
- $r>1$: successive amplitudes grow (e.g. $1.2^n$).

The angle determines rotation per sample. A nonzero rotation produces oscillation; the magnitude determines whether the mode decays or grows.

| | Analog | Digital |
|---|---|---|
| Amplitude factor | $e^{\sigma t}$ | $r^n$ |
| Oscillation factor | $e^{j\Omega_p t}$ | $e^{j\omega_p n}$ |
| Stable pole region | $\sigma<0$ | $r<1$ |
| Fourier contour / stability boundary | $\sigma=0$ | $r=1$ |

A simple boundary pole has a nondecaying natural mode, not necessarily an oscillating one (zero frequency is constant). It is not BIBO stable; repeated boundary poles may also produce growing modes.

BIBO stability requires an absolutely integrable (analog) or absolutely summable (digital) impulse response. Equivalently, its transform's region of convergence must include the Fourier contour: the imaginary axis or unit circle, respectively.

Evaluating the Fourier transform removes the artificial exponential weighting from the transform kernel, not growth in the original signal. Fourier evaluation does not make an unstable system stable.
