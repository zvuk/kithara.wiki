# kithara-queue

Documentation reviewed from [source revision `19ca073f2`](https://github.com/zvuk/kithara/tree/19ca073f23c8e40afd04d1b40c1899821afc7661/crates/kithara-queue). This records the documented contract at that revision; it is not a new runtime validation. [API and usage](https://github.com/zvuk/kithara/blob/19ca073f23c8e40afd04d1b40c1899821afc7661/crates/kithara-queue/README.md) · [All crates](Crates).


## Ownership

- `Queue<S>` owns the player's item list. A caller-supplied `PlayerImpl<S>` may still be
  driven for `play` / `pause` / `seek`, but `replace_item`, `clear_item`,
  `reserve_slots`, `select_item*`, `remove_at`, `remove_all_items` are Queue-owned.
- `Tracks` is the sole owner of `Vec<TrackRecord>` (status, source, live load
  attempt), shared with `Loader` through `Arc<Tracks>`. Every status transition MUST
  go through `Tracks::set_status` (or the attempt ops) so the polled view and the
  `QueueEvent::TrackStatusChanged` stream cannot drift.
- `NavigationState` owns item identity; `PlayerImpl::current_index` is only an engine
  slot cursor and may be stale after EOF / drain.
- `Queue::new` calls `PlayerImpl::set_auto_advance_enabled(false)`: the queue is the
  sole auto-advance orchestrator.

## Receiver release and slot reuse

[Source contract](https://github.com/zvuk/kithara/tree/81832ea3159e3740986bd5a837ab81381d481e61/crates/kithara-queue).

Queue owns active and staged slot reservations. After an active occupant is
reaped, a staged `Leaving` receiver can remain the slot's only reservation.
Eviction selection prefers that reservation over taking an active receiver's
slot; it remains reserved until the receiver lets it go.

An accepted successor waits while a same-slot `Leaving` receiver still holds
or joins the deck and has not reported `Released`. A detached failed receiver
does not delay its successor. This orders cancellation cleanup before the
successor's command basis and prevents a late detach from invalidating it.

A paused seat exchanging the assigned `Role::Current` receiver retains its
receipt barrier even when that receiver is `Ended` or `Failed`; `Released`
does not retain the barrier. Sounding-track queries do not decide ownership.

## Construction and config

`Queue::new(QueueConfig<S>)`; `QueueConfig<S>` is a `bon` builder. Its required
`player` field is an explicitly constructed `PlayerImpl<S>`; Queue never constructs
a player, playback worker, or pool region. `S` must provide `HasPool<u8>` and
`HasPool<f32>` and be `Send + Sync + 'static`; the same schema parameter flows
through `Queue`, `QueueControl`, `Loader`, `TrackSource`, and `ResourceConfig`.

- `cancel`: `Some` threads the app master so the queue subtree cascades from one
  owner; `None` falls back to a fresh standalone root (test / library use only, never
  the production app path). `Queue::drop` cancels it. The caller owns the player's
  cancellation and worker lifetime separately.
- `store`: `None` builds an `AssetStore<S>` from the exact `PoolRegion<S>` returned
  by `PlayerImpl::pools()`. The store and playback allocations therefore remain
  under the same region-wide hard budget; the queue never extracts or constructs a
  standalone byte pool.
  `TrackSource::Uri` resources share it; a caller-supplied `ResourceConfig` keeps its
  own.
- Four tunables sit beside that wiring, three of which a configuration document may
  override; see "Configuration document entry point" below.
  - `max_concurrent_loads` (default 3) sizes the prefetch lane only.
  - `prefetch_duration` (default 3.5) is applied to the supplied player the queue
    drives, the same way `auto_advance_enabled` is.
  - `max_history_size` (default 100) caps `NavigationState`'s history.
    `QueueConfigPatch` does not declare it, so naming `queue.should_autoplay` is
    refused rather than parsed and dropped.
  - `should_autoplay` (default `true`) is consumed only by the
    `cfg(any(test, feature = "probe"))` harness. The production append / insert path
    never starts playback: the caller drives the first `select` / `play`, so order is
    deterministic and independent of which load finishes first.

## Configuration document entry point

`QueueConfig<S>` is the one configuration struct this crate has: the tunables and the
live handles live in it together. `QueueConfigPatch` is the second way in: a
configuration document types into it — `kithara-app`'s `queue:` section — and `apply`
writes only the fields the document names, leaving the rest of `QueueConfig`
standing. `kithara-app` carries the patch on `AppConfig` and `Deck::build` applies it
to the `QueueConfig` it builds — the only construction site a document reaches.
`kithara-ffi` builds two more (`native/inner.rs`, `web/worker.rs`); neither reads a
document. `Deserialize` only, never `Serialize`: a typed patch holds resolved secrets
in the clear.

`prefetch_duration` stays `f32` seconds rather than a `humantime`
duration convention: the value already reaches setter and read call sites across
`kithara-play` as a bare `f32`, and converting the type would only churn those for a
formatting preference.

`cancel`, `player`, and `store` are absent from the patch: they are live,
per-construction handles (a `CancelToken`, an already-built `PlayerImpl<S>`, an
`S`-typed `AssetStore`) that a configuration document has no way to name, the same
reasoning `kithara-hls::HlsConfig` and `kithara-file::FileConfig` apply to their own
wiring fields.

## Track sources

- `TrackSource::Uri`: the loader parses with `ResourceSrc::parse`, then
  `ResourceConfig::for_src(src).store(queue store)`.
  `TrackSource::Config(Box<ResourceConfig<S>>)` passes through untouched (DRM keys,
  headers, format hints preserved). Both then run `PlayerImpl::prepare_config`, which
  supplies the player's shared playback worker and its pools; a
  config with no bus gets the player bus `scoped_labeled` with the track id. An
  attempt requires `config.cancel()` to be `Some`; a missing per-track cancel fails
  the load with `QueueError::Resource`.
- `TrackSource` is `Clone`, so a `Consumed` / `Cancelled` / `Failed` track can be
  respawned without the caller rebuilding anything. `track_source(id)` resolves by
  identity, not by index.
- DRM stays in the caller; the crate is DRM-agnostic (see
  `kithara-app::sources::build_source` for building a keyed config).

## Event flow

The crate owns `QueueEvent`, `TrackStatus`, `AdvanceReason`, `QueueRepeatMode`, and the `ItemEvent` values translated by its engine-event bridge. They use the shared `kithara-events` bus; `TrackId` remains a bus identity owned there.

[PR #354](https://github.com/zvuk/kithara/pull/354) makes the player event carry
its item identity directly. The FFI bridge takes its current-item routing identity
from that event; queue selection notifications retain their own observer contract.

`Queue::subscribe` returns typed receivers on the shared `EventBus` for `QueueEvent` and the underlying player, audio, HLS, file, and downloader events.

- `CurrentTrackChanged { id: Option<TrackId> }` mirrors
  `PlayerEvent::CurrentItemChanged { item: Option<TrackId> }`, re-announced by `seek` after queue end.
- `CurrentTrackAdvance { id, reason }` is published wherever the queue itself commits
  a selection, carrying the `AdvanceReason`.
- `NextTrackReady { id, index }` fires when a load lands in a still-valid slot.
- `AudioEvent::UnderrunStarted` / `UnderrunEnded` translate to
  `ItemEvent::PlaybackStalled` / `PlaybackLikelyToKeepUp`.
- `player_rx` (`drain_player_events`, `engine_events.rs`) shares the root `EventBus`
  channel with every descendant scope, so under contention it can lag and lose
  `PlayerEvent::CurrentItemChanged` — edge-triggered and de-duplicated at the source
  (`ItemQueue::announce_current_item`), so a dropped copy never re-arrives on its own.
  On `TryRecvError::Lagged`, `drain_player_events` finishes draining, releases the
  receiver lock, then calls `handle_current_item_changed()` once to resync from
  `PlayerImpl::current_index()` directly — the same resync `seek` already performs
  after an indeterminate gap. The resync runs after the lock is released so its own
  publish cannot evict the next unread slot and re-trigger `Lagged` against itself.

## Status lifecycle and load lanes

`Pending` → `Loading` (lane permit won) → `Slow` (on `DownloaderEvent::LoadSlow`) →
`Loaded` (after `replace_item`) → `Consumed` (the engine took the resource).
`Failed(reason)` on error; `Cancelled` when a later `select` supersedes an in-flight
load. Selecting a `Consumed` / `Cancelled` / `Failed` track respawns a load in the
interactive lane.

Two isolated semaphores so a prefetch parked on a dead host cannot starve a selection:
**Prefetch** (append-time, `max_concurrent_loads` permits) and **Interactive**
(`select`, one permit). Max in-flight is `max_concurrent_loads + 1`.

- One live attempt per track (`AttemptGuard` in `TrackRecord`, under the single
  `Tracks` lock). Dropping the guard armed cancels the per-track `CancelToken`, so
  removing the record (`remove` / `clear`) or flipping the status to `Cancelled`
  aborts the load with no separate call. `finish_attempt` disarms — the token then
  belongs to the built `Resource`.
- Loader admission and resource creation observe the OR of the queue-owned loader
  token and the per-track token. Cancellation reaches the per-track subtree before
  attempt ownership is released.
- Tickets are generation-checked: a replaced ticket loses its claim (`mark_loading`
  returns `false`, the task releases its permit and returns `QueueError::Cancelled`).
- `select` on a track still waiting for a prefetch permit promotes it into the
  interactive lane; `promote_attempt` replaces a waiting (or cancelled but still
  unwinding) attempt, keeps one that already holds a permit, and declines a vacant
  slot because the completion path then owns what happens next.
- A cancelled attempt returns `QueueError::Cancelled` and leaves `TrackStatus` to the
  superseding path. Byte-level dedupe of same-URL downloads is the `AssetStore`'s job.

## Selection serialization

`Queue::select_with_reason` and the post-load apply in `watch_apply` mutate the same
selection state (`pending_select`, navigation cursor, current item, the `Cancelled`
supersede marker). The `select_apply` mutex serialises them, held only across each
side's **synchronous** critical section — never across `.await`; without it a
completion could observe "not cancelled", consume `pending_select`, then `select_item`
after a later `select` already committed.

Superseding a still-loading selection marks the prior pending track `Cancelled`
(`override_pending_select` / `cancel_stale_pending`) and evicts its player slot with
`clear_item`. The completion path reads that marker and skips its `select_item`; the
eviction closes the race where a fast loader planted the resource *before* the
override ran. Pinned by `tests/tests/kithara_queue/track_switch_race.rs`. Re-selecting
the already-playing track is a no-op apart from dropping stale pending state.

## Advance and auto-advance

`advance_to_next` resolves the next entry from a read-only navigation snapshot
(`next_selectable_entry` skips `Cancelled` records) and must not mutate
`NavigationState` before the player selection commits: a `Loaded` entry commits
synchronously inside `select`, a `Pending` / `Loading` / `Slow` / `Consumed` entry
commits later in the `watch_apply` completion, after the resource is planted and
`select_item_with_crossfade` succeeds. Moving navigation early lets repeated EOF /
handover notifications run ahead of the audible player and exhaust the queue.

After `QueueEnded`, `Queue::seek` re-parks navigation from
`NavigationState::last_selected_index` and re-announces `CurrentTrackChanged` before
seeking — not from `PlayerImpl::current_index`.

- `HandoverRequested` → `advance_loaded_successor`, which selects the successor only
  if it is already `Loaded`. The queue never consumes `PrefetchRequested` and never
  calls `arm_next` / `commit_next`. Gated on `item.track().id == current().id` for the
  same reason `ItemDidPlayToEnd` is gated on its role: the request names the track that
  is running out, the advance moves navigation at once, and the outgoing track keeps
  rendering with its own triggers armed — so its handover can still land after the queue
  has left it, and applied to the successor it skips that successor unheard.
- `ItemDidPlayToEnd`: `PlayerImpl::process_notifications` walks every active slot, and one
  slot holds more than one track, so the event names whichever track in the player's
  arena hit EOF — an orphaned slot decoding ahead, or the outgoing half of a crossfade,
  reaches its own end while the track being heard has minutes left. Advance
  (`advance_to_next(Crossfade, NaturalEof)`) only on `item: ItemRole::Leading`.
  That role is the player's own verdict (`kithara-play` owns it; see its wiki page),
  and it is the only trustworthy one. Identity comes from `item.track().id`, never from
  `src`: `src` is a rendered resource identifier, not a queue key — `file://` URLs arrive
  as bare paths, and a playlist repeating a track gives two entries the same one, so
  resolving by source picks a sibling.
- `ItemDidFail` records `TrackStatus::Failed` and publishes `TrackLoadFailed`
  with the same preserved fault text, formatted off-RT without replacing it
  with a generic engine-failure message. The event's track id must still name
  the current leading item; paused, stale, background, and already-consumed
  handover events cannot flag an entry or publish a queue failure. Source URLs
  do not identify an entry: repeated sources retain separate queue ids. The
  configured `ActionAtItemEnd` then advances, pauses, or keeps the selection;
  `auto_skipped` is true only for `Advance`. Load-time failures reach the queue
  through the loader, not this path.
  Contract source: [revision `39d93064ec16`](https://github.com/zvuk/kithara/tree/39d93064ec16ebb1a69e752e86f58f810cfd0bb1/crates/kithara-queue).
- Both handlers publish `QueueEnded` when `current()` is `None`: a stale EOF after
  queue end must not restart from the first track.
- `tick()` → `maybe_arm_crossfade`: `should_arm_crossfade` requires `crossfade > 0`,
  positive position and duration, remaining time inside the crossfade window, and no
  existing arm for this track. `crossfade_armed_for` is recorded only when the
  player's `current_index` actually moved; the later EOF for that track is then
  consumed (`consume_armed_advance`) instead of advancing twice. Cleared on
  `CurrentTrackChanged`.
- Pause gate: every automatic path no-ops only while `PlayerImpl::is_paused()`
  observes the explicit `Paused` phase. Effective rate and live output both become
  inactive at natural EOF without turning that EOF into a user pause. Explicit
  `select` / `advance_to_next` / `return_to_previous` / `play` are never gated.
- `CrossfadeStarted` is published only while the player's live playback snapshot
  reports an active predecessor. This is independent of the pause gate: a transport
  can retain playing intent after natural EOF, but completed audio cannot be the
  audible predecessor of a crossfade.

## Deck settings

The queue relays deck settings; it does not declare them. Each settings group
has one change operation that takes the owner's change value and returns the
owner's refusal unchanged, and one read that returns the owner's settings value.

- Track settings (`kithara-play`'s `TrackSettings`: speed plus the nested
  `kithara-warp` `WarpControls`): `QueueControl::configure_track(TrackSettingsChange)`
  sends `QueueCommand::ConfigureTrack(change, When::Next)` to every active track and
  makes it the default of every later one. The change is admitted against every
  receiver before any lane receives it, so a refused change sends no lane command.
  A controls change converts with `WarpControlsChange::...into()`. `step_pitch`
  moves the pitch by a `PitchStep` through the same broadcast.
- Deck mix settings (`kithara-render`'s `DeckMixSettings`):
  `QueueControl::mix(at, DeckMixSettingsChange)` sends
  `QueueCommand::Mix(change, at)`, which the queue forwards to the deck owner.
- Reads: `track_settings()` returns the accepted deck defaults, `warp_controls()`
  the controls the deck's fixed backend can play (`None` without keylock), and
  `mix_settings()` the mix applied by the deck's last receipt. `rate()` and
  `default_rate()` stay separate: they report the sounding track's speed.

A new field of `WarpControls` or `DeckMixSettings` therefore needs no queue
command, method or getter. EQ and FX commands are not relays: the queue checks
band and layout for EQ, and `QueueCommand::Fx` already carries the owner's
change.

## Position, playback view, and play()

- `cached_position` is refreshed each `tick`; a `0.0` sample is dropped when the
  previous position was above 0.5 s (transient blip on pause/resume). `pause()`
  freezes it, `CurrentItemChanged` resets it to `Unknown`, a landed seek writes
  `landed_at`. `position_seconds()` reads this cache, not the engine.
- `playback_view()` is one coherent read: duration `0.0` collapses to `None`,
  `buffered = max(frontier, cached)`, `position` replaced by the cached value. The
  union is deliberate — the cached span is what a host progress bar means by
  "available without more network", and the decoded frontier stays a floor because a
  window behind the playhead deadlocks the host into buffering.
- No queue-level seek watchdog: the audio pipeline's `#[hang_watchdog]` already panics
  with context on a stalled seek.
- `play()` starts the engine, then under `select_apply` reads back from the player
  which slot was consumed (`item_has_resource`) rather than inferring it from a
  beforehand status snapshot — a load can complete inside the engine-start window.
  Slot filled by a `Loaded` track → mark `Consumed` (a stale `Loaded` over an emptied
  slot makes every later select fail with `PlayError::ItemConsumed`). Slot still empty
  with the track `Pending` / `Loading` / `Slow` → record a pending select and promote
  the load, so `watch_apply` applies the intent when the resource lands; without this
  the (normal) case where `play()` wins the race stays silent forever.

## Removal, ids, and navigation

- `remove(id)` on the current track switches to the next entry — or the previous one
  at the tail — with `Transition::None` and `AdvanceReason::RemovedCurrent`; with
  nothing left it pauses the player. Dropping the record aborts its load.
- `clear()` drops all records (aborting loads), calls `remove_all_items()`, then
  publishes `TrackRemoved` per id.
- `TrackId::allocate()` is a process-wide monotonic counter. `append_with_id` /
  `insert_with_id` accept a caller-owned id, which MUST come from `TrackId::allocate`
  so it stays in that address space (FFI reserves the id at item construction and
  surfaces it as `audioId`).
- `NavigationState` is pure logic; the caller owns locking. History is deduped against
  its tail and capped at the `history_limit` it is constructed with
  (`QueueConfig::max_history_size`). `next()`: unselected → `0`; `RepeatMode::One` →
  current; `All` wraps to `0`; `Off` returns `None` and clears the current index at the
  end. `prev()` returns `None` at index 0 or before the first selection. `finish()`
  pushes the current index into history and clears it, keeping `last_selected_index()`.
  `shuffle_enabled` is stored and reported but not consulted by `next()` / `prev()`.

