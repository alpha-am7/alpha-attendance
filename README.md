# Alpha Attendance

🇲🇽 [Leer en español](README.es.md)

Local desktop attendance application built within **Alpha Solutions** to register check-ins, check-outs, and exceptions without cloud dependency.

![Kiosk mode](img/kiosco.png)

## Overview

Designed to replace manual sheets and basic clocks with a kiosk-first check-in flow and an administrative panel for schedules, consent tracking, and auditability.

## Screenshots

| Kiosk mode | Admin dashboard |
| --- | --- |
| ![Kiosk](img/kiosco.png) | ![Dashboard](img/panel.png) |

| Employees & schedules | Face enrollment |
| --- | --- |
| ![Employees](img/empleados.png) | ![Enrollment](img/enrolamiento.png) |

*Sample/synthetic data only.*

## Capabilities

- **Kiosk flow:** local detection and confirmation with cooldowns and operator/admin separation.
- **Workforce & schedules:** shift blocks, grace periods, and active/inactive status.
- **Consent records:** signed consent checkpoint prior to biometric enrollment.
- **Exceptions & reporting:** late arrivals, open check-outs, manual adjustments with reason, and CSV export.
- **Security controls:** role-based access, session timeout, append-only audit log, and encrypted local storage.

## Architecture (high level)

- **Shell & UI:** Electron + Node.js
- **Storage:** SQLite with encrypted biometric templates
- **Local worker:** Python + OpenCV Zoo (YuNet / SFace)
- **Target OS:** Windows (x64)

## Current status & roadmap

- **Current build:** `0.7.0` — hardened internal release (pilot-ready under supervised deployment).
- **Upcoming milestones:** signed NSIS packaging with ASAR integrity, expanded anti-spoofing evaluation, backup/restore verification in target environments, and LFPDPPP / LFT-STPS compliance review.

## Repository scope & licensing

Proprietary commercial software by **Alpha Solutions**. This repository publishes documentation and UI previews only—source code, binaries, databases, and keys are not included.

Author: Alan Moisés Alfaro Muñoz · [Portfolio](https://alpha-am7.github.io) · [GitHub](https://github.com/alpha-am7) · [LinkedIn](https://www.linkedin.com/in/moises-alfaro-dev/)
