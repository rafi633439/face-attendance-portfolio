# AttendPro – AI-Powered Employee Attendance & Payroll Management System

AttendPro is an AI-powered employee attendance and payroll management system designed to simplify workforce management through facial recognition technology.

The system combines a Flutter mobile application, a Spring Boot backend, and a Python-based face recognition service to provide secure, efficient, and modern employee management.

This repository serves as the public portfolio and project showcase for AttendPro, featuring application screenshots, system architecture, technologies, and project documentation.

---

## Project Overview

AttendPro is designed to help organizations manage their workforce through a centralized employee management platform.

The system integrates facial recognition, liveness detection, attendance tracking, leave management, office configuration, and payroll operations.

Its multi-service architecture separates mobile application functionality, backend business logic, database management, and AI-powered facial verification.

## Key Features

### AI-Powered Face Recognition
- **Face Recognition Attendance** – Employee identity verification using facial recognition.
- **Face Liveness Detection** – Facial liveness verification to help detect presentation attacks.
- **Face Anti-Spoofing** – Detection of fake face presentations.
- **Face Enrollment** – Register employee facial data for recognition.

### Employee & Attendance Management
- **Employee Management** – Manage employee profiles and information.
- **Attendance Management** – Record employee check-in and check-out.
- **Attendance History** – Review individual attendance records.
- **Attendance Reports** – Monitor attendance summaries and reports.

### Leave & Office Management
- **Leave Management** – Manage leave requests and approval workflows.
- **Office Settings** – Configure office schedules, weekly holidays, and attendance rules.
- **Attendance Rules** – Support configurable attendance timing and late attendance rules.

### Payroll Management
- **Payroll Calculation** – Calculate monthly salary and applicable deductions.
- **Deduction Management** – Handle attendance-related and other applicable deductions.
- **Payment Tracking** – Track employee payroll payment information.

### Application Security
- **JWT Authentication** – Secure application access through token-based authentication.
- **Password Security** – BCrypt password hashing.
- **Face Data Protection** – AES/GCM encryption for stored face templates.

---

## Application Screenshots

The following screenshots showcase the user interface and major features of AttendPro.

### 1. Authentication & Dashboard

<table>
  <tr>
    <td align="center">
      <strong>Login</strong><br/>
      <img src="https://raw.githubusercontent.com/rafi633439/face-attendance-portfolio/main/screenshots/login.jpeg" width="300"/>
    </td>
    <td align="center">
      <strong>Dashboard</strong><br/>
      <img src="https://raw.githubusercontent.com/rafi633439/face-attendance-portfolio/main/screenshots/dashboard.jpeg" width="300"/>
    </td>
  </tr>
</table>

### 2. Employee Management

<table>
  <tr>
    <td align="center">
      <strong>Employee List</strong><br/>
      <img src="https://raw.githubusercontent.com/rafi633439/face-attendance-portfolio/main/screenshots/employee-list.jpeg" width="300"/>
    </td>
    <td align="center">
      <strong>Attendance</strong><br/>
      <img src="https://raw.githubusercontent.com/rafi633439/face-attendance-portfolio/main/screenshots/attendance.jpeg" width="300"/>
    </td>
  </tr>
</table>

### 3. Face Recognition

<table>
  <tr>
    <td align="center">
      <strong>Face Enrollment</strong><br/>
      <img src="https://raw.githubusercontent.com/rafi633439/face-attendance-portfolio/main/screenshots/face-enrollment.jpeg" width="300"/>
    </td>
    <td align="center">
      <strong>Face Registration</strong><br/>
      <img src="https://raw.githubusercontent.com/rafi633439/face-attendance-portfolio/main/screenshots/face-registration.jpeg" width="300"/>
    </td>
  </tr>
</table>

### 4. Attendance Management

<table>
  <tr>
    <td align="center">
      <strong>Attendance History</strong><br/>
      <img src="https://raw.githubusercontent.com/rafi633439/face-attendance-portfolio/main/screenshots/attendance-history.jpeg" width="300"/>
    </td>
    <td align="center">
      <strong>Attendance Reports</strong><br/>
      <img src="https://raw.githubusercontent.com/rafi633439/face-attendance-portfolio/main/screenshots/attendance-reports.jpeg" width="300"/>
    </td>
  </tr>
</table>

### 5. Leave Management

<p align="center">
  <img src="https://raw.githubusercontent.com/rafi633439/face-attendance-portfolio/main/screenshots/leave-management.jpeg" width="300"/>
</p>

### 6. Office Settings

<table>
  <tr>
    <td align="center">
      <strong>Settings 1</strong><br/>
      <img src="https://raw.githubusercontent.com/rafi633439/face-attendance-portfolio/main/screenshots/office-settings-1.jpeg" width="200"/>
    </td>
    <td align="center">
      <strong>Settings 2</strong><br/>
      <img src="https://raw.githubusercontent.com/rafi633439/face-attendance-portfolio/main/screenshots/office-settings-2.jpeg" width="200"/>
    </td>
    <td align="center">
      <strong>Settings 3</strong><br/>
      <img src="https://raw.githubusercontent.com/rafi633439/face-attendance-portfolio/main/screenshots/office-settings-3.jpeg" width="200"/>
    </td>
  </tr>
</table>

