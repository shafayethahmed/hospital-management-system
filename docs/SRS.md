
# Software Requirements Specification (SRS)

## Hospital Appointment & Patient Management System

| Document Information | Details |
|---|---|
| Project Name | Hospital Appointment & Patient Management System |
| Document Type | Software Requirements Specification |
| Version | 1.0 |
| Status | Initial Approved Draft |
| Architecture | REST API Based |
| Frontend | Next.js |
| Backend | Laravel |
| Database | MySQL |
| Containerization | Docker |
| CI/CD | GitHub Actions |

---

# 1. Introduction

## 1.1 Purpose

The purpose of this project is to develop a centralized Hospital Appointment & Patient Management System that simplifies hospital operations, doctor appointment scheduling, patient management, online payments, and prescription management.

The system will provide dedicated dashboards for patients, doctors, doctor assistants, and hospital administrators.

## 1.2 Project Objectives

- Simplify online doctor appointment booking.
- Reduce manual appointment management.
- Provide secure online payment facilities.
- Improve communication between patients and doctors.
- Digitize prescription and patient records.
- Provide centralized hospital administration.
- Implement a scalable and maintainable software architecture.
- Apply professional SDLC and DevOps practices.

## 1.3 Project Scope

The initial release will support one hospital.

The system will include:

- Public hospital website.
- Patient portal.
- Doctor portal.
- Doctor assistant portal.
- Hospital administration panel.
- Laravel REST API.
- Online payment integration.
- Automated email notifications.
- Docker-based development environment.
- Automated testing and CI/CD pipeline.

Multi-hospital support, mobile applications, and advanced integrations are outside the initial MVP scope.

# 2. Technology Stack

| Component | Technology |
|---|---|
| Frontend | Next.js / React |
| Backend | Laravel REST API |
| Database | MySQL |
| Authentication | Laravel Sanctum |
| API Architecture | RESTful API |
| Payment | Stripe Test Mode |
| Email | Resend |
| Containerization | Docker |
| Orchestration | Docker Compose |
| API Documentation | Swagger / OpenAPI |
| Backend Testing | Pest / PHPUnit |
| Frontend Testing | Appropriate React testing tools |
| Version Control | Git / GitHub |
| CI/CD | GitHub Actions |
| Web Server | Nginx (planned) |

# 3. User Roles and Permissions

The system will have four primary user roles.

## 3.1 Patient

Patients can:

- Register and log in.
- Log out securely.
- Manage personal profiles.
- Change and reset passwords.
- Browse available doctors.
- View doctor profiles and qualifications.
- View consultation fees.
- Check available appointment schedules.
- Book appointments.
- Pay consultation fees online.
- View appointment history.
- View payment history.
- Download payment receipts.
- View and download prescriptions.

## 3.2 Doctor

Doctors will have a dedicated dashboard.

Doctors can:

- Log in to their dashboard.
- View today's appointments.
- View upcoming appointments.
- View relevant patient information.
- Review previous prescriptions and relevant patient history.
- Create digital prescriptions.
- View completed appointments.
- View payment and revenue reports.
- View daily, monthly, and total earnings.
- View appointment-wise payment records.
- View cancelled appointments and refunds.

Doctors cannot independently modify hospital-controlled consultation fees or working schedules.

### Doctor Revenue Dashboard

The dashboard should display:

- Daily gross revenue.
- Monthly gross revenue.
- Total gross revenue.
- Successful payments.
- Refunded payments.
- Cancelled appointments.
- Hospital commission.
- Doctor net earnings.

The hospital administrator will configure the commission rules.

## 3.3 Doctor Assistant

Each doctor assistant will have a separate dashboard.

Permissions include:

- View assigned doctor's appointments.
- View today's appointment queue.
- View patient names and serial numbers.
- View appointment times.
- Verify payment confirmation status.
- Call the next patient.
- Mark appointments as completed.
- Mark patients as no-show.

