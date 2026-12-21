# Changelog

All notable changes to Skill Manager. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/). The release workflow uses the section for a version as its GitHub release notes.

## [Unreleased]

## [0.6.3] - 2026-12-21

### Added

- Extension agents can declare `duplicates: user-dir-first` and `excludes: <settings.json>`. Agents that also scan a shared directory (such as `~/.agents/skills`) now report same-name copies there as shadowed instead of loaded twice, and write `-skills/<name>` into their JSON settings file to switch off skills they do not want, the same way built-in `pi` does.

### Fixed

- When a CLI-owned skill reaches a reader agent through a shared directory (for example `~/.agents/skills` written for Codex) or is ensured there in the same sync, `skm sync` now unlinks any stale store symlink left in the reader's own skills directory instead of shadowing the CLI copy and triggering a startup collision warning.

## [0.6.2] - 2026-11-18

### Fixed

- The app no longer lists a store skill under **Unmanaged** with an `skm` tag. Refresh now reloads the store list as well as the hosts, so a skill added with the CLI while the app is open shows under **Store** after Refresh. A host link into the store also always counts as a store skill, even before the store list catches up.

## [0.6.1] - 2026-11-18

### Added

- Hosts can be parked. A host with `enabled: false` under `hosts:` stays in config.yaml with its rules, but skm skips it everywhere: no ssh probe, no sync, no backup, and its last probe no longer counts in plugin drift (the red `2×` on skills), coverage (`3 / 15` becomes `3 / 12`) or pending changes. Switch it with `skm host off <host>` and `skm host on <host>`, or with the switch in front of each host in **Settings → Hosts**. After switching a host back on, run `skm sync` to catch it up. The hub (the host without `ssh`) cannot be parked. `skm config --json` lists parked hosts in `hostDetails` with `enabled: false`; `hosts` lists only the enabled ones.

## [0.6.0] - 2026-11-02

### Added

- Upstreams can come from a skill registry, not only from a git repo. An extension defines a source under `sources:` with two shell commands: `latest` prints the newest version of a skill, and `fetch` downloads a version into `$OUT`. An upstream names it with `source: <id>` plus the params the source needs (for example `namespace:`), and may pin a version with `ref:`. `skm upstream`, `skm upstream update`, the TUI and the app show these skills with the same states, backups and lock as git upstreams, each skill at its own version. skm keeps downloaded versions in `~/.skm/cache/sources/`, so `--cached` runs no command. `skm extensions` and **Settings → Extensions** list each extension's sources.

### Changed

- `~/.skm/upstreams.lock.json` is now version 2: an entry's `commit` is named `rev`, because a source's version is not a commit. skm reads version 1 files and writes version 2 on the next update. Warning: skm 0.5 cannot read a version 2 lock, so after an update with 0.6, going back to 0.5 needs `skm upstream adopt` again. `skm upstream --json` names `base.rev` and `target.rev` the same way, and adds `kind`, `source` and a per-skill `target`.
- The Codex desktop app (ChatGPT.app) is part of the built-in codex agent, not the built-in extension `chatgpt-desktop`. The app labels it "Codex desktop app (ChatGPT.app)". Version checks, app updates and its bundled plugins work as before.

### Removed

- Extensions can no longer declare `apps:`, and config.yaml no longer reads `disabledExtensions`. An extension file with `apps:` loads with a warning, and skm ignores that list. To turn an extension off, move its file out of `~/.skm/extensions`. **Settings → Extensions** lists the files with their warnings and errors, without switches.
- Extensions can no longer declare `tools:` for `skm harness` to check and update. `skm harness`, the TUI hosts view and the app's Agent CLIs section show only the agent CLIs and desktop apps. A file that still has `tools:` loads with a warning in `skm extensions` and in **Settings → Extensions**; skm ignores that list, and the file's agents and apps still load.

### Fixed

- Switching a plugin that is not under `plugins:` yet (in the app, or with `skm scope --plugin`) could switch it off on a host skm had never probed. The first switch copies where the plugin is enabled today, and a host with no probe result added no cells, so the next apply there disabled it. skm now refuses that switch and names the hosts to probe first (`skm status <host>`).

## [0.5.5] - 2026-11-01

### Added

- The TUI shows the upstream state of each skill: a mark in the skills list (`↑` update available, `✎` edited locally, `≠` unknown base, `✗` gone upstream), and the repo, version and upstream commits in the detail panel. `u` updates the selected skill and `U` updates every skill with a new version, backup first; a copy you edited is overwritten only after its own prompt. The TUI checks the local mirrors when it starts, then fetches; `r` checks again.
- The TUI hosts view starts with the agent CLIs: the newest version of each agent CLI, desktop app and extension tool, and the hosts that are older. Each agent row shows that host's version. `H` runs every CLI's own update on every reachable host after a prompt, as `skm harness update` does.
- The TUI hosts view lists each host's findings (shadowed copies, stale plugin caches, the same skill twice, …): one summary line per host, and `f` lists them all.
- The TUI plugins view lists every host × agent that can load plugins, with each cell's state and the change the next apply makes (`will enable`, `will disable`). `m` moves into the cells and space switches one on or off in `config.yaml`, as the app's switches do. Plugins under `plugins:` that no host has yet are listed too.

## [0.5.4] - 2026-11-01

### Fixed

