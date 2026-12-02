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
