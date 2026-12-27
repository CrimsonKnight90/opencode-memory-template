# Memoria — plantilla

Este repositorio es la plantilla del sistema de memoria a largo plazo.
Para usarlo en un proyecto tienes dos opciones:

**Opción A — instalación automática con la skill (recomendada):**

1. Instala la skill: `npx skills add CrimsonKnight90/opencode-memory-template --skill long-term-memory -a opencode`
2. Pide a OpenCode: "Inicializa la memoria a largo plazo en este proyecto"
3. La skill copiará `assets/memory/` a `.memory/`, actualizará `.gitignore` y añadirá el bloque de memoria a `AGENTS.md`.
4. Reinicia OpenCode / abre una sesión nueva.

**Opción B — copia manual:**

1. Copia la carpeta `.memory/` a la raíz del proyecto.
2. Añade `.memory/` a su `.gitignore`.
3. Copia el bloque `## Long-term memory` de abajo en el `AGENTS.md` del proyecto.

> **Nota**: en este repositorio plantilla, `.memory/` SÍ está versionado (es el contenido de la plantilla).
> La marca "git-ignored" del bloque siguiente aplica solo cuando copies la estructura a un proyecto destino.

## Long-term memory

Persistent memory lives in `.memory/` (git-ignored in target projects).

- **Before answering any question about the project, its history, or previous decisions**: read `.memory/CORTEX.md` and follow the neuron index.
- **At session start**: read only `.memory/CORTEX.md`.
- **During the task**: if the topic is in the neuron index, open only that neuron file.
- **When an episode ends**: append an entry to `.memory/sessions/YYYY-MM.md` using the What/Why/Learned/Files/Next schema.
- **New reusable concept**: create `.memory/neurons/<slug>.md` from `.memory/neurons/_template.md` and add its line to the `.memory/CORTEX.md` index.
- **Durable decision**: append to `.memory/decisions.md`.
- **Mistake to avoid**: append to `.memory/lessons.md`.
- **Never read** neurons, sessions, decisions, or lessons unrelated to the current task.

## Versionado y releases

Este repositorio usa SemVer para versionar la plantilla y la skill.

- **Archivo de versión**: `skill/long-term-memory/SKILL.md`, campo `metadata.version` (formato `X.Y.Z`).
- **Registro de cambios**: `CHANGELOG.md` (si no existe, créalo con formato Keep a Changelog al primer release).
- **Política de bump** (Conventional Commits):
  - `fix:`, `docs:`, `chore:`, `refactor:` → **patch** (0.1.0 → 0.1.1)
  - `feat:` → **minor** (0.1.0 → 0.2.0)
  - `BREAKING CHANGE:` o `!` → **major** (0.1.0 → 1.0.0)
- **Tags**: anotados con prefijo `v` (ej. `v0.2.0`).
- **Después de cada cambio que afecte a la plantilla o a la skill**: actualiza `metadata.version`, añade entrada al `CHANGELOG.md` y crea el tag correspondiente.
- **Nunca** hagas `git push` sin confirmación del usuario.