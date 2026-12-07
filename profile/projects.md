# Project experience bank

## Fresh Produce Marketplace — Academic Team Project

**Role:** Backend Developer and Scrum Coordinator  
**Repository:** https://github.com/gawri-kevish/cae-project  
**Status:** Completed  
**Type:** Academic full-stack application  

### Description

Developed a full-stack marketplace application connecting farmers and local
vendors. The project covered analysis through final delivery, including a web
frontend, Spring Boot backend, authentication, unit testing, end-to-end
testing, and deployment.

### Verified accomplishments

- Developed most of the backend using Java 21, Spring Boot 3.3, Spring MVC (`@RestController`, Jakarta Bean Validation), Spring Data JPA, Hibernate, and PostgreSQL (8 controllers, 7 services).
- Implemented stateless JWT authentication (Auth0 `java-jwt`), BCrypt password hashing, and method-level role-based access control (`@EnableMethodSecurity` / `@PreAuthorize`) across 4 user roles using Spring Security.
- Designed `@Transactional` stock-reservation, cancellation, and retrieval workflows protected by pessimistic write locking (`@Lock(LockModeType.PESSIMISTIC_WRITE)` + JPQL `@Query`) and optimistic locking (`@Version` + `OptimisticLockException` checks) to prevent concurrent overselling.
- Built centralised `@ControllerAdvice` (`GlobalExceptionHandler`) error handling mapping custom domain exceptions to structured HTTP responses with SLF4J logging.
- Wrote service unit tests using JUnit 5 and Mockito across core services (including `UserService`, `BatchService`, `ReservationService`, and `ProductService`), enforced in Maven via Checkstyle (Google checks), zero-violation PMD/CPD, and JaCoCo coverage reporting.
- Tested the complete application, reviewed teammates’ pull requests, and documented the REST API using OpenAPI 3.1 / Swagger (`springdoc-openapi`).
- Coordinated Agile Scrum stand-ups, 2–3 week sprints, and GitLab task-board tracking, introducing progress-tracking tools to improve team coordination.
- Analysed and validated simulated-client requirements; investigated retrieving employee hierarchy through the Odoo API to support integration.
- Built and operated a 5-stage GitLab CI/CD pipeline (`test` → multi-stage Java 21 Docker `build` → Azure Web App multi-container `staging` deploy with health-check polling → Playwright `e2e` → manual-gated `production` deploy) with Nginx.
- *Scope note (do not claim on CVs):* `PhotoService` Azure Blob Storage upload/fetch logic was reused from course material — do not claim personal authorship of Azure Blob Storage SDK code.

### Technologies

- Java 21
- Spring Boot 3
- Spring MVC
- Spring Data JPA
- Hibernate
- Spring Security (JWT / RBAC)
- Maven (Checkstyle, PMD/CPD, JaCoCo)
- PostgreSQL
- JUnit 5
- Mockito
- OpenAPI 3.1 / Swagger
- React
- Material UI
- Vitest
- Playwright
- Docker
- Git / GitLab / GitLab CI/CD
- Azure (Web Apps)
- Nginx

### Reusable CV bullets

- Engineered a layered Java 21 / Spring Boot 3 REST API (Spring MVC, Spring Data JPA, Hibernate, PostgreSQL) with `@Transactional` stock-reservation workflows protected by pessimistic and optimistic locking, Jakarta validation, and centralised `@ControllerAdvice` exception handling.
- Implemented stateless JWT authentication and method-level role-based access control (`@PreAuthorize`) with Spring Security and BCrypt.
- Wrote JUnit 5 and Mockito service unit tests enforced by Maven Checkstyle, zero-violation PMD/CPD, and JaCoCo coverage gates inside a 5-stage GitLab CI/CD pipeline deploying Docker containers to Azure Web Apps with Playwright E2E checks.
- Coordinated Agile Scrum deliveries (2–3 week sprints, GitLab task boards, pull-request reviews) and documented the REST API with OpenAPI 3.1 / Swagger.

## Leave Management Mobile Application — Academic Final Project

