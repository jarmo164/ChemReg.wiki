# Technical overview

See leht kirjeldab ChemReg tehnilist tervikpilti vastavalt repo praegusele seisule.

## Arhitektuur

```mermaid
flowchart LR
  FE[Frontend React]
  BE[Backend Spring Boot]
  DB[(PostgreSQL)]
  GHA[GitHub Actions Deploy]
  SRV[Deploy server]

  FE --> BE
  BE --> DB
  GHA --> SRV
```

## Stack ja versioonid

### Frontend

- React `^19.2.4`
- React Router DOM `^7.13.2`
- MUI `^7.3.9`
- Build tooriist: `react-scripts` `5.0.1`
- Deploy workflow Node.js versioon: `20`

Allikad: `frontend/package.json`, `.github/workflows/deploy.yml`.

### Backend

- Java `21`
- Spring Boot `4.0.3`
- Spring Data JPA + Validation
- Flyway + PostgreSQL driver
- OpenAPI UI (`springdoc-openapi-starter-webmvc-ui:3.0.2`)
- Security kihis on hetkel kasutusel ainult `spring-security-crypto` (parooli hashimine), mitte HTTP turbekonfiguratsioon

Allikas: `backend/build.gradle.kts`.

### Andmebaas ja orkestreerimine

- PostgreSQL versioon tuleb `.env` muutujast `POSTGRES_VERSION`
- Teenused: `db`, `backend`, `frontend`
- `backend` kasutab `SPRING_DATASOURCE_*` keskkonnamuutujaid ja kuulab konteineris pordil `8080`
- `frontend` kuulab konteineris pordil `3000`

Allikas: `docker-compose.yaml`.

## API ja auth tehniline seis

### Praegu olemas

- Backend REST endpointid:
  - `POST /api/auth/login`
  - `POST /api/users`
  - `GET/POST/PUT/DELETE /api/chemical-products`
- Login on serveripoolne (kontrollib tenant + email + parool, failed-attempt lockout `5` katse ja `15` min lock)
- OpenAPI teed:
  - Swagger UI: `/swagger-ui.html`
  - API docs: `/v3/api-docs`

### Piirangud praegu

- Puudub Spring Security HTTP filter/auditud auth middleware (nt `SecurityFilterChain`)
- Login vastus ei tagasta tokenit; vastus annab `authenticated`, `message`, `loggedInAt`, `user`
- Frontend login kasutab endiselt demo-auth loogikat (`TODO: Replace with real API auth`) ja ei kutsu backendi `/api/auth/login` endpointi
- Frontendis puuduvad hetkel backend API `fetch`/`axios` kutsed `frontend/src` all

Detailne kaardistus: [API and auth status](API-and-auth-status.md).

## Andmemudeli ulatus vs API ulatus

### Praegu olemas

- Flyway migratsioonid (`V1..V3`) loovad laia domeenimudeli (nt users, chemicals, inventory, risk_assessments, approvals, incidents, suppliers)
- Avalik API kiht katab hetkel ainult auth + kasutaja loomise + chemical product CRUD osa

### Planeeritud / target state

- Laiendada API katvus vastavaks olemasolevale andmemudelile (SDS, risk, inventuur, kinnitused, raportid)
- Viia frontend samm-sammult demo-authilt reaalse API sessiooni/tokeni kasutusele

## CI/CD tehniline kokkuvote

- Deploy workflow: `.github/workflows/deploy.yml`
- Trigger: `push` harule `dev`
- Backend build: `./gradlew --no-daemon clean build -x test`
- Frontend build: `npm install` + `npm run build`
- Deploy mehhanism: SSH + `deployment.tar.gz` + serveris `docker compose up -d --force-recreate`
- Testid deploy torus:
  - backend testid jaetakse vahele (`-x test`)
  - frontend testisammu (`npm test`) ei ole

Detailne kirjeldus:
- [Deployment](Deployment.md)
- [Testing status](Testing-status.md)
