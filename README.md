# YANANTIN — University Volunteering Platform

**Full-stack web application · Social impact · Modular software architecture**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![TypeORM](https://img.shields.io/badge/TypeORM-FE0803?style=for-the-badge&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css3&logoColor=white)

## Overview

YANANTIN is a collaborative academic proposal for Universidad Privada del Norte (UPN), Peru. The platform is designed to connect university students with organizations offering volunteering opportunities and to streamline participation, registration, attendance tracking and administrative moderation.

The application combines a Spanish-language, multi-page web frontend with a modular TypeScript REST API and a relational MySQL database. It is a student project, not an official university service or a verified production deployment.

## User roles

| Role | Responsibilities |
| --- | --- |
| Volunteer | Discover opportunities, maintain a profile, apply or cancel participation, review events and accumulated hours |
| Organization | Create opportunities, request publication, manage applicants and waiting lists, register attendance and upload evidence |
| Administrator | Moderate organizations and opportunities, review incidents and metrics, manage system catalogs and settings |
| Super administrator | Manage granular roles and permissions |

## Functional modules

| Module | Capabilities represented in the source |
| --- | --- |
| Accounts and authentication | Volunteer and organization registration, login, Google sign-in, email verification, password recovery and logout |
| Profile management | Volunteer and organization profiles |
| Opportunities | Public search, recommendations, creation, moderation, publication lifecycle and image uploads |
| Registration and capacity | Applications, approval/rejection, cancellation, waiting lists and Excel export |
| Attendance and evidence | Attendance records, accumulated volunteer hours and evidence galleries |
| Incident management | Incident reporting, consultation and status updates |
| Administration | Organization moderation, catalogs, system parameters, role and permission management and metrics |
| Notifications | Email delivery services and templates |

## System architecture

```mermaid
flowchart LR
    V[Volunteer] --> F[Web frontend]
    O[Organization] --> F
    A[Administrator] --> F
    F -->|REST API / JWT| P[Express routes and controllers]
    P --> S[Application services and DTOs]
    S --> D[Domain entities and repository interfaces]
    S --> I[Infrastructure repositories / TypeORM]
    I --> M[(MySQL)]
    S --> N[Email service]
    P --> U[File uploads]
```

The backend is organized into business modules, each separating presentation, application, domain and infrastructure responsibilities. Repository interfaces separate business logic from persistence. Shared middleware handles authentication, request validation, uploads and error responses.

## Technology stack

| Area | Technologies |
| --- | --- |
| Frontend | HTML, CSS, JavaScript, Fetch API |
| Backend | Node.js, Express 5, TypeScript 5 |
| Database | MySQL, TypeORM, mysql2 |
| Authentication | JWT, bcryptjs, Google Auth Library |
| Validation | class-validator, class-transformer |
| Integrations | Nodemailer, ExcelJS, Multer |
| Configuration | dotenv, npm |

## Repository structure

```text
.
├── Backend/
│   ├── src/
│   │   ├── config/       # Database configuration
│   │   ├── modules/      # Business modules
│   │   ├── shared/       # Middleware and utilities
│   │   └── main.ts       # Express entry point
│   ├── .env.example
│   ├── package.json
│   └── tsconfig.json
├── Frontend/
│   ├── assets/
│   ├── public-auth/
│   ├── dashboard-voluntario/
│   ├── organizacion/
│   ├── administrador/
│   └── index.html
└── README.md
```

## REST API overview

| Route prefix | Purpose |
| --- | --- |
| `/auth` | Authentication, account verification and recovery |
| `/organizacion` | Organization registration |
| `/perfiles` | Profile management |
| `/oportunidades` | Opportunity discovery and lifecycle |
| `/inscripciones` | Registration, waiting lists and Excel export |
| `/asistencia` | Attendance, evidence and incidents |
| `/administrador` | Moderation, system settings and authorization management |

Access restrictions vary by endpoint and role. Consult the route definitions and middleware for request details.

## Getting started

### Requirements

- Node.js and npm
- MySQL Server
- A static web server for the frontend
- The original database schema or an authorized sanitized export

### 1. Database setup

The TypeORM configuration uses `synchronize: false` and references `schema_final.sql`. This schema is not included in the current repository. Obtain it before attempting a fresh installation, create a local database named `voluntariado_upn`, and import the schema and any required synthetic seed records. Do not enable automatic schema synchronization as a substitute.

### 2. Backend setup

From the repository root:

```bash
cd Backend
npm ci
```

Copy `.env.example` to `.env` and configure local values. Example (placeholders only):

```dotenv
PORT=4000
NODE_ENV=development
DB_HOST=localhost
DB_PORT=3306
DB_USER=your_local_user
DB_PASSWORD=your_local_password
DB_NAME=voluntariado_upn
JWT_SECRET=replace_with_a_strong_random_secret
JWT_EXPIRES_IN=24h
FRONTEND_URL=http://localhost:9999
VALIDAR_DOMINIO_INSTITUCIONAL=false
```

Google sign-in requires `GOOGLE_CLIENT_ID`; email features require the corresponding mail-sender configuration and database records. Keep secrets outside version control.

```bash
npm run dev
```

### 3. Frontend setup

The current frontend configuration (`Frontend/assets/js/config.js`) points to `http://localhost:3003`, while the backend defaults to port 4000. Set the frontend API base URL to match the running backend. Check any page-specific URLs as well.

From the repository root, in a separate terminal:

```bash
cd Frontend
npx serve -l 9999
```

Open `http://localhost:9999`. The frontend is served as static HTML, CSS and JavaScript.

### 4. Backend compilation

```bash
cd Backend
npm run build
```

Verify entity discovery and runtime configuration for compiled JavaScript before using a production build.

## Engineering highlights

- Modular architecture and explicit separation of concerns.
- Role-aware REST API with token-based authentication.
- Domain entities, DTO validation and repository interfaces.
- Opportunity lifecycle and capacity management.
- Relational persistence, spreadsheet exports and email integration.
- Attendance, evidence and incident workflows.

## Project status and future improvements

- Recover and sanitize the database schema and seed data for reproducible setup.
- Align frontend and backend port configuration.
- Add automated unit, integration and end-to-end tests; none were found in the current repository tree.
- Review the privacy of uploaded media, authorization rules and credential handling before public deployment.
- Add screenshots using synthetic accounts and non-personal demonstration data.

No build, automated test result or production deployment is claimed here.

## Academic context and contributors

Developed collaboratively as a university software project for UPN. See the Git commit history for recorded contributions. This repository is intended for educational and portfolio purposes and does not imply official endorsement by Universidad Privada del Norte.
