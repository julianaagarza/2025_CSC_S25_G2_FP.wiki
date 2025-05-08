# MFA IoT Authentication Project Wiki

## Project Overview
This project demonstrates the design, implementation, and testing of a multi-factor authentication (MFA) system for securing access to an IoT-connected camera device using Google Authenticator. Built on a Flask-based server hosted on a Raspberry Pi, the system enforces time-based one-time password (TOTP) verification before granting access to the camera feed.

---

## Table of Contents
- [Project Objectives](#project-objectives)
- [Timeline](#timeline)
- [System Requirements](#system-requirements)
- [Environment Setup](#environment-setup)
- [MFA Implementation](#mfa-implementation)
- [Camera Integration](#camera-integration)
- [Testing and Monitoring](#testing-and-monitoring)
- [Milestone Summaries](#milestone-summaries)
  - [Milestone 1: Research & Setup](#milestone-1-research--setup)
  - [Milestone 2: MFA Integration](#milestone-2-mfa-integration)
  - [Milestone 3: Testing & Evaluation](#milestone-3-testing--evaluation)
  - [Milestone 4: Logging & Monitoring](#milestone-4-logging--monitoring)
  - [Milestone 5: Final Presentation](#milestone-5-final-presentation)
- [Results](#results)
- [Contributions](#contributions)
- [Documentation](#documentation)

---

> **Note:** The Executive Summary for this project is included in the `README.md` file in the root of the repository.

---

## Project Objectives
- Secure access to an IoT camera using MFA to prevent unauthorized use.
- Simulate realistic login workflows using Flask and Google Authenticator.
- Implement features like session timeout, login lockout, and TOTP verification.
- Perform internal testing for functionality, security, and usability.
- Log and monitor authentication attempts and evaluate overall system effectiveness.

---
## Timeline
<img src="https://github.com/julianaagarza/2025_CSC_S25_G2_FP/blob/main/Documentation/GanttChart.png?raw=true" alt="Gantt Chart" width="500px">


---
## System Requirements
- **Hardware:** Raspberry Pi (with Raspbian OS), USB 720p Logi Webcam  
- **Camera Command:** `fswebcam -r 1280x720 cam.jpg`  
- **Software:** Python 3, Flask, `pyotp`, Ngrok (for public access)  
- **Authentication Method:** Google Authenticator (TOTP)

---

## Environment Setup
- Installed Raspbian OS on the Raspberry Pi.
- Installed required dependencies including Python packages, Flask, `fswebcam`, and `pyotp`.
- Developed the Flask login system with QR-based Google Authenticator pairing.
- Enabled access to the system locally over LAN and externally using Ngrok.

---

## MFA Implementation
- Created user accounts with roles (`admin` and `user`) and static credentials.
- Integrated Google Authenticator.
- Added session timeout and lockout mechanisms for failed MFA attempts.
- Implemented login and camera display routes, requiring valid credentials and OTP.

---

## Camera Integration
- Used a 720p USB webcam connected to the Raspberry Pi.
- Captured images upon successful login using the `fswebcam` command.
- Displayed the image in the Flask web interface as part of the secured view.

---

## Testing and Monitoring
- Manual testing by group members for valid/invalid login paths.
- Lockout timer tested after repeated failed attempts.
- Ngrok tunnel used to allow remote testing.
- Logs reviewed for all successful and failed authentication attempts.

---

## Milestone Summaries

### Milestone 1: Research & Setup
- Conducted initial research on MFA regulations, tools, and best practices.
- Compared MFA solutions and chose Google Authenticator for ease of use.
- Selected Raspberry Pi and camera setup for a realistic IoT scenario.
- Setup of the development environment.

### Milestone 2: MFA Integration
- Integrated Google Authenticator using `pyotp`.
- Developed QR code pairing and implemented the login page.
- Connected the camera to the system and captured images via Flask.
- Implemented user roles and session logic.

### Milestone 3: Testing & Evaluation
- Conducted tests for valid and invalid logins.
- Simulated attacks like replay and brute-force attempts.
- Verified session timeout and lockout mechanisms.
- Evaluated usability across devices and collected group feedback.

### Milestone 4: Logging & Monitoring
- Enabled logging of login attempts, both successful and failed.
- Implemented log file storage and review.
- Drafted long-term monitoring recommendations.
- Documented troubleshooting steps and common MFA issues.

### Milestone 5: Final Presentation
- Organized final results and created presentation slides.
- Distributed tasks for visual content, code review, and documentation polish.

---

## Results
- System correctly enforced 2FA using time-based OTPs.
- Session timeout and retry lockout protections worked as intended.
- Logs successfully recorded user activity and provided clarity on login behavior.
- QR setup was accessible and usable across mobile devices.

---

## Contributions
- **Juliana Garza**: Research, Environment Selection, GitHub management, and Documentation  
- **Nathaniel Betancourt**: Environment Setup, MFA, and Flask system integration  
- **Aaron Ponce**: Internal testing, security validation, and evaluation  
- **Jaime Knott**: Logging, monitoring, and user documentation  
- **All Members**: Final review, project presentation, and submission

---

## Documentation
1. Compliance requirements research: `Documentation/Research/MFA-Compliance-Research.md`  
2. Comparison of MFA methods: `Documentation/Research/MFA-Methods-Research.md`  
3. Security risks associated with MFA: `Documentation/Research/MFA-Security-Risks.md`  
4. Comparison of MFA app-solutions: `Documentation/Research/MFA-Solutions-Research.md`  
5. Defined authentication rules: `Documentation/Setup/Authentication Rules.md`  
6. Selection of environment: `Documentation/Setup/Project-Environment-Selection.md`  
7. Steps taken during environment setup: `Documentation/Setup/Setup-Steps.md`  
8. Issues encountered during setup: `Documentation/Setup/Setup-Troubleshooting.md`  
9. Analysis of logging: `Documentation/Logging/Logging-Analysis-Report.md`  
10. Recommendations for long-term logging: `Documentation/Logging/Long-Term-Reccomendations.md`  
11. Images captured during project: `Documentation/Screenshots/`  
12. Python Code: `SourceCode.py`

---

## License
This project is for academic demonstration purposes only and is not intended for use in production environments.

> **Disclaimer:** ChatGPT assistance was used to support consistency, clarity, and formatting across project documentation.