Assistants cannot create prescriptions or access financial reports unless explicitly authorized by the administrator.

## 3.4 Hospital Administrator

The administrator has centralized system control.

Permissions include:

- Manage hospital settings.
- Create and manage doctor accounts.
- Assign doctors to the hospital.
- Manage doctor profiles.
- Manage doctor qualifications and specialties.
- Upload doctor photographs.
- Set consultation fees.
- Configure doctor schedules.
- Configure appointment limits.
- Manage holidays and doctor leave.
- Assign assistants to doctors.
- Manage patients and appointments.
- Monitor payments and refunds.
- View financial reports.
- Manage homepage banners and content.
- Manage featured doctors.
- Review audit logs.

# 4. Functional Requirements

## FR-01: Authentication and Authorization

The system shall provide secure authentication.

Requirements:

- Patient registration.
- Login and logout.
- Password hashing.
- Password reset.
- Role-based access control.
- Protected API endpoints.
- Session/token management using Laravel Sanctum.

## FR-02: Doctor Management

The administrator shall be able to:

- Create doctor profiles.
- Update doctor information.
- Activate or deactivate doctor accounts.
- Assign specialties.
- Add qualifications.
- Add experience.
- Upload profile photographs.
- Set consultation fees.

## FR-03: Doctor Schedule Management

The administrator shall configure:

- Available weekdays.
- Working hours.
- Appointment slot duration.
- Maximum daily appointments.
- Weekly holidays.
- Doctor-specific leave.

Example:

A doctor works Sunday to Thursday from 10:00 AM to 2:00 PM.

The administrator can configure a maximum of 40 appointments per day.

## FR-04: Holiday and Leave Management

The system shall prevent appointment booking during declared holidays or unavailable periods.

If an administrator declares a holiday after appointments have already been paid for:

- The system must identify affected appointments.
- Patients must be notified.
- Administrators must manage rescheduling or cancellation.
- Refunds must be processed when applicable.
- Existing paid appointments must never be silently deleted.

## FR-05: Public Website Management

The administrator shall manage:

- Homepage banners.
- Hospital information.
- Featured doctors.
- Doctor profiles.
- Specialties.
- Public announcements.

Website content should be database-driven so administrators can update content without modifying application code.

## FR-06: Appointment Booking

Patients shall be able to:

1. Select a doctor.
2. View doctor availability.
3. Select an available date.
4. Select an available appointment slot.
5. Temporarily reserve the slot.
6. Proceed to payment.
7. Receive confirmation after successful payment verification.

## FR-07: Appointment Capacity and Serial Management

The system shall:

- Prevent duplicate slot bookings.
- Enforce doctor-specific daily appointment limits.
- Generate unique serial numbers for each doctor and date.
- Prevent concurrent requests from exceeding appointment capacity.
- Use database transactions and appropriate locking mechanisms.

## FR-08: Payment Integration

The system shall integrate Stripe in Test Mode.

Requirements:

- Create payment checkout sessions.
- Process successful payments.
- Process failed payments.
- Verify webhook signatures.
- Maintain payment records.
- Prevent duplicate payment processing.
- Associate payments with appointments.

The system must never trust a payment success redirect alone.

Only a backend-verified successful payment event can confirm an appointment.

## FR-09: Appointment Confirmation and Receipts

After successful payment verification:

- Appointment status becomes confirmed.
- Appointment serial number is assigned.
- Payment record is stored.
- Receipt or invoice is generated.
- Confirmation email is sent.

If payment fails or the reservation expires, the appointment must not be confirmed.

## FR-10: Prescription Management

Doctors shall be able to create digital prescriptions.

Prescription information includes:

- Patient information.
- Diagnosis.
- Medication name.
- Dosage.
- Frequency.
- Duration.
- Instructions.
- Additional medical notes.
- Prescription date.

Patients can view and download their prescriptions.

## FR-11: Doctor Financial Dashboard

Doctors shall have access to their own financial reports.

Reports include:

