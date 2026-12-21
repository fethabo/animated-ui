# Tasks

## 1. Pins y Dependabot

- [x] 1.1 Re-resolver SHA y tag exacto de las seis actions de design.md D1; verificar que cada tag exacto resuelve al SHA que se va a fijar
- [x] 1.2 Crear `.github/dependabot.yml` (`github-actions`, `directory: "/"`, semanal, `cooldown.default-days: 7`, prefijo `ci`); verificar que parsea como YAML

## 2. Publish

- [x] 2.1 Reestructurar `.github/workflows/publish.yml` en `build` → `publish` según D4, con `permissions: {}`, `persist-credentials: false` y `package-manager-cache: false`; verificar que `publish` no tiene checkout ni `pnpm` y que el archivo sigue llamándose `publish.yml`
- [x] 2.2 Simular localmente, desde la raíz y sin `pkg/` previa, los comandos exactos: `pnpm install --frozen-lockfile && pnpm run build`, `mkdir -p pkg && npm pack --pack-destination pkg`, la extracción `tar -xzOf … package/package.json` de la validación y `npm publish ./pkg/*.tgz --dry-run --provenance=false`; verificar nombre `@fethabo/animated-ui`, la misma lista de archivos que `npm publish --dry-run` desde el directorio, y borrar `pkg/` al terminar

## 3. Deploy de la docs

- [x] 3.1 Reescribir `.github/workflows/deploy-docs.yml` como workflow reutilizable (`workflow_call` con los 3 secretos `required` + `workflow_dispatch`) con los jobs `build-docs` y `deploy` según D2/D3, todos los `secrets.*`/`vars.*` por `env:`, `npm ci`, y conservando los reintentos de keyscan y rsync; verificar que `deploy` no tiene checkout ni instalación
- [x] 3.2 Agregar a `publish.yml` el job `deploy-docs` (`needs: publish`, `if: github.event_name == 'release'`, `uses: $/.github/workflows/deploy-docs.yml`, secretos explícitos); verificar que ya no queda ningún `workflow_run` ni referencia a "Publish to NPM" como contrato
- [x] 3.3 Simular localmente el tramo de build de la docs con los comandos exactos del job (desde la raíz: install + build de la lib; en `docs/`: `npm ci` + `npm run build`), y el script de escritura de la clave con un valor falso que contenga comillas y `$(...)`; verificar que `docs/dist/index.html` existe y que el valor falso se escribe literal, sin ejecutarse

## 4. CI

- [x] 4.1 Crear `.github/workflows/ci.yml` con los jobs `test`, `docs`, `audit` y `zizmor` según D5; verificar que todos los YAML parsean y que todas las líneas `uses:` externas cumplen `@<sha40> # vX.Y.Z`
- [x] 4.2 Correr localmente `pnpm typecheck`, `pnpm test`, `pnpm build` y `pnpm audit --prod --audit-level moderate`; verificar que todos pasan
- [x] 4.3 Correr `pipx run --spec zizmor==1.33.1 zizmor --gh-token … .github/`; verificar 0 hallazgos sin suprimir (hoy: 8 high, 3 medium)

## 5. Integración

- [x] 5.1 Commitear, pushear la rama `ci/harden-ci-workflows` y abrir el PR; verificar que los checks `test`, `docs`, `audit` y `zizmor` pasan en el PR
- [x] 5.2 (Manual, usuario) Después del merge, crear un ruleset para `main` con PR obligatorio y los cuatro checks requeridos; verificar con `gh api repos/fethabo/animated-ui/rulesets/<id>` las reglas `pull_request` y `required_status_checks`
- [x] 5.3 Smoke test de publish: con `npm view @fethabo/animated-ui version` igual a la versión de `main`, correr `gh workflow run publish.yml --ref main`; verificar que `build` pasa, que `publish` falla solo por "cannot publish over" y que `deploy-docs` queda skipped
- [x] 5.4 Smoke test de deploy: `gh workflow run deploy-docs.yml --ref main`; verificar que `build-docs` y `deploy` pasan y que el sitio sigue mostrando 0.8.0
- [x] 5.5 Borrar `docs/public/.htaccess` (el smoke test de 5.4 mostró que el artifact no lo incluye y `rsync --delete` lo borraba del server; el server es nginx y no lo usa) y quitar el `.htaccess` del requirement de fallback SPA en la spec `docs-deploy`

## Workflow follow-up

- Confirmar en el próximo release real que el publish sale con provenance y que el deploy de la docs corre como job del mismo run.
- Cerrar la tarea 5.1 de `build-tooling-pnpm` con la evidencia de 5.3.
- Changes aparte: vulnerabilidades de `docs/`, environment para los secretos SSH, `known_hosts` fijo, Dependabot npm.
