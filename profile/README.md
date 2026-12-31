<p align="center">
  <img src="https://raw.githubusercontent.com/Thurbeen/.github/main/figures/thurbeen-emblem.svg" width="360" alt="Thurbeen" />
</p>

<h3 align="center">Several coding agents, side by side in one terminal.</h3>

<p align="center">
  <a href="https://thurbox.thurbeen.eu/">Website</a> ·
  <a href="https://discord.gg/fGumcHaxFY">Discord</a> ·
  <a href="https://thurbox.thurbeen.eu/docs/installation.html">Install</a>
</p>

## 📦 thurbox

**[thurbox](https://github.com/Thurbeen/thurbox)** — Coding agents side by side in one terminal: a TUI you reshape in Lua, on Fleet, a declarative Task engine whose sessions outlive the interface, locally or over ssh. Written in Rust.

```bash
# Linux / macOS
curl -fsSL https://raw.githubusercontent.com/Thurbeen/thurbox/main/scripts/install.sh | sh
```

```powershell
# Windows (PowerShell)
irm https://raw.githubusercontent.com/Thurbeen/thurbox/main/scripts/install.ps1 | iex
```

### 🧩 Mods

Every pane is a Lua file you own. These add to it:

- **[thurbox-info-panel](https://github.com/Thurbeen/thurbox-info-panel)** — Session, git, agent, account quota and system readouts beside the terminal, drawn as framed cards that fit the 38-column column.
- **[thurbox-status-cards](https://github.com/Thurbeen/thurbox-status-cards)** — The session column as cards, grouped by what each session needs from you, with the session tree one key away.
- **[thurbox-modeline](https://github.com/Thurbeen/thurbox-modeline)** — One row above the status band: the selected session's place, branch and diff, the count of sessions in each state, the agent, machine load and a clock.
- **[thurbox-mission-control](https://github.com/Thurbeen/thurbox-mission-control)** — Every session at once as a live tile: `alt+o` opens the wall, `v` cycles three layouts, `enter` opens one.
- **[thurbox-zen-rail](https://github.com/Thurbeen/thurbox-zen-rail)** — Gives the agent pane almost the full width: the hidden session list becomes a rail of status dots, with a peek card and a jump to the session that needs you.
- **[thurbox-code-review](https://github.com/Thurbeen/thurbox-code-review)** — A review pane that takes the agent's place on `F7`: the session's diff against its base branch, with notes sent to the agent.
- **[thurbox-my-prs](https://github.com/Thurbeen/thurbox-my-prs)** — The open pull and merge requests you authored, in a column right of the agent pane: every GitHub and GitLab host `gh` and `glab` are logged into and every Azure DevOps organization `az` can reach, grouped by what each one waits on.
- **[thurbox-contributions](https://github.com/Thurbeen/thurbox-contributions)** — Your contributions across GitHub and GitLab in a column: today, this week and the last 12 months, a daily heatmap of the year, and streaks and a row per forge in the detailed view.
- **[thurbox-claude-accounts](https://github.com/Thurbeen/thurbox-claude-accounts)** — Several Claude Code accounts in one thurbox: each account's login and quota, a session on the account you choose, and a running session moved to another account with its conversation.
- **[thurbox-fleetlens](https://github.com/Thurbeen/thurbox-fleetlens)** — Fleet Lens: browse Fleet v3 resources, Tasks first, in one keyboard-first float.
- **[thurbox-doom](https://github.com/Thurbeen/thurbox-doom)** — DOOM's engine and WADs in a pane of their own, shown and hidden with `F5`.

## 🛰️ Fleet

**[Fleet](https://github.com/Thurbeen/thurbox/tree/main/docs/fleet)** — The engine under thurbox, shipped with it and installable on its own. You declare Tasks and the other resources; controllers spawn each agent session in its own workspace, send the brief, track pull requests and record the result.

- **[vega](https://github.com/Thurbeen/vega)** — VEGA, a Mission Control for Fleet with a window of its own: it gives your request to worker Tasks and brings you what needs you.
- **[herdr-fleetlens](https://github.com/Thurbeen/herdr-fleetlens)** — Fleet Lens for the Herdr app: a keyboard-first float over every Fleet resource kind, with Herdr's live sessions on top and a sidebar that wakes paused sessions.
- **[fleet-reviewer](https://github.com/Thurbeen/fleet-reviewer)** — Deprecated: use [thurstack](https://github.com/Thurbeen/thurstack), whose Fleet plugin serves the same review kinds and starts one review Task per open pull or merge request.
- **[fleet-factory](https://github.com/Thurbeen/fleet-factory)** — Software factory on Fleet: ticket board to production and back, as infrastructure as code.
- **[agent-observability](https://github.com/Thurbeen/agent-observability)** — Grafana dashboards, Prometheus alerts and an OpenTelemetry quick-start for Fleet, the thurbox interface and the agents they launch.

## 🧠 Agent skills

- **[publish](https://github.com/Thurbeen/publish)** — Gates committed work before it leaves the machine: adversarial review, tests, lint and docs, then push, open the change request and answer every review.
- **[thurview](https://github.com/Thurbeen/thurview)** — Your coding agent reviews an opened pull or merge request on the forge, one summary and one thread per finding, and keeps it current until it merges.
- **[thurstack](https://github.com/Thurbeen/thurstack)** — Turns a coding agent into a software factory: a ticket, an alert or a request through refine, build, review, merge and release, asking a person only when a step is hard to undo. Plain-markdown skills, and a Fleet plugin that runs them as Fleet Tasks.
- **[agent-playbooks](https://github.com/Thurbeen/agent-playbooks)** — An engine-neutral format for what happens between agent runs: one markdown file names the skill each stage runs, the typed outputs passed on, the gates and when the whole is done.

## 🧰 More

- **[gdcruiser](https://github.com/Thurbeen/gdcruiser)** — Static dependency analyzer for Godot: GDScript dependency graphs, cycle detection and architecture rules, ready for CI.
- **[thurcast](https://github.com/Thurbeen/thurcast)** — A workshop for game assets that runs on your computer: tell your coding agent what your game needs, approve the picture and get a 3D model you can use, made on your own GPU or a rented one.
- **[template](https://github.com/Thurbeen/template)** — Starter template for bootstrapping new projects.
- **[thurbeen.github.io](https://github.com/Thurbeen/thurbeen.github.io)** — The [Thurbeen website](https://thurbeen.github.io/): every public project on one page, read from GitHub at each build.
- **[starfall](https://github.com/Thurbeen/starfall)** — A small space shooter in the browser, and the demo project of thurbox.
