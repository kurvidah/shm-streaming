# SHM Streaming Platform

SHM Streaming is a comprehensive, enterprise-grade streaming platform designed for delivering multimedia content with robust content management capabilities. The platform provides a scalable architecture supporting user authentication, content discovery, streaming services, and administrative oversight through a modern web-based interface.

---

## Table of Contents

- [System Overview](#system-overview)
- [Technical Architecture](#technical-architecture)
- [Academic Context](#academic-context)
- [Development Team](#development-team)
- [System Architecture](#system-architecture)
- [Installation Guide](#installation-guide)
- [System Operation](#system-operation)
- [API Documentation](#api-documentation)
- [Database Design](#database-design)
- [Contributing Guidelines](#contributing-guidelines)
- [License](#license)

---

## System Overview

### Core Functionalities

**End-User Capabilities**
- Secure user authentication and profile management
- Advanced content discovery with filtering and search capabilities
- High-quality video streaming with adaptive bitrate support (HLS)
- Interactive rating and review system
- Comprehensive viewing history tracking and device management
- Subscription management with integrated billing system

**Administrative Capabilities**
- Comprehensive user account administration
- Content library management and moderation
- Subscription and billing oversight
- Platform monitoring and policy enforcement
- Role-based access control with granular permissions
- Analytics and reporting dashboard

---

## Technical Architecture

**Frontend Technologies**
- React 18 with TypeScript for type-safe development
- Tailwind CSS for responsive design implementation
- Vite build tool for optimized development workflow
- React Router for client-side navigation
- Context API for state management
- HLS.js and React Player for media streaming

**Backend Technologies**
- Node.js with Express framework
- Bun runtime environment for enhanced performance
- MySQL relational database management system
- JWT-based authentication and authorization
- RESTful API architecture

**Development and Deployment**
- Docker and Docker Compose for containerization
- Environment-based configuration management
- Axios for HTTP client communications
- Lucide Icons for consistent UI iconography

---

## Academic Context

- King Mongkut’s University of Technology Thonburi [(KMUTT)](https://www.kmutt.ac.th/)
    - Bachelor of Engineering [(Website)](https://eng.kmutt.ac.th)
        - Computer Engineering [(CPE)](https://www.cpe.kmutt.ac.th)
            - CPE 241 - Database Systems [(Syllabus)](https://drive.google.com/file/d/1q8DzZ1vEUM5RS1FiopvX1kUsBls0Rmtl/view)
                - Term Project

---

## Development Team

**Team Name:** Chamahn Jeff

| Student Name | Student ID | Email Address | GitHub Profile |
|--------------|------------|---------------|----------------|
| Korawit Hikaru Kurakake | 66070501001 | korawit.kura@kmutt.ac.th | [@kurvidah](https://github.com/kurvidah) |
| Ponprathan Kuearung | 66070501036 | ponprathan.kuea@kmutt.ac.th | [@pptCheer](https://github.com/pptCheer) |
| Phanthach Jiamjaruschot | 66070501038 | phanthach.jiam@kmutt.ac.th | [@proaii](https://github.com/proaii) |
| Ratchamongkol Mongkoldit | 66070501046 | ratchamongkol.mong@kmutt.ac.th | [@LJeabRM](https://github.com/LJeabRM) |
| Arkkhanirut Pandej | 66070501062 | arkkhanirut.pand@kmutt.ac.th | [@LuXeVi1](https://github.com/LuXeVi1) |
| Khunnapat Aubontara | 66070501068 | khunnapat.aubo@kmutt.ac.th | [@Omgnatggboy](https://github.com/Omgnatggboy) |

---

## System Architecture

```
shm-streaming/
├── backend/                 # Express.js API server (Bun runtime)
├── frontend/               # React application (Vite build system)
├── db/                     # Database schema and documentation
├── ApiDocumentation.md     # Public API specification
├── AdminApiDocumentation.md # Administrative API specification
├── AdminUseCase.md         # Administrative workflow documentation
├── QueryDocumentation.md   # Database query reference
└── README.md              # Project documentation
```

---

## Installation Guide

### System Requirements

- **Node.js:** Version 18.0 or higher
- **Bun:** Latest stable version for backend runtime
- **MySQL:** Version 8.0 or higher
- **Docker & Docker Compose:** (Optional) For containerized deployment

### Setup Procedure

1. **Repository Initialization**
    ```bash
    git clone https://github.com/kurvidah/shm-streaming.git
    cd shm-streaming
    ```

2. **Environment Configuration**
    ```bash
    cp .env.example .env
    ```
    Configure the `.env` file with appropriate database credentials and API keys.

3. **Backend Service Initialization**
    ```bash
    cd backend
    bun install
    bun run index.ts
    ```

4. **Frontend Application Setup**
    ```bash
    cd frontend
    npm install
    npm run dev
    ```

5. **Database Configuration**
    Refer to [`db/DBschema.md`](db/DBschema.md) for comprehensive schema setup and initialization procedures.

---

## System Operation

- **Frontend Interface:** Access the user interface at [http://localhost:3000](http://localhost:3000)
- **API Endpoint:** Backend services are accessible at `/api/v1` with comprehensive endpoint documentation available

---

## API Documentation

- [Public API Specification](ApiDocumentation.md): User authentication, content browsing, and review management endpoints
- [Administrative API Specification](AdminApiDocumentation.md): Administrative operations and content management endpoints
- [Administrative Workflow Documentation](AdminUseCase.md): Comprehensive administrative procedures and user experience flows
- [Database Query Reference](QueryDocumentation.md): SQL query documentation and database schema reference

---

## Database Design

The database architecture implements a normalized relational model optimized for scalability and performance. The schema supports comprehensive user management, content organization, subscription handling, billing operations, review systems, and device tracking capabilities.

Detailed documentation available at [`db/DBschema.md`](db/DBschema.md) including entity-relationship diagrams and complete table specifications.

---

## Contributing Guidelines

Contributions to the SHM Streaming platform are welcomed through the following process:

1. **Repository Forking:** Create a personal fork of the main repository
2. **Feature Branch Creation:**
    ```bash
    git checkout -b feature/descriptive-feature-name
    ```
3. **Implementation and Testing:** Implement changes with appropriate testing coverage
4. **Pull Request Submission:** Submit a pull request with comprehensive change documentation and rationale

Please ensure all contributions adhere to the established coding standards and include appropriate documentation updates.

---

## License

This project is licensed under the MIT License - permitting unrestricted use, modification, and distribution in accordance with the terms specified in the LICENSE file.