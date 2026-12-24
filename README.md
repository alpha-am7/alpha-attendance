# Alpha Attendance

🇲🇽 [Leer en español](README.es.md)

A desktop application for local facial-recognition attendance tracking, built as part of the **Alpha Solutions** suite to record check-ins, check-outs, and late arrivals quickly, reliably, and without relying on the cloud.

![Kiosk mode](img/kiosco.png)

## What problem it solves

Tracking attendance on paper, loose spreadsheets, or basic time clocks makes entry errors, missed check-outs, and unlogged edits hard to catch and harder to audit.

Alpha Attendance brings check-in and administration into one local desktop app: employees clock in at the kiosk in seconds, while administrators manage schedules, consent records, exceptions, and history from a single panel.

## Screenshots

| Kiosk mode | Admin dashboard |
| --- | --- |
| ![Kiosk](img/kiosco.png) | ![Dashboard](img/panel.png) |

| Employees & schedules | Face enrollment |
| --- | --- |
| ![Employees](img/empleados.png) | ![Enrollment](img/enrolamiento.png) |

*Screenshots use sample data.*

## Features

- **Sessionless kiosk mode:** local face detection and recognition with quick confirmation and debounce logic.
- **Employees & schedules:** shift blocks, configurable grace periods, and active/inactive lifecycle management.
- **Consent & enrollment:** signed consent required before capturing face samples (3 to 5 captures).
- **Exception handling:** late-arrival tracking, missed check-out review queue, and manual adjustments requiring a documented reason.
- **Role-based access:** administrator and operator roles with idle session timeout and an append-only audit log (`audit_log`).
- **Local privacy:** raw photos are never saved; facial embeddings are stored encrypted with AES-256-GCM using an OS-protected key.

## How it is built

Desktop application built with **Electron** and **SQLite**, backed by a local **Python** worker running **OpenCV Zoo** models (YuNet and SFace) completely offline.

| Layer | Technology |
| --- | --- |
| Desktop application | Electron |
| Logic & UI | JavaScript (Node.js) |
| Database | SQLite |
| Biometric engine (local worker) | Python + OpenCV Zoo (YuNet / SFace) |
| Platform | Windows / Linux |

## Status & next steps

Current version: **Functional prototype (technical MVP)**. Automated tests passing (`npm test`: 30/30, `npm run test:python`: 4/4) with full simulated-camera verification and zero external network traffic.

What is next:

- Encrypted database backup and restore.
- Liveness / anti-spoofing checks to prevent photo spoofing.
- Legal compliance review (LFPDPPP and LFT/STPS) prior to production rollout.

## About the code

Source code and database files remain private as this is a commercial tool under active development within **Alpha Solutions**. This repository documents its architecture, capabilities, and current status.

---

Author: Alan Moisés Alfaro Muñoz · [GitHub](https://github.com/alpha-am7)
