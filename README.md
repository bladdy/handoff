# handoff

> A portable Agent Skill that turns the end of a session into a file the next session can actually use.
> Una skill portable que convierte el final de una sesión en un archivo que la siguiente sesión puede usar de verdad.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-6b46c1)](https://agentskills.io)
[![Install](https://img.shields.io/badge/install-npx%20skills-0a0a0a)](https://skills.sh)

[Español](#español) · [English](#english)

---

## Español

### Instalación rápida

```bash
npx skills add bladdy/handoff --skill handoff -g
```

Eso instala la skill a nivel global. Para instalarla solo en un proyecto, quita `-g`
y ejecútalo desde la raíz del proyecto.

> El repositorio canónico es `bladdy/handoff`. Si el propietario cambia, sustituye
> `bladdy` por el nuevo nombre en todos los comandos.

### ¿Qué es una Agent Skill?

Si nunca instalaste una, esto es lo que necesitas saber:

- Una **Agent Skill** es una carpeta con un archivo `SKILL.md` y, opcionalmente,
  archivos de apoyo (ejemplos, plantillas, scripts).
- El agente lee la descripción de la skill y, cuando la tarea coincide, carga las
  instrucciones. No hay servidor, no hay runtime, no hay cuenta que crear.
- `npx skills` busca repositorios que exponen `skills/<nombre>/SKILL.md`, te deja
  elegir la skill y la copia (o enlaza) en la carpeta que lee tu agente.
- Después de instalar, la skill vive en tu disco. No necesitas Node ni `npx` para
  usarla; solo para instalarla o actualizarla.

Esta skill enseña a un agente a escribir un `HANDOFF.md` verificable y a reanudar
el trabajo desde él sin repetir lo que ya está hecho.

### Qué hace

1. **Escribe `HANDOFF.md`** (≤150 líneas) con un ancla de estado reproducible,
   seis apartados y dos bloques fijos. El contenido se escribe en el idioma de la
   sesión; las seis secciones son siempre las mismas:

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
3. **Protocolo de recuperación**: al reanudar, compara el handoff con el estado
   real, clasifica cada ítem (`confirmed`, `already done`, `stale`, `unverified`)
   y **no repite trabajo terminado**.

### Requisitos

| Necesitas | Para qué | Versión |
|---|---|---|
| Node.js + `npx` | Instalar o actualizar con `npx skills` | Node 22.20 o superior |
| Un agente que lea `SKILL.md` | Usar la skill | OpenCode, Claude Code, Codex, Cursor, etc. |
| OpenCode | Usar el comando `/handoff` | Cualquier versión con comandos personalizados |
| Git | Detectar el ancla del proyecto | Opcional |

La skill en sí **no requiere runtime**. Una vez instalada, son solo archivos.

### Instalación global

Instala una vez y queda disponible en todos los proyectos.

```bash
# Detecta el agente instalado y pregunta lo mínimo
npx skills add bladdy/handoff --skill handoff -g

# Variante no interactiva para OpenCode
npx skills add bladdy/handoff --skill handoff -g -a opencode --copy -y
```

Dónde queda (OpenCode en Windows, Linux y macOS):

```text
~/.agents/skills/handoff/
├── SKILL.md
├── LICENSE
└── examples/
```

OpenCode también lee `~/.config/opencode/skills/`, que es la ruta de la
instalación manual. Ambas funcionan; no instales la misma skill en las dos.

### Instalación por proyecto

El instalador coloca la skill de OpenCode en `.agents/skills/`, pero OpenCode
2.3.2 **no la cargó desde esa ruta de proyecto** en las pruebas realizadas. La
ruta de proyecto que sí funciona es `.opencode/skills/`. Mueve la carpeta después
de instalar:

**Linux / macOS**

```bash
npx skills add bladdy/handoff --skill handoff -a opencode --copy -y
mkdir -p .opencode/skills
mv .agents/skills/handoff .opencode/skills/handoff
```

**Windows (PowerShell)**

```powershell
npx skills add bladdy/handoff --skill handoff -a opencode --copy -y
New-Item -ItemType Directory -Force .opencode\skills | Out-Null
Move-Item .agents\skills\handoff .opencode\skills\handoff
```

Queda en `.opencode/skills/handoff/`. Como la moviste, `npx skills update` ya no
la rastrea: para actualizarla, repite los dos pasos. Si prefieres que el
instalador la rastree, deja la copia en `.agents/skills/` y crea un enlace desde
`.opencode/skills/handoff` (en Windows, un *junction* de directorio).

### Instalación manual (sin `npx`)

Útil si no tienes Node o prefieres copiar archivos.

```bash
git clone --depth 1 https://github.com/bladdy/handoff.git /tmp/handoff-src

# Global para OpenCode
mkdir -p ~/.config/opencode/skills
cp -r /tmp/handoff-src/skills/handoff ~/.config/opencode/skills/handoff

# Por proyecto, desde la raíz del proyecto
mkdir -p .opencode/skills
cp -r /tmp/handoff-src/skills/handoff .opencode/skills/handoff
```

```powershell
git clone --depth 1 https://github.com/bladdy/handoff.git "$env:TEMP\handoff-src"

# Global para OpenCode
New-Item -ItemType Directory -Force "$HOME\.config\opencode\skills" | Out-Null
Copy-Item -Recurse "$env:TEMP\handoff-src\skills\handoff" "$HOME\.config\opencode\skills\handoff"

# Por proyecto
New-Item -ItemType Directory -Force .opencode\skills | Out-Null
Copy-Item -Recurse "$env:TEMP\handoff-src\skills\handoff" .opencode\skills\handoff
```

### El comando `/handoff` (OpenCode)

**Instalar la skill no instala comandos.** El comando es un archivo aparte que
OpenCode no descubre dentro de la carpeta de la skill.

| Alcance | Archivo de destino |
|---|---|
| Global | `~/.config/opencode/commands/handoff.md` |
| Por proyecto | `.opencode/commands/handoff.md` |

**Linux / macOS**

```bash
# Global
mkdir -p ~/.config/opencode/commands
curl -fsSL https://raw.githubusercontent.com/bladdy/handoff/main/opencode/commands/handoff.md \
  -o ~/.config/opencode/commands/handoff.md

# Por proyecto
mkdir -p .opencode/commands
curl -fsSL https://raw.githubusercontent.com/bladdy/handoff/main/opencode/commands/handoff.md \
  -o .opencode/commands/handoff.md
```

**Windows (PowerShell)**

```powershell
# Global
New-Item -ItemType Directory -Force "$HOME\.config\opencode\commands" | Out-Null
Invoke-WebRequest -Uri https://raw.githubusercontent.com/bladdy/handoff/main/opencode/commands/handoff.md `
  -OutFile "$HOME\.config\opencode\commands\handoff.md"

# Por proyecto
New-Item -ItemType Directory -Force .opencode\commands | Out-Null
Invoke-WebRequest -Uri https://raw.githubusercontent.com/bladdy/handoff/main/opencode/commands/handoff.md `
  -OutFile ".opencode\commands\handoff.md"
```

Sin el comando, la skill sigue funcionando: pídele al agente "haz un handoff" o
"retoma desde HANDOFF.md" y se activará por su descripción.

### Verificar la instalación

```bash
# Skills instaladas (global)
npx skills list -g

# Skills instaladas en el proyecto actual
npx skills list
```

En OpenCode, abre una sesión nueva: la skill `handoff` debe aparecer entre las
disponibles. Como comprobación avanzada, si tu versión expone la API local:

```bash
opencode api get /api/skill
```

Debe listar `handoff`. Si tienes el comando instalado, `/handoff` debe aparecer
en el autocompletado.

### Actualizar

```bash
# Global
npx skills update handoff -g -y

# Todas las skills globales
npx skills update -g -y
```

- **Instalación por proyecto movida a `.opencode/skills/`**: repite la
  instalación y el movimiento; `skills update` no la rastrea.
- **Comando `/handoff`**: vuelve a descargar el archivo con los comandos de
  arriba, o actualízalo desde el repositorio.
- Para fijar una versión concreta, usa el tag: `bladdy/handoff@v2.1.0`.

### Desinstalar

```bash
# Skill global
npx skills remove -g -s handoff -a opencode -y

# Skill del proyecto (si la instalaste con el CLI)
npx skills remove -s handoff -a opencode -y
```

Comprobación y limpieza manual:

```bash
# Global
rm -rf ~/.agents/skills/handoff ~/.config/opencode/skills/handoff

# Proyecto
rm -rf .opencode/skills/handoff

# Comando
rm -f ~/.config/opencode/commands/handoff.md .opencode/commands/handoff.md
```

```powershell
Remove-Item -Recurse -Force "$HOME\.agents\skills\handoff","$HOME\.config\opencode\skills\handoff" -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force ".opencode\skills\handoff" -ErrorAction SilentlyContinue
Remove-Item -Force "$HOME\.config\opencode\commands\handoff.md",".opencode\commands\handoff.md" -ErrorAction SilentlyContinue
```

Nota: con `--copy`, `skills remove` puede dejar la carpeta en disco aunque la
desregistre. Si sigue ahí, bórrala a mano. `skills remove --all` solo elimina lo
que está en el lock; las carpetas copiadas a mano no las toca.

### Windows, Linux y macOS

| Tema | Windows | Linux / macOS |
|---|---|---|
| `~` | `%USERPROFILE%` o `$HOME` | `$HOME` |
| Enlaces simbólicos | Pueden requerir modo desarrollador | Funcionan por defecto |
| Recomendación | Añade `--copy` | El enlace por defecto está bien |
| Shell de los ejemplos | PowerShell | bash / zsh |
| Rutas | `C:\Users\<tu>\...` | `/home/<tu>/...` |

El instalador necesita Node 22.20 o superior en los tres sistemas. La skill no.

### Solución de problemas

| Síntoma | Causa probable | Arreglo |
|---|---|---|
| `npx: command not found` | Node no instalado o versión vieja | Instala Node 22.20+ y reintenta |
| `Failed to install 1` o avisos de otros agentes | El CLI intenta los agentes seleccionados antes | Limítalo con `-a opencode` |
| `Found 0 skills` | El repo no expone `skills/<nombre>/SKILL.md` | Usa la ruta directa a la carpeta de la skill |
| La skill no aparece en OpenCode | Copiada a `.agents/skills/` del proyecto | Muévela a `.opencode/skills/` |
| `/handoff` no existe | El comando no está instalado | Copia `opencode/commands/handoff.md` a una carpeta de comandos |
| Aparecen dos `handoff` | Instalación en `.config` y en `.agents` | Deja una sola y reinicia la sesión |
| Error de symlink en Windows | Permisos insuficientes | Añade `--copy` |
| `skills update` no actualiza | Instalación manual o movida | Reinstala o actualiza desde el repo |

### Uso

```text
/handoff
/handoff resume
pasa el contexto, sigo mañana
hand this off to a fresh agent — note the failing test
```

- `/handoff` sin argumentos: escribe o actualiza `HANDOFF.md`.
- `/handoff resume`: ejecuta primero el protocolo de recuperación.
- Sin OpenCode: pide el handoff con lenguaje natural; la skill se activa por su
  descripción.

### Sin Git

El ancla cambia de forma, no de propósito: ruta absoluta, fecha con zona horaria,
sistema operativo y una **huella** (número de archivos + SHA-256 de los archivos
en uso). Al reanudar se compara la huella en vez de comparar commits. La skill
nunca falla por no encontrar un repositorio.

Ver [`skills/handoff/examples/HANDOFF.example.no-git.md`](skills/handoff/examples/HANDOFF.example.no-git.md).

### Recuperación al reanudar

1. Lee el handoff completo antes de tocar nada.
2. Recalcula el ancla y clasifica: `SAME`, `AHEAD`, `DIVERGED` o `NO-VCS`.
3. Verifica cada ítem con su propia evidencia —el estado escrito no se cree.
4. Emite un informe de recuperación de ≤10 líneas.
5. Solo entonces ejecuta la siguiente acción, y actualiza §2 y §6.

### Archivado

Antes de regenerar un handoff con trabajo sin resolver, se copia a
`.handoff/archive/HANDOFF-<UTC>.md` y el nuevo ancla apunta `Supersedes:`.
Nunca se añaden entradas con fecha al `HANDOFF.md`: un archivo por handoff,
nunca un diario.

### Estructura del repositorio

```text
handoff/
├── skills/
│   └── handoff/                  # la skill (esto es lo que instala npx skills)
│       ├── SKILL.md              # instrucciones, plantilla y quality gate
│       ├── LICENSE               # copia que viaja con la skill
│       └── examples/
│           ├── HANDOFF.example.md
│           └── HANDOFF.example.no-git.md
├── opencode/
│   └── commands/
│       └── handoff.md            # comando /handoff (instalación aparte)
├── docs/
│   ├── RELEASING.md              # política de versiones y checklist
│   └── VALIDATION.md             # comandos ejecutados y resultados
├── README.md
├── CHANGELOG.md
├── LICENSE
└── .gitattributes / .gitignore
```

### Validación realizada

Ejecutado el 2026-12-01 en Windows 11, Node 24.22.3, `skills` CLI 1.9.1 y
OpenCode 2.3.2:

| Comprobación | Resultado |
|---|---|
| `npx skills add . --list` | `Found 1 skill`: `handoff` |
| Instalación global con `-g -a opencode --copy -y` | `Installed 1 skill` → `~/.agents/skills/handoff` |
| `opencode api get /api/skill` | `handoff` presente en `~/.agents/skills/handoff/SKILL.md` |
| Instalación por proyecto con `-a opencode` | Copiada a `.agents/skills/handoff`, **no cargada** por OpenCode 2.3.2 |
| Movida a `.opencode/skills/handoff` | `handoff` presente en la API de OpenCode |
| `skills-ref validate skills/handoff` | `Valid skill` |
| Instalación global desde GitHub (`-g`) tras publicar `v2.1.0` | `handoff` 2.1.0 en `~/.agents/skills/handoff`, hash idéntico al repo |
| Instalación de proyecto desde GitHub + mover a `.opencode/skills` | Reconocida por OpenCode |

La instalación remota se validó después de publicar `v2.1.0`. Linux y macOS no se
probaron: los comandos son POSIX estándar, pero no se ejecutaron aquí. El
registro completo está en [`docs/VALIDATION.md`](docs/VALIDATION.md).

### Límites honestos

- **No se ejecuta automáticamente** al cerrar OpenCode ni ninguna otra app. Corre
  solo cuando lo invocas.
- No sustituye a los commits: el handoff describe estado, no lo conserva.
- No conoce tu despliegue, tus credenciales ni tus accesos. Si algo no está en el
  proyecto, va a `Preguntas abiertas`.
- `npx skills` instala la skill, no el comando `/handoff`; son dos pasos.

### Estándar Agent Skills

`SKILL.md` cumple la especificación: `name` coincide con la carpeta (`handoff`),
`description` bajo 1024 caracteres, y `license`, `compatibility` y `metadata`
presentes. Validado con `skills-ref validate` (en Windows, con `PYTHONUTF8=1`).

### Licencia

MIT — ver [`LICENSE`](LICENSE).

---

## English

### Quick install

```bash
npx skills add bladdy/handoff --skill handoff -g
```

That installs the skill globally. To install it for a single project, drop `-g`
and run it from the project root.

> The canonical repository is `bladdy/handoff`. If the owner changes, replace
> `bladdy` with the new name in every command.

### What is an Agent Skill?

If you have never installed one, this is all you need to know:

- An **Agent Skill** is a folder with a `SKILL.md` file and, optionally,
  supporting files (examples, templates, scripts).
- The agent reads the skill's description and, when the task matches, loads the
  instructions. There is no server, no runtime and no account to create.
- `npx skills` finds repositories that expose `skills/<name>/SKILL.md`, lets you
  choose a skill, and copies (or links) it into the directory your agent reads.
- After installing, the skill lives on your disk. You do not need Node or `npx`
  to use it, only to install or update it.

This skill teaches an agent to write a verifiable `HANDOFF.md` and to resume work
from it without redoing what is already done.

### What it does

1. **Writes `HANDOFF.md`** (≤150 lines) with a reproducible state anchor, six
   sections and two fixed blocks. Content is written in the session language;
   the six sections are always the same:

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
3. **Recovery protocol**: on resume, it compares the handoff with the real
   project state, classifies every item (`confirmed`, `already done`, `stale`,
   `unverified`) and **never redoes finished work**.

### Requirements

| You need | For | Version |
|---|---|---|
| Node.js + `npx` | Installing or updating with `npx skills` | Node 22.20 or later |
| An agent that reads `SKILL.md` | Using the skill | OpenCode, Claude Code, Codex, Cursor, etc. |
| OpenCode | Using the `/handoff` command | Any version with custom commands |
| Git | Detecting the project anchor | Optional |

The skill itself **requires no runtime**. Once installed, it is just files.

### Global install

Install once and it is available in every project.

```bash
# Detects the installed agent and asks only what it needs
npx skills add bladdy/handoff --skill handoff -g

# Non-interactive variant for OpenCode
npx skills add bladdy/handoff --skill handoff -g -a opencode --copy -y
```

Where it lands (OpenCode on Windows, Linux and macOS):

```text
~/.agents/skills/handoff/
├── SKILL.md
├── LICENSE
└── examples/
```

OpenCode also reads `~/.config/opencode/skills/`, which is the manual-install
path. Both work; do not install the same skill in both.

### Per-project install

The installer places the OpenCode skill in `.agents/skills/`, but OpenCode 2.3.2
**did not load it from that project path** in testing. The project path that does
work is `.opencode/skills/`. Move the folder after installing:

**Linux / macOS**

```bash
npx skills add bladdy/handoff --skill handoff -a opencode --copy -y
mkdir -p .opencode/skills
mv .agents/skills/handoff .opencode/skills/handoff
```

**Windows (PowerShell)**

```powershell
npx skills add bladdy/handoff --skill handoff -a opencode --copy -y
New-Item -ItemType Directory -Force .opencode\skills | Out-Null
Move-Item .agents\skills\handoff .opencode\skills\handoff
```

It ends up in `.opencode/skills/handoff/`. Because you moved it, `npx skills
update` no longer tracks it: to update, repeat both steps. If you prefer the
installer to track it, keep the copy in `.agents/skills/` and link it from
`.opencode/skills/handoff` (on Windows, a directory junction).

### Manual install (without `npx`)

Useful when Node is unavailable or you prefer copying files.

```bash
git clone --depth 1 https://github.com/bladdy/handoff.git /tmp/handoff-src

# Global for OpenCode
mkdir -p ~/.config/opencode/skills
cp -r /tmp/handoff-src/skills/handoff ~/.config/opencode/skills/handoff

# Per project, from the project root
mkdir -p .opencode/skills
cp -r /tmp/handoff-src/skills/handoff .opencode/skills/handoff
```

```powershell
git clone --depth 1 https://github.com/bladdy/handoff.git "$env:TEMP\handoff-src"

# Global for OpenCode
New-Item -ItemType Directory -Force "$HOME\.config\opencode\skills" | Out-Null
Copy-Item -Recurse "$env:TEMP\handoff-src\skills\handoff" "$HOME\.config\opencode\skills\handoff"

# Per project
New-Item -ItemType Directory -Force .opencode\skills | Out-Null
Copy-Item -Recurse "$env:TEMP\handoff-src\skills\handoff" .opencode\skills\handoff
```

### The `/handoff` command (OpenCode)

**Installing the skill does not install commands.** The command is a separate
file that OpenCode does not discover inside the skill folder.

| Scope | Destination file |
|---|---|
| Global | `~/.config/opencode/commands/handoff.md` |
| Per project | `.opencode/commands/handoff.md` |

**Linux / macOS**

```bash
# Global
mkdir -p ~/.config/opencode/commands
curl -fsSL https://raw.githubusercontent.com/bladdy/handoff/main/opencode/commands/handoff.md \
  -o ~/.config/opencode/commands/handoff.md

# Per project
mkdir -p .opencode/commands
curl -fsSL https://raw.githubusercontent.com/bladdy/handoff/main/opencode/commands/handoff.md \
  -o .opencode/commands/handoff.md
```

**Windows (PowerShell)**

```powershell
# Global
New-Item -ItemType Directory -Force "$HOME\.config\opencode\commands" | Out-Null
Invoke-WebRequest -Uri https://raw.githubusercontent.com/bladdy/handoff/main/opencode/commands/handoff.md `
  -OutFile "$HOME\.config\opencode\commands\handoff.md"

# Per project
New-Item -ItemType Directory -Force .opencode\commands | Out-Null
Invoke-WebRequest -Uri https://raw.githubusercontent.com/bladdy/handoff/main/opencode/commands/handoff.md `
  -OutFile ".opencode\commands\handoff.md"
```

Without the command the skill still works: ask the agent to "write a handoff" or
"resume from HANDOFF.md" and it activates from its description.

### Verify the install

```bash
# Installed skills (global)
npx skills list -g

# Installed skills in the current project
npx skills list
```

In OpenCode, open a new session: the `handoff` skill must appear among the
available ones. As an advanced check, if your version exposes the local API:

```bash
opencode api get /api/skill
```

It must list `handoff`. If you installed the command, `/handoff` must appear in
autocomplete.

### Update

```bash
# Global
npx skills update handoff -g -y

# All global skills
npx skills update -g -y
```

- **Project install moved to `.opencode/skills/`**: repeat the install and the
  move; `skills update` does not track it.
- **`/handoff` command**: download the file again with the commands above, or
  update it from the repository.
- To pin a specific version, use the tag: `bladdy/handoff@v2.1.0`.

### Uninstall

```bash
# Global skill
npx skills remove -g -s handoff -a opencode -y

# Project skill (if installed with the CLI)
npx skills remove -s handoff -a opencode -y
```

Check and clean up manually:

```bash
# Global
rm -rf ~/.agents/skills/handoff ~/.config/opencode/skills/handoff

# Project
rm -rf .opencode/skills/handoff

# Command
rm -f ~/.config/opencode/commands/handoff.md .opencode/commands/handoff.md
```

```powershell
Remove-Item -Recurse -Force "$HOME\.agents\skills\handoff","$HOME\.config\opencode\skills\handoff" -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force ".opencode\skills\handoff" -ErrorAction SilentlyContinue
Remove-Item -Force "$HOME\.config\opencode\commands\handoff.md",".opencode\commands\handoff.md" -ErrorAction SilentlyContinue
```

Note: with `--copy`, `skills remove` may unregister the skill but leave the
folder on disk. If it is still there, delete it by hand. `skills remove --all`
only removes lock-tracked skills; folders copied by hand are left alone.

### Windows, Linux and macOS

| Topic | Windows | Linux / macOS |
|---|---|---|
| `~` | `%USERPROFILE%` or `$HOME` | `$HOME` |
| Symlinks | May require Developer Mode | Work by default |
| Recommendation | Add `--copy` | The default link is fine |
| Example shell | PowerShell | bash / zsh |
| Paths | `C:\Users\<you>\...` | `/home/<you>/...` |

The installer needs Node 22.20 or later on all three platforms. The skill does not.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `npx: command not found` | Node missing or too old | Install Node 22.20+ and retry |
| `Failed to install 1` or warnings about other agents | The CLI targets previously selected agents | Limit it with `-a opencode` |
| `Found 0 skills` | The repo does not expose `skills/<name>/SKILL.md` | Use the direct path to the skill folder |
| The skill is missing in OpenCode | Copied to the project's `.agents/skills/` | Move it to `.opencode/skills/` |
| `/handoff` does not exist | The command is not installed | Copy `opencode/commands/handoff.md` into a commands directory |
| Two `handoff` entries | Installed in both `.config` and `.agents` | Keep one and restart the session |
| Symlink error on Windows | Insufficient permissions | Add `--copy` |
| `skills update` does nothing | Manual or moved install | Reinstall or update from the repo |

### Usage

```text
/handoff
/handoff resume
pass the context, I'll continue tomorrow
hand this off to a fresh agent — note the failing test
```

- `/handoff` with no arguments: writes or updates `HANDOFF.md`.
- `/handoff resume`: runs the recovery protocol first.
- Without OpenCode: just ask for a handoff; the skill activates from its
  description.

### No Git

The anchor changes shape, not purpose: absolute path, timestamp with timezone,
OS, and a **fingerprint** (file count + SHA-256 of the active files). On resume,
fingerprints are compared instead of commits. The skill never fails because a
repository is missing.

See [`skills/handoff/examples/HANDOFF.example.no-git.md`](skills/handoff/examples/HANDOFF.example.no-git.md).

### Resuming

1. Read the whole handoff before touching anything.
2. Recompute the anchor and classify it: `SAME`, `AHEAD`, `DIVERGED` or `NO-VCS`.
3. Verify every item against its own evidence — the written status is not taken
   on trust.
4. Emit a recovery report of ≤10 lines.
5. Only then run the next action, and update §2 and §6.

### Archiving

Before regenerating a handoff that still contains unresolved work, it is copied
to `.handoff/archive/HANDOFF-<UTC>.md` and the new anchor records `Supersedes:`.
Dated entries are never appended to `HANDOFF.md`: one file per handoff, never a
diary.

### Repository layout

```text
handoff/
├── skills/
│   └── handoff/                  # the skill (what npx skills installs)
│       ├── SKILL.md              # instructions, template and quality gate
│       ├── LICENSE               # copy that travels with the skill
│       └── examples/
│           ├── HANDOFF.example.md
│           └── HANDOFF.example.no-git.md
├── opencode/
│   └── commands/
│       └── handoff.md            # /handoff command (installed separately)
├── docs/
│   ├── RELEASING.md              # version policy and release checklist
│   └── VALIDATION.md             # commands run and their results
├── README.md
├── CHANGELOG.md
├── LICENSE
└── .gitattributes / .gitignore
```

### Validation performed

Run on 2026-12-01 on Windows 11, Node 24.22.3, `skills` CLI 1.9.1 and OpenCode
2.3.2:

| Check | Result |
|---|---|
| `npx skills add . --list` | `Found 1 skill`: `handoff` |
| Global install with `-g -a opencode --copy -y` | `Installed 1 skill` → `~/.agents/skills/handoff` |
| `opencode api get /api/skill` | `handoff` present at `~/.agents/skills/handoff/SKILL.md` |
| Project install with `-a opencode` | Copied to `.agents/skills/handoff`, **not loaded** by OpenCode 2.3.2 |
| Moved to `.opencode/skills/handoff` | `handoff` present in the OpenCode API |
| `skills-ref validate skills/handoff` | `Valid skill` |
| Global install from GitHub (`-g`) after publishing `v2.1.0` | `handoff` 2.1.0 at `~/.agents/skills/handoff`, hash identical to the repo |
| Project install from GitHub + move to `.opencode/skills` | Recognized by OpenCode |

The remote install was validated after publishing `v2.1.0`. Linux and macOS were
not tested: the commands are standard POSIX, but they were not executed here.
The full log is in [`docs/VALIDATION.md`](docs/VALIDATION.md).

### Honest limits

- **It does not run automatically** when OpenCode or any other app closes. It runs
  only when invoked.
- It is not a substitute for commits: a handoff describes state, it does not
  preserve it.
- It knows nothing about your deployment, credentials or access. If it is not in
  the project, it belongs under `Open questions`.
- `npx skills` installs the skill, not the `/handoff` command; those are two
  steps.

### Agent Skills compliance

`SKILL.md` follows the specification: `name` matches the folder (`handoff`),
`description` is under 1024 characters, and `license`, `compatibility` and
`metadata` are present. Validated with `skills-ref validate` (on Windows, with
`PYTHONUTF8=1`).

### License

MIT — see [`LICENSE`](LICENSE).
