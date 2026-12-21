# Design

## Context

- **Workflows actuales:**
  - `publish.yml` ("Publish to NPM", un job con `id-token: write`: checkout, pnpm, build, `npm publish --provenance` vía Trusted Publisher).
  - `deploy-docs.yml`: `workflow_run` sobre "Publish to NPM" + `workflow_dispatch`; un job que buildea lib y docs y hace rsync por SSH con los secretos `SSH_HOST`, `SSH_USER` y `SSH_PRIVATE_KEY`, y las variables `SSH_TARGET`, `SSH_PORT` y `DOCS_BASE`.
- **Configuración del repo:**
  - `sha_pinning_required: true` y `default_workflow_permissions: read`.
  - Sin rulesets ni environments.
- **Tooling:**
  - La raíz usa pnpm, con versión fijada por `packageManager: pnpm@10.28.2`.
  - `docs/` usa npm, con `package-lock.json` y `"@fethabo/animated-ui": "file:.."`; `npm ci` funciona con el lockfile actual.
- **Diferencia con el último release:** `main` difiere de `@fethabo/animated-ui@0.8.0` solo en tooling (lockfiles, workflows, openspec), sin cambios en `src/` ni en `docs/`.

Motivación: ver proposal.md. Requisitos: los specs de este change.

## Goals / Non-Goals

**Goals:**
- Mismo modelo que tagman (change `harden-publish-workflow` + `add-ci-workflow`), adaptado a que acá hay un segundo secreto sensible (la clave SSH) y un segundo gestor de paquetes (npm en `docs/`).
- Que ni el token OIDC ni la clave SSH convivan en un job con código de dependencias.

**Non-Goals:**
- Los follow-ups de proposal.md: vulnerabilidades de `docs/`, environment para los secretos SSH, `known_hosts` fijo y Dependabot npm.
- Matriz de SO o de versiones de Node.

## Decisions

### D1. Mismas versiones de actions que tagman, re-verificadas
`checkout` v7.0.1, `pnpm/action-setup` v6.1.1, `setup-node` v7.2.0, `upload-artifact` v7.0.2, `download-artifact` v8.0.2 y `zizmor-action` v0.9.2. Los cambios incompatibles de estos saltos mayores ya se revisaron en tagman: ninguno afecta este uso.
- Cada SHA se re-resuelve con `gh api repos/<owner>/<repo>/commits/<tag> --jq .sha`; se usa `commits/` porque `git/refs/tags/` devuelve el objeto tag en los tags anotados.
- `pnpm/action-setup` va sin `version:` y lee `packageManager`, como hoy.

### D2. `deploy-docs.yml` como workflow reutilizable
- **Triggers:** `workflow_call`, con los tres secretos declarados como `required`, y `workflow_dispatch`, que queda como fallback manual.
- **Llamada desde `publish.yml`:** el job `deploy-docs` usa `uses: $/.github/workflows/deploy-docs.yml` (sintaxis self-repository: no depende del filesystem del runner y cuenta como referencia fijada para `sha_pinning_required`; `./` no), con `needs: publish`, `if: github.event_name == 'release'` y los secretos pasados uno por uno, sin `secrets: inherit`.
- **Ref de checkout:** en `workflow_call`, `github.sha` es el del run que llama, o sea el commit del tag del release. En `workflow_dispatch` es la ref elegida. El checkout por defecto sirve para los dos casos, así que desaparece el `ref: head_sha || ref`.
- **Re-run:** "Re-run failed jobs" sobre un publish fallido vuelve a correr `publish` y después `deploy-docs`, que es el escenario de la spec.
- Alternativa descartada: mantener `workflow_run` y suprimir el hallazgo de zizmor. `workflow_run` corre con el contexto privilegiado de la rama por defecto, y el acople por nombre ("Publish to NPM") se rompe sin dar error.

### D3. El deploy se separa en `build-docs` → `deploy`
- **`build-docs`** (`contents: read`): checkout, pnpm, Node, `pnpm install --frozen-lockfile`, `pnpm run build`, y en `docs/` `npm ci` + `npm run build` con `DOCS_BASE` pasado por `env`. Sube `docs/dist` como artifact (retención de 1 día).
- **`deploy`** (`permissions: {}`): `download-artifact` a `docs/dist`, setup de la clave y keyscan, y rsync. No hace checkout ni instala nada.
  - Conserva la lógica de reintentos que exige la spec `docs-deploy`.
  - Conserva la `concurrency: deploy-docs`, ahora a nivel de job.
