# AI-based Healthcare Diagnostics System — Design Documentation

**Course:** CS289 | **Group:** C

**Team:**
- Raed Abdel Salam Al-Maghdawi — 4403569
- Youssef Haulil Al-Johani — 4402962
- Abdulrhman Jubran Al-Lughbi — 4405080

**Supervised by:** Dr. Mohammed Al-Sarihi

## Overview

This repository documents the software engineering design of an **AI-based Healthcare Diagnostics System** — a tool that helps doctors and radiologists analyze medical images (X-ray, MRI, CT, Ultrasound), detect diseases using deep learning, generate diagnostic reports with confidence scores, and integrate results into a patient's Electronic Health Record (EHR).

> This repo contains the **design and requirements documentation only** — no implementation code is included, in line with the scope of the CS289 project deliverable (a full SE analysis/design report).

## Problem Statement

Manual diagnosis from medical images is slow, costly, and dependent on scarce specialized experts, limiting both diagnostic accuracy and the number of patients that can be served. This system aims to speed up diagnosis, reduce dependency on human experts, and improve diagnostic consistency at scale.

## Similar Systems Reviewed

- **DxGPT** — symptom/description-based diagnosis (fast, but accuracy depends heavily on patient-reported input)
- **Lunit INSIGHT** — high-accuracy (~97%) X-ray-only analysis, focused on lung/breast disease

This system differentiates itself by supporting **multiple imaging modalities** (X-ray, MRI, CT, Ultrasound) and is not limited to a specific disease category.

## Requirements Elicitation

Requirements were gathered via:
- **Workshops** with radiologists and doctors on diagnostic workflows
- **Interviews** with experienced doctors, hospital managers, and IT staff
- **Questionnaires/Surveys** on diagnosis time, error rates, and cost of specialist staffing

### Key Functional Requirements
- Secure registration/login (with email verification)
- Medical image upload (X-ray, MRI, CT, Ultrasound)
- AI-based image analysis and disease detection
- Diagnostic report generation with accuracy/confidence score
- EHR integration for result storage
- Critical-finding alerts to doctors

### Key Non-Functional Requirements
- **Performance:** results within 30 seconds
- **Reliability:** ≥600 hours uptime without failure
- **Security:** AES-256 encryption for patient data and credentials
- **Portability:** supports multiple image formats/modalities
- **Backup:** automatic EHR backup every 8 hours

## System Models (see full report for diagrams)

- **Use Case Model** — Registration, Image Upload, Image Analysis (actors: Doctor, Radiologist, AI Diagnostic System, EHR System)
- **Object Model / Class Diagram** — `User` (superclass) → `Doctor`, `Radiologist`; supporting classes: `RegistrationSystem`, `VerificationCode`, `MedicalImage`, `ImageAnalyzer`, `AnalysisResult`, `DiagnosisReport`, `CriticalAlert`, `EHRSystem`
- **Dynamic Model** — Sequence diagrams for registration and image analysis flows; state diagram for the registration process

## Architecture & Design Patterns

- **Layered Architecture:** User Interface → Application → AI → Data layer — chosen for security, maintainability, and isolating the AI model so it can be updated independently as new diseases/models emerge.
- **MVC Pattern:** separates image/report handling (Model) from the radiologist UI (View) and interaction/alert logic (Controller).
- **Factory Pattern:** centralizes object creation for the AI model and patient data updates, isolating changes to the AI layer from the rest of the system.

## Repository Structure

```
.
├── docs/
│   └── project_report.pdf   # Full report: requirements, UML diagrams, architecture, conclusion
└── README.md
```

## Lessons Learnt

1. Team collaboration is essential to project success.
2. Data security and privacy are critical, especially for health record systems.
3. Clear task distribution among team members improves efficiency.
4. Delays in any single task affect the entire project timeline.

## References

[1] R. S. Pressman & B. R. Maxim, *Software Engineering: A Practitioner's Approach*, McGraw-Hill Education, 2020.
[2] Course lectures, labs, and materials provided in Blackboard (CS289).
