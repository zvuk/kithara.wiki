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

## Tempo intent ownership

[Source contract](https://github.com/zvuk/kithara/tree/c128bbf6edacc84ea35ed26763e3b7637d887363/crates/kithara-link).

Common tempo intent goes to [Host admission](kithara-host#shared-tempo-admission-and-publication).
Link contributes its participant count, readiness and minimum frame, including
its lead as a lower bound. Host chooses the shared earliest frame; Link does
not park a late tempo command and resubmit it at a locally chosen frame.
A linked participant retains its native child identity and publication guard
until the decision is adopted or aborted, and forwards real terminal outcomes.

Local grid, mode and session-axis corrections remain Link-owned and use Play's
existing command pass. They are distinct from choosing a common tempo frame;
the tempo migration does not make every alignment or start-correction state
obsolete.