- Daily revenue.
- Monthly revenue.
- Total revenue.
- Successful payments.
- Appointment-wise payments.
- Refund records.
- Hospital commission.
- Doctor net earnings.

Financial calculations must be based on verified payment and refund records.

## FR-12: Doctor Assistant Dashboard

The assistant dashboard shall provide:

- Today's appointment queue.
- Patient names.
- Serial numbers.
- Appointment times.
- Payment status.
- Appointment status management.

## FR-13: Email Notifications

The system shall send automated emails for:

- Registration confirmation.
- Password reset.
- Appointment booking.
- Successful payment.
- Appointment confirmation.
- Cancellation.
- Rescheduling.
- Refund updates.

## FR-14: Patient Management

Patients shall be able to:

- Update personal information.
- View appointment history.
- View payment history.
- Access prescriptions.
- Download receipts.

Access to patient information must be restricted according to role and authorization.

# 5. Business Rules

The following business rules are mandatory.

1. An appointment cannot be confirmed without verified payment.
2. A patient cannot book an unavailable appointment slot.
3. Each doctor has a configurable daily appointment limit.
4. Every confirmed appointment must have a unique serial number for that doctor and date.
5. Expired temporary reservations must release their slots.
6. Payment webhooks must be verified server-side.
7. Duplicate webhook events must not create duplicate payments or confirmations.
8. Doctors cannot modify administrator-controlled fees.
9. Assistants can only access assigned doctors' appointments.
10. Refunds must be recorded and traceable.
11. Paid appointments must not be silently deleted.
12. Sensitive patient information must only be accessible to authorized users.

## Appointment Statuses

| Status | Description |
|---|---|
| Pending Payment | Waiting for payment |
| Confirmed | Payment verified |
| Cancelled | Appointment cancelled |
| Completed | Consultation completed |
| No-show | Patient did not attend |
| Refund Pending | Refund requested or processing |
| Refunded | Payment refunded |
| Expired | Temporary reservation expired |

# 6. Non-Functional Requirements

## NFR-01: Security

- Passwords must be securely hashed.
- API endpoints must enforce authorization.
- Validate and sanitize user inputs.
- Protect against SQL injection and common web vulnerabilities.
- Verify payment webhook signatures.
- Store secrets in environment variables.
- Maintain audit logs for sensitive operations.

## NFR-02: Performance

- API responses should be optimized.
- Database queries should use appropriate indexing.
- Appointment availability should be calculated efficiently.
- Pagination should be implemented for large datasets.

## NFR-03: Reliability

- Database transactions must protect critical operations.
- Payment events must be idempotent.
- Appointment capacity must remain consistent during concurrent requests.
- Errors must be logged.

## NFR-04: Maintainability

- Follow Laravel coding standards.
- Use reusable React components.
- Follow a modular application architecture.
- Maintain clear API documentation.
- Use Git branches and meaningful commits.

## NFR-05: Scalability

The architecture should support future improvements such as:

- Multiple hospitals.
- Mobile applications.
- More payment providers.
- Advanced reporting.
- Third-party integrations.

## NFR-06: Privacy

Patient records are sensitive information.

The development environment must use dummy patient data. Production deployment requires appropriate privacy, security, and legal review.

# 7. Proposed System Architecture

The application will follow a frontend-backend separation architecture.

```text
                 Users
                   |
                   v
            Next.js Frontend
                   |
             HTTPS / REST API
                   |
                   v
             Laravel Backend
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
    MySQL       Stripe       Resend
   Database    Payments      Email
       |
       v
   Persistent Data

       Docker Environment
              |
       Docker Compose

       GitHub Repository
              |
       GitHub Actions
              |
       Automated Testing
              |
       Deployment Pipeline
```

## Architecture Principles

- Frontend and backend must remain separate applications.
- Laravel will handle business logic and API operations.
- Next.js will handle user interfaces.
- MySQL will store application data.
- Docker Compose will manage development services.
- GitHub Actions will automate testing and deployment.

