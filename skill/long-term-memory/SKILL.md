---
name: Long-term Memory
description: Protocolo de memoria a largo plazo para proyectos OpenCode. Inicializa la estructura .memory/ y el bloque en AGENTS.md si no existen. Lee .memory/CORTEX.md al inicio de sesión, escribe sesiones, neuronas, decisiones y lecciones según corresponda. Úsala cuando el usuario pida inicializar o activar memoria, mantener memoria del proyecto, registrar decisiones, documentar aprendizajes, consultar conocimiento persistente, o pregunte qué aprendimos, qué decidimos o el historial del proyecto.
license: MIT
compatibility: Requires the project to contain a .memory/ directory with CORTEX.md and the templates. No external runtimes required; uses only file read/write. The skill ships a copy of the memory structure in assets/memory/ for bootstrapping new projects.
metadata:
  author: CrimsonKnight90
  version: "0.2.1"
  opencode/autoinvoke: true
allowed-tools: read, write, edit, bash
---

# Long-term Memory

Protocolo de memoria a largo plazo para proyectos gestionados con OpenCode. La memoria vive en `.memory/` del proyecto actual (ignorada en git en proyectos destino) y se estructura en cuatro tipos: neuronas, sesiones, decisiones y lecciones.

## 0. Bootstrap / Initialization

Si el usuario pide inicializar o activar la memoria en este proyecto, o si detectas que falta `.memory/CORTEX.md` o que `AGENTS.md` no contiene el bloque `## Long-term memory`, ejecuta este bootstrap (solo tras confirmación del usuario):

1. **Copia la estructura de memoria.** Crea `.memory/` en la raíz del proyecto si no existe. Para copiar `assets/memory/`, **prefiere leer cada archivo con la herramienta `read` y escribirlo con `write`** en `.memory/<ruta-relativa>` (es más fiable entre Windows/Linux/macOS que los comandos de shell con wildcards como `Copy-Item .memory\*` o `cp -r`). Asegúrate de crear explícitamente los directorios necesarios (`archive/`, `neurons/`, `sessions/`) y el archivo vacío `.memory/archive/.gitkeep`.

   Archivos mínimos que deben quedar creados en `.memory/`:
   - `.memory/CORTEX.md`
   - `.memory/decisions.md`
   - `.memory/lessons.md`
   - `.memory/archive/.gitkeep` (vacío)
   - `.memory/neurons/_example.md`
   - `.memory/neurons/_template.md`
   - `.memory/sessions/_template.md`

   Busca `assets/memory/` en estas ubicaciones, en orden:
   - Global (instalación con `npx skills add`): `~/.agents/skills/long-term-memory/assets/memory/` (en Windows vía bash: `$HOME/.agents/skills/long-term-memory/assets/memory/`)
   - Global OpenCode: `~/.config/opencode/skills/long-term-memory/assets/memory/`
   - Proyecto: `.opencode/skills/long-term-memory/assets/memory/`
   - Proyecto alternativo: `.agents/skills/long-term-memory/assets/memory/`

   Si no encuentras `assets/memory/`, informa al usuario de que la skill está incompleta y pídele que la reinstale o actualice con `npx skills update -g`. Si algún archivo individual falta en `assets/`, no inventes contenido vacío: informa del archivo faltante.

2. **Actualiza `.gitignore`.** Añade `.memory/` al `.gitignore` del proyecto (créalo si no existe; comprueba antes que la línea `.memory/` no esté ya para no duplicarla).

3. **Actualiza `AGENTS.md`.** Asegúrate de que `AGENTS.md` en la raíz contiene el siguiente bloque. Si no existe el archivo, créalo con este contenido. Si existe, añade el bloque al final sin borrar lo que ya haya:

````markdown
## Long-term memory

Persistent memory lives in `.memory/` (git-ignored).

- **Before answering any question about the project, its history, or previous decisions**: read `.memory/CORTEX.md` and follow the neuron index.
- **At session start**: read only `.memory/CORTEX.md`.
- **During the task**: if the topic is in the neuron index, open only that neuron file.
- **When an episode ends**: append an entry to `.memory/sessions/YYYY-MM.md` using the What/Why/Learned/Files/Next schema.
- **New reusable concept**: create `.memory/neurons/<slug>.md` from `.memory/neurons/_template.md` and add its line to the `.memory/CORTEX.md` index.
- **Durable decision**: append to `.memory/decisions.md`.
- **Mistake to avoid**: append to `.memory/lessons.md`.
- **Never read** neurons, sessions, decisions, or lessons unrelated to the current task.