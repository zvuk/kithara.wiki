# kithara-signal

Documentation reviewed from [source revision `19ca073f2`](https://github.com/zvuk/kithara/tree/19ca073f23c8e40afd04d1b40c1899821afc7661/crates/kithara-signal). This records the documented contract at that revision; it is not a new runtime validation. [API and usage](https://github.com/zvuk/kithara/blob/19ca073f23c8e40afd04d1b40c1899821afc7661/crates/kithara-signal/README.md) · [All crates](Crates).

## Ownership

This crate is the canonical decoded-audio signal data plane. It owns
`AudioSpec`, `AudioChunkInfo`, `AudioChunk`, `FrameCount`, `SampleCount`, sample
sanitation, and pure frame/sample/duration conversion.

`AudioChunk` owns a `kithara-bufpool::SampleBuffer`; `kithara-bufpool` remains
the owner of allocation budgets, pool-region mechanics, recycling, and
`SampleBuffer`. `kithara-stream` remains the owner of encoded/container media
facts and transport positions.

## Dependency Boundary

The crate may depend downward on `kithara-platform` primitives and
`kithara-bufpool`. It must not depend on decode, stream, network, assets,
workers, schedulers, Warp, stretch, playback, Host, analyzer code, or backend
features.

Decoder, playback, Warp, and analyzer crates consume these values without
creating aliases or duplicate decoded-signal types.

`segment_index`, `variant_index`, and `render_revision` are opaque provenance
values supplied by producers; this crate stores but does not interpret them or
own decoder, protocol, or Warp policy. Keeping the revision with the samples
preserves causality through buffered signal processing.

## Stable Value Shapes

`AudioSpec`, `AudioChunkInfo`, and `AudioChunk` intentionally remain directly
constructible named-field values. Existing workspace crates build fixtures and
read hot-path fields through struct literals and direct access; this mechanical
extraction preserves that stable value contract instead of introducing a
parallel builder migration.

## Runtime Contract

Construction and resize may reserve storage only through the caller-injected
`PoolRegion<S>` where `S: HasPool<f32>`; borrowed views and layout conversions do not allocate. These
types do not start work or own mutable runtime coordination. Moving them into
this crate must preserve buffer lifetime, timeline fields, ordering, and
failure behavior exactly.

## Source-span stepping

[`SourceSpan::source_steps()`](https://github.com/zvuk/kithara/tree/289ecaa619db1f5e97b989c1a3f43f0c24857231/crates/kithara-signal/src/source_span)
prepares one `SourceSteps` cursor per span, or `None` when that cursor is not
representable. The cursor is a fixed-size `Copy` value. `next_step()` returns
the next output frame's exact source coordinate (`frame`, `fraction`,
`advance`) or `None` when that coordinate is not representable; a failed call
leaves the cursor in the same state as the checked scalar model.

`SourceSteps::fill(&mut [SourceStep]) -> usize` writes consecutive coordinates
and returns how many it wrote. It stops at the first unrepresentable step,
consumes that failed call exactly as `next_step()` does, and leaves the
unwritten suffix unchanged, so batch and scalar calls continue on one cursor
state. An empty slice writes nothing and does not advance the cursor.

Successful steps are bit-identical to exact reduced-rational evaluation for
rational and exponential-approach spans. The cursor allocates nothing and has
no fallback arithmetic. A transient correction is cached only under the exact
bit pattern of the transient it was computed from, while every frame still
evaluates the original `exp_m1` formula. Release builds compile this crate at
`opt-level = 3`, because a source coordinate advances once per rendered frame.
