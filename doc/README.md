# Map service lab notes

[Current status](../STATUS.md) · [Session logs](../log/)

| Question                        | Where to look                                                       |
| ------------------------------- | ------------------------------------------------------------------- |
| What worked in Webots?          | [Simulation and camera checks](overview.md)                         |
| What did the nine runs measure? | [Results and reproduction steps](sop/rtabmap.md)                    |
| Can I check the numbers?        | [Per-run measurements](runs.csv) and [checkpoints](checkpoints.csv) |
| How do we hand off work?        | [Cowork workflow](sop/handoff.md)                                   |

The [profiler guide](../docs/rtabmap-profiling.md) explains the measurements. The [source](../scripts/profile_rtabmap.py) and [tests](../tests/test_profile_rtabmap.py) are part of this branch. The lab notes live in `doc/` alongside the project's existing `docs/` directory.
