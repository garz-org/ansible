# PinEat · Ansible

Automatización con **Ansible** para preparar el servidor **CentOS 7** donde corre **PinEat**. Incluye además las tareas programadas de respaldo.

## Qué hace

`PlaybookMaster.yml` se ejecuta sobre el grupo de hosts `centos7`, con privilegios de root, y corre en orden:

1. **Configurar SSH** (`tareas/ConfigurarSSH.yml`)
2. **Crear usuarios administradores** (`tareas/CrearUsuariosAdmin.yml`)
3. **Instalar paquetes base**: vim, git y php (`tareas/InstalarPaquetes.yml`)
4. **Quitar versiones viejas de Docker** (`tareas/EliminarDocker.yml`)
5. **Instalar Docker** (`tareas/InstalarDocker.yml`)

Tareas extra que se pueden correr por separado:

- `tareas/InstalarApache.yml`: instala Apache
- `tareas/ActualizarRepos.yml`: actualiza los repositorios

## Respaldos (crontab)

| Frecuencia | Respaldo | Destino |
|---|---|---|
| Cada 4 horas | Dump de la base `pineatDB` | Google Cloud Storage (`respaldos_db/`) |
| Cada 12 horas | `.tar.gz` de los archivos multimedia | Google Cloud Storage (`respaldos_archivos/`) |

## Uso

```bash
# completar las IPs y los usuarios en el archivo inventario
ansible-playbook -i inventario PlaybookMaster.yml
```

## Tecnologías

Ansible · YAML · CentOS 7 · Docker · cron · Google Cloud Storage (`gsutil`)

## Proyecto PinEat

[centOS7](https://github.com/garz-org/centOS7) · [docker](https://github.com/garz-org/docker) · [pineatDB](https://github.com/garz-org/pineatDB) · [frontend](https://github.com/garz-org/diseno-web) · [api-usuarios](https://github.com/garz-org/api-usuarios) · [api-posts](https://github.com/garz-org/api-posts) · [api-grupos](https://github.com/garz-org/api-grupos) · [backoffice](https://github.com/garz-org/backoffice)

## Autores

Proyecto del grupo **GARZ**, 3.º BH de la Escuela Superior de Informática (ESI, UTU), Uruguay, 2024.

| Integrante | Rol | Trabajo principal |
|---|---|---|
| **Anna Mourelle** | Coordinadora (líder) | Infraestructura (Ansible, Docker), APIs, backoffice, frontend y base de datos |
| **Zoé Cardoso** | Sub-coordinadora | Frontend, organización del [tablero del proyecto](https://github.com/orgs/garz-org/projects/1/views/1) y plan de empresa (Formación Empresarial) |
| **Gonzalo Gaite** | Miembro | Base de datos y documentación de Análisis y Diseño de Aplicaciones |
