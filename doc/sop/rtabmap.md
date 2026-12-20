# RTAB-Map offline comparison

Does limiting working memory reduce iteration time as a map grows? On this recording, both limits increased the time. With no node limit, mean `total` grew from 31.25 ms at node 100 to 43.25 ms at 250 and 83.83 ms at 445.

| MemoryThr (nodes) | Final window total (ms) | Peak RSS (MiB) | Wall time (s) | Loop retrieval (ms) |
| ----------------- | ----------------------: | -------------: | ------------: | ------------------: |
| 0 (A)             |            83.83 ± 2.71 |         441.67 |         41.02 |                2.29 |
| 150 (B)           |           160.30 ± 9.11 |         407.33 |         59.47 |               54.48 |
| 300 (C)           |            98.87 ± 2.99 |         440.00 |         43.65 |                9.25 |

Each row averages three runs. The ± value is the sample standard deviation across runs. The final window covers iterations 246–445. Peak RSS and wall time cover the full run. A1 peak and wall time came from the terminal record. The other eight came from captured logs.

B cut peak RSS by 7.77% at a 91.21% increase in final-window time. Loop retrieval showed the largest increase. Stage timers can overlap. These data do not establish the cause or measure accuracy, grid updates or publication.

## Reproduce a single run

Use the [profiling branch at the tested revision](https://github.com/LegendTql/service-map-rbnx/tree/9f7bd69da3a5be6df4bef3662a66754d2a5648ed) and [map1_1Hz.db from the multi-session example](https://github.com/introlab/rtabmap/wiki/Multi-session). Verify the extracted file against SHA-256 `410ef627c5f697dfd99c70a1715cec283347298ef8c92e73e87433eea4f0490d`.

Run this on Linux from a checkout of this mapping repository with the recording under `~/lab/input` and a local mapping image. The original image digest was not captured. Record the current image ID for future comparisons. The profiler on `lab-sync` matches the tested revision. For an exact source checkout, use a new directory and check out the recorded commit.

```bash
git clone --branch lab-sync https://github.com/ZhenYahan/service-map-rbnx.git map-reproduction
cd map-reproduction
git switch --detach 9f7bd69da3a5be6df4bef3662a66754d2a5648ed
```

Check the revision and run the baseline once. For the other groups, change `threshold` to 150 or 300.

```bash
git rev-parse HEAD
docker image inspect robonix-mapping:latest --format '{{.Id}}'
mkdir -p "$HOME/lab/runs"
out=$(mktemp -d "$HOME/lab/runs/replay.XXXXXX")
threshold=0
docker run --rm --network none --cpuset-cpus 0,1 \
  --user "$(id -u):$(id -g)" -e HOME=/tmp \
  -v "$PWD:/work:ro" -v "$HOME/lab/input:/input:ro" -v "$out:/runs" \
  -w /work --entrypoint bash robonix-mapping:latest \
  -c 'source /opt/ros/humble/setup.bash &&
      cp /input/map1_1Hz.db /tmp/input.db &&
      python3 scripts/profile_rtabmap.py /tmp/input.db /runs/result --offline \
        -p "Rtabmap/MemoryThr=$1" -p Rtabmap/TimeThr=0' bash "$threshold"
cat "$out/result/summary.md"
```

Expect 445 iterations. Use fresh output directories for A1, B1, C1, B2, C2, A2, C3, A3 and B3. Exclude the pilot. Compare the [run table](../runs.csv) with the [checkpoint table](../checkpoints.csv). The original per-iteration CSVs and logs are archived locally.
