# 2026-12-20 · rtabmap-profiling

operator: ZhenYahan · agent: Codex

Retrospective handoff from the December 19 experiments. No workstream claim was published.

## Notes

- The first Robonix build could not find OpenSSL through pkg-config. After the build dependencies were available, `rbnx --version` returned `0.1.0` and `rbnx path root` resolved to the checkout.
- The Webots build stopped when the download mirror failed DNS resolution. We supplied the official R2025a package locally. The camera task succeeded despite a separate Scene startup timeout.
- We checked the mapping image for `rtabmap-reprocess` and ran `python3 tests/test_profile_rtabmap.py -v` inside the image. The pilot processed all 445 frames. We excluded the pilot from the comparison.
- With no working-memory limit, the last 200 iterations averaged 83.83 ms. A limit of 150 nodes reduced peak RSS by 7.77% but raised the final-window mean to 160.30 ms. We kept the baseline unchanged.

## Done

- Verified the [Webots camera task](../doc/overview.md). Scene timed out separately.
- Ran all nine profiling tests successfully. Checked the recording with SQLite and counted 445 nodes.
- Completed nine offline runs with 4,005 iterations. [Results and commands](../doc/sop/rtabmap.md) link to the per-run and checkpoint data.

## Decisions

We kept Scene unchanged and stopped the simulator before profiling. We used a public recording because no team recording was available. The thresholds of 150 and 300 nodes were exploratory choices.

## Open problems

The profiling branch provides instrumentation. The team's intended fix and performance target remain unconfirmed.

## Next

Which commit or configuration should we compare against the baseline? Should we prioritize iteration time, process memory or real-time frame coverage? If frame coverage matters, schedule a separate isolated ROS replay.
