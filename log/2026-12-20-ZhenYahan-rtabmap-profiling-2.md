# 2026-12-20 · rtabmap-profiling · repository migration

operator: ZhenYahan · agent: Codex

## Done

Moved the [earlier handoff](https://github.com/ZhenYahan/robonix/tree/ebf90600f17cb37ff418815f79fc7d2ff6dbe8c6) into this fork of the mapping service. The [nine runs](../doc/runs.csv) and [27 checkpoints](../doc/checkpoints.csv) come from the original offline experiment. No new replay was performed.

## Decisions

- Keep the official [main snapshot](https://github.com/syswonder/service-map-rbnx/tree/3855a1e0051d15d933de20b857dc98492551f6fe) separate from the profiler.
- Base `lab-sync` on [the profiling branch](https://github.com/LegendTql/service-map-rbnx/tree/8029df1957a5b168c951c4e1352ebd72faff61a2). The [only change since the experiment](https://github.com/LegendTql/service-map-rbnx/compare/9f7bd69da3a5be6df4bef3662a66754d2a5648ed...8029df1957a5b168c951c4e1352ebd72faff61a2) documents scan settings for real-time replay.

## Open problems

All nine tests passed in the original Linux container. On Windows, seven passed and two encountered errors because the process measurements depend on Linux `/proc` and `os.sysconf`. The profiler and tests remain unchanged.

## Next

The [tested Robonix manifest](https://github.com/syswonder/robonix/blob/223675d9a5000e70debae4f2512404cec5c9c442/examples/webots/robonix_manifest.yaml) selects the official mapping repository. Test this fork in a separate deployment, check the cached revision and confirm that RTAB-Map is active. A successful camera task alone does not establish this.
