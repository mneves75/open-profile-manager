# Changelog

All notable changes to this project are documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.1] - Unreleased

### Security

- Override `ws` to `8.23.0` (the version Remotion `4.0.549` ships) and `cross-spawn` to `7.1.2` in the development-only video toolchain to clear the high and critical npm advisories that failed `Scripts/check_web_video.sh`. A 60-frame `Launch` render passes with the new `ws`.

### Fixed

- Feed `grep -q` in `Scripts/sign-and-notarize.sh` from here-strings instead of pipes, so `set -o pipefail` cannot fail the signing preflight on a SIGPIPE race (shellcheck SC2337).

## [0.2.0] - 2026-11-24

### Added

- Native macOS UI redesign with system Light and Dark appearance support, `#available(macOS 26, *)` Liquid Glass action controls (with semantic macOS 15 fallbacks), spacious quota metric cards, progressive disclosure via a toggleable profile Inspector (`⌥⌘I`), sidebar context menus, a Profile menu with modal-safe keyboard shortcuts (`⌘↩`, `⇧⌘C`, `⌘E`, `⌘⌫`), transient clipboard copy confirmation, inline login/doctor remediation actions, and automatic `ProfileID` slug suggestions in the streamlined profile editor.
- `opm profile edit` CLI command (`--name`, `--home`/`--codex-home`, `--gui-data-dir`, `--clear-gui-data-dir`, `--json`) reusing `ProfileManager.updateProfile`, plus concise help abstracts across all `opm` subcommands.
- Four structural `ast-grep` rules (`no-expanding-tilde-in-path`, `no-account-email-in-adapters`, `no-panel-create-directories`, `no-adapter-standardized-url`) with positive and negative rule fixtures encoding recurring historical defect classes.
- Claude Code project settings (`.claude/settings.json`) enforcing read denies on `~/.codex*/**/auth.json` at both tool and shell-sandbox layers, interactive prompts before release/push/install/branch actions, and optional `claude-gate` Stop verification when installed.

### Changed

- Pin `.nvmrc` to Node `26.13.0` and allow npm 11 or 12 in `video/package.json`, `Scripts/bootstrap.sh`, and `Scripts/check_web_video.sh`.
- Synchronize 149 localized strings in `en-US` and `pt-BR` and prune 14 redundant helper sentences from the native UI.

### Fixed

- Guard `AppModel` profile removals against overlapping saves/mutations, clear removed status entries immediately, move Finder existence checks off `@MainActor`, and show copy feedback only when `NSPasteboard.setString` succeeds.
- Update the development-only video toolchain to Remotion `4.0.544` and `source-map-js` `1.2.2` to clear high-severity npm advisories.

## [0.1.13] - 2026-10-04

### Changed

- Update the development-only video toolchain to Remotion 4.0.523 and ESLint 10.10.0. Sampled frames of all three product videos render byte-identically to Remotion 4.0.505.
- Update the pinned CI actions: `actions/cache` 6.1.0, `actions/deploy-pages` 5.0.1, `anchore/sbom-action` 0.24.2 and `github/codeql-action` 4.38.0.
- Remove the `brace-expansion` overrides, which no longer match any package after the ESLint update.

The app and CLI behave as in 0.1.12.

## [0.1.12] - 2026-10-04

### Fixed

- Remove the directories that a rejected `opm profile add` or native-app profile add or edit created. Previously a profile whose GUI data directory was unsafe, or whose registry update failed, left an empty, unregistered `CODEX_HOME` (and any parent directories created for it) behind. Only directories created by the failed call are removed, and only while empty; existing directories are never touched.

### Security

- Update the video authoring toolchain's `fast-uri` (3.1.8), `brace-expansion` (1.1.21, 2.1.7) and `typescript-eslint` (8.70.1, which drops the unpatched `braces`/`micromatch` chain) to clear seventeen high-severity npm advisories. These are development-only dependencies; the released app and CLI contain no JavaScript.

### Changed

- Require Node 26 for the site and video tooling, matching `.nvmrc`; CI and Pages read the version from `.nvmrc`. Node 26 enters long-term support on 2026-10-28.

## [0.1.11] - 2026-09-23

### Security

- Reject profile, GUI data, launcher and registry directories on volumes that ignore file ownership. On such a volume every local user appears to own every file, so the owner-only check could accept a `CODEX_HOME` that other users can open. `opm doctor` now reports these directories as failures with a specific message.

### Changed

- Remove dated model references from the agent instructions and document how `CLAUDE.md` and `AGENTS.md` load for contributors.

## [0.1.10] - 2026-09-15

### Fixed

