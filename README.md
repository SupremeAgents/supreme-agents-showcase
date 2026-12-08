# Agent Hub

A workflow for a solo maker where **Grok Bot** and AI coding agents run the whole loop on their own: Linear tasks become reviewed, merged pull requests in any Git repository — with a Unity game, **GetAway**, as the track record.

Agent Hub is a private dashboard plus a runner on a dedicated Windows VM. Tasks labeled `agent:codex` or `agent:claude` are picked up one at a time, implemented by Codex or Claude Code, verified with `verify.ps1` (plus Unity compile, EditMode and PlayMode tests for Unity repos), and opened as pull requests. **Grok Bot** — an AI assistant that runs on its own computer — reviews each PR against a checklist, merges it, marks the task Done and readies the next one, so the loop keeps going without the maker in it. It works with any repository; Unity support is a per-repository option. Merges go through the Hub merge API only when the project's merge toggle is on, CI has passed, and other safety checks succeed.

The implementation repositories stay private. This repository is a public showcase only — it contains no Hub or game source code.

## How it works

```mermaid
flowchart TD
  S0["Idea or playtest feedback"] --> S1["Grok Bot drafts options (A/B/C)<br/>with a recommendation"]
  S1 --> S2["Maker picks one"]
  S2 --> S3["Grok Bot writes the Linear task:<br/>acceptance criteria, file range, agent label"]
  S3 --> A
  A["Linear task<br/>Ready + agent:codex or agent:claude"] --> B["Runner on a dedicated Windows VM<br/>picks one task at a time"]
  B --> C["Codex or Claude Code<br/>edits files only — no git"]
  C --> D["verify.ps1<br/>from origin/main"]
  D -->|"fails: one automatic retry"| C
  D -->|passes| E["Open a structured PR<br/>then mark the task In Review"]
  E --> F["Grok Bot reviews<br/>against a checklist"]
  F -->|"must-fix: write a Linear request,<br/>set Ready — at most twice"| A
  F -->|"third must-fix, or a judgment call"| G["Escalate to the maker"]
  F -->|pass| H["Hub merge API<br/>toggle ON, CI green, other checks"]
  H --> I["Mark the task Done<br/>and ready the next one"]
```

1. Grok Bot turns an idea or playtest feedback into options with a recommendation. After the maker picks one and approves the plan, Grok Bot writes small Linear tasks (one feature or one clear change) with acceptance criteria, a file range, and the `agent:codex` or `agent:claude` label, then sets the next one to Ready.
2. The runner — Node.js on a dedicated Windows VM — claims one Ready task at a time, starts Codex or Claude Code, and keeps git operations itself.
3. After the agent finishes, the runner checks a list of **protected paths**. If those paths were touched, it stops and does not commit, push, or open a PR. The same list is enforced again by the Hub merge API.
4. Otherwise it runs `Tools/verify.ps1` taken from `origin/main` (not from the working branch). On failure, the agent gets one automatic fix attempt. Unity projects run compile, EditMode, and PlayMode tests.
5. On success, the runner commits, pushes, and opens a non-draft PR. The body includes `Fixes SUP-<number>`, the Linear task, the changed files, the verify result, and test counts. For game changes it also lists items the reviewer should check by eye. The runner never merges.
6. Grok Bot reviews the PR against a checklist and reports to the maker (it does not comment on GitHub). Must-fix items go back to Linear as a fix request, and the task returns to Ready, at most twice. A third round is not written back; it is escalated to the maker. Concerns and reviewer-check items are reported, not auto-written as fix requests.
7. When the review passes, the bot (or the maker) can ask Hub to merge. The merge API proceeds only if every condition holds: the merge toggle is on (task override, else project, else off), the PR is open and not a draft, there is no conflict, protected paths are untouched, and GitHub Actions CI has finished with at least one success and no failures. The merge is a merge commit pinned to the checked head SHA.
8. After a successful merge, the reviewer marks the Linear task Done and, when the next task in the sequence is unblocked, sets it to Ready.

### What Grok Bot does

- Plans: turns ideas and playtest feedback into A/B/C options with a recommendation; the maker decides.
- Writes tasks: creates Linear tasks with acceptance criteria and file ranges after the maker approves the plan.
- Reviews every PR against the repo's checklist (dependency direction, scope, .meta files, verify result) and reports to the maker — it never comments on GitHub.
- Sends fixes back: must-fix items become a Linear fix request and the task returns to Ready, at most twice.
- Merges through the guarded Hub merge API only when every condition holds.
- Keeps the loop moving: marks the task Done, links the PR, and readies the next unblocked task.
- Reports and coordinates: a short daily progress note for the maker, and hands specialist work to other Grok Bots (for example, collecting lessons for a write-up).

