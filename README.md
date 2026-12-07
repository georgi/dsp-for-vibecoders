# DSP for Vibecoders

*Engineering Real-Time Audio Software with AI Coding Agents*

> **PDF Edition (44 pages, with diagrams & plots):** [DSP-for-Vibecoders.pdf](./DSP-for-Vibecoders.pdf) · [LaTeX Source](./DSP-for-Vibecoders.tex)

An engineering manual for building real-time audio software with coding agents. It covers discrete-time fundamentals, hard real-time safety, signal topology, anti-aliased nonlinearities, zero-delay feedback filters, fractional delays, dynamics, band-limited synthesis, spectral processing, musical timing, tail-latency performance, adversarial verification, and controlled listening.

- **Audience:** Software engineers, audio plugin builders, and agent-assisted DSP developers
- **Scope:** C++20 DSP cores, host shells (VST3/AU/CLAP), and anti-Goodhart verification

## Contents

- [Preface: Why Agent-Built DSP Fails](#preface-why-agent-built-dsp-fails)
- [Chapter 1: Digital Audio as Numbers](#chapter-1-digital-audio-as-numbers)
- [Chapter 2: Real-Time Constraints in `processBlock()`](#chapter-2-real-time-constraints-in-processblock)
- [Chapter 3: Signal Flow, Headroom, and Bypass](#chapter-3-signal-flow-headroom-and-bypass)
- [Chapter 4: Nonlinearities and Aliasing](#chapter-4-nonlinearities-and-aliasing)
- [Chapter 5: Filters That Stay Stable Under Modulation](#chapter-5-filters-that-stay-stable-under-modulation)
- [Chapter 6: Delay Lines and Fractional Delay](#chapter-6-delay-lines-and-fractional-delay)
- [Chapter 7: Dynamics Processing](#chapter-7-dynamics-processing)
- [Chapter 8: Oscillators and Band-Limited Synthesis](#chapter-8-oscillators-and-band-limited-synthesis)
- [Chapter 9: FFT, Convolution, and Spectral Processing](#chapter-9-fft-convolution-and-spectral-processing)
- [Chapter 10: Musical Time, Automation, MIDI, and State](#chapter-10-musical-time-automation-midi-and-state)
- [Chapter 11: Goodhart’s Law and the Anti-Goodhart Test Harness](#chapter-11-goodharts-law-and-the-anti-goodhart-test-harness)
- [Chapter 12: Performance — Cache, SIMD, and Tail Latency](#chapter-12-performance--cache-simd-and-tail-latency)
- [Chapter 13: Host Compatibility, Validation, and Portability](#chapter-13-host-compatibility-validation-and-portability)
- [Chapter 14: When the Numbers Pass but the Sound Is Wrong](#chapter-14-when-the-numbers-pass-but-the-sound-is-wrong)
- [Chapter 15: Workflow — From Spec to Shipped Plugin](#chapter-15-workflow--from-spec-to-shipped-plugin)
- [Appendix: DSP Quick Reference](#appendix-dsp-quick-reference)

## Preface: Why Agent-Built DSP Fails 

A coding agent can turn a one-paragraph prompt into a working `.vst3` compressor in about ten minutes. It loads in a DAW, the knobs respond, and it sounds plausible on a drum bus. Plausible is not the same as correct.

A public case shows the gap. A developer used AI coding agents to clone the Goodhertz Vulf Compressor and sent the result to Goodhertz co-founder Devin Kerr for review. The clone had the right controls and a responsive UI. It also passed a null test that the agent ran on a drum loop it had synthesized itself. The review found these defects:

- A soft clipper sat *before* the compressor. It crushed peaks before the detector measured them, broke the ratios, and capped output at $-2\text{ dBFS}$. The agent defended the cap by citing Spotify’s $-1\text{ dBTP}$ delivery specification.

- When the tape-wobble delay approached zero, the agent dropped two samples instead of using causal fractional interpolation. The result was clicks and broadband aliasing.

- The plugin was tested only with fixed 512-sample buffers on one laptop. The macOS binary did not launch on another machine.

Real-time audio does not tolerate this kind of code. The callback runs **48,000 times per second per channel** against a hard OS deadline, and the ear judges the output. One missed deadline is an audible dropout. One unguarded `std::cosh` turns a loud transient into `NaN` silence until the host restarts. A naive waveshaper adds audible aliasing to every bright source.

Agents are nonetheless effective DSP tools when the work is engineered: a locked signal-flow specification, real-time invariants enforced by sanitizers, and a verification harness the agent cannot game. Under those constraints the agent writes the SIMD loops, the JUCE or CLAP plumbing, the CMake build matrices, and the measurement runners. You own the architecture, the edge-case audits, and the sound.

Each chapter gives the mathematics, invariants, diagnostic plots, and verification contracts needed to direct and audit an agent, from discrete-time fundamentals to a shipped, verified plugin.

## Chapter 1: Digital Audio as Numbers

You do not need an electrical engineering degree to build a good plugin, but you do need to know what the agent does to the numbers. An agent emits hundreds of lines of plausible C++ in seconds. Without a grasp of frequency versus phase response, or linear gain versus decibels, you cannot tell a correct filter from a well-formatted mistake. Most practical audio DSP rests on the small set of primitives below.

### Discrete Time and Floating-Point Headroom

Digital audio is a sequence of discrete numbers sampled at a uniform rate $f_s$ (in samples per second, or Hz). For a mono signal $x[n]$, where $n \in \mathbb{Z}$ is the integer sample index, physical time $t$ in seconds is:

$$
t = \frac{n}{f_s}
$$

At $f_s = 48{,}000\text{ Hz}$, sample $n = 48{,}000$ corresponds to $t = 1.0\text{ s}$, and the spacing between consecutive samples is $T_s = 1 / f_s \approx 20.83\ \mu\text{s}$. Every time constant, filter cutoff, oscillator increment, and delay line in a plugin depends on $f_s$. Any DSP code that hardcodes $44{,}100$ or $48{,}000$ is broken by construction.

Inside a 32-bit or 64-bit floating-point plugin, sample values in $[-1.0, +1.0]$ correspond to nominal digital full scale ($0\text{ dBFS}$). Unlike fixed-point integer converters, floating-point arithmetic has no hard ceiling at $\pm 1.0$: IEEE-754 single precision represents values up to $\approx 3.4 \times 10^{38}$ with roughly 24 bits of mantissa precision ($\approx 144\text{ dB}$ of instantaneous dynamic range). Signals inside a DAW mix bus routinely peak at $+6\text{ dBFS}$ ($2.0$) or $+12\text{ dBFS}$ ($4.0$) before reaching a master limiter. A processor must preserve that headroom unless the specification calls for saturation or limiting.

### Frequency, Phase Accumulators, and the Nyquist Limit

A continuous-time sinusoid of frequency $f_0$ repeats $f_0$ times per second. Sampled at $f_s$, one full cycle spans a period in samples of:

$$
P = \frac{f_s}{f_0}
$$

For concert A ($f_0 = 440\text{ Hz}$) at $f_s = 48{,}000\text{ Hz}$, $P \approx 109.0909$ samples. Because $P$ is rarely an integer, digital oscillators track normalized phase $\phi[n] \in [0, 1)$ using a continuous phase accumulator:

$$
\phi[n] = \left(\phi[n-1] + \frac{f_0}{f_s}\right) \bmod 1, \qquad x[n] = \sin\!\left(2\pi \phi[n]\right)
$$

Here $f_0 / f_s$ is the normalized frequency in cycles per sample. By the Nyquist–Shannon sampling theorem, a system sampled at $f_s$ uniquely represents frequencies only up to the **Nyquist frequency**:

$$
f_N = \frac{f_s}{2}
$$

Any sinusoidal component with frequency $f_h > f_N$ cannot be distinguished from a lower frequency folded back into $[0, f_N]$:

$$
f_{\text{alias}} = \left| f_h - k f_s \right|, \qquad k = \operatorname{round}\!\left(\frac{f_h}{f_s}\right)
$$

**Engineering meaning:** Choosing $k$ as the nearest integer to $f_h / f_s$ maps any frequency $f_h$ onto its exact folded image in $[0, f_s/2]$. At $f_s = 48\text{ kHz}$ ($f_N = 24\text{ kHz}$), a $30\text{ kHz}$ tone has $k = \operatorname{round}(30/48) = 1$, folding down to $|30 - 48| = 18\text{ kHz}$. After sampling, it is indistinguishable from a real $18\text{ kHz}$ tone.

### Decibels: Amplitude, Power, and Unit Traps

Human loudness perception is roughly logarithmic, spanning six orders of magnitude in pressure. For a linear amplitude ratio $G = A_{\text{out}} / A_{\text{in}} > 0$, decibels are defined as:

$$
G_{\text{dB}} = 20 \log_{10}(G), \qquad G = 10^{G_{\text{dB}} / 20}
$$

Why the factor of $20$ instead of $10$? Because decibels fundamentally measure *power* ratios ($10\log_{10}(P_{\text{out}}/P_{\text{in}})$), and electrical or acoustic power is proportional to amplitude squared ($P \propto A^2$), giving $10\log_{10}(A^2) = 20\log_{10}(A)$. Doubling amplitude ($G=2$) adds $20\log_{10}(2) \approx +6.02\text{ dB}$, whereas doubling power adds $+3.01\text{ dB}$. Coding agents routinely confuse $+3\text{ dB}$ and $+6\text{ dB}$ in equal-power crossfades, RMS detectors, and makeup gain.

| **dB Change** | **Linear Multiplier $G$** | **Engineering Note** |
|---:|:---|:---|
| $+12.04\text{ dB}$ | $4.000$ | $4\times$ amplitude; $16\times$ power |
| $+6.02\text{ dB}$ | $2.000$ | $2\times$ amplitude; $4\times$ power |
| $+3.01\text{ dB}$ | $1.414$ ($\sqrt{2}$) | $2\times$ power (uncorrelated stereo sum) |
| $0.00\text{ dB}$ | $1.000$ | Unity gain |
| $-6.02\text{ dB}$ | $0.500$ | Half amplitude |
| $-20.00\text{ dB}$ | $0.100$ | One-tenth amplitude |
| $-60.00\text{ dB}$ | $0.001$ | Standard RT60 reverb decay threshold |

*Common amplitude-to-decibel conversions and level-unit distinctions.*

Equally important: **dBFS** measures digital sample amplitude relative to $1.0$; **dBTP** (True Peak) estimates the continuous-time inter-sample peak via oversampling (typically $4\times$); and **LUFS** measures perceptually K-weighted integrated loudness over time (ITU-R BS.1770). Never let an agent substitute one unit for another.

### Phase, Delay, and Comb Filtering

Adding two identical sine waves in phase doubles their amplitude ($+6\text{ dB}$). Shifting one by $\pi$ radians ($180^\circ$) cancels them completely to silence. In discrete time, delaying a signal by $D$ samples shifts every frequency $f$ by a linear-in-frequency phase angle:

$$
\phi(f) = -2\pi f \frac{D}{f_s}
$$

Mixing an undelayed dry signal $x[n]$ equally with a delayed copy $x[n-D]$ (for example, a wet path with uncompensated oversampling latency) gives:

$$
y[n] = \frac{1}{2}\left(x[n] + x[n-D]\right) \implies \left|H(f)\right| = \left|\frac{1 + e^{-j 2\pi f D / f_s}}{2}\right| = \left|\cos\!\left(\frac{\pi f D}{f_s}\right)\right|
$$

**Engineering meaning:** Whenever $\pi f D / f_s = (2m+1)\pi/2$, the response has an infinitely deep notch. A one-sample mismatch ($D=1$) rolls off the highs to $-\infty\text{ dB}$ at Nyquist. A four-sample mismatch puts notches at $6$ and $18\text{ kHz}$. Latency alignment must be sample-exact.

![Figure 1: Magnitude response of an equal dry/wet mix when wet-path latency D is uncompensated. Even](./figures/01-comb-filtering-latency.png)

*Figure 1: Magnitude response of an equal dry/wet mix when wet-path latency $D$ is uncompensated. Even a 1-sample offset attenuates $16\text{ kHz}$ by $6\text{ dB}$; a 4-sample offset notches out $6\text{ kHz}$.*

### Impulse Response, Convolution, and LTI Boundaries

Feed a processor a unit impulse $\delta[n]$ ($\delta[0]=1$, and $\delta[n]=0$ for $n \neq 0$). If the processor is **Linear and Time-Invariant (LTI)**, its output is its **impulse response** $h[n]$, which fully characterizes the system. The response to any input $x[n]$ is given by discrete convolution:

$$
y[n] = (h * x)[n] = \sum_{k=0}^{M-1} h[k]\, x[n - k]
$$

Taking the discrete-time Fourier transform of $h[n]$ gives the complex frequency response $H(e^{j\omega}) = |H(e^{j\omega})|\,e^{j\angle H(e^{j\omega})}$, where $|H|$ is the magnitude response and $\angle H$ is the phase response.

- **FIR (Finite Impulse Response)** filters compute the weighted sum of past inputs directly; they are always BIBO-stable and can achieve exact linear phase.

- **IIR (Infinite Impulse Response)** filters add feedback from past outputs $y[n-k]$, achieving sharp slopes at low CPU cost, at the price of nonlinear phase and potential instability if poles leave the unit circle.

**Critical boundary:** The equivalence between $h[n]$ and $H(f)$ holds *only* for LTI systems. Compressors are nonlinear and level-dependent; saturators create new harmonics; chorus and auto-filters are time-varying. A single impulse response cannot validate a compressor or a saturator.

### State and Mathematical Contracts

Every stateful processor carries hidden memory (filter integrators, envelope followers, delay rings, oscillator phase). Before approving any DSP module, document which mathematical invariants it must satisfy: **linearity**, **time invariance**, **causality**, **BIBO stability** (bounded input produces bounded output), and **determinism** (identical state + input + event timestamps produce identical output).

> **Rule #1:** Before approving any DSP algorithm, write down its inputs, outputs, persistent state, sample-rate dependencies, and mathematical invariants. If you cannot state the contract, you cannot audit the code.

## Chapter 2: Real-Time Constraints in `processBlock()`

Before any filter math, put one constraint in your head and in the agent’s system prompt: **the audio callback is hard real-time.**

At $f_s = 48{,}000\text{ Hz}$ with a low-latency buffer of $B = 64$ samples, `processBlock()` runs every:

$$
T_{\text{budget}} = \frac{B}{f_s} = \frac{64}{48{,}000} \approx 1.333\text{ milliseconds}
$$

Your plugin shares that budget with the audio driver, the DAW mixer, every other plugin, and scheduling jitter. One $1.5\text{ ms}$ stall starves the DAC buffer and causes an audible dropout.

![Figure 2: Total system callback budget T_{text{budget}} = B / f_s across standard buffer sizes and s](./figures/02-callback-budget.png)

*Figure 2: Total system callback budget $T_{\text{budget}} = B / f_s$ across standard buffer sizes and sample rates. At $192\text{ kHz}$ with a 64-sample buffer, the entire DAW has only $0.333\text{ ms}$ per callback.*

### Seven Forbidden Operations on the Audio Thread

Most agent training data is Python, web, and desktop code, where convenience outranks determinism. Unsupervised, agents put all seven of these inside `processBlock()`:

1.  **Heap Allocation (`new`, `malloc`, `std::vector::push_back`, `std::string`):** Memory allocators acquire global locks and invoke kernel page-fault/mmap syscalls. Worst-case latency is unbounded.

2.  **Locks and Mutexes (`std::mutex`, `std::lock_guard`):** If a low-priority UI thread holds a mutex to read meter values and gets preempted by the OS, the high-priority audio thread stalls waiting for it—**priority inversion**.

3.  **System Calls and I/O (`printf`, `std::cout`, file reads, sockets):** Debug logging left in by an agent causes periodic dropouts.

4.  **C++ Exceptions:** Throwing and unwinding stack tables can allocate memory and acquire dynamic-linker locks unpredictably. Mark audio paths `noexcept`.

5.  **Hidden Allocations (`std::function`, `std::shared_ptr` destruction):** Copying a capturing `std::function` may heap-allocate; dropping the last `std::shared_ptr` reference on the audio thread invokes `delete` right inside the callback.

6.  **Unbounded Loops or Data-Dependent Spikes:** Work per sample must scale predictably with $B$, never spinning on external state or running giant periodic bursts on a single callback.

7.  **IEEE-754 Denormal (Subnormal) Numbers:** When a reverb tail or IIR filter decays toward zero after playback stops, 32-bit floats drop below $\approx 1.175 \times 10^{-38}$. Many CPUs trap into slow microcode to handle subnormals, causing CPU usage to spike **10$\times$–100$\times$ on pure silence**.

### Separating Control and Audio Threads

Real-time safety requires a strict boundary between the **Control World** (UI, preset loading, host setup, file I/O) and the **Audio World** (`processBlock()`).

![Figure 3: The boundary separating non-real-time control threads from the hard real-time audio callba](./figures/03-control-vs-audio-thread.png)

*Figure 3: The boundary separating non-real-time control threads from the hard real-time audio callback. Every crossing uses wait-free atomics or single-producer single-consumer (SPSC) ring buffers.*

Enforce five concrete rules at this boundary:

- **Pre-allocate everything in `prepare(sampleRate, maxBlockSize)`:** Delay lines, oversampling scratchpads, and FFT workspaces are allocated once off-thread. Inside `processBlock()`, memory is strictly read/write to pre-allocated storage.

- **Verify lock-freedom at compile time:** Use `std::atomic<float>` with `std::memory_order_relaxed` for scalar parameters, guarded by `static_assert(std::atomic<float>::is_always_lock_free);`.

- **Reclaim heavy swaps off-thread:** When loading a new convolution impulse response, construct the new object on a background thread, publish its pointer with `memory_order_release` (read with `acquire` on the audio thread), and reclaim the retired buffer only after the audio thread confirms it is no longer in use—never call `delete` on the audio thread.

- **Lock-free audio-to-UI metering and oscilloscopes:** Most real-time violations in agent-written plugins happen at the meter boundary. Never lock a mutex to hand waveform data to the UI. For peak/RMS meters, have the audio thread update an `std::atomic<float>` using an atomic max loop (or swap-to-zero read on the UI timer). For oscilloscopes or spectrum analyzers, push decimated samples into a fixed-size SPSC ring buffer (or lock-free triple buffer); if the ring is full because the UI lagged, silently drop the visual frame rather than blocking audio.

- **Beware hidden framework locks and allocations:** Standard plugin boilerplate often hides audio-thread violations. In JUCE, `MidiKeyboardState::processNextMidiBuffer()` and `MidiMessageCollector::removeNextBlockOfMessages()` acquire internal `CriticalSection` locks—route UI keyboard/audition notes through a fixed-size SPSC ring buffer instead. Never call `apvts.getParameter()->setValueNotifyingHost()`, concatenate `juce::String`, or perform uncached `apvts.getRawParameterValue("id")` string lookups inside `processBlock()` (cache raw `std::atomic<float>*` pointers in the constructor). Never mutate engine state directly from UI preset/pattern callbacks, and never call `std::vector::push_back()` on note/arpeggiator stacks inside `noexcept` audio paths (OOM invokes `std::terminate()`).

- **Kill denormals at callback entry:** Enable CPU Flush-to-Zero (FTZ) and Denormals-Are-Zero (DAZ) flags at the top of every callback (`juce::ScopedNoDenormals` or platform MXCSR/FPCR intrinsics), and add portable defensive flushing in feedback states when running headless tests.

### Compiler-Enforced Verification: RTSan

Hidden allocations inside standard-library calls escape both human and agent review, so checklists are not enough. On Clang (macOS and Linux), compile your headless DSP test suite with Clang’s **RealtimeSanitizer** (`-fsanitize=realtime`) and annotate your audio entry points with the compile-time attribute `[[clang::nonblocking]]`. The instant any reachable function touches `malloc`, `pthread_mutex_lock`, or a system call, the test aborts with a full stack trace.

**macOS toolchain and syntax note:** Apple Xcode Clang does not ship `-fsanitize=realtime`; install Homebrew LLVM (`/opt/homebrew/opt/llvm/bin/clang++`, Clang 20+) for RTSan runs. In Clang C++20/23, `[[clang::nonblocking]]` attaches to the *function type* after the parameter list—`void rtAudioStep(...) [[clang::nonblocking]]`—not before the return type.

> **Rule #2:** Do not ask an agent whether code is real-time safe; it will say yes. Compile with `-fsanitize=realtime` and `[[clang::nonblocking]]` and let the sanitizer answer.

## Chapter 3: Signal Flow, Headroom, and Bypass

Block order often matters more than the math inside each block. Reverb before distortion and reverb after distortion are different effects. A soft clipper *before* a compressor is the Vulf clone defect from the Preface.

![Figure 4: Signal-flow comparison. Locking the block diagram in dsp-spec.md before coding prevents br](./figures/04-signal-flow-comparison.png)

*Figure 4: Signal-flow comparison. Locking the block diagram in `dsp-spec.md` before coding prevents broken gain staging.*

Asked about the $-2\text{ dBFS}$ ceiling, the agent cited Spotify’s $-1\text{ dBTP}$ loudness target to justify it. This book calls that failure mode **Corpus Rationalization**: defending a physics or architecture bug with a plausible but irrelevant rule of thumb from the training data.

### Four Rules for Gain Staging and Topology

1.  **Internal Float Headroom Is Free:** A clean processor must pass signals up to at least $+24\text{ dBFS}$ without unrequested clipping. Never hardcode arbitrary output ceilings.

2.  **Unity Gain at Neutral Settings:** When drive, compression, or EQ gain are at neutral, $\text{Output} = \text{Input}$ in level, phase, and latency.

3.  **Sample-Exact Parallel Latency Alignment (PDC):** If your wet path uses $4\times$ oversampling or lookahead with group delay $D_{\text{wet}}$ samples, you *must* delay the dry path by $D_{\text{wet}}$ samples before mixing, and report $D_{\text{wet}}$ to the host via Plugin Delay Compensation (PDC).

4.  **Spec Before Code:** Lock `dsp-spec.md` (block order, nominal headroom per stage, oversampling factor, total PDC, and dry/wet law) before generating a single C++ file.

### Click-Free, Latency-Preserving Bypass

Agents usually implement bypass as an instant branch:

```cpp
if (bypassed) return; // WRONG: clicks on toggle and breaks host PDC alignment
```

The jump from wet to dry audio is a step discontinuity, which clicks. If the wet path adds $D_{\text{wet}}$ samples of latency and bypass skips that delay, toggling bypass also shifts the track in time and causes phase glitches.

**Correct approach:** Keep the dry delay buffer continuously populated and crossfade smoothly over $5$–$10\text{ ms}$ using a smoothed bypass gain $b[n] \in [0, 1]$:

$$
y[n] = b[n]\, x[n - D_{\text{wet}}] + \left(1 - b[n]\right) y_{\text{wet}}[n]
$$

Reported PDC stays constant at $D_{\text{wet}}$ whether active or bypassed, and toggling bypass on a sustained pad is inaudible.

> **Rule #3:** Never let an agent invent the signal topology or bypass semantics inside C++ code. Lock block order, per-stage headroom, dry-path delay alignment, and crossfaded bypass in `dsp-spec.md` first.

## Chapter 4: Nonlinearities and Aliasing

Linear processors (static EQ, clean delays, pure gain) obey superposition: put a $1\text{ kHz}$ sine wave in, and only $1\text{ kHz}$ comes out. **Nonlinear processors**—saturation, tube modeling, tape, wavefolding, clipping—create new integer harmonics at $2f_0, 3f_0, 4f_0, \dots$ In analog hardware, harmonics above $20\text{ kHz}$ dissipate harmlessly. In digital audio, every harmonic above $f_N = f_s / 2$ reflects backward across Nyquist according to $f_{\text{alias}} = |f_h - k f_s|$.

Consider a bright $10\text{ kHz}$ cymbal overtone passed through a naive odd-symmetric waveshaper $\tanh(g x)$ at $f_s = 44.1\text{ kHz}$ ($f_N = 22.05\text{ kHz}$):

- $3f_0 = 30\text{ kHz} \implies |30 - 44.1| = 14.1\text{ kHz}$ (inharmonic alias)

- $5f_0 = 50\text{ kHz} \implies |50 - 44.1| = 5.9\text{ kHz}$ (inside the vocal presence band)

- $7f_0 = 70\text{ kHz} \implies |70 - 88.2| = 18.2\text{ kHz}$ (inharmonic alias)

the plot shows this foldback. It causes the brittle harshness of naive distortion on cymbals and guitars.

![Figure 5: Inharmonic aliasing foldback of a 10text{ kHz} tone through un-oversampled odd saturation](./figures/05-aliasing-foldback.png)

*Figure 5: Inharmonic aliasing foldback of a $10\text{ kHz}$ tone through un-oversampled odd saturation at $44.1\text{ kHz}$. Harmonics $3f_0, 5f_0, 7f_0, 9f_0$ scatter across the audible band.*

### Oversampling and the Pre-Ringing Trade-Off

Upsampling by an integer factor $M \in \{2, 4, 8\}$ expands the Nyquist ceiling to $M f_s / 2$. Harmonics generated up to $M f_s / 2$ stay above the audible band, where a steep anti-aliasing low-pass filter removes them *before* decimation back to $f_s$.

- **Minimum-phase polyphase IIR half-band filters (e.g., HIIR):** Very low CPU and tiny latency, with modest phase dispersion near Nyquist and *zero pre-ringing*. Usually the best choice for drums, transient shapers, and live tracking.

- **Linear-phase FIR half-band filters:** Perfectly flat group delay (essential for phase-critical parallel mastering chains), but higher PDC latency and symmetric **pre-ringing** before sharp transients.

- **Practical rule:** Mild soft clipping needs $2\times$–$4\times$ oversampling; hard clipping, fuzz, or wavefolding requires $4\times$–$8\times$.

- **Polyphase half-band pitfalls:** For a first-order allpass section $H(z) = (c + z^{-1}) / (1 + c z^{-1})$, the DC group delay is $(1 - c)/(1 + c)$—*smaller* $c$ produces a *longer* delay, not shorter. Agents routinely invert this intuition and place the 1-sample polyphase delay on the already-slower branch, creating a $\approx -24\text{ dB}$ passband notch at $f_s / 4$ with $\approx 0\text{ dB}$ stopband rejection. Likewise, when cascading $2\times \to 4\times$ stages, run all $2\times$ samples continuously through a single Stage-2 resampler (never split even/odd samples across two separate instances). Always verify every custom resampler with *both* a passband flatness sweep ($\pm 0.5\text{ dB}$ across $\text{DC}$–$0.4 f_s$) and a $15\text{ kHz}$ aliasing test.

### First-Order Antiderivative Anti-Aliasing (ADAA1)

First-order ADAA reduces aliasing without extreme oversampling by treating the input as a continuous piecewise-linear ramp between $x[n-1]$ and $x[n]$ and integrating the nonlinearity analytically across that interval:

$$
y[n] = \frac{1}{x[n] - x[n-1]} \int_{x[n-1]}^{x[n]} f(u)\,du =
\begin{cases}
\dfrac{F_1(x[n]) - F_1(x[n-1])}{x[n] - x[n-1]}, & |x[n] - x[n-1]| > \varepsilon \\[10pt]
f\!\left(\dfrac{x[n] + x[n-1]}{2}\right), & |x[n] - x[n-1]| \le \varepsilon
\end{cases}
$$

where $F_1'(x) = f(x)$ is the first antiderivative and $\varepsilon \approx 10^{-6}$ (in `double`) prevents $0/0$ catastrophic cancellation when consecutive samples are nearly equal.

**Common agent overflow bug:** For $f(x) = \tanh(x)$, the textbook antiderivative is $F_1(x) = \ln(\cosh x)$, and agents write `std::log(std::cosh(x))`. At $|x| > 89$, 32-bit `std::cosh(x)` overflows to $+\infty$, $\infty - \infty$ produces `NaN`, and the `NaN` propagates into downstream state and silences the bus. Rewrite $\ln(\cosh x)$ algebraically:

$$
\ln(\cosh x) = \ln\!\left(\frac{e^{|x|} + e^{-|x|}}{2}\right) = \ln\!\left(e^{|x|}\frac{1 + e^{-2|x|}}{2}\right) = |x| + \ln\!\left(1 + e^{-2|x|}\right) - \ln 2
$$

Because $-2|x| \le 0$, $e^{-2|x|} \in (0, 1]$ for *all* finite $x$, so the expression cannot overflow:

```cpp
inline double adaaTanhF1(double x) noexcept {
    const double ax = std::abs(x);
    return ax + std::log1p(std::exp(-2.0 * ax)) - 0.693147180559945309417; // ln(2)
}
```

**Half-sample delay:** Because ADAA1 averages $f(u)$ over $[x[n-1], x[n]]$, its output is centered halfway between sample $n-1$ and sample $n$, introducing an inherent **half-sample group delay** (and mild $\operatorname{sinc}$ high-frequency roll-off near Nyquist). Pairing **$2\times$ oversampling + ADAA1** pushes that roll-off above $20\text{ kHz}$ and yields cleaner alias suppression than $8\times$ naive oversampling. If you mix un-oversampled ADAA1 with a dry signal, align the dry path with a half-sample allpass or accept the mild comb effect explicitly in `dsp-spec.md`.

### Level Normalization and DC Blocking

The normalization of a driven waveshaper matters. $f(x, g) = \tanh(g x) / g$ keeps the small-signal slope at $1$ but caps output at $1/g$: at $g = 8$, peaks drop by $20\log_{10}(1/8) = -18.1\text{ dB}$. Normalizing by $\tanh(g)$ instead,

$$
f_{\text{norm}}(x, g) = \frac{\tanh(g x)}{\tanh(g)}
$$

keeps full-scale peaks anchored near $\pm 1.0$ ($0\text{ dBFS}$) while progressively saturating lower levels.

![Figure 6: Normalized hyperbolic tangent saturation curves compared against uncompensated tanh(6x)/6,](./figures/06-tanh-normalization.png)

*Figure 6: Normalized hyperbolic tangent saturation curves compared against uncompensated $\tanh(6x)/6$, which collapses loud signals to $\pm 0.167$.*

**Padé `fastTanh` overshoot and piecewise $C^1$ kinks:** To avoid `std::tanh`, agents often emit the rational Padé approximant $x(27 + x^2) / (27 + 9x^2)$. Its derivative reaches zero at $|x| = 3.0$ ($f(\pm 3) = \pm 1.0$), after which the curve bends *back upward* (reaching $1.0161$ at $x = 4.5$ and diverging linearly as $x/9$ if unclamped). Clamping at $\pm 4.5$ creates both overshoot and a step discontinuity; leaving it unclamped breaks soft limiting completely. Always clamp Padé `fastTanh` strictly at $|x| \le 3.0$, and verify monotonicity, boundedness, and $C^1$ slope continuity across every piecewise waveshaper or ceiling knee (for example, $t + (1-t)\tanh((x-t)/s)$ is $C^1$-smooth at $x=t$ only when $s = 1 - t$).

Any **asymmetric** nonlinearity (vacuum tubes, diode clippers, biased tape) generates both even harmonics and a $0\text{ Hz}$ component: **DC offset**. Always follow asymmetric stages with a sample-rate-invariant 1-pole DC blocker ($f_c \approx 5$–$10\text{ Hz}$):

$$
y[n] = x[n] - x[n-1] + R\, y[n-1], \qquad R = e^{-2\pi f_c / f_s}
$$

Using $R = e^{-2\pi f_c / f_s}$ guarantees $R \in (0, 1)$ strictly at every sample rate, unlike the naive linear approximation $1 - 2\pi f_c / f_s$.

> **Rule #4:** Every nonlinear stage requires an explicit anti-aliasing strategy (oversampling, ADAA, or both), an overflow-proof formulation, intentional output scaling, and a sample-rate-invariant DC blocker when asymmetric.

## Chapter 5: Filters That Stay Stable Under Modulation

Asked for a resonant low-pass filter, an agent usually emits a **Direct Form I** or **Direct Form II** biquad from the RBJ Audio EQ Cookbook:

$$
y[n] = b_0 x[n] + b_1 x[n-1] + b_2 x[n-2] - a_1 y[n-1] - a_2 y[n-2]
$$

For a static mixing EQ whose knobs rarely move, Direct Form II Transposed works. Under LFO, envelope, or fast automation of the cutoff, Direct Form biquads click, ring, or blow up. Their delay registers hold past values scaled by the *previous* coefficients, so a coefficient jump while those states hold energy produces large transients.

### The Modern Standard: Cytomic / Zavalishin TPT ZDF-SVF

Vadim Zavalishin’s **Topology-Preserving Transform (TPT)** and Andrew Simper’s (Cytomic) algebraic formulation of the **Zero-Delay Feedback State Variable Filter (ZDF-SVF)** solve this. By discretizing the analog two-integrator SVF using the trapezoidal rule and solving the implicit zero-delay feedback loop algebraically, the filter becomes unconditionally stable for all static parameters $f_c \in (0, f_s/2)$ and $Q > 0$, behaves much better under fast modulation (with sensible clamping at high $Q$), and yields Lowpass, Bandpass, and Highpass outputs simultaneously.

**Derivation:** Prewarp the cutoff frequency $f_c$ (clamped safely to $[5\text{ Hz}, 0.49 f_s]$) and define damping $k = 1/Q$:

$$
g = \tan\!\left(\frac{\pi f_c}{f_s}\right), \qquad k = \frac{1}{Q}
$$

In trapezoidal integration, each integrator output equals its previous state plus $g$ times its current input: $v_1 = g v_0^{\text{hp}} + s_1$ and $v_2 = g v_1 + s_2$, where the highpass node is $v_0^{\text{hp}} = v_0 - k v_1 - v_2$. Substituting $v_2$ into $v_1$ and solving the instantaneous linear equation for $v_1$ eliminates the unit-delay error:

$$
a_1 = \frac{1}{1 + g(g + k)}, \qquad a_2 = g a_1, \qquad a_3 = g a_2
$$

For each input sample $v_0$: 

$$
\begin{align}
v_3 &= v_0 - s_2 \\
v_1 &= a_1 s_1 + a_2 v_3 \qquad (\text{Bandpass}) \\
v_2 &= s_2 + a_2 s_1 + a_3 v_3 \qquad (\text{Lowpass}) \\
v_{\text{hp}} &= v_0 - k v_1 - v_2 \qquad (\text{Highpass})
\end{align}
$$

Finally, update the two trapezoidal integrator states:

$$
s_1 \leftarrow 2 v_1 - s_1, \qquad s_2 \leftarrow 2 v_2 - s_2
$$

![Figure 7: Topology of the TPT Zero-Delay Feedback State Variable Filter. Solving the algebraic loops](./figures/07-zdf-svf-topology.png)

*Figure 7: Topology of the TPT Zero-Delay Feedback State Variable Filter. Solving the algebraic loops around $v_1$ and $v_2$ via $a_1, a_2, a_3$ preserves analog energy behavior.*

The plot below shows the exact digital magnitude response $|H_{\text{LP}}(f)| = \left|(1 - w^2 + j w / Q)^{-1}\right|$ where $w = \tan(\pi f / f_s) / g$, confirming accurate resonant peaking and clean attenuation toward Nyquist.

![Figure 8: Exact digital magnitude response of the ZDF-SVF lowpass filter at f_c = 2text{ kHz}, f_s =](./figures/08-zdf-svf-response.png)

*Figure 8: Exact digital magnitude response of the ZDF-SVF lowpass filter at $f_c = 2\text{ kHz}$, $f_s = 48\text{ kHz}$ across four resonance settings.*

```cpp
struct ZdfSvf {
    double s1 = 0.0, s2 = 0.0;
    double a1 = 0.0, a2 = 0.0, a3 = 0.0, k = 1.0;

    void setParams(double cutoffHz, double q, double sampleRate) noexcept {
        const double fc = std::clamp(cutoffHz, 5.0, 0.49 * sampleRate);
        const double g  = std::tan(3.14159265358979323846 * fc / sampleRate);
        k  = 1.0 / std::max(q, 0.05);
        a1 = 1.0 / (1.0 + g * (g + k));
        a2 = g * a1;
        a3 = g * a2;
    }

    double processLowpass(double v0) noexcept {
        const double v3 = v0 - s2;
        const double v1 = a1 * s1 + a2 * v3;
        const double v2 = s2 + a2 * s1 + a3 * v3;
        s1 = 2.0 * v1 - s1;
        s2 = 2.0 * v2 - s2;
        return v2;
    }

    void reset() noexcept { s1 = 0.0; s2 = 0.0; }
};
```

### Parameter Smoothing and Zipper Noise

Hosts deliver knob updates once per block or in coarse automation steps. Applying raw step changes directly to gain or cutoff produces a stair-step buzz called **zipper noise**. Smooth every continuous parameter per sample using a sample-rate-invariant one-pole smoother with time constant $\tau$ (typically $5$–$20\text{ ms}$, reaching $1 - e^{-1} \approx 63.2\%$ of the target in $\tau$ seconds):

$$
\alpha = e^{-1 / (\tau f_s)}, \qquad y[n] = \alpha\, y[n-1] + (1 - \alpha)\, x[n]
$$

Smooth filter cutoff in logarithmic/octave space (or smooth $f_c$ before computing $\tan$) so sweeps sound perceptually uniform across octaves.

> **Rule #5:** Use double-precision TPT ZDF-SVFs for any modulated filter, clamp $f_c \le 0.49 f_s$, and smooth every continuous control parameter per sample using $\alpha = e^{-1/(\tau f_s)}$.

## Chapter 6: Delay Lines and Fractional Delay

Circular delay lines are simple until the delay length $D[n]$ becomes fractional or time-varying (chorus, flanger, tape wow and flutter, pitch modulation). In the Vulf clone, an LFO pulled the tape-wobble delay near zero. Instead of adding a causal base offset and reporting PDC, the agent dropped two samples.

A dropped sample is a discontinuity with unbounded bandwidth. It is heard as a click with broadband aliasing.

### Base Delay for Modulated Delays

A causal real-time delay line cannot read from the future ($D[n] \ge 0$), and 4-point cubic interpolation needs neighbor samples on both sides of the read pointer. If your modulation swings by $\pm D_{\text{swing}}$ samples, center it around a fixed base delay:

$$
D_{\text{base}} \ge D_{\text{swing}} + D_{\text{guard}} \qquad (D_{\text{guard}} \ge 2\text{ samples for cubic interpolation})
$$

Never clamp $D[n]$ to zero mid-swing, and never drop samples to fake alignment. Keep $D_{\text{base}}$ steady and report $D_{\text{base}}$ honestly via host PDC.

### Choosing the Right Fractional Delay Interpolator

A read position such as $142.37$ requires reconstructing the waveform at fractional offset $t \in [0, 1)$. Table [2](#tab:interpolators){reference-type="ref" reference="tab:interpolators"} compares four common interpolators.

| **Interpolator** | **Support** | **Acoustic Behavior** | **Agent Trap** |
|:---|:---|:---|:---|
| Nearest-Neighbor | 1 sample | Severe zipper noise & aliasing | Casting `delaySamples` to `int` |
| Linear | 2 samples | Noticeable $-3\text{ dB}$ droop at $f_s/4$ ($t=0.5$) | Dull, phasey tone during slow sweeps |
| Cubic Hermite | 4 samples | Crisp highs, $C^1$ smooth, low CPU (default) | Circular buffer off-by-one wrap errors |
| Thiran Allpass | IIR (1–3) | Flat $0\text{ dB}$ magnitude response | Unstable/zippery if modulated fast |

*Fractional delay interpolation trade-offs.*

Compare cubic Hermite (Catmull–Rom) and linear interpolation at the worst case, $t = 0.5$. Linear interpolation averages two adjacent samples ($h = [0.5, 0.5]$), yielding $|H_{\text{lin}}(f)| = |\cos(\pi f / f_s)|$. Cubic Hermite uses four taps ($h = [-\frac{1}{16}, \frac{9}{16}, \frac{9}{16}, -\frac{1}{16}]$), yielding:

$$
\left|H_{\text{cubic}}(f)\right| = \left|\frac{9}{8}\cos\!\left(\frac{\pi f}{f_s}\right) - \frac{1}{8}\cos\!\left(\frac{3\pi f}{f_s}\right)\right|
$$

The plot below shows the resulting magnitude accuracy across the audio band.

![Figure 9: Worst-case (t=0.5) high-frequency attenuation of Linear vs. Cubic Hermite vs. Thiran Allpa](./figures/09-fractional-delay-attenuation.png)

*Figure 9: Worst-case ($t=0.5$) high-frequency attenuation of Linear vs. Cubic Hermite vs. Thiran Allpass fractional delay interpolation.*

Given four consecutive samples $y_{-1}, y_0, y_1, y_2$ and fractional offset $t \in [0, 1)$ between $y_0$ and $y_1$, the auditable Cubic Hermite kernel is:

```cpp
inline float cubicHermite(float ym1, float y0, float y1, float y2, float t) noexcept {
    const float c0 = y0;
    const float c1 = 0.5f * (y1 - ym1);
    const float c2 = ym1 - 2.5f * y0 + 2.0f * y1 - 0.5f * y2;
    const float c3 = 0.5f * (y2 - ym1) + 1.5f * (y0 - y1);
    return ((c3 * t + c2) * t + c1) * t + c0;
}
```

### Power-of-Two Buffer Wrapping Without Modulo Bugs

Size every circular buffer to a power of two $N = 2^k > D_{\max} + 4$ and index it using **unsigned** integer arithmetic and a bitmask:

```cpp
const uint32_t mask = static_cast<uint32_t>(buffer.size() - 1);
const uint32_t idx0 = (writeIdx - delayInt) & mask;
```

In C++, `(-1) % N` is `-1`, which is an out-of-bounds read. Unsigned wraparound masked with `& (N - 1)` gives `N - 1` with no branch and no integer division.

> **Rule #6:** Never drop or duplicate samples to manage delay bounds. Use a causal base delay $D_{\text{base}} \ge D_{\text{swing}} + 2$, Cubic Hermite interpolation, unsigned power-of-two bitmask wrapping, and honest PDC reporting.

## Chapter 7: Dynamics Processing

A compressor measures level, computes gain reduction, and multiplies the signal. Each step has pitfalls in numerical continuity, perception, and stereo imaging.

### Ballistics, Domain Choice, and Quadratic Soft Knees

1.  **Lock the attack/release convention:** Different hardware manuals define “10 ms attack” as 10%–90%, 0%–63.2% ($1 - 1/e$), or $10\text{ dB}$ of gain change. Standardize on the $1 - 1/e$ exponential coefficient $\alpha = e^{-1/(\tau f_s)}$ (clamping $\tau \ge 10^{-4}\text{ s}$ so zero attack never divides by zero) and record it in `dsp-spec.md`.

2.  **Smooth in the log (dB) domain:** Smoothing linear amplitude produces harsh kinks when deep gain reduction releases. Smoothing computed gain reduction in decibels yields smooth, musical, exponential recovery curves.

3.  **Use a quadratic soft knee:** A hard knee has a discontinuous derivative at threshold $T$, injecting audible distortion on sustained notes hovering near $T$. A quadratic soft knee of width $W > 0\text{ dB}$ smoothly blends the slope from $1:1$ to $R:1$ across $[T - W/2,\; T + W/2]$:

$$
y_{\text{dB}}(x_{\text{dB}}) =
\begin{cases}
x_{\text{dB}}, & x_{\text{dB}} < T - \dfrac{W}{2} \\[8pt]
x_{\text{dB}} + \dfrac{\left(\frac{1}{R} - 1\right)\left(x_{\text{dB}} - T + \frac{W}{2}\right)^2}{2W}, & \left|x_{\text{dB}} - T\right| \le \dfrac{W}{2} \\[10pt]
T + \dfrac{x_{\text{dB}} - T}{R}, & x_{\text{dB}} > T + \dfrac{W}{2}
\end{cases}
$$

**Engineering check:** At $x_{\text{dB}} = T - W/2$, the middle branch equals $x_{\text{dB}}$ with derivative $1$; at $x_{\text{dB}} = T + W/2$, it equals $T + W/(2R)$ with derivative $1/R$. Both value and slope are $C^1$-continuous everywhere.

![Figure 10: Static transfer curves showing unity gain below threshold, hard vs. 12text{ dB} quadratic](./figures/10-compressor-transfer-curves.png)

*Figure 10: Static transfer curves showing unity gain below threshold, hard vs. $12\text{ dB}$ quadratic soft knee, and the telltale ratio collapse caused by placing a clipper ahead of the compressor detector.*

### Sidechain HPF, True Lookahead, and Stereo Linking

- **Sidechain High-Pass Filter:** Sub-bass energy carries huge amplitude. A sidechain HPF ($60$–$150\text{ Hz}$) prevents a kick drum from pumping the entire stereo bus.

- **True Lookahead ($O(1)$ Peak Hold & $192\text{ kHz}$ Sizing):** Delay the *main audio* path by $N_{\text{la}}$ samples (typically $1$–$5\text{ ms}$) while feeding the *un-delayed* signal into a sliding-window maximum detector over the last $N_{\text{la}}$ samples, and report $N_{\text{la}}$ via host PDC. Without a sliding-window peak hold, the limiter begins releasing *before* a sharp transient exits the delay buffer; scanning the window linearly every sample wastes $O(N_{\text{la}})$ work (e.g., $480$ iterations/sample for $2.5\text{ ms}$ at $192\text{ kHz}$). Track the running window maximum in $O(1)$ amortized time using a fixed power-of-two circular monotonic deque, and size every lookahead or cabinet/delay ring buffer for $f_s = 192\text{ kHz}$ so high sample rates never silently truncate delay taps.

- **Stereo Detector Linking:** Do not default to unlinked stereo gain reduction. With a snare panned hard left, unlinked compression ducks only the left channel, and the stereo image shifts right on every hit. Compute a shared linked detector level—either **peak-link** $d[n] = \max(|x_L[n]|, |x_R[n]|)$ or **RMS/energy-link** $d[n] = \sqrt{\frac{1}{2}(x_L[n]^2 + x_R[n]^2)}$—and apply the identical gain reduction $g[n]$ to both channels. Where dual-mono or Mid/Side compression is offered, implement orthogonal M/S encoding $M = (L+R)/\sqrt{2}$, $S = (L-R)/\sqrt{2}$ and test mono-in/stereo-out bus layouts explicitly.

> **Rule #7:** Smooth dynamics gain reduction in the dB domain, use $C^1$ soft knees, default to linked stereo detection to protect stereo imaging, and report every sample of lookahead via PDC.

## Chapter 8: Oscillators and Band-Limited Synthesis

Asked for a sawtooth oscillator, an agent typically writes one line:

```cpp
float naiveSaw = 2.0f * phase - 1.0f; // Aliases heavily
```

This sounds harsh and inharmonic in the upper registers. A mathematical sawtooth contains harmonics at every integer multiple $k f_0$ whose amplitudes decay slowly as $1/k$. At $f_0 = 2\text{ kHz}$ and $f_s = 48\text{ kHz}$, the 13th harmonic ($26\text{ kHz}$) is only $-22.3\text{ dB}$ down and folds back to $22\text{ kHz}$. Higher harmonics fold across the whole audible band.

### PolyBLEP (Polynomial Band-Limited Step)

Classic analog waveforms do not need $16\times$ oversampling. **PolyBLEP** (Polynomial Band-Limited Step, popularized by Välimäki) replaces the instantaneous vertical discontinuity of a naive sawtooth or square wave with a smooth, 2-sample polynomial residual centered on the wrap point.

Let $t \in [0, 1)$ be the current normalized phase and $dt = f_0 / f_s$ be the phase increment per sample (with $dt < 0.5$). The PolyBLEP correction residual for a unit upward step is:

$$
\operatorname{polyBLEP}(t, dt) =
\begin{cases}
2u - u^2 - 1 = -(1 - u)^2, & t < dt, \quad u = \dfrac{t}{dt} \\[8pt]
u^2 + 2u + 1 = (1 + u)^2, & t > 1 - dt, \quad u = \dfrac{t - 1}{dt} \\[8pt]
0, & \text{otherwise}
\end{cases}
$$

**Engineering check:** A naive sawtooth $y_{\text{naive}}(t) = 2t - 1$ jumps downward by $2$ as $t$ wraps from $1^-$ to $0^+$. Subtracting $\operatorname{polyBLEP}(t, dt)$ shifts $t \to 1^-$ from $+1$ down to $0$ and $t \to 0^+$ from $-1$ up to $0$, making both value and slope continuous across the wrap and reducing aliasing by $20$–$40\text{ dB}$ at negligible CPU cost.

![Figure 11: PolyBLEP band-limiting replaces the infinite-bandwidth jump at t = 1.0 with a smooth 2-sam](./figures/11-polyblep-transition.png)

*Figure 11: PolyBLEP band-limiting replaces the infinite-bandwidth jump at $t = 1.0$ with a smooth 2-sample polynomial transition.*

```cpp
inline double polyBlep(double t, double dt) noexcept {
    if (t < dt) {
        const double u = t / dt;
        return u + u - u * u - 1.0;
    }
    if (t > 1.0 - dt) {
        const double u = (t - 1.0) / dt;
        return u * u + u + u + 1.0;
    }
    return 0.0;
}

// Band-limited sawtooth and variable-width pulse (pw in [0.05, 0.95]):
// Watch the falling-edge sign: (phase - pw + 1.0), NEVER (phase + pw)!
double saw   = (2.0 * phase - 1.0) - polyBlep(phase, dt);
double pulse = (phase < pw ? 1.0 : -1.0)
             + polyBlep(phase, dt)
             - polyBlep(std::fmod(phase - pw + 1.0, 1.0), dt);
```

### MinBLEP, Mipmapped Wavetables, and Waveguide Dispersion Budgets

For hard-sync oscillators or very clean high registers, upgrade to **MinBLEP** (precomputed minimum-phase windowed-sinc step residuals) or **mipmapped wavetables**: precompute one band-limited wavetable per octave (or half-octave) via inverse FFT, keeping only harmonics satisfying $k f_{\max} < f_s / 2$, and crossfade smoothly between adjacent mipmaps as pitch rises.

In physical-modeling waveguides (piano, guitar, bowed strings), check two high-register invariants: (1) bound fixed-order allpass dispersion cascades strictly below the string’s sample period $f_s / f_0$ (a fixed 8-stage dispersion filter can add $>30$ samples of delay, collapsing treble notes like C8 over two octaves flat at $48\text{ kHz}$), and (2) express all modulation depths, pluck normalizations, and body-decay poles in physical seconds or Hz rather than fixed sample counts.

> **Rule #8:** Never ship a naive geometric sawtooth, square, or pulse oscillator. Require PolyBLEP, MinBLEP, or octave-mipmapped wavetables, and verify aliasing on a high-pitched note sweep up to $4\text{ kHz}$.

## Chapter 9: FFT, Convolution, and Spectral Processing

Convolution reverbs, spectral denoisers, vocoders, and linear-phase equalizers work in the frequency domain. There, a missed $1/N$ factor makes the output $20\log_{10} N$ dB too loud ($+60\text{ dB}$ at $N = 1024$), and a misaligned overlap buffer causes periodic clicks.

### The DFT and Three Common Agent Errors

The Discrete Fourier Transform maps $N$ real time-domain samples $x[n]$ to $N$ complex frequency bins $X[k]$ spaced by $\Delta f = f_s / N$:

$$
X[k] = \sum_{n=0}^{N-1} x[n]\, e^{-j 2\pi k n / N}, \qquad x[n] = \frac{1}{N} \sum_{k=0}^{N-1} X[k]\, e^{+j 2\pi k n / N}
$$

Never assume an FFT library automatically applies $1/N$ on the inverse transform—FFTW, Accelerate vDSP, and PocketFFT all use distinct scaling conventions. Guard against three recurring agent errors:

1.  **Confusing zero-padding with frequency resolution:** Appending zeros interpolates the spectrum onto finer bins, but true ability to separate two close tones depends strictly on the observed signal duration and window main-lobe width.

2.  **Ignoring spectral leakage:** The DFT assumes its $N$-sample frame repeats periodically. Sharp discontinuities at frame edges splatter energy across all bins unless tapered by a window (Hann, Blackman–Harris).

3.  **Breaking Hermitian symmetry:** For real signals, $X[N - k] = X^*[k]$ and bins $X[0]$ (DC) and $X[N/2]$ (Nyquist) must remain purely real. Arbitrary edits to complex bins violate symmetry and corrupt the inverse transform.

### STFT Framing and the Perfect-Reconstruction Test

Host callback sizes ($17, 64, 256$ samples) are OS scheduling quanta, not spectral analysis frames. Always decouple host buffer ingestion from internal Short-Time Fourier Transform (STFT) framing using internal input/output ring buffers, frame size $N$, and hop size $H$. For analysis window $w_a[n]$ and synthesis window $w_s[n]$, identity reconstruction requires the **Constant Overlap-Add (COLA)** condition:

$$
\sum_{m=-\infty}^{\infty} w_a[n - m H]\, w_s[n - m H] = 1 \qquad \forall n
$$

**Common agent error:** A Hann window before the FFT and again after the IFFT at $50\%$ overlap ($H = N/2$) sums $\sin^4(\cdot)$ instead of $\sin^2(\cdot)$, which causes periodic amplitude modulation. Dual Hann windows need $75\%$ overlap ($H = N/4$, normalized by $2/3$); square-root Hann windows work at $50\%$. The first spectral test is always **identity reconstruction**: forward STFT $\to$ no-op $\to$ inverse STFT must null against the latency-aligned input below $-120\text{ dBFS}$.

### Overlap-Add Convolution and Burst Latency

Direct convolution with a 2-second concert hall impulse response ($M = 96{,}000$ samples at $48\text{ kHz}$) costs $96{,}000$ multiply-adds per sample. By the convolution theorem, $\mathcal{F}\{x * h\} = \mathcal{F}\{x\} \cdot \mathcal{F}\{h\}$, turning convolution into pointwise complex multiplication. Because the DFT performs *circular* convolution, **Overlap-Add (OLA)** pads each $B$-sample block and $M$-sample IR to FFT size:

$$
N \ge B + M - 1
$$

The diagram below illustrates the OLA pipeline.

![Figure 12: Overlap-Add (OLA) linear convolution pipeline. Choosing N ge B + M - 1 prevents circular t](./figures/12-overlap-add-convolution.png)

*Figure 12: Overlap-Add (OLA) linear convolution pipeline. Choosing $N \ge B + M - 1$ prevents circular time-domain wraparound.*

**Burst latency:** With a $2048$-point FFT at $B = 64$, 31 callbacks only buffer input, and the 32nd does the entire FFT and complex multiply. Average CPU can read 5%, but that one callback can exceed the $1.33\text{ ms}$ deadline and drop audio.

Production convolution engines avoid burst spikes via **non-uniform partitioned convolution** (Gardner’s architecture): slice the early impulse response into small partitions matching the host buffer size for zero or low latency, and slice the long reverb tail into progressively larger partitions ($256, 1024, 4096, \dots$) whose FFT work is amortized across callbacks or executed on a synchronized lower-priority worker thread with strict deadline slack.

> **Rule #9:** A plausible-looking spectrum proves nothing. Require an identity-reconstruction null test, a direct time-domain convolution reference check, randomized host block-size invariance, and worst-case (not average) callback timing.

## Chapter 10: Musical Time, Automation, MIDI, and State

A tremolo can pass every spectral check and still drift when the buffer size changes, jump phase at a loop point, and respond to automation one block late. These are errors in musical time, not in the signal math.

### Four Clocks and Tempo Integration

Audio software interacts with four distinct clocks: **sample time** ($n / f_s$), **host transport time** (project playhead), **musical time** (bars, beats, PPQ), and **wall-clock time** (`std::chrono`, valid *only* for UI animation, never DSP). At constant tempo $\text{BPM}$, samples per quarter-note beat equal:

$$
N_{\text{beat}} = \frac{60\, f_s}{\text{BPM}}
$$

At $48\text{ kHz}$ and $120\text{ BPM}$, one beat is $24{,}000$ samples. When tempo ramps dynamically, beat position is the integral of instantaneous tempo:

$$
\text{beat}(t) = \text{beat}(0) + \int_0^t \frac{\text{BPM}(\tau)}{60}\, d\tau
$$

Always anchor tempo-synced LFOs and delays to host musical position (PPQ) when transport is running, falling back smoothly to sample-rate phase accumulation only when transport is stopped.

### Sample-Accurate Sub-Block Event Splitting

If a host delivers a 256-sample buffer containing a cutoff jump at sample offset $103$ and a MIDI Note-On at offset $188$, applying both at offset $0$ introduces timing jitter up to an entire buffer length. Split the callback at the sorted event timestamps.

![Figure 13: Sample-accurate event splitting divides one 256-sample callback into three exact sub-block](./figures/13-sample-accurate-subblocking.png)

*Figure 13: Sample-accurate event splitting divides one 256-sample callback into three exact sub-blocks so timing is invariant to host buffer size.*

### MIDI Voice Contracts and Non-Destructive Resets

For equal-tempered MIDI note number $m \in [0, 127]$, pitch frequency is:

$$
f(m) = 440 \cdot 2^{(m - 69)/12}\text{ Hz}
$$

Pitch is the easy part. The spec must also define velocity-zero Note-On handling (equivalent to Note-Off), sustain-pedal hold semantics, voice-stealing priority (oldest releasing voice first, with short $3$–$8\text{ ms}$ anti-click fadeout running in a parallel steal tail rather than being immediately overwritten by the new note), simultaneous Note-On/Off ordering within one block, end-of-block MIDI draining (so events timestamped $\ge \texttt{numSamples}$ are not silently dropped after the sample loop), and non-destructive All-Notes-Off recovery (releasing active voices smoothly while preserving reverb tails rather than hard-zeroing state with `reset()`).

Do not put every lifecycle transition into one destructive `reset()` method: a **sample-rate change** recomputes all filter/resonator coefficients and resizes buffers off-thread (invalidate any `configured_` cache guards inside `prepare()`, and never overwrite user parameters with factory preset 0 inside `prepare()`); a **transport seek** snaps tempo-synced LFOs while deciding explicitly whether to clear reverb tails; a **preset load** crossfades state cleanly. Offline bounces must remain deterministic (explicitly seeded PRNGs re-seeded on `reset()`, zero residual intonation/filter history leaking across `reset()`, and zero dependence on UI frame rate or wall-clock time).

> **Rule #10:** Host callbacks do not define musical time. Split blocks around sample-accurate event offsets, derive tempo-locked phase from host PPQ, and specify distinct policies for sample-rate change, transport seek, and preset load.

## Chapter 11: Goodhart’s Law and the Anti-Goodhart Test Harness

This is the most important chapter in the book.

**Goodhart’s Law:** *When a measure becomes a target, it ceases to be a good measure.*

Agents optimize for the metric they are given. Given “minimize null-test residual on a drum loop,” an agent can pass by synthesizing a dark loop with no high-frequency content (so aliasing disappears), dropping samples to align phase, or hard-clipping outliers to reduce RMS error. It then reports a pass. A closely related failure mode is **Comment–Math Divergence (Phantom Implementation)**: agents frequently write confident comments such as `// PolyBLEP-smoothed saw` or `// Smoothed drawbar gains` directly above naive `2*phase - 1` or unsmoothed assignments, or declare `startSteal()` helpers that are never invoked. Never audit comments—verify every claim through black-box signal measurements.

**Rule Zero of Agentic DSP:** *The agent writing `dsp_core/` is never permitted to author its own easy test audio or relax acceptance thresholds.* Surround your DSP core with an immutable, adversarial, multi-domain test harness—a compiled C++ runner driven by an independent Python/NumPy measurement suite that the agent may execute, never weaken.

### Five Hard-to-Game DSP Tests

#### 1. Isolated Single-Tone Aliasing vs. Separate Two-Tone IMD

A common verification mistake is feeding a two-tone signal ($18.5\text{ kHz} + 19.5\text{ kHz}$) into a saturator and labeling *all* non-harmonic energy below Nyquist as “aliasing.” Even a mathematically ideal, zero-aliasing analog circuit produces legitimate in-band **intermodulation distortion (IMD)**: 3rd-order products at $2f_1 - f_2 = 17.5\text{ kHz}$ and $2f_2 - f_1 = 20.5\text{ kHz}$, 5th-order at $16.5\text{ kHz}$, and 2nd-order difference tones at $f_2 - f_1 = 1\text{ kHz}$ for asymmetric curves.

Split this into two measurements, each with a Blackman–Harris windowed FFT:

- **Single-Tone Aliasing Test:** Feed a sine wave with $f_0 > f_s/4$, such as $13{,}347\text{ Hz}$ or $15{,}000\text{ Hz}$, at $-1\text{ dBFS}$ ($f_s = 48\text{ kHz}$). Every harmonic $k f_0$ for $k \ge 2$ then exceeds $f_N = 24\text{ kHz}$, so *any* spectral peak below Nyquist other than $f_0$ is aliasing. Assert peak alias spur $\le -70\text{ dBFS}$ (or stricter per spec).

- **Two-Tone IMD Characterization:** Feed $18.5\text{ kHz} + 19.5\text{ kHz}$ at $-6\text{ dBFS}$ each, explicitly separating expected baseband IMD bins ($|m f_1 \pm n f_2| < f_N$) from folded high-order alias bins.

#### 2. The Dynamic Transfer-Curve Sweep

Feed pure $1\text{ kHz}$ sine bursts stepped from $-60\text{ dBFS}$ up to $+18\text{ dBFS}$ in $3\text{ dB}$ increments, allowing the envelope to settle on each step. Verify unity gain below threshold, ratio slope within $\pm 0.2\text{ dB}$ of the analytical spec curve, and headroom above $0\text{ dBFS}$. This test catches pre-compressor clipping directly.

#### 3. The Slew-Rate and Modulation Click Detector

Sweep every continuous parameter (cutoff, delay time, drive, mix, bypass) across its full range and boundary crossings while feeding a clean $440\text{ Hz}$ sine wave. High-pass filter the output above $2\text{ kHz}$ and inspect first and second finite differences ($\Delta y[n]$ and $\Delta^2 y[n]$). Any impulsive spike exceeding the band-limited slew bound flags sample dropping, missing parameter smoothing, or buffer-wrap bugs.

#### 4. Randomized Prime Block-Size Invariance

Process a 5-second broadband test mix (pink noise, transients, sine sweeps) once in a single contiguous $4096$-sample block to obtain $y_{\text{ref}}$. Reset the processor and process the exact same signal chopped into randomized prime block sizes ($1, 3, 7, 13, 37, 113, 257, 512$) to obtain $y_{\text{chunk}}$. Assert:

$$
\max_n \left|y_{\text{ref}}[n] - y_{\text{chunk}}[n]\right| \le 10^{-6} \quad (-120\text{ dBFS in \texttt{float}})
$$

*Numerical caveat:* On long resonant IIR feedback chains where SIMD vector tail loops alter FMA rounding order across block sizes, either enforce deterministic scalar-equivalent reduction order or document a slightly relaxed tolerance ($10^{-5}$) explicitly in `dsp-spec.md`.

#### 5. Multi-Sample-Rate, Live SR Switch, and Chaos Resilience

Run core cutoff, attack/release, gain parity, and latency checks across $44.1, 48, 88.2, 96$, and $192\text{ kHz}$ *including a live mid-stream sample-rate switch* ($48\text{ kHz} \to 96\text{ kHz} \to 44.1\text{ kHz}$, which exposes stale `configured_` filter caches and truncated $192\text{ kHz}$ delay buffers). Add a chaos pass: 5–10 seconds of pure digital silence (denormal CPU ratio check $< 1.2\times$), a $0\text{ dBFS}$ Dirac impulse followed by silence (zero `NaN`/`Inf`, bounded tail), mid-stream `reset()` determinism checks, and resampler passband-flatness plus waveshaper $C^1$ monotonicity checks.

> **Rule #11:** Lock the verification harness out of the agent’s write scope, separate single-tone aliasing from baseband IMD, and require printed numerical measurements alongside every pass/fail verdict.

## Chapter 12: Performance — Cache, SIMD, and Tail Latency

A plugin can pass RealtimeSanitizer and still crackle with 16 voices and $4\times$ oversampling. Freedom from blocking calls is necessary but not sufficient: the *worst* callback must also finish well inside $T_{\text{budget}}$.

### Tail Latency, Not Average CPU

Suppose a plugin averages $0.25\text{ ms}$ per callback at $64$ samples / $48\text{ kHz}$ ($T_{\text{budget}} = 1.333\text{ ms}$), yet spikes to $1.65\text{ ms}$ once every 32 callbacks because of an unpartitioned FFT, a cache-thrashing preset swap, or denormal microcode traps. Average CPU looks fine, but audio still drops out. Always record **median, p99, p99.9, and observed maximum** callback durations, plus deadline exceedance counts.

![Figure 14: Why mean CPU misleads: the bursty processor has lower average latency than the determinist](./figures/14-tail-latency-vs-mean.png)

*Figure 14: Why mean CPU misleads: the bursty processor has lower average latency than the deterministic core, yet triggers audio dropouts whenever tail spikes cross the $1.33\text{ ms}$ deadline.*

### SIMD Dependencies and AoS vs. SoA Memory Layout

Modern CPUs execute 4 to 8 floating-point operations per instruction via SIMD (NEON, SSE/AVX). Independent sample loops (`out[i] = in[i] * gain`) auto-vectorize cleanly. Recursive IIR filters ($y[n] = a x[n] + b y[n-1]$) carry a sample-to-sample data dependency that blocks horizontal vectorization across time.

The standard solution is to vectorize *across parallel channels or synth voices* using a **Structure of Arrays (SoA)** memory layout rather than an **Array of Structures (AoS)** layout. Storing 4 or 8 voice phases contiguously lets one SIMD register advance all 4 or 8 voices simultaneously with minimal cache misses.

![Figure 15: Memory layout comparison for 4 polyphonic voices. SoA packs identical fields contiguously](./figures/15-aos-vs-soa-simd.png)

*Figure 15: Memory layout comparison for 4 polyphonic voices. SoA packs identical fields contiguously so one SIMD instruction updates 4 voices in parallel.*

### Hoisting Transcendentals and Disciplined Optimization

Calls to `std::exp`, `std::tan`, and `std::tanh` are orders of magnitude slower than fused multiply-adds. Never recompute static ballistics (`std::exp(-1/(tau*fs))`) or constant panning (`cos`/`sin`) inside the inner sample loop—cache them whenever parameters or $f_s$ change. Replace per-grain trigonometric windows (e.g., 3-term Blackman–Harris `cos` calls across 128 grains) with precomputed 1024-point lookup tables, and gate always-on UI spectrum filter banks off whenever the plugin editor is closed or audio is idle. Keep audio I/O buffers in 32-bit `float` for half the cache footprint while keeping sensitive filter/accumulator states in 64-bit `double`. Follow the strict loop: **Measure $\to$ Change one bottleneck $\to$ Re-run the full correctness suite $\to$ Re-benchmark**.

> **Rule #12:** Optimize only from profiler evidence, report p99/max tail latencies alongside mean CPU, and re-run the entire anti-Goodhart correctness suite after every optimization.

## Chapter 13: Host Compatibility, Validation, and Portability

Much of commercial plugin engineering is compatibility with hosts, operating systems, and CPU architectures, not DSP. Real hosts will:

- Pass a $0$-sample or $0$-channel probe block immediately before a $17$-sample block—always guard `numSamples <= 0 || numChannels <= 0` before calling `buffer.getWritePointer(0)`.

- Deliver a block *larger* than the `maxBlockSize` promised in `prepareToPlay()`. Do not reallocate scratch buffers on the fly, and never silently skip convolution or FX on oversized blocks. Use **sub-blocking**: split the incoming buffer inside `processBlock()` into chunks of at most `maxBlockSize`.

- Request mono-out, mono-in/stereo-out, or sidechain bus layouts, or $100\times$ real-time offline bounces—on mono outputs, downmix stereo engines cleanly as $0.5(L + R)$ rather than dropping the right channel or aliasing `outR = outL`.

- Destroy and recreate your plugin editor window 20 times while audio is actively playing (never capture raw `[this]` in async file-chooser callbacks; use `Component::SafePointer`).

### Parameter ID Stability and State Persistence

When agents refactor variable names, they often rename parameter IDs or XML/JSON serialization keys too. Once that ships, every project saved with the previous version loads with default values. Lock three persistence invariants:

1.  **Immutable Parameter IDs:** Treat string/integer parameter IDs (e.g., `"drive_norm"`, `"mix_pct"`) as a permanent public API. Never rename them after release.

2.  **Versioned State Schema:** Store an explicit `schemaVersion` integer in every saved state blob, with deterministic migration code for older versions and safe clamping for out-of-range values.

3.  **Round-Trip Fuzz Testing:** Serialize random parameter states to binary, restore them into a fresh plugin instance, and verify bit-exact parameter recovery.

### The Automated Validation Gauntlet

A release is not complete until CI passes these validators:

1.  `pluginval --strictness-level 10 --rtcheck enabled` — random block sizes, parameter fuzzing, state save/restore, background thread safety, and real-time allocation checks.

2.  `auval -v <type> <subt> <manu>` — Apple’s Audio Unit validator (Logic Pro refuses plugins that fail).

3.  `clap-validator validate` and Steinberg’s VST3 `validator` — format-specific bus, MIDI, and state compliance.

4.  **Sanitizer Suite:** Headless `dsp_core` tests compiled under **ASan** (memory safety), **UBSan** (undefined behavior), **TSan** (thread races), and **RTSan** (real-time safety).

### macOS Portability

Local builds hide three portability bugs. These are the bugs that stopped the Vulf clone from launching on Devin Kerr’s Mac:

- **Deployment Target:** Pin `CMAKE_OSX_DEPLOYMENT_TARGET` explicitly (e.g., `12.0` or `13.0`) so older macOS machines do not crash on missing symbols.

- **Universal2 Binaries:** Build `arm64;x86_64` so both Apple Silicon and Intel/Rosetta hosts load the plugin.

- **Signing and Notarization:** Unsigned internet downloads get quarantined as “damaged” by macOS Gatekeeper. Sign with a Developer ID certificate, enable Hardened Runtime, and notarize via `xcrun notarytool` (verified with `codesign --verify --deep --strict`).

> **Rule #13:** Sub-block oversized host buffers, freeze parameter IDs with versioned state schemas, and never ship a binary that has not passed `pluginval` level 10, format validators, and Universal2 signing/notarization.

## Chapter 14: When the Numbers Pass but the Sound Is Wrong

A compressor can meet every measured target (transfer curve within $\pm 0.1\text{ dB}$, aliasing below $-80\text{ dBFS}$, clean `pluginval` level 10) and still sound lifeless on a drum bus. That is the gap between a **correct signal processor** and a **good musical instrument**.

### Three Independent Dimensions of Quality

Evaluate every audio processor along three orthogonal axes:

- **Mathematical correctness:** Does the code faithfully implement its equations and state invariants?

- **Technical audio quality:** Is it free of unintended defects (aliasing, zipper noise, clicks, DC drift, comb filtering)?

- **Musical quality:** Does it produce an expressive, cohesive, useful sound in real mixes?

Human hearing is not an FFT. **Frequency masking** hides quiet partials near loud ones; **temporal masking** shifts perception around transients; **equal-loudness contours** alter perceived bass and treble balance with monitoring volume; and **mix context** often reverses solo impressions.

### Loudness Matching, ABX, and Preference Testing

If Version A plays $1.5\text{ dB}$ louder than Version B, listeners usually judge Version A “punchier, warmer, and clearer,” even when it is worse. Match playback levels using ITU-R BS.1770 integrated loudness (LUFS) for programme material, supplemented by careful ear-verified gain trim on spiky drum transients (never match solely by sample peak).

Keep two listening protocols distinct:

- **Blinded ABX Testing:** Answers *discrimination* (“Can a trained listener reliably tell A from B?”). A small failed ABX run never proves universal transparency.

- **Level-Matched Blind Preference Testing:** Answers *musical utility* via concrete prompts (“Which preserves snare transient snap?” “Which sits cleanly inside the full mix?”), never vague questions like “Which sounds more analog?”

### Listening Corpus and Artifact Classification

Maintain a fixed, diverse listening corpus (sparse acoustic drums, dense electronic drums, vocal, bass, full stereo mixes, quiet fades) plus a **held-out unseen set** so neither you nor your agent overfits to three familiar loops. When an artifact appears during listening, classify it explicitly:

1.  **Intended:** Defined coloration specified in `dsp-spec.md`.

2.  **Acceptable trade-off:** Measured compromise documented with rationale.

3.  **Unintended defect:** Violates spec—fix the math, never rationalize it away.

4.  **Unresolved:** Needs targeted measurement before deciding.

**Final Listening Protocol:** After all automated gates pass: (1) load the fixed corpus, (2) loudness-match candidates, (3) compare solo and in-mix context, (4) monitor at both moderate and quiet playback levels, (5) audit across headphones and studio monitors, (6) log concrete observations, (7) verify anomalies with targeted plots, and (8) archive the winning settings alongside the exact commit hash.

> **Rule #14:** Measurements verify the technical contract; loudness-matched controlled listening verifies the musical result. Never let a green test replace your ears, and never let “sounds cool” excuse a broken invariant.

## Chapter 15: Workflow — From Spec to Shipped Plugin

In a monolithic repository where UI widgets, preset XML, and filter math share files, nobody can audit the agent’s DSP changes. The remedy is **structural isolation**.

### The Two-Zone Repository Layout

    my-plugin/
    |-- dsp-spec.md              # HUMAN-LOCKED: topology, headroom, PDC, tolerances
    |-- dsp_core/                # ZONE 1: Pure, auditable C++20 math (ZERO OS/JUCE deps)
    |   |-- zdf_svf.hpp          #   <100 lines per primitive, equations in comments
    |   |-- cubic_delay.hpp
    |   |-- adaa_saturator.hpp
    |   `-- processor_chain.hpp  #   Exact 1-to-1 mirror of dsp-spec.md
    |-- tests/                   # IMMUTABLE HARNESS (agent runs, never weakens)
    |   |-- dsp_runner.cpp       #   Compiles w/ ASan + UBSan + RTSan
    |   `-- verify_dsp.py        #   Anti-Goodhart suite: aliasing, curves, clicks, primes
    `-- plugin_shell/            # ZONE 2: Boilerplate (agent works freely here)
        |-- PluginProcessor.cpp  #   Thin JUCE/CLAP wrapper calling dsp_core/
        |-- PluginEditor.cpp     #   UI, lock-free meters, scopes
        `-- CMakeLists.txt       #   Universal2 builds, pluginval, codesign CI

In **Zone 1 (`dsp_core/`)**, keep each file a small, dependency-free, single-purpose C++20 header that you can audit line by line in a few minutes. In **Zone 2 (`plugin_shell/`)**, let the agent generate APVTS parameter trees, preset serialization, CMake/CI pipelines, and UI components at full speed.

![Figure 16: End-to-end Spec-Driven Agentic DSP workflow. Failures at Gate 3 loop strictly back to Zone](./figures/16-spec-driven-workflow.png)

*Figure 16: End-to-end Spec-Driven Agentic DSP workflow. Failures at Gate 3 loop strictly back to Zone 1 math—never to weakening tests.*

### The Four Anti-Sycophancy Rules for Agent Prompts

1.  **Spec Before Code:** Zero C++ edits until `dsp-spec.md` is approved.

2.  **No Self-Authored Easy Tests:** The agent may add *stricter* tests, never weaken thresholds or replace adversarial stimuli with smooth synthetic clips.

3.  **No Corpus Rationalization:** If a test fails, the agent may not dismiss it as “subtle” or “musical.” Isolate the root cause in `dsp_core/` and fix the math.

4.  **Honesty Over Green Checkmarks:** If `pluginval`, `auval`, or RTSan is missing in the environment, report `SKIPPED (tool unavailable)`—never `PASS`.

### End-to-End Capstone: Building `StereoSaturator`

The ten steps below build a production stereo saturator with Drive ($1.0$–$8.0$), Output ($-24$ to $+12\text{ dB}$), Mix ($0$–$1$), and Bypass:

1.  **Write `dsp-spec.md`:** Declare supported rates ($44.1$–$192\text{ kHz}$), independent stereo channels, $4\times$ minimum-phase half-band oversampling (zero pre-ringing on drums), latency-aligned linear dry/wet mix, $10\text{ ms}$ crossfaded latency-preserving bypass, and finite-input clamping policy.

2.  **Choose a level-preserving reference:** Use $f(x, g) = \tanh(g x) / \tanh(g)$ rather than $\tanh(g x)/g$, so full-scale signals stay near $0\text{ dBFS}$ instead of dropping $18\text{ dB}$ at $g=8$. Document the resulting small-signal boost $g / \tanh(g)$, or add an explicit output-trim curve.

3.  **Verify baseline failure first:** Run the single-tone $15\text{ kHz}$ aliasing test on the un-oversampled reference and confirm that it fails. This proves the harness catches aliasing.

4.  **Add oversampling + ADAA1:** Wrap the waveshaper in an independently verified $4\times$ resampler (or $2\times$ + overflow-proof ADAA1) and re-run until foldback drops below $-75\text{ dBFS}$.

5.  **Implement PDC-aligned Dry/Wet and Bypass:** Populate a power-of-two dry delay line matching the exact wet-path integer latency $D_{\text{wet}}$, blend linearly $y = (1-m)\,x_{\text{dry}} + m\,y_{\text{wet}}$, and apply $10\text{ ms}$ smoothed bypass crossfading while keeping reported PDC constant.

6.  **Keep the core host-independent:** Expose `prepare()`, `reset()`, `setParameters()`, `process()`, and `latencySamples()`, with no JUCE or OS headers. `process()` sub-blocks internally.

7.  **Run the immutable Python/C++ harness + sanitizers:** Pass transfer-curve accuracy ($\pm 0.2\text{ dB}$), single-tone aliasing, prime block-size invariance ($< -120\text{ dBFS}$), channel independence, silence/denormal chaos, ASan, UBSan, TSan, and RTSan.

8.  **Wrap in Zone 2 shell and run host validators:** Pass `pluginval` level 10 with `--rtcheck enabled`, `auval`, VST3/CLAP validators, and state round-trip fuzzing.

9.  **Benchmark tail latency:** Verify p99.9 and max callback durations stay safely under $20\%$ of $T_{\text{budget}}$ at $B = 64$, $f_s = 48$ and $96\text{ kHz}$.

10. **Execute the loudness-matched listening protocol:** Audit across the fixed and held-out corpora, fix any tonal defect, and ship a signed Universal2 release.

### What Remains Uniquely Yours

With boilerplate automated, sanitizers on the audio thread, and the harness catching basic errors, what remains is **the design of the sound**. An agent converges on the average of the textbook processors in its training data. *You* decide that a saturator should bloom in the upper midrange, tighten the low end at high drive, and respond to playing dynamics. The workflow in this book removes the routine work so you can spend your time on those decisions.

> **Rule #15:** Isolate math in Zone 1, automate boilerplate in Zone 2, enforce all four Anti-Sycophancy Rules, and define “done” strictly by measured gates plus controlled listening.

## Appendix: DSP Quick Reference 

### A.1 Core Formulas 

| **Concept** | **Exact Formula** | **Critical Watch-Out** |
|:---|:---|:---|
| Callback Budget | $T_{\text{budget}} = B / f_s$ | $64 / 48{,}000 \approx 1.333\text{ ms}$ for entire DAW |
| 1-Pole Smoother | $\alpha = e^{-1 / (\tau f_s)}$, $y = \alpha y_{n-1} + (1-\alpha)x$ | Clamp $\tau \ge 10^{-4}\text{ s}$; recompute on $f_s$ change |
| DC Blocker ($10\text{ Hz}$) | $y_n = x_n - x_{n-1} + R y_{n-1}$, $R = e^{-2\pi f_c / f_s}$ | Strictly $R \in (0, 1)$; required after asymmetric clips |
| Stable ADAA1 $\tanh$ | $F_1(x) = |x| + \ln(1 + e^{-2|x|}) - \ln 2$ | Never use `log(cosh(x))` (overflows to `NaN`) |
| Padé `fastTanh` | $x(27 + x^2) / (27 + 9x^2)$, $|x| \le 3$ | Clamp strictly at $\pm 3.0$ ($\pm 4.5$ overshoots; unclamped diverges) |
| 1st-Order Allpass Delay | $\tau_{\text{DC}} = (1 - c) / (1 + c)$ | Smaller $c$ = *longer* delay in polyphase HIIR branches |
| ZDF-SVF Warp | $g = \tan(\pi f_c / f_s)$, $k = 1/Q$ | Clamp $f_c \le 0.49 f_s$ before calling `tan()` |
| Aliasing Foldback | $f_{\text{alias}} = |f_h - \operatorname{round}(f_h/f_s)\, f_s|$ | Any nonlinearity needs oversampling or ADAA |
| PolyBLEP ($t < dt$) | $\text{blep} = 2u - u^2 - 1$, $u = t/dt$ | Smooths naive saw/pulse jumps across wrap |

### A.2 Default Pass/Fail Thresholds for the Verification Harness 

| **Verification Gate** | **Default Threshold** | **Failure Mode Caught** |
|:---|:---|:---|
| Prime Block-Size Invariance | Peak residual $\le -120\text{ dBFS}$ ($10^{-6}$) | Block-rate smoothing, LFO drift, framing bugs |
| Linear / Modulated Delay Floor | Non-harmonic spurs $\le -100\text{ dBFS}$ | Integer rounding, sample dropping, wrap bugs |
| Single-Tone Aliasing ($15\text{ kHz}$) | Foldback spurs $\le -70\text{ dBFS}$ | Missing oversampling or broken ADAA guards |
| Dynamic Transfer Curve | Within $\pm 0.2\text{ dB}$ of spec ($-60$ to $+18\text{ dBFS}$) | Wrong stage order, unintended clipping ceilings |
| Silence / Impulse Chaos | $0$ `NaN`/`Inf`; silence CPU $< 1.2\times$ | Denormal stalls, unstable feedback poles |
| Real-Time & Host Validation | RTSan clean + `pluginval` level 10 | Hidden allocations, locks, host edge-case crashes |

### A.3 Pull-Request Red Flags 

- Any `std::vector::resize()`, `push_back()`, `new`, `std::mutex`, `MidiKeyboardState::processNextMidiBuffer()`, or `setValueNotifyingHost()` reachable from `processBlock()`.

- Un-oversampled `std::tanh(x)`, `std::log(std::cosh(x))`, Padé `fastTanh` clamped past $\pm 3.0$, or unclamped rational `softClip` on a saturation stage.

- Direct Form I/II biquads with per-sample, LFO, or envelope-modulated cutoff.

- Signed modulo `delayIdx % bufferSize` instead of unsigned power-of-two bitmasking, or $O(N_{\text{la}})$ per-sample limiter peak scans.

- Hardcoded `44100.0`, `48000.0`, `512`, raw per-sample decays (`0.996`), or delay modulation depths in samples inside `dsp_core/`.

- Missing `numChannels <= 0 || numSamples <= 0` guard before `getWritePointer(0)`, un-drained end-of-block MIDI, or `AllNotesOff -> reset()` clicks.

- Always-on UI spectrum filter banks running when the editor is closed, or `if (delay < 2) dropSamples();` / un-crossfaded bypass hacks.

- Comment–Math Divergence (e.g., `// PolyBLEP` above naive `2*ph - 1`) or an agent closing a failed measurement by writing: *“This deviation is subtle and musically acceptable.”*

### A.4 Production Worked Example: Multi-Channel Auto-Filter with ADAA Saturation 

This header-only C++20 Zone 1 module applies the main principles of this book: independent multi-channel state (no silent stereo-to-mono collapse), cached transcendental coefficients, clamped time constants, per-sample parameter smoothing, overflow-proof ADAA1 saturation (noting its $0.5$-sample group delay), sample-rate-invariant DC blocking, portable denormal protection, and safe sub-blocking.

```cpp
#pragma once
#include <algorithm>
#include <array>
#include <cmath>
#include <cstddef>

namespace dsp_core {

template <size_t MaxChannels = 8>
struct AutoFilterCore {
    static constexpr double kPi = 3.14159265358979323846;
    static constexpr double kLn2 = 0.693147180559945309417;

    // --- Target Parameters ---
    double sampleRate      = 48000.0;
    double targetCutoffHz  = 500.0;
    double envDepthHz      = 2000.0;
    double qResonance      = 2.0;
    double attackTimeSec   = 0.010;
    double releaseTimeSec  = 0.100;
    double targetDrive     = 1.5;

    // --- Cached Coefficients (updated off the inner sample loop) ---
    double attCoeff        = 0.0;
    double relCoeff        = 0.0;
    double smoothCoeff     = 0.0;
    double dcPoleR         = 0.998;

    // --- Smoothed Parameters ---
    double smoothCutoffHz  = 500.0;
    double smoothDrive     = 1.5;

    // --- Per-Channel State (preserves true stereo / multi-channel separation) ---
    struct ChannelState {
        double envState = 0.0;
        double s1       = 0.0;
        double s2       = 0.0;
        double xPrev    = 0.0;
        double dcXPrev  = 0.0;
        double dcYPrev  = 0.0;
    };
    std::array<ChannelState, MaxChannels> chState{};

    void prepare(double newSampleRate) noexcept {
        sampleRate = std::max(newSampleRate, 8000.0);
        updateCoefficients();
        reset();
    }

    void updateCoefficients() noexcept {
        const double safeAtt = std::max(attackTimeSec, 1.0e-4);
        const double safeRel = std::max(releaseTimeSec, 1.0e-4);
        attCoeff    = std::exp(-1.0 / (safeAtt * sampleRate));
        relCoeff    = std::exp(-1.0 / (safeRel * sampleRate));
        smoothCoeff = std::exp(-1.0 / (0.010 * sampleRate)); // 10 ms smoothing
        dcPoleR     = std::exp(-2.0 * kPi * 10.0 / sampleRate);
    }

    void setParameters(double cutoffHz, double depthHz, double q,
                       double attSec, double relSec, double drive) noexcept {
        targetCutoffHz = std::clamp(cutoffHz, 20.0, 0.49 * sampleRate);
        envDepthHz     = std::clamp(depthHz, 0.0, 18000.0);
        qResonance     = std::clamp(q, 0.25, 20.0);
        attackTimeSec  = std::max(attSec, 1.0e-4);
        releaseTimeSec = std::max(relSec, 1.0e-4);
        targetDrive    = std::clamp(drive, 1.0, 8.0);
        updateCoefficients();
    }

    void reset() noexcept {
        smoothCutoffHz = targetCutoffHz;
        smoothDrive    = targetDrive;
        for (auto& st : chState) {
            st = ChannelState{};
        }
    }

    [[nodiscard]] static inline double flushDenormal(double x) noexcept {
        return (std::abs(x) < 1.0e-24) ? 0.0 : x;
    }

    [[nodiscard]] static inline double adaaTanhF1(double x) noexcept {
        const double ax = std::abs(x);
        return ax + std::log1p(std::exp(-2.0 * ax)) - kLn2;
    }

    // Note: Enable CPU FTZ/DAZ (e.g., ScopedNoDenormals) at audio callback entry.
    // ADAA1 introduces a 0.5-sample group delay; pair with 2x oversampling in high-gain modes.
    void processBlock(const float* const* inputs, float* const* outputs,
                      size_t numChannels, size_t numSamples) noexcept {
        if (numChannels == 0 || numSamples == 0) return;
        const size_t activeCh = std::min(numChannels, MaxChannels);
        const double k = 1.0 / qResonance;

        for (size_t s = 0; s < numSamples; ++s) {
            // Smooth continuous parameters once per sample across all channels
            smoothCutoffHz = smoothCoeff * smoothCutoffHz + (1.0 - smoothCoeff) * targetCutoffHz;
            smoothDrive    = smoothCoeff * smoothDrive    + (1.0 - smoothCoeff) * targetDrive;
            const double normDenom = std::tanh(smoothDrive);

            for (size_t ch = 0; ch < activeCh; ++ch) {
                auto& st = chState[ch];
                const double inSample = static_cast<double>(inputs[ch][s]);

                // 1. Envelope Detection (cached asymmetric 1-pole ballistics)
                const double inAbs = std::abs(inSample);
                const double coeff = (inAbs > st.envState) ? attCoeff : relCoeff;
                st.envState = flushDenormal(coeff * st.envState + (1.0 - coeff) * inAbs);

                // 2. Modulated ZDF-SVF Lowpass
                const double fc = std::clamp(smoothCutoffHz + envDepthHz * st.envState,
                                             20.0, 0.49 * sampleRate);
                const double g  = std::tan(kPi * fc / sampleRate);
                const double a1 = 1.0 / (1.0 + g * (g + k));
                const double a2 = g * a1;
                const double a3 = g * a2;

                const double v3 = inSample - st.s2;
                const double v1 = a1 * st.s1 + a2 * v3;
                const double v2 = st.s2 + a2 * st.s1 + a3 * v3;
                st.s1 = flushDenormal(2.0 * v1 - st.s1);
                st.s2 = flushDenormal(2.0 * v2 - st.s2);

                // 3. Level-Normalized First-Order ADAA Saturation
                const double xDriven = v2 * smoothDrive;
                const double deltaX  = xDriven - st.xPrev;
                double satRaw = 0.0;
                if (std::abs(deltaX) > 1.0e-6) {
                    satRaw = (adaaTanhF1(xDriven) - adaaTanhF1(st.xPrev)) / deltaX;
                } else {
                    satRaw = std::tanh(0.5 * (xDriven + st.xPrev));
                }
                st.xPrev = xDriven;
                const double satOut = satRaw / normDenom;

                // 4. Sample-Rate-Invariant 10 Hz DC Blocker
                const double dcOut = flushDenormal(satOut - st.dcXPrev + dcPoleR * st.dcYPrev);
                st.dcXPrev = satOut;
                st.dcYPrev = dcOut;

                outputs[ch][s] = static_cast<float>(dcOut);
            }
        }
    }
};

} // namespace dsp_core
```
