---
name: handoff
description: Use when work must continue in a new session, another agent, another model, another machine or a human — or when the user says "handoff", "traspaso", "pasa el contexto", "sigo mañana", "resume", or the context window is running out. Writes or resumes a compact HANDOFF.md with six sections, a verifiable state anchor (Git or no Git), a recovery protocol that detects stale claims and prevents redoing finished work, and a copy-paste resume prompt.
license: MIT
compatibility: Any agent that loads SKILL.md files. File read/write access and a shell are enough. Git is optional; no network, runtime or package manager required.
metadata:
  author: bladdy
  version: "2.1.0"
  standard: agentskills.io
---

# Handoff

A handoff is a **state transfer**, not a story about the session.

A fresh worker — an agent with an empty context window, or a human who has never seen this project — must answer four questions within two minutes of opening the file:

1. What are we trying to achieve?
2. What is true right now, and how do I verify it?
3. What is the single next action?
4. What must I not break?

If the document does not answer those four, it is not a handoff — it is a diary.

The skill has two modes. **Write** produces the handoff. **Resume** reconciles an existing handoff with the real project state. Skipping resume loses nothing but time; trusting a handoff without resume repeats finished work and resurrects dead decisions.

## Mode selection

| Situation | Mode |
|---|---|
| Session ending, work unfinished, context running out | Write |
| Handing to another agent, model, machine or person | Write |
| A `HANDOFF.md` exists and you are starting from it | Resume |
| The user says "continue", "retoma", "resume", "where were we" | Resume |
| Resuming, then continuing the work | Resume, then act on §6 |

## Workflow — Write

### 1. Fix the anchor

Record an anchor that a stranger can reproduce. **Git and no-Git are both first class; never abort because there is no repository.**

Detect the mode without failing:

```bash
command -v git >/dev/null 2>&1 && git rev-parse --is-inside-work-tree >/dev/null 2>&1 \
  && echo "VCS: git" || echo "VCS: none"
```

**Git mode** — capture all four:

```bash
git rev-parse --show-toplevel
git branch --show-current
git log --oneline -1
git status --short
```

**No-Git mode** — capture path, timestamp with timezone, OS, and a fingerprint: file count plus the SHA-256 of every file listed in §3.

```bash
pwd; date -Iseconds; find . -type f | wc -l; sha256sum src/app.ts
```

| Task | bash / zsh | PowerShell |
|---|---|---|
| Current path | `pwd` | `(Get-Location).Path` |
| Timestamp | `date -Iseconds` | `Get-Date -Format o` |
| File count | `find . -type f \| wc -l` | `(Get-ChildItem -Recurse -File).Count` |
| File hash | `sha256sum f` / `shasum -a 256 f` | `Get-FileHash -Algorithm SHA256 f` |
| VCS check | `git status --short` | `git status --short` |

If the Git tree is dirty, say so and list the uncommitted paths. In no-Git mode there is no "uncommitted" — every change is uncommitted; that is why the fingerprint exists.

### 2. Preserve before overwriting

If `HANDOFF.md` already exists, read it before replacing it. Never destroy unresolved history.

- If the old file contains work that is **not merged, not delivered, or still open**, copy it to `.handoff/archive/HANDOFF-<YYYYMMDDTHHMMZ>.md` and add `Supersedes: <that path>` to the new anchor.
- If everything in the old file is merged and closed, do not archive it: delete it in Git projects (history is the archive), or archive it in no-Git projects (there is no history).
- Never append dated entries to `HANDOFF.md`. It holds one current snapshot, not a log. One archived file per handoff, never edited afterwards.

### 3. Gather evidence, not memories

The conversation is not a source of truth. The project is. Read the real state before writing:

- `git status --short`, `git diff --stat`, `git log --oneline -10` (Git mode)
- file hashes and modification times of the active files (no-Git mode)
- the actual output of the failing command, not your recollection of it
- `TODO`/`FIXME` markers you introduced
- the last passing test run and its timestamp

Anything you cannot verify goes under **Open questions**, never under **Done**.

### 4. Write the six sections

