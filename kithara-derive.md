# kithara-derive

Documentation reviewed from [PR #529](https://github.com/zvuk/kithara/pull/529), [source revision `998331d4`](https://github.com/gerasim13/kithara/tree/998331d418396deaf46374653d4b14cc7469d53b/crates/kithara-derive). This records the documented contract at that revision; it is not a runtime or product validation. [API and usage](https://github.com/gerasim13/kithara/blob/998331d418396deaf46374653d4b14cc7469d53b/crates/kithara-config/README.md) · [All crates](Crates).

## Ownership

This crate owns generated configuration declarations, owner bindings, and the
shape of a configuration document. Runtime ownership stays with
`kithara-config` and each domain owner. `#[derive(Patch)]` is the
only way a `<X>Patch` type enters the workspace: a hand-written patch struct or
a hand-written merge is a defect, not a style choice.

The crate owns no runtime state and depends on nothing but `syn`, `quote`, and
`proc-macro2`. Patch and Ranged expansions name `::serde` and `::core`; Event and EventSet
expansions name `::kithara_events` and `::core`. Consumers carry the direct
dependency required by their derives.

## What The Derive Emits

From a configuration struct, taking every field not carrying `#[patch(skip)]`,
the derive emits two items in the same module:

- the patch struct, named after the configuration with a `Patch` suffix,
  carrying the configuration's own visibility, deriving `Clone`, `Debug`,
  `Default` and `Deserialize`, and attributed `#[serde(default,
  deny_unknown_fields)]` and `#[non_exhaustive]`;
- an inherent `apply` on the configuration itself, taking that patch by value
  and repeating the configuration's own generics and where-clause;
- for a configuration that declares `#[patch(fallible)]`, a third item: the
  patch error, named with a `PatchError` suffix, carrying one variant per way
  the merge can be refused.

The patch carries no generic parameters of its own. That is the whole reason the
derive exists: `struct-patch`, the crate this replaced, copies a struct's
generics onto the patch it generates, so a patch of a generic configuration
whose generic-carrying fields are skipped has a type parameter no field uses and
does not compile. Every configuration in this workspace is generic over its
pools, its stream, or its resampler backend, and none of those is a document
key.

## Options Inside `#[config]`

A configuration that derives `kithara_config::Config` keeps every facet in one
`#[config(...)]` attribute, so `Patch` also reads the `patch(...)` group of the
type's and of each field's `#[config(...)]`. An item spells its patch options
once: a native `#[patch]` beside a `patch(...)` group is refused, because two
lists of the same options could disagree.

## Retained Field Defaults

`Config` keeps snapshot roles, accessors, construction, debugging, and live
updates in one field declaration. `fields(...)` on a struct and `config(...)`
on an individual field use the same grammar. The struct supplies defaults;
a field overrides only the facet it names, and an explicit option group
replaces that whole inherited group. An explicit builder or wrapper replaces
inherited construction settings. Duplicate declarations at one scope are
refused.

`value` clones a field into an observation snapshot; `nested` snapshots it
through its own `Config` implementation. Neither operation transfers canonical
ownership to the snapshot. `get(ref)` borrows the original retained field,
`get(copy)` returns it through `Copy`, and `get(skip)` disables an inherited
accessor. Snapshot exclusion, builder exclusion, patch exclusion, and debug
exclusion are independent policies.

The same defaults can carry `builder(...)`, `patch(...)`, `debug(skip)`, and
`update`; `update(false)` excludes a field from inherited typed updates.
`fields(patch(skip))` excludes document keys by default, and an explicit field
patch group replaces that exclusion. `Patch` supports these patch defaults
without requiring the `Config` derive or its feature.

Owner accessors delegate to the retained configuration. Typed mutations and
validated builders use the configuration's declared validation boundary;
accessor generation does not add mutable getters that bypass it.

## Field Mapping

- A field of type `T` becomes `Option<T>`; the merge writes it when the document
  named it.
- A field already of type `Option<T>` stays `Option<T>`, so a document names the
  value bare. An absent key is the only way to leave the caller's value
  standing: a patch cannot clear a field back to `None`.
- A key a document names must carry a value. `null` is refused for every key,
  required or optional, rather than read as "leave it alone" or as "clear it":
  the only way to keep a value is to leave the key out.
- `#[patch(nested)]` makes the patch field `<T>Patch` and the merge recurse.
  Nesting is declared, not inferred, so a document's shape is readable from the
  configuration alone.
- `#[patch(wire = <type>, from = <path>)]` gives the key a type of its own. Use
  it when the field holds something a document cannot spell — a live handle, or
  an enum one of whose variants carries one. The key parses as the wire type and
  the merge writes `#from(value)`, so the choice a document may make is a type
  in its own right and the variants it may not name are refused by name rather
  than dropped in silence. Both halves are required; `wire` and `nested` are
  mutually exclusive, because a replaced type has no nested patch to recurse
  into.
- `doc` and `cfg` attributes carry over to the patch field, and a `cfg` also
  gates the merge statement, so a feature-gated field stays gated on both sides.

## Merges That Can Refuse

Most configurations accept any combination of their own field types, and their
`apply` returns nothing. A configuration whose invariants span its fields
declares that its merge can refuse, and `apply` returns `Result<(),
<X>PatchError>` instead:

- `#[patch(validate = <path>, error = <type>)]` on the struct names a
  `fn(Self) -> Result<Self, E>` — the one gate every route into the type holds,
  the fallible constructor included. The merge builds a whole candidate beside
  the caller's value, puts it through that gate, and commits only a judged one,
  so a refused document leaves the caller holding exactly what it had. The
  refusal reaches the patch error as `Invalid`. The `apply_update` that
  `#[config(update)]` generates stages each runtime update through the same
  gate and returns its error directly, so an update is committed whole or not
  at all.
- `#[patch(nested, fallible)]` on a field says the nested configuration judges
  itself. Its refusal reaches the parent under a variant named after the field,
  and the error `Display`s as `"<key>: <what the child said>"`, so a nested
  refusal reads as the path a document would have to fix. Every fallible child
  is judged before any key is written, so here too a refused document commits
  nothing.

The signature is the struct's declaration, never a consequence of the fields the
current features leave standing. `cfg` is resolved before a derive runs, so a
gated fallible field is invisible here; inferring fallibility from what is left
would move `apply`'s signature from build to build. A struct therefore carries
`#[patch(fallible)]` itself, and a field marked `fallible` without it is
refused. When the features gate every fallible key out, the patch error is
still emitted, uninhabited — the callers do not change shape.

## Security Contract

A generated patch is `Deserialize` and never `Serialize`. By the time a document
is typed its `$ENV` references are resolved, so the patch holds secrets in the
clear; serializing one would write them out. The derive emits no `Serialize`,
and adding one to a configuration must not add one to its patch.

## Bounded Scalars

`#[derive(Ranged)]` declares a newtype that cannot hold a value outside its
range, so a bound crosses a crate boundary as a type rather than as loose
constants a caller must remember to clamp against. It is the only way a
bounded newtype enters the workspace: a hand-written `MIN`/`MAX` pair with a
`contains` check or a clamping constructor is a defect, and `derivable_ranged`
says so. `checked` and the generated `Deserialize` refuse; `clamp` is the
explicit exception a knob opts into, and it maps `NaN` to `DEFAULT` rather
than propagating it through every later comparison. `Serialize` is never
emitted. The generated code names `::core` and `::serde` only, so a crate that
declares a `Ranged` type must carry `serde`. Standard derives stay at the site.

## Events And Consumer Sets

[PR #354](https://github.com/zvuk/kithara/pull/354) adds `Event` and `EventSet`.
`Event` emits the marker implementation for a concrete struct or enum and refuses
unions, generics, lifetimes, and const parameters. Bounds remain the event trait's
contract, checked when the generated implementation is compiled.

`EventSet` accepts a nonempty concrete enum with exactly one unnamed event field
per variant. It emits the member conversions and one receiver per event type.
Do not combine it with `derive_more::From`, which would duplicate those impls.
Variant declaration order is receive priority. Async receive skips closed members
and returns Closed only when all are closed; nonblocking receive returns lag
immediately, keeps scanning empty/closed members, and reports Empty while any
member remains open. Publication dispatches the wrapped event with its original
metadata. Generated paths require a direct `kithara-events` dependency.
