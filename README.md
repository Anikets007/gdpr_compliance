1️⃣ API Gateway Application

Entry point of the system

Responsibilities:

Routes requests to User / Admin / Partner services

Centralized authentication & authorization

JWT validation

Rate limiting (optional but production-grade)

CORS handling

Tech:

Spring Cloud Gateway

Spring Security (JWT filter here)

No business logic

No database access

👉 Every request passes through the gateway — no direct service access.

2️⃣ User Service (Spring Boot)

Handles end-user GDPR data

Responsibilities:

User registration & profile

Store personal data

User consent management

Raise GDPR requests (download / erase)

Tech:

Spring Boot

Spring Data JPA

Spring Security (method-level)

WebClient (to call Common DB Service)

Transactions

Example APIs:

GET /user/profile
POST /user/consent
POST /user/gdpr/download-request
POST /user/gdpr/erase-request

3️⃣ Admin Service (Spring Boot)

Compliance & monitoring side

Responsibilities:

Approve/reject GDPR requests

View audit logs

Monitor data access

Manual override (legal hold, retention rules)

Tech:

Spring Boot

Spring Security (ROLE_ADMIN)

JPA (read-heavy)

WebClient → Common DB Service

Example APIs:

GET /admin/gdpr/requests
POST /admin/gdpr/approve
GET /admin/audit-logs

4️⃣ Business Partner Service (Spring Boot)

Third-party data consumers

Responsibilities:

Access masked user data

Enforce consent-based access

Partner-level authorization

API throttling

Tech:

Spring Boot

Spring Security (ROLE_PARTNER)

WebClient

No direct DB access

Important:

Business partners never get raw personal data, only masked/anonymized views.

5️⃣ Common DB / Data Bridge Service

Very important design decision

This service:

Is the only service that talks to the database

Acts as a bridge

Enforces GDPR rules at data layer

Responsibilities:

CRUD for all entities

Masking logic

Anonymization

Soft delete / hard delete

Audit trail writing

Tech:

Spring Boot

Spring Data JPA

@Transactional heavily used

Entity listeners

DB-level constraints

Why this is strong:

Prevents data leakage

Centralized GDPR enforcement

Easy auditing

Database (Single – GDPR controlled)

One RDBMS (PostgreSQL / MySQL)

Tables:

users

consents

gdpr_requests

audit_logs

partners

Soft delete flags

Encrypted columns (PII)

Security Design (Production-grade)

Flow:

User/Admin/Partner authenticates

JWT issued

JWT validated at Gateway

Role-based access enforced in services

Features:

Spring Security

JWT

Method-level security (@PreAuthorize)

Password hashing (BCrypt)

Token expiry & refresh

Cross-cutting concerns (common across all services)
🔹 AOP Logging

Request/response logging

Execution time

Exception logging

GDPR-sensitive fields masked in logs

Example:

@Around("execution(* com.gdpr..*(..))")

🔹 Transactions

@Transactional in Common DB Service

Required vs Requires_New

Rollback on GDPR failures

Example:

User data export + audit log must be atomic

🔹 WebClient

Async service-to-service communication

Non-blocking

Timeout & retry configured

🔹 JUnit + Mockito

Controller tests

Service tests

Security tests

GDPR scenario tests

🔹 Observability (Production MUST)

Centralized logging → Splunk

Correlation IDs

Audit logs stored & searchable

Error alerts

Other production-grade essentials

✔ Centralized configuration (Spring Config / env-based)
✔ Proper exception hierarchy
✔ API versioning
✔ Rate limiting
✔ Async processing for heavy GDPR jobs
✔ Scheduler for retention cleanup
✔ OpenAPI / Swagger
✔ Health checks (Actuator)
