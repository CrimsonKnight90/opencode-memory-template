# Memoria

Plantilla de memoria a largo plazo para proyectos gestionados con OpenCode.

## Estructura

- `.memory/CORTEX.md` — índice y reglas de lectura (se carga siempre).
- `.memory/neurons/` — conocimiento atómico por concepto.
- `.memory/sessions/` — registro episódico append-only (`YYYY-MM.md`).
- `.memory/decisions.md` — decisiones durables.
- `.memory/lessons.md` — errores a no repetir.
- `.memory/archive/` — neuronas obsoletas o sesiones antiguas.

## Uso en un proyecto

1. Copia `.memory/` a la raíz del proyecto.
2. Añade `.memory/` a `.gitignore` del proyecto.
3. Copia el bloque `## Long-term memory` de `AGENTS.md` en el `AGENTS.md` del proyecto.
4. Reinicia OpenCode. La IA leerá `.memory/CORTEX.md` al inicio de cada sesión.

## Idioma

- Estructura y encabezados: inglés (menos tokens, consistencia).
- Contenido de neuronas/sesiones: español (comodidad al escribir).

## Notas

- En esta plantilla, `.memory/` **sí** está versionado. En los proyectos destino, se ignora con `.gitignore`.
- `neurons/_example.md` y `neurons/_template.md` son ilustrativos; no son neuronas reales y no deben listarse en el índice de `CORTEX.md`.
- `archive/` se mantiene con un `.gitkeep` para que git versione la carpeta vacía.