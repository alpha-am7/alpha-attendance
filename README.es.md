# Alpha Attendance

🇬🇧 [Read in English](README.md)

Aplicación de escritorio local para control de asistencia, desarrollada dentro de **Alpha Solutions** para registrar entradas, salidas e incidencias sin depender de la nube.

![Modo kiosco](img/kiosco.png)

## Panorama general

Pensada para sustituir hojas manuales o checadores básicos con un flujo de kiosco y un panel administrativo para horarios, consentimientos y trazabilidad.

## Capturas

| Modo kiosco | Panel de administración |
| --- | --- |
| ![Kiosco](img/kiosco.png) | ![Panel](img/panel.png) |

| Empleados y horarios | Enrolamiento facial |
| --- | --- |
| ![Empleados](img/empleados.png) | ![Enrolamiento](img/enrolamiento.png) |

*Solo datos de ejemplo o sintéticos.*

## Capacidades

- **Flujo de kiosco:** detección local y confirmación con enfriamiento y separación entre operador y administrador.
- **Personal y horarios:** bloques de turno, tolerancias y estados activo/inactivo.
- **Registro de consentimiento:** verificación de consentimiento firmado antes del enrolamiento biométrico.
- **Incidencias y reportes:** retardos, salidas pendientes, ajustes manuales con motivo y exportación a CSV.
- **Controles de seguridad:** acceso por roles, cierre por inactividad, bitácora de solo inserción y almacenamiento local cifrado.

## Arquitectura (alto nivel)

- **Entorno e interfaz:** Electron + Node.js
- **Almacenamiento:** SQLite con plantillas biométricas cifradas
- **Worker local:** Python + OpenCV Zoo (YuNet / SFace)
- **Sistema objetivo:** Windows (x64)

## Estado actual y hoja de ruta

- **Versión actual:** `0.7.0` — compilación interna endurecida (lista para piloto bajo despliegue supervisado).
- **Siguientes hitos:** empaquetado NSIS firmado con integridad ASAR, ampliación de pruebas contra suplantación, verificación de respaldo y restauración en el equipo destino y revisión de cumplimiento LFPDPPP / LFT-STPS.

## Alcance del repositorio y licenciamiento

Software comercial propietario de **Alpha Solutions**. Este repositorio publica únicamente documentación y vistas previas de interfaz; no incluye código fuente, binarios, bases de datos ni llaves.

Autor: Alan Moisés Alfaro Muñoz · [Portafolio](https://alpha-am7.github.io) · [GitHub](https://github.com/alpha-am7) · [LinkedIn](https://www.linkedin.com/in/moises-alfaro-dev/)
