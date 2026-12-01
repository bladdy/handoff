# handoff

> A portable Agent Skill that turns the end of a session into a file the next session can actually use.
> Una skill portable que convierte el final de una sesión en un archivo que la siguiente sesión puede usar de verdad.

[Español](#español) · [English](#english)

---

## Español

### Qué es

Una skill de [Agent Skills](https://agentskills.io) que escribe y reanuda un `HANDOFF.md`: un traspaso de estado compacto y verificable entre sesiones, agentes, modelos, máquinas o personas.

Funciona con cualquier agente que cargue archivos `SKILL.md`. Solo necesita lectura/escritura de archivos y un shell. **Git es opcional.**

### El problema

Una sesión nueva empieza en blanco. Releer una conversación larga cuesta contexto, pierde detalle y vuelve a discutir decisiones ya cerradas. El resultado es trabajo duplicado, arreglos revertidos y los mismos errores dos veces.

Un handoff lo resuelve solo si es **estado, no una crónica**: qué es verdad ahora, cómo comprobarlo, qué hacer después y qué no romper.

### Qué produce

1. **`HANDOFF.md`** (≤150 líneas) con ancla, seis apartados y bloques fijos:

   | # | Apartado | Contenido |
   |---|---|---|
   | 1 | Objetivo | Qué significa "done", para quién, destinatario del traspaso |
   | 2 | Dónde me quedé | Estado actual + ítems con estado, evidencia y verificación |
   | 3 | Archivos en uso | Archivos activos, su rol y su estado (con hash si no hay Git) |
   | 4 | Qué cambié | Cambios concretos, decisiones y alternativas rechazadas |
   | 5 | Qué falló y por qué | Síntoma → causa raíz → arreglo; gotchas; intentos descartados |
   | 6 | Siguiente paso | Una única acción, comandos, resultado esperado, bloqueos |

   Más `Reglas duras` y `Preguntas abiertas` como bloques fijos.

2. **Resume Prompt**: un bloque listo para pegar en una sesión nueva.
3. **Protocolo de recuperación**: al reanudar, compara el handoff con el estado real, clasifica cada ítem (`confirmed`, `already done`, `stale`, `unverified`) y **no repite trabajo terminado**.

### Instalación

| Qué | Global | Por proyecto |
|---|---|---|
| Skill (OpenCode) | `~/.config/opencode/skills/handoff/` | `.opencode/skills/handoff/` |
| Comando `/handoff` | `~/.config/opencode/commands/handoff.md` | `.opencode/commands/handoff.md` |
| Skill (Claude Code) | `~/.claude/skills/handoff/` | `.claude/skills/handoff/` |
| Skill (genérico) | cualquier carpeta de skills | cualquier carpeta de skills |

En Windows, `~` es `%USERPROFILE%`.

```bash
# Linux / macOS — instalación global
mkdir -p ~/.config/opencode/skills ~/.config/opencode/commands
cp -r handoff ~/.config/opencode/skills/handoff
cp handoff/opencode/commands/handoff.md ~/.config/opencode/commands/handoff.md
```

```powershell
# Windows — instalación global
New-Item -ItemType Directory -Force "$HOME\.config\opencode\skills","$HOME\.config\opencode\commands" | Out-Null
Copy-Item -Recurse .\handoff "$HOME\.config\opencode\skills\handoff"
Copy-Item .\handoff\opencode\commands\handoff.md "$HOME\.config\opencode\commands\handoff.md"
```

```bash
# Instalación por proyecto, desde la raíz del proyecto
mkdir -p .opencode/skills .opencode/commands
cp -r /ruta/a/handoff .opencode/skills/handoff
cp .opencode/skills/handoff/opencode/commands/handoff.md .opencode/commands/handoff.md
```

El comando es específico de OpenCode y **no** se descubre solo dentro de la carpeta de la skill: hay que copiarlo a una carpeta de comandos. El resto es portable.

### Uso

```
/handoff
/handoff resume
pasa el contexto, sigo mañana
hand this off to a fresh agent — note the failing test
```

- `/handoff` sin argumentos: escribe o actualiza `HANDOFF.md`.
- `/handoff resume`: ejecuta primero el protocolo de recuperación.
- Sin OpenCode: pide el handoff con lenguaje natural; la skill se activa por su descripción.

### Sin Git

El ancla cambia de forma, no de propósito: ruta absoluta, fecha con zona horaria, sistema operativo y una **huella** (número de archivos + SHA-256 de los archivos en uso). Al reanudar se compara la huella en vez de comparar commits. La skill nunca falla por no encontrar un repositorio.

Ver [`examples/HANDOFF.example.no-git.md`](examples/HANDOFF.example.no-git.md).

### Recuperación al reanudar

1. Lee el handoff completo antes de tocar nada.
2. Recalcula el ancla y clasifica: `SAME`, `AHEAD`, `DIVERGED` o `NO-VCS`.
3. Verifica cada ítem con su propia evidencia —el estado escrito no se cree.
4. Emite un informe de recuperación de ≤10 líneas.
5. Solo entonces ejecuta la siguiente acción, y actualiza §2 y §6.

### Archivado

Antes de regenerar un handoff con trabajo sin resolver, se copia a `.handoff/archive/HANDOFF-<UTC>.md` y el nuevo ancla apunta `Supersedes:`. Nunca se añaden entradas con fecha al `HANDOFF.md`: un archivo por handoff, nunca un diario.

### Estructura

```
handoff/
├── SKILL.md                      # instrucciones y plantilla
├── README.md                     # este archivo (ES + EN)
├── LICENSE                       # MIT
├── CHANGELOG.md                  # historial de versiones
├── examples/
│   ├── HANDOFF.example.md        # proyecto con Git
│   └── HANDOFF.example.no-git.md # proyecto sin Git
└── opencode/
    └── commands/
        └── handoff.md            # comando /handoff
```

### Límites honestos

- **No se ejecuta automáticamente** al cerrar OpenCode ni ninguna otra app. Corre solo cuando lo invocas.
- No sustituye a los commits: el handoff describe estado, no lo conserva.
- No conoce tu despliegue, tus credenciales ni tus accesos. Si algo no está en el proyecto, va a `Preguntas abiertas`.

### Estándar Agent Skills

`SKILL.md` cumple la especificación: `name` coincide con la carpeta (`handoff`), `description` bajo 1024 caracteres, y `license`, `compatibility` y `metadata` presentes. Validado con `skills-ref validate` (en Windows, con `PYTHONUTF8=1`).

### Licencia

MIT — ver [`LICENSE`](LICENSE).

---

## English

### What it is

An [Agent Skills](https://agentskills.io) skill that writes and resumes `HANDOFF.md`: a compact, verifiable state transfer between sessions, agents, models, machines or people.

It works with any agent that loads `SKILL.md` files. It needs file read/write access and a shell. **Git is optional.**

### The problem

A new session starts blank. Re-reading a long conversation costs context, loses detail, and reopens decisions that were already settled. The result is duplicated work, reverted fixes and the same mistakes twice.

A handoff fixes this only if it is **state, not a story**: what is true now, how to verify it, what to do next, and what not to break.

### What it produces

1. **`HANDOFF.md`** (≤150 lines) with an anchor, six sections and two fixed blocks:

   | # | Section | Holds |
   |---|---|---|
   | 1 | Goal | What "done" means, for whom, transfer target |
   | 2 | Where I stopped | Current state + items with status, evidence, verification |
   | 3 | Files in play | Active files, role, state (hash in no-Git mode) |
   | 4 | What I changed | Concrete changes, decisions, rejected alternatives |
   | 5 | What failed and why | Symptom → root cause → fix; gotchas; discarded attempts |
   | 6 | Next step | Exactly one action, commands, expected result, blockers |

   Plus `Hard rules` and `Open questions` as fixed blocks.

2. **Resume prompt**: a block ready to paste into a new session.
3. **Recovery protocol**: on resume, it compares the handoff with the real project state, classifies every item (`confirmed`, `already done`, `stale`, `unverified`) and **never redoes finished work**.

### Install

| What | Global | Per project |
|---|---|---|
| Skill (OpenCode) | `~/.config/opencode/skills/handoff/` | `.opencode/skills/handoff/` |
| `/handoff` command | `~/.config/opencode/commands/handoff.md` | `.opencode/commands/handoff.md` |
| Skill (Claude Code) | `~/.claude/skills/handoff/` | `.claude/skills/handoff/` |
| Skill (generic) | any skills directory | any skills directory |

On Windows, `~` is `%USERPROFILE%`.

```bash
# Linux / macOS — global install
mkdir -p ~/.config/opencode/skills ~/.config/opencode/commands
cp -r handoff ~/.config/opencode/skills/handoff
cp handoff/opencode/commands/handoff.md ~/.config/opencode/commands/handoff.md
```

```powershell
# Windows — global install
New-Item -ItemType Directory -Force "$HOME\.config\opencode\skills","$HOME\.config\opencode\commands" | Out-Null
Copy-Item -Recurse .\handoff "$HOME\.config\opencode\skills\handoff"
Copy-Item .\handoff\opencode\commands\handoff.md "$HOME\.config\opencode\commands\handoff.md"
```

```bash
# Per-project install, from the project root
mkdir -p .opencode/skills .opencode/commands
cp -r /path/to/handoff .opencode/skills/handoff
cp .opencode/skills/handoff/opencode/commands/handoff.md .opencode/commands/handoff.md
```

The command is OpenCode-specific and is **not** discovered inside the skill folder: copy it into a commands directory. Everything else is portable.

### Usage

```
/handoff
/handoff resume
pass the context, I'll continue tomorrow
hand this off to a fresh agent — note the failing test
```

- `/handoff` with no arguments: writes or updates `HANDOFF.md`.
- `/handoff resume`: runs the recovery protocol first.
- Without OpenCode: just ask for a handoff; the skill activates from its description.

### No Git

The anchor changes shape, not purpose: absolute path, timestamp with timezone, OS, and a **fingerprint** (file count + SHA-256 of the active files). On resume, fingerprints are compared instead of commits. The skill never fails because a repository is missing.

See [`examples/HANDOFF.example.no-git.md`](examples/HANDOFF.example.no-git.md).

### Resuming

1. Read the whole handoff before touching anything.
2. Recompute the anchor and classify it: `SAME`, `AHEAD`, `DIVERGED` or `NO-VCS`.
3. Verify every item against its own evidence — the written status is not taken on trust.
4. Emit a recovery report of ≤10 lines.
5. Only then run the next action, and update §2 and §6.

### Archiving

Before regenerating a handoff that still contains unresolved work, it is copied to `.handoff/archive/HANDOFF-<UTC>.md` and the new anchor records `Supersedes:`. Dated entries are never appended to `HANDOFF.md`: one file per handoff, never a diary.

### Layout

```
handoff/
├── SKILL.md                      # instructions and template
├── README.md                     # this file (ES + EN)
├── LICENSE                       # MIT
├── CHANGELOG.md                  # version history
├── examples/
│   ├── HANDOFF.example.md        # project with Git
│   └── HANDOFF.example.no-git.md # project without Git
└── opencode/
    └── commands/
        └── handoff.md            # /handoff command
```

### Honest limits

- **It does not run automatically** when OpenCode or any other app closes. It runs only when invoked.
- It is not a substitute for commits: a handoff describes state, it does not preserve it.
- It knows nothing about your deployment, credentials or access. If it is not in the project, it belongs under `Open questions`.

### Agent Skills compliance

`SKILL.md` follows the specification: `name` matches the folder (`handoff`), `description` is under 1024 characters, and `license`, `compatibility` and `metadata` are present. Validated with `skills-ref validate` (on Windows, with `PYTHONUTF8=1`).

### License

MIT — see [`LICENSE`](LICENSE).
