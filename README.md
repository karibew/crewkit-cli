# crewkit

[![npm version](https://img.shields.io/npm/v/@crewkit/cli.svg)](https://www.npmjs.com/package/@crewkit/cli)
[![GitHub release](https://img.shields.io/github/v/release/karibew/crewkit-cli)](https://github.com/karibew/crewkit-cli/releases/latest)
[![Homebrew](https://img.shields.io/badge/homebrew-karibew%2Ftap-orange)](https://github.com/karibew/homebrew-tap)

**Nothing your team decides gets lost.**

crewkit is the institutional memory and governance layer for AI-assisted engineering. It gives Claude Code your team's context — decisions, docs, prior sessions, conventions — enforces your standards in every session, and attributes cost and quality to the exact agent version that ran.

It also observes Antigravity CLI sessions ([`crewkit agy`](#antigravity-cli)), and its MCP server gives Codex, Cursor and any other MCP-capable agent the same project memory and conventions ([Integrations](https://crewkit.io/integrations)).

## Install

```bash
brew install karibew/tap/crewkit
```

Or via npm or curl:

```bash
npm install -g @crewkit/cli
curl -fsSL https://crewkit.io/install.sh | sh
```

**On Windows, use WSL** and install the Linux build with either command above.
Native Windows binaries are paused, so the Chocolatey package (`choco install
crewkit`) is frozen at 0.4.1 and no longer follows releases. WSL is the better
target anyway: background observation is Unix-only.

Homebrew installs shell completions automatically; for other install methods,
see [shell completions](docs/installation.md#shell-completions).

## Why crewkit?

- **Team memory** — Decisions, docs, meeting transcripts, and past sessions become searchable project context, injected automatically when a session starts.
- **Find prior work** — Every analyzed conversation is indexed. Ask "has anyone touched this before?" and get the session that did.
- **Agents as teammates** — Project agents get their own Slack handle and answer in-thread with full project context. Teammates see each other's active work live.
- **Team consistency** — Everyone uses the same agent configs. No more "works on my machine" for AI prompts.
- **Role-based modes** — Juniors get coaching mode (agents guide, don't code). Seniors get full autonomy. Same agents, different behaviors.
- **Measure what works** — Every session records the exact version of every agent that ran. A/B test configurations and deploy winners on evidence.

## Quick Start

You'll need a crewkit account — sign up at [crewkit.io](https://crewkit.io)
(plans and a free tier are described on the [pricing page](https://crewkit.io/pricing)).
Then:

```bash
# 1. Connect your account
crewkit auth login

# 2. Initialize your project
crewkit init

# 3. Start coding with your team's agents
crewkit code
```

That's it. Your team's agent configurations are now synced to `.claude/agents/` and ready to use.

Working in Antigravity CLI instead? `crewkit agy` starts native `agy` with
crewkit observing alongside — see [Antigravity CLI](#antigravity-cli).

## Features

### Shared Agent Configurations

Define agent configurations at the organization level, then customize per-project. Everyone on your team gets the same base agents with project-specific context.

```bash
crewkit resources list              # See available agents
crewkit resources show rails-expert # View agent details
```

### Role-Based Agent Modes

Different team members need different agent behaviors:

| Role | Mode | Behavior |
|------|------|----------|
| Junior | Coaching | Agents guide and explain, don't write code directly |
| Intermediate | Collaborative | Agents suggest and implement with explanation |
| Senior | Autonomous | Agents execute with minimal hand-holding |

Modes are applied automatically based on your team role.

### A/B Testing for Prompts

Test changes to your agent configurations with real usage data — create an
experiment, compare the variants on live sessions, and promote the winner,
all from the dashboard at https://crewkit.io.

### Session Tracking

Every coding session is tracked for analysis. See which agents perform best, identify patterns, and continuously improve.

## Commands

| Command | Description |
|---------|-------------|
| `crewkit` | Start a coding session with your team's agents (flagless with piped output: the setup overview) |
| `crewkit code` | Start coding session with synced agents |
| `crewkit agy` | Start a coding session in Antigravity CLI (`agy`), with crewkit observing |
| `crewkit tui` | The same session inside crewkit's terminal interface (live sidebar) |
| `crewkit status` | Setup overview (auth, org, project, agents) |
| `crewkit auth login` | Connect your account |
| `crewkit auth logout` | Sign out |
| `crewkit auth status` | Check authentication status |
| `crewkit init` | Pin the detected org/project mapping locally; `--workspace` creates a workspace project |
| `crewkit resources list` | List available agents |
| `crewkit resources show <name>` | View agent configuration |
| `crewkit org info` | Show organization details |
| `crewkit project list` | List projects |
| `crewkit project create <name> --org <slug-or-id>` | Register a project server-side without prompts |
| `crewkit project info` | Show current project details |
| `crewkit playbooks list` | View playbooks and conventions for your projects |
| `crewkit sessions list` | List recent sessions (current project by default) |
| `crewkit sessions show <id>` | Session detail: timing, cost, analysis, tasks, shares |
| `crewkit sessions share <id>` | Create a share link (`--list` / `--revoke` to manage) |
| `crewkit sessions report` | Team/project digest: sessions, cost, top agents, trends |
| `crewkit sessions import` | Import historical sessions from JSONL |
| `crewkit blueprint <subcommand>` | AI-powered project planning (create, list, show, tasks, ...) |
| `crewkit sidecar` | Alias of `crewkit code` — the same session under a second name; `status` / `stop` manage this directory's background observers |
| `crewkit usage` | See what usage data your organization collects from this machine |
| `crewkit save-state` | Manage saved working states (`ls`, `show`, `rm`) |
| `crewkit work <subcommand>` | Work items and their worktrees, in a workspace |
| `crewkit link <subcommand>` | Link your own sessions so their agents can message each other |
| `crewkit device <subcommand>` | This device's signing key, and your enrolled devices |
| `crewkit audit <subcommand>` | Your organization's session link audit key (admins) |
| `crewkit attention <value>` | Set your session's attention: `live`, `interactive` or `away` |
| `crewkit config <get\|set>` | This machine's crewkit settings |
| `crewkit aup` | Read and accept the acceptable use policy |
| `crewkit completions <shell>` | Generate shell completions |
| `crewkit update` | Update crewkit to the latest version |
| `crewkit feedback <msg>` | Send feedback |
| `crewkit lsp <subcommand>` | Code intelligence (LSP) for Claude Code |
| `crewkit lsp doctor` | Diagnose the LSP setup (`--json` for scripting) |
| `crewkit mcp serve` | Stdio MCP server exposing crewkit's institutional memory |
| `crewkit notetaker <subcommand>` | Install, update, check and start the Notetaker on macOS |
| `crewkit whoami` | Show current user |

Run `crewkit --help` for the full list, or read the
[CLI reference](https://crewkit.io/docs/cli).

## Antigravity CLI

`crewkit agy` starts an observed coding session with Antigravity CLI (`agy`):

```bash
crewkit agy                           # Native agy, crewkit observing alongside
crewkit agy --prompt "Fix the bug"    # Headless one-shot
crewkit agy -c                        # Continue most recent agy conversation
crewkit agy --resume <id>             # Resume specific agy conversation
crewkit agy status                    # Show observer state for this project
crewkit agy stop                      # Stop the observer in this terminal
```

It runs the same observer as `crewkit code`, adapted for Antigravity CLI:
hooks, the institutional-memory MCP tools, project context at session start,
live transcript capture and the statusline. Antigravity CLI (`agy`) must be
installed and on your `PATH`.

It installs a local `crewkit` plugin for `agy`, which stays installed after
the session ends, so every `agy` on the machine loads it. Outside
`crewkit agy`, the plugin's hooks pass every event straight through: they
start no crewkit process, and tool calls run under `agy`'s own permission
rules. Details are in the
[CLI reference](https://crewkit.io/docs/cli#crewkit-agy).

## Code Intelligence (LSP)

`crewkit lsp install` registers a Claude Code plugin that runs the built-in
crewkit language server (`crewkit lsp start --stdio`) for go-to-definition
and symbol search across Rust, TypeScript/JavaScript, and Ruby. Symbols are
indexed into a local, per-project index under `.claude/`.

When code intelligence isn't working, run the diagnostic:

```bash
crewkit lsp doctor          # human-readable report
crewkit lsp doctor --json   # machine-readable, for scripts/CI
```

It checks, with a pass/warn/fail marker and a fix-it hint per line:

- Claude Code CLI availability
- Plugin installation and enablement (user, project, and local scopes)
- The plugin's pinned binary path (exists, executable, version matches the
  running crewkit — stale after updates is the most common silent failure)
- Conflicting LSP plugins (official rust-analyzer/typescript/ruby LSPs)
- Local index health (exists, size, openable, file/symbol counts, leftover
  per-process index files from dead sessions)
- Parser coverage for the languages detected in the repo
- A stdio handshake smoke test (spawns the server, sends `initialize`,
  expects a response, then shuts down cleanly)

Exits non-zero if any check fails. The TUI sidebar's Session section also
shows a one-line LSP status (`active · N files`, `plugin off`, or `failed`
with a pointer to `crewkit lsp doctor`).

## Institutional Memory (MCP)

`crewkit mcp serve` runs a stdio [MCP](https://modelcontextprotocol.io)
server that gives any MCP-capable agent pull access to your project's
institutional memory:

| Tool | What it answers |
|------|-----------------|
| `search_project_context` | Hybrid search over uploaded docs, meeting transcripts, agent emails/Slack, and vectorized past sessions |
| `find_prior_work` | Past conversations where the team already solved something similar |
| `get_active_work` | Who's working on what in this project right now |
| `get_conventions` | Playbook conventions for the project's tech stack |
| `get_lessons` | The team Lessons relevant to what the agent is about to do. Served only when crewkit has turned Lessons on for your organization |
| `get_blueprint_state` | Active Blueprint progress and your assigned tasks |
| `save_state` | Save a session handoff as your rolling personal save state |
| `load_state` | Load a save state: your personal handoff, or the most recent team digest |
| `share_update` | Broadcast a short, milestone-level update so teammates' sessions can avoid overlapping work |
| `add_note` | Write one durable note into project memory: a decision and its rationale, a constraint, a hard-won finding |

The session link and Asks tools, and each tool's arguments, are in the
[MCP server docs](https://crewkit.io/docs/mcp).

**Automatic:** sessions launched via `crewkit code` register the server
automatically (a generated `--mcp-config` pointing back at the crewkit
binary, with org/project pre-resolved).

**Manual** (for `claude` sessions not launched through crewkit, or other
MCP clients):

```bash
claude mcp add crewkit -- crewkit mcp serve
```

Or add to your project's `.mcp.json`:

```json
{
  "mcpServers": {
    "crewkit": {
      "type": "stdio",
      "command": "crewkit",
      "args": ["mcp", "serve"]
    }
  }
}
```

In the manual path the server resolves your org/project from the git remote
(same resolution `crewkit code` uses). Override with `--org` / `--project`
flags or `CREWKIT_ORG_ID` / `CREWKIT_PROJECT_ID` env vars. Authentication
reuses your `crewkit auth login` credentials; unauthenticated calls return
an actionable error instead of failing the session.

## Headless Mode

Run crewkit in scripts and CI pipelines:

```bash
# Run with a prompt
crewkit code -p "fix the failing tests"

# JSON output for parsing (text | json | stream-json)
crewkit code -p "add input validation" --output-format json

# Quiet mode with timeout
crewkit code -p "refactor auth module" -q --timeout 600
```

Headless runs get the same observability as interactive sessions: a
conversation is created with trigger `headless`, hook events stream to the
platform, and the session is closed with a success/failure outcome when the
run finishes (or `timeout` if the time limit is hit — exit code 4). Progress
messages go to stderr so stdout stays parseable with `--output-format json`.

Headless mode requires authentication and a detectable project — it exits
with an error instead of degrading to an untracked run. If your organization
has enabled LLM gateway telemetry, headless runs route Claude's Anthropic API
traffic through the local gateway automatically (see below).

## LLM Gateway

`crewkit code --llm-gateway` starts a local proxy on 127.0.0.1 and points the
spawned Claude Code process at it (`ANTHROPIC_BASE_URL` is set on the child
process only). The gateway captures per-request telemetry — model, token
usage (including cache tokens), duration, stop reason, status — and uploads
it to the platform in batches.

Enablement rules (all must hold):

- The organization has LLM gateway telemetry enabled (org setting)
- The session is not marked `--sensitive`
- The gateway was requested: `--llm-gateway`, or implicitly by headless mode

Privacy:

- Request/response bodies are uploaded only when the organization's capture
  mode is `full`, and are always secret-redacted first. Otherwise only
  metadata is sent (null bodies).
- Local logs in `~/.crewkit/logs/gateway-*.log` follow the same body rules,
  are created owner-only (0600), and are pruned after 7 days.
- Upload failures are logged and dropped (bounded in-memory queue, no
  retries) so a flaky network never blocks your session.

`--llm-gateway-port <PORT>` overrides the default ephemeral port. The gateway
is skipped under Bedrock/Vertex routing and in no-auth/offline mode.

## Privacy & Data Handling

Built for teams that have to answer "where does our data go" — including
compliance regimes like Quebec's Law 25:

- **What leaves your machine**: session telemetry (events, timing, token
  usage, cost, outcomes) is sent over HTTPS to your organization's crewkit
  account. Hook events are sanitized before upload.
- **Content capture is org-controlled**: request/response bodies are captured
  only when your organization's capture mode is `full`, and are
  secret-redacted first. Otherwise only metadata is recorded.
- **Sensitive sessions**: `crewkit code --sensitive` excludes a session's
  content from capture, search indexing, and gateway telemetry.
- **Audit trail**: every session records the exact version of every agent
  that ran — attribution you can show an auditor.
- **Signed releases**: binaries are signed and checksummed; the auto-updater
  verifies signatures against keys compiled into the CLI and halts on any
  mismatch. The install script verifies SHA256 checksums.
- **Update check**: one unauthenticated request to GitHub's public release
  list, at session start and at most hourly while a session is open, with your
  IP address and the crewkit version. Turn it off with
  `CREWKIT_NO_AUTO_UPDATE=1`. `crewkit update` makes the same request.
- **Crash reporting**: error reports go to Sentry by default; disable with
  `CREWKIT_NO_TELEMETRY=1` (or the standard `DO_NOT_TRACK=1`).

## Session Resume

Continue where you left off:

```bash
crewkit code -c                    # Continue most recent session
crewkit code -r                    # Pick a session to resume
crewkit code -r abc123             # Resume specific session
crewkit code -r abc123 --fork-session  # Fork into new session
```

## Platforms

| Platform | Architecture | Status |
|----------|--------------|--------|
| macOS | Apple Silicon (arm64) | Supported |
| macOS | Intel (x64) | Not yet available — [open an issue](https://github.com/karibew/crewkit-cli/issues) if you need it |
| Linux | x64 | Supported |
| Windows (WSL) | x64 | Supported — use the Linux build |
| Windows (native) | x64 | Paused at 0.4.1 |

## Configuration

crewkit auto-detects your project from git remotes and registers it on first `crewkit code`. For manual configuration:

```bash
crewkit init                                      # Pin the org/project mapping locally
crewkit project create "My Project" --org acme   # Register a repository project server-side
crewkit init --workspace                          # Create and register a multi-repo workspace project
```

For a single repository, `crewkit init` writes `.agent/config.yml` to pin the
detected mapping locally. It does not register a server-side project, including
when run with `--yes`. `crewkit project create` is the prompt-free registration
path for CI and BYOC installs; pass an explicit organization slug or ID with
`--org`. When run in a repository, it also sends the detected origin remote.
Workspace initialization remains separate: `crewkit init --workspace` creates
and registers a workspace project.

## Global Flags

| Flag | Description |
|------|-------------|
| `--no-color` | Disable colored output |
| `--plain` | Use ASCII-only output (no Unicode) |
| `-h, --help` | Show help for any command |
| `-V, --version` | Show version |

## Environment Variables

| Variable | Description |
|----------|-------------|
| `CREWKIT_API_URL` | API endpoint override (local development and testing). Scheme, host, port and path only — userinfo (`https://user:pass@host`), query and fragment are stripped, and a value that is not a URL with a host is refused |
| `CREWKIT_TOKEN` | Access token for CI/scripts (takes precedence over stored login) |
| `CREWKIT_WEB_URL` | Web/dashboard URL override (local development and testing) |
| `CREWKIT_REPOSITORY_ID` | Explicit repository ID for `crewkit code` (skips detection/linking) |
| `CREWKIT_ENV` | Environment tag for error reporting (default: production) |
| `NO_COLOR` | Disable colored output |

## Links

- [Website](https://crewkit.io)
- [Documentation](https://crewkit.io/docs)
- [Installation Guide](docs/installation.md) · [Authentication](docs/authentication.md) · [FAQ](docs/faq.md) · [Troubleshooting](docs/troubleshooting.md)
- [Install Script](https://crewkit.io/install.sh)
- [Changelog](https://github.com/karibew/crewkit-cli/releases)

## Contributing

This repository hosts crewkit CLI releases, documentation, and the issue
tracker. Found a bug or have a feature request? See
[CONTRIBUTING.md](CONTRIBUTING.md) — bug reports with `crewkit lsp doctor`
or `--debug` output are especially useful.

## License

The crewkit CLI is proprietary software distributed as native binaries. Your
use of the CLI and the crewkit platform is governed by the
[Terms of Service](https://crewkit.io/terms).
