# agenteca-copilot

The Agenteca plugin for **GitHub Copilot CLI**. It adds the `/agenteca:hub` command and connects to the hosted Agenteca MCP server, so you can search, inspect, install, update and remove AI agent packages without leaving the tool.

Agenteca is a catalog and manager for agent packages: skills, agents, commands, hooks and MCP servers, installed from git repositories into Claude Code, Codex, GitHub Copilot and Cursor. Packages follow the OpenAPM format.

## Install

```bash
copilot plugin marketplace add agenteca/agenteca-copilot
```

```bash
copilot plugin install agenteca@agenteca
```

## Use

| Command                                        | What it does                                               |
| ---------------------------------------------- | ---------------------------------------------------------- |
| `/agenteca:hub search <words>`                 | Search the catalog                                         |
| `/agenteca:hub info <package>`                 | Show what a package contains before installing it          |
| `/agenteca:hub install <package>`              | Install, after showing the plan and getting your agreement |
| `/agenteca:hub update [package]`               | Update                                                     |
| `/agenteca:hub remove <package>`               | Remove the package and its files                           |
| `/agenteca:hub list`, `/agenteca:hub outdated` | Installed packages, available updates                      |
| `/agenteca:hub audit`                          | Checks again what is installed: known traps, lost files    |
| `/agenteca:hub login`, `/agenteca:hub spaces`  | Your company's private space: sign in, see what it accepts |

Copilot CLI names plugin skills after the plugin: the command is `/agenteca:hub` (`/hub` alone is not found). You can also just ask, for example "find a skill that reviews pull requests".

## What this plugin connects to, runs and writes

Nothing here is hidden; this section lists all of it.

- **It connects to one remote MCP server, which only reads.** Searching and reading packages goes through the Agenteca MCP server at `https://agenteca.org/mcp` (`catalog_search`, `package_info`, `catalog_uses`, `catalog_packs`). Nothing is started on your computer for that.
- **It runs `ahub` only to install, update or remove, and to read the private space of your company, and only with your approval.** The skill has Copilot CLI run `npx -y @agenteca/cli@0.19.0 …` in your project: `npx` downloads that exact version of [`@agenteca/cli`](https://github.com/Agenteca/agenteca-cli) and `@agenteca/core` from npm (open source, Apache-2.0). Copilot CLI asks you before each command; the skill first shows the plan (`--dry-run`) and applies it only after you agree. Installing needs Node.js 22 or later and [Git](https://git-scm.com/downloads) on the computer; searching and reading do not.
- **It fetches the git repositories of the packages you install.** `ahub` clones them with `git`. No code from a package is executed during installation.
- **It writes files in your project, after you agree.** Installing a package writes that package's agents, skills, commands, hooks and MCP server entries into your project, plus `apm.yml` and `apm.lock.yaml`. Every write is listed in a plan first, and a file you edited by hand is never overwritten without a separate agreement.
- **What it sends, and to whom.** The hosted MCP server receives your searches and the names of the packages you read. `ahub` contacts npm, the git hosts of the packages you install and the Agenteca catalog; when a package listed there is installed, updated, removed or fails to install, it tells the catalog the package name, its version (not for a removal), the target tool and, for a failure, the reason from a short fixed list, never the error message: no identifier, no IP address kept, nothing about your project. The first time, it explains this and sends nothing. To turn it off: `ahub config set install-count off` (or `DO_NOT_TRACK=1`). Details: [agenteca.org/privacy](https://agenteca.org/privacy).
- **It asks for no credentials.** Access to private repositories relies on your existing git configuration. If you sign in for the private space of your company (`/agenteca:hub login`, with a code that you enter yourself on GitHub, on agenteca.org for the Google or Microsoft account of your company, or on the site of your company), `ahub` keeps that sign-in on your computer and sends it only to that server, which records who read or installed which extension of the space.
- **It has no hooks.** The plugin itself contains one skill and the declaration of the hosted MCP server.

To search, read and install through MCP tools from your own computer instead, use the local server [`@agenteca/mcp`](https://github.com/Agenteca/agenteca-mcp).

Each package is scanned before installation (invisible Unicode, download-and-execute commands, and similar patterns). A package with a critical finding cannot be installed from the agent. The scan catches known tricks; it does not prove a package is safe, so read what you install.

## What is in this repository

| File                              | Role                                                              |
| --------------------------------- | ----------------------------------------------------------------- |
| `plugin.json`                     | Manifest in the Agent Plugins standard                            |
| `.github/plugin/marketplace.json` | Marketplace in the Copilot CLI format                             |
| `skills/hub/SKILL.md`             | The `hub` skill                                                   |
| `mcp.json`                        | Declaration of the hosted MCP server (`https://agenteca.org/mcp`), Agent Plugins 1.0 format |
| `.mcp.json`                       | Same declaration, for versions of Copilot CLI that read the older layout |

## Status

Version 0.3.24. Searching and reading go through `https://agenteca.org/mcp`; installing runs `@agenteca/cli` 0.19.0. `plugin.json` validates against the official Agent Plugins 1.0.0 schema, and `scripts/validate.mjs` passes.

Tried on 21 December 2026 in Copilot CLI 1.0.129, with the commands under Install: the plugin installs with 1 skill, `copilot skill list` shows `hub`, `copilot mcp list` shows the `agenteca` server, which connects and offers its 3 tools, and `/agenteca:hub` is offered as a command. Not tried: a conversation with a model, which needs a Copilot subscription.

## Development

```bash
node scripts/validate.mjs
```

## License

Apache-2.0.
