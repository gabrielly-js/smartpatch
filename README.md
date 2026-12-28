# 🏷️ SmartPatch — Automated Labeling Machine

**Final project (TCC) · Information Technology Technician · Fundação Matias Machline (2025–2026)**
**Approved at FEBIC — Brazilian Science and Engineering Fair**

![SmartPatch labeling machine](assets/maquina-smartpatch.jpg)

SmartPatch is an automated labeling machine with a supervisory web system for real-time monitoring and control. A camera watches the conveyor, computer vision detects each object, stepper motors move the conveyor and apply the label, and a dashboard shows what was processed and whether each label was applied correctly.

## How it works

```mermaid
flowchart LR
    A[Raspberry Pi camera] --> B[OpenCV detection in Python]
    B --> C[Stepper motors: conveyor + label application]
    B --> D[Firebase]
    D --> E[Next.js dashboard: counts + label status in real time]
```

1. **Detection** — A Raspberry Pi camera captures the conveyor and OpenCV (Python) detects the objects passing through, generating bounding box, sharpness and classification annotations in real time.
2. **Actuation** — Stepper motors control the conveyor movement and the label application.
3. **Supervision** — Processing data goes to Firebase and a Next.js dashboard displays, in real time, how many objects were processed, how many were labeled and how many labels were applied correctly.

## Supervisory dashboard

![SmartPatch monitoring dashboard](assets/dashboard-monitoramento.jpg)

The dashboard includes live camera monitoring with AI label detection, reports, statistics and user profile.

## Electronics

![SmartPatch electronics schematic](assets/esquema-eletronico.jpg)

Raspberry Pi with camera module, three stepper motors with drivers, LCD display, sensors, buttons and indicators on a breadboard prototype.

## Tech stack

Python · OpenCV · Raspberry Pi · Stepper motors · Next.js · React · Firebase · SQLite

## Author

Gabrielly Maia Alencar — Information Technology Technician, Manaus/AM, Brazil.
English: TOEIC 740.