- **Variables:** todo `secrets.*` y `vars.*` llega por `env:` (`SSH_HOST`, `SSH_USER`, `SSH_PORT`, `SSH_TARGET`). La clave se escribe con `printf '%s\n' "$SSH_PRIVATE_KEY"`.
- **`npm ci` en vez de `npm install`:** respeta el lockfile y falla si está desincronizado.

### D4. `publish.yml` igual que en tagman, con las dos lecciones del smoke test
- `build` sube el tarball; `publish` lo publica sin checkout. Sin caché.
- `mkdir -p pkg && npm pack --pack-destination pkg`: `--pack-destination` no crea la carpeta.
- `npm publish ./pkg/*.tgz`: sin el `./`, npm interpreta `pkg/x.tgz` como el atajo de GitHub `owner/repo`.
- La validación de Trusted Publisher lee el `package.json` del tarball.
- Se sacan los comentarios de "el nombre es contrato con deploy-docs.yml".

### D5. CI en Ubuntu, con build de la docs
`ci.yml` corre en PRs y en push a `main`, con `concurrency` por ref. Jobs:
- `test`: install, `pnpm typecheck`, `pnpm test`, `pnpm build`.
- `docs`: install, build de la lib, `npm ci` y `npm run build` en `docs/`. Corre las validaciones de contenido del `prebuild`.
- `audit`: `pnpm audit --prod --audit-level moderate`. Solo la raíz; `docs/` queda como follow-up.
- `zizmor`: v1.33.1, `advanced-security: false`.

### D6. Simulación local fiel al runner
Cada paso de shell nuevo se prueba con el comando exacto, desde el mismo directorio de trabajo y partiendo del mismo estado que el runner. Las dos fallas de tagman (#90, #91) salieron de simular de otra forma.

### D7. Ruleset nuevo, después del primer run verde
`animated-ui` no tiene protección en `main`. Se crea un ruleset como el de tagman: PR obligatorio y los checks `test`, `docs`, `audit` y `zizmor` como requeridos. Va después del merge, cuando los checks ya corrieron y aparecen en el buscador.

### D8. Sin `.htaccess`: el artifact no lleva archivos ocultos

`actions/upload-artifact` excluye archivos ocultos por defecto. En el smoke test de deploy, `docs/public/.htaccess` no viajó en `docs-dist` y `rsync --delete` lo borró del server. No hubo impacto: el server es nginx, que no lee `.htaccess`, y las rutas profundas siguen respondiendo 200 por el `try_files`. Se borra el archivo y se quita de la spec en vez de agregar `include-hidden-files: true`, que subiría al server cualquier dotfile que termine en `docs/dist`.

## Risks / Trade-offs

- [El deploy real solo se ejercita con un release o un dispatch, y un dispatch deploya a producción] → el smoke test usa `workflow_dispatch` de `deploy-docs.yml` desde `main`. `main` difiere de 0.8.0 solo en tooling, así que el sitio resultante es el mismo de 0.8.0.
- [El smoke test de publish no valida la firma de provenance: npm rechaza la versión repetida antes de firmar] → se confirma en el próximo release real, revisando el badge en npmjs.com.
- [Reutilizable + `needs:` cambia cómo se ve el deploy en Actions: ya no es un run aparte de "Deploy Docs to Hostinger", sino un job dentro de "Publish to NPM"] → aceptado. El `workflow_dispatch` manual sigue apareciendo como su propio workflow.
- [`ssh-keyscan` confía en la primera host key que recibe] → se mantiene, porque la spec `docs-deploy` lo modela con reintentos. Queda como follow-up.
- [El job `docs` del CI hereda las 10 vulnerabilidades de `docs/`, aunque solo en build, sin secretos ni token] → aceptado hasta el change de dependencias de la docs.

## Migration Plan

1. PR con los cuatro archivos de `.github/` y el change. CI en verde en el propio PR: `ci.yml` corre sobre sí mismo.
2. Merge.
3. Crear el ruleset de `main` (manual).
4. Smoke test de publish: `gh workflow run publish.yml --ref main`, con 0.8.0 ya publicada. Resultado esperado: falla solo por "cannot publish over", y `deploy-docs` queda skipped porque el evento no es un release.
5. Smoke test de deploy: `gh workflow run deploy-docs.yml --ref main`, que publica el sitio de 0.8.0.

Rollback: revertir el merge. Los workflows anteriores igual no corren mientras siga activo `sha_pinning_required`, así que un rollback también requiere desactivar esa política.
