# Webots smoke test

The Ubuntu 22.04.5 VM ran Webots R2025a with TIAGo Lite in `office.wbt`. The VM had four vCPUs and 8 GiB of RAM. The [tested Robonix revision](https://github.com/syswonder/robonix/commit/223675d9a5000e70debae4f2512404cec5c9c442) differs from the base of this notes branch.

## Observations

- The simulator connected to the controllers. Odometry, laser scans and RGB images were available.
- In `rbnx chat`, the operator asked the robot to stay still and describe two visible objects. The task tree recorded `tiago_camera.camera_snapshot` and ended with `done`. The reply identified a plant and a dark window frame, consistent with the simulator view.
- Scene timed out during startup. We left it unchanged. The camera check did not validate Scene or autonomous navigation.

## Local setup

The image build failed to resolve the Webots download mirror. We downloaded the R2025a amd64 package from the official release and used a local Dockerfile with a COPY step. The local Compose file, launch script and installer remain in the VM.

The [mapping experiment](sop/rtabmap.md) used a separate recording and repository. Its results do not measure live performance in the office world.
