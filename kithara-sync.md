# kithara-sync

Pure source-grid geometry, phase matching and tempo trajectories. Link owns
command delivery and correction renewal; Warp owns rendering and native
stretch-engine admission.

Meter owns integer bar membership. It compares modular residues instead of
subtracting ordinals, so model derivation and grid validation agree across the
entire signed 64-bit beat/origin range without saturation or overflow.

## Sounding correction

A drift correction MUST retain the sounding velocity and its exact media
advance for the first output frame. A tempo command follows the Host tempo
approach and retains an existing phase nudge within the configured epsilon
in the renderer's speed representation. A larger commanded mismatch starts
at the reference speed; it MUST remain visible to native admission as a
speed discontinuity.

The remaining law MUST start at the media position actually reached after
that first frame and at the next absolute Host frame. Future Host commands
MUST NOT move. A one-frame correction MUST publish a bounded correcting
endpoint so repeated renewal can still reduce phase error. These corrections
MUST preserve forward playback; explicit seek placement remains a separate
operation.

Retaining the actual origin prevents an epsilon-sized phase correction from
restarting keylock synthesis and cancelling against its retained output.
The nominal bounded drift matching and fast commanded tempo response stay
unchanged.

## Plan horizon and renewal

A speed plan is bounded by a horizon, so the cost of planning one speed
command depends on the configured horizon rather than on the track length.
`sync` owns the geometry: a plan holds source-grid laws through the first
law boundary at or past the horizon beyond the later of its phase
correction's end and its landing, and without either, beyond its own start.
The law starting at that boundary is included, so the last held law is not a
one-frame bridge into it. A correction that needs more output frames than the
horizon is kept whole, plus one horizon past its end, so a renewal can never
start while the phase is still open. A plan reports its reach: the output
frame where its last planned law starts, or that it follows the source grid
to the grid's end.

Link owns the horizon itself and the renewal. `LinkConfig::horizon` is the
configured value, positive, defaulting to 4 s; Link converts it to Host
frames at the Host sample rate. The horizon is exactly that value and does
not depend on the pass lead, because a lead-dependent horizon would change
the curve from pass to pass and a prepared speed would never compare equal to
a recomputed one.

A synchronized, sounding deck renews its plan while the earliest frame it can
still command lies inside the current plan, and no later than half a horizon
before that plan ends. The earliest commandable frame is the current pass
plus the delivery lead, falling back to the deck's own delivery when the
pass has no lead. When the deck is in phase, the renewal continues the same
law: it starts at the planned position of the current plan and adds no phase
correction. A renewal refused because the lane is full is retried on a later
pass, while the current plan still covers the earliest commandable frame; a
plan that reaches the grid's end is never renewed.

The renewal reuses the existing drift realignment path and is not a second
planner and not a drift detector: it is a planned continuation. The reason
for the bound is planning cost. The cost of a plan is in building it, not in
evaluating it, so truncating a full plan in Link would not save anything.
Bounding it in the geometry does, and it keeps the number of laws a function
of source beats and Host changes within the horizon instead of the length of
the track. The trade is one cheap command per half horizon on a steady deck
instead of one costly command whenever the tempo changes.
