# Changelog

## [Unreleased]

## [0.3.27] - 2027-01-01

### Fixed

- With `ahub` 0.19.3: when the catalog is down or overloaded, it is said so within 15 seconds, no longer as a search without result.

## [0.3.26] - 2027-01-01

### Fixed

- `ahub` 0.19.2: removing a package now removes its MCP servers whatever their name, and a hostile address no longer holds up the command.

## [0.3.25] - 2027-01-01

### Fixed

- `ahub` 0.19.1: some online services (PostHog, for example) gave an address that only Claude Code could read, and now work in the other assistants; when a service needs the address of your own server or a key, `ahub` says which one. A package that the catalog withdrew is named when you add or update something.

## [0.3.24] - 2027-01-01

### Added

- `/hub audit`, or “check what I have installed”: looks again at the extensions already installed, with `ahub` 0.19.0. It says which ones hold a known trap or were withdrawn from the catalog, and which files changed or are missing. It changes nothing.

## [0.3.23] - 2027-01-01

### Changed

- Uses `ahub` 0.18.0, which can also install for Windsurf, Kiro, Zed, Cline and every other assistant that reads the shared folder `.agents/skills`. What an assistant does not get from a package is now said once, in plain words.

## [0.3.22] - 2027-01-01

### Changed

- `ahub` 0.17.0: the security check now blocks an extension that sends your passwords or access keys to the internet, or that asks the assistant to hide something from you right next to a dangerous order. Until now it only gave a warning.

## [0.3.21] - 2027-01-01

### Fixed

- Runs `ahub` 0.16.1: GitHub Copilot sees the MCP servers installed for it in a project that also uses Claude Code, and once an extension is installed, `ahub` gives an example of what you can now ask.

## [0.3.20] - 2026-12-31

### Security

- Runs `ahub` 0.15.1: a hook of an extension is never installed without its arguments (`bash` alone runs what the assistant sends it). The next update of a project takes such hooks out.

## [0.3.19] - 2026-12-31

### Changed

- Runs `ahub` 0.15.0: the plan says in plain words what will not be installed, such as the hooks that start a script of the extension, and an extension that calls its own skills, agents or commands by its name finds them once installed.

### Fixed

- The README says everything `ahub` counts: since its version 0.14, also the packages removed and the installs that fail, not only the installs. Nothing changes in what is sent.

## [0.3.18] - 2026-12-30

### Fixed

- On a computer without Git, `ahub` 0.14.1 says so, instead of `spawn git ENOENT`, and the skill tells the assistant what to do: point to the download page of Git, and install nothing itself. The README says what installing needs: Node.js 22 or later, and Git.

## [0.3.17] - 2026-12-29

### Changed

- Runs `@agenteca/cli` 0.14.0, which also counts, anonymously, the installations that fail and the extensions that are removed. The skill says that its one-time note can come after one of these too.

## [0.3.16] - 2026-12-29

### Added

- Private spaces also open with the Google or Microsoft account that a company gives: the skill offers it when agenteca.org does (`ahub` 0.13.0).

## [0.3.15] - 2026-12-28

### Added

- The site that a company has for itself: when you give its address, the assistant signs you in there, with a code that you enter on that site, and its extensions are then searched and installed like the others (`ahub` 0.12.0).

## [0.3.14] - 2026-12-28

### Added

- The private space of your company: `/agenteca:hub login` signs you in with a code that you enter on GitHub, and `/agenteca:hub spaces` shows what the space lets you install. The extensions of the space are then searched, installed and updated by name, like the others (`ahub` 0.11.0).

## [0.3.13] - 2026-12-27

### Fixed

- Two packages with a skill, a command or an agent of the same name install together: the second one gets another name (`setup` becomes `kit-setup`), and the plan says so (`@agenteca/cli` 0.10.2). Until now the second one was refused.

## [0.3.12] - 2026-12-26

### Added

- `/hub install <name>@<server>` takes a package from the private catalog of a server you added to `ahub`, once signed in to it from a terminal: `ahub login --registry <server>` (`@agenteca/cli` 0.10.1).

### Fixed

