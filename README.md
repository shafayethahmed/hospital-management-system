
# Hospital Appointment & Patient Management System

A modern, secure, and scalable hospital appointment and patient management platform built with Laravel REST API and Next.js.

## Project Overview

This project aims to simplify hospital appointment booking, doctor management, patient records, online payments, and daily hospital operations through a centralized web-based system.

The platform provides separate dashboards and role-based access for patients, doctors, doctor assistants, and hospital administrators.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, React |
| Backend | Laravel REST API |
| Database | MySQL |
| Authentication | Laravel Sanctum |
| Containerization | Docker, Docker Compose |
| Payment Gateway | Stripe (Test Mode) |
| Email Service | Resend |
| API Documentation | Swagger / OpenAPI |
| Testing | Pest / PHPUnit |
| Version Control | Git & GitHub |
| CI/CD | GitHub Actions |

## User Roles

- **Patient:** Register, manage profile, browse doctors, book appointments, make payments, and view prescriptions.
- **Doctor:** Manage appointments, review patient information, create prescriptions, and view earnings.
- **Doctor Assistant:** Manage appointment queues and update patient visit statuses.
- **Hospital Admin:** Manage doctors, assistants, schedules, consultation fees, appointments, and financial reports.

## Core Features

- Role-based authentication and authorization
- Doctor profiles and specialization management
- Doctor availability and schedule management
- Online appointment booking
- Temporary appointment slot reservation
- Stripe payment integration with webhook verification
- Automated appointment confirmation
- Unique appointment serial numbers
- Prescription management
- Email notifications and payment receipts
- Doctor revenue dashboard
- Centralized hospital administration

## Project Structure

```text
hospital-management-system/
├── frontend/              # Next.js application
├── backend/               # Laravel REST API
├── docker/                # Docker configuration
├── docs/                  # Project documentation
│   └── SRS.md
├── .github/
│   └── workflows/         # CI/CD workflows
└── README.md
```

## Development Setup

Development instructions will be added as the application infrastructure is implemented.

Planned setup:

1. Install Docker and Docker Compose.
2. Clone the repository.
3. Configure environment variables.
4. Start services using Docker Compose.
5. Run database migrations.
6. Start frontend and backend applications.

## Development Methodology

The project follows a structured Software Development Life Cycle (SDLC):

1. Requirement Analysis
2. System Design
3. Database Design
4. Development
5. Testing & Quality Assurance
6. Deployment
7. Maintenance

## Security Considerations

- Server-side authorization and validation
- Secure password hashing
- Stripe webhook signature verification
- Protection against duplicate appointment bookings
- Database transactions for appointment allocation
- Audit logging for sensitive operations
- Environment-based secret management

## Project Status

**Status:** Initial Setup & Documentation

This project is currently under active development.

## License

This project is developed for educational and portfolio purposes.

