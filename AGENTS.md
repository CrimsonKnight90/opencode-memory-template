# Memoria — plantilla

Este repositorio es la plantilla del sistema de memoria a largo plazo.
Para usarlo en un proyecto tienes dos opciones:

**Opción A — instalación automática con la skill (recomendada):**

1. Instala la skill: `npx skills add CrimsonKnight90/opencode-memory-template --skill long-term-memory -a opencode`
2. Pide a OpenCode: "Inicializa la memoria a largo plazo en este proyecto"
3. La skill copiará `assets/memory/` a `.memory/`, actualizará `.gitignore`, añadirá el bloque de memoria a `AGENTS.md` y copiará los comandos `/session` y `/archivar` a `.opencode/command/`.
4. Reinicia OpenCode / abre una sesión nueva.

**Opción B — copia manual:**

1. Copia la carpeta `.memory/` a la raíz del proyecto.
2. Añade `.memory/` a su `.gitignore`.
3. Copia el bloque `## Long-term memory` de abajo en el `AGENTS.md` del proyecto.
4. Copia `.opencode/command/session.md` y `.opencode/command/archivar.md` al proyecto.

> **Nota**: en este repositorio plantilla, `.memory/` SÍ está versionado (es el contenido de la plantilla).
> La marca "git-ignored" del bloque siguiente aplica solo cuando copies la estructura a un proyecto destino.

## Long-term memory

Persistent memory lives in `.memory/` (git-ignored in target projects).

- **At session start**: read only `.memory/CORTEX.md`. Then, if `.memory/sessions/YYYY/MM/YYYY-MM-DD.md` exists for today, read only its latest entry to recover the last `Next`; do not read other sessions.
- **Before answering any question about the project, its history, or previous decisions**: read `.memory/CORTEX.md` and follow the neuron index.
- **During the task**: if the topic is in the neuron index, open only that neuron file.
- **When an episode ends**: append an entry to `.memory/sessions/YYYY/MM/YYYY-MM-DD.md` using the What/Why/Learned/Files/Next schema (template: `.memory/sessions/_template.md`). Create year/month directories and the daily file if missing.
- **Auto-close**: when the user signals completion ("listo", "terminamos", "cerramos", "ya está", "gracias", "final") or after you deliver a final summary of a completed task that changed files or produced a discovery, close the episode without being asked: create/update neurons, append decisions/lessons if applicable, and append the session entry.
- **New reusable concept**: create `.memory/neurons/<slug>.md` from `.memory/neurons/_template.md` and add its line to the `.memory/CORTEX.md` index.
- **Durable decision**: append to `.memory/decisions.md`.
- **Mistake to avoid**: append to `.memory/lessons.md`.
- **Never read** neurons, sessions, decisions, or lessons unrelated to the current task.
- **Commands**: `/session` closes the current episode deterministically; `/archivar` runs memory maintenance with confirmation.

## Versionado y releases

Este repositorio usa SemVer para versionar la plantilla y la skill.

- **Archivo de versión**: `skill/long-term-memory/SKILL.md`, campo `metadata.version` (formato `X.Y.Z`).
- **Registro de cambios**: `CHANGELOG.md` (formato Keep a Changelog).
- **Política de bump** (Conventional Commits):
  - `fix:`, `docs:`, `chore:`, `refactor:` → **patch** (0.1.0 → 0.1.1)
  - `feat:` → **minor** (0.1.0 → 0.2.0)
  - `BREAKING CHANGE:` o `!` → **major** (0.1.0 → 1.0.0)
- **Tags**: anotados con prefijo `v` (ej. `v0.3.0`).
- **Después de cada cambio que afecte a la plantilla o a la skill**: propón el bump de versión, la entrada en `CHANGELOG.md` y el tag; no ejecutes `git add`, `git commit`, `git tag` ni `git push` sin confirmación explícita del usuario.