- Reject profile paths longer than 1,023 bytes before Foundation standardizes them. Foundation truncates longer paths to 1,024 bytes (observed on macOS 15, and for partly existing paths on newer systems), and profile-editor tilde expansion could silently store a parent directory of the entered path. Registries with profile paths over 1,023 bytes now fail validation instead of resolving to a truncated directory.
- Cancel a superseded native refresh: pending status reads are no longer started and running Codex app-server reads stop immediately instead of waiting for their timeout.
- Expand only `~` and `~/` in native path fields; `~user` forms are no longer expanded.
- Show each profile-editor directory field's name once, above a full-width input, and keep the Profile ID label in the body font.

### Changed

- Build, test, package, and launch the x86_64 app slice natively on GitHub's `macos-15-intel` runner in CI.

## [0.1.9] - 2026-09-15

### Added

- Add the standard macOS Hide, Hide Others, Show All, Services, Bring All to Front and Help menu items, plus a View > Refresh command (⌘R), localized in English and Brazilian Portuguese.

### Changed

- Run blocking Codex app-server status reads on dedicated threads so they no longer occupy Swift's shared concurrency pool; a strict single-thread-pool regression test guards this in the project checks.
- Present the directory chooser as a sheet on the profile editor instead of an app-wide modal panel.
- Type filesystem operations and path fields in core errors so every native-app error message is mapped at compile time. Two English CLI error phrases are normalized to "create the GUI data directory" and "Application Support directory".
- Use the current `NSApplication.activate()` API when showing the main window.

### Fixed

- Keep the newest profile statuses and refresh indicator when a save, removal and manual refresh overlap; an older, slower refresh can no longer leave a new profile showing "Checking…".
- Ignore repeated Save clicks while a profile change is being written.
- Remove Profile ID AutoFill hints and duplicate accessibility labels, and label the profile list itself for VoiceOver instead of its container.
- Build each architecture in its own SwiftPM scratch path so universal packaging works with Xcode 27, which otherwise overwrites one architecture's products with the other's.

### Security

- Update the video toolchain's js-yaml override to 4.3.2 to resolve GHSA-2883-xcg3-v3hh (unbounded merge-key CPU use) in development-only lint dependencies.

## [0.1.8] - 2026-09-05

### Changed

- Refresh release documentation with the verified macOS app and CLI installation paths.

## [0.1.7] - 2026-09-05

### Changed

- Remove unused core/CLI helpers, duplicate native result types, obsolete website styles and dormant video options while preserving current behavior.
- Move video dependency installation to bootstrap/CI, document isolated QA and debugging, and consolidate agent instructions for current Fable 5.1 and GPT-6 Astra workflows.
- Support numbered beta GitHub prereleases with the same notarization and redownload verification as production, without replacing the latest stable release.

### Fixed

- Rebuild the debug bundle before local launch and verify child exit-code propagation in terminal integration checks.

### Security

- Update the video toolchain's fast-uri override to 3.1.6 to resolve the reported URI-normalization advisories within the existing major version.

## [0.1.6] - 2026-08-26

### Fixed

- Use the compact unified toolbar in the native app so window controls no longer reserve an oversized header above profile content.

## [0.1.5] - 2026-08-25

### Changed

- Exercise the downloaded bundle's CLI terminal behavior and visible native-app startup under an isolated home before publication.

### Security

- Require TruffleHog for releases and block verified, unknown, or unverified secret candidates pending maintainer review.

## [0.1.4] - 2026-08-25

### Fixed

- Reject non-Boolean authentication, credit, and managed-launcher markers; reject fractional, Boolean, and overflowing app-server integer fields.
- Enforce the JSONL record-count limit when the final app-server record is not newline-terminated.

### Security

- Updated the transitive Nano ID authoring dependency to 3.3.18, closing CVE-2026-67213 without crossing the dependency's expected major version.

## [0.1.3] - 2026-08-11

### Added

- Added repeatable product-site and signed native-launch performance harnesses covering browser vitals, sitemap assets, captions, transcripts, favicon, and process-to-window timing.

### Changed

- Removed the native app's fixed first-window launch delay, made the profile editor adapt to smaller windows, and cut duplicate registry validation from batch status refreshes.
- Reworked the product site install path around the latest notarized release and reduced the hero LCP asset from a 1.51 MB PNG to a 9 KB WebP source with PNG fallback.
- Pinned the video authoring runtime to Node 24/npm 11 and updated Remotion dependencies to clear high-severity authoring-tool advisories.

### Security

- Require discovered ChatGPT/Codex desktop apps to have a valid Apple signature matching the official OpenAI bundle identifier and Team ID before launch.
- Expanded local and CI gates for web/video validation, ast-grep fixtures, version drift, and dependency auditing.

