# Validation log

This file records what was actually executed before publishing 2.1.0. It is not a
compatibility claim: anything not listed here was not run.

## Environment

| Item | Value |
|---|---|
| Date | 2026-12-01 |
| OS | Windows 11 |
| Shell | PowerShell 7 |
| Node.js | 24.22.3 |
| `skills` CLI | 1.9.1 (`npx skills --version`) |
| OpenCode | 2.3.2 (`opencode --version`) |
| Repository path | local checkout of `bladdy/handoff` |

The remote GitHub install was validated after publishing `v2.1.0` (see §6).
Linux and macOS were not available and were not tested.

## 1. Skill discovery

```text
$ npx skills add . --list
◇  Found 1 skill
│    handoff
└  Use --skill <name> to install specific skills
```

Result: the CLI discovers exactly one skill from `skills/handoff/SKILL.md`.

## 2. Agent Skills validation

```text
$ PYTHONUTF8=1 skills-ref validate skills/handoff
Valid skill: ...\skills\handoff
```

Metadata reported by `skills-ref read-properties`:

```json
{
  "name": "handoff",
  "license": "MIT",
  "compatibility": "Any agent that loads SKILL.md files. File read/write access and a shell are enough. Git is optional; no network, runtime or package manager required.",
  "metadata": {
    "author": "bladdy",
    "version": "2.1.0",
    "standard": "agentskills.io"
  }
}
```

## 3. Global install

Command, from an unrelated directory:

```text
$ npx skills add <local-repo> --skill handoff -g
◇  Installed 1 skill
│  ✓ handoff (copied)
│    → ~\.agents\skills\handoff
```

The same command also attempted agents selected in a previous session and
reported one unsupported global target (`PromptScript`). That failure is
unrelated to this repository; the OpenCode copy succeeded.

OpenCode recognition, after temporarily moving the pre-existing
`~/.config/opencode/skills/handoff` aside and querying a fresh directory:

```text
$ opencode api get "/api/skill?location[directory]=<fresh-dir>"
id          path
handoff     C:\Users\<user>\.agents\skills\handoff\SKILL.md
```

Result: OpenCode 2.3.2 loads the global skill installed by `npx skills`.

Explicit, narrower variant also tested:

```text
$ npx skills add <local-repo> --skill handoff -g -a opencode --copy -y
◇  Installed 1 skill
│  ✓ handoff (copied)
│    → ~\.agents\skills\handoff
```

## 4. Project install

Command, in a fresh Git repository:

```text
$ npx skills add <local-repo> --skill handoff -a opencode --copy -y
◇  Installed 1 skill
│  ✓ handoff (copied)
│    → <project>\.agents\skills\handoff
```

Files copied:

```text
.agents\skills\handoff\SKILL.md
.agents\skills\handoff\LICENSE
.agents\skills\handoff\examples\HANDOFF.example.md
.agents\skills\handoff\examples\HANDOFF.example.no-git.md
```

OpenCode query for that project directory:

```text
$ opencode api get "/api/skill?location[directory]=<project>"
```

Result: `handoff` was **not** present from `.agents/skills/`. A `.claude/skills/`
project install was also not loaded in the same test.

After moving the folder to `.opencode/skills/handoff` and querying a second fresh
project directory:

```text
$ opencode api get "/api/skill?location[directory]=<project-2>"
id          path
handoff     <project-2>\.opencode\skills\handoff\SKILL.md
```

Result: OpenCode 2.3.2 loads the project skill from `.opencode/skills/`. This is
why the README documents the move after a project-scope `npx skills add`.

## 5. Cleanup (pre-release tests)

The validation installs from the local tests were removed afterwards:

- `~/.agents/skills/handoff` deleted.
- The temporary lock entry was removed.
- The pre-existing `~/.config/opencode/skills/handoff` was restored.

## 6. Post-release remote install

After `main` and the annotated tag `v2.1.0` were pushed, and the GitHub Release
was published, the public repository was tested directly.

Global install, exact command from the README:

```text
$ npx skills add bladdy/handoff --skill handoff -g
◇  Installed 1 skill
│  ✓ handoff (copied)
│    → ~\.agents\skills\handoff
```

The command also attempted agents selected in a previous session and reported
one unsupported global target (`PromptScript`). The OpenCode copy succeeded.

Installed files and version:

```text
.agents\skills\handoff\SKILL.md
.agents\skills\handoff\LICENSE
.agents\skills\handoff\examples\HANDOFF.example.md
.agents\skills\handoff\examples\HANDOFF.example.no-git.md

version: "2.1.0"
```

SHA-256 of the installed `SKILL.md` matched the repository copy
(`EC3B1679A84F8E90D381191A314CB18AC4F14733C791FAC7FB8FC9E9759934E6`).

OpenCode recognition:

```text
$ opencode api get "/api/skill?location[directory]=C%3A%5CUsers%5C<user>"
id          path
handoff     C:\Users\<user>\.agents\skills\handoff\SKILL.md
```

Project install from GitHub, then the documented move:

```text
$ npx skills add bladdy/handoff --skill handoff -a opencode --copy -y
◇  Installed 1 skill
│    → <project>\.agents\skills\handoff

$ mv .agents/skills/handoff .opencode/skills/handoff
$ opencode api get "/api/skill?location[directory]=<project>"
id          path
handoff     <project>\.opencode\skills\handoff\SKILL.md
```

Result: both the global and the project flows documented in the README work
against the published repository. The pre-existing 2.0.0 install at
`~/.config/opencode/skills/handoff` was moved aside on the test machine so the
2.1.0 `.agents` install could be verified.

## Reproduce it

```bash
npx skills add . --list
PYTHONUTF8=1 skills-ref validate skills/handoff

# global
npx skills add "$PWD" --skill handoff -g -a opencode --copy -y

# project
mkdir -p /tmp/handoff-smoke && cd /tmp/handoff-smoke && git init -q
npx skills add /absolute/path/to/handoff --skill handoff -a opencode --copy -y
mkdir -p .opencode/skills
mv .agents/skills/handoff .opencode/skills/handoff
```
