<p align="center">
  <img src="https://raw.githubusercontent.com/njiedev/gu/main/site/assets/readme-banner.gif" alt="gu: turn local CLI tools into MCP tools" width="100%">
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@njiedev/gu"><img src="https://img.shields.io/npm/v/@njiedev/gu?color=2b2b2f&label=npm" alt="npm version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-2b2b2f" alt="Apache-2.0 license"></a>
  <img src="https://img.shields.io/badge/MCP-server-2b2b2f" alt="MCP server">
  <img src="https://img.shields.io/badge/Claude_Code-plugin-2b2b2f" alt="Claude Code plugin">
</p>

**Wrap your scripts and command-line tools as local MCP tools for Claude Code, Codex, and other MCP clients.**

gu wraps local CLI tools and scripts behind a single MCP server. A short `gu.yaml` file defines how to install, call, and test each tool. gu copies the tool into an isolated environment, runs its smoke test, and registers the MCP server with Claude Code and Codex so any project session can call it.

Everything runs locally on macOS and Linux; nothing is uploaded to a registry.

## Install

**In Claude Code**, install the plugin:

```
/plugin install gu --marketplace njiedev/gu
```

On Claude Code versions older than 2.1.275, run `/plugin marketplace add njiedev/gu` and then `/plugin install gu@gu`. The plugin starts gu's MCP server and teaches Claude when and how to publish your tools, so you can just say "publish ~/code/my-tool". It needs Node 20 or newer.

**Anywhere else** (Codex, other MCP clients, or your own terminal):

```sh
npm install -g @njiedev/gu     # needs Node 20 or newer
```

Or build a single binary from source with [Bun](https://bun.sh):

```sh
git clone https://github.com/njiedev/gu && cd gu && bun install && bun run build
# then move dist/gu somewhere on your PATH and keep it there
```

You'll also need:

- **Claude Code and/or Codex.** gu connects to whichever is installed. Any other MCP client can launch `gu serve`.
- **uv** for Python tools, and **Node.js with npm** for Node tools.
- **git** for `gu install github.com/…`.

## Quickstart

1. **Publish a tool.** Tell your agent "publish ~/code/my-tool with gu". It runs `gu publish`, writes `gu.yaml`, and installs the tool.
2. **Register the MCP server.** After the first install, gu registers itself with Claude Code (and Codex, if installed). When run interactively in a terminal, it asks before editing configs.
3. **Use it from any session.** Open a new agent session and ask for the task normally; the agent calls the registered MCP tool.
4. **Commit `gu.yaml` and `.gu/test/`.** Then another machine can run `gu install github.com/<owner>/<repo>`.

## Example

A color-matching script, after `gu publish`:

```yaml
name: color-match
version: 1
description: Match one image's colors to another
use_when: The user wants an image to look like a reference image
platforms: [macos, linux]
install: { python: "3.12", pip: "." }
tools:
  - name: match
    run: color-matcher
    args:
      source: { type: path, flag: "-s" }
      reference: { type: path, flag: "-r" }
    returns: Writes <source>_matched.png next to the source image
test:
  run: color-matcher -s .gu/test/a.png -r .gu/test/b.png
  expect: { exit_code: 0, file_exists: ".gu/test/a_matched.png" }
```

In Claude Code, from any project: *"Make beach.png match the colors of sunset.png"*. The agent calls `color-match__match`, and gu returns the output, the files the tool wrote, and the images themselves so the agent can look at them.

## Commands

| Command | What it does |
|---|---|
| `gu publish` | Use the existing `gu.yaml`, or get one written, then install, test and connect. Exit code 2 means the card isn't written yet. |
| `gu publish --redraft` | Ignore the existing `gu.yaml` and write a new one. |
| `gu publish --agent` | Have your agent write the card even when an API key is set. |
| `gu publish --yes` | Don't ask for confirmation (for agents). |
| `gu install <folder>` | Install and test a folder that already has a `gu.yaml`. |
| `gu install github.com/<owner>/<repo>[@ref]` | Clone a repo (optionally at a branch, tag or commit), show what will run, and install every card in it. Add `--yes` to skip the question. |
| `gu uninstall <name>` | Remove an installed tool. |
| `gu status` | List installed tools and any problems, including copies older than their source. |
| `gu register` | Connect gu to Claude Code and Codex, or fix an outdated path. Usually automatic. |
| `gu serve` | The local MCP server your agent talks to. You won't usually run this yourself. |

Installed tools live in `~/.gu/tools/`. Set `GU_HOME` to keep them somewhere else.

## How tools run

- **Working directory:** Tools run in the agent's current project directory, so generated files land in the workspace. gu reports created files in the tool response and attaches generated images.
- **Execution limits:** Commands run directly as argument lists (no shell), with stdin closed and a timeout so interactive prompts can't hang a session. Long-running jobs emit progress updates.
- **Isolated installs:** `gu install` copies the tool into `~/.gu/tools/`, sets up its own Python or Node environment, and runs the smoke test in an empty directory before exposing it over MCP. If you edit the source later, `gu status` and tool replies warn that the installed copy is stale.
- **Secrets:** A `gu.yaml` can declare required environment variables. gu prompts once in your terminal, stores values in `~/.gu/secrets.json` (owner-readable only), and passes each tool only the variables it declared.

## Who writes the card

By default, your coding agent does. With no API key set, `gu publish` prints the card-writing rules and exits with code 2. The agent writes the card and runs `gu publish --yes`.

If you'd rather gu wrote cards itself, give it an API model. Claude is the default:

```sh
export ANTHROPIC_API_KEY='your key'
export GU_LLM=anthropic
```

Any OpenAI-compatible service works too: set `GU_LLM=openai-compatible` with `GU_LLM_BASE_URL`, `GU_LLM_API_KEY` and `GU_LLM_MODEL`. This sends a few selected files from the repo to that provider and spends API credits. Installing and serving tools never need a key.

## Safety

gu is not a sandbox. Installed tools run with your permissions, and `gu install github.com/…` runs that repo's install and test commands on your machine. Only install repos you trust. gu never runs `brew` or `apt` itself; it tells you what's missing.

## Development

```sh
bun install
bun run test
bun run typecheck
bun run build:npm   # the Node bundle published to npm
```

## License

Apache-2.0
