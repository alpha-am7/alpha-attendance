# Alpha Attendance

🇬🇧 [Read in English](README.md)

Aplicación de escritorio para control de asistencia con reconocimiento facial local, diseñada como parte de la suite **Alpha Solutions** para registrar entradas, salidas y retardos de forma rápida, auditable y sin depender de la nube.

![Modo kiosco](img/kiosco.png)

## Qué problema resuelve

Llevar el control de asistencia en papel, hojas sueltas o con checadores genéricos facilita errores de captura, olvidos de salida y falta de trazabilidad cuando hay que corregir un registro.

Alpha Attendance centraliza el marcaje y la administración en una aplicación local: el empleado marca frente al kiosco en segundos y el administrador gestiona horarios, consentimientos, incidencias y reportes desde un solo panel.

## Capturas

| Modo kiosco | Panel de administración |
| --- | --- |
| ![Kiosco](img/kiosco.png) | ![Panel](img/panel.png) |

| Empleados y horarios | Enrolamiento facial |
| --- | --- |
| ![Empleados](img/empleados.png) | ![Enrolamiento](img/enrolamiento.png) |

*Las capturas usan datos de ejemplo.*

## Funciones

- **Modo kiosco sin sesión:** detección y reconocimiento facial local con confirmación rápida y anti-rebote.
- **Gestión de empleados y horarios:** bloques de jornada, tolerancias configurables y control de altas/bajas.
- **Consentimiento y enrolamiento:** registro de consentimiento firmado antes de capturar muestras faciales (3 a 5 capturas).
- **Control de incidencias:** detección de retardos, salidas pendientes de revisión y ajustes manuales con motivo obligatorio.
- **Acceso por roles:** cuentas de administrador y operador con sesión por inactividad y bitácora de auditoría de solo inserción (`audit_log`).
- **Privacidad local:** las fotos no se guardan y los embeddings faciales se almacenan cifrados con AES-256-GCM usando la llave protegida por el sistema operativo.

## Cómo está hecha

Aplicación de escritorio construida con **Electron** y **SQLite**, apoyada por un worker local en **Python** con modelos de **OpenCV Zoo** (YuNet y SFace) que se ejecutan completamente en el equipo.

| Capa | Tecnología |
| --- | --- |
| Aplicación de escritorio | Electron |
| Lógica e interfaz | JavaScript (Node.js) |
| Base de datos | SQLite |
| Motor biométrico (worker local) | Python + OpenCV Zoo (YuNet / SFace) |
| Plataforma | Windows / Linux |

## Estado y próximos pasos

Versión actual: **Prototipo funcional (MVP técnico)**. Pruebas automatizadas en verde (`npm test`: 30/30, `npm run test:python`: 4/4) y recorrido completo con cámara simulada sin tráfico externo.

Lo que sigue:

- Respaldo y restauración cifrada de la base de datos.
- Prueba de vida / anti-spoofing para evitar suplantación con fotografías.
- Validación legal (LFPDPPP y LFT/STPS) antes de despliegue en producción.

## Sobre el código

El código fuente y los archivos de base de datos se mantienen privados porque se trata de una herramienta comercial en desarrollo dentro de **Alpha Solutions**. Este repositorio documenta su arquitectura, alcance y estado actual.

---

Autor: Alan Moisés Alfaro Muñoz · [GitHub](https://github.com/alpha-am7)
