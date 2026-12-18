# Spec Delta

## Purpose

Define qué verifica el repositorio de forma automática sobre cada pull request y cada push a `main`, para que una regresión de la librería o de la docs se detecte antes del merge y no al publicar o deployar.

## ADDED Requirements

### Requirement: Cada PR y cada push a main verifican la librería
Todo pull request contra `main` y todo push a `main` SHALL ejecutar typecheck, tests y build de la librería, instalando las dependencias exactamente desde el lockfile.

#### Scenario: PR con un test roto
- **WHEN** se abre un PR que hace fallar un test de vitest
- **THEN** el check de la librería falla

#### Scenario: Lockfile desactualizado
- **WHEN** un PR cambia un rango en `package.json` sin actualizar `pnpm-lock.yaml`
- **THEN** la instalación del CI falla

### Requirement: Cada PR verifica que la docs buildea contra la librería
El CI SHALL buildear la docs (incluidas sus validaciones de contenido) contra la librería construida desde el mismo commit, instalando las dependencias de la docs desde su lockfile.

#### Scenario: Componente sin documentación completa
- **WHEN** un PR agrega un componente cuya documentación hace fallar las validaciones del build de la docs
- **THEN** el check de docs falla antes del merge, y no recién al deployar tras un release

### Requirement: Las dependencias de producción del paquete se auditan en cada PR
El CI SHALL auditar las dependencias de producción del paquete publicado y fallar ante advisories moderate o mayores, en un check separado del de tests.

#### Scenario: Advisory nuevo
- **WHEN** se publica un advisory moderate que afecta a una dependencia de producción del paquete
- **THEN** el check de auditoría falla y los de tests y docs no se ven afectados

### Requirement: Los checks de CI son obligatorios para mergear a main
La protección de `main` SHALL exigir un PR y que los checks de CI pasen antes de mergear.

#### Scenario: PR con CI en rojo
- **WHEN** algún check requerido falla en un PR
- **THEN** GitHub no permite mergearlo sin bypass de administrador
