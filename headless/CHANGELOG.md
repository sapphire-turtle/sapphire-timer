# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.0](https://github.com/sapphire-turtle/sapphire-timer/compare/v0.4.1...v0.5.0) - 2026-12-06

### Added

- [**breaking**] sync without the Sapphire Bridge

## [0.4.1](https://github.com/sapphire-turtle/sapphire-timer/compare/v0.4.0...v0.4.1) - 2026-11-21

### Other

- update Cargo.lock dependencies

## [0.4.0](https://github.com/sapphire-turtle/sapphire-timer/compare/v0.3.0...v0.4.0) - 2026-11-20

### Added

- An install script in this repository, `install/install.sh` (`install/install.ps1` on Windows), installs the CLI from the latest release. It checks each download against the SHA-256 GitHub records for it and, when minisign is on the PATH, against its signature by sapphire-turtle's key; `--require-signature` (`-RequireSignature`) fails instead of warning when minisign is missing. It no longer installs sapphire-bridge along with it.

### Changed

- **Breaking:** sapphire-framework 0.29.1 and corundum-framework 0.13. The IPC handshake's API version is 7, so this release's CLI and MCP server talk only to an app server of this release. Times are jiff's, not chrono's, which is unmaintained (RUSTSEC-2026-0543).

## [0.3.0](https://github.com/sapphire-turtle/sapphire-timer/compare/v0.2.1...v0.3.0) - 2026-11-06

### Changed

- **Breaking:** sapphire-framework 0.28 and corundum-framework 0.11. `update` installs only a release file signed with sapphire-turtle's key: it fetches the file's `<file>.sig` from the same release and refuses a file without one, or whose signature does not match (sapphire-turtle/sapphire-framework#402).
- Each release file — the bare binaries for servers, the install script and `cargo binstall` — comes with its `<file>.sig`, made with sapphire-turtle's minisign key, which `update` checks (sapphire-turtle/sapphire-framework#402).

## [0.2.1](https://github.com/sapphire-turtle/sapphire-timer/compare/v0.2.0...v0.2.1) - 2026-11-04

### Fixed

- On Windows, `service install` no longer fails with "access is denied": the service is now a logon task for the installing user, which needs no administrator (sapphire-framework 0.27.1, corundum 0.9.1, sapphire-turtle/corundum-framework#105) ([#35](https://github.com/sapphire-turtle/sapphire-timer/pull/35))

## [0.2.0](https://github.com/sapphire-turtle/sapphire-timer/releases/tag/v0.2.0) - 2026-11-03

### Added

- **Breaking:** one desktop binary that runs the CLI too; headless, cli and server crates

### Changed

- **Breaking:** sapphire-framework 0.24. HTTP clients (`/mcp`) authenticate with API keys kept in the workspace (`<root>/.sapphire-timer/api_keys/`), managed with `sapphire-timer api-key list|add|retire|restore|rotate` (`external-device` is a hidden alias for this release). Each API key gets a timer of its own over HTTP, as each external device did. Every key has a profile: the workgroup's existing external-device tokens keep working but become **read-only**, so they may call only the reading tools (`timer_status`, `preset_list`, `log_list`, …) and can no longer start a timer; give such a client a new key, `sapphire-timer api-key add <name> --profile read-write`. Update `sapphire-bridge` together with the timer.
- **Breaking:** the `workgroup`, `device` and `embedding` subcommands are gone: use `sapphire-bridge workgroup|device|embedding`.
- **Breaking:** sapphire-framework 0.26: `workspace init` and `select` without a directory use the app's default workspace, `<data dir>/workspaces/default`, not the current directory; pass `.` for the old behaviour.

### Fixed

- name each edition's releases, so update installs its own file

## [0.1.0](https://github.com/sapphire-turtle/sapphire-timer/releases/tag/v0.1.0) - 2026-10-25

### Added

- *(desktop)* a desktop app on the framework's shell, Timers a placeholder
- [**breaking**] rebuild sapphire-timer on sapphire-framework 0.20, with timers over MCP
- preset-based timer on sapphire-framework

### Other

- release with release-plz
- Merge pull request #17 from sapphire-turtle/docs/mcp-any-client
- update to sapphire-framework 0.22
- note that any MCP client works, not only sapphire-agent
- unify the tagline — built on sapphire-framework, human-agent collaboration
