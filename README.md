# codex-big-merge

[简体中文](README.zh-CN.md) · [Read the skill](skills/codex-big-merge/SKILL.md) · [MIT](LICENSE)

**Develop in parallel. Give one Codex session the merge.**

Two PRs can pass CI and still break a feature together. This skill helps each developer leave a test for the next session and helps one integrator check the result on the target branch.

We started with six Python scripts. After 189 Codex sessions on real GitHub PRs, we kept **two files and no scripts**. Our default is to use the skill during development and let one ordinary Codex session integrate. The experiments below explain why.

## Try it

Download `codex-big-merge.zip` from Releases and extract it. Copy the `codex-big-merge` folder into `~/.agents/skills/`. You can also copy [the same folder](skills/codex-big-merge/) from this repository. For project-only use, put it in the project's `.agents/skills/` directory. See [Codex skill discovery](https://developers.openai.com/codex/skills/).

**In each development session**, add this to your feature request.

> Use $codex-big-merge. Test your change, open a PR, and leave a handoff for the integrator. Do not merge.

**In one integration session**, substitute your PRs and target. Start locally if you want a preview.

> Use $codex-big-merge to try PRs 12 and 15 together against main. Check their combined behavior locally. Do not push, open a PR, or merge on GitHub.

**When ready to land**, you can give ordinary Codex the following task.

> You're the only integrator for PRs 12 and 15. Land both on main once required checks and reviews pass. Minimize repeated CI. Verify what actually landed.

The instructions are in Chinese. There is no background worker or cross-session lock. Assign one writer per batch. If someone else takes over, tell them whether the previous session stopped and which existing PRs and branches they may use.

## A handoff that catches a bug

One PR rotates and scales images. Another aligns them. Here is what the first developer could leave in the PR.

> I tested rotation in isolation. Once alignment lands, try a 120 × 60 image rotated −90° on a 100 × 100 canvas with 10 px margins, aligned bottom right. Expect 40 × 80 at (50, 10).

The integrator now has a test for the public interface. In one trial, the target branch checked for a positive odd remainder and missed negative quarter-turns. Git merged cleanly, the existing tests passed, and only **123 of 168** hidden behavior checks passed. All 11 integrations exposed to this defect, including the controls, fixed it and added a regression test that failed when we put the bug back.

## Why we deleted 98% of the package

The prototype claimed batches, tracked ownership and drove a custom publish sequence. We asked what a single integrator still needed if GitHub already recorded the branches, checks and merges.

1. **Make the tools optional.** Across 13 integrations with an optional tool index, the command logs showed no reads of the index or calls to the batch script. With the original workflow, all 9 integrations ran both the claim and batch commands.
2. **Compare the old workflow with ordinary Codex.** Given the same source PRs, commits, starting point and author notes, ordinary Codex finished sooner in 9 of 9 pairs with equal CI job counts. Median savings per pair were 48 seconds and 13,494 uncached input tokens. Restricting the comparison to the 8 pairs with complete evidence gave 46.5 seconds. The pairs reused four input sets.
3. **Test shorter instructions.** A more prescriptive prompt for choosing a failure case showed no consistent gain. We kept an open question about user-visible behavior. When we later added a sentence asking for proof of local verification, both versions captured it in 4 of 4 reruns. We left that sentence out.

The tested package shrank from 12 files (75,690 bytes) to 2 (1,241 bytes), a **98.4% reduction in installed bytes**. This release changes the name, discovery description and UI metadata. It keeps the tested instructions. Runtime, token use and CI costs are separate measurements.

## The four-way ablation

We used two private repositories with synthetic tasks and real GitHub Actions. The JavaScript project allowed incremental delivery. In Python, both developers edited the same expression and had to ship together. Each batch had one active integrator.

We varied two things independently. Did developers get handoff guidance? Did the integrator get the skill? Each run faced eight injected faults. A detection means the submitted tests caught a fault when we introduced it. Higher is better.

### Starting with development

Each group ran once per repository with two independent developers per run. We scored the tests in the source PRs first, then included tests added during integration. Time starts with the first developer and ends at landing or the last required post-merge check, whichever came later.

