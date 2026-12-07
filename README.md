# Dyno-Run

![Dyno-Run banner with a red Corvette on a dynamometer](assets/dyno-run-hero.png)

Dyno-Run is a Codex skill for measuring local application performance. Originally designed to improve website and web application performance, it has also helped find issues in applications built with HTML, Python, and C++.

This preview needs a Codex session with browser tools that can run the task in a fresh profile and enforce a local-only scope. It uses the tools available in your session.

## Get started

1. Open this checkout in Codex. To use the skill in another project, copy the entire [dyno skill folder](.agents/skills/dyno/) to that project's `.agents/skills/` directory. Refer to [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) if `$dyno` is missing.
2. [Connect and approve a browser tool](#connect-and-approve-a-browser-tool). Start a local app you are authorized to test, or provide the exact approved startup method. Tell Codex which local origin and task it may exercise.
3. Choose a private evidence folder outside Git worktrees and temporary scratch. If you use this checkout for evidence, use its ignored root `runs/` folder. Keep the baseline ID for later.

### Connect and approve a browser tool

Bring a local browser tool that Codex can use. The verified quick start used a Playwright-backed MCP server with Firefox and a disposable calculator in the same Docker container. Only loopback networking was available inside the container.

1. **Isolate the app and browser.** Use a disposable app and a fresh browser profile. Configure the tool to allow only the exact approved local origin, including its port, and to block other requests before they go out. If using Docker as in the test, run the app and browser in the same container with networking set to `none` and bind the app to `127.0.0.1` without publishing a port or mounting host files. [Docker network isolation](https://docs.docker.com/engine/network/drivers/none/)
2. **Connect your browser server.** In a terminal, replace the placeholders with the launch command and arguments from your local MCP server. `browser_fixture` is the example server name. [Codex MCP setup](https://developers.openai.com/codex/mcp)

   ```sh
   codex mcp add browser_fixture -- YOUR_SERVER_COMMAND YOUR_SERVER_ARGUMENTS
   codex mcp list
   ```

3. **Approve the calls.** Open a fresh Codex session in this checkout and use `/mcp` to check that the server is active. Run the stock prompt below. When prompted, approve only the calls that check the test plan and measure the authorized app. The verified helper named those tools `plan` and `measure`. If the browser tool cannot prove the local-only scope or approval is missing, Dyno stops before capture. [Codex tool approvals](https://developers.openai.com/codex/mcp)

For a CLI session that cannot prompt, you can approve just those two tools after reviewing their behavior. Use session-only flags. Substitute your server and tool names where needed, and replace `YOUR_DYNO_PROMPT` with the stock prompt below.

```sh
codex -c "mcp_servers.browser_fixture.tools.plan.approval_mode='approve'" -c "mcp_servers.browser_fixture.tools.measure.approval_mode='approve'" exec --sandbox workspace-write 'YOUR_DYNO_PROMPT'
```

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
