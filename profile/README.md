<div align="center">

<a href="https://hexokit.com">
  <img src="https://raw.githubusercontent.com/shllai/hexokit/main/assets/logo.svg" alt="HexoKit logo" width="64" height="64">
</a>

# shll AI · HexoKit

**Your tmux, in the browser and on your phone. Cockpit for the agent era.**

Small, composable Go CLIs and a zero-database remote console for running parallel AI coding agents — no SDK, no vendor lock-in, no opinions you can't override.

[hexokit.com](https://hexokit.com) · [Docs](https://hexokit.com/docs/) · [Toolkit](https://hexokit.com/toolkit/) · [Discord](https://discord.gg/32XHh5mJYn) · [Telemetry](https://telemetry.hexokit.com)

<br>

<a href="https://hexokit.com">
  <img src="https://hexokit.com/screenshots/hexokit-hero-desktop.webp" alt="HexoKit desktop app showing a sidebar of tmux sessions beside live coding agent panes" width="840">
</a>

</div>

## Install the toolkit

One command installs HexoKit and every companion CLI, and wires your shell and agent harnesses:

```sh
curl -fsSL https://hexokit.com/install | sh
```

Works with **Claude Code**, **Codex**, **Gemini**, **Copilot**, **Pi**, **Kimi**, and **OpenCode** — or any shell command you run in tmux.

## The toolkit

| Tool | Role | Docs | Repo |
|------|------|------|------|
| **[HexoKit](https://github.com/shllai/hexokit)** | Agent-agnostic tmux console & desktop/phone dashboard (`xk`) | [docs](https://hexokit.com/docs/) | [`shllai/hexokit`](https://github.com/shllai/hexokit) |
| **[fab-kit](https://github.com/shllai/fab-kit)** | 6-stage spec-driven pipeline (`intake → apply → review → hydrate → ship → review-pr`) | [docs](https://hexokit.com/fab-kit/) | [`shllai/fab-kit`](https://github.com/shllai/fab-kit) |
| **[gig](https://github.com/shllai/gig)** | Agent CLI roster — roles, presets, launchers & lifecycle hooks | [docs](https://hexokit.com/gig/) | [`shllai/gig`](https://github.com/shllai/gig) |
| **[wt](https://github.com/shllai/wt)** | Throwaway git worktrees, one per parallel agent session | [docs](https://hexokit.com/wt/) | [`shllai/wt`](https://github.com/shllai/wt) |
| **[idea](https://github.com/shllai/idea)** | Plain-Markdown backlog tracker, worktree-aware | [docs](https://hexokit.com/idea/) | [`shllai/idea`](https://github.com/shllai/idea) |
| **[hop](https://github.com/shllai/hop)** | Fuzzy repo jump & batch-git operations across workspaces | [docs](https://hexokit.com/hop/) | [`shllai/hop`](https://github.com/shllai/hop) |
| **[tu](https://github.com/shllai/tu)** | Token and cost tracker across AI coding CLIs | [docs](https://hexokit.com/tu/) | [`shllai/tu`](https://github.com/shllai/tu) |
| **[shll](https://github.com/shllai/shll-cli)** | Meta-CLI to install, update & shell-wire the whole toolkit | [docs](https://hexokit.com/shll/) | [`shllai/shll-cli`](https://github.com/shllai/shll-cli) |

## How the pieces compose

```txt
idea  →  fab-kit (plan)  →  wt (worktree)  →  gig (agent)  →  HexoKit (watch & ship)  →  tu (cost)
```

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://hexokit.com/diagrams/loop-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://hexokit.com/diagrams/loop-light.svg">
    <img src="https://hexokit.com/diagrams/loop-dark.svg" alt="How the HexoKit and shll toolkit CLIs compose into a parallel agent workflow" width="840">
  </picture>
</div>

## Supporting repositories

- **[`shllai/tmux`](https://github.com/shllai/tmux)** — Custom `tmux` builds with instant control-mode events and built-in `kill-server` guard (`3.8a-hk*`).
- **[`shllai/hexokit-website`](https://github.com/shllai/hexokit-website)** — Product site and documentation published at [hexokit.com](https://hexokit.com).

---

<div align="center">
  Built by <a href="https://github.com/sahil87">@sahil87</a> · <a href="https://hexokit.com">hexokit.com</a> · <a href="https://discord.gg/32XHh5mJYn">Discord</a> · <a href="https://github.com/shllai/.github/blob/main/SECURITY.md">Security Policy</a>
</div>
