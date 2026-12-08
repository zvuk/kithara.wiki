# kithara-link

[Source contract](https://github.com/zvuk/kithara/tree/18d72ca10973d076552777adb84f8c9519b07d62/crates/kithara-link). [All crates](Crates).

## Session-time dropout recovery

Link owns the decision that a synced track follows session time.
`Linked::keep_clock` reconciles SYNC state with `TrackClock::Session` or
`TrackClock::Media` through the [Play track's clock command](kithara-play#dropout-clock-ownership).
It remembers a clock only after Play accepts the command; a full outbox leaves
the same reconciliation pending for the next control pass. A factory-synced
track therefore receives session time on its first accepted pass.

When PCM recovers from an underrun, `Linked::settle` does not send `Jump` or
`Align` to re-enter the host phase. The [RT recovery contract](kithara-render#dropout-clock)
discards the missed session-time span before sound resumes. This keeps phase
restoration in the recovering block rather than delaying it by control lead.
Ordinary drift correction and a seek waiting for its grid retain their own
protocols; recovered PCM is not a second alignment path.
