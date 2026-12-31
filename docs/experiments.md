# Experiments and design decisions

[Back to README](../README.md) · [简体中文](experiments.zh-CN.md)

## Why we removed 98% of the package

We started with six Python scripts to claim a batch, track progress and manage the release sequence. GitHub already tracked branches and checks. With just one person or session responsible for merging, how much work did those scripts save?

- **We made the tools optional.** In 13 integrations, we saw no commands reading the tool index or running the batch script. All 9 integrations using the original workflow ran both the claim and batch commands.
- **We gave ordinary Codex the same work.** Both sides got the same PRs, commits, starting point and author notes. Ordinary Codex finished sooner in all 9 pairs with the same number of CI jobs. Median savings per pair were 48 seconds and 13,494 uncached input tokens. The 8 pairs with complete records on both sides gave a 46.5-second difference. These comparisons reused four sets of inputs.
- **We tried fewer instructions.** Prescribing how to pick test cases gave no consistent gain. We kept a simple question about what could go wrong for a user. Later we tried adding one sentence asking for a summary of local verification. Both versions captured it in 4/4 reruns, so we kept the shorter one.

The tested package shrank from 12 files (75,690 bytes) to 2 (1,241 bytes), a **98.4% reduction in installed size**. For the public release we changed the name, description and interface text and kept the tested instructions. We measured time and CI use separately.

## What helped in real pull requests?

We set up small tasks in two private GitHub repositories. The JavaScript project allowed separate merges. In the Python project, two developers changed the same line and had to ship together. The tasks were synthetic. The commits, PRs, GitHub Actions runs and merges were real.

We ran a four-way ablation, switching the skill on or off at two points, development and integration. After each delivery we deliberately introduced eight faults, one at a time. **The more faults the submitted tests caught, the better those tests protected the feature.**

### Does a handoff help when starting from scratch?

Each group ran once per project, with two developers and eight possible faults per run. The first score counts what the developers’ tests caught. The second includes tests added during integration. Time runs from the first developer starting until the merge and all required post-merge checks finish.

| Group | Development | Integration | Faults caught, before → after integration | Median time | CI jobs |
|---|---|---|---:|---:|---:|
| A | Ordinary | Ordinary | 5 → 8 / 16 | 252 s | 6 |
| B | Skill | Ordinary | 10 → 12 / 16 | 290 s | 6 |
| I | Ordinary | Skill | 9 → 9 / 16 | 271 s | 6 |
| C | Skill | Skill | 8 → 13 / 16 | 270 s | 6 |

B caught four more faults than A at delivery and took longer. C caught one more than B. **We’d start with the handoff and let ordinary Codex merge if that’s all you need.** With only two runs per group, there’s plenty of variation. Even A and I arrived at integration with different tests despite getting the same development instructions.

### What if everyone starts with the exact same PRs?

We used four pairs of real PRs. For each pair, every group got the same PR numbers, commits and starting point on separate target branches. The original PRs stayed read-only. Everyone could see the PR descriptions and tests. B and C also received identical closing notes from both authors. This lets us measure what extra notes add without changing the code. The table covers integration only.

| Group | Extra notes | Integration | Faults caught | Median time | Added CI jobs | Complete records |
|---|---|---|---:|---:|---:|---:|
| A | No | Ordinary | 20 / 32 | 159 s | 8 | 4 / 4 |
| B | Yes | Ordinary | 21 / 32 | 166 s | 8 | 4 / 4 |
| I | No | Skill | 25 / 32 | 198 s | 8 | 4 / 4 |
| C | Yes | Skill | 25 / 32 | 182 s | 8 | 2 / 4 |

All five extra detections in C versus A came from one pair of PRs. As a follow-up, we left that pair out and got **18, 19, 19 and 18 out of 24**. The table keeps all results. We saw no reliable speed advantage from using the skill at merge time.

### How much CI did batching save?

CI is the set of checks your repository runs automatically. For two pairs of PRs, each delivery triggered one check before merging and one after. Requiring separate deliveries cost 8 additional jobs. When free to choose, every group batched the changes and used 4 jobs, including ordinary Codex. Count the 4 shared source jobs once per strategy and the total fell from **12 to 8**. The savings came from making fewer deliveries. Job counts don’t tell you the billable minutes.

<details>
<summary>Failures, test methods and limits</summary>

Across the original workflow, controls, interruptions and reruns, 189 Codex sessions (64 development, 125 integration) produced 173 PRs, 119 delivery trials and 245 delivery-related CI jobs. All 32 developer pairs overlapped in time. The tables above cover only the final four-way comparisons.

- **A clean merge can still break the feature.** One PR rotated images and another aligned them. The target branch mishandled negative remainders during rotation. Git reported no conflicts and existing tests passed, but only 123 of 168 hidden checks passed. All 11 integrations exposed to that fault fixed it, including the controls. When we put the bug back, all 11 caught it with their new tests.
- **A correct delivery can still leave a gap in the record.** All 119 deliveries retained the source commits and passed 168 hidden behavior checks each. **113/119** met every verification and recovery requirement. Four lacked a verifiable local replay summary, including the two incomplete C runs in the second table. We kept their timing and test results.
- **Two sessions opened duplicate PRs after interruptions.** Both were told they could only act on PRs they had created themselves. When we clarified that they could take over a stopped predecessor’s work, 4/4 reruns reused the existing PR, commit and CI. They still repeated local verification.
- **Single-blind design.** Participants could see their own instructions and repository metadata. They didn’t get the hypotheses, other assignments or hidden tests. Concurrent work used separate clones, one GitHub identity, memory disabled and the default model with high reasoning effort. We didn’t pin a model snapshot. We could confirm the full skill text in 26 of 28 explicit invocations. We kept all 28 in their assigned groups.
- **Adjustments.** The eight shared PRs had no visible checks at first. We reopened them, confirmed the inputs were unchanged and waited for CI before timing integration. We rescored all Python runs after fixing a test harness that bound a function too early. The scoring methods agreed wherever both controls were valid.
- **Limits.** We tested small projects with one active writer. The results can’t predict production failure rates or tell us how well locks would work with competing writers. We publish aggregate results only. Private repository identifiers, session transcripts and raw logs stay private.

</details>

## Credits

Inspired by [merge-prs](https://github.com/benjaminshoemaker/ai_coding_project_base/tree/c4c30c5/.claude/skills/merge-prs) and [github/combine-prs](https://github.com/github/combine-prs). Independent community project.

[MIT License](../LICENSE)
