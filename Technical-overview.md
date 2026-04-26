# Technical overview

## Canonical implementation stack
- Frontend: React 19 + React Router 7 + MUI 7
- Backend: Java 21 + Spring Boot 4 (WebMVC, Validation, JPA, Security)
- Database: PostgreSQL 17
- Schema management: Flyway
- API docs: Springdoc OpenAPI / Swagger UI
- PDF parsing: Apache PDFBox 3
- Local/dev orchestration: Docker Compose

## Architecture
ChemReg töötab SPA + REST + Postgres kihistusena:
1. React SPA haldab route'e, sessiooni ja API kutsed.
2. Spring Boot teenus teeb valideerimise, autoriseerimise ja domeeniloogika.
3. PostgreSQL salvestab tenant-scoped andmed.
4. SDS failihoidla kasutab praegu lokaalset storage contractit.

## What is real today
- auth login/refresh/logout API olemas
- frontend access/refresh token session handling olemas
- user CRUD baas olemas
- chemical product CRUD olemas koos SDS/inventory downstream väljadega
- SDS list/detail/create/update live API slice olemas
- SDS file upload/download/preview/versioning olemas
- SDS PDF assistive extraction olemas tekstipõhiste PDF-ide jaoks
- inventory/location end-to-end baasvoog olemas
- frontendis on mini-SDS editor + GPV chemical card preview flow

## What is not yet complete
- scanned PDF / OCR ingestion
- risk assessment approval lifecycle
- backend-generated official PDF/report outputs
- tugev E2E suite
- laiem integration test kate
