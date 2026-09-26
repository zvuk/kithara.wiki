# kithara-ui-lottie

Contract reviewed from [PR #445](https://github.com/zvuk/kithara/pull/445), [source revision `e07c17b42`](https://github.com/zvuk/kithara/tree/e07c17b42/crates/kithara-ui-lottie). This records that branch contract, not merged release status or new runtime validation. [API and usage](https://github.com/zvuk/kithara/blob/e07c17b42/crates/kithara-ui-lottie/README.md) · [All crates](Crates).

## Ownership

This crate owns the Lottie artwork kithara-ui ships, read once per process, and
the emitter that draws one frame of a Lottie composition into the
[kithara-ui-draw](kithara-ui-draw) list.

## Contract

- A frame is drawn whole or refused whole. An artwork that asks for something
  the draw list has no word for — a trim, a mask, a matte, a ramped stroke — is
  refused by name through `LottieError` and leaves the list untouched. A partly
  drawn frame would show a picture no designer authored.
- Compositions are read by velato; this crate owns only the walk from a velato
  composition to draw commands.