- When the app's upstream check failed at launch (for example, the installed `skm` CLI was older than 0.5.3, or `config.yaml` had an error), the Skills view showed no upstream information until the app restarted. Refresh (⌘R) now checks the upstreams again, and a check you start that fails shows an error.
- `skm upstream` printed every skill a repo has but `config.yaml` does not track, on one line. For a repo like bytedcli that was 266 names. It now prints the count and three examples when there are more than three; `skm upstream --json` still lists every name.

## [0.5.3] - 2026-11-01

### Added

- Skills can track the git repo they came from. Declare it under `upstreams:` in `config.yaml`, or run `skm upstream adopt <name> --repo <url>`; adopt also finds which upstream commit each store copy equals. `skm upstream` shows each skill's state (current, update available, edited locally) and the upstream commits since your version. `skm upstream update` backs up, writes the new version into the store and records it; it does not overwrite a copy you edited unless you pass `--force`. Then `skm sync` copies it to every host.
- The app shows the upstream state of each skill in the Skills view, with an Updates filter, an update button for all of them, and the upstream commits since your version in the detail panel. The app checks the upstreams when it starts.

## [0.5.2] - 2026-11-01

### Changed

- The desktop app downloads an update over 4 connections at once. Through a proxy, one connection ran anywhere from 3 KB/s to 3 MB/s, and the 142 MB update took 9 min 38 s; now it takes 35 to 60 s. A connection under a quarter of the speed of the others is reopened, and at the end the idle connections take over the bytes a slow one has left. A server that ignores range requests gets one plain request.

### Fixed

- Old update downloads no longer pile up (about 140 MB each). The app deletes the downloads of versions it has already installed when it starts.

## [0.5.1] - 2026-11-01

### Added

- Homebrew tap: `brew install --cask skill-manager` for the app, `brew install skill-manager-cli` for the CLI (after `brew tap jokerlin/tap` and `brew trust jokerlin/tap`). Each release updates the tap.

### Fixed

- The TUI Plugins list shows long versions whole: a 13-character version such as `26.1027.51404` lost its first digit.

## [0.5.0] - 2026-11-01

### Added

- TUI Plugins view (key `2`): every plugin with its version on each host × agent, drift in red, and `u` to update a plugin on every host (marketplace refresh, then plugin update; backup first when that setting is on).
- TUI skills list has an "enabled on" column with the same phrase as the app (`Everywhere`, `Only studio`, `All but Pi`, `5 of 9`).

### Changed

- The TUI sync view is now the changes view (key `4`). Its tab shows how many changes are pending, and `s` (from any view) or Enter (in the changes view) applies them after a confirm.
- The app and the TUI share one implementation for the "enabled on" phrase and for picking the newest plugin version.

### Fixed

- The TUI lays itself out again when the terminal is resized.
- TUI lines no longer wrap or draw over each other: the skills list keeps its width, the header and footer stay one line each (hosts that do not fit show as `+N`), and a skill detail taller than its panel is cut at the border.

## [0.4.3] - 2026-11-01

### Added

- The standalone `skm-darwin-*` CLI binaries are signed with the Developer ID and notarized, so a copy downloaded with a browser runs without a Gatekeeper prompt.

### Changed

- Releases build the arm64 and x64 apps in parallel.

## [0.4.2] - 2026-11-01

### Changed

- The desktop app checks for updates once each time it starts, instead of every 6 hours. Check by hand from About.

### Fixed

- An update download that receives no data for 60 seconds is abandoned and deleted, instead of staying at "downloading" forever after a dropped connection.

## [0.4.1] - 2026-11-01

### Added

- The macOS app is signed with a Developer ID and notarized by Apple. It opens without a trip to System Settings → Privacy & Security.
- A signed app installs an update only if the new app's code signature verifies and has the same Team ID.

## [0.4.0] - 2026-11-01

First public release.

### Added

- Desktop app (Electron) with Skills, Plugins and Hosts views, a pending-changes bar, settings, a command palette, and English and Simplified Chinese.
- `skm harness` and `skm harness update`: agent CLI, desktop app and tool versions on every host, and their updates.
- `skm plugin update`: update plugins whose versions drift across hosts, including plugins that ship with the ChatGPT desktop app.
- Extensions: YAML files in `~/.skm/extensions/` add agents, desktop apps and update tasks.
- Self-update from GitHub Releases with an Ed25519-signed manifest and SHA-512 checks.
- Release workflow with build provenance attestations and `SHA256SUMS`.

[Unreleased]: https://github.com/jokerlin/skill-manager/compare/v0.6.3...HEAD
[0.6.3]: https://github.com/jokerlin/skill-manager/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/jokerlin/skill-manager/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/jokerlin/skill-manager/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/jokerlin/skill-manager/compare/v0.5.5...v0.6.0
[0.5.5]: https://github.com/jokerlin/skill-manager/compare/v0.5.4...v0.5.5
[0.5.4]: https://github.com/jokerlin/skill-manager/compare/v0.5.3...v0.5.4
[0.5.3]: https://github.com/jokerlin/skill-manager/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/jokerlin/skill-manager/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/jokerlin/skill-manager/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/jokerlin/skill-manager/compare/v0.4.3...v0.5.0
[0.4.3]: https://github.com/jokerlin/skill-manager/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/jokerlin/skill-manager/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/jokerlin/skill-manager/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/jokerlin/skill-manager/releases/tag/v0.4.0
