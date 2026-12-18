# Spec Delta

## Purpose

Define las garantías de supply chain de los workflows de GitHub Actions del repositorio, para que el código que corre en CI (en especial el que publica a npm o tiene acceso a la clave SSH del hosting) no pueda cambiar sin un cambio revisado en este repo.

## ADDED Requirements

### Requirement: Las actions se referencian por SHA de commit completo
Toda referencia `uses:` a una action externa en `.github/workflows/` SHALL apuntar al SHA completo (40 caracteres hex) de un commit, con un comentario `# vX.Y.Z` del tag exacto que apunta a ese commit.

#### Scenario: Workflow con actions fijadas
- **WHEN** se inspeccionan las líneas `uses:` de `.github/workflows/` que no referencian al propio repo (`$/`)
- **THEN** cada una tiene la forma `owner/repo@<sha de 40 caracteres> # vX.Y.Z`

#### Scenario: Referencia por tag rechazada
- **WHEN** un cambio introduce `uses: owner/repo@v1`
- **THEN** GitHub rechaza la ejecución por la política de SHA obligatorio del repositorio

### Requirement: Las referencias fijadas se actualizan mediante PRs revisables
El repositorio SHALL proponer como pull requests las nuevas versiones de las actions usadas, con un período de espera mínimo de 7 días desde su publicación.

#### Scenario: Nueva versión de una action
- **WHEN** una action usada publica una versión nueva y pasaron al menos 7 días
- **THEN** se abre un PR que actualiza el SHA y su comentario de versión

### Requirement: El token del workflow tiene permisos mínimos
Cada workflow SHALL declarar `permissions: {}` a nivel workflow y cada job SHALL declarar solo los permisos que usa.

#### Scenario: Job nuevo sin permisos declarados
- **WHEN** se agrega un job que no declara `permissions`
- **THEN** su `GITHUB_TOKEN` no tiene ningún permiso

### Requirement: El checkout no deja credenciales persistidas
Los pasos de checkout SHALL deshabilitar la persistencia de credenciales.

#### Scenario: Pasos posteriores al checkout
- **WHEN** un paso lee la configuración git local del workspace
- **THEN** no encuentra el `GITHUB_TOKEN` guardado en ella

### Requirement: El job que publica no ejecuta código de dependencias
El job con `id-token: write` SHALL publicar un tarball construido por otro job sin ese permiso, sin hacer checkout, instalar dependencias ni correr scripts del proyecto.

#### Scenario: Script de instalación malicioso en una dependencia
- **WHEN** una dependencia ejecuta código durante la instalación
- **THEN** ese código corre en un job que no puede pedir un token OIDC ni publicar a npm

### Requirement: El job que usa los secretos de deploy no ejecuta código de dependencias
El job que recibe los secretos SSH SHALL subir un build de la docs producido por otro job sin acceso a esos secretos, sin instalar dependencias ni correr scripts del proyecto.

#### Scenario: Script de instalación malicioso en una dependencia de la docs
- **WHEN** una dependencia de `docs/` ejecuta código durante la instalación o el build
- **THEN** ese código corre en un job sin acceso a la clave SSH, y no puede alterar el job que hace el deploy

### Requirement: Los valores de secretos y variables no se interpolan en scripts
Los pasos `run:` SHALL recibir secretos, variables y datos del evento a través de variables de entorno, nunca por expansión `${{ }}` dentro del script.

#### Scenario: Valor con caracteres de shell
- **WHEN** un secreto o una variable contiene comillas o `$(…)`
- **THEN** el script lo trata como dato y no lo ejecuta

### Requirement: Los workflows no usan triggers privilegiados encadenados
Los workflows SHALL NOT usar `workflow_run` ni `pull_request_target`. El encadenamiento entre workflows SHALL hacerse con workflows reutilizables llamados explícitamente.

#### Scenario: Deploy después del publish
- **WHEN** se necesita que un workflow corra después de otro
- **THEN** el segundo se declara con `workflow_call` y el primero lo invoca como job con `needs:` usando la sintaxis self-repository (`$/`)

### Requirement: Los workflows de publicación no usan caché
Los workflows que publican el paquete SHALL deshabilitar toda caché de dependencias o herramientas.

#### Scenario: Setup de Node en el publish
- **WHEN** se inspecciona `setup-node` en el workflow de publicación
- **THEN** la caché del gestor de paquetes está deshabilitada explícitamente

### Requirement: Los workflows pasan el análisis estático de seguridad
El CI SHALL analizar `.github/` con un auditor de seguridad de workflows de versión fija y fallar ante hallazgos.

#### Scenario: Action sin fijar introducida en un PR
- **WHEN** un PR agrega una action por tag, un permiso de más o una interpolación insegura
- **THEN** el check de análisis de workflows falla
