# Features

Droid Forge's feature set is one pipeline: an issue enters through the webhook or the dashboard, a Droid fix session turns it into a pushed branch and a pull request, a second Droid session reviews that PR, and the dashboard tracks every run. Workspaces and restart recovery keep the pipeline running on one machine. Each page below covers one stage and names the code that implements it.

- [Issue to PR](features--issue-to-pr): the flagship workflow, from a labeled GitHub issue to a same-repo pull request and a completion comment.
- [PR review](features--pr-review): the read-only Droid review session, its verdict contract, review posting with the COMMENT fallback, and optional auto-merge.
- [Workspace management](features--workspace-management): per-task and per-review git clones under `WORKSPACE_ROOT`, authenticated remotes, setup commands, and reuse on restart.
- [Restart recovery](features--restart-recovery): how the service resumes or fails interrupted Droid sessions after a restart.
- [Dashboard](features--dashboard): the operator UI, its JSON endpoints, per-repo model and setup settings, and the assignment and follow-up controls.
