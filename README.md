# opencode-memory-template

Plantilla de memoria a largo plazo para proyectos gestionados con OpenCode.

## Estructura

- `.memory/CORTEX.md` — índice y reglas de lectura (se carga siempre).
- `.memory/neurons/` — conocimiento atómico por concepto.
- `.memory/sessions/` — registro episódico append-only (`YYYY-MM.md`).
- `.memory/decisions.md` — decisiones durables.
- `.memory/lessons.md` — errores a no repetir.
- `.memory/archive/` — neuronas obsoletas o sesiones antiguas.
- `skill/long-term-memory/SKILL.md` — skill instalable con `opencode/autoinvoke: true`.

## Uso en un proyecto

1. Copia `.memory/` a la raíz del proyecto.
2. Añade `.memory/` a `.gitignore` del proyecto.
3. Copia el bloque `## Long-term memory` de `AGENTS.md` en el `AGENTS.md` del proyecto.
4. Reinicia OpenCode. La IA leerá `.memory/CORTEX.md` al inicio de cada sesión.

## Skill instalable

El repositorio incluye una skill instalable en `skill/long-term-memory/SKILL.md`.

Para instalarla en un proyecto con OpenCode:

```bash
npx add-skill CrimsonKnight90/opencode-memory-template --skill long-term-memory -a opencode