# 8. Proposed Database Entities

The initial database design may include:

| Entity | Purpose |
|---|---|
| users | Authentication |
| roles | User roles |
| patients | Patient profiles |
| doctors | Doctor records |
| specializations | Medical specialties |
| doctor_schedules | Working schedules |
| doctor_holidays | Doctor leave and holidays |
| doctor_assistants | Assistant records |
| doctor_assistant_assignments | Assistant assignments |
| appointments | Appointment records |
| payments | Payment transactions |
| refunds | Refund records |
| receipts | Payment receipts |
| prescriptions | Prescription records |
| prescription_items | Prescribed medicines |
| hospital_settings | Hospital configuration |
| homepage_sections | Homepage content |
| notifications | Notification records |
| audit_logs | Activity tracking |

The final schema will be determined during database design and ERD preparation.

# 9. API Design Principles

The backend will expose RESTful API endpoints.

Example endpoint groups:

```text
/api/v1/auth
/api/v1/patients
/api/v1/doctors
/api/v1/specializations
/api/v1/appointments
/api/v1/payments
/api/v1/prescriptions
/api/v1/assistant
/api/v1/admin
/api/v1/doctor/dashboard
/api/v1/doctor/reports
```

Requirements:

- Use appropriate HTTP methods.
- Return consistent JSON responses.
- Use proper HTTP status codes.
- Validate incoming requests.
- Apply authentication and authorization middleware.
- Document endpoints using OpenAPI.

# 10. Software Development Life Cycle (SDLC)

The project will follow these development phases.

| Phase | Activities |
|---|---|
| 1. Requirement Analysis | SRS and scope definition |
| 2. System Design | Architecture and ERD |
| 3. Environment Setup | Git, Docker and project initialization |
| 4. Backend Development | Laravel API and business logic |
| 5. Frontend Development | Next.js interfaces |
| 6. Integration | Frontend and backend integration |
| 7. Testing | Unit, feature and integration testing |
| 8. CI/CD | GitHub Actions |
| 9. Deployment | Production deployment |
| 10. Maintenance | Bug fixes and improvements |

# 11. MVP Acceptance Criteria

The initial release will be considered complete when:

- All four user roles can access their authorized dashboards.
- Patients can register and log in.
- Administrators can manage doctors and schedules.
- Patients can book available appointments.
- Duplicate bookings are prevented.
- Stripe test payments work correctly.
- Webhook verification controls appointment confirmation.
- Receipts are generated.
- Doctors can create prescriptions.
- Assistants can manage appointment queues.
- Doctors can view their financial reports.
- Automated tests pass.
- Docker-based local setup works.
- CI pipeline runs successfully.

# 12. Development and Deployment Strategy

## Development Environment

The project will use Docker Compose to manage:

- Frontend application.
- Backend application.
- MySQL database.
- Supporting services as required.

## CI/CD Strategy

GitHub Actions will be used for:

- Code quality checks.
- Backend automated tests.
- Frontend build validation.
- Integration checks.
- Deployment automation.

Production secrets must be configured securely through the deployment environment.

# 13. Future Enhancements

Potential future features include:

- Multi-hospital support.
- SMS notifications.
- Video consultations.
- Mobile applications.
- Advanced analytics.
- Laboratory report management.
- Pharmacy integration.
- Insurance integration.

# 14. Assumptions and Constraints

- Initial implementation supports one hospital.
- Stripe will initially operate in Test Mode.
- Development will use dummy patient information.
- Email delivery depends on external service configuration.
- Production deployment infrastructure will be selected later.
- Features may be refined after implementation and testing.

# 15. Document Approval

| Role | Responsibility |
|---|---|
| Project Developer | Requirements and implementation |
| Project Reviewer | Requirement review |
| Hospital Stakeholder | Business requirement approval |

---

**End of Document**

Document Version: 1.0  
Project: Hospital Appointment & Patient Management System
