# Nuevo Avatar · Progra V

**Sistema académico para gestionar la oferta de cursos y consultar información estudiantil.** Proyecto en equipo de Programación V con un portal web, una app móvil y servicios REST.

Esta es mi copia de portafolio del proyecto en equipo. La rama `ramses` reúne la versión presentada aquí. [Repositorio principal del equipo](https://github.com/JoseMoralesC/Progra_V).

## Qué problema resuelve

El personal académico necesita administrar carreras, cursos y períodos, consultar historiales y generar listados. A la vez, los estudiantes necesitan encontrar sus cursos y notas del período correspondiente. Nuevo Avatar reúne esos flujos en un portal web y una aplicación móvil.

## Capturas

| Mantenimiento de cursos | Creación de períodos |
| --- | --- |
| ![Listado de cursos con filtros por carrera y nivel](docs/segundo_avance/pruebas/ramses/evidencias-reales/2026-11-10/capturas-ui-parciales/ADM10-cursos-listado.png) | ![Formulario para crear un período académico](docs/segundo_avance/pruebas/ramses/evidencias-reales/2026-11-10/capturas-ui-parciales/ADM12-periodos-modal.png) |

Capturas de las pruebas del módulo administrativo. [Ver todas las evidencias](docs/segundo_avance/pruebas/ramses/evidencias-reales/2026-11-10/capturas-ui-parciales).

## Arquitectura y modelo de datos

El portal web usa React y el cliente móvil usa Flutter. Un API Gateway en .NET enruta las solicitudes hacia servicios REST en Java 25 y .NET 8. La configuración del proyecto distribuye los datos en bases SQL Server por servicio.

El diagrama muestra el modelo relacional de referencia, con las tablas de seguridad, gestión académica, matrícula y finanzas.

[![Diagrama relacional de Nuevo Avatar](PrograV%20Diagrama%20completo.jpeg)](PrograV%20Diagrama%20completo.jpeg)

[Ver la distribución de las bases por servicio](db/por_servicio/README.md).

## Mi aporte · Ramses573

- **Historial académico administrativo.** Implementé la consulta del historial y ajusté el filtro para que el profesor vea al alumnado que tiene asignado. [Implementación](https://github.com/Ramses573/Progra_V/commit/e9622c3) · [Filtro por profesor](https://github.com/Ramses573/Progra_V/commit/84883bd)
- **Listados de estudiantes.** Implementé la consulta y exportación de listados y mejoré la carga de datos por período. [Consulta y exportación](https://github.com/Ramses573/Progra_V/commit/4f04305) · [Carga por período](https://github.com/Ramses573/Progra_V/commit/915f950)
- **Portal estudiantil.** Ajusté las consultas de cursos y notas por período y el filtro por año del historial propio. [Cursos y notas](https://github.com/Ramses573/Progra_V/commit/8b9cf09) · [Historial](https://github.com/Ramses573/Progra_V/commit/6f90fae)
- **App móvil.** Implementé «Mis cursos» en Flutter y conecté la pantalla con la sesión del estudiante. [Pantalla móvil](https://github.com/Ramses573/Progra_V/commit/a4d51c6) · [Integración con la sesión](https://github.com/Ramses573/Progra_V/commit/2777c2d)

## Ejecutar

La configuracion local se encuentra en `.env`. Las aplicaciones seleccionan sus variables `SERVICE_DB_USER_<SERVICIO>` y `SERVICE_DB_PASSWORD_<SERVICIO>`; las credenciales administrativas `DB_USERNAME` / `DB_PASSWORD` se usan para preparar la infraestructura, no para ejecutar los servicios.

Las direcciones de escucha y los destinos HTTP se configuran con `<SERVICIO>_BASE_URL`, `GATEWAY_BASE_URL` y las variables de cada cliente web. Consulta [configuracion de URLs](docs/configuracion-urls.md) para los nombres y consumidores. Los destinos locales de respaldo se retiraron: cada proceso necesita las variables que consume.

Para una instalacion nueva, con la base original disponible y una cuenta SQL administradora:

```powershell
python tools/migrar-bases.py --aplicar
python tools/preparar-cuentas.py --aplicar
powershell -NoProfile -File tools/compilar-servicios.ps1
```

Con las bases y cuentas preparadas, usa estos comandos desde la raíz del repositorio:

```powershell
.\iniciar.bat
.\detener.bat
```

`iniciar.bat` compila y abre los 22 servicios, Gateway y frontend en segundo plano. Omite los servicios propios que ya escuchan y rechaza puertos ocupados por procesos ajenos. Los destinos externos se muestran como tales y no se inician localmente. `detener.bat` identifica los procesos propios mediante su registro y los puertos configurados. Detalles y opciones: [arranque y parada](docs/arranque-parada.md).

Para revisar sin compilar, arrancar ni detener procesos:

```powershell
.\iniciar.bat -Verificar
.\detener.bat -Verificar
```

Los logs y el registro local de procesos se guardan en `outputs/ejecucion/`, excluido de Git. El arranque no exige un equipo especifico de Tailscale; la conectividad de las bases y dependencias debe corresponder con tu `.env`.

Java arranca desde el jar compilado. Al cambiar codigo, volver a ejecutar `tools/compilar-servicios.ps1`, opcionalmente con `-Servicio Nombre`. La compilacion limpia y la validacion de artefactos evitan reutilizar clases incompletas generadas por el IDE.

## Comprobar

```powershell
python tools/validar-artefactos.py
python tools/migrar-bases.py --verificar
```

Estas herramientas verifican los artefactos compilados y la estructura de las bases existentes. La configuracion y migracion de SQL requiere Python con `pyodbc` y Microsoft ODBC Driver 18.

## Referencias

- [Plan conjunto de los avances 2 y 3: alcance, historias y reparto](docs/segundo_avance/README.md).
- [Mapa de archivos y registro de limpieza](docs/mapeo-pruebas/MAPEO.md).
- [Integracion, contratos internos y recuperacion de pagos](docs/primer_avance/integracion-servicios.md).
- [Distribucion y migracion de las bases](db/por_servicio/README.md).
- [Pruebas de integracion](docs/primer_avance/pruebas/integracion-separada.json).
- [Auditoria de accesos SQL y entidades JPA](docs/primer_avance/pruebas/limites-servicios.json).
- [Requisitos originales](docs/primer_avance/requerimientos/Proyecto%20Nuevo%20Avatar%20V1.pdf).

Las aplicaciones activas estan en las carpetas `NuevoAvatar.*` de la raiz. Las pruebas automatizadas y sus ejecutores se retiraron del arbol de trabajo; las fuentes versionadas anteriores permanecen en el historial de Git. Los informes de ejecuciones anteriores se conservan como evidencia historica.
