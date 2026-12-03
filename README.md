SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
Hospital Appointment & Patient Management System
Document Version: 1.0
Project Type: Web-Based Healthcare Management Application
Development Approach: Agile SDLC
Frontend: Next.js (React)
Backend: Laravel REST API
Database: MySQL
Containerization: Docker & Docker Compose
Payment Gateway: Stripe (Test Mode)
Version Control: Git & GitHub
CI/CD: GitHub Actions
Project Status: Initial Draft

1. Introduction
1.1 Purpose
The purpose of this project is to develop a web-based Hospital Appointment and Patient Management System that allows patients to find doctors, book appointments, make online payments, and access their medical history.
The system will also provide dedicated portals for doctors, doctor assistants, and hospital administrators to manage appointments, schedules, prescriptions, financial information, and hospital operations.
1.2 Project Objectives
The primary objectives are:
    • Develop an online doctor appointment booking platform.
    • Implement secure patient registration and authentication.
    • Provide dedicated dashboards for different user roles.
    • Integrate Stripe for online appointment payments.
    • Automate appointment confirmation after verified payment.
    • Implement doctor schedule and holiday management.
    • Provide prescription creation and historical access.
    • Generate appointment receipts and invoices.
    • Provide doctor-wise financial reporting.
    • Implement centralized hospital administration.
    • Establish a Docker-based development environment.
    • Implement automated testing and CI/CD.
1.3 Project Scope
The application will initially support a single hospital.
It will include:
    1. Public hospital website.
    2. Patient portal.
    3. Doctor portal.
    4. Doctor assistant portal.
    5. Hospital administration panel.
    6. Appointment management.
    7. Online payment processing.
    8. Prescription management.
    9. Doctor financial reporting.
    10. Email notifications.

2. User Roles and Permissions
The system will support four primary user roles.
2.1 Hospital Administrator
The administrator will have centralized control over the hospital.
Responsibilities:
    • Manage doctor accounts.
    • Assign doctors to the hospital.
    • Manage doctor profiles.
    • Define consultation fees.
    • Configure doctor availability.
    • Configure weekly schedules.
    • Declare doctor holidays.
    • Configure daily appointment limits.
    • Assign assistants to doctors.
    • Manage homepage content.
    • Manage featured doctors.
    • Monitor appointments.
    • Monitor payments and financial reports.
2.2 Doctor
The doctor will have access to a dedicated portal.
Responsibilities:
    • View personal dashboard.
    • View daily appointments.
    • View patient information relevant to appointments.
    • View appointment history.
    • Create and manage prescriptions.
    • View patient appointment history.
    • View daily and monthly revenue.
    • View successful payment receipts.
    • View financial summaries.
Doctors cannot modify hospital-controlled consultation fees or administrative scheduling policies.
2.3 Doctor Assistant
The assistant will manage the doctor's appointment queue.
Responsibilities:
    • View assigned doctor's appointments.
    • View patient names and serial numbers.
    • View appointment schedules.
    • Call the next patient.
    • Update patient queue status.
    • Mark patients as completed or no-show.
    • View payment confirmation status.
Assistants cannot create prescriptions or access financial reports unless explicitly authorized.
2.4 Patient
Patients will be able to:
    • Register and log in.
    • Manage personal profiles.
    • Change passwords.
    • Browse doctors.
    • View doctor profiles.
    • View consultation fees.
    • Check doctor availability.
    • Book appointments.
    • Complete online payments.
    • View appointment history.
    • Download invoices and receipts.
    • View prescriptions.
    • Download prescription documents.

3. Functional Requirements
FR-01: Authentication and Authorization
The system shall provide secure authentication.
Requirements:
    • Patient registration.
    • Login and logout.
    • Password hashing.
    • Password reset.
    • Change password.
    • Role-based access control.
    • Protected API endpoints.
    • Session/token management.
Authentication will be implemented using Laravel Sanctum.
FR-02: Doctor Management
The administrator shall be able to:
    • Create doctor accounts.
    • Update doctor information.
    • Activate or deactivate doctor accounts.
    • Assign doctors to the hospital.
    • Manage qualifications.
    • Manage specializations.
    • Manage experience.
    • Upload profile photographs.
    • Configure consultation fees.
FR-03: Doctor Schedule Management
The administrator shall manage:
    • Available weekdays.
    • Working hours.
    • Appointment slot duration.
    • Daily appointment limits.
    • Weekly holidays.
    • Temporary holidays.
    • Doctor-specific availability.
The system shall prevent booking outside configured availability.
FR-04: Holiday Management
The administrator shall be able to declare holidays for individual doctors.
When a holiday is declared:
    • New appointments for the affected date shall be blocked.
    • Existing appointments shall be identified.
    • Affected patients shall receive notifications.
    • Admin shall manage rescheduling or cancellation.
    • Refund processing shall be initiated when applicable.
Existing paid appointments must never be silently deleted.
FR-05: Doctor Profile and Homepage Management
The administrator shall control public website content.
Features:
    • Featured doctor selection.
    • Doctor profile management.
    • Doctor biography.
    • Specialization.
    • Qualification.
    • Experience.
    • Profile photograph.
    • Consultation fee.
    • Homepage banners.
    • Hospital information.
