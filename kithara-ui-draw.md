# kithara-ui-draw

Contract reviewed from [PR #445](https://github.com/zvuk/kithara/pull/445), [source revision `e07c17b42`](https://github.com/zvuk/kithara/tree/e07c17b42/crates/kithara-ui-draw). This records that branch contract, not merged release status or new runtime validation. [API and usage](https://github.com/zvuk/kithara/blob/e07c17b42/crates/kithara-ui-draw/README.md) · [All crates](Crates).

## Ownership

This crate owns the toolkit-neutral picture: points and affine transforms, and a
draw list of fills, strokes, glyph runs, and images that any backend replays.
It owns the list's pooled buffers and their byte budget, the capabilities a
backend declares, where ink lands after a transform, and reading an SVG into an
outline. Glyph runs come from [kithara-ui-shaping](kithara-ui-shaping); iced
conversions sit behind the `iced` feature.

## Boundaries

- The rasterisers themselves live in [kithara-ui](kithara-ui) `backends/`,
  because each one is tied to a host's toolkit and version pins.
- `DrawBuffers` is owned by whoever holds it across frames. In kithara-ui that
  is the host, through `UiConfig`; see that page for why a per-compile pool is
  wrong.
