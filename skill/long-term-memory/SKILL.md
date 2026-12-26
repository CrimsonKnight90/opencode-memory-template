---
name: Long-term Memory
description: Protocolo de memoria a largo plazo para proyectos OpenCode. Lee .memory/CORTEX.md al inicio de sesión, escribe sesiones, neuronas, decisiones y lecciones según corresponda. Úsala cuando el usuario pida mantener memoria del proyecto, registrar decisiones, documentar aprendizajes o consultar conocimiento persistente.
license: MIT
compatibility: Requires the project to contain a .memory/ directory with CORTEX.md and the templates. No external runtimes required; uses only file read/write.
metadata:
  author: CrimsonKnight90
  version: "0.1.0"
  opencode/autoinvoke: true
allowed-tools: read, write, edit, bash
---

# Long-term Memory

Protocolo de memoria a largo plazo para proyectos gestionados con OpenCode. La memoria vive en `.memory/` del proyecto actual (ignorada en git en proyectos destino) y se estructura en cuatro tipos: neuronas, sesiones, decisiones y lecciones.

## 1. When to Use

Activa esta skill cuando:

- El usuario pida "mantener memoria", "recordar", "documentar decisiones" o "registrar aprendizajes".
- Termine un episodio de trabajo y haya que escribir una entrada de sesión.
- Aparezca un concepto nuevo y reutilizable que merezca una neurona.
- Se tome una decisión durable o se descubra un error que no deba repetirse.
- El usuario pregunte por conocimiento previo del proyecto (decisiones, lecciones, neuronas existentes).

Si el proyecto **no** tiene `.memory/CORTEX.md`, no actúes: informa al usuario de que falta la estructura y sugiérele copiarla desde `opencode-memory-template`.

## 2. Reading Protocol (session start)

1. Lee **solo** `.memory/CORTEX.md`. No leas `neurons/`, `sessions/`, `decisions.md` ni `lessons.md` en bloque.
2. Si la tarea menciona un tema del índice de neuronas, abre **solo** esa neurona.
3. Si necesitas una decisión o lección concreta, usa búsqueda por palabra clave en el archivo correspondiente en lugar de leerlo completo.
4. Nunca cargues neuronas, sesiones, decisiones o lecciones que no estén relacionadas con la tarea actual.

## 3. Writing Protocol (session end)

Al cerrar un episodio de trabajo, decide qué tipo de memoria corresponde:

| Situación | Dónde escribir | Plantilla |
|---|---|---|
| Episodio de trabajo terminado | `.memory/sessions/YYYY-MM.md` | `sessions/_template.md` |
| Concepto nuevo y reutilizable | `.memory/neurons/<slug>.md` | `neurons/_template.md` |
| Decisión durable | `.memory/decisions.md` | Comentario al final del archivo |
| Error a no repetir | `.memory/lessons.md` | Comentario al final del archivo |

### Reglas de escritura

- **Sesiones**: append-only. Una entrada por episodio, con el esquema `What / Why / Learned / Files / Next`.
- **Neuronas**: crea el archivo desde `_template.md`, rellena los campos y **añade su línea al índice de `CORTEX.md`** en la misma sesión. Usa `kebab-case` para el nombre del archivo.
- **Decisiones**: append-only. Usa el formato `Decision / Reason / Consequence`.
- **Lecciones**: append-only. Usa el formato `Trap / Fix / Context`.
- **Promoción**: si un `Learned` de una sesión es lo bastante general, conviértelo en neurona. Si tres lecciones apuntan al mismo patrón, propón fusionarlas en una neurona o en una regla de `AGENTS.md`.
- **No escribas** en `archive/` salvo que estés archivando una neurona obsoleta o un archivo de sesión antiguo (>50 KB).

## 4. Lifecycle Rules

Consulta la tabla de ciclo de vida en `.memory/CORTEX.md` antes de archivar o promocionar. Las reglas clave:

- Neurona: se archiva si lleva >6 meses sin referencias o el concepto desaparece.
- Sesión: nunca se actualiza; si el archivo mensual supera ~50 KB, se mueve a `archive/`.
- Decisión: nunca se borra; si queda superseded, se añade una nota.
- Lección: se marca como promovida cuando se convierte en neurona o regla.

## 5. Language Convention

- **Estructura y encabezados**: inglés (menos tokens, consistencia).
- **Contenido de neuronas y sesiones**: español (comodidad del usuario al escribirlas).
- **Comentarios de plantilla**: pueden ir en español o inglés, pero sé consistente dentro de cada archivo.

## 6. Safety

- No leas ni escribas fuera de `.memory/` salvo que el usuario lo pida explícitamente.
- No hagas `git add` ni `git commit` de `.memory/` en proyectos destino (debe estar en `.gitignore`).
- Si `.memory/` no existe en el proyecto, no lo crees por tu cuenta: pide al usuario que copie la estructura desde la plantilla.