Homepage content shall be database-driven.
FR-06: Appointment Management
Patients shall be able to:
    • Select doctors.
    • View available dates.
    • View available appointment slots.
    • Select an appointment slot.
    • Initiate booking.
    • Complete payment.
    • Receive appointment confirmation.
Appointment statuses:
    • Pending Payment
    • Confirmed
    • Cancelled
    • Completed
    • No-show
    • Refund Pending
    • Refunded
    • Expired
The system shall prevent duplicate booking of the same appointment slot.
FR-07: Appointment Capacity Management
Administrators shall configure daily appointment limits for individual doctors.
Example:
Doctor: Dr. Ahmed
Daily Appointment Limit: 40
The system shall:
    • Count eligible appointments.
    • Prevent exceeding the configured limit.
    • Prevent concurrent booking conflicts.
    • Use database transactions and appropriate locking.
    • Generate unique serial numbers for confirmed appointments.
Temporary payment reservations shall have an expiration period.
FR-08: Payment Integration
The system shall integrate Stripe Checkout in Test Mode.
Payment workflow:
    1. Patient selects an appointment.
    2. System temporarily reserves the slot.
    3. Patient proceeds to Stripe Checkout.
    4. Patient completes payment.
    5. Stripe sends a webhook.
    6. Backend verifies the webhook signature.
    7. Backend verifies payment status.
    8. Appointment becomes confirmed.
    9. Receipt and confirmation email are generated.
The system shall not confirm appointments solely based on a frontend success-page redirect.
Payment records shall contain:
    • Transaction reference.
    • Appointment reference.
    • Amount.
    • Currency.
    • Payment status.
    • Payment timestamp.
    • Stripe reference.
FR-09: Receipt and Invoice Management
The system shall generate payment receipts after successful payment.
Receipts shall include:
    • Hospital information.
    • Patient information.
    • Doctor information.
    • Appointment date.
    • Consultation fee.
    • Payment reference.
    • Payment status.
    • Receipt number.
Patients shall be able to access their receipts from their portal.
FR-10: Doctor Financial Dashboard
Doctors shall be able to view their financial summaries.
Features:
    • Total gross revenue.
    • Daily revenue.
    • Monthly revenue.
    • Successful payments.
    • Appointment-wise receipts.
    • Cancelled appointments.
    • Refund information.
The financial system shall distinguish:
    • Gross consultation revenue.
    • Hospital commission.
    • Doctor net earnings.
    • Refunds.
Commission rules and settlement policies shall be configurable by the hospital administrator.
FR-11: Prescription Management
Doctors shall be able to create prescriptions for patients.
Prescription information:
    • Patient information.
    • Doctor information.
    • Appointment reference.
    • Prescription date.
    • Diagnosis.
    • Medication name.
    • Dosage.
    • Frequency.
    • Duration.
    • Instructions.
    • Additional notes.
Patients shall be able to view their prescription history.
Only authorized doctors shall create or modify prescriptions.
FR-12: Doctor Assistant Portal
The assistant portal shall provide:
    • Today's appointment list.
    • Patient serial numbers.
    • Patient information.
    • Appointment status.
    • Call Next Patient.
    • Completed status.
    • No-show status.
Each assistant shall only access assigned doctors' appointments.
FR-13: Email Notifications
The system shall send notifications for:
    • Patient registration.
    • Successful appointment booking.
    • Payment confirmation.
    • Receipt generation.
    • Appointment cancellation.
    • Appointment rescheduling.
    • Holiday-related appointment changes.
Email delivery shall use a configurable email service.
FR-14: Patient Profile Management
Patients shall be able to:
    • Update personal information.
    • Change passwords.
    • View appointment history.
    • View payment history.
    • Access prescriptions.
    • Download receipts.

4. Non-Functional Requirements
NFR-01: Security
    • Passwords must be securely hashed.
    • APIs must enforce authorization.
    • Sensitive patient records must be protected.
    • Payment webhooks must be verified.
    • Inputs must be validated.
    • Unauthorized access must be prevented.
    • Sensitive actions must be logged.
NFR-02: Performance
    • Public pages should load efficiently.
    • API endpoints should respond within acceptable limits.
    • Database queries should be optimized.
    • Appointment booking must handle concurrent requests safely.
Initial performance target: typical API responses within 500 ms under the agreed development test load, excluding external services.
NFR-03: Reliability
    • Payment processing must be idempotent.
    • Appointment confirmation must be consistent.
    • Failed payment attempts must not create confirmed appointments.
    • Database backups must be supported.
    • Critical operations must have error logging.
NFR-04: Maintainability
    • Follow modular architecture.
    • Maintain separation between frontend and backend.
    • Use reusable components.
    • Follow coding standards.
    • Maintain API documentation.
    • Use Git-based version control.
