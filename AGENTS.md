# Memoria — plantilla

Este repositorio es la plantilla del sistema de memoria a largo plazo.
Para usarlo en un proyecto:

1. Copia la carpeta `.memory/` a la raíz del proyecto.
2. Añade `.memory/` a su `.gitignore`.
3. Copia el bloque `## Long-term memory` de abajo en el `AGENTS.md` del proyecto.

> **Nota**: en este repositorio plantilla, `.memory/` SÍ está versionado (es el contenido de la plantilla).
> La marca "git-ignored" del bloque siguiente aplica solo cuando copies la estructura a un proyecto destino.

## Long-term memory

Persistent memory lives in `.memory/` (git-ignored in target projects).

- **At session start**: read only `.memory/CORTEX.md`.
- **During the task**: if the topic is in the neuron index, open only that neuron file.
- **When an episode ends**: append an entry to `.memory/sessions/YYYY-MM.md` using the What/Why/Learned/Files/Next schema.
- **New reusable concept**: create `.memory/neurons/<slug>.md` from `.memory/neurons/_template.md` and add its line to the `.memory/CORTEX.md` index.
- **Durable decision**: append to `.memory/decisions.md`.
- **Mistake to avoid**: append to `.memory/lessons.md`.
- **Never read** neurons, sessions, decisions, or lessons unrelated to the current task.