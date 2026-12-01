# Releasing

This repository ships an Agent Skill and an optional OpenCode command. A release is
a Git tag plus a GitHub Release; there is no npm package to publish.

> Nothing is pushed, tagged or released without the maintainer's explicit
> authorization. The checklist below is a proposal to run together, not an
> automation.

## Version policy

Semantic Versioning, applied to the skill contract:

| Bump | When |
|---|---|
| **MAJOR** | The `HANDOFF.md` contract changes incompatibly: a section is renamed, removed or reordered, the archive path changes, or the installed layout changes in a way that breaks existing links. |
| **MINOR** | New capabilities that keep existing handoffs valid: a new mode, a new optional block, new documentation, new distribution paths. |
| **PATCH** | Wording, examples, typos, validation fixes. No behaviour change. |

The current version appears in three places and they must agree:

1. `skills/handoff/SKILL.md` → `metadata.version`
2. `CHANGELOG.md` → the top `## [X.Y.Z] — YYYY-MM-DD` heading
3. The Git tag → `vX.Y.Z` (annotated)

## Release checklist

1. **Pick the version** with the policy above.

2. **Update the metadata** in `skills/handoff/SKILL.md`:

   ```yaml
   metadata:
     version: "X.Y.Z"
   ```

3. **Write the changelog entry** in `CHANGELOG.md` with `Added`, `Changed`,
   `Fixed` and a migration table when paths or sections moved.

4. **Validate the skill** with the Agent Skills reference validator:

   ```bash
   # one-time install
   pip install "git+https://github.com/agentskills/agentskills.git#subdirectory=skills-ref"

   # validate (on Windows, set PYTHONUTF8=1 first)
   PYTHONUTF8=1 skills-ref validate skills/handoff
   ```

5. **Validate discovery and installation** from a clean directory:

   ```bash
   npx skills add . --list
   ```

   The output must list exactly one skill: `handoff`.

6. **Smoke-test the install** into a throwaway project (use `%TEMP%` on
   Windows):

   ```bash
   mkdir -p /tmp/handoff-smoke && cd /tmp/handoff-smoke
   git init -q
   npx skills add /absolute/path/to/handoff --skill handoff -a opencode --copy -y
   ```

   Confirm that `SKILL.md`, `LICENSE` and `examples/` were copied. For the
   OpenCode-specific layout, see the limitation documented in the README.

7. **Commit** the release commit. Suggested message:

   ```text
   chore(release): vX.Y.Z
   ```

8. **Tag** with an annotated tag:

   ```bash
   git tag -a vX.Y.Z -m "handoff X.Y.Z"
   ```

9. **Push** only after authorization:

   ```bash
   git push origin main --follow-tags
   ```

10. **Publish the GitHub Release** with the current changelog section as notes:

    ```bash
    gh release create vX.Y.Z --title "handoff X.Y.Z" --notes "…"
    ```

    Paste only the `## [X.Y.Z]` section, or use the GitHub UI. Do not pass the
    whole `CHANGELOG.md`: it would repeat every previous release.

11. **Verify the published install** against the tag, then report the literal
    output:

    ```bash
    npx skills add bladdy/handoff@vX.Y.Z --skill handoff -g -a opencode --copy -y
    ```

    The repository owner is `bladdy`. If the repository is renamed or
    transferred, update this document and the README in the same commit.

## Rollback

Deleting a tag or a release rewrites public history and is only done with
authorization:

```bash
gh release delete vX.Y.Z --yes
git push origin :refs/tags/vX.Y.Z
git tag -d vX.Y.Z
```

Prefer publishing a new patch release over deleting a tag that someone already
installed.

## What is intentionally not automated

- No GitHub Actions workflow publishes releases. The maintainer runs the
  checklist.
- No npm publish: `npx skills add owner/repo` reads the Git repository directly.
- No automatic version bump on commit.
