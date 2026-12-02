# kithara-pack

Contract recorded from [source revision f6d2634f](https://github.com/zvuk/kithara/tree/f6d2634f141d0251799b08947dc6a0bb49be8a6a/crates/kithara-pack). This page describes that source contract; it does not add runtime or player acceptance. [API and usage](https://github.com/zvuk/kithara/blob/f6d2634f141d0251799b08947dc6a0bb49be8a6a/crates/kithara-pack/README.md) · [All crates](Crates).

## Ownership

The crate owns deterministic resource-archive framing and complete-transfer verification. Applications supply membership, trusted identity, limits and payload admission. Scheduling, transport, cache/leases and UI source resolution retain their existing owners; the codec imports none of their runtime or audio semantics.

## Supported profile

The wire format is uncompressed POSIX USTAR with regular UTF-8-named files and exactly two zero end blocks. Names are canonical relative paths of at most 255 bytes. Empty files are valid. Absolute/dot/parent/empty path components, backslashes, drive names, control characters, duplicate paths, links, devices and extension/sparse records are rejected. Header checksums, zero padding, complete lengths and the absence of trailing bytes are enforced.

The writer fixes mode, ownership and timestamp; ordered names and payload bytes determine its output. It accepts exactly the declared input length, latches errors and refuses successful completion after a failure. The CLI uses this writer, selects explicit files under a root and refuses to overwrite an existing output. No filesystem extraction is performed.

## Reader lifecycle and identity

`Decoder::new(PackPin, Limits)` receives the trusted decoded length and SHA-256 before consuming bytes. It refuses pins outside the framing/payload budget. Count, per-entry length and aggregate payload limits are checked before entry staging; received bytes cannot exceed the pin.

`next` emits staged `Entry` metadata or borrowed payload slices with file-relative offsets. A valid header alone does not admit a resource. A failed operation permanently invalidates the decoder. Only `finish` verifies end framing, exact length and SHA-256 and produces an immutable `Directory` bound to that pin. The directory's ranges identify payload bytes only, excluding headers, padding and neighbors. Applications perform their additional typed validation before publication.

A hash pin authenticates bytes against a trusted expected value; it does not make an untrusted release pointer authoritative. Origin, credentials and deployment trust are host concerns. Dropping the decoder cancels its unpublished owned metadata; no retry or fallback is selected by this layer.

## Memory and browser boundary

The parser retains one fixed header, hash/counters and a bounded name/range index, and borrows payload chunks. It does not collect a whole file or archive. Final cache, typed/decoded resources and their budgets are separate from parser state.

The `web` feature exports the same Rust decoder through wasm-bindgen. Host numeric bounds are validated before integer conversion. Digest and chunk lengths are checked on typed-array references before marshalling; one reusable 64 KiB scratch buffer bounds incoming copies. Callback exceptions close the reader, and hosts free the wrapper on every path. Successful completion remains mandatory before staged resources become visible.

## Entry points

Native and WASM Rust callers can depend directly on `kithara-pack`. The facade exposes the same API as `kithara::pack` behind `pack`, disabled by default and included in `all`. The optional `cli` feature enables the `kithara-pack` binary target at `bin/pack.rs`; it remains part of the reusable crate.
