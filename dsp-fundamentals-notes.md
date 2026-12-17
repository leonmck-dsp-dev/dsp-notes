#  Fundamentals

*Working engineering notes: intuition first, exact relations second, real-world failure modes last.*

---

## 1. Sampling, Nyquist, and Aliasing

### Intuition

A continuous pressure wave $x(t)$ exists at every instant in time. Digital audio replaces that smooth curve with snapshots taken at regular ticks of a clock:

$$
x[n] = x(n T_s), \qquad T_s = \frac{1}{f_s}
$$

Between ticks, the computer has zero information. At $f_s = 48\text{ kHz}$, each step is $T_s \approx 20.83\ \mu\text{s}$.

If a sinusoid oscillates slowly compared to $f_s$, the snapshots trace it faithfully. Once its frequency crosses half the sample rate—the **Nyquist frequency**, $f_N = f_s / 2$—the snapshots become indistinguishable from a lower-frequency sinusoid. Energy above $f_N$ does not vanish; it **folds back** into the audible band.

### Exact Relation

For a sinusoid at frequency $f$ sampled at rate $f_s$, the apparent (aliased) frequency inside $[0, f_s/2]$ is:

$$
f_{\text{alias}} = \left| f - k f_s \right| \quad \text{for the integer } k \text{ minimizing the result}
$$

To reconstruct a continuous signal without aliasing, its spectrum must be strictly band-limited to $|f| < f_s / 2$ *before* sampling (the Nyquist–Shannon sampling theorem).

### Gotcha in Practice

* **Nonlinearities create new frequencies above Nyquist:** Even if your input audio is strictly band-limited at 48 kHz, a waveshaper, diode clipper, or saturation stage generates higher harmonics that immediately fold back as harsh, inharmonic aliasing.
* **Mitigation:** Oversample around the nonlinearity, use Antiderivative Antialiasing (ADAA) where appropriate, or design smoother nonlinearities—and always filter back down before returning to the base sample rate.

---

## 2. Discrete-Time Systems, State, and Difference Equations

### Intuition

A discrete-time system turns an input sequence $x[n]$ into an output sequence $y[n]$. Anything that depends on past samples has **state**—it must remember previous values in delay elements or registers.

Two properties make classical analysis tractable:

* **Linearity:** Scaling or summing inputs scales or sums the outputs the same way.
* **Time-invariance:** Shifting an input in time simply shifts the output by the same amount.

Any Linear Time-Invariant (LTI) system is completely characterized by its **impulse response** $h[n]$—what comes out when you feed in a single `1.0` at $n = 0$ followed by zeros.

### Exact Relation

The general linear constant-coefficient difference equation is:

$$
y[n] = \sum_{k=0}^{M} b_k\, x[n - k] \;-\; \sum_{m=1}^{N} a_m\, y[n - m]
$$

* **Feedforward only ($a_m = 0$):** Finite Impulse Response (**FIR**). Output is direct **convolution** with $h[n] = b_n$:

  $$
  y[n] = \sum_{k=0}^{M} h[k]\, x[n - k]
  $$
* **With feedback ($a_m \neq 0$):** Infinite Impulse Response (**IIR**). Past outputs feed back into the computation, allowing sharp resonances with very few operations.

### Gotcha in Practice

* **Feedback requires stability discipline:** An FIR filter is always BIBO-stable (finite input always yields finite output). An IIR filter can ring forever or blow up to `Inf`/`NaN` if any pole leaves the unit circle ($|z| \ge 1$).
* **Denormals/subnormals:** Decaying tails in IIR feedback loops drift into tiny floating-point subnormal numbers ($< 10^{-38}$ for `float`), which can slow down CPU pipelines dramatically unless flushed to zero (FTZ/DAZ) or prevented with tiny anti-denormal offsets.

---

## 3. Frequency Response, Poles, Zeros, and Phase

### Intuition

Complex exponentials $e^{j\omega n}$ (where $\omega = 2\pi f / f_s$ is normalized radian frequency) are the eigenfunctions of LTI systems: put a sinusoid in, and you get the *same* sinusoid out, only scaled in amplitude and shifted in phase.

