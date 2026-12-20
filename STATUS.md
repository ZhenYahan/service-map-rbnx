# Map service lab status

stale-after: 7d

[Experiment index](doc/README.md) · [Session notes](log/)

The [Webots camera check](doc/overview.md) passed. Scene startup timed out and remains outside the current experiment.

## rtabmap-profiling

owner: (free)

state: Nine offline runs completed at [9f7bd69](https://github.com/ZhenYahan/service-map-rbnx/tree/9f7bd69da3a5be6df4bef3662a66754d2a5648ed). Both memory limits increased late-stage latency. The code and notes now share this fork.

next: Verify which mapping checkout Robonix loads in a separate Webots deployment. Record its origin, revision and active mapping algorithm. Confirm the intended fix and acceptance metric before the next comparison.

blocked: The intended optimization and acceptance metric are unconfirmed. The existing Webots run used the official mapping source.

last log: [2026-12-20 repository migration](log/2026-12-20-ZhenYahan-rtabmap-profiling-2.md)
