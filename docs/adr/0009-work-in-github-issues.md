# 0009. La feina es porta a GitHub Issues

- **Data:** 2026-11-04
- **Estat:** Accepted
- **Substitueix:** la part de `tasks.md` del [0001](0001-project-knowledge-files.md)

## Context

La feina oberta vivia a `tasks.md`, un fitxer per repo. No hi havia cap vista de tots els repos
alhora, i res no lligava una tasca amb el commit o la PR que la tancava. El 2026-11-04 cada element
obert es va convertir en un issue de GitHub, visible al tauler Backlog del propietari.

## Decisió

- La feina oberta és un issue de GitHub, amb etiquetes `type:*`, `priority:*` i `area:*`.
- La feina acabada tanca el seu issue des del commit o la PR (`Fixes #N`).
- `tasks.md` s'esborra. La seva història queda a git.

## Conseqüències

+ Un sol tauler per a tots els repos, i cada tasca enllaça amb el canvi que la va tancar.
− Seguir la feina depèn de GitHub: es llegeix amb `gh` o al web, no en un fitxer.