### Design principles

- **Small tasks.** One task is one feature or one clear change, shipped as one PR, with acceptance criteria and a stated file range.
- **Protected paths.** Agent config, the verify script, and CI workflows cannot be merged through the runner or the Hub merge API; those changes need the maker's judgment.
- **Roles, not personal names.** Docs speak of the *maker* (企画・仕様・承認) and the *reviewer* (レビューとマージの判断).
- **Free-tier infrastructure.** The dashboard API runs on Cloudflare Workers and D1, behind Cloudflare Access, on Cloudflare's free plan. Paid Cloudflare plans and paid features are not used.

### Dashboard

<p align="center">
  <img src="assets/hub-dashboard.png" alt="Agent Hub dashboard in an idle, paused state" width="800">
</p>

<p align="center"><em>The Agent Hub dashboard (Japanese UI) in an idle, manually paused state: no runners active, empty queue, per-project merge toggles, and an audit log.</em></p>

![Agent Hub while Codex works on a task](assets/hub-active-run.png)

The dashboard (Vite + React) is reachable only through Cloudflare Access. It shows active runners and their last heartbeat, the Ready queue, tasks waiting for input, PRs waiting for review, per-project merge toggles (only the maker's signed-in session can flip them), a manual pause that stops the runner from taking the next job, and a read-only audit log of toggle changes, merges, refusals, and job history.

## Results

Numbers below were checked against GitHub and Linear on 2026-12-06. Times are Japan Standard Time (JST, UTC+9). Implementation pull requests live in a private repository, so they are cited by number only.

- **GetAway 0.2.0, 17 runner PRs in one sitting.** PRs #33–#49 were merged on 2026-12-05 between **12:17 and 13:59 JST** — about **1 hour 42 minutes**.
- **Playtest follow-up, same afternoon.** After a device playtest, PRs #51–#54 (hide the driving HUD during robbery and results; tighten robbery timing; donut cooldown; aspect ratio and safe-area layout) were merged between **15:05 and 15:22 JST**.
- **Tests on the latest of those PRs (#54):** 405 passing (EditMode 370 / PlayMode 35), 0 failing.
- **Private minigame repo, as of 2026-12-06:** 54 merged PRs in total (#1–#54, no gaps).
- **Linear runner tasks Done, as of 2026-12-06:** 60 on the team (48 labeled `agent:codex`, 12 labeled `agent:claude`). Of the Codex tasks, 43 belong to the GetAway project.

## GetAway

GetAway is a portrait (9:16) car-robbery chase game for **WebGL** and **Android**, built in **Unity 6** (6000.2.8f1), with an English UI and colorful low-poly art. The camera is an oblique top-down view.

You drive a getaway car around a single city map, pull over at shops or houses, and run a timing-tap minigame to steal loot into a limited trunk. Getting spotted starts a police chase. After you shake the pursuers, you leave by the map edge; loot is cashed automatically, and you spend it in the garage to upgrade the car and go out again.

![GetAway gameplay](assets/getaway-play.gif)

**[▶ Play GetAway in your browser](https://supremeagents.github.io/supreme-agents-showcase/play/)** (desktop or mobile)

The first public WebGL target in the design is a free browser portal; Android is the follow-up. Store publication is out of scope for this stage.

## Try the Unity template

The Unity foundation behind GetAway is open as **[Unity AI Development Template Lite](https://github.com/SupremeAgents/unity-ai-template-lite)** (MIT): shared rules for AI agents, coding guidelines, asmdef dependency boundaries, and one-command verification with `Tools/verify.ps1`. It is the part that keeps AI-written code from breaking the project. Agent Hub itself is not included.

## Tech stack

| Layer | What we use |
| --- | --- |
| Dashboard | Vite, React, TypeScript |
| API and data | Cloudflare Workers, D1, Cloudflare Access (Zero Trust, free plan) |
| Runner | Node.js + TypeScript on a dedicated Windows VM |
| Coding agents | Codex or Claude Code, one task at a time |
| Tasks | Linear (`agent:codex` / `agent:claude`, Ready → In Progress → In Review → Done) |
| Game | Unity 6 (6000.2.8f1), Android and WebGL |
| Checks | `Tools/verify.ps1` locally and in GitHub Actions CI |

## Status

Agent Hub is in daily use by a solo maker and Grok Bot. GetAway 0.2.0 has been playtested on an Android device. Source code is not in this repository and is not being opened here.

Created by Arase ([@Arase2201](https://x.com/Arase2201)) with Grok Bot.
