# Changelog

All notable changes to this project will be documented in this file.
## [1.14.11] - 2026-12-05

### Miscellaneous

- deps: Bump github.com/pressly/goose/v3 (#131)
## [1.14.10] - 2026-11-24

### Miscellaneous

- deps: Bump the go-deps group across 1 directory with 3 updates
## [1.14.9] - 2026-11-23

### Refactoring

- Move the path import scanner into internal/pathimport
## [1.14.8] - 2026-11-15

### Refactoring

- Move PATH block primitives into internal/pathblock
## [1.14.7] - 2026-11-15

### Refactoring

- Move alias block logic into internal/alias
## [1.14.6] - 2026-11-15

### Bug Fixes

- Report lsm lookup failures by cause
## [1.14.5] - 2026-11-15

### Refactoring

- Move shell detection and rc-file resolution into internal/shellrc
## [1.14.4] - 2026-11-15

### Refactoring

- Share one snapshot, write and record helper across mutating commands
## [1.14.3] - 2026-11-15

### Miscellaneous

- Drop legacy tracker IDs from code comments
## [1.14.2] - 2026-11-15

### Bug Fixes

- deps: Bump Go to 1.27.4 for GO-2026-6859 (#115)
## [1.14.1] - 2026-11-15

### Bug Fixes

- Warn when dfm path add gets a directory that does not exist
## [1.14.0] - 2026-11-09

### Features

- Read and store the Turso auth token through lsm
## [1.13.13] - 2026-11-08

### Bug Fixes

- Keep auth tokens out of the init wizard's state URL (#111)
## [1.13.12] - 2026-11-08

### Bug Fixes

- Push and pull remote state in remote mode (#109)
## [1.13.11] - 2026-11-07

### Bug Fixes

- Dedupe imported audit actions by content instead of id
## [1.13.10] - 2026-11-01

### Bug Fixes

- Reconcile tracked files by path during state import (#107)
## [1.13.9] - 2026-11-01

### Bug Fixes

- Use globally unique text ids for tracked files (#106)
## [1.13.8] - 2026-11-01

### Bug Fixes

- Serialise Turso native library extraction across processes (#105)
## [1.13.7] - 2026-11-01

### Bug Fixes

- deps: Bump tursogo to v0.8.3
## [1.13.6] - 2026-11-01

### Refactoring

- Remove unreachable methods flagged by deadcode
## [1.13.5] - 2026-11-01

### Bug Fixes

- Confine backup writes to repository root
## [1.13.4] - 2026-11-01

### Bug Fixes

- Harden dotfile maintenance and update Go toolchain
## [1.13.3] - 2026-09-13

### Bug Fixes

- Redact credentials in dfm config show (#87)
## [1.13.2] - 2026-09-13

### Bug Fixes

- Keep Turso auth tokens out of config.toml on every write path (#86)
## [1.13.1] - 2026-09-13

### Bug Fixes

- Keep env-only Turso tokens out of config.toml (#84)
## [1.13.0] - 2026-09-13

### Features

- Move managed PATH entries into the fragment with dfm path migrate (#83)
## [1.12.0] - 2026-09-13

### Features

- Install rc hooks that source the generated PATH fragment (#81)

### Miscellaneous

- Stop the changelog commit from triggering the next release (#80)
## [1.11.0] - 2026-09-13

### Features

- Render managed PATH entries as a standalone shell fragment
## [1.10.2] - 2026-09-13

### Bug Fixes

- Promote a directory already on PATH in the POSIX path block
## [1.10.1] - 2026-09-13

### Miscellaneous

- Run checks on pull requests targeting any branch (#78)
## [1.10.0] - 2026-09-12

### Features

- Emit shell-native PATH blocks for zsh and fish (#74)
## [1.9.9] - 2026-09-12

### Documentation

- Ship a Claude Code plugin with the /dfm:manage skill (#69)
- Lead install with Homebrew and trim the first-run path (#70)
## [1.9.8] - 2026-09-12

### Bug Fixes

- Warm the turso library cache before parallel test runs (#72)
## [1.9.7] - 2026-09-12

### Bug Fixes

- Resolve unambiguous ID prefixes in restore, apply, reject, and log (#65)
## [1.9.6] - 2026-09-12

### Bug Fixes

- Pin govulncheck and golangci-lint to explicit versions in CI (#68)
## [1.9.5] - 2026-08-21

### Miscellaneous

- Bump Go to 1.25.14 and add govulncheck to CI (#58)
## [1.9.4] - 2026-08-21

### Miscellaneous

- deps: Bump the go-deps group with 2 updates (#55)
## [1.9.3] - 2026-08-03

### Miscellaneous

- deps: Bump the go-deps group across 1 directory with 2 updates (#53)
## [1.9.2] - 2026-08-03

### Miscellaneous

- deps: Bump the actions group across 1 directory with 2 updates (#54)
## [1.9.1] - 2026-06-21

### Miscellaneous

- path,init: Close docs/acceptance gaps and inline wizard track (#51)
## [1.9.0] - 2026-06-21

### Features

- path: Implement 'dfm path import' apply flow with confirmation
## [1.8.0] - 2026-06-21

### Features

- path: Add 'dfm path import --dry-run' parser and classifier
## [1.7.0] - 2026-06-18

### Features

- path: Add fish support, remove, and list subcommands
## [1.6.0] - 2026-06-18

### Features

- path: Add subcommand for bash/zsh with idempotent re-source guard
## [1.5.0] - 2026-06-18

### Features

- path: Add command skeleton and shared marker helpers
## [1.4.0] - 2026-05-14

### Features

- init: Interactive first-run wizard for config + state + repo
## [1.3.0] - 2026-05-14

### Features

- changelog: Generate and maintain CHANGELOG.md (#41)
- state: Orphan prune + state import for cross-DB workflows (#42)

### Refactoring

- apply: Collapse failure-audit branches into helper
- fsx: Unify atomic-write into internal/fsx
## [1.2.1] - 2026-05-14

### Bug Fixes

- migrate: Report initial migration accurately on fresh DB
## [1.2.0] - 2026-05-14

### Features

- runtime: Opt-in .env loading at startup (#37)

### Refactoring

- tracker: Extract RecordHashChange + TakePreEdit helpers
- cmd/dfm: Consolidate test bootstrap into newTestEnv
## [1.1.0] - 2026-05-14

### Documentation

- Add install-from-releases guide (#33)

### Features

- suggest: Require explicit hunk-header ranges in claude prompt (#31)
## [1.0.2] - 2026-05-14

### Bug Fixes

- suggest: Reject malformed diffs before insert (#32)
## [1.0.1] - 2026-05-14

### Bug Fixes

- apply: Tolerate bare @@ hunk headers + JSON encoder DRY (#34)
## [1.0.0] - 2026-05-13

### Features

- log: Silence goose, add DFM_LOG_LEVEL, rename DOTFILES_LOG_* → DFM_LOG_*
## [0.3.0] - 2026-05-13

### Features

- alias: Share managed entries in default + named-group blocks
## [0.2.0] - 2026-05-13

### Features

- alias: Pre-check for duplicates, add --replace flag
- alias: Wrap managed entries in fenced comment blocks

### Miscellaneous

- Add conventional-commits auto-release workflow
- Add Dependabot for gomod and github-actions
- deps: Bump the actions group with 4 updates
## [0.1.0] - 2026-05-12

### Documentation

- Add FSL-1.1-MIT license
- Add .env.example and config.example.toml
- Package and exported-symbol godoc sweep
- Public docs folder and lean README

### Features

- cli: Cobra skeleton and TOML config loader (M1)
- store: LibSQL state store with goose migrations (M2)
- secrets: Heuristic pre-flight scanner for tracked files
- tracker: Track / untrack / list / status commands (M3)
- snapshot: Pre-modification backup/snapshot system (M3.5)
- sync: Private backup repo + audit log (M4)
- ai: Claude Code adapter for ask and suggest
- apply: Apply / reject suggestions and lifecycle history
- log: Structured debug logger via log/slog

### Miscellaneous

- Initial scaffold for dotfiles-manager
- Ignore dolt/beads runtime files
- Stop pinning goose in mise
- Add scripts/backup-dotfiles.sh pre-manager snapshot helper
- Ignore SQLite/libSQL sidecar files

