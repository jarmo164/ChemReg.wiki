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
- Tailwind CSS `^3.4.19`
- Build tooriist: `react-scripts` `5.0.1`
- Deploy workflow Node.js versioon: `20`

Allikad: `frontend/package.json`, `.github/workflows/deploy.yml`.

### Backend

- Java `21`
- Spring Boot `4.0.3`
- Spring Data JPA + Validation
- Flyway + PostgreSQL driver
- OpenAPI UI (`springdoc-openapi-starter-webmvc-ui:3.0.2`)
- Security kihis on kasutusel parooli hashimine; HTTP turbekonfiguratsiooni ulatus on toos

Allikas: `backend/build.gradle.kts`.

### Andmebaas ja orkestreerimine

- PostgreSQL versioon tuleb keskkonnakonfiguratsioonist
- Teenused: `db`, `backend`, `frontend`
- `backend` kasutab `SPRING_DATASOURCE_*` keskkonnamuutujaid
- `frontend` ja `backend` teenused on konteinerites orkestreeritud

Allikas: `docker-compose.yaml`.

## API ja auth tehniline seis

### Praegu olemas

- Backend REST endpointid:
  - `POST /api/auth/login`
  - `POST /api/users`
  - `GET/POST/PUT/DELETE /api/chemical-products`
- Login on serveripoolne ning sisaldab baaskaitseid
- OpenAPI teed:
  - Interaktiivne dokumentatsiooni vaade
  - Masinloetav API kirjelduse vaade

### Piirangud praegu

- Turbekiht vajab taitmist, et katta autentimine ja autoriseerimine uhtlaselt
- Sessiooni ja tokeni elutsukli terviklahendus on jargmises arendusfaasis
- Frontendi autentimisvoog on backend loginiga uhendatud, kuid auth-andmete mudel on praegu lihtsustatud (`loggedInAt` localStorage tokenina)
- Frontendi API kliendikiht on olemas, kuid vajab keskset tokeni uuenduse/401 taastumise lahendust

Detailne kaardistus: [API and auth status](API-and-auth-status.md).

## Andmemudeli ulatus vs API ulatus

### Praegu olemas

- Flyway migratsioonid (`V1..V3`) loovad laia domeenimudeli (nt users, chemicals, inventory, risk_assessments, approvals, incidents, suppliers)
- Avalik API kiht katab hetkel ainult auth + kasutaja loomise + chemical product CRUD osa

### Planeeritud / target state

- Laiendada API katvus vastavaks olemasolevale andmemudelile (SDS, risk, inventuur, kinnitused, raportid)
- Viia frontend samm-sammult lihtsustatud auth mudelilt reaalse API sessiooni/tokeni kasutusele

## CI/CD tehniline kokkuvote

- Deploy workflow: `.github/workflows/deploy.yml`
- Trigger: `push` harule `dev`
- Backend build: `./gradlew --no-daemon clean build -x test`
- Frontend build: `npm install` + `npm run build`
- Deploy mehhanism: paketipohine uuendus serverisse koos teenuste taaskaivitusega
- Testid deploy torus:
  - backend testid jaetakse vahele (`-x test`)
  - frontend testisammu (`npm test`) ei ole

Detailne kirjeldus:
- [Deployment](Deployment.md)
- [Testing status](Testing-status.md)
