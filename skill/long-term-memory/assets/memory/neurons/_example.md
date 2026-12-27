# manifest-version-sync

<!-- Ejemplo ilustrativo. Renombra este archivo a <slug>.md y borra esta nota al usarlo como plantilla. -->

- **What**: La versión de la extensión se define en `manifest.json` bajo `"version"`.
- **Why**: Chrome lee esa versión al cargar la extensión; no existe `package.json`.
- **How**: Al hacer bump, actualizar `"version"` y crear tag `vX.Y.Z`.
- **Connects to**: [otro-concepto](otro-concepto.md), [concepto-relacionado](concepto-relacionado.md)
- **Files**: manifest.json, CHANGELOG.md
- **Verified**: 2026-12-26