NFR-05: Scalability
The application architecture should support future expansion, including:
    • Multiple hospital branches.
    • Additional doctors.
    • More assistants.
    • Higher appointment volume.
    • Additional payment providers.
NFR-06: Privacy
Patient medical records and prescriptions must only be accessible to authorized users.
Development and testing must use dummy patient data.

5. Proposed System Architecture
Frontend
Next.js with React.
Responsibilities:
    • Public website.
    • Patient portal.
    • Doctor portal.
    • Assistant portal.
    • Admin dashboard.
    • API integration.
Backend
Laravel REST API.
Responsibilities:
    • Authentication.
    • Authorization.
    • Business logic.
    • Appointment processing.
    • Payment verification.
    • Prescription management.
    • Financial calculations.
    • Notifications.
Database
MySQL.
Infrastructure
Docker and Docker Compose.
Development services:
    • Next.js
    • Laravel/PHP
    • MySQL
    • Web server
    • Optional Redis for future queue and caching requirements.
DevOps
    • Git
    • GitHub
    • GitHub Actions
    • Automated testing
    • Docker image builds
    • Deployment pipeline

6. Proposed Database Entities
Initial database design will include:
    1. users
    2. roles
    3. patients
    4. doctors
    5. doctor_profiles
    6. specializations
    7. doctor_specializations
    8. assistants
    9. doctor_assistant_assignments
    10. doctor_schedules
    11. doctor_holidays
    12. appointment_slots
    13. appointments
    14. payments
    15. refunds
    16. receipts
    17. prescriptions
    18. prescription_items
    19. hospital_settings
    20. homepage_sections
    21. notifications
    22. audit_logs
The final ERD will define primary keys, foreign keys, indexes, relationships and constraints.

7. Main Business Rules
    1. Only registered patients can book appointments.
    2. An appointment is confirmed only after verified successful payment.
    3. A doctor cannot receive appointments beyond the configured daily limit.
    4. A doctor cannot receive appointments during declared holidays.
    5. Duplicate appointment slots must be prevented.
    6. Only assigned assistants can manage a doctor's queue.
    7. Only authorized doctors can create prescriptions.
    8. Patients can only access their own medical records.
    9. Doctors can only access authorized patient information.
    10. Doctors cannot modify hospital-controlled fees.
    11. Admin changes to schedules must not silently delete paid appointments.
    12. Payment events must be processed idempotently.
    13. Serial numbers must be unique within the relevant doctor's appointment date.
    14. Refunds must be recorded and reconciled with payment records.

8. Project Development Methodology
The project will follow an Agile-inspired SDLC workflow.
Phase 1: Planning and Requirements
    • SRS preparation.
    • Use-case diagrams.
    • ERD.
    • Architecture design.
    • Technical specifications.
Phase 2: Environment Setup
    • Kali Linux development environment.
    • Docker fundamentals.
    • Docker Compose.
    • Next.js setup.
    • Laravel setup.
    • MySQL setup.
    • GitHub repository.
Phase 3: Development
    • Backend APIs.
    • Authentication.
    • Role management.
    • Appointment management.
    • Payment integration.
    • Frontend portals.
Phase 4: Testing
    • Unit testing.
    • Feature testing.
    • API testing.
    • Integration testing.
    • Security testing.
Phase 5: Deployment
    • Production Docker configuration.
    • GitHub Actions.
    • CI/CD.
    • Server deployment.
    • Logging and monitoring.

9. Initial MVP Acceptance Criteria
The MVP will be considered functionally complete when:
    1. A patient can register and log in.
    2. A patient can browse available doctors.
    3. Admin can create and manage doctor profiles.
    4. Admin can configure doctor schedules and holidays.
    5. Patients can book available appointment slots.
    6. Stripe Test Mode payments work correctly.
    7. Successful verified payments confirm appointments.
    8. Duplicate and over-capacity bookings are prevented.
    9. Doctors can view their appointments.
    10. Assistants can manage patient queues.
    11. Doctors can create prescriptions.
    12. Patients can view prescription history.
    13. Doctors can view their financial summaries.
    14. Patients can download receipts.
    15. Admin can manage homepage doctor profiles.
    16. Automated tests pass.
    17. Docker-based development environment works.
    18. CI/CD pipeline executes successfully.

10. Future Enhancements (Out of MVP Scope)
The following features may be considered in later releases:
    • Multiple hospital branches.
    • Telemedicine and video consultation.
    • Online prescription signing.
    • Advanced medical records.
    • Pharmacy management.
    • Laboratory management.
    • Insurance integration.
    • SMS notifications.
    • Advanced financial settlement.
    • Mobile applications.
    • Advanced analytics.

11. Assumptions and Constraints
    • Initial release supports one hospital.
    • Stripe will operate in Test Mode.
    • Development will use fictional patient records.
    • The application will initially support one primary currency configured by the hospital.
    • Email delivery depends on the configured provider.
    • Real production deployment will require appropriate security, privacy, legal and operational review.
    • Appointment, refund and commission policies must be approved by the hospital authority before production release.

END OF SRS — VERSION 1.0
Document status: Initial Draft for Review.