Use the template below, in this exact order. Translate the headings to the session language; the six sections and their meaning are fixed. Delete a section only if it genuinely does not apply — never leave an empty heading.

### 5. Append the resume prompt

One fenced block the next worker can paste verbatim into an empty session. It must be self-sufficient: absolute path, branch and SHA (or fingerprint), what to read, what to run first, what not to touch.

### 6. Run the quality gate

Every path, command and status claim must survive a check. See [Quality gate](#quality-gate).

### 7. Report

Close with one line: where the file is and what the next action is. Nothing else.

## Workflow — Resume (context recovery)

This is how a handoff stops being a stale document and becomes a working state.

### Step 1 — Read before touching

Locate `HANDOFF.md` (project root, then `docs/handoff/`). Read it completely before running, editing or planning anything. If it does not exist, say so and ask for context — do not invent a history.

### Step 2 — Recompute the anchor and classify

Recreate the anchor from the project, not from the file.

| Verdict | Meaning | What it changes |
|---|---|---|
| `SAME` | Same HEAD / same fingerprint | Verify items, then act |
| `AHEAD` | Newer commits or changed files since the anchor | List them; re-audit anything touching those files |
| `DIVERGED` | Different branch, rewritten history, missing files, fingerprint mismatch | Treat every item as suspect; re-verify all |
| `NO-VCS` | No repository | Compare fingerprints file by file |

In Git mode, `git log --oneline <anchor-sha>..HEAD` lists what changed. Use it; do not guess.

### Step 3 — Verify every item independently

Never trust the status column. For each row in §2, run or inspect the evidence it cites:

| Finding | Mark as | Action |
|---|---|---|
| Evidence holds (test passes, `path:line` matches, hash matches) | `confirmed` | Skip it. Do not redo it. |
| The work already landed elsewhere (another commit, another author) | `already done` | Skip it; note who did it |
| Evidence is gone, broken or contradicts the row | `stale` | Re-audit before touching |
| The row is `in progress` or `blocked` | `unverified` | Re-check the blocker first, then decide |

### Step 4 — Reconcile and report

Update the `Verificado` column with today's date. Then emit a recovery report of at most ten lines, before any edit:

```text
RECOVERY — HANDOFF.md · anchor SAME|AHEAD|DIVERGED|NO-VCS
Confirmed: 3 (§2 rows 1, 2, 5)
Already done elsewhere: 1 (§2 row 4, commit a31f0c2)
Stale: 1 (§2 row 3 — test file renamed)
Next action: unchanged | replaced by <step> because <reason>
```

### Step 5 — Act, then update

Only after the report, execute the single next action from §6. If §6 is already complete, do not invent work: propose the following item and ask.

**Hard rule:** never redo work marked `confirmed` or `already done`. If you believe it is wrong, say why and ask — do not silently rebuild it.

After the first meaningful step, update §2 and §6 (archiving first if you had to regenerate the whole file). A handoff that is not updated after resuming becomes stale within the hour.

## The six sections

| # | Español | English | Holds |
|---|---|---|---|
| 1 | Objetivo | Goal | What "done" means, for whom, definition of done, transfer target |
| 2 | Dónde me quedé | Where I stopped | Current state in 3–4 sentences; work items with status, evidence and verification |
| 3 | Archivos en uso | Files in play | Active files, their role, their state, hashes in no-Git mode |
| 4 | Qué cambié | What I changed | Concrete changes plus decisions and rejected alternatives |
| 5 | Qué falló y por qué | What failed and why | Symptom → root cause → fix or workaround; gotchas; discarded attempts |
| 6 | Siguiente paso | Next step | Exactly one action, commands, expected result, blockers |

Two fixed blocks follow §6: **Reglas duras / Hard rules** and **Preguntas abiertas / Open questions**. The first prevents regressions; the second keeps unverified knowledge out of the Done column.

Worked examples: [`examples/HANDOFF.example.md`](examples/HANDOFF.example.md) (Git) and [`examples/HANDOFF.example.no-git.md`](examples/HANDOFF.example.no-git.md) (no Git).

## Template

````markdown
# Handoff — <short title>

> **Anchor / Ancla** — <YYYY-MM-DD HH:MM TZ> · `<absolute path>` · VCS: `<git|none>`
> <Git: branch `<branch>` · HEAD `<sha>` · tree `<clean|dirty>`>
> <No Git: OS `<os>` · fingerprint `<n> files · sha256 <hash>`>
> **Transfers to:** `<agent|model|machine|human>` · **Supersedes:** `<archive path or —>`

## 1. Objetivo / Goal

<One paragraph: what "done" means, who it is for, why it matters.>

**Definition of done / Definición de done**
- [ ] <verifiable outcome>
- [ ] <verifiable outcome>

## 2. Dónde me quedé / Where I stopped

<2–4 sentences. Where the work actually stands right now.>

| # | Ítem | Estado | Evidencia | Verificado |
|---|------|--------|-----------|------------|
| 1 | <item> | done | `<path>:<line>` · `<test name>` passes | <YYYY-MM-DD> |
| 2 | <item> | in progress | compiles; 4/6 cases pass | pending |
| 3 | <item> | blocked | needs `SERVICE_KEY` in `.env` | pending |

> Estado: `done` · `in progress` · `blocked` · `todo` · `dropped`
> Verificado: date of the last successful re-check, or `pending` on a fresh write.

## 3. Archivos en uso / Files in play

| Ruta | Rol | Estado | sha256 |
|---|---|---|---|
| `<path>` | <why it matters> | done | `<hash or —>` |
| `<path>` | <why it matters> | **incomplete** | `<hash or —>` |

<Git: uncommitted: `<paths>`. No Git: every change is uncommitted.>

## 4. Qué cambié / What I changed

- `<path>:<line>` — <what changed, in one line>
- `<path>` — <what changed>

| Decisión | Por qué | Alternativa rechazada |
|---|---|---|
| <choice made> | <constraint it satisfies> | <option not taken and why> |

## 5. Qué falló y por qué / What failed and why

| Problema | Síntoma | Causa raíz | Estado |
|---|---|---|---|
| <problem> | <what you saw> | <why it happened> | fixed / workaround / open |

**Gotchas**
- <env quirk, flaky test, port conflict, auth step, ordering constraint>

**Intentos descartados / Discarded attempts**
- <what was tried and why it failed — so it is not repeated>

## 6. Siguiente paso / Next step

> <One concrete step, imperative, at most two sentences. A step, not a plan.>

```bash
# from the project root, in this order
<command>
```

**Resultado esperado / Expected result:** <what you should see if it worked>

**Bloqueos / Blockers**
- <missing thing> — owner: <who> — blocks: <what>

## Reglas duras / Hard rules

- <regression-sensitive area, convention to preserve, command to avoid>

## Preguntas abiertas / Open questions

- [ ] <question> — owner: <who> — blocks: <what>

---

## Resume prompt

```text
<paste into the new session>
```
````

## The resume prompt

Keep it under 15 lines and make every line load-bearing. It is addressed to a worker, not to a reader.

```text
Continue work in <absolute path> on branch <branch> (HEAD <sha>).
Read HANDOFF.md first, then the files in §3. Do not re-plan the approach.
Goal: <one sentence>.
Start by running the commands in §6 and report their output before editing anything.
Do not redo anything marked confirmed or already done in §2.
Constraints: <2–3 hard rules from "Reglas duras">.
When finished, archive the old handoff if §2 changed materially, update §2 and §6, and tell me what changed.
```

## Transfer between targets

A handoff travels badly unless you know what the hop loses.

| Target | Must add | Must drop or adapt |
|---|---|---|
| **Agent** (same model) | Resume prompt, file list, exact commands | Nothing — this is the default case |
| **Another model** | Explicit acceptance criteria, full commands, no model-specific shorthand | References to "what we agreed", implicit context |
| **Another machine** | Absolute paths, OS, runtime versions, env var names **and where to obtain them**, install steps | Local shims, editor-specific paths, absolute paths of the previous machine |
| **Human** | One paragraph on why this matters, reading time, links to PR/issue | Resume prompt (optional), tool jargon, agent-voice phrasing |

Whatever the target, the six sections stay the same. Only emphasis changes.

## Writing rules

| Instead of | Write |
|---|---|
| "Fixed the auth bug" | "`src/auth/session.ts:118` — refresh retries once on 401; `session.test.ts > refresh on expiry` passes." |
| "Tests are failing" | "`pnpm test checkout` → 3 failing: `applies discount twice`, `expires at midnight`. Log: `tmp/test-2026-11-28.log`." |
| "Continue implementing the feature" | "Make `e2e/outbox.spec.ts > retries after provider outage` pass; it fails at attempt 3 because backoff is computed in ms, not s." |
| "There were some issues with the queue" | "Ordering constraint: claim rows with `SELECT … FOR UPDATE SKIP LOCKED`, otherwise two replicas double-send." |

- **State, not history.** Describe what is true now. The order in which you tried things matters only when a failed attempt is a trap — then it belongs in §5.
- **Evidence beats adjectives.** Every `done` needs a path, a command and a way to re-check it. "Works" is not evidence.
- **One next action.** If there are three candidates, pick one and list the others as open questions.
- **Reference, don't paste.** Cite `path:line` and symbol names instead of copying code that will drift.
- **No secrets.** Never copy tokens, keys, private URLs or customer data. Name the environment variable (`SERVICE_KEY`) and say where it comes from.
- **Write for a stranger.** No "as we discussed", no pronouns pointing at the conversation.
- **Declare the transfer target.** The same content is read differently by an agent, a model, a machine and a person.

## Handoff vs. other artifacts

| Artifact | Lifetime | Holds |
|---|---|---|
| `HANDOFF.md` | hours to days, overwritten each handoff | transient state and the next step |
| `.handoff/archive/*` | until the work closes | dated snapshots of superseded handoffs |
| ADR | permanent | why a decision was made, with context |
| PR description | until merge | what changed and how to review it |
| README | permanent | how to install, run and contribute |

Do not put durable knowledge in a handoff, and do not put "what is half-done" in a README.

## Quality gate

Before reporting done, confirm all of them:

- [ ] Anchor present and reproducible: Git (branch, HEAD, tree) or no-Git (path, timestamp, OS, fingerprint).
- [ ] The four questions are answerable without reading anything else.
- [ ] Exactly six numbered sections, in order, no empty headings, plus the two fixed blocks.
- [ ] Every item has a status **and** a way to re-check it.
- [ ] Exactly one next action, with copy-pasteable commands and expected output.
- [ ] Every path mentioned exists, or is marked as to-be-created.
- [ ] Every command was run in this session, or is marked unverified.
- [ ] No secrets, tokens, private URLs or customer data.
- [ ] The file is under 150 lines.
- [ ] If an older handoff was overwritten, unresolved history was archived first.
- [ ] The resume prompt is self-contained and pastes cleanly into an empty session.
- [ ] No chronology, no diary, no "then I…".

## Anti-patterns

- **Narrative diary** — a chronological retelling of the session. Unusable.
- **State from memory** — describing the project as you remember it rather than as it is now.
- **Vague next step** — "keep going", "finish the feature". The next worker restarts the discovery you already paid for.
- **Codebase dump** — pasting whole files. Say which ones matter and why.
- **Status without evidence** — "mostly done" is unfalsifiable and therefore worthless.
- **Resume by trust** — acting on §2 without re-checking it. This is how finished work gets rebuilt.
- **Silent staleness** — leaving a handoff in place after the work merges. Update, archive or delete it.
- **Git-only handoff** — a template that cannot describe a project without a repository.

## Archiving and keeping it alive

- Default archive path: `.handoff/archive/HANDOFF-<YYYYMMDDTHHMMZ>.md`, next to the project root.
- Archive **before** regenerating a handoff that still contains unresolved items. Never before deleting one whose work is fully merged.
- Add `Supersedes: <archive path>` to the new anchor so the chain is traceable.
- Update §2 and §6 at every milestone; bump the anchor each time.
- When the work merges, delete `HANDOFF.md` in Git projects — git history is the archive. In no-Git projects, move it to the archive instead.
