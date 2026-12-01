# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.0] — 2026-12-01

This release makes the project installable with the `skills` CLI
(`npx skills add owner/repo --skill handoff`). The skill contract — six sections,
anchor, recovery protocol — is unchanged.

### Added

- **`npx skills` distribution.** The repository now exposes the standard
  `skills/handoff/SKILL.md` layout, so the Vercel `skills` CLI discovers it.
  Global install lands in `~/.agents/skills/handoff/`, which OpenCode reads.
- **`docs/RELEASING.md`**: semantic version policy, the single source of truth
  for the version, the release checklist and the rollback procedure.
- **Install, update and uninstall documentation** for global and per-project
  scopes, including a manual path for machines without Node.
- **A separate section for the OpenCode `/handoff` command**, stating explicitly
  that installing the skill does not install the command.
- **Validation table** in the README and a full log in `docs/VALIDATION.md`, with
  the commands that were actually run and their results, including the negative
  project-scope result.
- `.gitattributes` (LF everywhere) and `.gitignore` (consumer artifacts such as
  `.agents/`, `.opencode/` and `skills-lock.json`).
- A copy of `LICENSE` inside `skills/handoff/` so it travels with the installed
  skill.

### Changed

- `SKILL.md` moved from the repository root to `skills/handoff/SKILL.md`.
- The examples moved with it to `skills/handoff/examples/`, so their relative
  links keep working after installation.
- `metadata.version` bumped to `2.1.0`.
- `README.md` rewritten around the `npx` flow, with an introduction to Agent
  Skills for first-time users, platform notes and troubleshooting.
- The `/handoff` command now lists both accepted global skill locations
  (`~/.agents/skills/` and `~/.config/opencode/skills/`) and repeats that the
  command must be installed separately.

### Fixed

- The README no longer implies that installing a skill installs its OpenCode
  command.
- Project-scope installs document the OpenCode 2.3.2 behaviour: the CLI copies to
  `.agents/skills/`, which that version did not load, so the documented flow
  moves the folder to `.opencode/skills/`.

### Migration from 2.0.0

| 2.0.0 path | 2.1.0 path |
|---|---|
| `SKILL.md` | `skills/handoff/SKILL.md` |
| `examples/HANDOFF.example.md` | `skills/handoff/examples/HANDOFF.example.md` |
| `examples/HANDOFF.example.no-git.md` | `skills/handoff/examples/HANDOFF.example.no-git.md` |
| `opencode/commands/handoff.md` | unchanged |
| `README.md`, `CHANGELOG.md`, `LICENSE` | unchanged |

Manual installs from 2.0.0 keep working; no content change is required. The new
layout only matters for `npx skills`.

## [2.0.0] — 2026-12-01

This release restructures the handoff template and adds resume support. It is a
breaking change for anyone who automated the previous nine-section template.

### Added

- **Six canonical sections**, in this order: Objetivo, Dónde me quedé, Archivos
  en uso, Qué cambié, Qué falló y por qué, Siguiente paso. Decisiones, gotchas,
  archivos, verificación y bloqueos are merged into them instead of living as
  separate sections.
- **No-Git mode.** The anchor degrades to path, timestamp with timezone, OS and
  a fingerprint (file count + SHA-256). Detection is guarded, so the skill never
  aborts because a repository is missing. Bash and PowerShell commands provided.
- **Resume / context recovery.** A five-step protocol classifies the anchor
  (`SAME`, `AHEAD`, `DIVERGED`, `NO-VCS`), verifies each work item against its own
  evidence, and marks it `confirmed`, `already done`, `stale` or `unverified`.
  Confirmed and already-done items are never redone. Includes a ≤10-line
  recovery report format.
- **Preservation rule.** Unresolved handoffs are archived to
  `.handoff/archive/HANDOFF-<UTC>.md` with a `Supersedes:` pointer before being
  regenerated. Dated entries are never appended to `HANDOFF.md`.
- **Transfer matrix** for agents, other models, other machines and humans.
- **OpenCode adapter**: `opencode/commands/handoff.md`, the manual `/handoff`
  command with `resume` mode.
- **Agent Skills metadata**: `license`, `compatibility`, `metadata` (author,
  version, standard) alongside the required `name` and `description`.
- **Bilingual documentation** (Spanish and English) with global and per-project
  installation for OpenCode, Claude Code and generic skills directories.
- `examples/HANDOFF.example.no-git.md`.
- Extended quality gate: anchor reproducibility, six-section order, per-item
  verification, archive-before-overwrite, transfer target declared.

### Changed

- `SKILL.md` rewritten around two modes (write and resume) with bilingual
  section names; the body stays vendor-neutral and shell-portable.
- The "Do not" list became the fixed `Reglas duras / Hard rules` block; open
  questions became a fixed block too.
- `examples/HANDOFF.example.md` rewritten for the six-section template.
- Quality gate and anti-patterns extended (resume-by-trust, Git-only handoff).

### Removed

- The nine-section template: `Goal`, `Current state`, `Work items`,
  `Next action`, `Decisions`, `Gotchas`, `Files touched`, `Do not`,
  `Open questions`.
- The unconditional "delete the handoff when the work merges" instruction; it is
  now conditional on the project having Git history.

### Migration

| v1 section | v2 location |
|---|---|
| Goal | §1 Objetivo |
| Current state | §2 Dónde me quedé |
| Work items | §2 table (add a `Verificado` column) |
| Next action | §6 Siguiente paso |
| Decisions | §4 Qué cambié |
| Gotchas | §5 Qué falló y por qué |
| Files touched | §3 Archivos en uso |
| Do not | fixed block `Reglas duras` |
| Open questions | fixed block `Preguntas abiertas` |

## [1.0.0] — 2026-12-01

### Added

- `SKILL.md` with triggers, a six-step workflow, the `HANDOFF.md` template,
  the resume-prompt format, writing rules and a quality gate.
- Evidence-based statuses: every `done` item must cite a path, command or test.
- Mandatory state anchor (date, branch, HEAD SHA, tree status).
- Quality gate rejecting narrative handoffs, secrets and vague next steps.
- Comparison table separating handoffs from ADRs, PR descriptions and READMEs.
- `README.md` with install paths for OpenCode, Claude Code and generic
  `SKILL.md`-scanning agents.
- `examples/HANDOFF.example.md`.
- MIT license.

### Notes

- First public release.
