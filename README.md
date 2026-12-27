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
- `skill/long-term-memory/assets/memory/` — copia de la estructura que la skill usa para bootstrapping.

## Instalación en un proyecto

### Opción A — vía skill (recomendada)

1. Instala la skill una vez (global para todos tus proyectos):

```bash
npx skills add CrimsonKnight90/opencode-memory-template --skill long-term-memory -a opencode
```

Cuando pregunte el alcance, elige **Global** si quieres usarla en todos los repos sin reinstalar.

2. Abre OpenCode en el proyecto destino y pide:

> "Inicializa la memoria a largo plazo en este proyecto"

3. La skill ejecuta el bootstrap:
   - Copia `assets/memory/` a `.memory/` en la raíz del proyecto.
   - Añade `.memory/` al `.gitignore`.
   - Crea o actualiza `AGENTS.md` con el bloque `## Long-term memory`.
   - Avisa de que hay que reiniciar OpenCode.

4. Reinicia OpenCode / abre una sesión nueva. La IA leerá `.memory/CORTEX.md` al inicio.

### Opción B — copia manual

1. Copia `.memory/` a la raíz del proyecto.
2. Añade `.memory/` a `.gitignore`.
3. Copia el bloque `## Long-term memory` de `AGENTS.md` en el `AGENTS.md` del proyecto.
4. Reinicia OpenCode. La IA leerá `.memory/CORTEX.md` al inicio de cada sesión.

## Skill instalable

El repositorio incluye una skill instalable en `skill/long-term-memory/SKILL.md`.

La skill tiene `opencode/autoinvoke: true`, así que OpenCode la considerará proactivamente al detectar tareas relacionadas con memoria del proyecto: inicializar memoria, registrar decisiones, documentar aprendizajes, consultar conocimiento previo, etc.

## Idioma

- Estructura y encabezados: inglés (menos tokens, consistencia).
- Contenido de neuronas/sesiones: español (comodidad al escribir).

## Notas

- En esta plantilla, `.memory/` **sí** está versionado. En los proyectos destino, se ignora con `.gitignore`.
- `neurons/_example.md` y `neurons/_template.md` son ilustrativos; no son neuronas reales y no deben listarse en el índice de `CORTEX.md`.
- `archive/` se mantiene con un `.gitkeep` para que git versione la carpeta vacía.
- Si actualizas la plantilla en GitHub, ejecuta `npx skills update -g` para actualizar la skill instalada globalmente.