# Dyno-Run

![Dyno-Run banner with a red Corvette on a dynamometer](assets/dyno-run-hero.png)

Dyno-Run is a Codex skill for measuring local application performance. Originally designed to improve website and web application performance, it has also helped find issues in applications built with HTML, Python, and C++.

This preview needs a Codex session with browser tools that can run the task in a fresh profile and enforce a local-only scope. It uses the tools available in your session.

## Get started

1. Open this checkout in Codex. To use the skill in another project, copy the entire [dyno skill folder](.agents/skills/dyno/) to that project's `.agents/skills/` directory. Refer to [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) if `$dyno` is missing.
2. Start a local app you are authorized to test, or provide the exact approved startup method. Tell Codex which local origin and task it may exercise. Use approved tools that enforce the scope for startup and browser requests. If Codex cannot verify those controls, Dyno reports that the run is blocked.
3. Choose a private evidence folder outside Git worktrees and temporary scratch. If you use this checkout for evidence, use its ignored root `runs/` folder. Keep the baseline ID for later.

### Measure a stock build

```text
$dyno Evaluate my local calculator at http://localhost:3000.
Measure cold startup to usable keypad and warm final keypress to visible result.
Check that 7 + 5 = shows 12. Save a stock baseline.
```

Replace the example URL and task with yours. Agree on the metric, meaningful-change threshold, and what counts as a correct run before collecting samples. Dyno returns a baseline ID, bounded findings, and tuning ideas supported by the evidence.

### Retest one change

```text
$dyno Compare my modified build at http://localhost:3001 with baseline
<baseline-id>. Reuse the saved task and checks. The only change is
<a brief description of the upgrade>.
```

Dyno reports an improvement only when compatible evidence clears the threshold and correctness holds. To make an improved run your next baseline, explicitly tell Dyno to accept that run ID. The original stock receipt stays available.

## Check your setup

Use a disposable local app with a task that has a known result. Confirm that the stock run returns a receipt ID and that the receipt contains the expected outcome, numeric samples, and cleanup status. Repeat against the unchanged build under matching conditions. The result should be no meaningful change or inconclusive. Confirm the original files are intact. If the tools cannot enforce the local-only boundary, confirm that Dyno stops before capture.

Use authorized local targets only. See the [skill instructions](.agents/skills/dyno/SKILL.md) for receipt handling and the [browser measurement reference](.agents/skills/dyno/references/web-and-release.md) for metric definitions.

## License

[MIT](LICENSE)
