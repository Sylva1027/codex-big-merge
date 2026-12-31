# codex-big-merge

[简体中文](README.zh-CN.md) · [Download ZIP](https://github.com/Sylva1027/codex-big-merge/releases/latest/download/codex-big-merge.zip)

**Let AI work in parallel. Save CI capacity and spend less time in the queue.**

Several Codex sessions write code at the same time. One session checks that the changes work together before merging the pull requests.

Waiting for a macOS CI runner? If each merge triggers one macOS build and your repo allows 5 PRs to land in a single merge, the number of post-merge builds in the queue drops **from 5 to 1**. Required checks on each PR still run.

## Install

Paste this into Codex.

```text
Install skills/codex-big-merge from https://github.com/Sylva1027/codex-big-merge for all my projects.
```

## Three ways to use it

**1. Leave a handoff.** Add this to each development session’s task.

```text
Use $codex-big-merge to open a PR. Say what you tested and what to check
once the changes are combined. Send me the link without merging.
```

**2. Try the changes locally.** Already have PRs? Start here. Replace the PR numbers and branch name with yours.

```text
Use $codex-big-merge to try #12 and #15 together on main locally.
Test them and tell me what breaks. Don’t change anything on GitHub.
```

**3. Merge when ready.** Send this to one session only.

```text
Use $codex-big-merge to merge #12 and #15 into main once the features
work together and all required checks and reviews pass.
Verify the result and send me the links.
```

[Experiments and design decisions](docs/experiments.md) · [MIT License](LICENSE)