## [0.1.2] - 2026-08-04

### Added

- A public, responsive GitHub Pages product site with privacy-safe launch, CLI, and native-app tutorial videos.

### Changed

- Refined the native macOS app with a clearer profile sidebar, status hierarchy, detail cards, and editor layout while preserving the existing explicit-launch workflow.
- Removed account email addresses from the native app's human-readable status surface; explicit CLI JSON retains the documented structured field.

### Fixed

- Resolve packaged app and CLI binaries through SwiftPM's reported build directory so clean local installations work across current toolchains.

### Security

- Added automated npm dependency monitoring and blocking web/video validation to pull requests and Pages deployment.
- Scoped TruffleHog to repository source instead of generated dependency and build trees, eliminating binary scan errors without weakening tracked-source or full-history secret checks.

## [0.1.1] - 2026-08-04

### Fixed

- Preserve terminal ownership for interactive `run`, `login`, and `logout` sessions by replacing `opm` with Codex, with a PTY regression covering PID, foreground process group, arguments, and bidirectional input.

### Changed

- Read profile status concurrently through one bounded `ProfileCore` implementation shared by the CLI and native app, reducing the two-profile `status --all` median from 1,642 ms to 788 ms in the release benchmark.

## [0.1.0] - 2026-08-03

### Added

- Complete native macOS localization for `en-US` and `pt-BR`, selected automatically from the user's preferred system languages with an `en-US` fallback.
- A deterministic localization gate that rejects missing, obsolete, incomplete, or placeholder-incompatible catalog entries.
- Local profile management for isolated Codex homes.
- Explicit CLI and native macOS GUI launch flows.
- Read-only account and rate-limit status through the documented Codex app-server interface.
- Per-profile Finder launchers that continue to use the canonical, independently updated ChatGPT/Codex app.
- Developer-signed macOS packaging with an explicit notarization gate, deterministic checks, security scanning, and CI.
- Cross-process registry locking, bounded untrusted inputs, strict private-directory and registry-file checks, and a documented 0.1.0 security audit.
- English and Brazilian Portuguese localization for the native app.
- Finder-safe discovery for Codex installed under standard user, Homebrew, and system binary locations.
- Explicit `CODEX_HOME` forwarding through LaunchServices and isolated desktop data directories.
- Profile-editor validation that rejects relative paths without losing form input on save errors.
- macOS ACL-aware privacy validation, bounded GUI status concurrency, complete automatic-directory diagnostics, and atomic local upgrades.
- Symlink-safe missing-path diagnostics, late app-server output-cap enforcement, and visible GUI launch failures.
- Record-count bounds, injective launcher identities, regular-file executable discovery, and launchable-bundle validation.
- Removal of conflicting global Codex credential/state overrides, standardized-root rejection, and a directory picker aligned with private-path creation rules.
- Descriptor-relative private storage, durable registry replacement, safe ancestor validation, isolated lock naming, and rejection of overlapping Codex or GUI profile directories.
- Filesystem-aware alias and APFS firmlink handling, persisted-registry isolation validation, canonical doctor paths, and official-app discovery in both system and per-user Applications directories.
- Removal of the standard `OPENAI_API_KEY` override alongside Codex-specific credential and state overrides when launching a selected profile.
- Private Finder-launcher publication, explicit bundle modes, bounded/nonblocking property-list inspection, and fail-closed dangling-symlink handling.
- Descriptor-local `SIGPIPE` suppression for safe app-server failure when the child exits between protocol writes.
- Public-repository community health files, private vulnerability-report routing, CODEOWNERS, SHA-pinned least-privilege CI, and privacy-sanitized examples and audit records.
- A gated macOS release pipeline for universal Developer ID signing, keychain-backed `asc` notarization, dSYMs, SPDX SBOMs, checksums, immutable GitHub Releases, and post-download verification.

### Changed

- Human-readable status output no longer prints account email addresses; callers that explicitly request JSON retain the documented structured field.
- Native menus, views, accessibility labels, interpolated values, and GUI error messages now resolve through one localization boundary without translating profile data, paths, commands, or protocol values.

[Unreleased]: https://github.com/mneves75/open-profile-manager/compare/v0.1.6...HEAD
[0.1.6]: https://github.com/mneves75/open-profile-manager/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/mneves75/open-profile-manager/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/mneves75/open-profile-manager/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/mneves75/open-profile-manager/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/mneves75/open-profile-manager/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/mneves75/open-profile-manager/releases/tag/v0.1.1
[0.1.0]: https://github.com/mneves75/open-profile-manager/releases/tag/v0.1.0
