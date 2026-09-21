# Development Conventions

## Commit format

`#N: type: description`, e.g. `#2: feat: add per-app selection toggle`. Types: feat, fix, refactor, test, docs, chore. Always prefix with the GitHub issue number, **except `docs` commits, which never carry one** (e.g. `docs: add manual VpnService verification checklist`). No implementation-detail stats in the message. Matches the sibling Android projects Raven/Otter for consistency across this developer's projects.

## Code style

- Kotlin, one class/interface/enum per file.
- No hardcoded values — named constants or config.
- Immutable data models (data classes, `val`, immutable collections at boundaries).
- MVVM: Compose UI + ViewModels in `ui/`, repository + persistence in `data/`, VPN mechanic in `vpn/`.
- Manual DI via a single `AppContainer` — no Hilt (see [[Architecture]] for why).

## Testing

- TDD where practical: unit tests for anything pure (filtering, selection, persistence, ViewModel state).
- `VpnService` behavior is verified manually/on-device (see issue [#8](https://github.com/TomasGC/Anglerfish/issues/8) for the checklist) — Robolectric cannot meaningfully exercise real `VpnService.Builder.establish()`.
- All tests must pass before a commit lands.

## Project tracking

- Backlog and status: [GitHub Issues](https://github.com/TomasGC/Anglerfish/issues) + [project board](https://github.com/users/TomasGC/projects/10/views/1).
- Session-to-session continuity notes live in `.claude/CLAUDE.md` + `.claude/contexts/*.md` in the main repo (committed to git — only `.claude/sessions/`, the point-in-time design specs/plans, stays local-only). Each issue's branch ends with a `docs: update contexts for issue #N` commit keeping these current; this wiki mirrors them at a summary level for anyone without repo access.
