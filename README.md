# opencode-memory-template

Plantilla de memoria a largo plazo para proyectos gestionados con OpenCode.

## Estructura

- `.memory/CORTEX.md` — índice y reglas de lectura (se carga siempre).
- `.memory/neurons/` — conocimiento atómico por concepto.
- `.memory/sessions/YYYY/MM/YYYY-MM-DD.md` — registro episódico append-only, un archivo por día.
- `.memory/decisions.md` — decisiones durables.
- `.memory/lessons.md` — errores a no repetir.
- `.memory/archive/` — neuronas obsoletas y carpetas de sesiones antiguas (`archive/sessions/YYYY/MM/`).
- `.opencode/command/session.md` — comando `/session` para cerrar el episodio.
- `.opencode/command/archivar.md` — comando `/archivar` para mantenimiento de memoria.
- `skill/long-term-memory/SKILL.md` — skill instalable con `opencode/autoinvoke: true`.
- `skill/long-term-memory/assets/memory/` — copia de la estructura para bootstrapping.
- `skill/long-term-memory/assets/commands/` — copia de los comandos para bootstrapping.

## Instalación en un proyecto

### Opción A — vía skill (recomendada)

1. Instala la skill una vez (global para todos tus proyectos):

```bash
npx skills add CrimsonKnight90/opencode-memory-template --skill long-term-memory -a opencode