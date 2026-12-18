# Spec Delta

## MODIFIED Requirements

### Requirement: El deploy está atado al publish exitoso y refleja solo lo publicado

La publicación de la docs SHALL ejecutarse como parte del mismo run del workflow
de publish a npm, después del job que publica, y SHALL ejecutarse solo si ese
publish terminó exitosamente y el run fue disparado por una release. El pipeline
SHALL buildear la librería y la docs desde el commit del tag publicado (no desde
el estado actual de `main`) y subir el resultado al hosting por SSH. La web NO
SHALL deployarse desde estados intermedios de `main` ni cuando el publish falló,
de modo que nunca muestre una versión que no existe en npm.

#### Scenario: Release nueva con publish exitoso

- **WHEN** se publica la versión X.Y.Z del paquete y el job de publish a npm termina en success
- **THEN** el pipeline SHALL buildear la docs desde el commit del tag X.Y.Z y actualizar el sitio, y el header SHALL mostrar X.Y.Z

#### Scenario: Publish fallido

- **WHEN** el job de publish a npm de la versión X.Y.Z termina en failure
- **THEN** el deploy de la docs NO SHALL ejecutarse y el sitio en producción NO SHALL cambiar

#### Scenario: Publish re-corrido tras un fallo

- **WHEN** el publish fallido de X.Y.Z se re-corre ("Re-run failed jobs") y termina en success
- **THEN** el deploy de la docs SHALL ejecutarse automáticamente desde el commit del tag X.Y.Z, sin intervención manual adicional

#### Scenario: Merge a main sin release

- **WHEN** se mergea a `main` un componente nuevo sin publicar release
- **THEN** el sitio en producción NO SHALL cambiar

#### Scenario: Publish manual sin release

- **WHEN** el workflow de publish se dispara manualmente (`workflow_dispatch`)
- **THEN** el deploy de la docs NO SHALL ejecutarse desde ese run
