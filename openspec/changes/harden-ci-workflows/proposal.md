# Proposal

## Why

Los dos workflows de `.github/workflows/` (`publish.yml`, `deploy-docs.yml`) referencian `actions/checkout@v5`, `pnpm/action-setup@v4` y `actions/setup-node@v5` por tag mayor. Un tag es mutable: si se compromete la cuenta del maintainer de una action, la próxima corrida ejecuta código ajeno (caso `tj-actions/changed-files`, marzo 2025; ver https://www.stephane-robert.info/en/docs/github-actions/security/pin-by-sha/). Acá eso significa:

- en `publish.yml`, que tiene `id-token: write`, publicar un `@fethabo/animated-ui` alterado con provenance válida;
- en `deploy-docs.yml`, robar la clave SSH del hosting.

Además, el repo ya tiene activo `sha_pinning_required: true`, así que **hoy los dos workflows no pueden correr**: el próximo release fallaría en "Set up job".

zizmor 1.33.1 reporta 8 hallazgos high y 3 medium sobre `.github/`:
- `dangerous-triggers`: `workflow_run`;
- `cache-poisoning` en el publish;
- 6 actions sin fijar;
- `artipacked`: credenciales persistidas por checkout;
- `excessive-permissions`: `deploy-docs.yml` sin `permissions`;
- 3 `template-injection`: `secrets.*` y `vars.*` interpolados en `run:`.

Tampoco hay CI: los PRs se mergean sin correr typecheck, tests ni build, y la docs solo se buildea al deployar, después de haber publicado.

## What Changes

- Todas las actions se fijan por SHA de 40 caracteres, con `# vX.Y.Z`. `.github/dependabot.yml` las mantiene (`github-actions`, semanal, `cooldown` de 7 días).
- `permissions: {}` a nivel workflow y permisos mínimos por job. `persist-credentials: false` en todos los checkouts.
- `publish.yml` se separa en jobs:
  - `build`: instala, compila y empaqueta, sin acceso al token OIDC.
  - `publish`: solo `id-token: write`; descarga el tarball y lo publica, sin checkout ni instalación.
  - Sin caché en `setup-node`.
- El deploy de la docs deja de usar `workflow_run`. `deploy-docs.yml` pasa a ser un **workflow reutilizable** (`workflow_call` + `workflow_dispatch`), llamado desde `publish.yml` con `needs: publish` solo en releases.
- `deploy-docs.yml` se separa en jobs:
  - `build-docs`: instala y buildea; sin secretos.
  - `deploy`: solo secretos SSH; descarga `docs/dist` y hace rsync, sin instalar nada.
  - Los `secrets.*` y `vars.*` pasan por `env:`.
  - `npm install` pasa a `npm ci`.
- Nuevo `ci.yml` (PRs y push a `main`), con cuatro jobs: `test` (typecheck, vitest y build en Ubuntu), `docs` (build de la docs contra la lib), `audit` (`pnpm audit --prod`) y `zizmor`.
- Manual (configuración del repo): ruleset para `main` que exija PR y los checks de CI.

**Follow-ups, fuera de alcance:**
- Las 10 vulnerabilidades de `npm audit` en `docs/` (1 critical, 4 high: react-router, postcss, nanoid, semver…). El paquete publicado está limpio. Van en un change aparte, porque react-router 6→7 puede romper la docs.
- Mover los secretos SSH a un environment protegido (hoy son de repo).
- Reemplazar `ssh-keyscan`, que confía en la primera host key que recibe, por un `known_hosts` fijo guardado como secreto o variable.
- Dependabot para los ecosistemas npm.

## Capabilities

### New Capabilities
- `ci-workflow-security`: garantías de supply chain de los workflows: actions fijadas por SHA y actualizadas por PR, permisos mínimos, sin credenciales persistidas, sin caché en publish, sin triggers inseguros, separación entre el código de dependencias y los jobs con token OIDC o secretos, y análisis estático de `.github/`.
- `continuous-integration`: qué se verifica automáticamente sobre cada PR y push a `main`.

### Modified Capabilities
- `docs-deploy`: el deploy pasa de dispararse con `workflow_run` al completarse "Publish to NPM" a correr como job dentro del mismo run del publish, después de `publish` y solo en releases. Las garantías no cambian: solo tras un publish exitoso, desde el commit del tag, y re-correr un publish fallido dispara el deploy.

## Impact

- `.github/workflows/publish.yml` (reestructurado; el nombre del archivo no cambia porque Trusted Publisher lo referencia), `.github/workflows/deploy-docs.yml` (reestructurado), `.github/workflows/ci.yml` y `.github/dependabot.yml` (nuevos).
- El nombre "Publish to NPM" deja de ser un contrato entre workflows.
- Sin cambios en `src/`, en el paquete publicado ni en la docs.
- Se destraba el release, que hoy está bloqueado por la política de SHA.
- Cubre la tarea 5.1 pendiente de `build-tooling-pnpm`: el smoke test de este change ejercita `pnpm install --frozen-lockfile` + build en CI real.
