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

### Requirement: El build produce un sitio estático con fallback SPA para URLs limpias

`docs/` SHALL buildear a un directorio estático autocontenido servible por un
servidor web con fallback SPA (rutas no-archivo → `index.html`), de modo que las
rutas de la SPA (`/es/components/<slug>`) funcionen con acceso directo y recarga
sin 404. El repo SHALL incluir la configuración de fallback documentada para el
servidor objetivo (nginx `try_files`). El sitio NO SHALL depender de archivos
ocultos (como `.htaccess`), porque el artifact del deploy no los incluye.

#### Scenario: Recarga de una ruta profunda en el hosting

- **WHEN** el usuario recarga `https://<host>/en/components/marquee` en el servidor de producción
- **THEN** el servidor SHALL responder `index.html` y la app SHALL renderizar la vista de Marquee (no un 404)

#### Scenario: Configuración de servidor incluida en el repo

- **WHEN** un mantenedor prepara el servidor
- **THEN** el repo SHALL proveer un ejemplo de configuración con el fallback SPA (`deploy/nginx.conf.example`) que documente el `root` y el `try_files`
