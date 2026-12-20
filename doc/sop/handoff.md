# Shared branch workflow

Use the fork's `lab-sync` branch for handoffs. Keep `main` aligned with syswonder and `feat/rtabmap-profiling` aligned with LegendTql. [Cowork rules](https://github.com/LegendTql/cowork/blob/71000dad4bd1984787c00a58bfe0ba1cf803f534/README.md) describe how to claim and release work.

1. Start from a clean checkout. Pull the shared branch with `git pull --rebase`. Read [STATUS.md](../../STATUS.md) and the latest relevant [logs](../../log/).
1. Confirm the operator and workstream. For an available item, set its owner, tool and start date. Publish the claim before parallel work. If someone else claimed it first, coordinate with them.
1. Create one dated Markdown log per session. Append findings, failed attempts and evidence. Keep reusable procedures here in `doc/sop/`.
1. Update your status and link the new log. Record the next check and blockers. Release the item if available for handoff. Review the staged diff, sync and push to the fork with approval.

Never publish credentials, raw chat transcripts, private machine details, database files or container images. A local edit reaches collaborators only after a push.

The protocol in `AGENTS.md`, the agent pointer and the log template come from [LegendTql/cowork](https://github.com/LegendTql/cowork/tree/71000dad4bd1984787c00a58bfe0ba1cf803f534/kit) under the [MIT license](../cowork-LICENSE.txt).