**Role:** Project Manager and Developer [TO CONFIRM exact role title]  
**Repository:** https://github.com/gawri-kevish/pfe-group-2/  
**Status:** Completed  
**Type:** Academic mobile application for a client  

### Description

Built a mobile application enabling employees to submit leave requests and
team leaders to process requests and view team leave summaries. The
application was designed to work both online and offline, with
synchronisation handling.

### Verified accomplishments

- Developed a mobile application for leave-request submission and approval.
- Integrated the application with the Odoo API.
- Implemented offline and online usage with synchronisation handling.
- Coordinated the team and managed project delivery.

### Technologies

- Kotlin Multiplatform
- Odoo API
- GitHub

### Reusable CV bullets

- Developed a Kotlin Multiplatform mobile application for employee leave
  requests and team-leave management.
- Integrated the application with the Odoo API.
- Implemented offline functionality and synchronisation between online and
  offline usage.
- Coordinated project delivery and team communication.

## Eventix — Personal Full-Stack Project

**Status:** In progress  
**Type:** Event platform for organisers and ticket booking  

### Current progress

- Completed backend version 1 using Java, Spring Boot, JUnit, and Maven.
- Implemented authentication and authorization.
- Backend has limited but working use cases.
- Next steps: React/Next.js frontend, local staging deployment, Azure free-tier
  production deployment, and CI/CD pipeline revision.

### Technologies

- Java
- Spring Boot
- JUnit
- Maven
- React
- Next.js
- Git
- Docker
- Linux
- Nginx
- GitHub Actions / workflows
- Cline for AI-assisted coding

### Reusable CV bullets

- Developed the first version of a Java Spring Boot backend for an event
  platform, including authentication and authorization.
- Planned frontend development, local staging deployment, Azure hosting, and
  CI/CD automation.
- Used Git, Docker, Linux, and Nginx in the development and deployment
  workflow.

## Document Upload Automation — Personal Project

**Status:** Personal automation project  
**Type:** Node.js / Puppeteer automation with local LLM integration  

### Description

Built a Node.js and Puppeteer project to automate the upload of official
documents to a website with a lengthy manual form. Added Llama.cpp and a local
LLM to the workflow.

### Technologies

- Node.js
- Express.js
- Puppeteer
- Llama.cpp
- Local LLM

### Reusable CV bullets

- Built a Node.js and Puppeteer automation workflow to reduce manual form
  completion for official document uploads.
- Integrated a locally hosted LLM using Llama.cpp into an Express.js
  automation project.

## Home-Server TV Box Backend — Personal Project

**Status:** Personal project  
**Type:** IoT / home-server project  

### Description

Created a remotely controllable home TV-box setup using an old laptop. Built
a Gin API that responded to HTTP requests from a mobile website hosted on the
same machine. Added a WebSocket server to monitor machine status every second,
including CPU usage, temperature, and electricity cost.

### Technologies

- Go
- Gin
- Gorilla WebSocket
- React
- Linux

### Reusable CV bullets

- Built a Go Gin REST API and WebSocket service to remotely control and
  monitor a home-server setup.
- Developed a React mobile interface for remote control.
- Implemented real-time system monitoring for CPU usage, temperature, and
  electricity cost.

## Online Shop Backend — Academic Project

**Status:** Completed  
**Type:** Academic Go API project  

### Description

Developed a small API for an online shop, handling baskets, orders, and order
confirmation. Built to learn Go and the Gin framework.

### Technologies

- Go
- Gin

### Reusable CV bullets

- Developed a Go Gin REST API for an online-shop prototype, including basket
  and order functionality.

## Game Save Tracking Mobile App — Personal Project

**Status:** Nearly finished; discontinued when the user stopped playing the
game  
**Type:** Personal mobile application  

### Description

Built a mobile application to preserve and track game data that would
otherwise be lost at the end of a season. Used a native OCR framework to
simplify form completion and data capture.

### Technologies

- C#
- .NET MAUI
- Android development
- ADB
- GitHub
- Figma

### Reusable CV bullets

- Developed a .NET MAUI Android application to capture and preserve game
  data using OCR-assisted form completion.