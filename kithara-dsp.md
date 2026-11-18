# kithara-dsp

Documentation reviewed from [source revision `52e9d749b`](https://github.com/zvuk/kithara/tree/52e9d749b54af0bd784780deb02afd9486af52e0/crates/kithara-dsp). This records the documented contract at that revision; it is not a new runtime validation. [API and usage](https://github.com/zvuk/kithara/blob/52e9d749b54af0bd784780deb02afd9486af52e0/crates/kithara-dsp/README.md) · [All crates](Crates).

Vector DSP kernels over planar `f32` slices (layout, sanitize, downmix,
element-wise arithmetic and fade gains, biquad cascades, window interpolation,
the real FFT, complex spectral difference, autocorrelation and the sum of
squares), a planar delay line whose frame history comes from the caller's
`kithara-bufpool` region, plus the one import path for firewheel's fade, mix
and smoothing helpers and for the `biquad` crate's filter designs.

## Purpose

Layout and sanitize loops used to live inline in `kithara-signal` and
`kithara-decode`, on the scalar path or on `fast-interleave`. `kithara-dsp`
owns them as free functions whose backend the build target picks, so a hot
loop is vectorised once and every consumer gets the same bits.

The offline analyzers followed the same pattern: `kithara-beat` and
`kithara-waveform` each planned their own `realfft` transform and built their
own Hann table, and `kithara-waveform`, `kithara-analysis`'s producer and its
beat analyzer each averaged channels in their own loop. They now take the
spectrum from `spectrum::Fft` and the mono mix from `downmix`, so one length
contract, one window and one downmix serve every analyzer.

## Public surface

- `deinterleave_variable` repeats the signature of `fast_interleave`'s function
  for `f32` and returns `()`. It writes the same bits (pinned against
  `fast_interleave` for 1–8 × 1–8 channels, with NaN payloads, infinities and
  subnormals in the data). Surplus output channels stay untouched, surplus
  input channels are ignored.
- `interleave_channel_major` and `deinterleave_channel_major` address every
  plane of one strided channel-major slice (channel `c` fills
  `slice[c * stride..(c + 1) * stride]`), so any channel count runs without a
  slice of plane references and without allocating. They equal the
  `fast_interleave` functions over `chunks_exact(stride)`; samples past the
  last whole plane are ignored or stay untouched.
- **Deliberate difference:** where `fast_interleave` panics on a short slice,
  these handle the whole frames every used slice holds (the common prefix) and
  leave the rest untouched.
- `sanitize` is the only function that rewrites values: `NaN`, ±infinity,
  subnormals and −0.0 become +0.0, bit-identical to
  `kithara_signal::sanitize_sample` (pinned by an exhaustive 2³² bit-pattern
  test in `tests/crates/dsp`). No other kernel sanitizes implicitly.
- `filter::Biquad` runs biquad sections in cascade over planar channels,
  and every plane carries its own coefficients: `retune_plane` changes the
  filter of one plane's section and leaves the other planes untouched, while
  section-wide `retune` keeps one filter for every plane. `new` allocates the
  state (and the vDSP setup on Apple); `retune`, `retune_plane`, `process`,
  `settle` and `copy_state` do not allocate. `retune` takes
  `filter::Coefficients`, rounds them to `f32` and refuses a non-finite value
  or a pole outside the unit circle; per-plane tuning applies the same
  admission. Validation completes before any mutation, so a refused update
  changes no coefficient and no state, and a borrowed-plane shape that
  changes during validation is refused the same way. Retuning keeps the
  running filter history; only `reset` clears it. A call of at least two frames whose input
  and output peaks stay at or below `1e-9` resets the state, so silence never
  decays into subnormals. The portable kernel also ends every call by zeroing
  each channel's section memory that has fallen below `1e-30`, so a silent
  channel beside a playing one stops ringing before subnormals.
  `settle(levels)` puts every channel in the steady state for a constant
  input, so a consumer enters filtering without a step.
- `filter::{Coefficients, Type, Hertz, Errors}` re-export the `biquad` crate's
  RBJ cookbook designs as the one import path; the crate designs, `Biquad`
  executes.
- `filter::FilterError` says why a biquad refused: `Parameters` when `retune`
  gets a coefficient that is not finite in `f32` or a pole outside the unit
  circle, `Setup` when the platform refuses the filter in `new`, and `Shape`
  for every count mismatch (`channels × sections` overflowing in `new`, a
  section out of range in `retune`, planes that do not match or cover the
  range in `process`, a `levels` length other than the channel count in
  `settle`, other counts in `copy_state`).
- `interp::interpolate(method, window, positions, output)` reads a window at
  fractional positions with `interp::Interpolation` (linear, quadratic,
  Hermite, Watte). `Interpolation::padding()` names the frames a method reads
  before and after `⌊p⌋`. A `NaN` position, or one outside
  `before ≤ p < len − after`, returns `InterpError::OutOfWindow` and leaves
  the output untouched.
- `interp::RateRamp` is a read rate moving linearly from `from` to `to` over
  `frames` frames, then holding `to`. Offsets, the rest of a ramp and a block
  of positions come from the closed form, so a split block advances like one
  block and the ramp lands on `to` exactly.
- `interp::quadratic(taps, fraction)` evaluates the parabola through
  `[previous, current, next]` at `fraction` from the current tap toward the
  next, in `f64`, rounded once to `f32`, without adding the fraction to a
  window index. `interp::sinc_hann_weight(distance, cutoff, window_radius)` is
  the sinc `sin(π·d·cutoff)/(π·d)` (`cutoff` at `d = 0`) times the Hann window
  `(1 + cos(π·d/window_radius))/2`; callers supply finite distances inside the
  radius and a cutoff in `(0, 1]`.
- `downmix(interleaved, channels, mono)` averages each whole interleaved
  frame into one mono sample and returns the frames written: the whole
  frames both slices hold. One channel copies, two run the pair kernel
  `(l + r) · 0.5`, and more sum the frame in channel order and multiply by
  `1/N`; every path writes the bits of that scalar formula.
- `sum_squares(samples)` reduces a slice to `Σx²`; an empty slice is `+0.0`,
  and the result stays within `N·ε·Σx²` of the `f64` sum.
- The element-wise kernels `ramp`, `div`, `scale_in_place`, `affine`, `sub`,
  `scale_add`, `mul_add`, `add` and `multiply_in_place` compose vector fades
  and gains. A kernel over one slice covers it whole; one over several runs
  over their common prefix and leaves every sample past it untouched; each
  returns the length it wrote. `ramp(output, start, step)` writes
  `start + i·step`, rounded once while `i` stays below 2²⁴. `div` and
  `scale_in_place` are correctly rounded IEEE `x / d` and `x · g`, and
  `multiply_in_place(samples, gains)` is the correctly rounded `x · g` without
  FMA. `sub` (`x −= y`) and `add` (`acc += x`) are correctly rounded.
  `mul_add` (`acc += x·y`) rounds once; `affine` (`x·scale + offset`) and
  `scale_add` (`acc += x·gain`) stay within 1 ulp of the exact value, also on
  a cancelling triple where a separately rounded product loses the whole
  result. None sanitizes: signed zeros, infinities and `NaN` carry through,
  with unspecified `NaN` payloads. None allocates.
- [`crossfade_linear(outgoing, samples, channels, first, frames)`](https://github.com/zvuk/kithara/blob/1758e36117213e1c988247ed334704e3dcb1087d/crates/kithara-dsp/src/vector.rs)
  blends interleaved PCM and returns the common prefix in whole frames;
  incomplete frames and every later sample stay untouched. For frame `k`,
  `g = (first + k) / frames`: the integer position is formed before conversion
  to `f32`, followed by division, one subtraction for `1 - g`, and the precise
  fused blend `outgoing.mul_add(1 - g, incoming * g)`. Identical sample bits
  select the incoming sample unchanged, including identical NaN payloads and
  signed zeros. Where the weighted terms are finite, unequal samples stay
  within one ulp of the larger weighted term. The gain is not clamped and
  division by zero follows IEEE.
  It does not sanitize or allocate. Audio and Warp retain their join counters
  and pass their own numerator offsets. These are paired-sample blends;
  curve-oriented fade gains have a different endpoint contract.
- `fade::gains(curve, positions, outgoing, incoming)` writes the outgoing and
  incoming gains of `curve` at each progress, as
  `FadeCurve::compute_gains_0_to_1` defines them, over the common prefix of
  the three slices, and returns its length. Progress at or below `10⁻⁵` gives
  exactly `(1, 0)`, at or above `0.99999` exactly `(0, 1)`. Between them the
  equal-power curves stay within 2 ulp of their `f64` values at the same
  `f32` angle `π/2·u`, `SquareRoot` and `Linear` within 1 ulp.
  `fade::gains_at(curve, position)` returns one pair, bit-identical to
  `gains`. Neither allocates.
- `spectrum::FftLen` is a length `f·2ⁿ` with `f ∈ {1, 3, 5, 15}` and
  `n ≥ 4`. `FftLen::new` is `const` and refuses any other length with
  `SpectrumError::Length`; `bins()` is `N/2 + 1`.
- `spectrum::Fft::new(len)` plans the transform and a symmetric Hann table
  (denominator `N − 1`), `SpectrumError::Setup` when the backend cannot build
  the transform. `spectrum(pools)` builds a `Spectrum` — `bins()`
  real and imaginary parts and the frame buffer the transform works in —
  whose sample planes come from the caller's `kithara-bufpool` region,
  `PoolError` when they do not fit; off Apple it also allocates realfft's
  complex output and scratch.
  `forward(frame, spectrum)` windows the frame, zero-pads one shorter
  than `N` and writes bins `0..=N/2` unscaled on every backend; the DC and
  Nyquist bins have an imaginary part of exactly `0.0`. A frame longer than
  `N`, or a `Spectrum` of another length, is `SpectrumError::Shape`. `Fft`
  is `Send + Sync`: one transform serves concurrent calls, each with its own
  `Spectrum`.
- `spectrum::prediction_difference(bins, history)` returns the complex
  spectral difference `Σ |X − X̂|` over the common prefix of the planes.
  `X̂ = X₁²·conj(X₂) / (|X₁|·|X₂|)` turns the previous bin once more by the
  phase step between the two bins before it. `bins` is `[re, im]`. The
  caller owns `history`, `[previous_re, previous_im, earlier_re, earlier_im]`,
  zeroed for a new sequence; each call shifts the current and previous bins
  into it bit for bit.
  - A silent earlier bin, including one whose square rounds to zero, counts
    as phase zero. A silent previous bin predicts zero.
  - Empty input returns `+0.0`, and plane tails stay untouched.
  - The result is accurate for non-zero magnitudes in `2e-18..=9.2e18`.
    Above that, `(|X| + |X₁|)²` overflows. Below it, a bin within `2.6e-23`
    of its prediction squares to zero and counts as no difference.
  - Nothing clamps or sanitizes the input. A non-finite current bin makes
    that call's result non-finite and enters the history unchanged.
  - Tests hold the result to the `f64` phase law within
    `1e-5·Σ(|X| + |X₁|) + f32::MIN_POSITIVE` per frame.
  - Lanes accumulate separately, so the sum is not the serial `f32` sum.
  - It does not allocate.
- `spectrum::Autocorrelation::new(len, pools)` takes its zero padding
  (`2N − 1` samples) once from the caller's region, `PoolError` when it does
  not fit. `process(frame, output)` writes lags `0..N` of the first `N`
  samples of the frame, zero-extended, each divided by its `N − lag`
  products (the unbiased estimate), as many as `output` holds.
- The FFT, the spectral difference and the autocorrelation compile only with the
  `spectrum` feature, off by default. Decode, effects, host, play, signal,
  resampler and warp depend on the crate and run no analysis, so they build
  no FFT. `FftLen` and `SpectrumError` are always available:
  `kithara-waveform` names the length in parameters it serves without its
  analyzer. `kithara-beat` and `kithara-waveform` turn the feature on with
  their `dsp`.
- `delay::DelayLine` is planar frame history with one write cursor shared by
  every channel; it is not behind the `spectrum` feature.
  `new(channels, capacity, pools)` takes `channels × capacity` samples once
  from the caller's `kithara-bufpool` region, `PoolError` when the product
  overflows or does not fit; a fresh line holds silence, also on storage a
  dropped line gave back. `tap(frames)` makes a `delay::Tap` of
  `1..=capacity` frames, whole or fractional, and refuses anything else,
  `NaN` and infinities included, with `DelayError::OutOfRange`. Reads come
  before the write of the same frames: `read(channel, tap, output)` fills
  `output` from the frame written `d` frames before the next write, a whole
  tap as a plain copy and a fractional one as the chord
  `newer + fraction · (older − newer)`, one `f32` fused multiply-add on the
  rounded difference. An `output` longer than `Tap::whole`, or a channel out
  of range, is `DelayError::Shape`; a tap made by a longer line that reaches
  past this one is `OutOfRange`; `output` stays untouched on either. A
  feedback loop therefore runs in spans no longer than its delay.
  `write(planes, range)` appends `range` of every plane as the newest frames
  and keeps the last `capacity` frames of a longer range; a plane count other
  than the channel count, or a plane that does not cover `range`, is `Shape`
  and writes nothing. Draining is a write of silent planes, and `reset`
  returns every frame to silence and the cursor to its first slot. `read`,
  `write` and `reset` do not allocate.
- Nothing panics, and only `filter::Biquad::new`, `spectrum::Fft::new` and,
  off Apple, `Fft::spectrum` allocate; `Fft::spectrum` takes its sample
  planes, `spectrum::Autocorrelation::new` its padding and
  `delay::DelayLine::new` its frame history from the caller's region. The crate is `#![forbid(unsafe_code)]`
  and denies `clippy::indexing_slicing`, `clippy::arithmetic_side_effects`
  and `clippy::panic`.

## Backends

Backends are private modules chosen by `cfg`; callers never name one.

| Channels | macOS, iOS | everything else | wasm32 |
| --- | --- | --- | --- |
| 1 | `copy_from_slice` | `copy_from_slice` | `copy_from_slice` |
| 2 | vDSP `ztoc`/`ctoz` through `kithara-apple`, which holds the `unsafe` of every vDSP call | `fearless_simd` at the best level the CPU reports | `fearless_simd`, `+simd128` fixed at compile time |
| 3+ | scalar strided copy, four frames per iteration | same | same |
| `sanitize` | `fearless_simd` | `fearless_simd` | `fearless_simd` |
| biquad cascade | vDSP `biquadm` through `kithara-apple` | `fearless_simd` direct form I, channels across lanes | same |
| interpolation | vDSP `vlint`/`vqint` (linear, quadratic); scalar kernel (Hermite, Watte) | scalar kernel | scalar kernel |
| peak (silence rule) | vDSP `maxmgv` | `fearless_simd` | `fearless_simd` |
| real FFT | vDSP `DFT_zrop` through `kithara-apple`, the frame split into even and odd samples in 64-byte-aligned pool planes | `realfft` even-length transform planned with `rustfft` | same |
| window | vDSP `vmul` | `fearless_simd` | same |
| complex spectral difference | `fearless_simd`, one kernel on every target, no transcendental | same | same |
| autocorrelation | vDSP `conv` | `fearless_simd` dot product per lag | same |
| sum of squares | vDSP `svesq` | `fearless_simd` | same |
| downmix | 2 channels: vDSP `vasm`; 1: copy; 3+: scalar sum × `1/N` | 2 channels: `fearless_simd`; 1 and 3+ as on Apple | same |
| `ramp`, `div`, `scale_in_place`, `mul_add` | `fearless_simd`, one kernel on every target; `scale_in_place` multiplies a single sample in scalar | same | same |
| `crossfade_linear` | `fearless_simd`, including NEON on Apple silicon; one precise-FMA blend with bit-equality selection | same | same |
| `affine`, `sub`, `scale_add`, `add`, `multiply_in_place` | vDSP `vsmsa`, `vsub`, `vsma`, `vadd`, `vmul` through `kithara-apple`; `multiply_in_place` with a one-element side multiplies in scalar | `fearless_simd` | same |
| fade gains | `fearless_simd`; the equal-power angle rounds to `f32`, `cos` and `sin` run as `f64` polynomials on `[0, π/4]` (above it on `π/2 − x`) and round once | same | same |
| delay line | no backend: `copy_from_slice` for writes and whole taps, a scalar `f32::mul_add` chord per frame for a fractional tap | same | same |

The identity-preserving crossfade uses the common SIMD implementation on Apple
too: no single vDSP operation combines its integer-derived gains, precise FMA
order and bit-equality selection. A corrective second pass would duplicate the
blend path; this backend choice makes no Accelerate performance claim.

On x86 the SIMD level is detected once per process; elsewhere it is fixed at
compile time. The crate's unit tests run every pair backend (portable at the
native level, portable at `Level::fallback()`, Accelerate on Apple) against a
scalar oracle for every size and offset, specials included.

**Why the strided copy moves four frames per iteration:** a loop that moves
one sample per iteration runs at half speed whenever it straddles a 4096-byte
page, and `opt-level = "z"` neither unrolls nor aligns it. Four samples per
iteration amortize that fetch and roughly halve the cost on every target.

**Why not BLAS for 3+ channels:** Accelerate's `cblas_scopy` with a stride of 2
or more quiets a signaling NaN (sets bit 22), so it is not a bit-exact copy.
At stride 1, and in vDSP `ztoc`/`ctoz`, bits are preserved. The strided path
stays a plain scalar copy on every target.

**Why the designs come from `biquad` but the execution does not:** measured
as the minimum of 3000 runs at `opt-level = "z"` on aarch64, vDSP `biquadm`
runs 4–10× faster than the crate's direct form, and the portable cascade is
faster from two channels on (stereo 4.0 against 6.0 ns per sample) because it
puts channels across SIMD lanes; in mono it is 25 % slower. x86 AVX2 was not
measured.

**Why the interpolation kernel is scalar:** the taps of each position are a
gather, and moving them lane by lane into vectors costs more than the formula
saves. The kernel evaluates in `f64` and rounds to `f32` once: evaluated in
`f32`, Hermite on a window whose neighbours change sign overshot the peak by
more than 4 ulp.

**Why `FftLen` is vDSP's length set on every target:** `vDSP_DFT_zrop` runs
only `f·2ⁿ`. A length only the portable path accepted would build and pass
on Linux and fail at construction on Apple, so both backends take the same
set. Every such length is even, so the portable path always takes realfft's
even-length transform.

**Why the portable FFT is planned through `rustfft::FftPlanner`:**
`RealFftPlanner` hands out `std::sync::Arc`, which the arch check
`platform_layer_hygiene` denies outside `kithara-platform`. A
`RealToComplexEven` built from an `FftPlanner` is held by value.

**Why the spectrum's sample planes come from the caller's region:** analysis
runs inside the caller's `kithara-bufpool` budget, and the
`perf.prefer-primitive-pool` rule steers `f32` scratch into the pool. The
pool holds no `Complex<f32>`, so off Apple realfft's complex output and
scratch are allocated with the `Spectrum`, once per spectrum. vDSP's
real DFT also refuses planes off a 64-byte boundary (`RealDft::ALIGN` in
`kithara-apple`), so on Apple the pool planes carry slack, vDSP works in
their aligned windows, and the bins are then copied into the `Spectrum`:
the result is a function of the frame alone, wherever the planes sit.

**Why the delay line holds pooled storage and no `Clone`:** the
`perf.prefer-primitive-pool` rule rejects primitive `Vec` storage in a product
crate, so the history is a `SampleBuffer` taken from the caller's region, the
same way `Autocorrelation::new` takes its padding, and `kithara-bufpool` is a
regular dependency of the crate rather than part of `spectrum`. A pooled
buffer has no region to clone from, so the line is not `Clone`. The
fractional chord is computed in place rather than through
`interp::interpolate`, because that reads one contiguous window and a ring
span can wrap partway through.

**Why the Apple FFT is vDSP:** on an Apple M3 Pro at `opt-level = "z"` the
`kernels` bench measures `Fft::forward` at 1.31/2.91/4.00 µs for
1024/3072/4096 points, against 1.89/5.54/7.23 µs for the same windowed frame
through realfft.

**Why the spectral difference predicts by rotation, not by phase:** the
phase-law prediction took `atan2` of two bins and the `sin`/`cos` of the
extrapolated phase for every bin. The rotation form gets the same unit step
from `X₁·conj(X₂)` with multiplies, two divisions and square roots, so it
vectorizes. Every intermediate stays quadratic in the magnitudes, which is
what bounds the documented domain. Without `atan2`, a signed zero after
digital silence cannot flip the prediction either. On an Apple M3 Pro the
`kithara-beat` `spectral` bench measures one analysis frame of 1024 samples
at 6.9 µs, against 14.2 µs through the phase law; at 1537 samples it is
8.8 µs against 21.8 µs.

**Why the spectral difference runs one portable kernel on Apple too:** vDSP
`zvabs` rounds its last elements by output address, so the same bins in
another pool buffer gave other bits, and the SDK promises placement
independence for no vDSP routine. The `fearless_simd` kernel has it by
construction and gives the same bits on every target, so a frame's novelty
depends on its bins alone.

**Why a downmix above two channels stays scalar:** a vector sum adds the
channels in another order and moves the low bits. Offline analysis gains
nothing there, and the scalar formula keeps the output bit-identical to the
code it replaced.

### wasm `+simd128` minimum browsers

Safari / iOS 16.4, Chrome 91, Firefox 89. `.cargo/config.toml` sets
`+simd128` for every wasm32 build; the `kithara-ffi` web build passes
`--enable-simd` to `wasm-opt`.

## Integration

`kithara-signal` interleaves and deinterleaves its buffers through the layout
functions; its pooled planar buffer goes through the channel-major ones, so no
channel count allocates. `kithara-decode` sanitizes resampled planes.

`kithara-resampler`'s Glide backend filters through `filter::Biquad`,
interpolates through `interp::interpolate` and places its positions with
`interp::RateRamp`.

`kithara-beat`'s spectral detector reads its novelty from `spectrum::Fft`
and `prediction_difference`, with a pooled four-plane history, and its tempo
period from
`spectrum::Autocorrelation`. `kithara-waveform` sums band energy with
`sum_squares` over the bins of an `Fft`; it, `kithara-analysis`'s producer
and its beat analyzer downmix through `downmix`.

`kithara-render` mixes through the element-wise kernels: a track fade places
its curve positions with `div` and `affine`, takes its gains from
`fade::gains` and mixes with `mul_add` and `add`; a deck's output gain scales
with `scale_in_place` once settled and `multiply_in_place` while it moves; the
track gate, a track's fading tail read and a lane's jump fade scale with
`multiply_in_place`, and a slot's tail sums with `add`. `kithara-host`'s
master node scales the mix by its ducking gain with `multiply_in_place`.
`kithara-warp`'s downsampling source sampler weighs its taps with
`interp::sinc_hann_weight` at cutoff `1/speed`. Nothing on main uses
`delay::DelayLine` yet.

## Facade over firewheel

`kithara_dsp::fade::FadeCurve` and `kithara_dsp::param::*` (`SmoothedParam`,
`SmootherConfig`, `SmoothingFilter`, `SmoothingFilterCoeff`, `Mix`, `MixDSP`
and their constants) re-export firewheel's types as the one import path. The
arch check `firewheel_dsp_facade` denies importing these modules from firewheel
directly; node, event and buffer APIs stay direct firewheel imports. A
re-export can later become a local type of the same name without touching
consumers.

Crossfade gains in `kithara-host` (`crossfader_gain`) and `kithara-render`
(`CrossfadeSettings::gains`, re-exported by `kithara-play`) speak `FadeCurve`
through `fade::gains_at`, so the host crossfader and the play crossfade share
one kernel with the curves of firewheel's `compute_gains_0_to_1`, including
its exact 0/1 ends at or below `1e-5` and at or above `0.99999`.

## `no_panic` spike (outcome)

`#[no_panic]` on the portable kernels was evaluated and **rejected**: the
attribute moves the kernel body into a closure that does not inherit the
`fearless_simd` target-feature context, so on x86_64 the AVX2 arm stops
inlining its intrinsics. The panic guarantee is carried by the restriction
lints above instead.

## Build notes

- `[profile.dev.package.kithara-dsp] opt-level = 2`: the kernels sit on
  `kithara-decode`'s dev path, and opt-0 `fearless_simd` turns every lane op
  into a call.
- `fearless_simd` is in hakari `final-excludes` so the dev-only
  `force_support_fallback` feature does not leak into release builds.