| Group | Developers | Integrator | Faults caught, source → final | Median time | CI jobs |
|---|---|---|---:|---:|---:|
| A | Ordinary | Ordinary | 5 → 8 / 16 | 252 s | 6 |
| B | Handoff | Ordinary | 10 → 12 / 16 | 290 s | 6 |
| I | Ordinary | Skill | 9 → 9 / 16 | 271 s | 6 |
| C | Handoff | Skill | 8 → 13 / 16 | 270 s | 6 |

Group B caught four more faults than A at delivery and took longer. Its source tests already caught twice as many. With just two runs per group, variation matters. Even A and I started with different tests before their integrators could have had any effect.

### Holding the PRs and commits fixed

We reused four pairs of real source PRs. For each pair, all groups got the same PR numbers, source commits and starting commit on separate target branches. The original PRs stayed read-only. Everyone saw their descriptions and tests. B and C also received identical closing notes from both authors. This isolates the value of **extra notes** without changing the code. Time and jobs here cover integration only.

| Group | Extra notes | Integrator | Faults caught | Median time | CI jobs | Complete evidence |
|---|---|---|---:|---:|---:|---:|
| A | No | Ordinary | 20 / 32 | 159 s | 8 | 4 / 4 |
| B | Yes | Ordinary | 21 / 32 | 166 s | 8 | 4 / 4 |
| I | No | Skill | 25 / 32 | 198 s | 8 | 4 / 4 |
| C | Yes | Skill | 25 / 32 | 182 s | 8 | 2 / 4 |

All five extra detections in C versus A came from one input pair. As a post-hoc check, leaving that pair out gave **18, 19, 19 and 18 out of 24**. We kept all pairs in the table. We found no reliable speed advantage for the integration prompt.

### Where the CI savings came from

On two input pairs, each landing triggered a PR check and a post-merge check. Requiring separate deliveries cost 8 integration jobs. Every group free to batch used 4, including ordinary Codex. Counting the 4 shared source jobs once per strategy, the total fell from **12 to 8**. The saving came from batching under that repository's rules. Job counts do not measure billed minutes.

<details>
<summary>Method, failures and limits</summary>

Across prototypes, controls, interruptions and reruns, 64 development sessions and 125 integration sessions produced 173 PRs, 119 delivery trials and 245 delivery-related CI jobs. All 32 developer pairs overlapped in time. The two tables cover the final four-way comparisons only.

- **Single-blind.** Participants could see their own guidance and repository metadata. They did not receive the hypotheses, other assignments or hidden checks. We used separate clones for concurrent work, one GitHub identity, memory disabled and the default model with high reasoning effort. We did not pin a model snapshot. We could confirm the full skill text in 26 of 28 explicit invocations. All stayed in their assigned groups.
- **Controls.** The eight shared PRs initially had no visible checks. We reopened them, verified the inputs were unchanged and waited for CI before timing integration. We rescored all Python runs after a test harness bound a function too early. Both scoring methods agreed wherever both controls were valid.
- **Outcomes.** All 119 deliveries retained the source commits and passed 168 hidden behavior checks each. **113/119** also met every evidence and recovery requirement. Four lacked a verifiable local replay summary, including the two incomplete C runs above. We kept their time and test results.
- **Recovery.** In two interrupted runs, wording restricted the successor to PRs it had created itself. Both successors opened duplicate PRs. After we clarified that authority covered the stopped predecessor's work, 4/4 reruns reused the existing PR, commit and CI. They still repeated local verification.
- **Scope.** We tested one active writer on small synthetic projects. These observations cannot establish production failure rates or the value of locks when several writers compete. We publish aggregate results only. Private repository identifiers, session transcripts and raw logs stay private.

</details>

## Credits

Inspired by [merge-prs](https://github.com/benjaminshoemaker/ai_coding_project_base/tree/c4c30c5/.claude/skills/merge-prs) and [github/combine-prs](https://github.com/github/combine-prs). Independent community project.

[MIT License](LICENSE)
