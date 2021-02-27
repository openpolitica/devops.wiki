# Wiki para repositorio Devops de OpenPolítica

En este repositorio se alojan varios scripts que tiene por finalidad automatizar tareas para el despliegue de otros repositorios de OpenPolítica.

Los scripts con los que se cuenta se pueden clasificar de la siguiente manera:

## Scripts para despliegue completo
### `deploy-all.sh` 
   Este script se encarga del despliegue completo de los servicios en el servidor, lo cual comprende, la instalación de los software requeridos para el despliegue de las aplicaciones, el despliegue del servidor proxy reverso, del backend, la base de datos y la actualización de la base de datos.
**Requiere:** Establecimiento de variables de entorno `HOST_DOMAIN` y `EMAIL_DOMAIN`.
**Ejemplo de uso:**
```bash
HOST_DOMAIN=midominio.com EMAIL_DOMAIN=email@mail.com ./deploy-all.sh
```

