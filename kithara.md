# kithara

Documentation reviewed from [source revision `19ca073f2`](https://github.com/zvuk/kithara/tree/19ca073f23c8e40afd04d1b40c1899821afc7661/crates/kithara). This records the documented contract at that revision; it is not a new runtime validation. [API and usage](https://github.com/zvuk/kithara/blob/19ca073f23c8e40afd04d1b40c1899821afc7661/crates/kithara/README.md) · [All crates](Crates).

Cross-crate architecture contract for the Kithara audio engine: layering, end-to-end data flow, and the contracts that no
single crate owns. Repo-wide rules and coordination shapes live in [`AGENTS.md`](https://github.com/zvuk/kithara/blob/19ca073f23c8e40afd04d1b40c1899821afc7661/AGENTS.md); the test / flash model
lives in [`TESTING.md`](https://github.com/zvuk/kithara/blob/19ca073f23c8e40afd04d1b40c1899821afc7661/TESTING.md); the facade crate's own surface lives in [`ARCHITECTURE.md`](https://github.com/zvuk/kithara/blob/19ca073f23c8e40afd04d1b40c1899821afc7661/crates/kithara/ARCHITECTURE.md).

Kithara fetches media (local file or HLS), demuxes and decodes it, runs a real-time audio pipeline (resample, mix,
crossfade, time-stretch, waveform/beat analysis), and plays out through a platform device or a queue/FFI/app surface.

## Crate map and dependency direction

Dependencies point toward base capabilities. The [crate index](Crates) links each owner; Cargo manifests define the current dependency graph.

The main ownership boundaries are source transport (`kithara-stream`, protocol peers, network and assets), decoded source lifecycle (`kithara-audio` and `kithara-decode`), signal values (`kithara-signal`), temporal processing (`kithara-warp` and `kithara-stretch`), the producer-side render stage (`kithara-render`), deck playback (`kithara-play`), session and output graph (`kithara-host`), queue orchestration, and app/FFI surfaces. Analysis owns artifacts, while the application owns their persistence.

## End-to-end data flow

Pull-driven: each layer pulls from the one below; backpressure and wakeups propagate the same way.

1. **Source / stream.** A `Peer` (file or HLS) is registered with the global `Downloader` — the single HTTP pool; the
  `Peer` is the per-track API. Bytes land in `kithara-storage` resources (mmap or in-memory) via `kithara-assets`, the
  single source of truth for byte availability. `kithara-stream` bridges async fetch to a synchronous `io::Read`.
1. **Decode.** `kithara-decode` composes a `Demuxer` + `FrameCodec` into `ComposedDecoder`, selected at runtime by
  `DecoderFactory`, producing PCM frames and handling gapless priming/trim and seek pre-roll. Backends are feature-gated
  (symphonia / apple / android / webcodecs).
1. **Decoded source.** `kithara-audio` owns decoder lifecycle, decoder-side sample-rate conversion, readiness,
  seek/recreate state, and the worker-neutral prepared producer seam. It does not register playback nodes or apply
  playback effects.
1. **Source analysis.** `kithara-analysis` runs progressive waveform/beat passes over an `AudioReader` or decoded
  `AudioObserver` chunks. It owns analysis state and pure artifact bytes; `kithara-app` owns `AssetStore` cache I/O and
  policy.
1. **Render stage.** `kithara-render`'s `WarpSource` steps one track's decoded source through its synchronous
  `kithara-warp::WarpRenderer` and effect chain, owns their reset and terminal drain, and applies the speed, keylock and
  backend commands of the track's render lane on frames of its own output. It depends on the engine layer and on
  nothing in the player.
1. **Play / queue.** `kithara-play` owns the Player/deck, `PlayWorker` scheduler, per-track `DecoderNode`, final output
  admission, the track configuration that supplies each track's effect chain, engine-load measurement, transport and
  crossfade; `kithara-host` owns session hosting. `PlayWorker` composes the resident identity `Warp<S>` and builds each
  track's render stage over its renderer and effects whenever it opens a lane; the `DecoderNode` steps that stage, and
  the player sends its speed to the render lane of every track its processor holds.
  `kithara-queue` stacks Players with auto-advance and a pause gate. R7 keeps `WarpMap` / `SyncGroup` actuation and
  presentation acknowledgement outside the production path.
1. **Surfaces.** `kithara-ffi` exposes the `AudioPlayer` facade across the FFI / wasm boundary (worker-vs-main-thread
  ownership protocol); `kithara-app` is the desktop app (iced + `kithara-ui`) and adds the track-analysis cache.

### How HLS and file differ

Both implement the same `Peer` / `Source` contract, so everything above `kithara-stream` is protocol-agnostic. The
differences are localized:

- **File** (`kithara-file`) is largely fully-buffered: a single resource, an EOF readiness-probe, local/remote source
  orchestration. Once fetched the byte space is stable.
- **HLS** (`kithara-hls`) is segmented and adaptive: playlist cache, per-segment `AssetResource`s, AES-128-CBC decryption
  (`kithara-drm`), ABR variant switching (`kithara-abr`), decoder-probe rebuilds on variant/format change, and a two-mode
  `wait_range` (budget-bounded) seek/EOF contract with event-driven read/worker wake.

A fully-buffered file source can let the flash clock run ahead; an HLS source is real-I/O-paced. This asymmetry propagates
through the whole stack: the same timer behaves differently depending on which `Peer` paces it (see
[`TESTING.md`](https://github.com/zvuk/kithara/blob/19ca073f23c8e40afd04d1b40c1899821afc7661/TESTING.md)).

## Cross-crate contracts

Seams that no single crate owns, and that agents most often get wrong.

- **Cancel-token hierarchy.** Cancellation is a tree of `Arc<Node>` in `kithara-platform` (`src/common/cancel/`).
  `CancelToken` is a handle; `child()` derives a descendant, `cancel()` cancels its own subtree.
  `CancelScope::new(Option<CancelToken>)` is the canonical seam: `Some` derives a child, `None` mints a standalone root.
  Masters are minted only at owner sites; hard-coded `CancelToken::root()` / `never()` are denied outside the
  `cancel_root_sites` allowlist in `.config/arch/thresholds.toml` (`kithara-app/src/main.rs`,
  `kithara-ffi/src/native/inner.rs`, `kithara-ffi/src/core/item.rs`, `CancelScope`, plus the sentinel sites
  `kithara-stream/src/dl/batch.rs` and `kithara-hls/src/peer.rs`). Enforced by `just lint arch`; policy detail in
  [`docs/guides/cancel-policy.md`](https://github.com/zvuk/kithara/blob/19ca073f23c8e40afd04d1b40c1899821afc7661/docs/guides/cancel-policy.md) and
  [`kithara-play/crate contracts`](kithara-play).
- **Coordinate / state spaces.** Position lives in several spaces — byte offsets, committed layout, virtual-reader,
  decode-frame index, playback time/samples — and values must cross an **explicit translation boundary**, never be copied
  raw. Seek and variant-switch are where these spaces collide: `kithara-hls` translates byte ranges across variant
  boundaries, `kithara-decode` translates seek targets into pre-roll/trim, `kithara-audio` owns the seek-epoch and
  playhead. Mixing spaces silently is the root of most seek/recreate bugs.
- **Shared media types.** `AudioCodec`, `ContainerFormat`, and `MediaInfo` are owned by `kithara-stream` and must not be
  duplicated. Decode, encode, and the protocol peers all speak these types so the pipeline stays generic.
- **Unified transport (Downloader / Peer).** One global `Downloader` HTTP pool; each track is a `Peer: Abr` registered
  into it. `Peer::poll_next(cx)` returns `Poll<Option<Vec<FetchCmd>>>` — self-contained commands carrying their own
  writer / completion closures and cancel token. `kithara-assets` enforces a **single-producer / consumer-demand**
  contract on top: byte availability has exactly one writer.
- **EventBus scoping.** `kithara-events` provides the unified event types and a hierarchical `EventBus` with `BusScope`,
  feature-gated per domain (`abr`, `app`, `asset`, `audio`, `decoder`, `downloader`, `drm`, `file`, `hls`, `player`,
  `queue`; `hls` implies `abr`). Events flow up as a side channel parallel to the data path and never sit in the audio
  path; the facade and surfaces subscribe by scope rather than polling internals.
- **Flash virtual-clock determinism.** `kithara-platform`'s `flash` feature swaps real clock/runtime primitives for a
  quiescence-driven virtual clock so timing-sensitive behavior (seek settle, ABR switch, underrun, preload gating) is
  deterministic and fast — and so lost wakeups and scheduler-blind primitives become hard failures instead of rare
  flakes. Every async primitive that can cross the real↔sim boundary needs a sim-participating wrapper; production async
  helpers with virtual sleeps carry `#[kithara::flash]`. The model itself is owned by [`TESTING.md`](https://github.com/zvuk/kithara/blob/19ca073f23c8e40afd04d1b40c1899821afc7661/TESTING.md).

## Where to look

**Rules & process:** [`AGENTS.md`](https://github.com/zvuk/kithara/blob/19ca073f23c8e40afd04d1b40c1899821afc7661/AGENTS.md) · [`docs/workflows/rust-ai.md`](https://github.com/zvuk/kithara/blob/19ca073f23c8e40afd04d1b40c1899821afc7661/docs/workflows/rust-ai.md) ·
[`TESTING.md`](https://github.com/zvuk/kithara/blob/19ca073f23c8e40afd04d1b40c1899821afc7661/TESTING.md).

**Per-crate detail:** the [crate index](Crates) links each owning page; the
facade's own surface (features, key types, re-export map) lives in [`ARCHITECTURE.md`](https://github.com/zvuk/kithara/blob/19ca073f23c8e40afd04d1b40c1899821afc7661/crates/kithara/ARCHITECTURE.md). Routing for
contracts whose owner is not obvious from the crate name:

- flash/quiescence engine, real-I/O pacing, cancel Node tree, sync/thread/time backends → `kithara-platform`
- byte-availability SSoT, Pending/Ready gate, consumer-demand single-producer, index persistence (pins/LRU) →
  `kithara-assets`
- blocking coordination, Mmap-vs-Mem, chunked atomic claim → `kithara-storage`
- decoder lifecycle/SRC, source readiness, prepared producer seam, seek-epoch and format-change/recreate state machines
  → `kithara-audio`
- progressive waveform/beat scheduling, analysis snapshots, producer ingest, and pure artifact/composite bytes
  → `kithara-analysis`; `AssetStore` cache I/O and policy → `kithara-app`
- `WarpMap` / `SyncGroup` contracts, the resident identity `Warp<S>`, and synchronous `WarpRenderer` time-stretch
  → `kithara-warp`; backend engines → `kithara-stretch`
- Warp/effect stage before final output admission, render-lane commands applied on output frames → `kithara-render`
- gapless priming/trim, seek pre-roll, recreate/no-fallback strategy, read-ahead strand → `kithara-decode`
- two-mode `wait_range`, variant switch + decoder-probe rebuild, init-segment routing, format-change byte ranges →
  `kithara-hls`
- Player/deck, playback worker/scheduler/node/final output, per-track effect configuration, engine load, atomic engine
  start, announce contract,
  RT-audio rtsan rules → `kithara-play`; session hosting and output graph → `kithara-host`; select serialization race → `kithara-queue`
- worker-vs-main-thread ownership, cfg-gating boundary, wasm postbuild → `kithara-ffi`; analysis codec version →
  `kithara-analysis`, cache identity and policy → `kithara-app`

## Test facade boundary

The facade's `test` feature admits its test and fixture exports and forwards the capability to the test runtime and macro compiler. Engine module selection remains independent. Production instrumentation annotations stay available for real operations without that test opt-in; they are not moved into dev dependencies. The [facade manifest](https://github.com/zvuk/kithara/blob/main/crates/kithara/Cargo.toml) defines feature forwarding, while the [test runtime](kithara-test-utils#test-runtime-admission) and [macro compiler](kithara-test-macros#test-compiler-admission) own the two sides of the boundary.