Taking the $z$-transform turns difference equations into ratios of polynomials:

$$
H(z) = \frac{Y(z)}{X(z)} = \frac{\sum_{k=0}^{M} b_k z^{-k}}{1 + \sum_{m=1}^{N} a_m z^{-m}}
$$

Evaluating $H(z)$ around the unit circle ($z = e^{j\omega}$) gives the frequency response $H(e^{j\omega})$:

* **Poles** (roots of the denominator) close to the unit circle push the magnitude response *up*, creating resonance.
* **Zeros** (roots of the numerator) close to the unit circle pull the magnitude response *down*, creating notches or cutoffs.

### Exact Relation

* **Magnitude response:** $|H(e^{j\omega})|$ (often viewed in dB: $20 \log_{10}|H(e^{j\omega})|$).
* **Phase response:** $\phi(\omega) = \angle H(e^{j\omega})$.
* **Group delay:** The time delay experienced by the envelope of a narrowband signal near frequency $\omega$:

  $$
  \tau_g(\omega) = -\frac{d\phi(\omega)}{d\omega}
  $$

### Gotcha in Practice

* **Magnitude plots hide phase damage:** Two filters with identical magnitude curves can sound noticeably different on transients or when summed in parallel (comb filtering).
* **Modulation breaks the static LTI picture:** Changing filter coefficients every block creates zipper noise; changing them every sample makes the system time-varying, where naive topologies (like Direct Form I/II) can transiently spike or ring. Zero-Delay Feedback / Topology-Preserving Transform (TPT) or state-variable structures behave much better under modulation.

---

## 4. Time–Frequency Trade-Offs & Windowing

### Intuition

The Discrete Fourier Transform (DFT / FFT) measures how strongly a block of $N$ samples correlates with $N$ evenly spaced sinusoids. Because it treats the block as repeating periodically, slicing a signal abruptly creates sharp edges that smear energy across frequencies (**spectral leakage**).

Multiplying the frame by a smooth **window** $w[n]$ (Hann, Hamming, Blackman, etc.) tapers the edges to zero, trading a slightly wider main lobe for dramatically lower sidelobes.

### Exact Relation

With FFT size $N$ and sample rate $f_s$:

* **Bin spacing (frequency resolution):** $\Delta f = \frac{f_s}{N}$
* **Window duration (time resolution):** $\Delta t = \frac{N}{f_s}$
* **Uncertainty product:** $\Delta f \cdot \Delta t = 1$ (you cannot make both arbitrarily small at the same time).

### Gotcha in Practice

* **Zero-padding interpolates, it does not add resolution:** Padding a 256-sample windowed frame with zeros to 1024 samples gives a smoother-looking curve, not sharper separation between two closely spaced tones.
* **Latency in streaming pipelines:** A longer STFT or FIR window directly increases lookahead/buffering delay—whether in a speech front-end or a live VST plugin.

---

## 5. Numerical & Real-Time Reality

Ideal math assumes infinite precision and zero-cost execution. Real audio code runs on finite clocks and finite registers.

* **Quantization & dynamic range:** 24-bit fixed-point offers roughly $144\text{ dB}$ of dynamic range; 32-bit IEEE `float` gives \~24 bits of mantissa precision with huge headroom, making it forgiving for mixing but still vulnerable to precision loss when subtracting nearly equal numbers or accumulating large DC offsets.
* **NaNs and Infs spread silently:** One bad divide or overflow in a single sample contaminates every subsequent sample inside a feedback loop until the state is cleared. Sanitize inputs and guard boundaries.
* **Blocks, alignment, and memory:** Audio runs in fixed or variable host callbacks (often 64–512 samples). Real-time paths cannot allocate from the general heap, block on mutexes, or trigger OS page faults—pre-faulted arenas, fixed pools, lock-free SPSC queues, and SIMD-aligned spans keep the math deterministic when the clock is ticking.