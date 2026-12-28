---
description: Archiva memoria obsoleta tras confirmación
---
Ejecuta mantenimiento de memoria según `.memory/CORTEX.md`:

1. Lista neuronas con `Verified` de hace más de 6 meses o sin referencias en el índice de `CORTEX.md`. Propón moverlas a `.memory/archive/` y quitar su línea del índice.
2. Revisa carpetas de sesiones `.memory/sessions/YYYY/MM/` con más de 12 meses. Propón moverlas a `.memory/archive/sessions/YYYY/MM/`.
3. Pide confirmación explícita al usuario antes de mover cualquier archivo. No archives nada sin su aprobación.
4. No hagas `git add`, `git commit`, `git tag` ni `git push`.
