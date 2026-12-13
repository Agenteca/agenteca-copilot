# Changelog

## [Unreleased]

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
