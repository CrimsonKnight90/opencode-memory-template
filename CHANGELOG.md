# Changelog

All notable changes to this project will be documented in this file.
The format is based on Keep a Changelog and this project adheres to Semantic Versioning.

## [0.3.0] - 2026-12-28

### Added
- Daily session files at `.memory/sessions/YYYY/MM/YYYY-MM-DD.md`.
- `/session` and `/archivar` commands (template + skill assets).
- Auto-close and session-start recovery rules in `AGENTS.md`.

### Changed
- Session template now uses a per-day header and timestamped entries.
- `CORTEX.md` lifecycle updated: month folders older than 12 months move to `archive/sessions/YYYY/MM/`.
- `AGENTS.md` versioning rule now requires explicit confirmation before `git add`, `commit`, `tag`, and `push`.
- Skill bumped to `0.3.0`.

## [0.2.0] - 2026-12-27

### Added
- `skill/long-term-memory/assets/memory/` with base memory structure for bootstrapping new projects.
- `## 0. Bootstrap / Initialization` section in `long-term-memory` skill.
- Reinforced trigger line in `AGENTS.md`: read `CORTEX.md` before answering project/history questions.

### Changed
- Expanded skill description with initialization and history triggers.
- Updated template `AGENTS.md` and `README.md` with automatic skill installation workflow.

## [0.1.0] - 2026-12-26

### Added
- Initial memory template (`.memory/` with CORTEX, neurons, sessions, decisions, lessons, archive).
- `long-term-memory` skill (v0.1.0).