### 7. Payroll Management

<table>
  <tr>
    <td align="center">
      <strong>Payroll 1</strong><br/>
      <img src="https://raw.githubusercontent.com/rafi633439/face-attendance-portfolio/main/screenshots/payroll-1.jpeg" width="200"/>
    </td>
    <td align="center">
      <strong>Payroll 2</strong><br/>
      <img src="https://raw.githubusercontent.com/rafi633439/face-attendance-portfolio/main/screenshots/payroll-2.jpeg" width="200"/>
    </td>
    <td align="center">
      <strong>Payroll 3</strong><br/>
      <img src="https://raw.githubusercontent.com/rafi633439/face-attendance-portfolio/main/screenshots/payroll-3.jpeg" width="200"/>
    </td>
  </tr>
</table>

---

## System Architecture

AttendPro follows a multi-service architecture in which each component has a dedicated responsibility.

```mermaid
flowchart TD
    A[Flutter Mobile Application]
    B[Spring Boot Backend]
    C[(PostgreSQL Database)]
    D[Python Face Recognition Service]

    A -->|REST API| B
    B <--> C
    B -->|Face Verification API| D

    D --> E[SCRFD Face Detection]
    D --> F[ArcFace Recognition]
    D --> G[MiniFASNetV1SE Anti-Spoofing]
    D --> H[MediaPipe Face Landmarker]
```

### Architecture Components

| Component | Technology | Responsibility |
|---|---|---|
| Mobile Application | Flutter & Dart | User interface and attendance operations |
| Backend API | Java & Spring Boot | Business logic, authentication, and data management |
| Database | PostgreSQL | Persistent application data |
| Face Recognition Service | Python & FastAPI | Face detection, recognition, and liveness verification |

---

## AI & Face Recognition Technologies

The face recognition service uses multiple models and technologies for different stages of facial verification.

| Model / Technology | Purpose |
|---|---|
| SCRFD | Face Detection |
| ArcFace | Face Recognition and Facial Feature Embedding |
| MiniFASNetV1SE | Face Anti-Spoofing |
| MediaPipe Face Landmarker | Facial Landmark Detection and Liveness Processing |
| buffalo_l | InsightFace Model Pack |

### Face Verification Workflow

1. An employee captures a face image through the mobile application.
2. The request is sent to the Spring Boot backend.
3. The backend communicates with the Python face recognition service.
4. SCRFD detects the face in the submitted image.
5. The anti-spoofing model evaluates whether the face presentation is genuine.
6. The liveness service processes facial landmarks and liveness-related signals.
7. ArcFace extracts facial embeddings for identity verification.
8. The verification result is returned to the backend.
9. The backend processes the attendance operation according to the verification result and attendance rules.

---

## Technology Stack

### Mobile Application
- Flutter
- Dart
- Riverpod
- REST API Integration

### Backend
- Java
- Spring Boot
- Spring Security
- JWT Authentication
- PostgreSQL
- JPA / Hibernate
- BCrypt

### Face Recognition Service
- Python 3.11
- FastAPI
- InsightFace
- SCRFD
- ArcFace
- ONNX Runtime
- MiniFASNetV1SE
- MediaPipe
- OpenCV
- NumPy

---

## Security Architecture

Security and privacy are important considerations in AttendPro.

Implemented security mechanisms include:

- **JWT Authentication:** Token-based authentication for secured application access.
- **BCrypt Password Hashing:** Secure password storage.
- **AES/GCM Encryption:** Encryption of stored facial templates.
- **Face Liveness Verification:** Additional verification against fake face presentations.
- **Anti-Spoofing Detection:** Model-based evaluation of face presentation authenticity.
- **Backend-Controlled Operations:** Attendance and business operations are processed through the backend API.

---

## Project Repositories

AttendPro is organized into three independent technical components, each maintained in its own GitHub repository.

| Component | Technology | Repository |
|---|---|---|
| Mobile Application | Flutter & Dart | [face-attendance](https://github.com/rafi633439/face-attendance) |
| Backend API | Java & Spring Boot | [face-attendance-backend](https://github.com/rafi633439/face-attendance-backend) |
| Face Recognition Service | Python & FastAPI | [face-attendance-service-python](https://github.com/rafi633439/face-attendance-service-python) |

**Note:** All three source-code repositories are private. This public repository contains project documentation and application screenshots only. Source code and AI model files are maintained separately.

---

## Project Status

**Under Development**

AttendPro is being developed as a complete employee attendance and payroll management solution.

Current development includes:

- Flutter mobile application and user interface.
- Spring Boot backend and REST API.
- Python-based face recognition service.
- Face recognition, liveness, and anti-spoofing model integration.
- Mobile attendance workflow testing.
- Employee, leave, attendance, and payroll management functionality.

Further development, testing, and deployment improvements are ongoing.

---

## Future Roadmap

Planned improvements include:

- Further optimization of face recognition performance.
- Enhanced anti-spoofing capabilities.
- Production-ready deployment and hosting.
- Improved attendance analytics and reporting.
- Additional payroll and reporting improvements.
- Further system performance and security enhancements.

---

## Developer

**AttendPro – AI-Powered Employee Attendance & Payroll Management System**

Developed using Flutter, Java, Spring Boot, Python, and AI-powered facial recognition technologies.

