\# AttendPro â€“ AI-Powered Employee Attendance \& Payroll System



AttendPro is an AI-powered employee attendance and payroll management system designed to simplify workforce management through face recognition technology.



The project combines a Flutter mobile application, a Spring Boot backend, and a Python-based face recognition service to provide a modern attendance management solution.



This repository serves as the public portfolio and project showcase for AttendPro.



\## Project Overview



AttendPro is designed to help organizations manage employee attendance, employee information, leave requests, office settings, and payroll operations through a centralized system.



The system uses facial recognition and liveness detection to support secure employee attendance verification.



\## Key Features



\- \*\*Face Recognition Attendance\*\* â€“ Employee identity verification using facial recognition.

\- \*\*Face Liveness Detection\*\* â€“ Anti-spoofing verification to help detect fake face presentations.

\- \*\*Employee Management\*\* â€“ Manage employee profiles and information.

\- \*\*Face Enrollment\*\* â€“ Register employee facial data for recognition.

\- \*\*Attendance Management\*\* â€“ Record employee check-in and check-out.

\- \*\*Attendance History\*\* â€“ Review individual attendance records.

\- \*\*Attendance Reports\*\* â€“ Monitor attendance summaries and reports.

\- \*\*Leave Management\*\* â€“ Manage leave requests and approval workflows.

\- \*\*Office Settings\*\* â€“ Configure office schedules, weekly holidays, and attendance rules.

\- \*\*Payroll Management\*\* â€“ Calculate monthly salary and applicable deductions.

\- \*\*Payment Tracking\*\* â€“ Track employee payroll payment information.

\- \*\*JWT Authentication\*\* â€“ Secure application access through token-based authentication.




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


\## System Architecture



AttendPro follows a multi-service architecture in which each component has a dedicated responsibility.



```text

&#x20;                Flutter Mobile Application

&#x20;                           |

&#x20;                           | REST API

&#x20;                           |

&#x20;                           v

&#x20;                  Spring Boot Backend

&#x20;                           |

&#x20;                  +--------+--------+

&#x20;                  |                 |

&#x20;                  v                 v

&#x20;             PostgreSQL      Python Face Service

&#x20;                                   |

&#x20;                                 FastAPI

&#x20;                                   |

&#x20;                        +----------+----------+

&#x20;                        |          |          |

&#x20;                        v          v          v

&#x20;                      SCRFD     ArcFace   MiniFASNet

```



\### Architecture Components



| Component | Technology | Responsibility |

|---|---|---|

| Mobile Application | Flutter \& Dart | User interface and attendance operations |

| Backend API | Java \& Spring Boot | Business logic, authentication, and data management |

| Database | PostgreSQL | Persistent application data |

| Face Recognition Service | Python \& FastAPI | Face detection, recognition, and liveness verification |



\## AI \& Face Recognition Technologies



The face recognition service uses multiple models for different stages of facial verification.



| Model / Technology | Purpose |

|---|---|

| SCRFD | Face Detection |

| ArcFace | Face Recognition and Facial Feature Embedding |

| MiniFASNetV1SE | Face Anti-Spoofing and Liveness Detection |

| buffalo\_l | InsightFace Model Pack |



\### Face Verification Workflow



1\. An employee captures a face image through the mobile application.

2\. The request is sent to the Spring Boot backend.

3\. The backend communicates with the Python face recognition service.

4\. SCRFD detects the face.

5\. MiniFASNetV1SE performs liveness verification.

6\. ArcFace extracts facial embeddings for identity verification.

7\. The verification result is returned to the backend.

8\. The backend processes the attendance operation.



\## Technology Stack



\### Mobile Application

\- Flutter

\- Dart

\- Riverpod

\- REST API Integration



\### Backend

\- Java

\- Spring Boot

\- Spring Security

\- JWT Authentication

\- PostgreSQL

\- JPA / Hibernate



\### Face Recognition Service

\- Python

\- FastAPI

\- InsightFace

\- SCRFD

\- ArcFace

\- MiniFASNetV1SE



\## Security



Security considerations implemented in the system include:



\- JWT-based authentication.

\- Password hashing using BCrypt.

\- AES/GCM encryption for stored face templates.

\- Face liveness verification.

\- Controlled communication between application services.



\## Project Components



AttendPro is developed as three separate components:



| Component | Technology | Repository Status |

|---|---|---|

| Mobile Application | Flutter | Maintained separately |

| Backend API | Spring Boot | Maintained separately |

| Face Recognition Service | Python \& FastAPI | Maintained separately |



\*\*Note:\*\* This public repository contains project documentation and application screenshots only. The application source code, backend source code, and Python face recognition service are not included.



\## Project Status



\*\*Under Development\*\*



AttendPro is being developed as a complete employee attendance and payroll management solution. Additional improvements and features are being implemented progressively.



\## Future Improvements



\- Further optimization of face recognition.

\- Enhanced anti-spoofing capabilities.

\- Production-ready deployment.

\- Advanced attendance analytics.

\- Additional payroll and reporting features.



\## Developer



\*\*AttendPro â€“ Smart Employee Attendance \& Payroll System\*\*



Developed using Flutter, Spring Boot, Python, and AI-powered face recognition technologies.