- Packages kept in a private repository install with the sign-ins that git has already saved on the computer. When there is none, the message says what to do.
- Repositories in a GitLab subgroup, in Azure DevOps or on a Bitbucket server of a company were not found.

## [0.3.11] - 2026-12-26

### Changed

- Packs by profession: `/hub install pack:<name>` can take only the extensions you choose in a pack, and connects only the software you ask for (`@agenteca/cli` 0.9.0).

## [0.3.10] - 2026-12-26

### Fixed

- In a project received from someone else, the plan lists the programs and online services that are not on this computer yet; it said they were already installed (`@agenteca/cli` 0.8.6).

## [0.3.9] - 2026-12-26

### Fixed

- The files that a skill or a command names outside its own folder are installed with it, in `.agents/shared/` (`@agenteca/cli` 0.8.5).

## [0.3.8] - 2026-12-26

### Changed

- Works in a project where the `apm` tool of Microsoft (1.0) has run, and installs the license of a skill next to it (`@agenteca/cli` 0.8.4).

## [0.3.7] - 2026-12-25

### Changed

- The first installation of a package is faster: only the folder it needs is downloaded, not the whole git repository (`@agenteca/cli` 0.8.3).

## [0.3.6] - 2026-12-24

### Fixed

- The plan shown before an installation names the tools that receive the package, not every tool of the project (`@agenteca/cli` 0.8.2).
- The skill also shows the warnings of `ahub` with the plan.

## [0.3.5] - 2026-12-24

### Added

- Packs by profession: the skill shows them with `catalog_packs` and installs a whole pack with `add pack:<name>`, after its plan.

### Fixed

- `update` and `remove` accept the names of the catalog (`pdf@agenteca`): the skill runs `@agenteca/cli` 0.8.1. With 0.4.2 they answered "is not a direct dependency of this project".
- Installing, updating or removing a package for one tool no longer removes the other packages from the other tools.

## [0.3.4] - 2026-12-21

### Fixed

- The command is `/agenteca:hub`: Copilot CLI names plugin skills after the plugin, and `/hub` alone is not found. The skill and the README say so.

### Changed

- The README records what was tried in Copilot CLI 1.0.129: installation, the `hub` skill, the connected MCP server and its 3 tools, and the `/agenteca:hub` command.

## [0.3.3] - 2026-12-20

### Fixed

- The hosted Agenteca MCP server is declared in `mcp.json` at the plugin root, in the Agent Plugins 1.0 format (`$schema`, `streamable-http`): with an Agent Plugins `plugin.json`, Copilot CLI reads only that file. `.mcp.json` stays for older versions.

## [0.3.2] - 2026-12-20

### Changed

- The skill runs `@agenteca/cli` 0.4.2: the catalog's descriptions come in the language of ahub when they are translated, and `curl … | sh` in the documentation of a package is only a warning, so official skills that show the installer of their tool can be installed.

## [0.3.1] - 2026-12-19

### Changed

- The skill runs `@agenteca/cli` 0.2.5: reading a package of the Agenteca catalog takes well under a second, from the files the catalog indexed, with no clone.

## [0.3.0] - 2026-12-13

### Changed

- Searching and reading packages go through the hosted Agenteca MCP server, `https://agenteca.org/mcp` (read only: `catalog_search`, `package_info`, `catalog_uses`): nothing is started on the computer for that. Installing, updating and removing run `npx -y @agenteca/cli@0.2.4 …`, which Copilot CLI asks the user to approve, after the skill has shown the plan.
- The README says what is sent to whom: the searches to the hosted server, and the anonymous install counts of `ahub` (they used to say that nothing was sent).

## [0.2.0] - 2026-12-13

### Added

- `/hub` with no argument opens the catalog (`catalog_browse`), shown as an interactive view in hosts that support MCP Apps.

### Changed

- The `hub` skill lists OpenCode (`opencode`) among the tools to install for.
- `/hub` knows that the official catalog works with no setup, and shows results as short cards with the web page of each package. Starts `@agenteca/mcp` 0.2.0.

## [0.1.0] - 2026-11-14

### Added

- `hub` skill (`/hub search|info|install|update|remove|list|outdated`).
- Declaration of the `agenteca` MCP server, pinned to an exact version.
- Marketplace file in the tool's native format.
