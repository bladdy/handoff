---
description: Escribe o reanuda un HANDOFF.md verificable (skill handoff). Write or resume a verifiable HANDOFF.md.
---

Handoff task. User context, possibly empty: $ARGUMENTS

Follow these steps in order.

1. Load the `handoff` skill (exact ID: `handoff`) and follow its methodology
   exactly. Do not invent a different template.

2. If the skill is not installed, stop. Do not improvise a handoff. Print these
   installation paths and ask the user to install it, then retry:
   - global:  ~/.agents/skills/handoff/ or ~/.config/opencode/skills/handoff/
   - project: .opencode/skills/handoff/
   Installing the skill does not install this command. The command file itself
   lives in a commands directory (~/.config/opencode/commands/handoff.md or
   .opencode/commands/handoff.md).

3. Choose the mode from $ARGUMENTS:
   - Contains `resume`, `reanudar`, `continuar`, `retomar` or `where were we`
     → run the resume workflow (context recovery) before anything else.
   - Otherwise → write or update HANDOFF.md.

4. Before writing, check whether HANDOFF.md already exists in the project root
   or in docs/handoff/. If it exists and still contains unresolved work, archive
   it first as the skill requires (`.handoff/archive/HANDOFF-<UTC>.md`) and add
   `Supersedes:` to the new anchor. Never append dated entries.

5. Produce the six sections in the order the skill defines, plus the fixed
   blocks and the resume prompt. Respect the 150-line limit.

6. Run the skill's quality gate before reporting. Every claim must be
   verifiable, and no secret may appear in the file.

7. Finish with exactly one line: the path to the file and the single next
   action.

Notes:
- This command runs only when the user types `/handoff`. It is not wired to
  session close or application exit, and it must not claim to be.
- Do not use inline shell-execution blocks in this command. Run the commands
  yourself through your normal tools and permissions.
- Write the handoff in the language of the session; keep the six section
  meanings fixed.
